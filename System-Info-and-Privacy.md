# System Info and Privacy

The `osx-bench info` command shows hardware and OS details used in reports. It runs locally and does not upload data.

## Info Modes

- `osx-bench info` (default): brief summary
- `osx-bench info --extended`: adds disk, GPU, and battery details
- `osx-bench info --sensitive`: includes the local machine ID

## Brief Fields (Default)

- Chip name
- Core layout, e.g. `4P + 4E (8 total)`. Abbreviations come from the kernel's core-tier names.
- RAM size
- Disk capacity and type (SSD/HDD), brand, model (v2.3.0+)
- macOS version
- Thermal state

## Extended Fields

Includes all brief fields plus:

- Cores per tier, using the kernel's names (e.g. `Performance Cores`, `Efficiency Cores`)
- GPU model, GPU core count, Metal support string
- Model identifier (e.g. MacBookPro18,3)
- Battery cycle count, health, and charging state (MacBooks only)

## Sensitive Fields

- Machine ID (a locally stored UUID)

The machine ID is stored in `~/.osx-bench/machine_id` and is used only for local identification. It is not included in JSON exports.

## Data Sources

- `sysctl` for CPU, RAM, and model identifiers. Cores come from `hw.nperflevels` and `hw.perflevelN.name`/`logicalcpu`, so chips with renamed or additional core tiers are reported correctly.
- `diskutil` for disk model and capacity. The disk is the physical store behind the boot volume, which is where the disk benchmark writes. Capacity is in decimal GB/TB, as in Finder.
- The disk brand comes from the model name, e.g. `APPLE SSD AP0256Q` gives `Apple`.
- `system_profiler` for GPU and battery details
- `ProcessInfo` for thermal state

## What Is Not Collected

The tool does not read or export:

- Serial numbers
- MAC addresses
- Hostname or username
- Network configuration

If you plan to share results publicly, use the default or extended output, not `--sensitive`.
