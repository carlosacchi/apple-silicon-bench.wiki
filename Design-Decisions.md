# Design Decisions

This page explains why the benchmarks work the way they do. It covers the choices made in v2.5.0 (AI benchmark accuracy). For what each test measures see [Benchmark Details](Benchmark-Details), for how scores are computed see [Scoring Methodology](Scoring-Methodology).

## Principles

- **Measure one thing per test.** If a test can silently move to another unit (GPU instead of Neural Engine), its number is not comparable across machines.
- **A wrong result is worse than no result.** A test that cannot run reports a reason instead of a 0 or an inflated value.
- **Baselines come from real M1 runs.** M1 = 1000 in every category. Placeholder or estimated baselines are replaced as soon as they can be measured.
- **New tests start unscored.** A test enters a score only after it has been checked on the chips it is meant to tell apart.
- **No downloads beyond the one Core ML model**, no Python and no third-party runtime. The binary stays ~2 MB.

## AI/ML Benchmark (v2.5.0)

### Neural Engine test uses `.cpuAndNeuralEngine`

Until v2.4.0 the test used `.all`, which lets Core ML place layers on the GPU too. The result could mix GPU and Neural Engine throughput, and the share could change between chips and macOS versions. `.cpuAndNeuralEngine` limits fallback to the CPU, so a fast result can only come from the Neural Engine.

### Planned devices, not a runtime trace

The public API has no way to confirm where an operation actually ran. `MLComputePlan` (macOS 14.4+) is the closest thing: it reports the device Core ML plans to use for each operation. The report shows these counts (on M1 all 100 MobileNetV2 operations are planned on the Neural Engine) and labels them as planned. It is computed only for the Neural Engine test, the one where placement matters.

### Output check against the CPU

The first CPU prediction is the reference. GPU and Neural Engine outputs must reach cosine similarity ≥ 0.99 with it, and the report says whether the top-1 class matches.

- **Why cosine, not exact equality:** GPU and Neural Engine compute in FP16, so outputs differ slightly from the FP32 CPU result. On M1 the measured similarity is 0.9999.
- **Why a warning and not a 0 score:** a strict check that failed on a legitimate machine would wipe out its score. The warning shows that something is off without hiding the measurement. The threshold can be tightened once results from more chips are available.

### Only successful predictions are counted

Until v2.4.0, `try?` in the measurement loop counted failed predictions as completed, so an error could raise IPS. Now any error during warmup or measurement stops the test and reports the error as the skip reason.

### "BNNS" renamed, `vDSP_mmul` kept

The test was called BNNS but always called `vDSP_mmul`. Switching to `cblas_sgemm` was considered. On M1 both reach the CPU matrix unit (AMX) at similar speed:

| Size | `vDSP_mmul` | `cblas_sgemm` |
|------|-------------|---------------|
| 512×512 | 818 GFLOPS | 831 GFLOPS |
| 1024×1024 | 685 GFLOPS | 619 GFLOPS |
| 2048×2048 | 705 GFLOPS | 528 GFLOPS |

So the code stays and only the name changes: "Accelerate Matmul". The old 25 GFLOPS baseline was a placeholder, not a sign of a slow path.

- **2048×2048 in quick and full mode:** the baseline is measured at one size, so both modes must use it to be comparable. Smaller sizes were also noisier.
- **Total work over total time:** the old code averaged per-iteration rates, which gives too much weight to a few fast iterations.

### Latency statistics and load time

Throughput alone hides jitter. Each test reports p50, p95, standard deviation and sample count. Core ML tests also report model load time per compute unit. The first Neural Engine load after a macOS update includes device compilation, so it is slower and is not part of the score.

### Calibration

AI baselines are the median of 5 full-mode runs on an M1 MacBook Air (8 GB, 7-core GPU, macOS 27.2) with a 45-second cooldown between runs. The same runs gave a GPU score of 964-994, which shows conditions matched the original GPU calibration.

| Test | Median | Range of the 5 runs |
|------|--------|---------------------|
| CPU inference | 104.74 IPS | 71.5-108.0 |
| GPU inference | 174.70 IPS | 150.0-184.2 |
| Neural Engine | 1118.65 IPS | 1080.3-1194.2 |
| Accelerate Matmul | 824.22 GFLOPS | 638.0-840.9 |

CPU inference is the noisiest test, likely because Core ML spreads CPU work across P and E cores differently from run to run. Use `--repeats` for publishable AI results.

## Experimental Tests (not scored)

### Why they are not scored yet

Tensor Matmul exists to show the GPU Neural Accelerators of M5 and later, and there is no M5/M6 data yet. Scoring it now would bake an untested assumption into the AI score. The cost: once these tests are scored, AI scores will change again, so that change will be called out in the CHANGELOG.

### Tensor Matmul: Metal 4 tensor ops

- **Why tensor ops:** they are the Metal API that uses the Neural Accelerators where present, and they run on the shader cores of earlier chips. The same kernel works from M1 (1574 GFLOPS FP16 on M1), so there is a baseline. MPS, MLX or Python would add a dependency or a layer between the test and the hardware.
- **Inline tensors:** tensors are built inside the shader from plain buffers. A classic compute encoder can then bind them, with no Metal 4 command queue.
- **GPU timestamps, 10 dispatches per command buffer:** timing uses `gpuStartTime`/`gpuEndTime`, so CPU launch overhead is not counted. Wall-clock timing of single dispatches would measure the driver as much as the GPU.
- **FP16 inputs, FP32 output:** the common setup for ML inference.
- **Exact inputs:** small multiples of 1/8 and 1/4 are exact in FP16, so sampled outputs can be compared with a CPU dot product.

### GPU Memory Bandwidth

LLM token generation is limited by memory bandwidth. The CPU memory test is single-threaded and cannot show what the GPU reaches. The GPU test copies 256 MB private buffers, larger than the system level cache of current chips, and is timed with GPU timestamps. M1 reaches 57.0 GB/s (theoretical peak ~68 GB/s).

## Build and Release

- **Release binaries are built on the `macos-26` runner** (Xcode 26, macOS 26 SDK). Metal 4 types do not exist in older SDKs.
- **Guard `#if compiler(>=6.2) && arch(arm64)`:** builds with an older SDK, or for x86_64 (CodeQL analysis builds that way, and `Float16` does not exist there), still compile. Tensor Matmul is then skipped with a reason.
- **CI** runs the unit tests and full benchmark runs on `macos-26` and `macos-15`.
- **Unit tests use Swift Testing.** XCTest is not available with Command Line Tools only. Tests cover pure logic (statistics, output check, scoring of informational tests, JSON decoding). Benchmarks are checked by running them.

## Versioning: 2.5.0, not 3.0.0

The AI score is not comparable with earlier versions, and the JSON test name "BNNS" became "Accelerate Matmul". A major release was considered. It is a minor release because:

- the Total Score does not change;
- JSON exports only gain fields (`informational`, `skipReason`, `details`), and files from earlier versions can still be decoded;
- v2.4.0 changed CPU Multi-Core scoring as a minor release too;
- the [Roadmap](Roadmap) reserves major versions for new benchmark categories.

## Considered and Not Done

| Idea | Why not (for now) |
|------|-------------------|
| Synthetic transformer (prefill/decode with random weights) | Without a KV cache and real weights it does not represent LLM performance. Matmul and bandwidth tests cover the same hardware paths more directly |
| LLM tokens/s with a real model | Needs multi-GB model downloads, which goes against a ~2 MB binary with one small model |
| Foundation Models (Apple Intelligence) latency | The model changes with macOS updates, so results would not be comparable over time |
| Multiple precisions (BF16, INT8, FP8, FP4) | Planned. FP8/FP4 tensor types arrive with macOS 27 and must first be checked on M1 like FP16 |
| Dual Neural Engine on M6 | Needs M6 hardware to check whether MobileNetV2 is large enough to use both |
