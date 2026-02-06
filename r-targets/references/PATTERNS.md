# Common Patterns and Recipes

Code snippets for common targets workflows.

## Batch Simulation Study

Use `tar_rep()` to run many simulations efficiently:

```r
library(tarchetypes)

run_simulation <- function(seed) {
  set.seed(seed)
  # Simulation code
  data.frame(result = rnorm(100))
}

list(
  tar_rep(
    name = simulation,
    command = run_simulation(seed),
    batches = 40,   # 40 targets (less overhead)
    reps = 25,      # 25 reps per target = 1000 total
    iteration = "list"
  ),
  tar_target(
    summary,
    simulation %>%
      bind_rows() %>%
      summarise(mean = mean(result)),
    pattern = map(simulation)
  )
)
```

## Cross-Validation

Run k-fold cross-validation with static branching:

```r
library(tarchetypes)

k <- 5
folds <- seq_len(k)

list(
  tar_target(data, load_data()),
  tar_target(
    cv_fold,
    create_fold(data, fold = fold),
    pattern = map(fold = !!folds),
    iteration = "list"
  ),
  tar_target(
    model,
    fit_model(cv_fold$train),
    pattern = map(cv_fold)
  ),
  tar_target(
    accuracy,
    evaluate_model(model, cv_fold$test),
    pattern = map(model, cv_fold)
  ),
  tar_target(
    mean_accuracy,
    mean(unlist(accuracy))
  )
)
```

## Multi-Model Comparison

Compare different models using static branching:

```r
library(tarchetypes)

values <- tidyr::expand_grid(
  model_type = rlang::syms(c("lm", "glm", "random_forest")),
  dataset = c("train", "test")
)

tar_map(
  values = values,
  names = c("model_type", "dataset"),
  tar_target(
    fit,
    model_type(get(dataset))
  ),
  tar_target(
    metrics,
    calculate_metrics(fit, get(dataset))
  )
)
```

## File Target Pipeline

Chain file transformations:

```r
list(
  # Track input files
  tar_target(
    raw_files,
    list.files("data/raw", pattern = ".csv$", full.names = TRUE),
    format = "file"
  ),
  
  # Process each file
  tar_target(
    processed,
    process_file(raw_files),
    pattern = map(raw_files),
    format = "file"
  ),
  
  # Combine results
  tar_target(
    combined,
    combine_files(processed),
    format = "file"
  )
)

# Helper functions
process_file <- function(file) {
  data <- read_csv(file)
  processed <- clean_data(data)
  out_file <- file.path("data/processed", basename(file))
  write_csv(processed, out_file)
  out_file
}
```

## Directory Targets

Track entire directories:

```r
tar_target(
  output_dir,
  {
    dir.create("output/plots", recursive = TRUE, showWarnings = FALSE)
    for (i in seq_len(10)) {
      ggsave(file.path("output/plots", paste0("plot_", i, ".png")), 
             create_plot(i))
    }
    "output/plots"
  },
  format = "file"
)
```

## Conditional Execution

Run targets conditionally:

```r
tar_option_set(cue = tar_cue(mode = "always"))  # Check condition each run

list(
  tar_target(
    should_run,
    check_condition()  # Returns TRUE/FALSE
  ),
  tar_target(
    expensive_analysis,
    if (should_run) run_analysis() else NULL
  )
)

# Alternative: Use tar_skip()
library(tarchetypes)

tar_skip(
  name = optional_target,
  command = run_analysis(),
  skip = !check_condition()
)
```

## Reading from Another Project

Access targets from different projects:

```r
# Option 1: Direct read with different store
tar_target(
  external_data,
  tar_read(data, store = "../other_project/_targets")
)

# Option 2: Use file-based sharing
tar_target(
  shared_file,
  file.path("../other_project/output", "data.rds"),
  format = "file"
)

# Option 3: tar_make() with multiple scripts
tar_config_set(script = "project_a.R", store = "store_a")
tar_make()

tar_config_set(script = "project_b.R", store = "store_b")
tar_make()
```

## Dynamic-within-Static Branching

Combine both branching types:

```r
library(tarchetypes)

# Static: Different models
values <- tibble(model = rlang::syms(c("lm", "glm")))

list(
  # Dynamic: Different datasets
  tar_target(dataset, c("data1", "data2")),
  
  # Static creates multiple dynamic patterns
  tar_map(
    values = values,
    tar_target(
      fit,
      model(dataset),
      pattern = map(dataset)
    ),
    tar_target(
      predictions,
      predict(fit),
      pattern = map(fit)
    )
  )
)
```

## URL Input Targets

Track remote data that updates:

```r
tar_target(
  remote_data,
  "https://example.com/data.csv",
  format = "url",
  resources = tar_resources(
    url = tar_resources_url(handle = curl::new_handle(nobody = TRUE))
  )
)

tar_target(
  data,
  read_csv(remote_data)
)
```

## Group-Based Branching

Process data frame groups as separate branches:

```r
library(tarchetypes)

list(
  tar_target(
    grouped_data,
    raw_data %>%
      group_by(category) %>%
      tar_group(),  # Adds tar_group column
    iteration = "group"
  ),
  tar_target(
    group_analysis,
    analyze(grouped_data),
    pattern = map(grouped_data)
  )
)
```

## Staged Pipeline

Run pipeline in stages with dependencies:

```r
# Stage 1 targets
stage1 <- list(
  tar_target(data, load_data()),
  tar_target(clean, clean_data(data))
)

# Stage 2 depends on stage 1
stage2 <- list(
  tar_target(model, fit_model(clean)),
  tar_target(prediction, predict(model))
)

c(stage1, stage2)
```

## Parameter Sweep

Systematic parameter exploration:

```r
library(tarchetypes)

params <- tidyr::expand_grid(
  alpha = c(0.1, 0.5, 1.0),
  lambda = c(0.01, 0.1, 1.0)
)

tar_map(
  values = params,
  tar_target(
    model,
    glmnet(x, y, alpha = alpha, lambda = lambda)
  ),
  tar_target(
    cv_error,
    cross_validate(model)
  )
)
```

## Combining Multiple Results

Aggregate results from multiple targets:

```r
library(tarchetypes)

target_a <- tar_target(a, analyze_a(data))
target_b <- tar_target(b, analyze_b(data))
target_c <- tar_target(c, analyze_c(data))

list(
  target_a,
  target_b,
  target_c,
  tar_combine(
    combined_results,
    target_a,
    target_b,
    target_c,
    command = dplyr::bind_rows(!!!.x, .id = "analysis")
  )
)
```
