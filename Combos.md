# NVIDIA Edkrepo Combinations

When creating NVIDIA workspaces with edkrepo, a combination identifier must be
provided.  This page lists the available combinations and their purpose.

To configure edkrepo and to create a workspace, see the [Build instructions](Build).

## Supported
* Jetson Linux 38.x supports Thor.
* Jetson Linux 36.x supports Orin.
* Jetson Linux 35.x supports Xavier and Orin.

For more information, see the [Jetson Linux Archive](https://developer.nvidia.com/embedded/jetson-linux-archive).

## Available Combinations
| Combo                 | Type        | Required (or later) | Description |
|-----------------------|-------------|---------------------|-------------|
| main                  |             | [Jetson Linux 36.4.3](https://developer.nvidia.com/embedded/jetson-linux-r3643) | The main codeline, which will always track the most recent pre-release code |
| r38.4                 | stable      | [Jetson Linux 38.4](https://developer.nvidia.com/embedded/jetpack/downloads) | An alias for uefi-202506.3 |
| r38.4-updates         | stable      | [Jetson Linux 38.4](https://developer.nvidia.com/embedded/jetpack/downloads) | Jetson Linux 38.4 release, plus updates |
| r36.4.4               | stable      | [Jetson Linux 36.4.4](https://developer.nvidia.com/embedded/jetson-linux-r3644) | An alias for uefi-202405.3 |
| r36.4.4-updates       | stable      | [Jetson Linux 36.4.4](https://developer.nvidia.com/embedded/jetson-linux-r3644) | Jetson Linux 36.4.4 release, plus updates |
| r36.4.5               | stable      | [IGX-SW 1.1.1](https://developer.nvidia.com/igx-downloads?sortBy=igx_downloads%2Fsort%2Fdate%3Adesc&query=igx-sw%201.1.1) | An alias for uefi-202405.1.1 |
| r36.4.5-updates       | stable      | [IGX-SW 1.1.1](https://developer.nvidia.com/igx-downloads?sortBy=igx_downloads%2Fsort%2Fdate%3Adesc&query=igx-sw%201.1.1) | IGX-SW 1.1.1, plus updates |
| uefi-202512.0         | pre-release | [Jetson Linux 38.2](https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.0) | uefi-202512.0 release |
| uefi-202512.0-updates | pre-release | [Jetson Linux 38.2](https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.0) | uefi-202512.0 release, plus updates |
| uefi-202511.1         | pre-release | [Jetson Linux 38.2](https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.0) | uefi-202511.1 release |
| uefi-202511.1-updates | pre-release | [Jetson Linux 38.2](https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.0) | uefi-202511.1 release, plus updates |
| uefi-202506.3         | release     | [Jetson Linux 38.4](https://developer.nvidia.com/embedded/jetpack/downloads) | uefi-202506.3 release |
| stable202504          | stable      | [Jetson Linux 36.4.4](https://developer.nvidia.com/embedded/jetson-linux-r3644) | The 202504 codeline |
| uefi-202504.2         | pre-release | [Jetson Linux 36.4.4](https://developer.nvidia.com/embedded/jetson-linux-r3644) | uefi-202504.2 pre-release |
| stable202405          | stable      | [Jetson Linux 36.4.3](https://developer.nvidia.com/embedded/jetson-linux-r3643) | The 202405 codeline, which is the current release codeline |
| uefi-202405.3         | release     | [Jetson Linux 36.4.4](https://developer.nvidia.com/embedded/jetson-linux-r3644) | uefi-202405.3 release |
| stable202210          | stable      | [Jetson Linux 35.6.1](https://developer.nvidia.com/embedded/jetson-linux-r3561) | The 202210 codeline |
| uefi-202210.8         | stable      | [Jetson Linux 35.6.2](https://developer.nvidia.com/embedded/jetson-linux-r3562) | uefi-202210.8 release |
| uefi-202210.5.3       | stable      | [Jetson Linux 35.6.2](https://developer.nvidia.com/embedded/jetson-linux-r3562) | uefi-202210.5.3 release, which was incorporated into Jetson Linux 35.6.3 |
| r35.6.3               | stable      | [Jetson Linux 35.6.2](https://developer.nvidia.com/embedded/jetson-linux-r3562) | An alias for uefi-202210.5.3 |
| r35.6.3-updates       | stable      | [Jetson Linux 35.6.2](https://developer.nvidia.com/embedded/jetson-linux-r3562) | Jetson Linux 35.6.3 release, plus updates |

[Archived Combinations](CombosArchive)
