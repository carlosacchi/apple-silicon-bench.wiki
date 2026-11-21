# Roadmap

This page outlines planned features for Apple Silicon Bench.

## Versioning Policy

Starting from v2.0.0, we follow a **feature-based major versioning** scheme:
- **Major (X.0.0)**: New benchmark category or significant feature addition
- **Minor (X.Y.0)**: Enhancements to existing features, new options
- **Patch (X.Y.Z)**: Bug fixes, documentation, baseline calibration

## Completed

### v1.3.0 - GPU Benchmark (Metal) ✅
- Metal compute shaders benchmark (matrix multiplication)
- Image processing tests (Gaussian blur, Sobel edge detection)
- Particle physics simulation

### v1.4.0 - NovaBench-Compatible Disk Patterns ✅
- Disk metrics now use MB/s consistently
- Baselines aligned with NovaBench M1 measurements
- 4MB sequential blocks, 4KB random QD1 pattern

### v2.0.0 - AI & Machine Learning ✅
- CoreML inference benchmark (CPU, GPU, Neural Engine)
- BNNS matrix operations via Accelerate framework
- AI Score reported separately from Total Score (like Geekbench AI)
- Model download system with SHA256 verification
- `--model-path` and `--offline` options

### v2.4.0 - NEON SIMD Multi ✅
- SIMD Multi uses per-core NEON code instead of vDSP, so it scales with core count
- `simd_multi` baseline recalibrated on M1 (100.1 GFLOPS)

### v2.5.0 - AI Benchmark Accuracy ✅
- Neural Engine test uses `.cpuAndNeuralEngine` and reports planned devices per operation
- GPU/ANE outputs checked against the CPU output; failed predictions no longer counted
- "BNNS" renamed "Accelerate Matmul" (2048×2048 in both modes)
- AI baselines calibrated on M1 (they were placeholders)
- p50/p95 latency, model load time and skip reasons in reports and JSON
- Experimental, not scored: Metal 4 tensor matmul (FP16) and GPU memory bandwidth

### v2.6.0 - Measurement Fixes ✅
- Single-core SIMD uses the NEON kernel of SIMD Multi (the vDSP version copied a 4 MB array on every iteration); `simd` baseline recalibrated on M1
- Scored GPU tests timed with GPU timestamps; GPU baselines recalibrated on M1
- JSON exports: run metadata (version, quick mode, passes), GPU model and core count; efficiency cores counted correctly on chips without an efficiency tier
- Experimental, not scored: Tensor Matmul 4096 (tile sweep), Neural Engine Throughput (concurrent predictions), DRAM Latency (256 MB, one access per cache line); model reload time
- See [Design Decisions](Design-Decisions#measurement-fixes-v260)

---

## Planned Releases

### v2.7.0 - Precision and Robustness
**Status**: Planned

- Matrix multiply at several precisions with Metal 4 tensor ops: BF16, INT8, and FP8/FP4 on macOS 27 (each checked on M1 first)
- Min/max in latency statistics; first-call (kernel compile) time for GPU tests
- A benchmark that throws no longer stops the run: it is recorded as failed with a reason and the next benchmark runs
- Score Tensor Matmul and GPU Memory Bandwidth once an M4 run (Tensor Matmul), Tensor Matmul 4096 on M5/M6 and a Max chip (bandwidth) confirm them (AI and GPU scores will change; called out in the CHANGELOG)
- Decide whether DRAM Latency replaces the scored Latency test (Memory score would change)

---

### v3.0.0 - Power & Efficiency
**Status**: Planned

Power monitoring and efficiency metrics:
- Real-time power consumption monitoring (Watts)
- Power efficiency score (GFLOPS per Watt)
- Battery drain test for MacBooks
- Enhanced thermal throttling analysis

---

### v4.0.0 - Media Engine
**Status**: Planned

Hardware video encode/decode benchmarks:
- ProRes encode/decode benchmark (VideoToolbox)
- HEVC/H.264 hardware encoding speed (VideoToolbox)
- Hardware decoder throughput test

---

### v5.0.0 - Real-World Workloads
**Status**: Planned

Practical application benchmarks:
- Swift project compile-time benchmark (requires Xcode on system)
- Archive compression (Compression.framework: LZMA, LZ4, ZLIB)
- JavaScriptCore parsing and execution benchmark
- Mixed workload simulation (concurrent disk+memory+CPU operations)

---

### v6.0.0 - Advanced Memory
**Status**: Planned

Detailed memory subsystem analysis:
- Cache latency tests (L1/L2/SLC or last-level cache)
- Memory bandwidth per core type (P-core vs E-core)
- NUMA-aware memory access patterns

---

## Enhancement Backlog (Minor Versions)

These improvements may be released as minor versions between major releases:

| Feature | Description | Target |
|---------|-------------|--------|
| GPU Memory Transfer | CPU-GPU transfer over unified memory. GPU-side DRAM bandwidth shipped in v2.5.0 (experimental) | TBD |
| Stereo Matching | Depth estimation GPU benchmark | v1.6.0 |
| Rosetta 2 Detection | Warn if running under emulation | v1.5.0 |
| Custom Profiles | Save/load benchmark configurations | v2.1.0 |
| Advanced Repeat/Median | Run multiple advanced iterations and report median | TBD |
| CPU Scaling Split | Show efficiency up to P-core count and beyond | TBD |
| Memory Latency Sweep | Pointer-chasing across working-set sizes/strides | TBD |
| Multi-threaded Memory Bandwidth | Aggregate read/write/copy across all cores so Pro/Max/Ultra bandwidth is visible (requires M1 baseline recalibration) | TBD |
| Per-tier Core Reporting | Show each core tier separately in reports and advanced CPU scaling. Detection shipped in v2.3.0 | TBD |

---

## Future (Long-Term)

Features for consideration in future major versions:

- **Online Leaderboard**: Community comparisons and rankings
- **Historical Tracking**: Performance trends over time for your machine
- **USB/Thunderbolt**: External device bandwidth testing
- **Geekbench Export**: Compatible score export format for comparison

---

## Contributing

Have a feature request? Open an issue on [GitHub](https://github.com/carlosacchi/apple-silicon-bench/issues).

## Version History

See the [CHANGELOG](https://github.com/carlosacchi/apple-silicon-bench/blob/main/CHANGELOG.md) for detailed release notes.
