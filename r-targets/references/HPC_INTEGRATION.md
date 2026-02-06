# HPC Integration

High-performance computing with targets and crew.

## Overview

The `crew` package enables distributed computing for targets:
- Auto-scaling workers
- Multiple backend support (local, SLURM, SGE, AWS Batch)
- Efficient task scheduling via `mirai`

## Basic Setup

### Local Parallel

```r
library(crew)

tar_option_set(
  controller = crew_controller_local(workers = 4)
)

# Workers launch automatically as needed
tar_make()
```

### Configuration Options

```r
crew_controller_local(
  workers = 4,           # Max simultaneous workers
  seconds_idle = 30,     # Shutdown after 30s idle
  tasks_max = Inf,       # Max tasks per worker
  seconds_wall = Inf     # Soft wall time
)
```

## SLURM Cluster

```r
library(crew.cluster)

tar_option_set(
  controller = crew_controller_slurm(
    workers = 10,
    seconds_idle = 300,
    options_cluster = crew_options_slurm(
      memory_gigabytes_required = 16,
      cpus_per_task = 4,
      time_minutes = 120,
      partition = "compute"
    )
  )
)
```

### SLURM Options

| Option | Description |
|--------|-------------|
| `memory_gigabytes_required` | Memory per job |
| `cpus_per_task` | CPU cores per job |
| `time_minutes` | Wall time limit |
| `partition` | SLURM partition |
| `log_output` | Output log directory |
| `log_error` | Error log directory |

## Sun Grid Engine (SGE)

```r
library(crew.cluster)

tar_option_set(
  controller = crew_controller_sge(
    workers = 20,
    options_cluster = crew_options_sge(
      memory_gigabytes_required = 8,
      cores = 2,
      script_lines = c(
        "module load R/4.3.0",
        "export OMP_NUM_THREADS=1"
      )
    )
  )
)
```

## AWS Batch

```r
library(crew.aws.batch)

tar_option_set(
  controller = crew_controller_aws_batch(
    workers = 100,
    seconds_idle = 600,
    aws_batch_job_definition = "my-job-def",
    aws_batch_job_queue = "my-queue"
  )
)
```

## PBS/Torque

```r
library(crew.cluster)

tar_option_set(
  controller = crew_controller_pbs(
    workers = 10,
    options_cluster = crew_options_pbs(
      memory_gigabytes_required = 32,
      cpus = 8,
      walltime = "24:00:00"
    )
  )
)
```

## Controller Groups

Send targets to different resources:

```r
# Define specialized controllers
ctrl_light <- crew_controller_local(
  name = "light",
  workers = 4
)

ctrl_heavy <- crew_controller_slurm(
  name = "heavy",
  workers = 10,
  options_cluster = crew_options_slurm(
    memory_gigabytes_required = 128,
    cpus_per_task = 16
  )
)

ctrl_gpu <- crew_controller_slurm(
  name = "gpu",
  workers = 2,
  options_cluster = crew_options_slurm(
    gpus = 1,
    partition = "gpu"
  )
)

# Combine
tar_option_set(
  controller = crew_controller_group(ctrl_light, ctrl_heavy, ctrl_gpu),
  resources = tar_resources(
    crew = tar_resources_crew(controller = "light")
  )
)

# Assign targets to controllers
list(
  tar_target(data, load_data()),  # Uses "light" (default)
  
  tar_target(
    big_model,
    fit_big_model(data),
    resources = tar_resources(
      crew = tar_resources_crew(controller = "heavy")
    )
  ),
  
  tar_target(
    neural_net,
    train_cnn(data),
    resources = tar_resources(
      crew = tar_resources_crew(controller = "gpu")
    )
  )
)
```

## Storage Strategies

### Worker Storage (Recommended for HPC)

```r
tar_option_set(
  storage = "worker",    # Worker saves data
  retrieval = "worker"   # Worker loads dependencies
)
```

Benefits:
- Reduces data transfer to main process
- Essential for large objects
- Required for cloud storage with HPC

### Main Storage

```r
tar_option_set(
  storage = "main",     # Main process handles storage
  retrieval = "main"
)
```

Use when:
- Workers lack shared filesystem
- Network storage is slow
- Objects are small

## Memory Management

### Transient Memory

```r
tar_option_set(
  memory = "transient",      # Unload after use
  garbage_collection = 100    # GC every 100 targets
)
```

### Target-Level Control

```r
tar_target(
  big_data,
  load_big(),
  memory = "transient",
  garbage_collection = TRUE
)
```

## Troubleshooting HPC

### Workers Not Starting

```r
# Check controller configuration
ctrl <- tar_option_get("controller")
ctrl$summary()

# Test controller manually
test_controller <- crew_controller_slurm(workers = 1)
test_controller$start()
test_controller$launch("test", quote(Sys.sleep(5)))
test_controller$wait()
test_controller$terminate()
```

### Jobs Failing Immediately

Common causes:
1. Missing R packages on workers
2. Incorrect module loads
3. Path issues

```r
# Debug with launch logs
tar_option_set(
  controller = crew_controller_slurm(
    options_cluster = crew_options_slurm(
      script_lines = c(
        "module load R",
        "Rscript -e 'print(.libPaths())'",  # Check library
        "Rscript -e 'packageVersion(\"targets\")'"  # Check package
      )
    )
  )
)
```

### Timeouts

```r
# Increase wall time
tar_option_set(
  controller = crew_controller_slurm(
    options_cluster = crew_options_slurm(
      time_minutes = 240  # 4 hours
    )
  )
)

# Or set no limit for specific targets
tar_target(
  long_task,
  run_for_hours(),
  resources = tar_resources(
    crew = tar_resources_crew(seconds_timeout = NULL)
  )
)
```

### Out of Memory

```r
# Request more memory
tar_option_set(
  controller = crew_controller_slurm(
    options_cluster = crew_options_slurm(
      memory_gigabytes_required = 64
    )
  )
)

# Or reduce memory usage
tar_option_set(
  memory = "transient",
  format = "file"  # Keep large data on disk
)
```

### Stuck Pipeline

```r
# Check controller status
tar_option_get("controller")$summary()

# Inspect queue
tar_option_get("controller")$queue

# View results
tar_option_get("controller")$results

# Force terminate and restart
tar_option_get("controller")$terminate()
tar_make()  # Will restart fresh
```

## Best Practices

### 1. Test Locally First

```r
# Test pipeline locally
tar_make(use_crew = FALSE)

# Then test with small crew setup
tar_option_set(
  controller = crew_controller_local(workers = 2)
)
tar_make()
```

### 2. Use Appropriate Storage

```r
# For large data
tar_option_set(
  storage = "worker",
  format = "qs"
)

# For many small targets
tar_option_set(
  storage = "main",
  format = "rds"
)
```

### 3. Configure Auto-Scaling

```r
tar_option_set(
  controller = crew_controller_slurm(
    workers = 100,        # Max workers
    seconds_idle = 60,    # Shutdown idle workers
    tasks_max = 50        # Restart workers periodically
  )
)
```

### 4. Handle Transient Failures

```r
tar_option_set(
  error = "continue",  # Continue on error
  backoff = tar_backoff(
    min = 10,
    max = 300,
    factor = 2
  )
)
```

### 5. Monitor Resource Usage

```r
library(autometric)

# Log resource usage
tar_option_set(
  controller = crew_controller_slurm(
    options_cluster = crew_options_slurm(
      script_lines = "autometric::log_start()"
    )
  )
)
```

## Resource Monitoring

```r
# View worker summary after pipeline
tar_option_get("controller")$summary()

# Access logs
list.files(tar_option_get("controller")$options$log_output)
```
