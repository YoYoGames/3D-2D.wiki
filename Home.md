# 3D-2D Sprite Tool

Welcome to the 3D-2D Sprite Tool wiki!

This wiki contains the documentation on the 3D-2D Sprite Tool for [GameMaker](https://gamemaker.io/en).

On this page you can find an overview of the tool with a short explanation of its different parts.

## Overview

![Overview](/images/Overview.png)

1. Top Menu Bar, where you can find the typical `File` menu. Under `File` you can create a new empty project, save the current one or load a saved project.
2. This is the [Main Pane](Main.md), where you will spend most time configuring your models and lighting.
3. In this [Viewport](Viewport.md) you can navigate around the model, see what it looks like from any side and also change its position, rotation and scale using a transformation gizmo.
4. This is the [Animation Player](Animation_Player.md), where you see preview of every frame of the currently selected animation, configure animation framerate and select which animation frames you would like to export.

## Current limitations
- All models loaded need to have texture coordinates (i.e. be [UV unwrapped](https://docs.blender.org/manual/en/latest/modeling/meshes/uv/unwrapping/index.html)) and have normal vectors because of the shaders currently used for rendering models and the vertex format specified in them.
- If you do not wish to use textures, you could for example simply use the [Smart UV Project](https://docs.blender.org/manual/en/latest/modeling/meshes/editing/uv.html#bpy-ops-uv-smart-project) option in Blender just to ensure the texture coordinates are there.
- There is also a limit of maximum bones that a model can have currently set to 128. If your model has more bones than that, it will not render correctly!