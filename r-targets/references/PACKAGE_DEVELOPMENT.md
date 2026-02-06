# Package Development

Using targets in R packages and development workflows.

## Overview

Integrate targets into R packages for:
- Reproducible analysis vignettes
- Data processing pipelines
- Testing complex workflows

## Basic Package Structure

```
myPackage/
├── R/                    # Function definitions
├── inst/
│   └── pipelines/        # Pipeline scripts
├── vignettes/
│   └── analysis.Rmd      # Target Markdown (superseded)
├── _targets.R            # Main pipeline (optional)
└── DESCRIPTION
```

## Tracking Package Functions

```r
# _targets.R in package root
library(targets)

tar_option_set(
  packages = "myPackage",      # Load your package
  imports = "myPackage"        # Track its functions
)

# Now targets depends on myPackage functions
list(
  tar_target(
    analysis,
    myPackage::analyze_data()  # Changing analyze_data() invalidates
  )
)
```

## Vignette Pipelines

### Option 1: Separate Pipeline Script

```r
# inst/pipelines/analysis.R
library(targets)

tar_option_set(
  packages = "myPackage"
)

tar_source(system.file("R", package = "myPackage"))

list(
  tar_target(data, myPackage::load_data()),
  tar_target(result, myPackage::process(data))
)
```

```r
# Vignette
tar_make(script = system.file("pipelines/analysis.R", package = "myPackage"))
```

### Option 2: Targets in Vignette (Superseded)

Target Markdown is superseded. Use `tar_tangle()` instead:

```r
# Vignette with targets code chunks
# Process with tarchetypes::tar_tangle()
library(tarchetypes)

tar_tangle(
  input = "vignette.Rmd",
  output = "_targets.R"
)
```

## Data-raw Pipeline

Process raw data for package:

```r
# data-raw/process_data.R
library(targets)

tar_script({
  library(targets)
  library(tarchetypes)
  
  list(
    tar_target(
      raw_data,
      read_csv("inst/extdata/raw.csv")
    ),
    tar_target(
      processed,
      clean_data(raw_data)
    ),
    tar_target(
      save_rda,
      {
        my_data <- processed
        save(my_data, file = "data/my_data.rda")
        "data/my_data.rda"
      },
      format = "file"
    )
  )
}, ask = FALSE)

tar_make()
```

## Testing Targets Pipelines

### Unit Test Approach

```r
# tests/testthat/test-pipeline.R
test_that("pipeline runs successfully", {
  skip_on_cran()
  skip_if_not_installed("targets")
  
  # Run in temp directory
  tar_dir({
    # Create minimal pipeline
    tar_script({
      library(targets)
      list(
        tar_target(x, 1 + 1),
        tar_target(y, x * 2)
      )
    })
    
    # Run and verify
    tar_make()
    expect_equal(tar_read(y), 4)
  })
})
```

### Testing Functions

```r
# tests/testthat/test-functions.R
test_that("analysis function works", {
  data <- data.frame(x = 1:10, y = rnorm(10))
  result <- myPackage::analyze_data(data)
  
  expect_s3_class(result, "lm")
  expect_length(coef(result), 2)
})
```

## Package-level Options

```r
# R/zzz.R
.onLoad <- function(libname, pkgname) {
  # Set default targets options
  options(
    targets.pipeline_script = system.file("pipelines/main.R", package = pkgname)
  )
}
```

## Documentation

### Document Pipeline

```r
#' Run Analysis Pipeline
#' 
#' Runs the standard analysis pipeline for this package.
#' 
#' @param workers Number of parallel workers
#' @export
run_analysis <- function(workers = 1) {
  library(crew)
  
  tar_option_set(
    controller = crew_controller_local(workers = workers)
  )
  
  tar_make(
    script = system.file("pipelines/analysis.R", package = "myPackage")
  )
}
```

### Document Targets

```r
#' Analysis Results
#' 
#' Results from running the analysis pipeline.
#' Run \code{run_analysis()} to generate.
#' 
#' @name analysis_results
#' @docType data
NULL
```

## Dependency Management

### Suggests vs Imports

```yaml
# DESCRIPTION
Package: myPackage
Imports:
  targets
Suggests:
  crew,
  tarchetypes
```

Use `Imports` for core functionality, `Suggests` for optional HPC features.

### Optional Features

```r
run_analysis <- function(parallel = FALSE) {
  if (parallel) {
    if (!requireNamespace("crew", quietly = TRUE)) {
      stop("Package 'crew' required for parallel execution")
    }
    tar_option_set(
      controller = crew::crew_controller_local()
    )
  }
  
  tar_make()
}
```

## CRAN Considerations

### Skip Long Tests

```r
test_that("full pipeline works", {
  skip_on_cran()  # Skip on CRAN
  skip_if(Sys.getenv("TAR_LONG_TESTS") != "true")  # Skip unless flag set
  
  # Long-running test
  tar_make()
})
```

### Lightweight Examples

```r
#' @examples
#' \dontrun{
#' # Full pipeline (long-running)
#' run_analysis()
#' }
#' 
#' # Quick example
#' if (interactive()) {
#'   tar_script({
#'     tar_target(x, 1:10)
#'   })
#'   tar_make()
#' }
```

### No Writing in Examples

```r
# BAD - modifies working directory
#' @examples
#' tar_make()

# GOOD - use temp directory
#' @examples
#' tar_dir({
#'   tar_script({
#'     tar_target(x, 1)
#'   })
#'   tar_make()
#' })
```

## Extending Targets (Targetopia)

Create specialized target factories for your domain:

```r
# R/targets.R

#' Bayesian Analysis Target
#' 
#' Creates targets for Bayesian model fitting.
#' 
#' @param name Target name
#' @param formula Model formula
#' @param data Data target
#' @export
tar_bayesian <- function(name, formula, data) {
  name <- tar_deparse_language(substitute(name))
  
  list(
    tar_target(
      name = paste0(name, "_fit"),
      command = brm(!!formula, data = !!data),
      packages = "brms"
    ),
    tar_target(
      name = paste0(name, "_summary"),
      command = summary(!!sym(paste0(name, "_fit")))
    )
  )
}
```

## Best Practices

1. **Keep functions pure**: No side effects in analysis functions
2. **Document dependencies**: Clear docs on required packages
3. **Test functions separately**: Unit test before integration
4. **Use tar_dir()**: Isolate examples and tests
5. **Version metadata**: Commit `_targets/meta/meta` for reproducibility
6. **Don't commit _targets/objects/**: Use .gitignore

## Example: Complete Package Integration

```r
# R/pipeline.R

#' Run Package Pipeline
#' @param store Path to targets store
#' @param workers Number of workers
#' @export
run_pipeline <- function(store = NULL, workers = 1) {
  if (!is.null(store)) {
    tar_config_set(store = store)
  }
  
  if (workers > 1) {
    if (!requireNamespace("crew", quietly = TRUE)) {
      stop("Install 'crew' for parallel execution")
    }
    tar_option_set(
      controller = crew::crew_controller_local(workers = workers)
    )
  }
  
  tar_make(
    script = system.file("pipelines/main.R", package = "myPackage")
  )
}

#' Get Pipeline Results
#' @param name Target name
#' @export
get_result <- function(name) {
  tar_read(name, store = getOption("targets.store"))
}
```
