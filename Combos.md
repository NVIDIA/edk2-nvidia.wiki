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
| Combo | Description |
|------|------|
| main | The main codeline, which will always track the most recent code. |
| rel-35 | The rel-35 codeline, which is a stable codeline.   |
| rel-35-updates | The rel-35 codeline, plus specific updates that may not have been added to the rel-35 codeline yet. |
| jetson-r35.1 | The jetson-r35.1 release.  See [Jetson Linux 35.1](https://developer.nvidia.com/embedded/jetson-linux-r351).  |
| rel-34 | The rel-34 codeline, which was a pre-GA codeline.  It has been replaced by the rel-35 codeline. |
| rel-34-updates | The rel-34 codeline, plus specific updates that may not have been added to the rel-34 codeline yet. |
