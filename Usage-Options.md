# Main Window
 
### Sprite list:
Double clicking a spritesheet entry will open up a window where you can override the global fps/loop/alpha settings and customize indices used for all the animations in that spritesheet.

### Animation list:
Double clicking an animation entry will open up a window where you can override the global and spritesheets' fps/loop/alpha settings and customize indices used for that animation.

### Select Directory with Spritesheets:
Opens a file dialog for you to choose a folder containing the spritesheets you want to process.

### Select Save Directory:
Opens a file dialog for you to specify where the application should save the exported frames or GIF/WebP files.

### Create GIFs for Each Animation:
When enabled, generates animated .GIF files for each animation found in the spritesheet data.

### Create WebPs for Each Animation:
When enabled, generates animated .WebP files for each animation found in the spritesheet data.

### Frame Rate (fps):
Defines the playback speed of the animated image in frames per second.

### Loop Delay (ms):
Sets the minimum delay time, in milliseconds, before the animation loops again.

### Minimum Period (ms):
Sets the minimum duration, in milliseconds, before the animation loops again.

### Scale:
Resizes frames and animations using nearest-neighbor interpolation to preserve pixels. 

Negative numbers flip the sprites horizontally.

### Alpha Threshold (GIFs only):
This setting adjusts the level of transparency applied to pixels in GIF images.

The threshold value determines the cutoff point for transparency. 

Pixels with an alpha value below this threshold become fully transparent, while those above the threshold become fully opaque.

### Indices (not available in global settings):
Select the frame indices to use in the animation by typing a comma-separated list of non-negative integers.

### Keep Individual Frames: 
Select the frames of the animation to save by typing `all`, `first`, `last`, `none`, or a comma-separated list of integers or integer ranges. 

Negative numbers count from the final frame.

### Crop Individual Frames:
Crops every extracted png frame. 

(This doesn't affect GIFs, WebP's or single frame animations)

### Show User Settings:
Opens a window displaying a list of animations and spritesheets with settings that override the global configuration.

### Start Process:
Begins the tasks you have selected for processing.

***

# Menubar: File
### Select Directory:
Opens a file dialog for you to choose a folder containing the spritesheets you want to process.

### Select Files:
Opens a file dialog for you to manually choose spritesheet .XML/TXT and .PNG files.

### Clear Filelist and User settings:
Removes all entries from the list and clears the settings.

### Exit:
Exits the application

***

# Menubar: Import
### (FNF) Import FPS from character JSON:
Opens a file dialog for you to choose the folder containing the JSON files of your characters to automatically set the correct fps values of each animation.

FPS values are added to the User Settings.

### _NOT YET IMPLEMENTED_ (FNF) Set idle loop delay to 0:
Sets all animations containing the phrase 'idle' to have no delay before looping. 

Usually recommended.

***

# Menubar: Advanced
### Higher Color Quality (GIFs only):
When enabled, use Wand to achieve better colors. 

May increase processing time.

### Variable Delay:
When enabled, vary the delays of each frame slightly to more accurately reach the desired fps.

### Use All CPU Threads:
When checked, the application utilizes all available CPU threads. 

When unchecked, it uses only half of the available CPU threads.