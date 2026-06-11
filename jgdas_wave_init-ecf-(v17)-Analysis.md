# `jgdas_wave_init.ecf` (GFS v17) — Purpose and Deep-Dive Analysis

**Branch / tenant:** `dev/gfs.v17` (`gw_v17`)
**Path:** `ecf/scripts/gdas/init/wave/jgdas_wave_init.ecf`
**Analysis date:** 2026-06-11

---

## Summary

GDAS counterpart of `jgfs_wave_init.ecf`. Initializes WW3 grids for the GDAS coupled forecast. Same shared `JGLOBAL_WAVE_INIT` J-Job.

## Resources: 1 node, 128 cpus, 4 GB, 10-min wall | Modules: `ufswm`
## J-Job: `JGLOBAL_WAVE_INIT` (shared GFS/GDAS/EnKF)

---

## Sources

- On-disk v17: `ecf/scripts/gdas/init/wave/jgdas_wave_init.ecf`.
