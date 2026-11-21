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

Since v2.5.0 each AI test prints extra lines (also in the HTML report and JSON):

```
• Neural Engine: 1.15 K IPS ↑
    p50 0.84 ms, p95 1.04 ms · load 149 ms, reload 23 ms
    planned devices: Neural Engine 100/100
    check: cosine 0.9999 vs CPU, same top-1
• Neural Engine Throughput: 1.18 K IPS ↑ (info, not scored)
• Tensor Matmul: 1.60 K GFLOPS ↑ (info, not scored)
• Tensor Matmul 4096: 1.98 K GFLOPS ↑ (info, not scored)
```

- **load / reload** (v2.6.0+): first load in this run, which can include Neural Engine compilation, and a second load from the OS cache

- **planned devices**: operations Core ML plans to run on each device (macOS 14.4+)
- **check**: output compared with the CPU output; a ⚠ marks a failed check (the score is not changed)
- **(info, not scored)**: experimental test, excluded from every score
- **skipped - reason**: the test could not run, for example `Requires macOS 26 or later (Metal 4)`

See [Design Decisions](Design-Decisions) for why these were added.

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
# CPU only (single-core + multi-core)
osx-bench run --only cpu

# GPU only
osx-bench run --only gpu

# Memory and disk only
osx-bench run --only memory,disk
```

Valid `--only` values (comma-separated):

| Value | Runs | Aliases |
|-------|------|---------|
| `cpu` | CPU single-core + multi-core (v2.3.0+) | - |
| `cpu-single` | CPU single-core | `cpusingle` |
| `cpu-multi` | CPU multi-core | `cpumulti` |
| `memory` | Memory | `ram` |
| `disk` | Disk | `storage` |
| `gpu` | GPU | `metal` |
| `ai` | AI/ML | `ml`, `neural`, `coreml` |

Since v2.3.0, unknown values abort with an error instead of being silently ignored:

```
$ osx-bench run --only garbage
Error: Invalid benchmark for --only: garbage. Valid values: cpu, cpu-single, cpu-multi, memory, disk, gpu, ai
```

### Export JSON

```bash
osx-bench run --export results.json
```

The exported JSON omits the machine ID for privacy. It has four top-level blocks:

| Block | Content |
|-------|---------|
| `metadata` (v2.6.0+) | `version` (scores are only comparable within the same scoring version), `quickMode`, `passes` (with `--repeats`, the exported results are the median pass by Total Score) |
| `systemInfo` | Chip, core tiers, RAM, disk and (v2.6.0+) `gpuModel` / `gpuCores`. See [System Info and Privacy](System-Info-and-Privacy#system-info-in-json-exports) |
| `results` | Every test of every category that ran, plus thermal snapshots |
| `scores` | Category scores, Total and AI |

Each test in `results.benchmarks[].tests[]` has `name`, `value`, `unit` and `higherIsBetter`. Since v2.5.0 tests can also include:

| Field | Meaning |
|-------|---------|
| `informational` | `true` for experimental tests that are not scored |
| `skipReason` | Why the test did not run (its `value` is 0) |
| `details.samples` | Number of measured iterations |
| `details.latencyMeanMs`, `latencyP50Ms`, `latencyP95Ms`, `latencyStdDevMs` | Per-iteration latency statistics |
| `details.loadTimeMs` | Core ML model load time for that compute unit (first load in this run) |
| `details.reloadTimeMs` | Second load of the same model, from the OS cache (v2.6.0+) |
| `details.computePlan` | Planned device per operation, e.g. `{"Neural Engine": 100}` |
| `details.validationPassed`, `details.validation` | Output check result and description |
| `details.note` | Test parameters (precision, size, API); for Tensor Matmul 4096 and Neural Engine Throughput also the result of every tile size or in-flight count |

Fields that do not apply are omitted. JSON files from earlier versions can still be read.

**Results from M5/M6 Macs are welcome** for the experimental tests: run `osx-bench run --only gpu,ai --export results.json` and attach the file to a [GitHub issue](https://github.com/carlosacchi/apple-silicon-bench/issues). The export contains no serial number or machine ID.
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

Example (brief):

```
────────────────────────────────────────────
  System Information
────────────────────────────────────────────
  Chip ............................ Apple M1
  Cores .................. 4P + 4E (8 total)
  RAM ................................. 8 GB
  Disk .......................... 251 GB SSD
  Disk Brand ......................... Apple
  Disk Model ............. APPLE SSD AP0256Q
  macOS ............................. 27.0.1
  Thermal ......... 🟢 Normal - No throttling
────────────────────────────────────────────
```

The same block is printed at the start of `osx-bench run`.

Notes:
- `--sensitive` is intended for local use only.
- Battery fields appear only on MacBooks with a battery.
