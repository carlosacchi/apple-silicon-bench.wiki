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
```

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
