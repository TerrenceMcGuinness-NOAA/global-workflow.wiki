# `jgdas_atmos_product_master.ecf` (GFS v17) — Deep-Dive Analysis

**Path:** `ecf/scripts/gdas/product/atmos/product/jgdas_atmos_product_master.ecf` | **Date:** 2026-06-11

## Summary
GDAS atmospheric product generation — per-hour `_master` template producing standard GRIB2 products from GDAS forecast output. Same shared `JGLOBAL_ATMOS_PRODUCTS` J-Job as GFS.

## Resources: 1 node, 24 cpus, exclusive, 1.5-hr wall | Modules: `run`
## J-Job: `JGLOBAL_ATMOS_PRODUCTS` (shared) | Template: `_master` per forecast hour
## Key exports: `WGF`, `FHR`, `FHR_LIST`, `FORECAST_HOUR`, `COMPONENT`

GDAS produces products for f000-f009 (vs GFS f000-f384).
