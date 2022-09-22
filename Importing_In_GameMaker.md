## Importing In GameMaker

Once you have exported images using the Sprite Tool, you can import them in GameMaker and create sprites from them.

Here we will look at the steps needed to create a player character viewed using an isometric 45 degree camera that can move in 8 directions with a few animations: idle, attacking and running.

### Exporting Sprites

First you need to export sprites to use for your character. Here we use the following settings in the [Export Options](Export_Options.md) panel: 

![Image](/images/Export_Settings_Example.png)

The sprite size is set to 256x256 pixels.  

The camera is an isometric camera that looks at the character from a 45 degree angle.  

The model has been moved along the z axis by -1 to make sure it is nicely centered on the final image and the scale is set to 0.8 to make sure the entire animation stays within the 256x256 region.  

Rotations is set to 8 as the character needs animations in 8 directions.

Click the `Export` button here to generate the images. The tool will start exporting all the images and display the progress: 

![Sprite Tool Processing](/images/Sprite_Tool_Processing.gif)

### Exporting Various Models

At the moment this is only a single model. You will likely want to export more than just a player character.

When exporting multiple models you'll want to make sure that the lighting is the same on all of them.  

This can be done by applying the same lighting to all sprites by using the same lights (ambient and diffuse) in the Sprite Tool.

A way to do this is by creating a "template" save file in the Sprite Tool that has the ambient and diffuse light settings that you want to use for all of them.  

Then, when loading your models into the tool, make sure to start from the template file.

Models exported with different lighting may look very different when they are exported: 

|Intended lighting setup (ambient+diffuse)|Setup with a missing diffuse light (only ambient)|
|----|----|
|![Player Idle Sprite](/images/Player_Idle_Sprite.png)|![Player Idle Sprite Missing Directional](/images/Player_Idle_Sprite_Missing_Directional.png)|

### Export Folder Contents

After the export is done, you should have a list of PNG images in the folder that you exported to.

It should look something like this: 

![Image Folder Contents](/images/Image_Folder_Contents.png)

There are a total of 24 files in the directory: the number of animations (3) times the number of rotations (8).

All files are named according to a specific format: `"<filename><animation_name><angle>_strip<number_of_frames>.png"`

### Importing The Sprites

You can import all sprites at once by selecting them in your explorer, and then dragging and dropping them onto the IDE. GameMaker will automatically add a sprite for each file and turn it into an animation.

The `_strip55` suffix tells GameMaker that this is an image strip that contains 55 frames.

All sprites are created with a name that corresponds to the filename: 

![Sprites Unstructured](/images/Sprites_Unstructured.png)

This may not be too clear and you might want to rename the sprites. Here we will add a `spr_` prefix and remove the part starting with `_strip`. All sprites of a given animation will also go into their own group (see [The Asset Browser](https://manual.yoyogames.com/Introduction/The_Asset_Browser.htm)): 

![Sprite Folder Structure](/images/Sprite_Folder_Structure.png)

> **TIP** You can also apply [Tags](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Asset_Management/Assets_And_Tags/Assets_And_Tags.htm) to a selection of sprites using the [Inspector](https://manual.yoyogames.com/IDE_Tools/The_Inspector.htm) or by right-clicking a group in the [Asset Browser](https://manual.yoyogames.com/Introduction/The_Asset_Browser.htm) and assigning tags there.  
For example, all the new sprites would get the tag `player`, all sprites under the "idle" group would get the `idle` tag, etc.
For the sprites shown in the screenshot above it means that they get two tags: `player` and `idle`.

### Setting The Origins

The Sprite Tool doesn't currently support exporting a specific origin value. If you want to set an origin for your sprites, you have to set it manually for all of them.

This can be done for all sprites at once by selecting them all and then changing the x and y origin value in the [Inspector](https://manual.yoyogames.com/IDE_Tools/The_Inspector.htm).

For the player character used in this example we set the origin to an x value of 128 and a y value of 168, which is somewhere in the middle between the character's feet.

### The Result

Once you have all the sprites imported you can use them for an animated player character. Using the sprites imported above it looks like this: 

![Result](/images/Result.gif)

### Other Camera Perspectives

This example shows just one of the possible camera perspectives that you can use with the Sprite Tool. Other cameras result in the game world being viewed in other perspectives.  

You can experiment with the different camera setups and find the one that you like the most!