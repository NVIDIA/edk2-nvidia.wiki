# NVIDIA Edkrepo Combinations

When creating NVIDIA workspaces with edkrepo, a combination identifier must be
provided.  This page lists the available combinations and their purpose.

First, the NVIDIA manifest repository must be added to your edkrepo configuration:
```
edkrepo manifest-repos add nvidia https://github.com/NVIDIA/edk2-edkrepo-manifest.git main nvidia
```

Then, a workspace can be cloned:
```
edkrepo clone <workspace_root> NVIDIA-Platforms <combo>
```

The workspace will be created under `workspace_root`.  `<combo>` must be a
value listed in the following table.

## Available Combinations
| Combo | Type | Description |
|------|------|------|
| main |       | The main codeline, which will always track the most recent pre-release code |
| uefi-202308.1 | pre-release | uefi-202308.1 release |
| uefi-202308.1-updates | pre-release | uefi-202308.1 release, plus updates |
| uefi-202308.0 | pre-release | uefi-202308.0 release |
| uefi-202308.0-updates | pre-release | uefi-202308.0 release, plus updates |
| uefi-202307.0 | pre-release | uefi-202307.0 pre-release |
| uefi-202307.0-updates | pre-release | uefi-202307.0 pre-release, plus updates |
| stable202305 | stable | The 202305 codeline, which is the current release codeline |
| uefi-202305.2 | stable | uefi-202305.2 release |
| uefi-202305.2-updates | stable | uefi-202305.2 release, plus updates |
| uefi-202305.1 | stable | uefi-202305.1 release |
| uefi-202305.1-updates | stable | uefi-202305.1 release, plus updates |
| uefi-202305 | pre-release | uefi-202305.0 pre-release |
| stable202210 | stable | The 202210 codeline |
| uefi-202210.3 | stable | uefi-202210.3 release, which was incorporated into Jetson Linux 35.4.1 |
| r35.4.1 | stable | An alias for uefi-202210.3 |
| r35.4.1-updates | stable | Jetson Linux 35.4.1 release, plus updates |
| r35.3.1 | stable | Jetson Linux 35.3.1 release |
| r35.3.1-updates | stable | Jetson Linux 35.3.1 release, plus updates |
| r35.2.1 | stable | Jetson Linux 35.2.1 release |
| r35.2.1-updates | stable | Jetson Linux 35.2.1 release, plus updates |
