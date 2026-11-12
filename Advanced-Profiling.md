# Advanced Profiling

**Available since v2.1.0**

Advanced Profiling provides deeper analysis beyond standard benchmarks, inspired by [PassMark](https://www.passmark.com/) methodology. Enable with `--advanced` flag.

```bash
osx-bench run --advanced
osx-bench run --quick --advanced   # Quick mode available
```

## Why Advanced Profiling?

Standard benchmarks give you single numbers (GB/s, IOPS). Advanced profiling reveals **how** your system achieves those numbers:

- **Memory Profile**: Where are your cache boundaries (empirical)? How does stride affect throughput?
- **Disk Profile**: What's your optimal queue depth? How does parallelism scale?
- **CPU Scaling**: How efficiently does your workload scale across cores?

## Memory Profile

### Stride Throughput Sweep

Tests memory access with different strides to stress spatial locality.
Reports throughput vs stride (not latency).

| Stride | What It Tests |
|--------|---------------|
| 8B | Cache-friendly, sequential access |
| 64B | Cache line boundary |
| 256B-1KB | Prefetcher effectiveness in private caches |
| 4KB | Page boundary crossing |

**Interpretation:**
- **Flat curve**: Excellent prefetcher, cache working well
- **Drop at 64B**: Cache line misses starting
- **Drop at 4KB**: TLB misses, page table overhead
- Latency is measured via pointer-chase in the standard Memory benchmark

### Block-Size Sweep

Tests memory copy with different block sizes to detect cache boundaries.

| Block Size | Likely Behavior (heuristic) |
|------------|-----------------------------|
| 4KB-32KB | Fits in private cache (L1D-sized region) |
| 32KB-128KB | Transition into larger private cache |
| 128KB-512KB | Larger private/shared cache region |
| 512KB-4MB | Transition into shared cache (if present) |
| 4MB-64MB | Large shared cache / SLC region |
| >64MB | DRAM (slowest) |

**Interpretation:**
- **Performance cliff**: Indicates cache boundary exceeded
- Report shows detected transitions with percentage drops
- Cache boundaries are detected empirically; mapping to L1I/L1D/L2/SLC depends on chip and source
- Some sources call SLC "L3" even though it is not a classic L3; we avoid that label in the report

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

### Disk Profile Test Parameters

| Parameter | Quick | Normal |
|-----------|-------|--------|
| QD list | 1,4,16 | 1,2,4,8,16,32 |
| Block size | 4 KB | 4 KB |
| File size | 256 MB | 512 MB |
| Ops per QD | 100 | 500 |

Notes:
- F_NOCACHE is applied; read tests pre-fill the file (file size written once per QD) and call F_FULLFSYNC; write tests call F_FULLFSYNC at end
- Cache bypass on macOS is best-effort; filesystem/VM and SSD controller caches can still influence results
- Approx data per full matrix: quick ~8 MB of read/write ops plus ~768 MB prefill writes; normal ~123 MB ops plus ~3.0 GB prefill writes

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
2. **Block-size sweep**: Detects empirical cache boundaries, useful for optimizing data structures
3. **QD matrix**: Reveals NVMe controller capabilities, important for database and server workloads
4. **Thread scaling**: Shows multi-threaded efficiency, key for parallel applications

### Inspired by PassMark

PassMark uses similar methodologies:
- Stride testing for memory throughput vs stride
- QD sweeps for storage characterization
- Thread scaling for CPU efficiency metrics

We adapted these for Apple Silicon's unique architecture (unified memory, asymmetric cores).

### Performance Impact

Advanced profiling takes additional time:
- Quick mode: ~30 seconds additional
- Full mode: ~2-3 minutes additional

Results are included in the HTML report with detailed tables and automatic boundary detection. With `--export`, advanced results are written to `advanced_profiles.json` next to the main JSON file.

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
