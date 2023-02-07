# Road Map

## Features to implement in order
This is the current plan to move to a usable program. The features, versions, and order may change.

### Beta

#### Branch screen_format (completed)
* Picture/New - choose screen mode and resolution
  * ~~implement color paging for >32 colors~~
  * ~~fix aspect ratio for non-square pixels~~
  * ~~add settings persistence to support default screen mode~~
* Picture/Screen Format - convert mode and resolution* 
  * ~~implement changes for extra halfbright mode~~
  * ~~add more demo pics now that color depth can be changed~~

#### Branch about_version (completed) v0.8
* Picture/About - give version info
  * ~~name/version number~~
  * ~~author~~
  * ~~picture~~
  * ~~license~~

#### Branch font_tool (completed) v0.9.1
* Font tool - change fonts

#### Branch brush_menu (completed) v0.9.2
* Brush menu - implement all
  * ~~Open~~
  * ~~Save as...~~
  * ~~Restore~~
  * ~~Size~~
  * ~~Flip~~
  * ~~Edge~~
  * ~~Rotate~~
  * ~~Change Color~~
  * ~~Bend~~
  * ~~Handle~~
* Picture - implement submenus
  * ~~Flip~~
  * ~~Change Color~~
  * ~~Spare~~

#### Branch develop (completed) v0.9.3
* Mode menu - implement ~~Smear~~, ~~Shade~~, ~~Blend~~, ~~Smooth~~

#### Branch develop (completed) v0.9.4
* ~~Prefs/Coords~~
* ~~Prefs/AutoTransp~~

#### Branch develop (in progress) v0.9.5
* import non-standard image sizes and formats
  * for large images:
    * ~~implement large page size~~
  * for images smaller than 320x200:
    * ~~implement checkerboard in out-of-bound areas~~
* fix crashing bugs
  * ~~work around SDL2 timer bug~~
  * ~~make sure window can't be resized larger than the desktop~~
* ~~improve logo to be more colorful~~
* add VGA (VESA) modes
  * ~~implement display info database generated from spreadsheet~~
  * ~~MCGA: 320x200~~
  * ~~VGA: 640x480~~
  * ~~SVGA: 800x600~~
  * ~~XGA: 1024x768~~
* maintain Raspberry Pi compatibility
  * ~~downgraded pygame API calls to 1.9.6~~

### Version 1.0

### Future versions
* Animation
* Font tool - load Amiga B&W and color fonts
