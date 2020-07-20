## Basics

![](http://gregnk.com/images/Screenshots/CCAnimationEditor/AnimationsLabeled.png)

### Animation Preview Controls

* **Frame** The current frame of the animation
* **Dir** The direction of the animation
* **Speed** The playback speed (does not affect in-game playback speed)

* **Toggle BG** Toggles the preview background colour between black and white
* **Play/Pause** Controls the animation playback

## Sheet editor

![](http://gregnk.com/images/Screenshots/CCAnimationEditor/Sheets.png)

### Properties

* **Name** The name of the sheet
* **Src** The location of the sheet file, loaded relative to the CrossCode Install Directory
* **Width** The width of each frame
* **Height** The height of each frame
* **XCount** The number of horizontal frames, automatically calculates based on Width when set to 0
* **OffX** The base offset of frames on the X-axis
* **OffY** The base offset of frames on the Y-axis

## Animation editor

![](http://gregnk.com/images/Screenshots/CCAnimationEditor/Animations.png)

### Properties

* **Name** The name of the animation
* **Sheet** The sheet of the animation
* **ShapeType** Controls how the 2d image is displayed to the 3d world
* **FlipX** Array, marks whether a direction of an animation should be flipped vertically
* **TileOffsets** Array, marks the tile offsets for each direction
* **TileOffsetsX** Array, marks the anchor offset for each direction on the X-axis
* **TileOffsetsY** Array, marks the anchor offset for each direction on the Y-axis
* **TileOffsetsZ** Array, marks the anchor offset for each direction on the Z-axis
* **Time** The amount of time per frame in seconds
* **Repeat** Whether the animation should loop
* **Frames** Array, the frame index values 
* **FramesAlpha** Array, the alpha (transparency) value for each frame
* **DirFrames** Array, the frame index values for each direction

### Animation player

* **Frame** The frame the animation preview is currently on
* **Dir** The mouse angle the animation is being played at
* **Speed** The speed multiplier for playing animation

### Arrays

![](http://gregnk.com/images/Screenshots/CCAnimationEditor/AnimationsArraysLabeled.png)

Arrays are edited on their own page <!-- THIS WILL CHANGE WHEN UI-REVAMP IS DONE -->, some arrays have fixed sizes dependent on other values (such as the amount of directions)

