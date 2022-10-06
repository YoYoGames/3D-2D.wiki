# 3D-2D Sprite Tool

Welcome to the 3D-2D Sprite Tool wiki!

This wiki contains the documentation for the 3D-2D Sprite Tool for [GameMaker](https://gamemaker.io/en).

## Using the Tool

1. Load and configure a main model: 
    1. Select a main model file in the [`Model` tab](Main.md#model-tab) of the [Main Pane](Main) using the ellipsis `...` and load it using the `Import` button.
    2. Adjust its transform to position it in the [Viewport](Viewport).
    3. Configure the materials. Click the materials under `Materials` to load the correct texture images to use for them. Flip UVs if needed.
    4. Configure the lighting to use for the model. Under `Ambient Light` and `Directional Lights` configure the [ambient](Main.md#ambient-light) and up to 8 [directional](Main.md#directional-lights) lights.
2. Open the [Attachments tab](Main.md#attachments-tab) of the [Main Pane](Main) to add attachments to the main model.  
For every attachment that you want to add: 
    1. Click `Add Attachment` to add a new attachment to the list, then click the ellipsis `...` under `Settings` to select and load the model file for the attachment.
    2. Adjust the model's transform relative to the main model or relative to the selected bone of the main model.
    3. Configure the materials in the same way as with the main model.
3. If needed, adjust the animation frame rate in the [Animation Player](Animation_Player.md) and deselect the frames that you don't want to include in the final animation.
4. Open the [Export Options](Export_Options.md) on the right of the tool:
    1. 
    1. Export the model in the [Export Options](Export_Options.md).
5. [Import](Importing_In_GameMaker.md) the generated images in GameMaker.

## Overview

This is the main interface of the 3D-2D tool:

![Overview](images/Overview.png)

### Top Menu Bar
Here you can find the typical `File` menu. Under `File` you can create a new empty project, save the current one or load a saved project.

### [Main Pane](Main)
This is where you will spend most of your time configuring your models and lighting.

### [Viewport](Viewport)
Here you can navigate around the model and preview it from any angle. You can also change its position, rotation and scale using a transformation gizmo.

### [Animation Player](Animation_Player)
Here you will see every frame of the currently selected animation. You can also configure animation framerate and select which animation frames you would like to export.

## Exporting from Blender

You may already have a model file, complete with textures and animations. If not, you can create or import a model in [Blender](https://www.blender.org/) and then export it for use with the Sprite Tool.

To learn more about preparing models for use with the Sprite Tool and exporting them, see [Exporting From Blender](Exporting_From_Blender).

## Importing in GameMaker

Once you've generated image files with this tool you can [import them in GameMaker](Importing_In_GameMaker).

## Current limitations
- All models loaded need to have texture coordinates (i.e. be [UV unwrapped](https://docs.blender.org/manual/en/latest/modeling/meshes/uv/unwrapping/index.html)) and have normal vectors because of the shaders currently used for rendering models and the vertex format specified in them.
- If you don't wish to use textures, use the [Smart UV Project](https://docs.blender.org/manual/en/latest/modeling/meshes/editing/uv.html#bpy-ops-uv-smart-project) option in Blender to ensure the texture coordinates are there.
- There is also a limit of maximum bones that a model can have currently set to 128. If your model has more bones than that, it will not render correctly!