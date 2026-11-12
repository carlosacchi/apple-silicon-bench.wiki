# Getting Started

## Requirements

- Apple Silicon Mac: M1, M2, M3, M4, M5 (including Pro, Max and Ultra variants), M6, or A18 Pro (MacBook Neo)
- macOS 13 (Ventura) or later, with Metal support (GPU tests require Metal)
- Some tests need a newer macOS and are skipped with a reason otherwise:
  - Neural Engine planned-device report: macOS 14.4+
  - Tensor Matmul (experimental): macOS 26+

## Download a Release

1. Download the latest release from:
   https://github.com/carlosacchi/apple-silicon-bench/releases

2. Remove quarantine and make the binary executable:

```bash
xattr -cr osx-bench
chmod +x osx-bench
```

3. Run:

```bash
./osx-bench run
```

## Build from Source

Requires Xcode 15+ or Swift 5.9+. To include the experimental Tensor Matmul test, build with Xcode 26 / Swift 6.2 or later (macOS 26 SDK) on Apple Silicon; older toolchains build fine and skip that test with a reason.

```bash
git clone https://github.com/carlosacchi/apple-silicon-bench.git
cd apple-silicon-bench
swift build -c release
./.build/release/osx-bench run
```

### Run the Unit Tests

Tests use Swift Testing and cover scoring, statistics, output validation and JSON decoding.

```bash
# With Xcode installed
swift test

# With Command Line Tools only: pass the Swift Testing macro plugin path
swift test -Xswiftc -plugin-path -Xswiftc /Library/Developer/CommandLineTools/usr/lib/swift/host/plugins/testing
```

## Gatekeeper or "App is damaged"

If macOS blocks the binary, remove quarantine:

```bash
xattr -cr osx-bench
```

## Permissions

- Disk benchmarks create temporary files in the system temp directory
- GPU benchmarks use Metal; if Metal is unavailable, GPU tests return "Failed"
