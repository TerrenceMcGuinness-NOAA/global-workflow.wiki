## 🧪 CTest Framework Documentation

The CTest framework provides self-contained test cases for validating individual workflow components. Each test creates an isolated environment with staged inputs from nightly stable baseline runs, enabling independent testing and validation.

### C48 Atmosphere-Only Tests
- [[C48_ATM-gfs_fcst_seg0]] - 120-hour deterministic forecast validation (209 output files)
- [[C48_ATM-gfs_atmos_prod_f000-f002]] - Atmosphere product generation test (f000, f001, f002)

### C48 Coupled System Tests (S2SW)
- [[C48_S2SW-gfs_fcst_seg0]] - 48-hour coupled atmosphere-ocean-ice-wave forecast
- [[C48_S2SW-gfs_ocean_prod_f006]] - Ocean product generation at forecast hour 6
- [[C48_S2SW-gfs_ice_prod_f006]] - Ice product generation at forecast hour 6

### C48 Ensemble Tests (GEFS)
- [[C48_S2SWA_gefs-gefs_fcst_mem001_seg0]] - GEFS ensemble member 001 coupled forecast (48-hour segment)

**Framework Features:**
- Self-contained test environments with isolated EXPDIR
- Input staging from `STAGED_CTESTS` (stable nightly runs)
- Consistent naming convention: `CASE-JOB.yaml`
- Comprehensive validation with input/output file verification