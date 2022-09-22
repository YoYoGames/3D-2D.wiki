## Exporting from Blender

[Blender](https://www.blender.org/) is a free 3D modelling program which can be used to create and import 3D models, and texture and animate them. Such models can then be exported for use with this tool.

Before exporting from Blender, make sure that you have [applied all transforms](https://docs.blender.org/manual/en/latest/scene_layout/object/editing/apply.html#transforms) to your model, which would result in the model's transforms looking like this (location and rotation is all 0s and scale is all 1s):

![Exporting from Blender](/images/Exporting_from_Blender.png)

If yours looks different, you can apply transforms by selecting `Object` > `Apply` > `All Transforms`: 

![Apply Transforms in Blender](/images/Apply_Transforms_Blender.png)

This option is accessed from the top menu inside of your 3D Viewport.

> __NOTE__ Blender's `Apply Transforms` "applies" the transform of the model object to the vertices, e.g. if the transform is set to a translation of x by 10 then all vertices of the model will have 10 added to their x coordinate.  
In GameMaker this corresponds to setting the world matrix to an identity matrix `matrix_build_identity()` after you've applied the translation to all vertices in the vertex buffer.

### Formats

File formats that are currently enabled for loading in the Sprite Tool are [FBX](https://www.autodesk.com/products/fbx/overview), [OBJ](https://en.wikipedia.org/wiki/Wavefront_.obj_file), [glTF 2.0](https://github.com/KhronosGroup/glTF) and [COLLADA](https://www.khronos.org/collada/).

The first two are the most widely used in game development today. The file format you choose doesn't affect what the model looks like after importing it into this tool, except for its default orientation in space.

This is caused by the fact that different file formats use different coordinate systems. This can be easily fixed by rotating and scaling the model in SpriteTool, or you can find out which settings work the best for the given file format.

For FBX we would recommend using -X axis as forward and -Z axis as up:

![FBX Export Preset for Blender](/images/FBX_Preset_Blender.png)