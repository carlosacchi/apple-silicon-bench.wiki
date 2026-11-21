# Benchmark Details

This page describes the workloads used in each benchmark category. All tests are native Swift and run locally.

## CPU Single-Core

Single-threaded CPU performance across mixed workloads.

### Integer
- What: 64-bit integer arithmetic
- How: tight loop with add, multiply, shift, and XOR
- Metric: Mops/s (millions of operations per second)

### Floating Point
- What: double-precision math
- How: multiply, sqrt, sin/cos operations
- Metric: Mops/s

### SIMD (NEON, v2.6.0+)
- What: vectorized single-precision math
- How: vector multiply-add, vector add, dot product on 8K-float vectors (96 KB, fits in L1), with explicit SIMD vectors (`SIMD8<Float>`, compiled to NEON)
- Metric: GFLOPS (6 operations per element)
- Same kernel as SIMD Multi, so the multi/single ratio reflects core count and scaling only
- M1 baseline: 21.50 GFLOPS

> **Fixed in v2.6.0: single-core SIMD measured memory, not SIMD.** Until v2.5.0 the test used `vDSP` on 1M-float vectors (12 MB) and passed the same Swift array to `vDSP_vma` as input and as `inout` output, which made Swift copy the 4 MB array on every iteration. On M1 the same operations ran at 10-11 GFLOPS as written, 16-19 GFLOPS without the copy and ~29 GFLOPS with data in L1. Results varied 14% between runs on M5 Pro, and M6 (16.8 GFLOPS) scored below M5 Pro (25-29 GFLOPS) although its Integer and Float results were higher. The baseline changed from 8.84 to 21.50 GFLOPS, so CPU Single-Core scores from v2.6.0 are not comparable with earlier versions.

### Cryptography
- What: AES-256-GCM encryption + SHA-256 hashing
- How: encrypt a data buffer and hash ciphertext
- Metric: MB/s throughput

### Compression
- What: LZFSE compression + decompression
- How: compress and decompress a buffer
- Metric: MB/s throughput (combined)

## CPU Multi-Core

Same tests as single-core, executed in parallel across all available CPU cores.

- Uses Swift TaskGroup for parallel execution
- Totals throughput across tasks
- Score is normalized by core count (see Scoring Methodology)
- **SIMD (v2.1.6+)**: Uses 8K-element vectors (~96KB per core) that fit in L1 cache, ensuring the test is compute-bound. Previous versions used 1M-element vectors (12MB) which caused memory bandwidth contention across cores.
- **SIMD (v2.4.0+)**: Each worker runs explicit SIMD vectors (`SIMD8<Float>`, compiled to NEON) instead of Accelerate/vDSP. NEON units are private to each core, so throughput scales with core count. Same operations and FLOP accounting as before. Since v2.6.0 the single-core test runs the same kernel.
- **Worker count (v2.3.0+)**: One task per logical CPU across all core tiers reported by the kernel (`hw.nperflevels`), not just the first two.

> **Resolved in v2.4.0: SIMD Multi did not scale with core count.** Up to v2.3.0 the test used Accelerate (`vDSP`), which on Apple Silicon can run on a matrix unit shared by each CPU cluster. Throughput scaled with clusters rather than cores and dropped when more threads competed for the unit:
> - 18-core M5 Pro/Max reached only ~1.6x the single-core value (~39 GFLOPS), while Integer and Crypto scaled ~15x.
> - M6 (2S + 4P + 6E): ~80 GFLOPS with 6 threads (v2.2.0, two tiers detected) but ~59 GFLOPS with all 12 threads (v2.3.0).
> - M1: `vDSP` saturated at ~42 GFLOPS with 8 threads; the NEON version reaches ~100 GFLOPS.
>
> The NEON rewrite needed a new M1 baseline, so CPU Multi-Core scores from v2.4.0 are not comparable with earlier versions.

## Memory

Unified memory subsystem performance.

### Sequential Read
- Linear read of a 256 MB buffer
- Page-aligned allocation with optional mlock
- Metric: GB/s

### Sequential Write
- Linear write of a 256 MB buffer
- Page-aligned allocation with optional mlock
- Metric: GB/s

### Copy
- memcpy between two 256 MB buffers
- Page-aligned allocation with optional mlock
- Metric: GB/s

### Latency
- Pointer-chase random access
- 32 MB working set, 10M accesses
- Metric: ns (lower is better)
- The chase is a random permutation of every 8-byte slot, so 16 slots share each 128-byte cache line and many accesses hit L2 or the system level cache. The result depends on cache size as much as on DRAM: M1 ~55-72 ns, M5 Pro 42-48 ns, M6 22 ns. Use DRAM Latency below for memory latency

### DRAM Latency (experimental, not scored, v2.6.0+)
- Pointer chase over a 256 MB buffer, one access per cache line (128 bytes), in a single random cycle (Sattolo's algorithm): no two consecutive accesses share a line and there is no stride for a prefetcher to follow
- 2M accesses per pass after a warmup, median of 5 passes (2 in quick mode); fixed passes, so the scored tests keep their timing
- With 16 KB pages, 256 MB is beyond TLB reach, so page walks are included, as for any large random working set
- Metric: ns (lower is better)
- M1 reference: 107 ns

> **Single-threaded by design.** Read/Write/Copy run on one thread, so they measure what one core can pull from unified memory (~50-85 GB/s on M5/M6 class chips). They do not measure the chip's total bandwidth (hundreds of GB/s on Max/Ultra). The Memory score therefore does not grow with Pro/Max/Ultra memory controllers, and latency carries real weight. A multi-threaded bandwidth test is on the [Roadmap](Roadmap).

**Note**: Advanced profiling adds stride throughput and block-size sweeps for empirical cache boundary detection. Those sweeps report throughput vs stride/size, not latency.

## Disk

Storage performance with cache bypass. Patterns are **NovaBench-compatible** for direct comparison.

### Why NovaBench-Compatible?

We align with [NovaBench](https://novabench.com/) patterns to enable meaningful cross-tool comparisons:
- **Sequential**: 4MB blocks (NovaBench uses up to 8 simultaneous)
- **Random**: 4KB blocks, QD1 (one operation at a time)
- **All metrics in MB/s** for consistency

### Setup
- Creates a unique temp directory per run
- Uses O_NOFOLLOW to prevent symlink attacks
- Uses F_NOCACHE to bypass the filesystem cache
- Uses F_FULLFSYNC to force sync to physical media

### Sequential Write
- 4 MB chunks into a 256 MB (quick) or 1 GB (normal) file
- Cache bypass + final sync
- Metric: MB/s

### Sequential Read
- 4 MB chunks from a 256 MB (quick) or 1 GB (normal) file
- File is synced before reading to ensure cold read
- Metric: MB/s

### Random Write
- 4 KB writes at random offsets in a 256 MB sparse file
- QD1 pattern (one I/O at a time)
- Metric: MB/s (converted from IOPS × 4KB / 1MB)

### Random Read
- 4 KB reads at random offsets in a 256 MB file
- QD1 pattern (one I/O at a time)
- Metric: MB/s (converted from IOPS × 4KB / 1MB)

### Disk Parameters

| Parameter | Quick Mode | Normal Mode |
|-----------|------------|-------------|
| Sequential file size | 256 MB | 1 GB |
| Sequential chunk size | 4 MB | 4 MB |
| Random file size | 512 MB | 1 GB |
| Random block size | 4 KB | 4 KB |
| Random operations | 500 | 2,000 |

### Disk I/O Volume (per iteration)

Disk tests run repeatedly for the selected duration, so total bytes scale with duration and drive speed. Per iteration of each subtest:
- **Sequential write/read**: writes/reads the sequential file size (256 MB quick / 1 GB normal) in 4 MB blocks, then syncs
- **Random write**: 500/2,000 operations of 4 KB each (about 2 MB / 8 MB total), then final sync
- **Random read**: 500/2,000 operations of 4 KB each (about 2 MB / 8 MB total); each iteration also creates and syncs a 512 MB / 1 GB file to keep reads cold

Cache bypass is best-effort; macOS VM and SSD controller caches can still influence results.

### Comparison with NovaBench

| Metric | Our Tool (M1) | NovaBench M1 | Why Different |
|--------|---------------|--------------|---------------|
| Seq Read | ~2180 MB/s | 3356 MB/s | We use F_NOCACHE |
| Seq Write | ~700 MB/s | 3279 MB/s | We use F_FULLFSYNC |
| Rand Read | ~43 MB/s | 166 MB/s | 1GB file exceeds cache |
| Rand Write | ~17 MB/s | 761 MB/s | F_NOCACHE + final sync |

**Note**: Our tool measures **actual disk performance** (what you'd see in real workloads), not cache throughput. NovaBench numbers include filesystem cache effects, which makes them higher but less representative of sustained I/O performance.

## GPU (Metal)

Integrated GPU compute benchmarks using Metal.

### Compute (Matrix Multiply)
- Dense matrix multiplication, naive kernel (one thread per output element, no tiling)
- Size: 1024x1024 (quick) or 2048x2048 (normal)
- Metric: GFLOPS
- Limited by the cache hierarchy, not by ALU throughput (149 GFLOPS on M1, ~6% of the 2.3 TFLOPS FP32 peak of its 7-core GPU), so it is not a reference for peak GPU compute. Tensor Matmul measures an optimized matmul

### Particles Simulation
- N-body style simulation
- Particles: 100,000 (quick) or 1,000,000 (normal)
- Metric: Mparts/s

### Gaussian Blur
- 5x5 convolution on an image
- Size: 2048x2048 (quick) or 4096x4096 (normal)
- Metric: MP/s

### Edge Detection (Sobel)
- Sobel filter on the same image size
- Metric: MP/s

### Memory Bandwidth (experimental, not scored, v2.5.0+)
- GPU copy kernel (one `float4` read and one write per thread) over private GPU buffers
- Size: 128 MB (quick) or 256 MB (normal) per buffer, larger than the system level cache of current chips
- Metric: GB/s (bytes read + written per second of GPU time, 8 dispatches per command buffer)
- M1 reference: 57.0 GB/s in v2.5.0, 60.1 GB/s in the v2.6.0 calibration runs (theoretical peak ~68 GB/s)
- v2.5.0 runs on newer chips: M6 134 GB/s, M5 Pro 251-257 GB/s. Against published bandwidth (M1 68 GB/s, M6 up to 170 GB/s, M5 Pro 307 GB/s) that is 79-88% on all three, so the test saturates memory on very different chips. A Max chip, the hardest to saturate with one copy kernel, has not been measured yet
- Why: LLM token generation is limited by memory bandwidth, and the CPU memory test does not show what the GPU can reach

### GPU Parameters

| Parameter | Quick Mode | Normal Mode |
|-----------|------------|-------------|
| Matrix size | 1024×1024 | 2048×2048 |
| Particle count | 100,000 | 1,000,000 |
| Image size (blur/edge) | 2048×2048 | 4096×4096 |

### GPU Notes
- **Timing (v2.6.0+)**: every GPU test uses GPU timestamps (`gpuStartTime`/`gpuEndTime`) and reports total work over total GPU time, after one warmup dispatch. Until v2.5.0 Compute, Particles, Blur and Edge used the CPU clock around commit and wait, which adds ~0.14 ms of submission and completion latency per dispatch on M1. That was a large share of short dispatches on fast GPUs (Particles takes ~0.3 ms per iteration on M5 Pro). On M1 the change raised Particles by 38%, Edge by 14% and Blur by 5%, and left Compute unchanged; the M1 baselines were recalibrated
- Metal shaders are compiled at runtime from inline source (SPM compatible)
- Texture data is heap-allocated to avoid stack overflow on large images (v2.1.1+)
- Uses deterministic patterns for reproducibility
- If Metal is unavailable, GPU tests return 0 and are scored as "Failed"; since v2.5.0 the report also shows the reason, and since v2.6.0 a failed kernel or command buffer does too

## AI/ML (v2.0.0+)

Neural Engine and machine learning inference benchmarks using CoreML and Accelerate. The reasons behind the v2.5.0 changes are in [Design Decisions](Design-Decisions#aiml-benchmark-v250).

### Why a Separate AI Score?

The AI/ML score is **not included** in the Total Score. This mirrors Geekbench AI's approach:
- AI workloads have different characteristics than traditional benchmarks
- Neural Engine performance varies significantly between chip generations
- Users may care about AI performance independently from general compute

### Core ML Inference Tests

All Core ML tests use the same model (MobileNetV2 image classification) with different compute units:

#### CPU Inference
- **What**: Core ML inference using CPU-only
- **Compute Units**: `.cpuOnly`
- **Metric**: IPS (inferences per second)
- **Measures**: CPU's ability to run ML models without GPU/ANE
- Its first output is the **reference** for the GPU and Neural Engine checks

#### GPU Inference
- **What**: Core ML inference using GPU
- **Compute Units**: `.cpuAndGPU`
- **Metric**: IPS (inferences per second)
- **Measures**: GPU's ability to accelerate ML inference

#### Neural Engine Inference
- **What**: Core ML inference on the Neural Engine
- **Compute Units**: `.cpuAndNeuralEngine` (v2.5.0+). Until v2.4.0 the test used `.all`, which let Core ML run layers on the GPU as well
- **Metric**: IPS (inferences per second)
- **Measures**: ANE throughput for supported operations
- **Planned devices**: On macOS 14.4+ the report lists how many model operations Core ML plans to run on each device (`MLComputePlan`). On M1 with MobileNetV2 all 100 operations are planned on the Neural Engine. This is the planned placement, not a runtime trace

#### Measurement and Checks (v2.5.0+)
- Only successful predictions are counted. An error during warmup or measurement marks the test as skipped with the error message (before v2.5.0 failed predictions were counted as completed)
- **Output check**: GPU and Neural Engine outputs are compared with the CPU output (cosine similarity ≥ 0.99, top-1 class reported). FP16 on GPU/ANE gives small differences; a failed check is shown as a warning and does not change the score
- **Latency**: p50, p95, standard deviation and sample count per test
- **Load time**: time to load the model for each compute unit. The first Neural Engine load after a reboot or macOS update includes device compilation and is slower (845 ms on M6 the first time, 48 ms afterwards). Since v2.6.0 the model is loaded a second time and both are shown ("reload" uses the OS cache), so the two cases are not mixed up when comparing runs

#### Neural Engine Throughput (experimental, not scored, v2.6.0+)
- **What**: the Neural Engine test with several predictions in flight, using the async Core ML API (macOS 14+)
- **How**: 2, 4 and 8 concurrent predictions, 0.5 s each (0.25 s in quick mode); the best IPS is reported and the note lists every count
- **Why**: the scored Neural Engine test runs one prediction at a time, so its IPS is 1 / latency. It cannot show whether a chip can run more than one MobileNetV2 inference at once, for example on M6, described as having two Neural Engines. In v2.5.0 runs M6 reached 2341 IPS against 1927-1940 on M5 Pro (+21%), with p50 latency 0.42 vs 0.52 ms
- **M1 reference**: 1181 IPS with 8 in flight, against 1146 IPS sequential: with one Neural Engine, concurrency adds ~3%
- Same output check as the sequential test

### Accelerate Matmul

- **What**: FP32 matrix multiplication with `vDSP_mmul` (Accelerate)
- **Size**: 2048×2048 in both quick and normal mode (v2.5.0+; before: 512 / 1024)
- **Metric**: GFLOPS, total work divided by total time
- **Measures**: The CPU matrix unit used by Accelerate (AMX on M1-M3, SME on M4 and later), not plain NEON code
- Named "BNNS" until v2.4.0, although it never used BNNS

### Tensor Matmul (experimental, not scored)

- **What**: FP16 matrix multiplication (FP32 output) through Metal 4 tensor ops (`MetalPerformancePrimitives` `matmul2d`)
- **Size**: 2048×2048, 10 dispatches per command buffer, timed with GPU timestamps
- **Metric**: GFLOPS
- **Why**: Tensor ops are the Metal API that uses the GPU Neural Accelerators on M5 and later. On earlier chips the same kernel runs on the shader cores, so M1 works as a baseline
- **Check**: sampled elements compared with a CPU dot product
- **Requires**: macOS 26 or later at run time, and a binary built with the macOS 26 SDK (Xcode 26) for arm64. Release binaries meet this. Otherwise the test is skipped with a reason
- **Timing**: GPU timestamps (`gpuStartTime`/`gpuEndTime`), so CPU launch overhead is excluded
- Not part of the AI score until results from M5/M6 confirm it behaves as expected
- v2.5.0 runs: M6 10.2-10.4 K GFLOPS, M5 Pro 15.7-16.1 K GFLOPS, against 1574 on M1, with a zero-error check on both. Relative to the GPU Compute test, the ratio goes from ~10.5 on M1 to ~19.5 on M6 and ~22.4 on M5 Pro. An M4 result (the last chip without Neural Accelerators) would show whether the jump comes from the accelerators or from the generation

### Tensor Matmul 4096 (experimental, not scored, v2.6.0+)

- **What**: the same kernel at 4096×4096, run with 64×32, 64×64 and 128×64 tiles (4 simdgroups each); the fastest tile that passes the check is reported, and the note lists every tile
- **Why**: one tile size does not show whether the 2048 test leaves throughput unused. Larger tiles load each input element once for more multiply-adds. On M1: 64×32 1232 GFLOPS, 64×64 1855 GFLOPS, 128×64 1980 GFLOPS (~86% of the published FP32 peak, 2.3 TFLOPS for the 7-core M1 GPU), against 1599 for the 2048 test
- **Timing**: GPU timestamps, 2 dispatches per command buffer (one 4096 matmul is 8× the work of a 2048 one)
- **Check**: C is cleared before each tile, so a tile cannot pass with an earlier tile's output

### AI Model Management

The benchmark downloads a CoreML model from Apple's official ML assets on first run:
- **Model**: MobileNetV2 image classification (~17MB source)
- **Source**: `ml-assets.apple.com` (Apple's official CoreML model repository)
- **Compilation**: Compiled locally using CoreML framework (no Xcode required)
- **Cache**: `~/Library/Application Support/osx-bench/models/`
- **Offline mode**: Use `--offline` to skip if model not cached
- **Custom model**: Use `--model-path` for local `.mlmodelc` models

### AI Test Parameters

| Parameter | Quick Mode | Normal Mode |
|-----------|------------|-------------|
| Warmup iterations | 5 | 20 |
| Min iterations | 5 | 10 |
| Max iterations | 1,000 | 10,000 |
| Accelerate matmul size | 2048×2048 | 2048×2048 |
| Tensor matmul duration | 0.5 s | 1.5 s |
| Tensor matmul 4096 duration | 0.25 s per tile | 0.5 s per tile |
| Neural Engine throughput duration | 0.25 s per count | 0.5 s per count |

### AI Notes

- Neural Engine availability depends on macOS version and chip
- Core ML decides layer scheduling: with `.cpuAndNeuralEngine` unsupported operations fall back to the CPU, never the GPU
- Input is synthetic (deterministic pattern for reproducibility)
- Results comparable to Geekbench AI methodology (see Geekbench AI Workloads paper)

## Thermal Monitoring

Thermal state is tracked during a run using the macOS public API:

- Nominal
- Fair
- Serious
- Critical

If throttling is detected, scores may be lower than peak performance.

## Duration Modes

| Mode | Flag | Duration | Use Case |
|------|------|----------|----------|
| Quick | --quick | ~3s per category | Fast iteration |
| Normal | default | 10s per category | Standard runs |
| Custom | -d N | N seconds | Tuned runs |
| Stress | --stress | ~60s per category | Sustained performance |
| Repeat | --repeats N | N × full run | Publishable results (median) |
