# 3D-2D Sprite Tool

Welcome to the 3D-2D Sprite Tool wiki!

This wiki contains the documentation for the 3D-2D Sprite Tool for [GameMaker](https://gamemaker.io/en).

## Using the Tool

1. Load and configure a main model in the [`Model` tab](Main#model-tab) of the [Main Pane](Main): 
    1. Select a main model file using the ellipsis `...` and load it using the `Import` button.
    2. If needed, adjust the [transform](Main#transformation) to position it in the [Viewport](Viewport).
    3. Configure the [materials](Main#materials). Click each of the materials under `Materials` to load the correct texture images to use for them. [Flip UVs](Main#flip-uv-horvert) if needed.
    4. Configure the lighting to use for the model. Under `Ambient Light` and `Directional Lights`, configure the [ambient light](Main#ambient-light) and up to 8 [directional lights](Main#directional-lights).
2. Open the [Attachments tab](Main#attachments-tab) of the [Main Pane](Main) to add attachments to the main model.  
For every attachment that you want to add: 
    1. Click `Add Attachment` to add a new attachment to the [list](Main#attachments-list), then click the ellipsis `...` under `Settings` to select and load the model file for the attachment.
    2. Adjust the attachment's [transform](Main#transformation-1) relative to the main model or relative to the selected [bone](Main#attach-to-bone) of the main model.
    3. Configure the [materials](Main#material-list) in the same way as the main model.
3. If needed, adjust the [animation frame rate](Animation_Player#frame-rate) in the [Animation Player](Animation_Player) and deselect the [frames](Animation_Player#frame-previews) that you want to exclude from the final animation.
4. Open the [Export Options](Export_Options) on the right of the tool:
    1. Set the [sprite size](Export_Options#sprite-size) that you want to use.
    2. Select the [camera](Export_Options#camera) to use.
    3. Adjust the [transform](Export_Options#transform) to keep the entire model within the chosen sprite size.
    4. Choose [which parts](Export_Options#attachments) of the model to export: only the main model, the main model with attachments or attachments only.
    5. Choose the [number of rotations](Export_Options#rotations).
    6. Set the [export](Export_Options#export) file path by clicking the ellipsis `...`
    7. Click `Export` to export all animations as image strips and wait for the tool to complete the export.
5. [Import](Importing_In_GameMaker) the generated images in GameMaker.

If you created a save file before then you can load that instead via `File` > `Open` in the [Top Menu Bar](#top-menu-bar). Save files store all the information that's needed and have a `.json` file extension. The original model files and texture images are stored together with the `.json` file.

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