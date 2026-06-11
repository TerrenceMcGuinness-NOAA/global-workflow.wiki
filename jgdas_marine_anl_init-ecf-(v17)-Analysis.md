# `jgdas_marine_anl_init.ecf` (GFS v17) — Purpose and Deep-Dive Analysis

**Branch / tenant:** `dev/gfs.v17` (`gw_v17`)
**Path:** `ecf/scripts/gdas/analysis/marine/jgdas_marine_anal_init.ecf`
**Analysis date:** 2026-06-11

---

## Summary

GDAS counterpart of `jgfs_marine_anl_init.ecf`. Initializes the marine DA for the GDAS cycle. Same `JGLOBAL_MARINE_ANALYSIS_INITIALIZE` J-Job. GDAS marine analysis runs every 6 hours (vs GFS every 6 hours too — same cadence for marine DA).

## Resources: 1 node, 128 cpus, 24 GB, 10-min wall | Modules: `ufsda`
## J-Job: `JGLOBAL_MARINE_ANALYSIS_INITIALIZE` (shared)

---

## Sources

- On-disk v17: `ecf/scripts/gdas/analysis/marine/jgdas_marine_anal_init.ecf`.
