# Usage

The CLI has two main commands:

- `osx-bench run` - run benchmarks
- `osx-bench info` - show system information

## Run Benchmarks

```bash
# Full run (default: 10 seconds per category)
osx-bench run

# Quick mode (~3 seconds per category)
osx-bench run --quick

# Stress mode (~60 seconds per category)
osx-bench run --stress

# Custom duration per category
osx-bench run --duration 30
osx-bench run -d 30

# Non-interactive (CI) - auto-accept privacy policy
osx-bench run --auto-accept
```

### Advanced Profiling (v2.1.0+)

```bash
# Run with advanced profiling
osx-bench run --advanced

# Quick advanced profiling
osx-bench run --quick --advanced
```

Advanced profiling adds:
- Memory stride throughput sweep + block-size sweep (empirical cache boundary detection)
- Disk queue depth matrix (parallelism analysis)
- CPU thread scaling (efficiency metric)

See [Advanced Profiling](Advanced-Profiling) for details.

### AI/ML Benchmark (v2.0.0+)

```bash
# Run AI benchmark only
osx-bench run --only ai

# Use custom CoreML model
osx-bench run --model-path /path/to/model.mlmodelc

# Skip AI if model not cached (offline mode)
osx-bench run --offline
```

### Repeat Runs (v2.2.0+)

```bash
# Run 3 complete passes and report median scores
osx-bench run --repeats 3

# Combine with other options
osx-bench run --repeats 5 --export results.json
```

The `--repeats` flag runs N complete benchmark passes and selects the median-scoring run for the final report. This reduces variance from thermal fluctuations, background processes, and scheduler effects. Recommended for publishable results.

### Selective Runs

```bash
# CPU only
osx-bench run --only cpu-single,cpu-multi

# GPU only
osx-bench run --only gpu

# Memory and disk only
osx-bench run --only memory,disk
```

### Export JSON

```bash
osx-bench run --export results.json
```

The exported JSON omits the machine ID for privacy.
If advanced profiling is enabled, an `advanced_profiles.json` file is also written next to the export path.

## System Info

```bash
# Brief system info (default)
osx-bench info

# Extended info (GPU, disk, battery)
osx-bench info --extended

# Sensitive info (includes machine ID)
osx-bench info --sensitive
```

Notes:
- `--sensitive` is intended for local use only.
- Battery fields appear only on MacBooks with a battery.
