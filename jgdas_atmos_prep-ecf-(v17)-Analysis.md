# `jgdas_atmos_prep.ecf` (GFS v17) — Deep-Dive Analysis

**Path:** `ecf/scripts/gdas/prep/atmos/jgdas_atmos_prep.ecf` | **Date:** 2026-06-11

## Summary
GDAS atmospheric observation prep. Same structure as GFS prep — calls `prep.sh` Rocoto card directly (not a J-Job). Processes observations for the GDAS analysis cycle.

## Resources: 3 nodes, 5 mpi/node, 480 GB/node, exclusive, 30 min
## Modules: `run` | Calls: `dev/job_cards/rocoto/prep.sh` (directly)
