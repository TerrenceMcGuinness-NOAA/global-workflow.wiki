# `jgfs_atmos_awips_20km_1p0_master.ecf` (GFS v17) — Purpose and Deep-Dive Analysis

**Branch / tenant:** `dev/gfs.v17` (`gw_v17`)
**Path:** `ecf/scripts/gfs/product/atmos/awips_20km_1p0/jgfs_atmos_awips_20km_1p0_master.ecf`
**Analysis date:** 2026-06-11

---

## Summary

`jgfs_atmos_awips_20km_1p0_master.ecf` is the **NCO production ecFlow task template** that generates **AWIPS-compatible atmospheric gridded products** on the 20-km and 1.0-degree grids for NWS forecast office distribution. Per-hour `_master` template. Calls `JGFS_ATMOS_AWIPS_20KM_1P0DEG`.

---

## 1. Resources & Configuration

| Field | Value |
|-------|-------|
| PBS resources | 1 node, 24 mpiprocs/cpus, **exclusive host**, 1.5-hour wall |
| Modules | `load_modules.sh run` |
| J-Job | `JGFS_ATMOS_AWIPS_20KM_1P0DEG` |
| Template | `_master` (per forecast hour) |
| Key exports | `WGF`, `FHR`, `FHR_LIST`, `fcsthr` |
| Rocoto | `awips_20km_1p0deg.sh` |

---

## 2. v17-specific notes

- **Per-hour template**: generates AWIPS products per forecast hour.
- **Exclusive host**: needs full-node compute for AWIPS grid regridding.
- **24 cpus**: parallel AWIPS product generation across multiple grids.
- **1.5-hour walltime**: extended for comprehensive grid set processing.
- **NWS AWIPS distribution**: products go to NWS field offices via AWIPS.

---

## Sources

- On-disk v17: `ecf/scripts/gfs/product/atmos/awips_20km_1p0/jgfs_atmos_awips_20km_1p0_master.ecf`.
