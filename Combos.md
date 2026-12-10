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
| r39.2.2               | stable      | [Jetson Linux 39.2.2](https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.2.2) | An alias for uefi-202608.2 |
| r39.2.2-updates       | stable      | [Jetson Linux 39.2.2](https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.2.2) | Jetson Linux 39.2.2 release, plus updates |
| r38.5                 | stable      | [IGX-SW 2.0](https://developer.nvidia.com/igx-downloads?sortBy=igx_downloads%2Fsort%2Fdate%3Adesc&query=igx-sw%202.0) | An alias for uefi-202506.4 |
| r38.5-updates         | stable      | [IGX-SW 2.0](https://developer.nvidia.com/igx-downloads?sortBy=igx_downloads%2Fsort%2Fdate%3Adesc&query=igx-sw%202.0) | IGX-SW 2.0, plus updates |
| r38.4                 | stable      | [Jetson Linux 38.4](https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.1) | An alias for uefi-202506.3 |
| r38.4-updates         | stable      | [Jetson Linux 38.4](https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.1) | Jetson Linux 38.4 release, plus updates |
| r36.5.1               | stable      | [IGX-SW 1.1.2](https://developer.nvidia.com/igx-downloads?sortBy=igx_downloads%2Fsort%2Fdate%3Adesc&query=igx-sw%201.1.2) | An alias for uefi-202504.3 |
| r36.5.1-updates       | stable      | [IGX-SW 1.1.2](https://developer.nvidia.com/igx-downloads?sortBy=igx_downloads%2Fsort%2Fdate%3Adesc&query=igx-sw%201.1.2) | IGX-SW 1.1.3, plus updates |
| r36.5                 | stable      | [Jetson Linux 36.5](https://developer.nvidia.com/embedded/jetson-linux-r365) | An alias for uefi-202504.2 |
| r36.5-updates         | stable      | [Jetson Linux 36.5](https://developer.nvidia.com/embedded/jetson-linux-r365) | Jetson Linux 36.5 release, plus updates |
| uefi-202610.1         | pre-release | [Jetson Linux 39.2.2](https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.2.2) | uefi-202610.1 release |
| uefi-202610.1-updates | pre-release | [Jetson Linux 39.2.2](https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.2.2) | uefi-202610.1 release, plus updates |
| uefi-202610.0         | pre-release | [Jetson Linux 39.2.2](https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.2.2) | uefi-202610.0 release |
| uefi-202610.0-updates | pre-release | [Jetson Linux 39.2.2](https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.2.2) | uefi-202610.0 release, plus updates |
| stable202608          | stable      | [Jetson Linux 39.2.2](https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.2.2) | The 202608 codeline |
| uefi-202608.2         | release     | [Jetson Linux 39.2.2](https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.2.2) | uefi-202608.2 release |
| stable202603          | stable      | [Jetson Linux 39.2](https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.2) | The 202603 codeline |
| uefi-202603.3         | release     | [Jetson Linux 39.2.1](https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.2.1) | uefi-202603.3 release |
| uefi-202603.2         | release     | [Jetson Linux 39.2](https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.2) | uefi-202603.2 release |
| uefi-202506.4         | release     | [IGX-SW 2.0](https://developer.nvidia.com/igx-downloads?sortBy=igx_downloads%2Fsort%2Fdate%3Adesc&query=igx-sw%202.0) | uefi-202506.4 release |
| uefi-202506.3         | release     | [Jetson Linux 38.4](https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.1) | uefi-202506.3 release |
| stable202504          | stable      | [Jetson Linux 36.4.4](https://developer.nvidia.com/embedded/jetson-linux-r3644) | The 202504 codeline |
| uefi-202405.3         | release     | [Jetson Linux 36.4.4](https://developer.nvidia.com/embedded/jetson-linux-r3644) | uefi-202405.3 release |
| uefi-202402.4         | stable      | [Jetson Linux 36.5.2](https://developer.nvidia.com/embedded/jetson-linux-r3652) | uefi-202402.4 release |
| uefi-202402.4-updates | stable      | [Jetson Linux 36.5.2](https://developer.nvidia.com/embedded/jetson-linux-r3652) | uefi-202402.4 release, plus updates |
| stable202210          | stable      | [Jetson Linux 35.6.1](https://developer.nvidia.com/embedded/jetson-linux-r3561) | The 202210 codeline |
| uefi-202210.10        | stable      | [Jetson Linux 35.7](https://developer.nvidia.com/embedded/jetson-linux-r357) | uefi-202210.10 release |
| uefi-202210.9         | stable      | [Jetson Linux 35.7](https://developer.nvidia.com/embedded/jetson-linux-r357) | uefi-202210.9 release, which was incorporated into Jetson Linux 35.7 |
| r35.7                 | stable      | [Jetson Linux 35.7](https://developer.nvidia.com/embedded/jetson-linux-r357) | An alias for uefi-202210.9 |
| r35.7-updates         | stable      | [Jetson Linux 35.7](https://developer.nvidia.com/embedded/jetson-linux-r357) | Jetson Linux 35.7 release, plus updates |
| r35.6.4               | stable      | [Jetson Linux 35.6.4](https://developer.nvidia.com/embedded/jetson-linux-r3564) | An alias for uefi-202210.5.3 |
| r35.6.4-updates       | stable      | [Jetson Linux 35.6.4](https://developer.nvidia.com/embedded/jetson-linux-r3564) | Jetson Linux 35.6.4 release, plus updates |

[Archived Combinations](CombosArchive)
