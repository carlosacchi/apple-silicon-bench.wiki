# Apple Silicon Bench Wiki

Apple Silicon Bench is a native macOS benchmark tool focused on Apple Silicon Macs (M1 through M6, including Pro, Max and Ultra variants, plus A-series). It measures CPU, GPU, memory, disk, and AI performance with transparent scoring and local-only execution.

## Start Here

- [Getting Started](Getting-Started) - Install or build the binary
- [Usage](Usage) - CLI commands and flags
- [Benchmark Details](Benchmark-Details) - What each test measures
- [Scoring Methodology](Scoring-Methodology) - How scores are calculated
- [Design Decisions](Design-Decisions) - Why the tests work the way they do
- [System Info and Privacy](System-Info-and-Privacy) - Data collected and sensitivity
- [FAQ](FAQ) - Common questions and troubleshooting
- [Roadmap](Roadmap) - Planned features and versioning

## Quick Start

```bash
# Run all benchmarks (default: 10s per category)
osx-bench run

# Quick mode (faster, higher variance)
osx-bench run --quick

# Run selected benchmarks only (cpu = single + multi)
osx-bench run --only cpu,memory,disk

# System info (brief: chip, cores, RAM, disk brand/model/capacity)
osx-bench info

# Extended system info (GPU, disk, battery)
osx-bench info --extended
```

## What You Get

- CPU single-core and multi-core tests
- GPU Metal compute tests
- Memory bandwidth and latency (pointer-chase) tests
- Disk sequential and random I/O tests
- AI/ML tests: Core ML inference on CPU, GPU and Neural Engine (with output check and planned devices), Accelerate matrix multiply, and a separate AI score
- Experimental, unscored tests: Metal 4 tensor matmul (2048 and a 4096 tile sweep), Neural Engine throughput with concurrent predictions, GPU memory bandwidth and DRAM latency
- Thermal state tracking
- Local HTML report saved to `~/Desktop/OSX-Bench-Reports/`

## Links

- Issues: https://github.com/carlosacchi/apple-silicon-bench/issues
- Releases: https://github.com/carlosacchi/apple-silicon-bench/releases
- README: https://github.com/carlosacchi/apple-silicon-bench#readme
