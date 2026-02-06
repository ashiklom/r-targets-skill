# Troubleshooting Guide

Solutions organized by error message or symptom.

## "missing values in object"

**Cause**: Functions like `lm()`, `gls()`, or model fitting functions fail when data contains NA values.

**Solutions**:

```r
# Option 1: Handle NAs before modeling
tar_target(
  clean_data,
  raw_data %>% filter(!is.na(outcome), !is.na(predictor))
)

# Option 2: Use na.action in model
tar_target(
  model,
  lm(outcome ~ predictor, data = data, na.action = na.omit)
)

# Option 3: Debug workspace to inspect data
tar_workspace(target_name)  # Load workspace
summary(data)  # Check for NAs
```

## "object 'X' not found" / "Target not found"

**Cause**: Dependency not available in target's scope.

**Solutions**:

```r
# Check globals are loaded
tar_load_globals()

# Verify target exists
tar_manifest()

# Check the environment
tar_option_get("envir")

# Ensure functions are sourced
tar_source("R/")  # At top of _targets.R
```

## "target tried to branch over X, which is illegal"

**Cause**: Dynamic branching target references a non-existent upstream target.

**Solutions**:

```r
# WRONG - branches over y which doesn't exist yet
tar_target(x, 1:3)
tar_target(y, x * 2, pattern = map(x))

# CORRECT - need the upstream target defined
tar_target(x, 1:3)
tar_target(y, x * 2, pattern = map(x))  # x must exist first
```

## "cannot open the connection"

**Cause**: File paths are incorrect or relative paths fail due to working directory issues.

**Solutions**:

```r
# Use here::here for reliable paths
tar_target(
  data_file,
  here::here("data", "raw.csv"),
  format = "file"
)

# Or use system.file for package data
tar_target(
  data_file,
  system.file("extdata", "data.csv", package = "mypackage"),
  format = "file"
)

# Verify file exists
tar_target(
  data,
  {
    stopifnot(file.exists(data_file))
    read_csv(data_file)
  }
)
```

## Pipeline Runs Everything (Won't Skip)

**Cause**: Cues triggering rebuilds, global changes, or timestamp issues.

**Solutions**:

```r
# Check why targets are outdated
tar_outdated()
tar_visnetwork()

# Inspect metadata
tar_meta(fields = c("name", "command", "depend", "format"))

# Common causes:
# 1. Functions changed (check depend hash)
# 2. Global objects changed
# 3. Format or repository changed

# Fix timestamp issues on some filesystems
tar_option_set(trust_timestamps = TRUE)

# For testing, use cue mode
tar_option_set(cue = tar_cue(mode = "never"))  # Skip all checks
```

## "cannot allocate vector of size X"

**Cause**: RAN out of memory loading large targets.

**Solutions**:

```r
# Use transient memory
tar_option_set(memory = "transient")

# Use file format for large data
tar_target(
  large_data,
  get_large_data(),
  format = "file"  # Keeps on disk
)

# Reduce memory with qs format
tar_option_set(format = "qs")

# Garbage collection
tar_option_set(garbage_collection = 50)
```

## "Target threw an error"

**Cause**: Target command failed.

**Solutions**:

```r
# View error details
tar_meta(fields = error, complete_only = TRUE)

# Load workspace for debugging
tar_workspaces()  # List available
tar_workspace(errored_target)

# Reproduce error
tar_load_globals()
tar_load(errored_target)  # Load upstream dependencies
# Run the command manually

# Check traceback
tar_traceback(errored_target)
```

## Parallel Workers Hang / Timeout

**Cause**: Worker configuration issues, resource limits, or network problems.

**Solutions**:

See [HPC_INTEGRATION.md](HPC_INTEGRATION.md) for detailed parallel computing troubleshooting.

Quick fixes:

```r
# Run locally first to test
tar_make(use_crew = FALSE)

# Check controller status
tar_option_get("controller")$summary()

# Reduce workers
tar_option_set(
  controller = crew_controller_local(workers = 1)
)
```

## "different response than expected"

**Cause**: Target output format doesn't match expected format.

**Solutions**:

```r
# Check actual format
tar_meta(fields = format)

# Ensure format consistency
tar_target(
  data,
  read_data(),
  format = "qs"  # Explicit format
)

# For custom formats, check tar_format() definition
```

## tar_visnetwork() Shows No Graph

**Cause**: Pipeline not set up correctly or all targets invalidated.

**Solutions**:

```r
# Validate pipeline
tar_validate()

# Check if _targets.R returns a list
tar_manifest()

# Ensure targets are defined
tar_glimpse()
```

## Branch Aggregation Fails

**Cause**: Branch outputs incompatible with aggregation.

**Solutions**:

```r
# Check iteration mode
tar_target(
  analysis,
  analyze(data),
  pattern = map(data),
  iteration = "list"  # Use list if vector fails
)

# Ensure consistent return types across branches
# All branches must return same structure

# Test aggregation manually
tar_load(analysis)
dplyr::bind_rows(analysis)  # Test combining
```

## "Error: callr subprocess failed"

**Cause**: Error in the isolated R process running the pipeline.

**Solutions**:

```r
# Run without callr to see full error
tar_make(callr_function = NULL)

# Check package availability in subprocess
tar_option_set(packages = c("dplyr", "needed_packages"))

# Ensure .Rprofile doesn't cause issues
tar_make(callr_function = NULL, envir = new.env())
```

## Workspace Files Not Created

**Cause**: Workspaces disabled or error occurred before save.

**Solutions**:

```r
# Enable workspaces on error
tar_option_set(workspace_on_error = TRUE)

# Force workspace for specific targets
tar_option_set(workspaces = c("target1", "target2"))

# Check if workspace directory exists
list.files("_targets/workspaces/")
```
