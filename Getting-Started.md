# Getting Started

## Requirements

- Apple Silicon Mac: M1, M2, M3, M4, M5 (including Pro, Max and Ultra variants), M6, or A18 Pro (MacBook Neo)
- macOS with Metal support (GPU tests require Metal)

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

Requires Xcode 15+ or Swift 5.9+.

```bash
git clone https://github.com/carlosacchi/apple-silicon-bench.git
cd apple-silicon-bench
swift build -c release
./.build/release/osx-bench run
```

## Gatekeeper or "App is damaged"

If macOS blocks the binary, remove quarantine:

```bash
xattr -cr osx-bench
```

## Permissions

- Disk benchmarks create temporary files in the system temp directory
- GPU benchmarks use Metal; if Metal is unavailable, GPU tests return "Failed"
