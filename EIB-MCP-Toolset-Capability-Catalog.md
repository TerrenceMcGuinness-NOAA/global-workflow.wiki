# EIB MCP Toolset — Capability Catalog

> **What this is:** the complete catalog of tools the EIB MCP-RAG server exposes to AI clients (VS Code Copilot, Copilot CLI, Claude, n8n) over the Model Context Protocol. Every tool listed here is callable, today, by any LLM connected to the `eib-mcp-gateway`.

**Server:** `global-workflow-unified-mcp v3.6.2` · **52 tools** across **8 modules**
**Backed by:** ChromaDB (85,995 documents · 6 collections) + Neo4j (5,174 nodes · 2.65 M relationships · 314 shell scripts · 2,724 environment variables)
**Updated:** April 27, 2026

---

## Why this toolset exists

Operational weather forecasting code — the NOAA Global Workflow, UFS Weather Model, JEDI, MOM6, CICE, WW3, GSI/EnKF — is **decades of Fortran, Python, and shell** spanning 30+ repositories, 40+ HPC platforms, and a coding standard (NCO EE2) that takes new developers months to internalize. A modern LLM is brilliant at reasoning *if* you can hand it the right context. Without help, it can only guess at file paths, hallucinate function names, and miss cross-language call chains entirely.

**The EIB MCP toolset is the bridge.** It gives any connected LLM:

- **Code-graph traversal** (Neo4j) — "what calls `compute_forcing`?" returns the actual call chain across `.sh` → `.py` → `.f90` boundaries, not a guess.
- **Semantic + hybrid retrieval** (ChromaDB + graph) — "how does data assimilation cycling work?" returns ranked passages from official docs *and* the relevant code symbols, with citations.
- **Operational guardrails** — every answer can be EE2-compliance-checked, every refactor can be impact-scored, every diagnostic can be grounded in the actual graph instead of plausible-sounding fiction.
- **Stateful sessions (SDD)** — long-running multi-day work is tracked across conversations and survives server restarts.

### What a developer gets

| Without the toolset | With the toolset |
|---|---|
| LLM guesses at function names, file paths, env-var names | LLM **looks them up** in the live code graph |
| "Plausible" architectural explanations with no source | RAG-grounded answers with **document citations** |
| Misses cross-repo / cross-language call chains | `trace_full_execution_chain` walks Shell→Python→Fortran |
| Silent failures, missed regressions | `analyze_ee2_compliance`, `get_change_impact`, `run_unit_tests` gates |
| Re-explaining context every conversation | `start_sdd_session` / `get_sdd_session` resume in-flight work |
| Manual log triage | Failure-log recipe: graph tools ground every diagnosis |

**Bottom line:** the toolset turns a generalist LLM into a **junior NOAA EMC developer with photographic recall of every config, j-job, and submodule** — available to anyone with a connected client.

---

## Categorical Tool Catalog

### 1. Workflow Info — *"Tell me what's there"*
**3 tools · Filesystem only · No DB required**
Fast, dependency-free orientation queries — the LLM's first contact with the workflow.

| Tool | One-line value |
|------|----------------|
| `get_workflow_structure` | Top-down system architecture overview |
| `get_system_configs` | HPC platform configurations (Hera, WCOSS2, Orion, Hercules, Gaea) |
| `describe_component` | File-system component description (no DB lookups) |

---

### 2. Code Analysis — *"Show me the code graph"*
**6 tools · Neo4j-backed**
The deterministic backbone. Where semantic search can hallucinate, the graph cannot — every relationship is a verified edge from static analysis.

| Tool | One-line value |
|------|----------------|
| `analyze_code_structure` | AST-level analysis of any file (functions, imports, dependencies) |
| `find_dependencies` | Full upstream/downstream import graph for a target |
| `find_callers_callees` | Call-graph traversal — *"who calls this function?"* |
| `trace_execution_path` | Walk a starting function through its call chain |
| `trace_full_execution_chain` | **Cross-language**: Shell → Python → Fortran in one query |
| `find_env_dependencies` | Trace any environment variable across all 314 shell scripts |

**Killer capability:** cross-language tracing. Most code-graph tools stop at language boundaries. This one doesn't.

---

### 3. Semantic Search & RAG — *"Find me prior knowledge"*
**7 tools · ChromaDB + Neo4j hybrid**
The 85,995-document knowledge base — Global Workflow docs, EE2 standards, Rocoto, ecFlow, UFS WM, JEDI, MOM6, CICE, WW3, METplus, ESMF, NUOPC, CCPP, Spack — searched with hybrid semantic + graph re-ranking.

| Tool | One-line value |
|------|----------------|
| `search_documentation` | Hybrid semantic + graph search across all collections |
| `find_related_files` | Files with similar dependency profiles (graph-based vector similarity) |
| `explain_with_context` | RAG-grounded explanation with multi-source citations |
| `get_knowledge_base_status` | Collection inventory and document counts |
| `list_ingested_urls` | Every documentation URL the KB has ingested |
| `get_ingested_urls_array` | Same, as structured data for programmatic use |
| `check_knowledge_integrity` | Integrity sweep: orphans, stale embeddings, coverage gaps |

---

### 4. EE2 Compliance — *"Is this production-ready?"*
**5 tools · ChromaDB + Phase-2 anti-pattern catalog**
NCO EE2 standards encoded as runnable checks. Saves the multi-week "is this code ready for ops?" review cycle.

| Tool | One-line value |
|------|----------------|
| `search_ee2_standards` | Search the EE2 standards corpus |
| `analyze_ee2_compliance` | Compliance check on arbitrary code content |
| `generate_compliance_report` | Formatted, auditable compliance report |
| `scan_repository_compliance` | Bulk repository sweep with SME-corrected rules |
| `extract_code_for_analysis` | Pull out the snippets an LLM needs to reason about compliance |

---

### 5. Operational — *"How do we run this on $HPC?"*
**4 tools · ChromaDB-backed**
Operator's reference: HPC platform procedures, j-job inventory, component-level explanations.

| Tool | One-line value |
|------|----------------|
| `get_operational_guidance` | Best-practice procedures for Hera, WCOSS2, Orion, Hercules, Gaea |
| `explain_workflow_component` | Component explanation enriched with graph context |
| `list_job_scripts` | Categorized inventory of all j-jobs / ex-scripts / ush helpers |
| `get_job_details` | Full j-job detail: inputs, outputs, dependencies, env vars |

---

### 6. GraphRAG (GGSR + Hierarchical Communities) — *"Reason about the codebase"*
**9 tools · ChromaDB + Neo4j (combined)**
The advanced layer: **Graph-Guided Semantic Retrieval** plus **2,113 hierarchical-community summaries** (LLM-generated). Where the prior modules answer "what?", these answer "why?" and "what if?".

| Tool | One-line value |
|------|----------------|
| `get_code_context` | Full neighborhood + community summary for any symbol |
| `search_architecture` | Architecture-level semantic search over community summaries |
| `find_similar_code` | Vector similarity *enriched with graph relationships* |
| `get_change_impact` | **Blast-radius scoring** for a proposed change |
| `trace_data_flow` | Source-to-sink data flow tracing |
| `mark_as_modified` | Tag a file dirty in the active session (Neo4j-aware) |
| `get_session_context` | Aggregated view of the active refactoring session |
| `checkpoint_state` | Snapshot session state for recovery |
| `restore_checkpoint` | Roll back to a named checkpoint |

**Killer capability:** `get_change_impact` — before you touch `config.resources`, see every script, j-job, and submodule that will feel it.

---

### 7. GitHub Integration — *"What's happening upstream?"*
**4 tools · GitHub API**
Cross-repo awareness: issues, PRs, dependency graphs across the multi-repo ecosystem.

| Tool | One-line value |
|------|----------------|
| `search_issues` | Search issues across all workflow repositories |
| `get_pull_requests` | List/filter PRs by state, repo, etc. |
| `analyze_workflow_dependencies` | Cross-repo dependency analysis for a component |
| `analyze_repository_structure` | Multi-repo structural overview |

---

### 8. SDD Workflows — *"Track the work"*
**9 tools · Filesystem (JSONL audit log)**
Spec-Driven Development sessions: persistent across server restarts, resumable across conversations, full audit trail.

| Tool | One-line value |
|------|----------------|
| `list_sdd_workflows` | All known phase specs (currently 31+ phases) |
| `get_sdd_workflow` | Read a phase spec |
| `start_sdd_session` | Begin a tracked session |
| `record_sdd_step` | Log a step (tags: research / design / implement / configure / validate / document / ingest) |
| `get_sdd_session` | Resume an active session in a new conversation |
| `complete_sdd_session` | Archive session to history |
| `get_sdd_execution_history` | Browse past sessions |
| `validate_sdd_compliance` | Validate code against the SDD framework |
| `get_sdd_framework_status` | Framework metrics and status |

**Killer capability:** *"If it's not in the SDD, it doesn't get coded."* — turns an LLM into a disciplined, traceable contributor instead of a freelance refactorer.

---

### 9. Utility & Health — *"Is the platform trustworthy?"*
**5 tools · Built-in**
Always available. Run these *first* when starting any non-trivial task — a "no results" answer is only meaningful if you know the platform is healthy.

| Tool | One-line value |
|------|----------------|
| `get_server_info` | Server version + tool inventory |
| `mcp_health_check` | Empirical health validation across all 8 modules |
| `get_health_trend` | Health time-series with anomaly detection |
| `get_quality_metrics` | RAG quality benchmarks (P@5, MRR, coverage, latency) with regression detection |
| `run_unit_tests` | **Required pre-commit gate.** Vitest unit tests, no DB needed. |

---

## Summary by Category

| Category | Tools | Backed by | Strategic value |
|----------|:----:|---|---|
| Workflow Info | 3 | Filesystem | Zero-dependency orientation |
| Code Analysis | 6 | Neo4j | Deterministic code-graph traversal |
| Semantic Search & RAG | 7 | ChromaDB + Neo4j | 85K-doc hybrid retrieval |
| EE2 Compliance | 5 | ChromaDB | Production-readiness checks |
| Operational | 4 | ChromaDB | HPC platform expertise on tap |
| GraphRAG | 9 | ChromaDB + Neo4j | Architectural reasoning + change-impact |
| GitHub Integration | 4 | GitHub API | Cross-repo awareness |
| SDD Workflows | 9 | Filesystem | Persistent, auditable sessions |
| Utility & Health | 5 | Built-in | Trust + regression gating |
| **Total** | **52** | — | **A junior NOAA EMC developer in every editor** |

---

## Knowledge Base Snapshot (April 27, 2026)

**ChromaDB — 6 collections · 85,995 documents:**
- `code-with-context-v8-0-0` — 60,576 chunks (Fortran/Python/Shell)
- `global-workflow-docs-v8-0-0` — 22,498 chunks (35 documentation sources)
- `community-summaries` — 2,113 LLM-generated hierarchical summaries
- `jjobs-v8-0-0` — 700 j-job descriptions
- `ci-test-cases-v1-0-0` — 74 CI test cases
- `ee2-standards-v5-0-0-enhanced` — 34 EE2 standard sections

**Neo4j — 5,174 nodes · 2.65 M relationships:**
- 2,758 files · 2,012 functions · 54 classes · 350 modules
- 314 shell scripts · 89 J-Jobs · 2,724 environment variables
- 2.12 M `CALLS` · 380 K `USES` · 91 K `MEMBER_OF` · 7.5 K `DEPENDS_ON_ENV`

**RAG Quality:** P@5 = 0.71 · MRR = 0.93 · 93 % coverage · P95 latency 135 ms · No domain below B-

---

## How to Connect

Connected MCP clients see these tools automatically. Configuration lives in:
- `.vscode/mcp.json` (VS Code)
- `~/.docker/mcp/catalogs/eib-local.yaml` (Docker MCP Gateway, Streamable HTTP on `:18888`)

Native stdio mode and Docker Gateway mode both expose the **identical 52-tool surface**.

---

## See Also

- [[Home]] — wiki landing page
- [[SDD-Framework-Status-Report]] — phase-by-phase development history
- [[C48_S2SW-gfs_waveinit-Orion-srun-layout-Error-Analysis]] — example MCP-driven failure analysis
- [[C48_S2SW-gfs_waveinit-Orion-MCP-Tool-Effectiveness-Report]] — companion post-analysis of tool usage
- [[AWS-MCP-RAG-Migration-Executive-Overview]] — the ongoing port to AWS-native infrastructure
- `.github/instructions/eib-mcp-tools.instructions.md` (in `eib-mcp-rag-server` repo) — the canonical, machine-readable reference
