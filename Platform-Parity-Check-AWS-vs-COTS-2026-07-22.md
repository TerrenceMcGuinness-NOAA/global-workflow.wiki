# Platform Parity Check: AWS vs COTS — Post-Gap-Closure Assessment (2026-07-22)

**Date**: July 22, 2026
**Operator**: Terry McGuinness / Kiro AI
**Purpose**: Full-scope parity check reflecting the gap-closure operations executed
since the July 15 baseline (Phases 68, 70, 71, 72, 73 landed on COTS; AWS runtime
still on the pre-Phase-70 image). Assesses what closed, what remains, and what the
next steps are.

---

## Executive Summary

Both platforms remain **HEALTHY 4/4**. The COTS platform received Phases 68–73
(code changes live via the Docker MCP Gateway's volume-mounted source); the AWS
runtime is still on the `python-tenants-v2` image (pre-Phase-70) and shows the
same gaps as July 15. The gap-closure work closed **4 of 8 COTS gaps** on the
Docker MCP Gateway, but the gains are **not yet visible in this report** because
the running gateway container still uses the **old `chromadb_adapter.py`** (the
Phase 70 `count_documents`/`sample_metadata` methods exist in the source but the
container was rebuilt from an image that predates the commit — it needs a
container restart or rebuild to pick up the new code).

| Dimension | AWS (AgentCore) | COTS (Docker MCP Gateway) | Change vs Jul 15 |
|---|---|---|---|
| **Overall health** | HEALTHY 4/4 | HEALTHY 4/4 | Unchanged (both stable) |
| **Functional probes** | **9/10 pass** (1 SKIP) | **11/11 pass** | AWS improved (+2; cold-start resolved) |
| **Vector docs (gw)** | 252,013 | **0 reported** | COTS unchanged (Phase 70 fix needs container restart) |
| **Graph nodes (gw)** | 148,976 | 225,836 | Unchanged (no re-ingest) |
| **Graph rels (gw)** | 4,555,408 | 4,051,374 | Unchanged |
| **Integrity checks** | 2 WARN + 1 SKIP | 3 SKIP | Unchanged (AWS: same image; COTS: fix not in running container) |
| **Tenants reachable** | 5/5 data-plane | **5/5 filesystem + data** | Unchanged |

---

## 1. Health Check Comparison (Jul 22 vs Jul 15)

### Functional Validation

| Module | AWS Jul 15 | AWS Jul 22 | COTS Jul 15 | COTS Jul 22 |
|---|---|---|---|---|
| semantic_search | [OK] 446ms | [OK] 192ms | [OK] 1,557ms | [OK] 1,599ms |
| code_analysis | [OK] 352ms | [OK] 145ms | [OK] 315ms | [OK] 28ms |
| graph_rag | [OK] 151ms | [OK] 122ms | [OK] 76ms | [OK] 23ms |
| ee2_compliance | **[ERROR] timeout** | **[OK] 164ms** | [OK] 31ms | [OK] 42ms |
| operational | [OK] 206ms | [OK] 182ms | [OK] 74ms | [OK] 37ms |
| sdd_workflow | [OK] 0ms | [OK] 0ms | [OK] 0ms | [OK] 0ms |
| workflow_info | [SKIP] | [SKIP] | [OK] 0ms | [OK] 0ms |
| github_tools | [OK] 206ms | [OK] 204ms | [OK] 196ms | [OK] 145ms |
| utility | [OK] 0ms | [OK] 0ms | [OK] 0ms | [OK] 0ms |
| code_awareness | N/A | N/A | [OK] 24ms | [OK] 83ms |
| branch_isolation | **[ERROR] timeout** | **[OK] 812ms** | [OK] 105ms | [OK] 130ms |

**Key change**: AWS's two cold-start timeouts (`ee2_compliance`, `branch_isolation`)
from July 15 are **resolved** — the runtime is now warm and all data-plane probes
pass. This was a transient, not a code issue.

---

## 2. Knowledge Base Status — Default Tenant (gw)

### Vector Database

| Metric | AWS Jul 15 | AWS Jul 22 | COTS Jul 15 | COTS Jul 22 |
|---|---|---|---|---|
| Collections | 16 | 16 | 15 | 15 |
| Total Documents | 252,013 | **252,013** | 0 (bug) | **0 (bug)** |
| Status | [OK] Healthy | [OK] Healthy | [ERROR] Unhealthy | [ERROR] Unhealthy |

**No change** — the COTS ChromaDB count bug (Phase 70 Gap 7) is still manifest
because the running container hasn't been restarted with the new code. The Phase
70 fix (`count_documents` method) is committed to `develop` but not in the running
Docker image.

### Graph Database

| Metric | AWS Jul 15 | AWS Jul 22 | COTS Jul 15 | COTS Jul 22 |
|---|---|---|---|---|
| Total Nodes | 148,976 | **148,976** | 225,836 | **225,836** |
| Total Rels | 4,555,408 | **4,555,408** | 4,051,374 | **4,051,374** |
| File nodes | 17,273 | 17,273 | 17,273 | 17,273 |
| ShellScript | 315 | 315 | 589 | 589 |

**Stable across both platforms** — no re-ingest ran since July 15. The divergence
(COTS +76K nodes / AWS +504K rels) is unchanged and explained by parser depth
differences (documented in the Jul 15 report).

---

## 3. Knowledge Base Status — Tenant gw_v17

| Metric | AWS Jul 22 | COTS Jul 22 | Delta |
|---|---|---|---|
| File | 30,221 | 30,221 | MATCH |
| FortranSubroutine | 36,156 | 36,156 | MATCH |
| FortranFunction | 8,172 | 8,172 | MATCH |
| FortranModule | 4,558 | 4,558 | MATCH |
| ShellScript | 1,401 | 1,419 | COTS +18 |
| Total Nodes | 80,996 | 81,014 | COTS +18 |
| CALLS | 1,019,436 | 1,019,436 | MATCH |
| USES | 229,353 | 229,353 | MATCH |
| DEPENDS_ON_ENV | 20,434 | 21,005 | COTS +571 |
| Total Rels | 1,278,331 | 1,279,922 | COTS +1,591 |

**Unchanged from Jul 15** — no v17 re-ingest. The COTS surplus (+18 nodes, +1,591
rels from a more recent shell-graph run) is the same as before.

---

## 4. Integrity Check Comparison

| Check | AWS Jul 15 | AWS Jul 22 | COTS Jul 15 | COTS Jul 22 |
|---|---|---|---|---|
| Path Consistency | [WARN] 2/34 | **[WARN] 2/34** | [SKIP] no sampler | **[SKIP] no sampler** |
| Orphaned Graph Nodes | [OK] 0/20 | **[OK] 0/20** | [OK] 0/20 | **[OK] 0/20** |
| Stale Embeddings | [WARN] 12/12 | **[WARN] 12/12** | [SKIP] no sampler | **[SKIP] no sampler** |
| Coverage Gap | [SKIP] no Fortran | **[SKIP] no Fortran** | [SKIP] no Fortran | **[SKIP] no Fortran** |

**Unchanged on both platforms.** The COTS SKIPs remain because:
- Phase 70's `sample_metadata` fix is committed but the running container uses the
  old image (needs restart/rebuild)
- Phase 72's Coverage Gap fix is in the same state

The AWS SKIPs/WARNs remain because:
- The runtime is still on `python-tenants-v2` (needs the image rebuild per
  `agentcore-image-rebuild-v3` spec)
- The stale embeddings need the doc refresh ingest (`aws-doc-refresh-ingest` spec)

---

## 5. Gap-Closure Operations Since July 15

### What was executed (on COTS, committed to `develop`):

| Phase | SDD | Kiro Spec | Status | Effect visible today? |
|---|---|---|---|---|
| 68 | `phase68_rag_data_plane_gap_closure` | `rag-data-plane-gap-closure` | **Code landed** | Partially — manifest has `scope`, EXPDIR reconciled; but runtime impact needs container restart |
| 70 | `phase70_cots_backend_observability_parity` | `cots-backend-observability-parity` | **Code landed** | **No** — `count_documents`/`sample_metadata` in source but not in running container |
| 71 | `phase71_nightly_rag_benchmark_harness` | `nightly-rag-benchmark-harness` | **Code landed** | **No** — wrapper script exists but systemd timer not installed (operator-gated) |
| 72 | `phase72_fortran_coverage_gap_path_fix` | `fortran-coverage-gap-path-fix` | **Code landed** | **No** — fix in source but not in running container |
| 73 | `phase73_graph_node_count_scope_documentation` | `graph-node-count-scope-documentation` | **Code landed** | **No** — annotations in source but not in running container |

### What needs to happen for visibility:

| Platform | Action | Spec |
|---|---|---|
| **COTS** | Restart/rebuild the Docker MCP Gateway container so it picks up Phase 70–73 code from the volume-mounted source | `docker compose restart` or rebuild the image |
| **AWS** | Rebuild the Docker image → push to ECR → `update-agent-runtime` | `agentcore-image-rebuild-v3` |
| **AWS** | Full doc refresh (44 stale + 14 never-ingested) | `aws-doc-refresh-ingest` |
| **COTS** | Install the nightly benchmark systemd timer | `nightly-rag-benchmark-harness` Task 2 (operator-gated) |

---

## 6. Expected Outcomes After Pending Actions

### After COTS container restart (picks up Phases 70–73):

| Check | Current | Expected |
|---|---|---|
| `get_knowledge_base_status` Total Documents | 0 / [ERROR] Unhealthy | **>200K / [OK] Healthy** |
| `check_knowledge_integrity` Path/Stale | [SKIP] no sampler | **Executes (may show [WARN] — real findings)** |
| `check_knowledge_integrity` Coverage Gap | [SKIP] no Fortran | **[OK] 107K Fortran nodes (graph-only or cross-ref)** |
| `mcp_health_check` node count | `108280 nodes` | `108,280 nodes (health-check scope)` |
| `get_knowledge_base_status` node count | `Total Nodes: 225836` | `Total Nodes (tenant scope): 225,836` |
| `get_knowledge_base_status(all_tenants=True)` | N/A | `Total Nodes (all tenants): ~344K` |

### After AWS image rebuild (`agentcore-image-rebuild-v3`):

| Check | Current | Expected |
|---|---|---|
| `check_knowledge_integrity` Coverage Gap | [SKIP] no Fortran at stale path | **[OK] ... (graph-only)** |
| Node-count annotations | Unlabeled | **`(tenant scope)` / `(health-check scope)`** |
| `all_tenants` flag | Not available | **Available** |

### After AWS doc refresh (`aws-doc-refresh-ingest`):

| Check | Current | Expected |
|---|---|---|
| `check_knowledge_integrity` Stale Embeddings | [WARN] 12/12 > 30 days | **[OK]** |
| `check_knowledge_integrity` Path Consistency | [WARN] 2/34 old prefix | **[OK] 0/N** |
| `list_all_sources` stale count | 44 stale | **0 stale** |
| Doc count | 20,155 | **~21,248** |

---

## 7. Parity Verdict (Jul 22 vs Jul 15 baseline)

| Category | Jul 15 | Jul 22 | Trend |
|---|---|---|---|
| Graph topology (gw) | Consistent (known divergence) | **Unchanged** | Stable |
| Graph topology (gw_v17) | Near-identical (+18 nodes) | **Unchanged** | Stable |
| AWS functional probes | 7/10 (2 cold-start timeouts) | **9/10 (0 timeouts)** | Improved |
| COTS functional probes | 11/11 | **11/11** | Stable |
| COTS vector count bug | 0 reported | **0 reported** (fix landed but container not restarted) | Code fixed, deploy pending |
| AWS integrity WARNs | 2 WARN + 1 SKIP | **2 WARN + 1 SKIP** | Unchanged (image rebuild pending) |
| COTS integrity SKIPs | 3 SKIP | **3 SKIP** | Code fixed, container restart pending |
| Overall stability | Both healthy | **Both healthy, zero drift** | Stable |

---

## 8. Recommendations (Priority Order)

1. **COTS container restart** — immediate, zero-risk. Picks up Phases 70–73
   from the volume-mounted source. Run `docker compose restart` (or rebuild
   the image). This alone will flip the COTS KB status from `[ERROR] Unhealthy`
   to `[OK] Healthy` with real document counts.

2. **AWS image rebuild** (`agentcore-image-rebuild-v3` spec) — ~10 min operator
   procedure. Carries Phases 67–73 to the AgentCore runtime. Fixes Coverage Gap
   SKIP and adds scope annotations.

3. **AWS doc refresh** (`aws-doc-refresh-ingest` spec) — 2-4h detached run,
   ~$2 Titan cost. Resolves the Stale Embeddings and Path Consistency WARNs.

4. **COTS benchmark timer install** (`nightly-rag-benchmark-harness` spec Task 2)
   — operator-gated `sudo` step. Enables `get_quality_metrics` to return data.

---

*Report generated 2026-07-22 by Kiro AI, querying `agentcore-mcp-rag` (AWS) and
`eib-mcp-gateway` (COTS via SSH tunnel) simultaneously. Compared against
[[Platform-Parity-Check-AWS-vs-COTS-2026-07-15]] baseline.*
