# `jgdas_atmos_analdiag.ecf` (GFS v17) — Deep-Dive Analysis

**Path:** `ecf/scripts/gdas/analysis/atmos/jgdas_atmos_analdiag.ecf` | **Date:** 2026-06-11

## Summary
GDAS analysis diagnostics — creates NetCDF diagnostic files (cnvstat, radstat, ozstat) from the GSI analysis. GDAS-specific (GFS does not run analdiag separately). Calls `JGLOBAL_ATMOS_ANALYSIS_DIAG`.

## Resources: 1 node, 128 cpus, 48 GB, 15 min | Modules: `gsi`
## J-Job: `JGLOBAL_ATMOS_ANALYSIS_DIAG` | Rocoto: `analdiag.sh`
