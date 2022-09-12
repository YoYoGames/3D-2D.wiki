## Export Options

![Export Options](/images/Export_Options.png)

1. Closes the `Export Options`.
2. This is a sampling viewport, where you can see what your model is going to look like when exported into sprites.
3. Here you can configure the size of the exported sprites.
4. Here you can select which camera is used when exporting the model.
5. Using these inputs you can additionally move, rotate and scale the model within the sampling viewport, so it fits in entirely at all times.
6. This configures how many rotations of the model you would like to export. For example for a platformer you can use the `Right` camera and 2 rotations and for an isometric game with 8 directions of movement you can use the `Isometric` camera and 8 rotations.
7. `Export Attached` shows/hides attachments in exported sprites. When `Attached Only` is enabled, the main model is hidden in the exported sprites, but it still occludes the attachments as if it was in there.
8. Here you can select where you would like to export the created sprites. If the model is animated, then a separate spritesheet is created for each of its animation and the animation name is appended to the file name. The angle of rotation is also appended to the file name as `_<angle>`.