# Migration from Drake

Guide for migrating from drake to targets.

## Key Differences

| Concept | Drake | Targets |
|---------|-------|---------|
| Script | `drake.R` | `_targets.R` |
| Command | `make()` | `tar_make()` |
| Target | `target()` | `tar_target()` |
| Plan | `drake_plan()` | `list()` of targets |
| Grouping | `group_by =` | `tar_group()` + `iteration = "group"` |
| File tracking | `file_in()`/`file_out()` | `format = "file"` |
| Dynamic branching | `dynamic = map()` | `pattern = map()` |

## Script Migration

### Old (Drake)

```r
# drake.R
library(drake)

plan <- drake_plan(
  raw_data = read_csv("data.csv"),
  data = clean_data(raw_data),
  model = lm(y ~ x, data),
  plot = ggplot(data, aes(x, y)) + geom_point()
)

make(plan)
```

### New (Targets)

```r
# _targets.R
library(targets)

tar_source()

list(
  tar_target(raw_data, read_csv("data.csv")),
  tar_target(data, clean_data(raw_data)),
  tar_target(model, lm(y ~ x, data)),
  tar_target(plot, ggplot(data, aes(x, y)) + geom_point())
)
```

## File Targets

### Old (Drake)

```r
drake_plan(
  data_file = file_in("data.csv"),
  data = read_csv(data_file)
)
```

### New (Targets)

```r
list(
  tar_target(data_file, "data.csv", format = "file"),
  tar_target(data, read_csv(data_file))
)
```

## Dynamic Branching

### Old (Drake)

```r
drake_plan(
  data = get_data(),
  analysis = target(
    analyze(data),
    dynamic = map(data)
  ),
  summary = target(
    summarize(analysis),
    dynamic = map(analysis)
  )
)
```

### New (Targets)

```r
list(
  tar_target(data, get_data()),
  tar_target(analysis, analyze(data), pattern = map(data)),
  tar_target(summary, summarize(analysis), pattern = map(analysis))
)
```

## Grouping

### Old (Drake)

```r
drake_plan(
  data = get_data(),
  grouped = data %>% group_by(category),
  analysis = target(
    analyze(grouped),
    dynamic = group_by(grouped, category)
  )
)
```

### New (Targets)

```r
library(tarchetypes)

list(
  tar_target(data, get_data()),
  tar_target(
    grouped,
    data %>% group_by(category) %>% tar_group(),
    iteration = "group"
  ),
  tar_target(analysis, analyze(grouped), pattern = map(grouped))
)
```

## Format Migration

### Old (Drake)

```r
drake_plan(
  data = target(
    get_data(),
    format = "fst"
  )
)
```

### New (Targets)

```r
list(
  tar_target(data, get_data(), format = "fst")
)
```

## Static Branching

### Old (Drake)

```r
drake_plan(
  analysis = target(
    analyze(dataset, method),
    transform = cross(dataset = c("a", "b"), method = c("lm", "glm"))
  )
)
```

### New (Targets)

```r
library(tarchetypes)

values <- expand_grid(
  dataset = c("a", "b"),
  method = syms(c("lm", "glm"))
)

tar_map(
  values = values,
  tar_target(analysis, method(get(dataset)))
)
```

## HPC Migration

### Old (Drake)

```r
make(plan, parallelism = "clustermq", jobs = 8)
```

### New (Targets)

```r
library(crew)

tar_option_set(
  controller = crew_controller_local(workers = 8)
)

tar_make()
```

## Configuration

### Old (Drake)

```r
make(plan, 
     cache = "custom_cache",
     verbose = 2)
```

### New (Targets)

```r
tar_config_set(store = "custom_targets")

tar_make(reporter = "verbose")
```

## Function Mapping

| Drake | Targets |
|-------|---------|
| `make()` | `tar_make()` |
| `drake_plan()` | `list()` + `tar_target()` |
| `target()` | `tar_target()` |
| `file_in()` | `format = "file"` |
| `file_out()` | `format = "file"` |
| `knitr_in()` | `tar_render()` (tarchetypes) |
| `readd()` | `tar_read()` |
| `loadd()` | `tar_load()` |
| `clean()` | `tar_delete()` |
| `drake_cache()` | `tar_path()` |
| `vis_drake_graph()` | `tar_visnetwork()` |
| `outdated()` | `tar_outdated()` |
| `deps_target()` | `tar_deps()` |
| `diagnose()` | `tar_workspace()` |
| `cached()` | `tar_meta()` |

## Configuration File

### Old (Drake)

```r
# .drake/config.R
cache <- "custom_cache"
verbose <- 2
```

### New (Targets)

```yaml
# _targets.yaml
default:
  store: custom_targets
  reporter: verbose
```

## Best Practices Changes

### 1. Store Structure

Drake uses `.drake/` - Targets uses `_targets/`

### 2. Metadata

Drake stores complex metadata - Targets uses simple text files in `_targets/meta/`

### 3. Target Names

Drake allows `.` in names - Targets requires valid R symbol names

### 4. Parallelism

Drake: built-in parallelism options
Targets: external via `crew` package

### 5. Branching

Drake: `dynamic = ` argument
Targets: `pattern = ` argument

## Migration Script

```r
# Helper to convert drake plan to targets
migrate_drake <- function(plan) {
  targets <- lapply(plan$target, function(name) {
    row <- plan[plan$target == name, ]
    
    # Extract command
    cmd <- row$command
    
    # Handle files
    if (grepl("file_in|file_out", deparse(cmd))) {
      format <- "file"
      cmd <- gsub("file_in\\(|file_out\\(", "", deparse(cmd))
      cmd <- parse(text = cmd)[[1]]
    } else {
      format <- "rds"
    }
    
    # Create target
    tar_target_raw(
      name = name,
      command = cmd,
      format = format
    )
  })
  
  do.call(list, targets)
}

# Usage
plan <- drake_plan(...)
targets_list <- migrate_drake(plan)
```

## Common Pitfalls

### 1. File Paths

```r
# Drake - relative to project root
file_in("data/file.csv")

# Targets - relative to working directory when tar_make() called
# Use here::here() for safety
tar_target(file, here::here("data", "file.csv"), format = "file")
```

### 2. Dynamic Branching Names

Drake branch names are readable - Targets branch names are hashes

### 3. Triggers vs Cues

```r
# Drake trigger
trigger = trigger(condition = TRUE)

# Targets cue
cue = tar_cue(mode = "always")
```

### 4. Packages

```r
# Drake - in make()
make(plan, packages = c("dplyr"))

# Targets - in tar_option_set()
tar_option_set(packages = c("dplyr"))
```
