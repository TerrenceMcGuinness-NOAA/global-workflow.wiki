# `jgfs_atmos_atmanlprod.ecf` (GFS v17) — Purpose and Deep-Dive Analysis

**Branch / tenant:** `dev/gfs.v17` (`gw_v17`)
**Status:** SKIPPED — Script not present on disk in this v17 build.
**Analysis date:** 2026-06-11

---

## Summary

`jgfs_atmos_atmanlprod.ecf` is listed in the v17 ECF script manifest but **does not exist on disk** in the current `dev/gfs.v17` worktree. This script traditionally runs UPP on the analysis to produce GRIB2 products from the atmospheric analysis fields. In v17, this functionality appears to be handled by `jgfs_atmos_analupp.ecf` (which calls `JGLOBAL_ATMOS_UPP` with `UPP_RUN='analysis'`).

---

## Notes

- No file matching `*atmanlprod*` exists in the ECF scripts directory.
- The equivalent functionality is `jgfs_atmos_analupp.ecf` → `JGLOBAL_ATMOS_UPP` (UPP_RUN=analysis).
- Name may have changed between the list creation and the current v17 state.
