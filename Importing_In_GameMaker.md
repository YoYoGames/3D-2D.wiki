## Importing In GameMaker

Once you have exported a couple of images using the Sprite Tool you can import them in GameMaker and create sprites from them.

In this short tutorial we will look at the steps needed to create a player character that moves in 8 directions with a couple of animations: idle, attacking and running.

### Result of the export

After exporting by clicking `Export` in the [Export Options](Export_Options.md) you should have a list of PNG images in the folder that you exported to. It looks something like the following: 

![Image Folder Contents](/images/Image_Folder_Contents.png)

### Same environment, same lighting

If you want to import several renders of different models into GameMaker you'll want to make sure that the lighting is the same on all of them.  

This can be done by applying the same lighting to all sprites by using the same lights (ambient and diffuse) in the Sprite Tool.

What you can do is create a "template" save file in the Sprite Tool that has the ambient and diffuse light settings that you want to use for all of them.  
Then, when loading your models into the tool, make sure to start from the template file.

Models exported with different lighting may look very different when they are exported: 

|Intended lighting setup (ambient+diffuse)|Setup with a missing diffuse light (only ambient)|
|----|----|
|![Player Idle Sprite](/images/Player_Idle_Sprite.png)|![Player Idle Sprite Missing Directional](/images/Player_Idle_Sprite_Missing_Directional.png)|

### Export Folder Contents

Depending on the number of rotations that you select in the [Export Options](Export_Options.md) and the number of animations that the model has you will get more or less image strips. The following shows the contents of a directory with the exported images for a basic character: 

![Image Folder Contents](/images/Image_Folder_Contents.png)

There are 24 files in the directory: the number of animations (3) times the number of rotations (8).

### Importing the Sprites

You can import all sprites at once by selecting them in Explorer and then dragging and dropping them onto the IDE. GameMaker will automatically add a sprite for every file and turn it into an animation. The `_strip55` tells GameMaker that this is an image strip that contains 55 frames of an animation.

All sprites are created with a name that corresponds to the filename.

![Sprite Folder Structure](/images/Sprite_Folder_Structure.png)

> **NOTE** Alternatively you can apply [Tags](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Asset_Management/Assets_And_Tags/Assets_And_Tags.htm) to a selection of sprites using the [Inspector](https://manual.yoyogames.com/IDE_Tools/The_Inspector.htm).  
For the sprites shown in the screenshot above you could add two tags: `player` and `idle`.  


### Renaming the Sprites



### Setting the origin

In order to avoid the sprite to "jump" to another position the origin of all sprites needs to be set to the same value.  
This can be done for all sprites at once by selecting them all and then changing the x and y value in the [Inspector](https://manual.yoyogames.com/IDE_Tools/The_Inspector.htm).

### Setting up for different cameras

This short tutorial page covered 8-way movement seen from an isometric 45 perspective but there are many other options that you can select from.

#### Isometric



#### Isometric 45



#### Topdown



#### Side (Left/Right)



#### Front/Back



### One sprite per direction



### Coding basic movement and updating the sprite

