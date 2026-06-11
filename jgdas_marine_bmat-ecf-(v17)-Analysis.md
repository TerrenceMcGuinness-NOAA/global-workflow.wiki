# `jgdas_marine_bmat.ecf` (GFS v17) — Purpose and Deep-Dive Analysis

**Branch / tenant:** `dev/gfs.v17` (`gw_v17`)
**Path:** `ecf/scripts/gdas/analysis/marine/jgdas_marine_bmat.ecf`
**Analysis date:** 2026-06-11

---

## Summary

GDAS counterpart of `jgfs_marine_bmat.ecf`. Computes the marine B-matrix for the GDAS cycle. Same heavy resources as GFS version.

## Resources: 8 nodes, 64 cpus/node = 512 ranks, 500 GB/node, exclusive, 30-min wall
## Modules: `ufsda` | J-Job: `JGLOBAL_MARINE_BMAT` (shared)

---

## Sources

- On-disk v17: `ecf/scripts/gdas/analysis/marine/jgdas_marine_bmat.ecf`.
