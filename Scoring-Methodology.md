# Scoring Methodology

This page explains how Apple Silicon Bench calculates benchmark scores.

## Overview

- **Baseline**: M1 base chip (8-core CPU, 8-core GPU) = 1000 points per category
- **Method**: Geometric mean of ratios
- **Calibration**: Median of 5 real M1 runs (full mode, not quick)

## Why Geometric Mean?

We use geometric mean instead of arithmetic mean because:

1. **Different units**: Our tests measure Mops/s, GFLOPS, GB/s, ns, IOPS - arithmetic mean would let high-number tests dominate
2. **Outlier resistance**: A single bad test doesn't destroy the entire score
3. **Ratio consistency**: Rankings stay the same regardless of which chip is used as baseline
4. **Commonly used in benchmark suites**: This method is commonly used in professional benchmark suites (e.g., SPEC-style aggregation) and provides statistically sound results

### Formula

For each test in a category:

```
ratio = measured_value / baseline_value    (for higher-is-better metrics)
ratio = baseline_value / measured_value    (for lower-is-better metrics like latency)
```

Category score:

```
score = 1000 × exp(mean(ln(ratio₁), ln(ratio₂), ..., ln(ratioₙ)))
```

This is mathematically equivalent to:

```
score = 1000 × ⁿ√(ratio₁ × ratio₂ × ... × ratioₙ)
```

## Baseline Philosophy

Scores are reported **relative to a fixed reference baseline** (M1 = 1000 per category). The baseline is a project constant used to preserve comparability over time; it is **not recalibrated** when hardware changes.

### Why a Fixed Baseline?

- **Historical continuity**: An M3 tested today and an M3 tested next year produce the same score
- **Cross-machine comparability**: Users can compare results without worrying about baseline drift
- **Transparent anchor**: Everyone knows exactly what "1000" means

### When Baselines Change

Baselines are updated **only** when the measurement methodology changes:

| Allowed | Not Allowed |
|---------|-------------|
| Bug fix (e.g., cache leak) | Maintainer bought new hardware |
| New test added to category | User requests "better" numbers |
| Algorithm/scoring change | Cosmetic adjustments |

When baselines change, we bump the methodology version and document it in the changelog.

### Baseline Provenance (v1.4.1)

| Property | Value |
|----------|-------|
| Reference Machine | MacBook Air M1 (8GB, 256GB) |
| macOS Version | Sequoia 15.3.1 |
| Calibration Method | Median of 5 full-mode runs |
| Calibration Commit | `d31983e` (v1.4.1) |

Later recalibrations, each after a change in how a test measures (same MacBook Air M1, 8 GB, 7-core GPU, median of 5 full-mode runs):

| Version | Baselines | Reason |
|---------|-----------|--------|
| v2.4.0 | SIMD Multi | vDSP replaced by per-core NEON |
| v2.5.0 | AI (CPU, GPU, Neural Engine, Accelerate Matmul) | Placeholders replaced by measured values |
| v2.6.0 | SIMD (single-core); GPU Compute, Particles, Blur, Edge | Single-core SIMD moved to the NEON kernel; GPU tests timed with GPU timestamps |

## Baseline Reference Values (v1.4.1, updated through v2.6.0)

Baseline values are calibrated from the median of 5 full runs on an M1 MacBook Air (8GB), so the M1 base chip scores ~1000 per category by construction.

### CPU Single-Core

| Test | Baseline | Unit |
|------|----------|------|
| Integer | 1570 | Mops/s |
| Float | 126.8 | Mops/s |
| SIMD | 21.50 | GFLOPS (v2.6.0, NEON, median of 5 M1 runs) |
| Crypto | 1480 | MB/s |
| Compression | 498.57 | MB/s |

> **Note (v2.6.0)**: SIMD single-core baseline recalibrated to 21.50 GFLOPS (range 21.42-21.66 over 5 runs, 60-second cooldown). The old `vDSP` test (8.84 GFLOPS) copied a 4 MB array on every iteration and was memory-bound, see [Benchmark Details](Benchmark-Details#simd-neon-v260). In the same runs the unchanged tests were within 1% of their baselines (Integer 1566, Float 126.6), except Crypto (1573, +6%) and Compression (487, −2%), so conditions matched the original calibration.

### CPU Multi-Core (8 cores)

Multi-core uses **dedicated baselines** (not scaled from single-core):

| Test | Baseline | Unit |
|------|----------|------|
| Integer | 9940 | Mops/s |
| Float | 803 | Mops/s |
| SIMD | 100.1 | GFLOPS (v2.4.0, NEON, median of 5 M1 runs) |
| Crypto | 6590 | MB/s |
| Compression | 2690 | MB/s |

> **Note (v2.4.0)**: SIMD multi-core baseline recalibrated to 100.1 GFLOPS after replacing vDSP with per-core NEON code. Measured on an M1 MacBook Air (8 GB), median of 5 full-mode runs with a 2-minute cooldown between them (range 98.1-101.6). In the same runs the other multi-core tests were within 0.95-1.04x of their baselines, so conditions matched the original calibration. The previous value (~56, v2.1.6) was estimated from a scaling ratio; the old vDSP test actually reached ~42 GFLOPS on M1.

### Memory

| Test | Baseline | Unit | Direction |
|------|----------|------|-----------|
| Read | 55.97 | GB/s | Higher is better |
| Write | 25.59 | GB/s | Higher is better |
| Copy | 27.84 | GB/s | Higher is better |
| Latency | 54.95 | ns | Lower is better |

### Disk

As of v1.4.1, disk baselines measure **actual disk performance** with strict cache bypass. All metrics are in MB/s.

| Test | Baseline | Unit | Pattern |
|------|----------|------|---------|
| Seq Read | 2180 | MB/s | 4MB blocks, F_NOCACHE |
| Seq Write | 700 | MB/s | 4MB blocks, F_FULLFSYNC |
| Rand Read | 43 | MB/s | 4KB QD1, 1GB file |
| Rand Write | 17 | MB/s | 4KB QD1, final sync |

**Technical Notes**:
- Sequential: 4MB blocks with cache bypass (F_NOCACHE) and final sync (F_FULLFSYNC)
- Random: 4KB blocks, QD1 pattern, 1GB file to exceed unified memory cache
- F_NOCACHE applied BEFORE writing to prevent cache population
- Cache bypass is best-effort; VM and SSD controller caches can still influence results (see FAQ)
- Values are lower than NovaBench because we measure real disk I/O, not cache
- Disk scores use ratio clamping (0.25×–4.0×) to handle SSD variance

### GPU (M1, 7-core GPU)

| Test | Baseline | Unit | Range of 5 runs |
|------|----------|------|-----------------|
| Compute | 148.52 | GFLOPS | 148.46-148.93 |
| Particles | 1260.12 | Mparts/s | 1234.88-1263.74 |
| Blur | 1970.70 | MP/s | 1943.67-1971.09 |
| Edge | 6164.56 | MP/s | 5814.58-6190.74 |

> **Note (v2.6.0)**: GPU tests are timed with GPU timestamps instead of the CPU clock, so the baselines were recalibrated (were 149.2, 909.74, 1870, 5410). Compute, the longest dispatch, barely changed (−0.5%), which also shows that conditions matched the earlier calibration. The baseline M1 has a 7-core GPU; earlier versions of this page said 8-core. **GPU and Total scores from v2.6.0 are not comparable with earlier versions.**

## Total Score Weights

The total score is a weighted average of category scores:

| Category | Weight |
|----------|--------|
| CPU Single-Core | 25% |
| CPU Multi-Core | 25% |
| Memory | 15% |
| Disk | 15% |
| GPU | 20% |

If you run a subset of categories with `--only`, weights are normalized to sum to 100% across the categories that ran.

**Important**: AI/ML score is NOT included in the Total Score (see below).

## AI/ML Score (v2.0.0+)

### Separate Scoring

The AI/ML benchmark produces a **separate score** that is NOT included in the Total Score. This design mirrors Geekbench AI, which reports AI performance independently from the main Geekbench score.

**Rationale:**
- AI workloads have fundamentally different characteristics
- Neural Engine performance varies dramatically between chip generations
- Many users care about AI performance as a distinct metric
- Mixing AI with traditional scores would skew comparisons

### AI Score Calculation

The AI score uses the same geometric mean methodology as other categories:

```
AI Score = 1000 × ⁿ√(ratio_cpu × ratio_gpu × ratio_ane × ratio_matmul)
```

### AI Baseline Reference Values (v2.5.0)

Median of 5 full-mode runs on M1 (MacBook Air, 8 GB, 7-core GPU), macOS 27.2, with a 45-second cooldown between runs (ranges in [Design Decisions](Design-Decisions#calibration)). An M1 now scores ~1000 (963 on a check run). Until v2.4.0 the values were placeholders, and the same M1 scored ~2900.

| Test | Baseline | Unit | Notes |
|------|----------|------|-------|
| CPU Inference | 104.74 | IPS | `.cpuOnly`; the noisiest AI test (71-108 IPS across runs) |
| GPU Inference | 174.70 | IPS | `.cpuAndGPU` |
| Neural Engine | 1118.65 | IPS | `.cpuAndNeuralEngine` (was `.all`) |
| Accelerate Matmul | 824.22 | GFLOPS | `vDSP_mmul`, 2048×2048 (was "BNNS", 25 GFLOPS placeholder) |

**AI scores from v2.5.0 are not comparable with earlier versions.** The Total Score is not affected.

### Informational Tests (not scored)

Tests marked "info, not scored" appear in the terminal, HTML report and JSON (`"informational": true`) but are excluded from every score. A skipped informational test does not make the category INCOMPLETE. M1 reference values, for comparison only:

| Test | Category | M1 value | Unit |
|------|----------|----------|------|
| Tensor Matmul (FP16, Metal 4) | AI/ML | 1599 (1574 in v2.5.0) | GFLOPS |
| Tensor Matmul 4096 (best tile, v2.6.0+) | AI/ML | 1980 (128×64 tile) | GFLOPS |
| Neural Engine Throughput (v2.6.0+) | AI/ML | 1181 (8 in flight) | IPS |
| Memory Bandwidth | GPU | 60.1 (57.0 in v2.5.0) | GB/s |
| DRAM Latency (v2.6.0+) | Memory | 107 | ns |

M1 values from v2.6.0 come from single runs on an idle machine, except Memory Bandwidth (median of the 5 calibration runs).

They will be scored once results from M5/M6 (GPU Neural Accelerators) confirm they behave as expected. When that happens the AI and GPU scores will change again, and the release notes will say so. See [Design Decisions](Design-Decisions#why-they-are-not-scored-yet).

### Skipped Tests

Since v2.5.0 a test that cannot run reports a `skipReason` (e.g. model failed to load, prediction error, macOS too old) instead of a silent 0. A skipped scored test still makes the category INCOMPLETE.

### Comparison with Geekbench AI

Our AI benchmark methodology aligns with Geekbench AI in several ways:

| Aspect | Apple Silicon Bench | Geekbench AI |
|--------|---------------------|--------------|
| Separate from Total | Yes | Yes |
| Backend separation | CPU/GPU/ANE | CPU/GPU/NPU |
| Scoring method | Geometric mean | Geometric mean |
| Model type | MobileNetV2 | Various (MobileNet, ResNet, etc.) |
| Precision tiers | FP32/FP16 (Core ML decides per device), FP16 tensor matmul (not scored) | FP32/FP16/INT8 |

For more details on Geekbench AI methodology, see the [Geekbench AI Workloads paper](https://www.geekbench.com/doc/geekbench-ai-workloads.pdf).

## Ratio Clamping (Disk Only)

Disk benchmarks are highly variable due to:
- **SSD capacity differences** (256GB vs 1TB = different NAND channels, directly affecting throughput)
- Cache effects (especially sequential reads)
- Volume state (free space, APFS compression)

To prevent unrealistic scores, disk ratios are **clamped to 0.25x - 4.0x** range.

> **Note**: Larger SSDs (512GB, 1TB+) have more NAND channels working in parallel and will consistently produce higher disk scores than smaller SSDs (256GB). This is a real hardware difference, not a measurement error. When comparing scores across machines, account for SSD capacity.

**Example**: If cache causes sequential read of 13 GB/s (6x baseline of 2.2 GB/s), it's clamped to 4x, producing a ratio of 4.0 instead of 6.0.

## Expected Scores by Chip (Rule-of-Thumb)

The following scores are **illustrative estimates** based on relative performance (validated against Geekbench 6 ratios). Actual results may vary based on chassis (Air vs Pro), cooling, power mode, and other factors:

| Chip | CPU Single | CPU Multi | Total | Notes |
|------|------------|-----------|-------|-------|
| M1 | ~1000 | ~1000 | ~1000 | Baseline (8GB MacBook Air) |
| M2 | ~1100 | ~1160 | ~1100 | +10% single, +16% multi |
| M3 | ~1290 | ~1380 | ~1290 | +29% single, +38% multi |
| M4 | ~1600 | ~1740 | ~1600 | +60% single, +74% multi |
| M5 | ~1900 | ~1760 | ~2000 | 10 cores (4P+6E) |
| M5 Pro (15c) | ~1956 | ~2794 | ~2650 | 15 cores (5P+10E) |
| M5 Pro (18c) | ~1830-1940 | ~3170-3240 | ~2750-2850 | 18 cores (6+12 tiers), 24 GB |
| M4 Max | ~1889 | ~2342 | ~2873 | 14 cores (10P+4E), 32 GPU cores |
| M5 Max | ~1888 | ~3308 | ~3178 | 18 cores (6+12 tiers), 36 GB, GPU score ~6100 |
| M5 Ultra | - | - | - | Supported, no reference run yet |
| M6 | ~1845 | ~2362 | ~2230 | 12 cores (2S+4P+6E), 16 GB |
| A18 Pro (Neo) | ~1670 | ~778 | ~1165 | 6 cores (2P+4E), MacBook Neo |
| M1 Pro (10-core) | ~1010 | ~1460 | - | Same single, +46% multi |
| M1 Max | ~1010 | ~1460 | - | Same as Pro |
| M1 Ultra | ~1010 | ~2180 | - | 2x M1 Max cores |

M5 Pro and M5 Max values are from v2.2.0 runs, M6 from a v2.3.0 run (all macOS 27.0.1, October 2026, full mode, nominal thermal state throughout). v2.2.0 detected only two of the M6's three core tiers (2P + 4E), so its multi-core tests used 6 of 12 cores (CPU Multi ~1665, Total ~2094).

> **v2.4.0 scoring change:** SIMD Multi now uses NEON and a recalibrated baseline, so CPU Multi-Core and Total change for every chip. The table above predates v2.4.0. Chips with many cores (Pro/Max/Ultra, M6) score higher; M1 stays at ~1000.

> **v2.6.0 scoring change:** single-core SIMD (NEON) and GPU timing (GPU timestamps) were recalibrated, so CPU Single-Core, GPU and Total change for every chip except M1. For reference, v2.5.0 runs (macOS 27.2.1, November 2026, full mode, 1 TB SSD on both) measured M5 Pro 18-core at a Total of 3158-3208 (CPU Single 1886-1921, CPU Multi 4576-4685, GPU 4173-4242) and M6 at 2421 (CPU Single 1804, CPU Multi 2692, GPU 3016). The table will be refreshed with v2.6.0 runs.

**Important Notes:**
- Multi-core scores scale with core count and power limits
- The Memory score measures **single-thread** bandwidth plus latency, not the chip's aggregate bandwidth. Pro/Max/Ultra parts do not score proportionally higher here: an M5 Max (~1620) can score below an M6 (~1825-1986). See [Benchmark Details](Benchmark-Details#memory).
- Before v2.4.0, SIMD Multi did not scale with core count on Pro/Max chips. See [Benchmark Details](Benchmark-Details#cpu-multi-core).
- Results vary significantly between chassis types (MacBook Air vs MacBook Pro vs Mac Studio)
- Thermal throttling can reduce scores in sustained workloads
- Actual performance depends on specific configuration and workload characteristics

## Quick Mode Accuracy

Quick mode (~3 seconds per test) produces less accurate results due to:
- Shorter warm-up period
- Fewer iterations for averaging
- More cache influence on disk tests
- GPU tests don't reach steady-state throughput

For accurate comparisons, use full mode (default 10 seconds) or stress mode (60 seconds).

## Handling Failed Tests

- Tests with value 0 are excluded from the category score
- If all tests in a category fail, that category scores 0

## Source Code

The scoring implementation is in `Sources/osx-bench/Core/Results.swift`.
