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

### SIMD (Accelerate)
- What: vectorized operations using vDSP
- How: vector multiply-add, vector add, dot product
- Metric: GFLOPS
- The multi-core variant runs the same operations with explicit NEON code instead of vDSP (v2.4.0+, see below)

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
- **SIMD (v2.4.0+)**: Each worker runs explicit SIMD vectors (`SIMD8<Float>`, compiled to NEON) instead of Accelerate/vDSP. NEON units are private to each core, so throughput scales with core count. Same operations and FLOP accounting as before.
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
- Dense matrix multiplication
- Size: 1024x1024 (quick) or 2048x2048 (normal)
- Metric: GFLOPS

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
- M1 reference: 57.0 GB/s (theoretical peak ~68 GB/s)
- Why: LLM token generation is limited by memory bandwidth, and the CPU memory test does not show what the GPU can reach

### GPU Parameters

| Parameter | Quick Mode | Normal Mode |
|-----------|------------|-------------|
| Matrix size | 1024×1024 | 2048×2048 |
| Particle count | 100,000 | 1,000,000 |
| Image size (blur/edge) | 2048×2048 | 4096×4096 |

### GPU Notes
- Metal shaders are compiled at runtime from inline source (SPM compatible)
- Texture data is heap-allocated to avoid stack overflow on large images (v2.1.1+)
- Uses deterministic patterns for reproducibility
- If Metal is unavailable, GPU tests return 0 and are scored as "Failed"; since v2.5.0 the report also shows the reason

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
- **Load time**: time to load the model for each compute unit. The first Neural Engine load after a macOS update includes device compilation and is slower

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
