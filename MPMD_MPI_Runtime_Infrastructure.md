# MPMD & MPI Runtime Infrastructure in Global-Workflow

**Document Version:** 1.0  
**Date:** January 30, 2026  
**Authors:** MCP/RAG Analysis System  
**Repository:** NOAA-EMC/global-workflow

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Architecture Overview](#architecture-overview)
3. [Core MPMD Script](#core-mpmd-script-ushrun_mpmdsh)
4. [HPC Platform Configurations](#hpc-platform-configurations)
5. [MPI Runtime Environment Details](#mpi-runtime-environment-details)
6. [Job Resource Configuration Chain](#job-resource-configuration-chain)
7. [MPMD Use Cases](#mpmd-use-cases-in-global-workflow)
8. [Network Fabric and Interconnect](#network-fabric-and-interconnect)
9. [MPI Tuning Parameters](#mpi-tuning-parameters)
10. [Command File Format Transformation](#command-file-format-transformation)
11. [Troubleshooting Guide](#troubleshooting-guide)

---

## Executive Summary

The Global Workflow implements a sophisticated **Multi-Program Multiple-Data (MPMD)** execution framework that enables parallel execution of heterogeneous tasks across diverse HPC platforms. This infrastructure abstracts away platform-specific MPI implementations, allowing identical workflow scripts to run on Slurm-based R&D systems (Hera, Hercules, Orion, Gaea) and PBS-based production systems (WCOSS2) without modification.

### Key Capabilities

- **Platform Abstraction**: Single codebase supports 11+ HPC platforms
- **Dual Launcher Support**: Slurm `srun --multi-prog` and PBS `mpiexec cfp`
- **Dynamic Resource Binding**: Automatic thread/task configuration per job step
- **Fault Tolerance**: Per-rank output capture for debugging failed tasks

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Global Workflow MPI Architecture                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   Job Script (ex*.sh)                                                       │
│        │                                                                     │
│        ▼                                                                     │
│   ┌─────────────────┐     ┌──────────────────┐     ┌──────────────────────┐ │
│   │ config.resources│────►│   ${MACHINE}.env │────►│ run_mpmd.sh          │ │
│   │ (ntasks, nodes) │     │ (launcher, opts) │     │ (CFP orchestration)  │ │
│   └─────────────────┘     └──────────────────┘     └──────────────────────┘ │
│                                    │                         │              │
│                                    ▼                         ▼              │
│                           ┌───────────────────────────────────────────────┐ │
│                           │        MPI Runtime Layer                      │ │
│                           ├───────────────────────────────────────────────┤ │
│                           │  Slurm → srun --multi-prog                    │ │
│                           │  PBS   → mpiexec cfp                          │ │
│                           └───────────────────────────────────────────────┘ │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Component Hierarchy

```
global-workflow/
├── ush/
│   └── run_mpmd.sh              # Core MPMD orchestration script
├── env/
│   ├── HERA.env                 # Hera MPI configuration
│   ├── HERCULES.env             # Hercules MPI configuration
│   ├── ORION.env                # Orion MPI configuration
│   ├── URSA.env                 # Ursa MPI configuration
│   ├── WCOSS2.env               # WCOSS2 MPI configuration (production)
│   ├── GAEAC5.env               # Gaea C5 MPI configuration
│   ├── GAEAC6.env               # Gaea C6 MPI configuration
│   ├── AWSPW.env                # AWS ParallelWorks configuration
│   ├── AZUREPW.env              # Azure ParallelWorks configuration
│   ├── GOOGLEPW.env             # Google Cloud ParallelWorks configuration
│   └── CONTAINER.env            # Container environment
├── dev/
│   ├── parm/config/
│   │   └── gfs/
│   │       ├── config.resources          # Base resource definitions
│   │       ├── config.resources.HERA     # Hera overrides
│   │       ├── config.resources.WCOSS2   # WCOSS2 overrides
│   │       └── ...
│   └── workflow/
│       ├── hosts.py                      # Python Host class
│       └── hosts/
│           ├── hera.yaml                 # Hera host configuration
│           ├── wcoss2.yaml               # WCOSS2 host configuration
│           └── ...
└── modulefiles/
    ├── gw_run.hera.lua           # Hera runtime modules
    ├── gw_run.wcoss2.lua         # WCOSS2 runtime modules
    └── ...
```

---

## Core MPMD Script: `ush/run_mpmd.sh`

The `run_mpmd.sh` script is the central orchestrator for MPMD execution. It provides a unified interface that adapts to the underlying MPI implementation.

### Script Location

```
ush/run_mpmd.sh
```

### Author

Rahul Mahajan (NCEP/EMC)

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `USE_CFP` | Enable MPMD mode (`YES`) or serial (`NO`) | `NO` |
| `launcher` | MPI launcher command | Empty (serial) |
| `mpmd_opt` | Launcher-specific MPMD options | Empty |
| `DATA` | Working directory for temporary files | Required |

### Execution Flow

```bash
#!/usr/bin/env bash
# Simplified logic flow

cmdfile=$1

# Serial fallback if CFP disabled
if [[ "${USE_CFP:-}" != "YES" ]]; then
    bash "${cmdfile}"
    exit $?
fi

# Force single-threaded for MPMD
export OMP_NUM_THREADS=1
nprocs=$(wc -l < "${cmdfile}")

if [[ "${launcher:-}" =~ ^srun.* ]]; then
    # SLURM: Prepend rank numbers
    nm=0
    while IFS= read -r line; do
        echo "${nm} ${line}" >> "${mpmd_cmdfile}"
        ((nm++))
    done < "${cmdfile}"
    ${launcher} ${mpmd_opt} -n ${nprocs} "${mpmd_cmdfile}"

elif [[ "${launcher:-}" =~ ^mpiexec.* ]]; then
    # PBS: Wrap with output redirection
    echo "#!/bin/bash" > "${mpmd_cmdfile}"
    nm=0
    while IFS= read -r line; do
        echo "${line} > mpmd.${nm}.out 2>&1" >> "${mpmd_cmdfile}"
        ((nm++))
    done < "${cmdfile}"
    chmod 755 "${mpmd_cmdfile}"
    ${launcher} -np ${nprocs} ${mpmd_opt} "${mpmd_cmdfile}"

else
    # Unsupported launcher: fall back to serial
    bash "${cmdfile}"
fi
```

---

## HPC Platform Configurations

### Platform Matrix

| Platform | Scheduler | MPI Library | Launcher Command | MPMD Options | CFP Support |
|----------|-----------|-------------|------------------|--------------|-------------|
| **WCOSS2** | PBS Pro | Cray MPICH | `mpiexec -l` | `--cpu-bind verbose,core cfp` | ✅ Native |
| **Hera** | Slurm | Intel MPI | `srun -l --export=ALL --hint=nomultithread` | `--multi-prog --output=mpmd.%j.%t.out` | ❌ |
| **Hercules** | Slurm | Intel MPI | `srun -l --export=ALL --hint=nomultithread` | `--multi-prog --output=mpmd.%j.%t.out` | ❌ |
| **Orion** | Slurm | Intel MPI | `srun -l --export=ALL --hint=nomultithread` | `--multi-prog --output=mpmd.%j.%t.out` | ❌ |
| **Ursa** | Slurm | Intel MPI | `srun -l --export=ALL --hint=nomultithread` | `--multi-prog --output=mpmd.%j.%t.out` | ❌ |
| **Gaea C5** | Slurm | Cray MPICH | `srun -l --export=ALL --distribution=block:block` | `--multi-prog --output=mpmd.%j.%t.out` | ❌ |
| **Gaea C6** | Slurm | Cray MPICH | `srun -l --export=ALL --distribution=block:block` | `--multi-prog --output=mpmd.%j.%t.out` | ❌ |
| **AWS PW** | Slurm | PMI2 | `srun -l --export=ALL --hint=nomultithread --mpi=pmi2` | `--multi-prog --output=mpmd.%j.%t.out` | ❌ |
| **Azure PW** | Slurm | PMI2 | `srun -l --export=ALL --hint=nomultithread` | `--multi-prog --output=mpmd.%j.%t.out` | ❌ |
| **Google PW** | Slurm | PMI2 | `srun -l --export=ALL --hint=nomultithread` | `--multi-prog --output=mpmd.%j.%t.out` | ❌ |

### Supported Resolutions by Platform

All Tier 1 and Tier 2 platforms support:
- C1152 (13 km)
- C768 (25 km)
- C384 (50 km)
- C192 (100 km)
- C96 (200 km)
- C48 (400 km)

---

## MPI Runtime Environment Details

### WCOSS2 (NCO Production)

**File:** `env/WCOSS2.env`

```bash
export launcher="mpiexec -l"
export mpmd_opt="--cpu-bind verbose,core cfp"
```

**Module Stack:** (`modulefiles/gw_run.wcoss2.lua`)

```lua
load("PrgEnv-intel")      -- Intel programming environment
load("craype")            -- Cray programming environment
load("intel")             -- Intel compilers
load("cray-mpich")        -- Cray MPI implementation
load("cray-pals")         -- Parallel Application Launch Service
load("cfp")               -- Coupled Framework Parallelism
setenv("USE_CFP","YES")   -- Enable CFP by default
```

**Key MPI Tuning:**

```bash
export OMP_PLACES=cores
export OMP_STACKSIZE=1G
export FI_OFI_RXM_SAR_LIMIT=3145728
export MPICH_MPIIO_HINTS="*:romio_cb_write=enable"
export FI_OFI_RXM_RX_SIZE=40000
export FI_OFI_RXM_TX_SIZE=40000
```

### Hera (NOAA RDHPCS)

**File:** `env/HERA.env`

```bash
export launcher="srun -l --export=ALL --hint=nomultithread"
export mpmd_opt="--multi-prog --output=mpmd.%j.%t.out"
```

**Key MPI Tuning:**

```bash
export MPI_BUFS_PER_PROC=2048
export MPI_BUFS_PER_HOST=2048
export MPI_GROUP_MAX=256
export MPI_MEMMAP_OFF=1
export MP_STDOUTMODE="ORDERED"
export KMP_AFFINITY=scatter
export OMP_STACKSIZE=2048000
export I_MPI_EXTRA_FILESYSTEM=1
export I_MPI_EXTRA_FILESYSTEM_LIST=lustre
```

### Hercules (MSU HPC)

**File:** `env/HERCULES.env`

```bash
export launcher="srun -l --export=ALL --hint=nomultithread"
export mpmd_opt="--multi-prog --output=mpmd.%j.%t.out"
```

Identical MPI tuning to Hera with Intel MPI optimizations for Lustre filesystem.

### Gaea C6 (RDHPCS Cray)

**File:** `env/GAEAC6.env`

```bash
export launcher="srun -l --export=ALL --distribution=block:block"
export mpmd_opt="--multi-prog --output=mpmd.%j.%t.out"

# Cray Slingshot tuning
export FI_CXI_RX_MATCH_MODE=hybrid
# For large jobs with collective issues:
# export FI_CXI_RX_MATCH_MODE=software
```

### AWS ParallelWorks (Cloud)

**File:** `env/AWSPW.env`

```bash
export launcher="srun -l --export=ALL --hint=nomultithread --mpi=pmi2"
export mpmd_opt="--multi-prog --output=mpmd.%j.%t.out"
```

Note the `--mpi=pmi2` flag for PMI2 process management on cloud Slurm clusters.

---

## Job Resource Configuration Chain

### Three-Level Configuration

1. **Base Resources** (`dev/parm/config/gfs/config.resources`)
2. **Platform Overrides** (`dev/parm/config/gfs/config.resources.${MACHINE}`)
3. **Environment Binding** (`env/${MACHINE}.env`)

### Resource Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `ntasks` | Total MPI tasks | 480 |
| `tasks_per_node` | Tasks per compute node | 40 |
| `max_tasks_per_node` | Maximum tasks per node (hardware) | 40 |
| `threads_per_task` | OpenMP threads per MPI task | 1 |
| `memory` | Memory requirement | "96GB" |

### APRUN Variables by Job Step

| Step | APRUN Variable | Typical Configuration |
|------|----------------|----------------------|
| `fcst` | `APRUN_UFS` | `${launcher} -n ${ufs_ntasks}` |
| `anal` | `APRUN_GSI` | `${APRUN_default} --cpus-per-task=${NTHREADS_GSI}` |
| `eupd` | `APRUN_ENKF` | `${launcher} -n ${ntasks_enkf} --cpus-per-task=${NTHREADS_ENKF}` |
| `upp` | `APRUN_UPP` | `${APRUN_default} --cpus-per-task=${NTHREADS_UPP}` |
| CFP jobs | `APRUNCFP` | `${launcher} -n $ncmd ${mpmd_opt}` |

### Example: Hera C384 Analysis Configuration

```bash
# config.resources.HERA
case ${step} in
  "anal")
    export ntasks=270
    export threads_per_task=8
    export tasks_per_node=$(( max_tasks_per_node / threads_per_task ))
    ;;
esac

# HERA.env
export NTHREADS_GSI=${NTHREADSmax}
export APRUN_GSI="${APRUN_default} --cpus-per-task=${NTHREADS_GSI}"
# Result: srun -l --export=ALL --hint=nomultithread -n 270 --cpus-per-task=8
```

---

## MPMD Use Cases in Global-Workflow

### Scripts Using MPMD

| Script | MPMD Purpose | Parallel Tasks |
|--------|--------------|----------------|
| `exglobal_atmos_analysis.sh` | GSI observation processing | Multiple obs types |
| `exglobal_diag.sh` | Diagnostic file generation | Parallel file I/O |
| `exgdas_atmos_chgres_forenkf.sh` | EnKF regridding | Per-member regrid |
| `exglobal_atmos_ensstat.sh` | Ensemble statistics | Parallel stat calc |
| `exgfs_wave_init.sh` | Wave grid definition | Multiple wave grids |
| `exgfs_wave_prep.sh` | Wave boundary prep | Current generation |
| `exgfs_wave_post_gridded_sbs.sh` | Wave post-processing | Grid output |
| `exgfs_wave_post_pnt.sh` | Point output processing | Spectral extraction |
| `exglobal_atmos_products.sh` | GRIB2 products | Parallel wgrib2 |

### Example: Wave Initialization MPMD

```bash
# exgfs_wave_init.sh
for grdID in ${wavegrids}; do
    echo "${USHgfs}/wave_grid_moddef.sh ${grdID}" >> mpmd_script
done

"${USHgfs}/run_mpmd.sh" "${DATA}/mpmd_script"
```

### Example: Atmospheric Products MPMD

```bash
# exglobal_atmos_products.sh
export USE_CFP="YES"

# Break tmpfile into processor-specific chunks
split -n "l/${nprocs}" -d "${tmpfile}" "${DATA}/cmdfile_"

# Run with MPMD
"${USHgfs}/run_mpmd.sh" "${DATA}/cmdfile"
```

---

## Network Fabric and Interconnect

| Platform | Network Fabric | Bandwidth | MPI Transport |
|----------|---------------|-----------|---------------|
| **WCOSS2** | HPE Slingshot | 200 Gb/s | Cray MPICH/libfabric |
| **Hera** | InfiniBand HDR | 200 Gb/s | Intel MPI/Verbs |
| **Hercules** | InfiniBand | 100 Gb/s | Intel MPI/Verbs |
| **Orion** | InfiniBand | 100 Gb/s | Intel MPI/Verbs |
| **Gaea C5/C6** | Slingshot 11 | 200 Gb/s | Cray MPICH/CXI |
| **AWS PW** | EFA | 100-400 Gb/s | PMI2/libfabric |

### Filesystem Integration

| Platform | Parallel Filesystem | MPI I/O Tuning |
|----------|---------------------|----------------|
| WCOSS2 | GPFS | `romio_cb_write=enable` |
| Hera | Lustre | `I_MPI_EXTRA_FILESYSTEM_LIST=lustre` |
| Hercules | Lustre | `I_MPI_EXTRA_FILESYSTEM_LIST=lustre` |
| Gaea | Lustre | `FI_CXI_RX_MATCH_MODE=hybrid` |

---

## MPI Tuning Parameters

### Intel MPI (Hera, Hercules, Orion)

```bash
# GSI-specific bug workaround
export I_MPI_ADJUST_ALLREDUCE=5

# MKL threading
export MKL_NUM_THREADS=4
export MKL_CBWR=AUTO

# Buffer tuning
export MPI_BUFS_PER_PROC=2048
export MPI_BUFS_PER_HOST=2048
export MPI_GROUP_MAX=256
```

### Cray MPICH (WCOSS2, Gaea)

```bash
# Thread placement
export OMP_PLACES=cores
export OMP_STACKSIZE=1G

# libfabric tuning
export FI_OFI_RXM_SAR_LIMIT=3145728
export FI_OFI_RXM_RX_SIZE=40000
export FI_OFI_RXM_TX_SIZE=40000

# Collective I/O
export MPICH_MPIIO_HINTS="*:romio_cb_write=enable"
```

### Stack Size Configuration

```bash
# All platforms
ulimit -s unlimited

# OpenMP stack
export OMP_STACKSIZE=2048000   # Hera/Hercules
export OMP_STACKSIZE=1G        # WCOSS2
export OMP_STACKSIZE=2048M     # Forecast jobs
```

---

## Command File Format Transformation

### Input Format (Generic)

```
/path/to/command1 arg1 arg2
/path/to/command2 arg1 arg2
/path/to/command3 arg1 arg2
```

### Slurm `--multi-prog` Format

```
0 /path/to/command1 arg1 arg2
1 /path/to/command2 arg1 arg2
2 /path/to/command3 arg1 arg2
```

Each line prefix indicates the MPI rank that executes that command.

### PBS `cfp` Format

```bash
#!/bin/bash
/path/to/command1 arg1 arg2 > mpmd.0.out 2>&1
/path/to/command2 arg1 arg2 > mpmd.1.out 2>&1
/path/to/command3 arg1 arg2 > mpmd.2.out 2>&1
```

Output is redirected per-rank for debugging.

---

## Troubleshooting Guide

### Common Issues

#### 1. MPMD Tasks Not Running in Parallel

**Symptom:** Tasks execute serially despite MPMD configuration

**Check:**
```bash
echo "USE_CFP=${USE_CFP}"
echo "launcher=${launcher}"
```

**Solution:** Ensure `USE_CFP=YES` is set and `launcher` is properly configured.

#### 2. Task Failures with No Output

**Symptom:** MPMD job fails but no error messages

**Check:** Look for per-rank output files:
```bash
ls -la mpmd.*.out
cat mpmd.0.out
```

#### 3. Memory Errors on MPMD Jobs

**Symptom:** `OOM killer` or memory allocation failures

**Solution:** Reduce tasks per node:
```bash
export tasks_per_node=20  # Instead of 40
```

#### 4. Slurm Multi-Prog Syntax Errors

**Symptom:** `Invalid job configuration`

**Check:** Ensure command file has no blank lines and correct format:
```bash
cat ${DATA}/mpmd_cmdfile
```

#### 5. CFP Not Found on WCOSS2

**Symptom:** `cfp: command not found`

**Solution:** Load the CFP module:
```bash
module load cfp
```

### Debug Mode

Enable verbose output:
```bash
export MPMD_DEBUG=1
set -x
"${USHgfs}/run_mpmd.sh" "${DATA}/cmdfile"
```

---

## References

- [Slurm Multi-Prog Documentation](https://slurm.schedmd.com/srun.html#OPT_multi-prog)
- [Cray MPICH Documentation](https://support.hpe.com/hpesc/public/docDisplay?docId=a00117172en_us)
- [Intel MPI Reference](https://www.intel.com/content/www/us/en/docs/mpi-library/developer-reference-linux/2021-6/overview.html)
- [NOAA RDHPCS User Guide](https://rdhpcs-common-docs.rdhpcs.noaa.gov/)

---

## Appendix A: Complete Environment File Reference

### HERA.env Key Settings

```bash
export launcher="srun -l --export=ALL --hint=nomultithread"
export mpmd_opt="--multi-prog --output=mpmd.%j.%t.out"
export OMP_STACKSIZE=2048000
export NTHSTACK=1024000000
```

### WCOSS2.env Key Settings

```bash
export launcher="mpiexec -l"
export mpmd_opt="--cpu-bind verbose,core cfp"
```

### GAEAC6.env Key Settings

```bash
export launcher="srun -l --export=ALL --distribution=block:block"
export mpmd_opt="--multi-prog --output=mpmd.%j.%t.out"
export FI_CXI_RX_MATCH_MODE=hybrid
```

---

## Appendix B: Host YAML Configuration

### hera.yaml

```yaml
SCHEDULER: slurm
QUEUE: batch
PARTITION_BATCH: hera
PARTITION_SERVICE: service
SUPPORTED_RESOLUTIONS: ['C1152', 'C768', 'C384', 'C192', 'C96', 'C48']
```

### wcoss2.yaml

```yaml
SCHEDULER: pbspro
QUEUE: 'dev'
QUEUE_SERVICE: 'dev_transfer'
SUPPORTED_RESOLUTIONS: ['C1152', 'C768', 'C384', 'C192', 'C96', 'C48']
```

---

*Document generated by MCP/RAG Analysis System*  
*Last updated: January 30, 2026*
