# `jgdas_wave_postpnt.ecf` (GFS v17) — Purpose and Deep-Dive Analysis

**Branch / tenant:** `dev/gfs.v17` (`gw_v17`)
**Path:** `ecf/scripts/gdas/product/wave/jgdas_wave_postpnt.ecf`
**Analysis date:** 2026-06-11

---

## Summary

GDAS counterpart of `jgfs_wave_postpnt.ecf`. Generates wave station/point spectral + bulletin output from GDAS 9-hour WW3 forecast. Uses same shared `JGLOBAL_WAVE_POST_PNT` J-Job.

## Resources

| Field | Value |
|-------|-------|
| PBS | 1 node, 40 cpus, 35-min wall, shared |
| Modules | `load_modules.sh ufswm` |
| J-Job | `JGLOBAL_WAVE_POST_PNT` (shared) |

## Key differences from GFS counterpart

- Same resources and walltime as GFS (station processing time doesn't scale with forecast length as much).
- Same shared J-Job with `DOSPC_WAV/DOBLL_WAV/DOBNDPNT_WAV` flags set by the J-Job.
- Fewer forecast hours processed.

---

## Sources

- On-disk v17: `ecf/scripts/gdas/product/wave/jgdas_wave_postpnt.ecf`.
