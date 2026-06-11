# `jenkfgdas_echgres.ecf` (GFS v17) — Deep-Dive Analysis

**Path:** `ecf/scripts/enkfgdas/analysis/create/jenkfgdas_change_res_ens.ecf` | **Date:** 2026-06-11
**Note:** Renamed from `echgres` to `change_res_ens` in v17.

## Summary
EnKF change resolution (ECHGRES) — runs `chgres_cube` on the full-resolution deterministic forecast to regrid it to the ensemble resolution for EnKF recentering. Prerequisite for the ECEN step.

## Resources: (moderate — single chgres operation)
## Modules: `gsi` or `run` | J-Job: EnKF chgres J-Job
