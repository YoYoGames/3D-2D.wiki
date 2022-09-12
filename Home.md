# 3D-2D Sprite Tool

## Overview

![Overview](/images/Overview.png)

## Main Pane

### Model Tab

![Model_Tab](/images/Model_Tab.png)

### Attachments Tab

![Attachments_Tab](/images/Attachments_Tab.png)

## Viewport

![Viewport](/images/Viewport.png)

### Controls

|---|---|---|
|![Move Gizmo](/images/Gizmo_Move.png)|![Rotate Gizmo](/images/Gizmo_Rotate.png)|![Scale Gizmo](/images/Gizmo_Move.png)|

## Animation Player
![Animation Player](/images/Animation_Player.png)
## Export Options
![Export Options](/images/Export_Options.png)
## Exporting from Blender
![Exporting from Blender](/images/Exporting_from_Blender.png)
![Apply Transforms in Blender](/images/Apply_Transforms_Blender.png)
from the top menu inside of your 3D Viewport.
File formats that are currently enabled for loading in SpriteTool are FBX, OBJ, glTF 2.0 and COLLADA. The first two are the most widely used in game development today. File format you choose should not affect what the model is going to look like after importing it into SpriteTool, except for its default orientation in space. This is caused by the fact that different file formats use different coordinate systems. This can be easily fixed by rotating and scaling the model in SpriteTool, or you can find out which settings work the best for given file format. For FBX I’ve had the most success with -X axis as forward and -Z axis as up:
![FBX Export Preset for Blender](/images/FBX_Preset_Blender.png)
## Current limitations
Because of the shaders currently used for rendering models and the vertex format specified in them, all models loaded need to have texture coordinates (i.e. be UV unwrapped) and have normal vectors. If you do not wish to use textures, you could for example simply use the “Smart UV projection” option in Blender just to ensure the texture coordinates are there. There is also a limit of maximum bones that a model can have currently set to 128. If your model has more bones than that, it will not render correctly!