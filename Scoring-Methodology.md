# Scoring Methodology

This page explains how scores are calculated.

## Overview

Each category produces a normalized score where:
- 1000 points = M1 base chip baseline
- Higher is better
- Lower is worse

## Category Scores (Geometric Mean)

For each test i in a category, we compute a ratio r_i:
- Higher-is-better metrics: r_i = value / baseline
- Lower-is-better metrics (latency): r_i = baseline / value

The category score is the geometric mean of these ratios:

```
CategoryScore = 1000 * exp( (sum ln(r_i)) / n )
```

Where n is the number of successful tests in the category.

### Why Geometric Mean

- Prevents a single outlier from dominating
- Handles mixed units (GFLOPS, MB/s, ns) correctly
- Standard practice in benchmarking

## Multi-Core Scaling

Multi-core tests use single-core baselines scaled by core count:

```
multiReference = singleCoreBaseline * 8 * (coreCount / 8)
```

This makes an 8-core M1 score around 1000 at baseline and scales fairly for 10-core, 12-core, etc.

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

## Handling Failed Tests

- Tests with value 0 are excluded from the category score
- If all tests in a category fail, that category scores 0

## Baseline Reference Values (M1)

These values are used for normalization. Units must match the benchmark outputs.

### CPU Single-Core
| Test | Baseline | Unit |
|------|----------|------|
| Integer | 38 | Mops/s |
| Float | 32 | Mops/s |
| SIMD | 8 | GFLOPS |
| Crypto | 1500 | MB/s |
| Compression | 500 | MB/s |

### Memory
| Test | Baseline | Unit | Direction |
|------|----------|------|-----------|
| Read | 1.5 | GB/s | Higher is better |
| Write | 1.2 | GB/s | Higher is better |
| Copy | 26 | GB/s | Higher is better |
| Latency | 170 | ns | Lower is better |

### Disk
| Test | Baseline | Unit |
|------|----------|------|
| Sequential Read | 14000 | MB/s |
| Sequential Write | 1100 | MB/s |
| Random Read | 22000 | IOPS |
| Random Write | 5700 | IOPS |

### GPU (Metal)
| Test | Baseline | Unit |
|------|----------|------|
| Compute (Matrix) | 150 | GFLOPS |
| Particles | 290 | Mparts/s |
| Blur | 1700 | MP/s |
| Edge Detection | 4300 | MP/s |

Notes:
- CPU and memory baselines were calibrated from M1 base runs in normal mode.
- Disk and GPU baselines were calibrated from M1 base runs and are currently aligned with quick-mode reference numbers.
- Baselines may be adjusted in future releases as workloads evolve.

## Partial Runs and Quick Mode

- Quick mode reduces duration and may increase variance
- Partial runs still produce a total score, normalized to the categories that ran

## Source Code

The scoring implementation is in `Sources/osx-bench/Core/Results.swift`.
