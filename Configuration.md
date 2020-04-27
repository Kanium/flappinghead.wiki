To configure the settings of flappinghead you'll want to open up the program's folder and edit config.lua.

#### Bobble Constant
this adjusts how "violently" the head will shake while talking. The recommended values are 0.01 to 0.1

#### MouthOff
These two numbers are the offsets for the mouth. It's vitally important that you get this number accurately or else the mouth will animate all over the face while talking. 

Specifically these numbers refer to the center point of the open mouth. X being how far in pixels from the left of the image it is, and Y being how far down from the top of the image it is.

#### Noisegate, Noisecap, preAmp, and Quality
These are the default values the program will have when you start it up. It's recommended that you fine tune the program to your liking, and then edit this config to match your settings in the program. More details on what these terms mean is explored in [Audio Settings](https://github.com/Kanium/flappinghead/wiki/Audio-Settings).

#### Keybinds
The key bindings must always be put into quotation marks, and must be listed in the Love2D [Key Constants](https://love2d.org/wiki/KeyConstant)

#### Face Extras
To add additional levels of each emotion you must enable them here as well as filling out the appropriate images in the "Custom" folder.

#### Props
Props are in their own folder under Custom. They have no naming convention, and you're not limited in any way as to how many you'd like in here. Just make sure to toggle them on with the hotkey and enable them here.