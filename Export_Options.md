## Export Options

In the Export Options panel you can find all settings related to the sprite export, a preview and perform the exports.

![Export Options](/images/Export_Options.png)

### Preview

In this viewport you can see a preview of what your model is going to look like when exported into sprites. It shows the model at the current frame viewed from the selected camera.

> **IMPORTANT** The current version of the Sprite Tool doesn't ensure yet that all frames of an animation will be inside the sprite size that you select.  
You might need to do some trial and error with the [Transform](#Transform) and check the imported animations to see if they all play correctly.

### Sprite Size

Here you can configure the size of the exported sprites.

### Camera

Here you can select which camera is used when exporting the model.

### Transform

Using these inputs you can additionally move, rotate and scale the model within the sampling viewport, so it fits in entirely at all times.

### Rotations

This configures how many rotations of the model you would like to export. For example for a platformer you can use the `Right` camera and 2 rotations and for an isometric game with 8 directions of movement you can use the `Isometric` camera and 8 rotations.

### Attachments

This part contains settings related to exporting the model attachments.
`Export Attached` shows/hides attachments in exported sprites. When `Attached Only` is enabled, the main model is hidden in the exported sprites, but it still occludes the attachments as if it was in there.

### Export

Here you can select where you would like to export the created sprites. If the model is animated, then a separate spritesheet is created for each of its animation and the animation name is appended to the file name. The angle of rotation is also appended to the file name as `_<angle>`.