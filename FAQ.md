# FAQ

## Scores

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

### Why is the disk score so variable?

Disk benchmarks depend on:
- SSD model and free space
- Filesystem state
- Other I/O activity

Even with cache bypass, some variance is expected.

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

### Why does the GPU benchmark show "Failed"?

If Metal is unavailable (for example on Intel Macs), the GPU tests return 0 and are marked as failed. GPU tests require an Apple Silicon Mac with Metal support.

### How do I test thermal throttling?

Use stress mode:

```bash
osx-bench run --stress
```

Compare normal vs stress results to understand sustained performance.

## Technical

### Why use a geometric mean for scores?

Geometric mean handles mixed units correctly and prevents outliers from dominating the category score.

### How does cache bypass work in disk tests?

Disk benchmarks use `fcntl(fd, F_NOCACHE, 1)` to bypass the file system cache and measure actual storage performance.

### Why are Metal shaders compiled at runtime?

Swift Package Manager does not build `.metal` files by default. The shaders are embedded as source strings and compiled at runtime for portability.

### How is multi-core score normalized?

Multi-core baselines are scaled by core count. See [Scoring Methodology](Scoring-Methodology) for the formula.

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
