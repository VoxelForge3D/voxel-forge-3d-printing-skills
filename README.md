![Voxel Forge 3D Printing Skills](assets/banner.png)

# Voxel Forge 3D Printing Skills

**English** · [Español](README.es.md) · [Installation](INSTALL.md) · [v0.1.1](CHANGELOG.md) · [Voxel Forge](https://voxelforge.org/)

Choose a skill for the model you have. Install only the ones you need. Each package works independently with Codex and Google Antigravity.

## Pick a starting point

| Input | Skill | Sample | Download |
|---|---|---|---|
| Photos, measurements or CAD | **[Mechanical Design](https://github.com/VoxelForge3D/voxel-forge-mechanical-design)** | Parametric link in FreeCAD | [ZIP](https://github.com/VoxelForge3D/voxel-forge-mechanical-design/releases/download/v0.1.1/voxel-forge-mechanical-design-v0.1.1.zip) |
| Photos, a sketch or a mesh | **[Organic Modeling](https://github.com/VoxelForge3D/voxel-forge-organic-modeling)** | Sculpted pumpkin in Blender | [ZIP](https://github.com/VoxelForge3D/voxel-forge-organic-modeling/releases/download/v0.1.1/voxel-forge-organic-modeling-v0.1.1.zip) |
| STL or 3MF, with or without color | **[Model Splitter](https://github.com/VoxelForge3D/voxel-forge-model-splitter)** | Six-part lighthouse with joints | [ZIP](https://github.com/VoxelForge3D/voxel-forge-model-splitter/releases/download/v0.1.1/voxel-forge-model-splitter-v0.1.1.zip) |

Each ZIP contains its own installer, examples, scripts and guides. For a first try without CAD software, start with **Model Splitter** and the included lighthouse.

![Lighthouse assembled and separated](assets/lighthouse.png)

[Download the interactive 3D example](https://github.com/VoxelForge3D/voxel-forge-model-splitter/releases/download/v0.1.1/Lighthouse.html) · Open the HTML file locally. Drag to rotate and use the slider to check the assembly.

## Install on Windows

1. Install [Codex](https://developers.openai.com/codex/quickstart/) or [Antigravity](https://antigravity.google/download) and [uv](https://docs.astral.sh/uv/getting-started/installation/) or Python 3.10+ with pip. See the [full setup guide](INSTALL.md) for downloads and configuration.
2. Extract the skill ZIP outside your agent folders. Open PowerShell in the folder with `SKILL.md`. Internet access is needed to fetch dependencies.
3. Choose **one** command.

```powershell
.\install.cmd codex
.\install.cmd antigravity
.\install.cmd both
```

The installer creates a private Python environment for the skill. Both clients share it. Install CAD programs and slicers separately. Restart your client or open a new session after installation.

## Try it

```powershell
.\run.cmd doctor
.\run.cmd demo demo
```

Run these from the extracted skill folder. Expect `Dependencies OK`. The demo creates a new directory. Use a fresh output name on subsequent runs.

> Describe the desired part, dimensions, material and printer. Include photos with a ruler in the same plane as the part if scale matters.

## Before printing

Run `.\run.cmd profiles` and adapt a copy of a JSON profile to your build volume, margins, nozzle, line width, material and clearance. Check orientation against actual loads. Inspect the sliced layers and test critical fits physically.

Automatic slicing supports compatible local Anycubic Slicer Next presets. OrcaSlicer, PrusaSlicer, Bambu Studio and Cura are detected for manual use. Fusion MCP is optional. The tools never submit a print job.

---

Software and instructions · [MIT](LICENSE) · [Brand assets](BRAND.md) · [Voxel Forge](https://voxelforge.org/) · Santa Cruz de la Sierra, Bolivia
