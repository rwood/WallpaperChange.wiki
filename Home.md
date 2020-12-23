# Welcome to the WallpaperChange wiki!

##  Installation

Download the [Setup.exe](http://tamarau.com/WallpaperChange/Setup.exe). When the installer runs Windows will warn you that the file is not signed. You will have to click "More info" and then "Run anyway" to get the program installed.

## Configuration

You should be able to find the app running in the system tray.  Right-click and select "Settings".
 * "Transition Time" - Is how long the program should take to transition from one wallpaper to the next. It's in milliseconds.  The default is 5000 (5 seconds.)
 * "Transition Slices" - Wallpaper change will blend the two wallpapers to achieve a transition effect. The slices is how many blends should be done during the transition time. The default is 10.
 * "Wallpaper Style" - Fill, Tiled, Centered, Stretched. Fill is the default.
 * "Start Application with Windows" - Will copy the Start Menu shortcut for WallpaperChange to the Startup folder. Unchecking it will delete the Startup folder shortcut.  Checked is default.
 * "Time of Day"/"File" - Select a time of day, and an image file. At that time of day, WallpaperChange will set the wallpaper to the selected file. The "X" removes the entry.  More entries can be added by clicking the Plus.

Click Save to save your settings.

Settings are stored in %AppData%\Local\WallpaperChange\settings.json

