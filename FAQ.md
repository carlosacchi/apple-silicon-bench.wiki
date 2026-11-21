# FAQ

## Scores

### Why is my M1 scoring ~2800 instead of ~1000?

You're using an old version with incorrect baselines. Update to **v1.3.2 or later** which has correctly calibrated baselines from real M1 measurements.

The **AI score** had the same problem until v2.4.0: its baselines were placeholders and an M1 scored ~2900. Since v2.5.0 they are calibrated on M1, which now scores ~1000.

### Why did my AI score drop with v2.5.0?

The AI baselines were placeholders before v2.5.0 and are now real M1 measurements, so every chip's AI score went down by roughly 3x. The Neural Engine test also stopped letting Core ML use the GPU. AI scores from v2.5.0 cannot be compared with earlier ones. The Total Score did not change. See [Scoring Methodology](Scoring-Methodology#ai-baseline-reference-values-v250).

### Why did my CPU Single-Core and GPU scores change with v2.6.0?

Two tests measured the wrong thing and were fixed. Single-core SIMD copied a 4 MB array on every iteration and was limited by memory, so it now runs the same NEON kernel as SIMD Multi. The GPU tests included ~0.14 ms of CPU-side submission latency per dispatch, which hid part of the speed of fast GPUs, so they are now timed on the GPU. Both baselines were recalibrated on M1, which still scores ~1000. Other chips score higher than with v2.5.0, especially in GPU. CPU Single-Core, GPU and Total scores from v2.6.0 cannot be compared with earlier ones; the JSON export now records the version (`metadata.version`). See [Design Decisions](Design-Decisions#measurement-fixes-v260).

### Why is my score different on each run?

Normal variance of 2-5% is expected due to:
- Background processes
- Thermal state
- System load
- Disk activity

For best results:
1. Close other apps
2. Let the system cool down
3. Run in normal mode (not quick)
4. Compare multiple runs

### Why is my M1 score not exactly 1000?

The baseline reflects typical M1 results, but individual systems vary. A score between roughly 950 and 1050 on an M1 is normal.

### Why is my Disk score very high (>2000)?

**It may be legitimate.** Modern Apple SSDs (especially M5 Pro/Max models) can reach 8-10+ GB/s sequential throughput. The plausibility warning only appears above 10000 MB/s + 4000 MB/s per TB of capacity (v2.3.0+).

For older chips, high disk scores may indicate cache effects. Disk ratios are clamped to 4.0x maximum. Use full mode (not `--quick`) for more accurate results.

### Why is my Disk score variable?

Disk benchmarks depend on:
- SSD model and capacity (256GB vs 512GB+ have different speeds)
- Free space available
- Filesystem state
- Other I/O activity

Variance of ±10-20% on disk tests is normal.

### Why is my GPU score low in quick mode?

Quick mode tests are too short for the GPU to reach steady-state throughput. The Particles test especially needs longer runs to warm up. Use full mode for accurate GPU scores.

## Benchmarks

### What is the difference between quick and normal mode?

| Aspect | Quick Mode | Normal Mode |
|--------|------------|-------------|
| Duration | ~3s per category | 10s per category |
| Accuracy | Good | Better |
| Variance | Higher | Lower |
| Use case | Development | Final results |

### Can I run only specific benchmarks?

Yes, use `--only`:

```bash
osx-bench run --only cpu-single
osx-bench run --only gpu,memory
osx-bench run --only cpu-single,cpu-multi,memory,disk
```

### I passed an invalid name to `--only` and nothing happened

Before v2.3.0, unknown names were silently ignored ([#1](https://github.com/carlosacchi/apple-silicon-bench/issues/1)). `--only cpu,memory,disk` skipped the CPU, and `--only garbage` ran everything. Since v2.3.0 invalid names abort with an error that lists the valid values. `cpu` now selects both CPU benchmarks. See [Usage](Usage#selective-runs).

### Why does an M5 Max score lower on Memory than an M6?

The memory test is single-threaded and includes latency. It measures what one core gets from unified memory, not the Max chip's total bandwidth. See [Benchmark Details](Benchmark-Details#memory).

### Why is SIMD Multi barely higher than SIMD single-core on M5 Pro/Max?

This happened up to v2.3.0, when the test used `vDSP`, which runs on a matrix unit shared per CPU cluster. Since v2.4.0 SIMD Multi uses per-core NEON code and scales with core count. CPU Multi-Core scores from v2.4.0 are not comparable with earlier versions. See [Benchmark Details](Benchmark-Details#cpu-multi-core).

### What do the core letters mean (e.g. `4P + 4E`)?

Since v2.3.0, each letter is the first letter of the core-tier name reported by macOS (`hw.perflevelN.name`). Chips with different tier names or more than two tiers are shown as the kernel reports them. `osx-bench info --extended` prints the full tier names.

### How do I see the privacy prompt again, or remove all local data?

Delete `~/Library/Application Support/osx-bench/privacy-consent`. See [Privacy Policy](Privacy-Policy#resetting-consent-or-removing-all-data).

### Does the tool work on MacBook Neo (A18 Pro)?

Yes. Since v2.2.0, Apple Silicon Bench supports A-series chips (A18 Pro) used in the MacBook Neo. All benchmark categories work correctly. Note that A18 Pro has only 2 P-cores and 4 E-cores, so multi-core scores will be significantly lower than M-series chips, but single-core performance is competitive (~88% of M5).

### Why does the GPU benchmark show "Failed"?

If Metal is unavailable (for example on Intel Macs), the GPU tests return 0 and are marked as failed. GPU tests require an Apple Silicon Mac with Metal support.

### What does "info, not scored" mean?

The test is experimental: it is shown in the terminal, report and JSON, but no score uses it. Tensor Matmul, Tensor Matmul 4096, Neural Engine Throughput, GPU Memory Bandwidth and DRAM Latency are in this state until results from the chips they target confirm they behave as expected. See [Design Decisions](Design-Decisions#experimental-tests-not-scored).

### Why is Tensor Matmul skipped?

The skip reason says which requirement is missing:
- `Requires macOS 26 or later (Metal 4)`: update macOS
- `This binary was built without the macOS 26 SDK (Metal 4) or not for arm64`: use the release binary or build with Xcode 26 on Apple Silicon

It does not affect any score.

### Does the Neural Engine test really run on the Neural Engine?

Since v2.5.0 the test uses `.cpuAndNeuralEngine`, so Core ML can only fall back to the CPU, never the GPU. On macOS 14.4+ the output lists how many operations Core ML plans to run on each device (on M1: all 100 on the Neural Engine). Apple's public API reports the planned placement, not a runtime trace.

### What does a ⚠ next to "check" mean?

GPU or Neural Engine output differed from the CPU output more than expected (cosine similarity below 0.99). The throughput number is still reported and scored, but treat it with care and please open an issue with the JSON export.

### How do I test thermal throttling?

Use stress mode:

```bash
osx-bench run --stress
```

Compare normal vs stress results to understand sustained performance.

## Technical

### Why use a geometric mean for scores?

Geometric mean handles mixed units correctly and prevents outliers from dominating the category score. It's the industry standard (used by Geekbench, SPEC, etc.).

### How does cache bypass work in disk tests?

Disk benchmarks use `fcntl(fd, F_NOCACHE, 1)` and F_FULLFSYNC (for write phases) to reduce filesystem caching and measure actual storage performance. This is best-effort; macOS VM and SSD controller caches can still influence results.

Disk test parameters:
- **Sequential**: 256 MB (quick) / 1 GB (normal) file, 4 MB blocks, final sync
- **Random**: 512 MB / 1 GB file, 4 KB blocks, 500/2,000 ops, final sync
- **Advanced QD matrix**: 4 KB blocks, 256/512 MB file, fixed ops per QD (100/500); read tests prefill and sync

Approx write volume for advanced QD matrix:
- Quick: ~0.8 GB prefill writes + ~8 MB of random ops
- Normal: ~3.0 GB prefill writes + ~123 MB of random ops

### Why are Metal shaders compiled at runtime?

Swift Package Manager does not build `.metal` files by default. The shaders are embedded as source strings and compiled at runtime for portability.

### How are multi-core scores calculated?

Multi-core uses **dedicated baseline values** measured from real M1 8-core runs. Chips with more cores (Pro/Max/Ultra variants) will naturally score higher because they have more raw throughput.

### What is ratio clamping?

For Disk benchmarks, the ratio between measured value and baseline is clamped to 0.25x - 4.0x range. This prevents cache effects or SSD variance from producing unrealistic scores (like 6000+ on a disk benchmark).

## Troubleshooting

### "Command not found: osx-bench"

Make sure the binary is executable and on your PATH, or run it with `./osx-bench`.

### macOS blocks the binary

Remove quarantine:

```bash
xattr -cr osx-bench
```

### HTML report not generated

Reports are written after a successful run to:

```
~/Desktop/OSX-Bench-Reports/
```

Check write permissions and ensure the run completed.

### Score much higher than expected

- **Disk**: Likely cache effects. Run full mode, not quick. v1.3.2+ clamps this.
- **Memory**: Normal variance, memory bandwidth is fairly consistent.

### Score much lower than expected

- **All categories**: Check thermal state (look for yellow/orange/red indicators). Throttling reduces performance.
- **CPU**: Background processes consuming CPU. Close apps and retry.
- **Disk**: Low free space (<10%) can degrade SSD performance.
- **GPU**: Other apps using GPU. Close graphics-intensive apps.

### Inconsistent scores between runs

- Variance of ±5% is normal for CPU/Memory/GPU
- Variance of ±10-20% on disk tests is normal due to cache/filesystem state
- High variance (>20%) suggests thermal throttling or background activity
- Use `--repeats 3` (or more) to get median scores and reduce variance
