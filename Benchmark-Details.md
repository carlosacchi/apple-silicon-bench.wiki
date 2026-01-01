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

## Disk

Storage performance with cache bypass.

### Setup
- Creates a unique temp directory per run
- Uses O_NOFOLLOW to prevent symlink attacks
- Uses F_NOCACHE to bypass the filesystem cache

### Sequential Write
- 4 MB chunks into a 128 MB (quick) or 512 MB (normal) file
- Metric: MB/s

### Sequential Read
- 4 MB chunks from a 128 MB (quick) or 512 MB (normal) file
- Metric: MB/s

### Random Write
- 4 KB writes at random offsets in a 256 MB sparse file
- Metric: IOPS

### Random Read
- 4 KB reads at random offsets in a 256 MB file
- Metric: IOPS

### Disk Parameters

| Parameter | Quick Mode | Normal Mode |
|-----------|------------|-------------|
| Sequential file size | 128 MB | 512 MB |
| Sequential chunk size | 4 MB | 4 MB |
| Random file size | 256 MB | 256 MB |
| Random block size | 4 KB | 4 KB |
| Random operations | 1,000 | 5,000 |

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

### GPU Notes
- Metal shaders are compiled at runtime
- If Metal is unavailable, GPU tests return 0 and are scored as "Failed"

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
