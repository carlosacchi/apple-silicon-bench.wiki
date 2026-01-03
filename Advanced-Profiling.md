# Advanced Profiling

**Available since v2.1.0**

Advanced Profiling provides deeper analysis beyond standard benchmarks, inspired by [PassMark](https://www.passmark.com/) methodology. Enable with `--advanced` flag.

```bash
osx-bench run --advanced
osx-bench run --quick --advanced   # Quick mode available
```

## Why Advanced Profiling?

Standard benchmarks give you single numbers (GB/s, IOPS). Advanced profiling reveals **how** your system achieves those numbers:

- **Memory Profile**: Where are your cache boundaries? How does stride affect throughput?
- **Disk Profile**: What's your optimal queue depth? How does parallelism scale?
- **CPU Scaling**: How efficiently does your workload scale across cores?

## Memory Profile

### Stride Sweep

Tests memory access with different strides to stress spatial locality.

| Stride | What It Tests |
|--------|---------------|
| 8B | Cache-friendly, sequential access |
| 64B | Cache line boundary |
| 256B-1KB | L1/L2 prefetcher effectiveness |
| 4KB | Page boundary crossing |

**Interpretation:**
- **Flat curve**: Excellent prefetcher, cache working well
- **Drop at 64B**: Cache line misses starting
- **Drop at 4KB**: TLB misses, page table overhead

### Block-Size Sweep

Tests memory copy with different block sizes to detect cache boundaries.

| Block Size | Expected Cache Level |
|------------|---------------------|
| 4KB-32KB | L1 cache (fastest) |
| 32KB-128KB | L1→L2 transition |
| 128KB-512KB | L2 cache |
| 512KB-4MB | L2→L3 transition |
| 4MB-64MB | L3 cache |
| >64MB | DRAM (slowest) |

**Interpretation:**
- **Performance cliff**: Indicates cache boundary exceeded
- Report shows detected transitions with percentage drops
- Apple Silicon M1 typical: L2 at ~192KB, L3 at ~12MB per cluster

## Disk Profile (Queue Depth Matrix)

Tests random I/O at different queue depths to measure NVMe parallelism.

### Queue Depth (QD) Explained

| QD | Meaning |
|----|---------|
| QD1 | One operation at a time (conservative) |
| QD4-8 | Moderate parallelism |
| QD16-32 | High parallelism (NVMe sweet spot) |

**Why This Matters:**
- SATA SSDs: Peak at QD1-4
- NVMe SSDs: Peak at QD16-32
- Apple Silicon NVMe: Usually peaks at QD8-16

**Interpretation:**
- **Optimal QD shown**: Best queue depth for your drive
- **Peak IOPS**: Maximum random I/O capability
- **Low QD scaling**: Drive firmware may not fully utilize NVMe parallelism

## CPU Thread Scaling

Tests how workload throughput scales with thread count.

### Scaling Efficiency

```
Efficiency = (Actual Throughput) / (Single-Thread × Thread Count) × 100%
```

| Efficiency | Rating |
|------------|--------|
| >90% | Excellent scaling |
| 70-90% | Good scaling |
| 50-70% | Fair scaling |
| <50% | Poor scaling (contention issues) |

### Scaling Cliff

The thread count where efficiency drops below 80%. This often indicates:

- **At P-core count**: E-cores are slower, reducing average efficiency
- **Before max cores**: Memory bandwidth saturation
- **Early cliff**: Cache contention or synchronization overhead

**Apple Silicon Typical Patterns:**
- M1 (4P+4E): Cliff around 4-5 threads
- M1 Pro (8P+2E): Cliff around 8 threads
- M1 Max (8P+2E): Similar to Pro, but more memory bandwidth

## Design Decisions

### Why These Specific Tests?

We chose tests that reveal real-world behavior:

1. **Memory stride sweep**: Maps prefetcher effectiveness, critical for data-intensive apps
2. **Block-size sweep**: Detects actual cache hierarchy, useful for optimizing data structures
3. **QD matrix**: Reveals NVMe controller capabilities, important for database and server workloads
4. **Thread scaling**: Shows multi-threaded efficiency, key for parallel applications

### Inspired by PassMark

PassMark uses similar methodologies:
- Stride testing for memory latency analysis
- QD sweeps for storage characterization
- Thread scaling for CPU efficiency metrics

We adapted these for Apple Silicon's unique architecture (unified memory, asymmetric cores).

### Performance Impact

Advanced profiling takes additional time:
- Quick mode: ~30 seconds additional
- Full mode: ~2-3 minutes additional

Results are included in the HTML report with detailed tables and automatic boundary detection.

## Example Output

```
──────────────────────────────────────────────────
  ADVANCED PROFILE SUMMARY
──────────────────────────────────────────────────
  Memory:
    Peak stride throughput .... 42.3 GB/s @ 8B
    Cache boundaries detected:
      • 128KB → 256KB: -28%
      • 4MB → 16MB: -35%
  Disk:
    Optimal Read QD ........... 8
    Optimal Write QD .......... 4
    Peak Read IOPS ............ 245000
    Peak Write IOPS ........... 180000
  CPU Scaling:
    Scaling Efficiency ........ 78.4%
    Scaling cliff at .......... 5 threads
──────────────────────────────────────────────────
```

## See Also

- [Benchmark Details](Benchmark-Details) - Standard benchmark methodology
- [Scoring Methodology](Scoring-Methodology) - How scores are calculated
- [FAQ](FAQ) - Frequently asked questions
