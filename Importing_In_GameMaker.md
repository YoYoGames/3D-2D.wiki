## Importing In GameMaker

Once you have exported a couple of images using the Sprite Tool you can import them in GameMaker and create sprites from them.

On this tutorial page we will look at the steps needed to create a player character viewed using an isometric camera under 45 degrees that can move in 8 directions with a couple of animations: idle, attacking and running.

### Exporting Sprites

First you need a couple of sprites to use for your character. In this example we use the following settings in the [Export Options](Export_Options.md) panel: 

![Image](/images/Export_Settings_Example.png)

The sprite size is set to 256x256 pixels.  
The camera is an isometric camera that looks at the character from a 45 degree angle.  
The model has been moved along the z axis by -1 to make sure it is nicely centered on the final image and the scale is set to 0.8 to make sure the entire animation stays within the 256x256 region.  
Rotations is set to 8 as we want the player character to move in 8 directions.

Click the `Export` button here to generate the images.

#### Exporting Multiple Sprites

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

After exporting you should have a list of PNG images in the folder that you exported to. It should look something like the following: 

![Image Folder Contents](/images/Image_Folder_Contents.png)

There are a total of 24 files in the directory: the number of animations (3) times the number of rotations (8).

All files are named according to a specific pattern: `"<filename><animation_name><angle>_strip<number_of_frames>.png"`

### Importing The Sprites

You can import all sprites at once by selecting them on your computer and then dragging and dropping them onto the IDE. GameMaker will automatically add a sprite for every file and turn it into an animation. The `_strip55` tells GameMaker that this is an image strip that contains 55 frames.

All sprites are created with a name that corresponds to the filename: 

![Sprites Unstructured](/images/Sprites_Unstructured.png)

This may not be too clear and you might want to rename the sprites. Here we will add a `spr_` prefix and remove the part starting with `_strip`. All sprites of a given animation will also go into their own group (see [The Asset Browser](https://manual.yoyogames.com/Introduction/The_Asset_Browser.htm)): 

![Sprite Folder Structure](/images/Sprite_Folder_Structure.png)

> **TIP** You can also apply [Tags](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Asset_Management/Assets_And_Tags/Assets_And_Tags.htm) to a selection of sprites using the [Inspector](https://manual.yoyogames.com/IDE_Tools/The_Inspector.htm) or by right-clicking a group in the [Asset Browser](https://manual.yoyogames.com/Introduction/The_Asset_Browser.htm) and assigning tags there.  
All the new sprites get the tag `player`, all sprites under the "idle" group get the `idle` tag, etc.
For the sprites shown in the screenshot above it means that they get two tags: `player` and `idle`.

### Setting The Origin

The newly added sprites don't have their origin at (0, 0). And the Sprite Tool currently doesn't support exporting the value of the origin. You have to set this manually for all sprites.

This can be done for all sprites at once by selecting them all and then changing the x and y value in the [Inspector](https://manual.yoyogames.com/IDE_Tools/The_Inspector.htm).

For the player character used in this example we set the origin to an x value of 128 and a y value of 168, which is somewhere in the middle between the character's feet. This is an appropriate value for the origin.

### Coding basic movement and updating the sprite

Create a new object `obj_player` and assign it the `spr_player_idle0` sprite. Idle means that the sprite will play the "idle" animation by default and the 0 indicates that its default orientation will be 0 degrees.

```gml
/// Step Event
var dx = keyboard_check(vk_right) - keyboard_check(vk_left);
var dy = keyboard_check(vk_down) - keyboard_check(vk_up);
```

Right and left will move the player diagonally. Up and down will move the player diagonally as well, along the other axis.

### Prefetching Textures

**TODO**

### The Final Result

![Result](/images/Result.gif)

### Other Camera Perspectives

This example showed just one of the possible camera perspectives that you can use with the Sprite Tool. Other cameras result in the game world being viewed in other perspectives.

If you want to learn more about setting up for different camera perspectives, see [Setting Up Different Cameras](Setting_Up_Different_Cameras.md).