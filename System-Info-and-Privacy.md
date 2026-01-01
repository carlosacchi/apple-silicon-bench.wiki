# System Info and Privacy

The `osx-bench info` command shows hardware and OS details used in reports. It runs locally and does not upload data.

## Info Modes

- `osx-bench info` (default): brief summary
- `osx-bench info --extended`: adds disk, GPU, and battery details
- `osx-bench info --sensitive`: includes the local machine ID

## Brief Fields (Default)

- Chip name
- P-cores, E-cores, total cores
- RAM size
- macOS version
- Thermal state

## Extended Fields

Includes all brief fields plus:

- Disk model, capacity, and SSD/HDD type
- GPU model, GPU core count, Metal support string
- Model identifier (e.g. MacBookPro18,3)
- Battery cycle count, health, and charging status (MacBooks only)

## Sensitive Fields

- Machine ID (a locally stored UUID)

The machine ID is stored in `~/.osx-bench/machine_id` and is used only for local identification. It is not included in JSON exports.

## Data Sources

- `sysctl` for CPU, RAM, and model identifiers
- `diskutil` for disk model and capacity
- `system_profiler` for GPU and battery details
- `ProcessInfo` for thermal state

## What Is Not Collected

The tool does not read or export:

- Serial numbers
- MAC addresses
- Hostname or username
- Network configuration

If you plan to share results publicly, use the default or extended output, not `--sensitive`.
