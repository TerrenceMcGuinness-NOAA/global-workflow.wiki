# `jgdas_wave_postsbs_master.ecf` (GFS v17) — Purpose and Deep-Dive Analysis

**Branch / tenant:** `dev/gfs.v17` (`gw_v17`)
**Path:** `ecf/scripts/gdas/product/wave/gridded/jgdas_wave_post_gridded_master.ecf`
**Note:** Renamed from `postsbs_master` to `post_gridded_master` in v17.
**Analysis date:** 2026-06-11

---

## Summary

GDAS counterpart of `jgfs_wave_postsbs_master.ecf`. Converts GDAS WW3 wave output to gridded GRIB2 per forecast hour. Per-hour `_master` template. Uses same shared `JGLOBAL_WAVE_POST_GRIDDED` J-Job.

## Resources

| Field | Value |
|-------|-------|
| PBS | 1 node, 128 cpus, 20 GB, **15-min wall** (vs GFS 1.5hr), shared |
| Modules | `load_modules.sh ufswm` |
| J-Job | `JGLOBAL_WAVE_POST_GRIDDED` (shared) |
| Template | `_master` (per forecast hour) |
| Exports | `WGF`, `FHR`, `FHR_LIST`, `FORECAST_HOUR`, `COMPONENT` |

## Key differences from GFS counterpart

- **15-min walltime** vs 1.5 hours — GDAS has only 9 forecast hours.
- Same resources (128 cpus, 20 GB) — same work per hour.
- Same shared J-Job.

---

## Sources

- On-disk v17: `ecf/scripts/gdas/product/wave/gridded/jgdas_wave_post_gridded_master.ecf`.
