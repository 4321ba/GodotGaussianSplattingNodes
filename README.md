# GodotGaussianSplattingNodes

Allows developers to use gaussian splatting objects as they would use a regular mesh + mesh instance.

This repository has multiple, diverged branches:

- `main`: CompositorEffect composition method + documentation (based on the [godot-gaussian-splatting](https://github.com/ReconWorldLab/godot-gaussian-splatting) codebase)
- `relightable-deferredshading`: CompositorEffect composition method + relightability with our own shading (based on the [godot-gaussian-splatting](https://github.com/ReconWorldLab/godot-gaussian-splatting) codebase)
- `relightable-godotshaded`: Fullscreen Quad composition method + relightability with Godot's shading (based on the [GodotGaussianSplattingGame](https://github.com/4321ba/GodotGaussianSplattingGame/tree/vitavehicle) codebase)
- `glTF-import`: Fullscreen Quad composition method + glTF import (based on the [GodotGaussianSplattingGame](https://github.com/4321ba/GodotGaussianSplattingGame/tree/vitavehicle) codebase)
- `merged-gltf-godotshaded`:  Fullscreen Quad composition method + relightability with Godot's shading + displaying non-relightable models with SH without change + glTF import (based on the [GodotGaussianSplattingGame](https://github.com/4321ba/GodotGaussianSplattingGame/tree/vitavehicle) codebase)
- `Demo_WhenHamstersAttackTD`: Branch `merged-gltf-godotshaded` + project [WhenHamstersAttackTD](https://github.com/4321ba/WhenHamstersAttackTD), for a demo integration into an existing codebase

This is my master thesis project. For the thesis itself, see the [documentation](https://github.com/4321ba/GodotGaussianSplattingNodes/tree/main/documentation) folder.

For the previous work which this project is based on, see the [GodotGaussianSplattingGame](https://github.com/4321ba/GodotGaussianSplattingGame/tree/vitavehicle) repo, which in turn was based on the [GodotGaussianSplatting](https://github.com/2Retr0/GodotGaussianSplatting) project.

For another implementation that popped up, see the [godot-gaussian-splatting](https://github.com/ReconWorldLab/godot-gaussian-splatting) repository. Parts of this codebase have also been merged there.
