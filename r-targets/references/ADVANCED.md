# Advanced Features

Advanced configuration and customization options for targets.

## Custom Storage Formats

Create custom formats with `tar_format()`:

```r
# Custom JSON format
tar_target(
  data,
  get_data(),
  format = tar_format(
    read = function(path) jsonlite::read_json(path),
    write = function(object, path) jsonlite::write_json(object, path),
    marshal = function(object) jsonlite::serializeJSON(object),
    unmarshal = function(object) jsonlite::unserializeJSON(object),
    subst = NULL,
    repl = NULL,
    repository = "local"
  )
)

# Using from a package (tarchetypes provides nanoparquet format)
library(tarchetypes)
tar_target(data, get_data(), format = tar_format_nanoparquet())
```

## Content-Addressable Storage (CAS)

Store data by content hash rather than by target name:

```r
# Create CAS repository
cas_repo <- tar_repository_cas(
  hash_algorithm = "xxhash64",
  head = function(key, hash) {
    # Read from CAS storage
  },
  write = function(key, hash, path) {
    # Write to CAS storage
  },
  exists = function(key, hash) {
    # Check if object exists
  },
  delete = function(key, hash) {
    # Delete from storage
  },
  list = function() {
    # List all objects
  }
)

tar_option_set(repository = cas_repo)
```

## Custom Cues

Create sophisticated invalidation rules:

```r
# Time-based cue (rerun if older than 1 day)
tar_age <- function(name, age = lubridate::days(1)) {
  tar_target(
    name = name,
    command = download_data(),
    cue = tar_cue_age(
      name = name,
      age = age
    )
  )
}

# Skip cue (never run)
tar_target(
  static_data,
  load_static(),
  cue = tar_cue(mode = "never")
)

# Force cue (always run)
tar_target(
  volatile_data,
  get_api_data(),
  cue = tar_cue(mode = "always")
)

# Custom cue from tarchetypes
tar_cue_force()  # Always run
tar_cue_skip()   # Never run
tar_cue_age()    # Time-based
```

## Metadata Manipulation

Advanced metadata operations:

```r
# Get specific fields
tar_meta(fields = c("name", "status", "seconds", "bytes", "error"))

# Filter metadata
tar_meta(targets_only = TRUE, complete_only = TRUE)

# Sync with cloud
tar_meta_upload()     # Upload metadata to cloud
tar_meta_download()   # Download from cloud
tar_meta_sync()       # Sync both directions
tar_meta_delete()     # Delete cloud metadata

# Direct metadata access
meta <- tar_meta()
meta %>% filter(status == "completed")

# Update metadata manually (use with caution)
# Useful for fixing corrupted metadata
tar_meta_sync()
```

## Controller Groups

Send different targets to different workers:

```r
library(crew)

# Define controllers
ctrl_local <- crew_controller_local(name = "local", workers = 2)
ctrl_gpu <- crew_controller_local(name = "gpu", workers = 1)  # GPU workers

# Combine into group
tar_option_set(
  controller = crew_controller_group(ctrl_local, ctrl_gpu),
  resources = tar_resources(
    crew = tar_resources_crew(controller = "local")
  )
)

# Send specific targets to GPU
list(
  tar_target(data, load_data()),
  tar_target(
    neural_net,
    train_gpu_model(data),
    resources = tar_resources(
      crew = tar_resources_crew(controller = "gpu")
    )
  )
)
```

## Target Factories

Create your own target factory functions:

```r
# A factory that creates standardized analysis targets
tar_analysis <- function(name, data_expr, model_expr) {
  list(
    tar_target(
      name = paste0(name, "_fit"),
      command = model_expr,
      pattern = map(!!data_expr)
    ),
    tar_target(
      name = paste0(name, "_summary"),
      command = summary(!!sym(paste0(name, "_fit"))),
      pattern = map(!!sym(paste0(name, "_fit")))
    )
  )
}

# Use in pipeline
list(
  tar_target(data, load_data()),
  tar_analysis("lm", data, lm(y ~ x, data)),
  tar_analysis("glm", data, glm(y ~ x, family = poisson, data))
)
```

## Custom Backoff Strategy

Control retry behavior for failed targets:

```r
tar_option_set(
  backoff = tar_backoff(
    min = 1,        # Initial wait (seconds)
    max = 60,       # Maximum wait
    factor = 2,     # Exponential factor
    jitter = TRUE   # Add randomness
  )
)

# For transient errors (network, API)
tar_target(
  api_data,
  fetch_data(),
  error = "continue",  # Keep trying
  backoff = tar_backoff(min = 5, max = 300)
)
```

## Trust Timestamps

Optimize filesystem checks:

```r
# Trust filesystem timestamps (faster)
tar_option_set(trust_timestamps = TRUE)

# Force hash computation (safer but slower)
tar_option_set(trust_timestamps = FALSE)

# Auto-detect based on filesystem
tar_option_set(trust_timestamps = NULL)  # Default

# Check filesystem precision
file.create("x")
nanonext::msleep(1)
file.create("y")
difftime(file.mtime("y"), file.mtime("x"), units = "secs")
# If < 1 second, timestamps are high precision
```

## Package Imports

Track package functions as dependencies:

```r
tar_option_set(
  packages = c("dplyr", "myPackage"),
  imports = c("myPackage")  # Track myPackage functions
)

# Now changing myPackage::analysis_function() 
# will invalidate targets that use it

# Limitations:
# - Doesn't track namespaced calls (pkg::function)
# - Only tracks R code, not compiled code
# - Functions in tar_option_get("envir") override imports
```

## Workspace Management

Advanced workspace control:

```r
# Workspaces for specific targets
tar_option_set(
  workspaces = c("complex_model", "error_prone_target")
)

# Workspaces on error (default TRUE)
tar_option_set(workspace_on_error = TRUE)

# After pipeline, examine workspaces
tar_workspaces()                    # List available
tar_workspace(target_name)          # Load specific
tar_workspace(target_name, branch)  # Load specific branch

# Delete old workspaces
tar_prune_workspaces()

# Download from cloud (cloud storage)
tar_workspace_download(target_name)
```

## Custom Reporters

Control pipeline output:

```r
tar_make(reporter = "balanced")   # Default, progress bar + stats
tar_make(reporter = "verbose")    # Print each target
tar_make(reporter = "timestamp")  # Verbose with timestamps
tar_make(reporter = "terse")      # Minimal output
tar_make(reporter = "silent")     # No output

# Custom reporting intervals
tar_make(seconds_meta_append = 10)  # Save metadata every 10s
tar_make(seconds_meta_upload = 60)  # Cloud upload every 60s
```

## Debugging Seeds

Inspect and reproduce target seeds:

```r
# Get seed for a target
tar_meta(fields = seed) %>% filter(name == "my_target")

# Set the seed to reproduce random numbers
tar_seed_set(tar_meta("my_target", seed))

# Target-specific seeds ensure reproducibility
# Even with different execution orders

# Disable automatic seeding
tar_option_set(seed = NA)
# Then targets won't set seeds automatically
# Use cue = tar_cue(seed = FALSE) to prevent infinite invalidation
```

## Process Configuration

Control how targets runs:

```r
# Run in background job (RStudio)
tar_make(as_job = TRUE)

# Keep controller after pipeline (for debugging)
tar_make(terminate_controller = FALSE)
# Then inspect:
tar_option_get("controller")$summary()
tar_option_get("controller")$queue
tar_option_get("controller")$results

# Don't use callr (run in current R session)
tar_make(callr_function = NULL)
# Useful for debugging but less isolated
```

## Configuration Files

Use `_targets.yaml` for persistent settings:

```yaml
# _targets.yaml
default:
  script: _targets.R
  store: _targets
  reporter: balanced
  
project_a:
  script: pipeline_a.R
  store: store_a
  
project_b:
  script: pipeline_b.R
  store: store_b
  controller:
    crew: crew_controller_local
    workers: 4
```

```r
# Switch projects
Sys.setenv(TAR_PROJECT = "project_a")
tar_make()
```
