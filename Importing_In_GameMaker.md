## Importing In GameMaker

Once you have exported a couple of images using the Sprite Tool you can import them in GameMaker and create sprites from them.

In this short tutorial we will look at the steps needed to create a moving player character with a couple of animations: idle, attack and running.

### Making sure all models in a project have the same lighting

If you want to import several renders of different models into GameMaker you'll want to make sure that the lighting is the same on all of them.  
The only way to have the same lighting applied to all sprites is by using the same setup in the Sprite Tool.  
You can do this by creating a "template" save file with a model and the ambient and diffuse light settings that you want to use for all of them.

Example image comparison: two identical sprites with a diffuse light missing on one of them.

|Intended lighting setup|Setup with a missing diffuse light|
|----|----|
|![Player Idle Sprite](/images/Player_Idle_Sprite.png)|![Player Idle Sprite Missing Directional](/images/Player_Idle_Sprite_Missing_Directional.png)|

### Export Folder Contents

![Image Folder Contents](/images/Image_Folder_Contents.png)

### Importing the Sprites

![Sprite Folder Structure](/images/Sprite_Folder_Structure.png)

### Setting up for different cameras

#### Isometric



#### Isometric 45



#### Topdown



#### Side (Left/Right)



#### Front/Back



### One sprite per direction



### Center the origin



### Coding basic movement and updating the sprite

