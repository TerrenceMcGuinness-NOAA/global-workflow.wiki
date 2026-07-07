#  NOAA API Key Request <br>Gemini Embedding Provider Evaluation Plan

**Date**: July 6, 2026 <br>
**Author**: OMD / EIB MCP-RAG team - Assisted by _Claud Opus 4.8 xHigh_ <br>
**Status**: Proposal (pending Gemini API key provisioning) <br>
**Scope**: `mcp_server_node/` (ingestion) and `mcp_server_python/` (runtime) embedding layer

## Purpose

We want to evaluate Google's **`gemini-embedding-001`** embedding model as a candidate "better sentence transformer" for the MDC MCP-RAG knowledge base, measured head-to-head against our current embedding providers:

- **`titan1024`** — Amazon Bedrock Titan Embed Text V2 (1024-dim), the AWS-native default.
- **`mpnet768`** — local `sentence-transformers/all-mpnet-base-v2` (768-dim), the COTS/local baseline.

`gemini-embedding-001` currently tops the MTEB retrieval leaderboard and supports configurable output dimensionality (768 / 1536 / 3072) with a ~2048-token input window. If it measurably improves retrieval precision/MRR over Titan on our corpus, it becomes a candidate for the production embedding path.

This document records (a) exactly where embeddings are generated today, (b) the minimal code change to add Gemini as a first-class provider, and (c) the concrete request to take to our NOAA/Google contact for key provisioning.

## Background — how embeddings are generated today

The embedding layer is a small provider abstraction shared by both servers. Two independent switches control ingestion:

- **`--backend` (`DB_BACKEND`)** — *where vectors are stored*: `aws` (OpenSearch + Neptune) or `cots` (ChromaDB + Neo4j).
- **`--model`** — *what generates the vector*: resolved through the model registry to a provider.

These are orthogonal; the embedding provider is backend-agnostic.

| Concern | File(s) |
|---|---|
| Model registry (profiles: `mpnet768`, `titan1024`, `nova*`) | `mcp_server_node/scripts/embedding_registry.py`, `mcp_server_python/src/data/embedding_registry.py` |
| Provider classes + `create_provider()` factory | `mcp_server_node/scripts/embedding_provider.py`, `mcp_server_python/src/data/embedding_provider.py` |
| **The single ingestion embed call** | `mcp_server_node/scripts/ingestion_base.py` -> `run()` (`self.provider.embed([chunk.text])`) |
| AWS lazy auto-embed hook | `mcp_server_node/scripts/aws_backend.py` -> `_OpenSearchCollection._auto_embed` / `set_embedding_function` |
| Node runtime (query-time) MPNet path | `mcp_server_node/src/utils/embeddings.js` (`@xenova/transformers`) |

Key facts:

- Every `ingest_*_v8.py` ingester inherits `BaseIngester`; the vector is produced at one line — `ingestion_base.py::run()` -> `self.provider.embed([chunk.text])[0]`.
- **Bedrock** (`titan1024`/`nova*`) is the only current provider that makes an outbound API call (`bedrock-runtime.invoke_model`). **`mpnet768` runs locally** (no external API). Gemini would be a *new external-API provider* — like Bedrock, but pointed at Google — usable with either storage backend.
- `embedding_provider.py` and `embedding_registry.py` are duplicated in `mcp_server_node/scripts/` and `mcp_server_python/src/data/` and are kept in sync field-for-field.

## Proposed change — add `GeminiProvider`

Three edits; the ingestion loop is untouched.

### 1. Registry entry — `embedding_registry.py` (both copies)

```python
ModelProfile(
    short_name="gemini768",
    provider="gemini",
    model_id="gemini-embedding-001",
    dimensions=768,
    provider_params={
        "task_type": "RETRIEVAL_DOCUMENT",   # document side of ingestion
        "output_dimensionality": 768,        # 768 | 1536 | 3072
        "normalize": True,                   # sub-3072 vectors need L2 norm
    },
),
```

### 2. `create_provider()` dispatch (both files)

```python
if profile.provider == "gemini":
    return GeminiProvider(profile)
```

### 3. `GeminiProvider` class — `mcp_server_python/src/data/embedding_provider.py`

Implemented against the **REST API via stdlib `urllib`** to add *zero* new runtime dependencies (no `pip install google-genai` on the ingest box or the AgentCore image — important in a locked-down environment). Mirrors the `BedrockProvider` retry contract.

```python
# --- GeminiProvider (Google Generative Language REST API) ---

class GeminiProvider(EmbeddingProvider):
    """Google Gemini embeddings via the Generative Language REST API.

    Zero extra runtime deps - uses stdlib ``urllib``. Reads the key from
    ``GEMINI_API_KEY`` (falls back to ``GOOGLE_API_KEY``). Mirrors the
    BedrockProvider retry contract: 4 attempts, 1s/2s/4s backoff, retry
    on HTTP 429/500/502/503/504. Any other error surfaces immediately as
    :class:`EmbeddingError`.

    ``gemini-embedding-001`` returns UN-normalized vectors for any
    ``output_dimensionality`` other than 3072, so we L2-normalize by
    default to keep cosine/k-NN comparisons fair against Titan (already
    normalized).
    """

    _MAX_RETRIES: int = 3
    _BACKOFF_S: tuple[float, float, float] = (1.0, 2.0, 4.0)
    _RETRYABLE_STATUS: frozenset[int] = frozenset({429, 500, 502, 503, 504})
    _ENDPOINT: str = (
        "https://generativelanguage.googleapis.com/v1beta/models/{model}:embedContent"
    )

    def __init__(self, profile: ModelProfile) -> None:
        self._profile = profile
        key = os.getenv("GEMINI_API_KEY") or os.getenv("GOOGLE_API_KEY")
        if not key:
            raise EmbeddingError(
                "GEMINI_API_KEY (or GOOGLE_API_KEY) is not set; "
                "GeminiProvider requires an API key"
            )
        self._key = key
        self._url = self._ENDPOINT.format(model=profile.model_id)
        pp = profile.provider_params
        self._task_type = pp.get("task_type", "RETRIEVAL_DOCUMENT")
        self._out_dim = int(pp.get("output_dimensionality", profile.dimensions))
        self._normalize = bool(pp.get("normalize", self._out_dim != 3072))

    def embed(self, texts: list[str]) -> list[list[float]]:
        return [self._embed_one(text) for text in texts]

    @property
    def dimensions(self) -> int:
        return self._profile.dimensions

    # --- internals ---

    def _embed_one(self, text: str) -> list[float]:
        import urllib.error
        import urllib.request

        body = {
            "content": {"parts": [{"text": text}]},
            "taskType": self._task_type,
            "outputDimensionality": self._out_dim,
        }
        payload = json.dumps(body).encode("utf-8")

        last_exc: BaseException | None = None
        for attempt in range(self._MAX_RETRIES + 1):  # 0..3 -> 4 attempts
            try:
                req = urllib.request.Request(
                    self._url,
                    data=payload,
                    method="POST",
                    headers={
                        "Content-Type": "application/json",
                        "x-goog-api-key": self._key,  # key in header, not URL
                    },
                )
                with urllib.request.urlopen(req, timeout=30) as resp:
                    data = json.loads(resp.read())

                vector = list(data["embedding"]["values"])
                if self._normalize:
                    vector = self._l2_normalize(vector)
                if len(vector) != self._profile.dimensions:
                    raise EmbeddingError(
                        f"Gemini returned vector of length {len(vector)} but "
                        f"profile {self._profile.short_name} expects "
                        f"{self._profile.dimensions}"
                    )
                return vector
            except EmbeddingError:
                raise  # dimension mismatch - final, don't retry
            except urllib.error.HTTPError as exc:
                last_exc = exc
                if exc.code not in self._RETRYABLE_STATUS or attempt >= self._MAX_RETRIES:
                    detail = exc.read().decode("utf-8", "replace")[:200]
                    raise EmbeddingError(
                        f"Gemini embed failed model={self._profile.model_id} "
                        f"status={exc.code}: {detail}"
                    ) from exc
                time.sleep(self._BACKOFF_S[attempt])
            except Exception as exc:  # noqa: BLE001 - URLError, JSON, KeyError
                last_exc = exc
                if attempt >= self._MAX_RETRIES:
                    raise EmbeddingError(
                        f"Gemini embed failed model={self._profile.model_id} "
                        f"input_len={len(text)}: {exc}"
                    ) from exc
                time.sleep(self._BACKOFF_S[attempt])

        raise EmbeddingError(  # pragma: no cover
            f"Gemini embed failed model={self._profile.model_id}: {last_exc}"
        )

    @staticmethod
    def _l2_normalize(vec: list[float]) -> list[float]:
        import math
        norm = math.sqrt(sum(x * x for x in vec))
        return [x / norm for x in vec] if norm else vec
```

Add `"GeminiProvider"` to `__all__`.

### Node-scripts delta — `mcp_server_node/scripts/embedding_provider.py`

Same class, but that file's `EmbeddingProvider` ABC declares an abstract `embed_image`, so the Node copy must also implement:

```python
def embed_image(self, image_bytes: bytes) -> List[float]:
    raise NotImplementedError("GeminiProvider does not support image embedding")
```

### SDK alternative

If dependencies are acceptable, `_embed_one` can instead use the official `google-genai` SDK (`client.models.embed_content(model=..., contents=text, config=types.EmbedContentConfig(task_type=..., output_dimensionality=...))`). Cleaner batching/retries, but adds a package to the box/image. For the first comparison we recommend the zero-dependency `urllib` path above.

## What we are requesting (for the NOAA/Google contact)

1. **Which surface** — a **Gemini Developer API key** (Google AI Studio; endpoint `generativelanguage.googleapis.com`) vs **Vertex AI** (GCP project + service account; no API key, uses ADC). We are planning for the Developer-API key path, but please confirm which is *approved* for our use — Vertex is often the gov-preferred surface (see Compliance below).
2. **Model access** — the key/project must have the **Generative Language API enabled** with access to **`gemini-embedding-001`**.
3. **Billing-enabled (paid) tier, not free** — the free tier's low RPM/daily caps will bottleneck a full corpus pass (tens of thousands of chunks). Please provide the project's **RPM / TPM / RPD** limits so we can set ingest concurrency / `--delay` accordingly.
4. **Network egress** — confirm the ingest host (AWS EC2 dev box and/or the Parallel Works VM) is permitted to reach `generativelanguage.googleapis.com:443` (outbound allowlist entry may be required).
5. **Data-handling confirmation** — embedding sends document text to Google's API. Our corpus is **public** NOAA Global Workflow code/docs (low sensitivity), but please confirm outbound-to-Google is permitted and note that on the **paid** Developer tier (and always on **Vertex AI**) Google does **not** use the data to train models, whereas the **free** tier may. This distinction usually drives the paid-or-Vertex decision for federal data.

## Compliance & governance notes

- **Corpus sensitivity**: public global-workflow source and documentation — no CUI/PII. This keeps the data-egress risk low, but the request should still go through the normal data-handling sign-off.
- **Training-data use**: request the paid Developer tier or Vertex AI so the "not used for training" guarantee applies.
- **FedRAMP context**: this is an *evaluation*, not a production authorization. Any production adoption would need the same FedRAMP-boundary scrutiny already documented for the AgentCore path (see [[MCP-External-Access-FedRAMP-Readiness-Review]]). Google's embedding API is outside our current AWS boundary; treat results as comparative research until a boundary decision is made.
- **Key storage**: `GEMINI_API_KEY` lives in the shell env / AWS Secrets Manager only — never committed. For a runtime deploy it would be injected like the other AgentCore env vars.

## Integration gotchas

- **`task_type` asymmetry** (Gemini-specific; Titan has none): ingest uses `RETRIEVAL_DOCUMENT`; queries should use `RETRIEVAL_QUERY`. For a first pass we can use `RETRIEVAL_DOCUMENT` both sides, but the correct retrieval setup splits them — a query-path refinement if the comparison is promising.
- **Token limit**: `gemini-embedding-001` caps input at ~2048 tokens/request. MPNet-sized chunks (~384 tokens) are safe; chunks sized for Titan's 8192-token window may exceed 2048 and truncate — verify chunk sizes before a full run.
- **Normalization**: handled in the class (`normalize=True` for sub-3072 dims) so cosine/k-NN comparisons against normalized Titan vectors are apples-to-apples.
- **Dimensions**: each model gets its own collection via `CollectionNamer`, so dims need not match Titan's 1024 — cross-model comparison is by retrieval metrics, not vector-space overlap.
- **Rate limiting**: use bounded concurrency / the ingest `--delay` flag sized to the granted RPM.
- **Cost**: embeddings are cheap — a full corpus pass is on the order of a dollar or two in embedding spend (confirm current per-token pricing).

## Running the comparison

```bash
export GEMINI_API_KEY=...        # provisioned key
python3.12 mcp_server_node/scripts/ingest_documentation_v8.py \
    --model gemini768 --backend aws --delay 0.2
```

Then use the existing harnesses (both already call `create_provider`):

- `mcp_server_node/scripts/benchmark_runner.py` — head-to-head retrieval metrics (P@5, MRR) for `gemini768` vs the `titan1024` baseline on the same query set.
- `mcp_server_node/scripts/drift_detector.py` — per-collection vector-health sanity check.

## Related pages

- [[EMBEDDING_UPGRADE_PROGRESS_REPORT_NOV5]] — prior embedding-model upgrade work.
- [[MCP-Health-Status-Comparative-Report]] — current dual-provider (Titan / MPNet) status.
- [[MCP-External-Access-FedRAMP-Readiness-Review]] — federal-authorization context for any production adoption.
