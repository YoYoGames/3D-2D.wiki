## Exporting from Blender

Before exporting from [Blender](https://www.blender.org/), make sure that you have [applied all transforms](https://docs.blender.org/manual/en/latest/scene_layout/object/editing/apply.html#transforms) to your model, which
should look like this (location and rotation is all 0s and scale is all 1s):

![Exporting from Blender](/images/Exporting_from_Blender.png)

If this is not the case, you can do so by selecting `Object` > `Apply` > `All Transforms`: 

![Apply Transforms in Blender](/images/Apply_Transforms_Blender.png)

from the top menu inside of your 3D Viewport.

> __NOTE__ Blender's `Apply Transforms` "applies" the transform of the model object to the vertices e.g. if the transform is set to a translation of x by 10 then all vertices of the model will have 10 added to their x coordinate.  
In GameMaker this corresponds to setting the world matrix to an identity matrix `matrix_build_identity()` after you've applied the translation to all vertices in the vertex buffer.

File formats that are currently enabled for loading in SpriteTool are FBX, OBJ, glTF 2.0 and COLLADA. The first two are the most widely used in game development today. The file format you choose should not affect what the model is going to look like after importing it into SpriteTool, except for its default orientation in space. This is caused by the fact that different file formats use different coordinate systems. This can be easily fixed by rotating and scaling the model in SpriteTool, or you can find out which settings work the best for the given file format. For FBX I’ve had the most success with -X axis as forward and -Z axis as up:

![FBX Export Preset for Blender](/images/FBX_Preset_Blender.png)