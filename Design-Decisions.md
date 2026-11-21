# Design Decisions

This page explains why the benchmarks work the way they do. It covers the choices made in v2.5.0 (AI benchmark accuracy) and v2.6.0 (measurement fixes after the first M5 Pro and M6 results). For what each test measures see [Benchmark Details](Benchmark-Details), for how scores are computed see [Scoring Methodology](Scoring-Methodology).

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

## Measurement Fixes (v2.6.0)

The first M5 Pro and M6 results (v2.5.0, November 2026) showed numbers that did not fit the hardware. Each one was traced to the code before changing anything, and checked on the baseline M1.

### Single-core SIMD: an array copy, not a matrix unit

M6 scored 16.8 GFLOPS against 25-29 on M5 Pro, although its Integer and Float results were higher, and M5 Pro varied 14% between runs. The first guess was the shared matrix unit (AMX/SME), the problem fixed for SIMD Multi in v2.4.0. The code showed something simpler:

- `vDSP_vma(vectorA, 1, vectorB, 1, vectorC, 1, &vectorC, 1, ...)` passes the same Swift array as input and as `inout` output. Swift then copies the 4 MB array on every call (checked: the buffer address changes after the call).
- The vectors were 1M floats (12 MB together), so the test streamed through L2 and the system level cache.

On M1, same operations and FLOP accounting:

| Variant | GFLOPS |
|---------|--------|
| v2.5.0 code | 10-11 |
| Same operations, no copy | 16-19 |
| Data in L1 (8K floats) | ~29 |

The test now runs the NEON kernel of SIMD Multi (`SIMDWorkload`): data stays in L1, NEON units are private per core, and single and multi-core measure the same per-core work. It is a scoring change, so the baseline was recalibrated (21.50 GFLOPS).

### Scored GPU tests: GPU timestamps

Compute, Particles, Blur and Edge were timed with the CPU clock around `commit()` and `waitUntilCompleted()` of one dispatch. On M1 an empty dispatch takes ~0.14 ms that way and ~0.007 ms of GPU time. Particles takes ~0.3 ms per iteration on M5 Pro, so a large share of the measured time was submission and completion latency, and fast GPUs were under-reported. The experimental tests already used GPU timestamps; now every GPU test does, through one helper (`GPUTiming`), and reports total work over total GPU time.

On M1 the change raised Particles by 38%, Edge by 14% and Blur by 5%, and left Compute (~115 ms per dispatch) unchanged. Fixing only the timing and keeping the old baselines would have raised every chip's GPU score, M1 included, so the baselines were recalibrated.

### Core tiers in JSON exports

`coresEfficiency` counted the slowest tier as efficiency cores when no tier was named "Efficiency". That rule was meant for kernels without tier names, but `getCoreLevels()` already names those tiers "Efficiency", so it only ever applied to chips without an efficiency tier: an M5 Pro (6 Super + 12 Performance) was exported as 6 + 12E. Only tiers named "Efficiency" count now. `coreLevels` and the HTML report were already correct.

### Run metadata and GPU cores in JSON exports

Per-core GPU comparisons (is Tensor Matmul faster per core on M5 because of the Neural Accelerators?) need the GPU core count, which `SystemInfo` read but did not export. The baseline M1 shows why it matters: it has a 7-core GPU, while comments and per-core estimates assumed 8. Exports also lacked the app version, so files from before and after a scoring change could not be told apart. Both are added; the fields are new, so older files still decode.

### Calibration (v2.6.0)

Median of 5 full-mode runs (`scripts/calibrate-baselines.sh`, 60-second cooldown) on the M1 MacBook Air (8 GB, 7-core GPU, macOS 27.2.1), with other apps closed. The first attempt, with a browser and editor open and 4 GB of swap, moved unchanged tests by up to 12% (Integer −12%, Float −7%) and was discarded. The tests that did not change act as controls:

| Control (unchanged) | Baseline | Median now |
|---------------------|----------|------------|
| Integer | 1570 | 1566 (−0.3%) |
| Float | 126.8 | 126.6 (−0.2%) |
| GPU Compute (timing change has no effect on long dispatches) | 149.2 | 148.52 (−0.5%) |

| Recalibrated | Median | Range |
|--------------|--------|-------|
| SIMD (single-core) | 21.50 GFLOPS | 21.42-21.66 |
| GPU Compute | 148.52 GFLOPS | 148.46-148.93 |
| GPU Particles | 1260.12 Mparts/s | 1234.88-1263.74 |
| GPU Blur | 1970.70 MP/s | 1943.67-1971.09 |
| GPU Edge | 6164.56 MP/s | 5814.58-6190.74 |

SIMD Multi was not recalibrated: its kernel moved to a shared file without changes. An A/B run against the v2.5.0 binary was too noisy to show anything (the old binary alone gave 97.4 and 91.0 GFLOPS on two runs).

## Experimental Tests (not scored)

### Why they are not scored yet

Tensor Matmul exists to show the GPU Neural Accelerators of M5 and later. The first M5 Pro and M6 runs (v2.5.0) are consistent with that: 15.7-16.1 K and 10.2-10.4 K GFLOPS against 1574 on M1, with a zero-error check. Two results are still missing before it can be scored:

- **An M4 run.** M4 is the last chip without Neural Accelerators. If its Tensor Matmul / GPU Compute ratio stays near M1's (~10.5) while M5 and M6 are at ~20, the jump comes from the accelerators, not the generation. The ratio alone is a weak control, because GPU Compute is a naive kernel limited by caches, not ALUs.
- **Tensor Matmul 4096 on M5/M6.** On M1 the 64×32 tile of the 2048 test is far from the best tile (1232 vs 1980 GFLOPS at 4096). If the same holds on M5, the 2048 test under-reports the accelerators, and the scored version should use a better tile.

GPU Memory Bandwidth reaches 79-88% of published bandwidth on M1, M6 and M5 Pro. One run on a Max chip, the hardest to saturate with one copy kernel, would be enough to score it.

The cost: once these tests are scored, AI and GPU scores will change again, so that change will be called out in the CHANGELOG.

### Tensor Matmul: Metal 4 tensor ops

- **Why tensor ops:** they are the Metal API that uses the Neural Accelerators where present, and they run on the shader cores of earlier chips. The same kernel works from M1 (1574 GFLOPS FP16 on M1), so there is a baseline. MPS, MLX or Python would add a dependency or a layer between the test and the hardware.
- **Inline tensors:** tensors are built inside the shader from plain buffers. A classic compute encoder can then bind them, with no Metal 4 command queue.
- **GPU timestamps, 10 dispatches per command buffer:** timing uses `gpuStartTime`/`gpuEndTime`, so CPU launch overhead is not counted. Wall-clock timing of single dispatches would measure the driver as much as the GPU.
- **FP16 inputs, FP32 output:** the common setup for ML inference.
- **Exact inputs:** small multiples of 1/8 and 1/4 are exact in FP16, so sampled outputs can be compared with a CPU dot product.

### GPU Memory Bandwidth

LLM token generation is limited by memory bandwidth. The CPU memory test is single-threaded and cannot show what the GPU reaches. The GPU test copies 256 MB private buffers, larger than the system level cache of current chips, and is timed with GPU timestamps. M1 reaches 57.0-60.1 GB/s (theoretical peak ~68 GB/s), M6 134 GB/s, M5 Pro 251-257 GB/s.

### Tensor Matmul 4096: a tile sweep (v2.6.0)

The 2048 test uses one tile (64×32, 4 simdgroups). Instead of guessing a better one for chips that are not available for testing, the 4096 variant runs three tiles and reports the fastest that passes the check, listing all of them in the note. The 2048 test is unchanged, so v2.5.0 results stay comparable. C is cleared between tiles, so a tile that writes nothing cannot pass with the previous tile's output. The cost is ~2 s on M1 (~90 ms per 4096 matmul) and much less on newer chips.

### Neural Engine Throughput (v2.6.0)

The scored Neural Engine test calls `prediction(from:)` in a loop, one at a time, so its IPS is 1 / latency (M6: 2341 IPS = 1 / 0.427 ms). That number cannot show whether a chip, M6 for example, can run more than one MobileNetV2 inference at once. The throughput test keeps 2, 4 and 8 predictions in flight with the async Core ML API and reports the best. On M1, with one Neural Engine, it adds ~3%, and per-prediction latency grows with the count (p50 6.7 ms with 8 in flight): the expected result for a single engine. It is a separate test because changing the scored one would change what the AI score means.

Part of M6's +21% over M5 Pro in the sequential test may come from the CPU side: at ~0.4-0.5 ms per inference, the fixed cost of each Core ML call is a sizeable share and depends on CPU speed.

### DRAM Latency (v2.6.0)

M6 measured 22 ns and M5 Pro 42-48 ns in the scored Latency test, too low for DRAM (~100 ns or more). The cause is not prefetching: the chase is a random permutation. The 32 MB buffer holds one pointer per 8 bytes, so 16 pointers share each 128-byte line, and on chips with large caches many accesses hit L2 or the system level cache. Measured on M1 with a C probe:

| Buffer | One pointer per 8 bytes (scored test) | One pointer per 128-byte line |
|--------|----------------------------------------|-------------------------------|
| 32 MB | 72 ns | 103-109 ns |
| 256 MB | 105-110 ns | 112 ns |
| 1 GB | 133 ns | 114 ns |

DRAM Latency uses 256 MB and one pointer per line in a single random cycle (Sattolo's algorithm). It reports 107 ns on M1. The scored test stays as it is for now: replacing it changes the Memory score, and the decision should wait for DRAM Latency results from more chips.

### Model reload time (v2.6.0)

The Neural Engine load time on M6 was 845 ms in one run and 48 ms in the next: the first load compiles the model for the Neural Engine and the OS caches the result. Each Core ML test now loads the model twice and reports both, so a cold and a warm load are not compared with each other.

## Build and Release

- **Release binaries are built on the `macos-26` runner** (Xcode 26, macOS 26 SDK). Metal 4 types do not exist in older SDKs.
- **Guard `#if compiler(>=6.2) && arch(arm64)`:** builds with an older SDK, or for x86_64 (CodeQL analysis builds that way, and `Float16` does not exist there), still compile. Tensor Matmul is then skipped with a reason.
- **CI** runs the unit tests and full benchmark runs on `macos-26` and `macos-15`.
- **Unit tests use Swift Testing.** XCTest is not available with Command Line Tools only. Tests cover pure logic (statistics, output check, scoring of informational tests, JSON decoding). Benchmarks are checked by running them.

## Versioning: 2.6.0

CPU Single-Core, GPU and Total scores change for every chip except M1, and the JSON export gains fields. Like 2.4.0 and 2.5.0, it is a minor release: no command or option is removed, no test is renamed, and earlier JSON files still decode.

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
| Dual Neural Engine on M6 | Partly addressed by Neural Engine Throughput (v2.6.0). If M6 does not gain from concurrency either, a larger model or batched predictions are the next step |
| Replace the scored Latency test with DRAM Latency | Changes the Memory score for every chip. DRAM Latency (v2.6.0) collects data first. The scored test is also sensitive to machine state: on the baseline M1 it measured 72 ns in v2.6.0 runs, against a 54.95 ns baseline |
| Score Tensor Matmul and GPU Memory Bandwidth | Waiting for an M4 run, Tensor Matmul 4096 on M5/M6 and a Max chip for bandwidth, see above |
