# Function Categories

Organized reference of key targets functions.

## Pipeline Execution

```r
# Run pipeline
tar_make()                    # Run all outdated targets
tar_make(names = starts_with("model"))  # Run specific targets
tar_make(shortcut = TRUE)     # Skip dependency checks (faster, riskier)

# Alternative executors (legacy, use crew instead)
tar_make_clustermq()          # Distributed with clustermq
tar_make_future()             # Distributed with future

# Background execution
tar_make(as_job = TRUE)       # Run as RStudio job
tar_make(callr_function = callr::r_bg)  # Background process
```

## Pipeline Inspection

```r
# View dependencies
tar_visnetwork()              # Interactive graph
tar_visnetwork(targets_only = TRUE)  # Hide functions/globals
tar_glimpse()                 # Brief text summary
tar_manifest()                # List targets with commands
tar_manifest(fields = c("name", "command", "pattern"))

# Check status
tar_outdated()                # Which targets need to run?
tar_progress()                # Current progress
tar_progress_branches()       # Dynamic branch progress
tar_poll()                    # Continuous progress monitor
tar_watch()                   # Shiny app for monitoring

# Validate
tar_validate()                # Check for errors
tar_validate_project()        # Validate with project config
```

## Data Access

```r
# Read targets
tar_read(target_name)         # Return target value
tar_read_raw("target_name")   # Standard evaluation
tar_load(target_name)         # Load into environment
tar_load_raw("target_name")   # Standard evaluation
tar_load_globals()            # Load functions/packages only

# Path utilities
tar_path()                    # Path to store
tar_path_target(target_name)  # Path to target object

# Metadata
tar_meta()                    # Full metadata table
tar_meta(target_name)         # Single target metadata
tar_meta(fields = c("name", "status", "seconds"))
tar_timestamp(target_name)    # When target was built
```

## Target Definition

```r
# Basic target
tar_target(
  name = data,
  command = get_data(),
  packages = c("dplyr"),
  format = "qs",
  pattern = map(groups)
)

# Raw version (standard evaluation)
tar_target_raw(
  name = "data",
  command = quote(get_data()),
  pattern = quote(map(groups))
)

# Target list utilities
tar_bind()                    # Combine target lists
```

## Branching Helpers

```r
# Test patterns
tar_pattern(map(x, y), x = 3, y = 2)
tar_pattern(cross(x, y), x = 2, y = 3)

# Group iteration
tar_group()                   # For use with iteration = "group"

# Branch names
tar_branch_names(target_name) # List branch names
```

## Configuration

```r
# Options
tar_option_set(
  packages = c("dplyr", "ggplot2"),
  format = "qs",
  memory = "transient"
)
tar_option_get("format")      # Get single option
tar_option_reset()            # Reset to defaults

# Config
tar_config_set(
  script = "_targets.R",
  store = "_targets"
)
tar_config_get("store")       # Get config value
tar_config_yaml()             # Show YAML config

# Project management
tar_project()                 # Get current project
```

## Debugging

```r
# Workspaces
tar_workspaces()              # List available workspaces
tar_workspace(target_name)    # Load workspace
tar_workspace_download()      # Download from cloud
tar_traceback(target_name)    # View error traceback

# Error inspection
tar_meta(fields = error, complete_only = TRUE)
tar_canceled()                # List canceled targets

# Interactive debugging
tar_reprex()                  # Create reproducible example
tar_reprex_interactive()      # Interactive version
```

## Static Branching (tarchetypes)

```r
library(tarchetypes)

# Map over values
tar_map(
  values = tibble(method = syms(c("lm", "glm"))),
  tar_target(fit, method(data))
)

# Combine results
tar_combine(
  all_results,
  target_a,
  target_b,
  command = bind_rows(!!!.x)
)

# Replication
tar_rep(
  name = sim,
  command = run_sim(),
  batches = 10,
  reps = 100
)

# Evaluation
tar_eval(
  tar_target(name, get_data(name)),
  values = list(name = c("a", "b"))
)

# Hooks
tar_hook_before()             # Add code before targets
tar_hook_outer()              # Wrap target command
tar_hook_inner()              # Wrap dependencies

# Conditional targets
tar_skip(
  name = optional,
  command = compute(),
  skip = !should_run()
)

# URL targets
tar_download(
  name = data,
  url = "https://example.com/data.csv",
  path = "data/local.csv"
)

# Age-based invalidation
tar_age(
  name = data,
  command = get_data(),
  age = as.difftime(1, units = "days")
)

# Quarto/R Markdown
tar_quarto()                  # Quarto document target
tar_render()                  # R Markdown render
tar_knit()                    # Knit document

# File targets
tar_files()                   # Multiple file targets
tar_file_read()               # File + reader
```

## Cleanup

```r
# Delete targets
tar_delete(target_name)       # Delete specific targets
tar_destroy()                 # Delete entire store
tar_prune()                   # Delete targets not in script
tar_prune_list()              # List what would be pruned

# Invalidate
tar_invalidate(target_name)   # Remove metadata (forces rebuild)
tar_invalidate(everything())  # Invalidate all

# Unversion
tar_unversion()               # Remove version history (cloud)
```

## Cloud Storage

```r
# AWS
tar_resources_aws(
  bucket = "my-bucket",
  prefix = "project",
  region = "us-east-1"
)

# GCP
tar_resources_gcp(
  bucket = "my-bucket",
  prefix = "project"
)

# Metadata sync
tar_meta_upload()             # Upload to cloud
tar_meta_download()           # Download from cloud
tar_meta_sync()               # Sync both directions
```

## Utility

```r
# Testing
tar_dir()                     # Run in temp directory
tar_script()                  # Create _targets.R programmatically
tar_test()                    # Test utilities

# Source code
tar_source()                  # Source R/ directory
tar_source("functions.R")     # Source specific file

# Helpers
tar_helper()                  # Create helper script
tar_helper_raw()              # Standard evaluation

# Checks
tar_active()                  # Check if pipeline is running
tar_exist_meta()              # Check if metadata exists
tar_exist_objects()           # Check if objects exist

# Seeds
tar_seed_set()                # Set target seed
tar_seed_get()                # Get target seed

# Dependencies
tar_deps()                    # Find target dependencies
tar_deps_raw()

# Language
tar_deparse_language()        # Deparse R code safely
```

## Interactive Mode

```r
# Toggle between interactive/pipeline modes
tar_interactive()             # Run only in interactive
tar_noninteractive()          # Run only in pipeline
tar_toggle(interactive, noninteractive)
```

## Cues

```r
# Cue modes
tar_cue(mode = "thorough")    # Default - check all
tar_cue(mode = "always")      # Always run
tar_cue(mode = "never")       # Never run unless missing

# Fine-grained control
tar_cue(
  command = TRUE,    # Check command changes
  depend = TRUE,     # Check dependencies
  file = TRUE,       # Check file changes
  format = TRUE,     # Check format changes
  repository = TRUE, # Check repository changes
  iteration = TRUE,  # Check iteration mode
  seed = TRUE        # Check seed changes
)

# From tarchetypes
tar_cue_age()                 # Time-based cue
tar_cue_force()               # Always run
tar_cue_skip()                # Never run
```
