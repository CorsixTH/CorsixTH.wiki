# Summary of changes in version 0.10 (released 2012-09-24)

# CorsixTH - Version 0.10

Most notable new features this time are the addition of earthquakes and that handyman priorities are functional. You can find the changelog at the bottom of this page.

**Android:** If you would like to try out the game on your Android device you can find Alan Woolley´s excellent port [on his blog](http://www.armedpineapple.co.uk/projects/corsixth-for-android/). Note that it is in its own experimental stage at the moment.

## Downloads

<table>
  <tr><td>** Operating System **</td><td>** Download Type **</td><td>** Link **</td></tr>
  <tr><td>Windows</td><td>Installer (both 32-bit and 64-bit)</td><td>[CorsixTH-0.10-Installer.exe](http://code.google.com/p/corsix-th/downloads/detail?name=CorsixTH-0.10-Installer.exe&can=2&q=)</td></tr>
  <tr><td>Windows</td><td>Archive (32-bit)</td><td>[CorsixTH-0.10-Win32.zip](http://code.google.com/p/corsix-th/downloads/detail?name=CorsixTH-0.10-Win32.zip)</td></tr>
  <tr><td>Windows</td><td>Archive (64-bit)</td><td>[CorsixTH-0.10-Win64.zip](http://code.google.com/p/corsix-th/downloads/detail?name=CorsixTH-0.10-Win64.zip)</td></tr>
  <tr><td>OS X</td><td>Universal Package</td><td>[CorsixTH-0.10-2-OSX.dmg](http://code.google.com/p/corsix-th/downloads/detail?name=CorsixTH-0.10-2-OSX.dmg)</td></tr>
  <tr><td>Linux</td><td>32-bit (x86) Debian Package</td><td>[corsix-th_0.10_i386.deb](http://code.google.com/p/corsix-th/downloads/detail?name=corsix-th_0.10-1_i386.deb)</td></tr>
  <tr><td>Linux</td><td>64-bit (amd64) Debian Package</td><td>[corsix-th_0.10_amd64.deb](http://code.google.com/p/corsix-th/downloads/detail?name=corsix-th_0.10-1_amd64.deb)</td></tr>
  <tr><td>Any</td><td>Source Code</td><td>[CorsixTH-0.10-Source.tar.gz](http://code.google.com/p/corsix-th/downloads/detail?name=CorsixTH-0.10-Sourze.tar.gz&can=2&q=)</td></tr>
</table>

## Contact Links

- **[Mailing List](http://groups.google.com/group/corsix-th-dev)**
- **[Community Forum](http://www.corsixTH.com/)**
- **[IRC](IRC)**
- **[Facebook](http://www.facebook.com/pages/CorsixTH/163114513721075)**
- **[Twitter](http://twitter.com/CorsixTH)**

## Other Links

- **[Project Homepage](http://th.corsix.org/)**
- **[FAQ](http://code.google.com/p/corsix-th/wiki/FrequentlyAskedQuestions)**

## How versions work

If you have been wondering how the new version system works:
When major new features are added the second digit is increased.
When there are only fixes or smaller new features the third digit
is increased.

In this version, for example, earthquakes have been added. That is a major new feature, so the second digit gets changed.

## Changelog

### Not Yet Implemented

- Epidemics
- Rats
- Graphs
- Visual effects on patients with serious radiation and jellyitis.
- Fullscreen animations such as the level screen and winning letter.

### Known Issues

- If the X-Ray Viewer is inaccessible in the Operating Theatre no image will be shown on it.
- If the user exits the game via "the cross" when in windowed mode settings are not saved.
- Radiators and other "edge tile" objects occupy a whole tile instead of just one edge of the tile.
  
### Gameplay

- Added: Earthquakes have recently been reported!
- Added: Handyman priorities have been added. They can also be told to stay and respond to calls in one building (parcel) only.
- Added: Staff's happiness will change due to more environmental factors.

- Change: The files containing dumped strings are now created alongside the config file instead of in the installation directory.

- Fix: Handymen will now meander inside a room until the machine which needs repair is free for use.
- Fix: The URL in the config file pointing to better quality music was outdated. Note that this only affects new installations.
- Fix: Two identical entries were shown in the drug casebook if a new disease was discovered when it was open.
- Fix: Don't crash when a saved game with the town map open is loaded.
- Fix: Too large rooms could make them unusable.
- Some graphical glitches have been fixed.

### User Interface

- Added: The Map Editor and Animation Viewer have new icons.
- Change: In debug mode all gamelog output is now also displayed in the command prompt.
- Fix: Don't initiate a window move if it happens to be below a top menu selection.
- Fix: Don't show the main menu under any circumstances when closing the options menu in-game.

### Map Editor

- Fix: The "Save" and "Save As" buttons now do what they should do.
- Fix: There were some strange log messages on opening the editor.
- Added: The arrow keys can now be used to scroll the map.
- Change: Removed a lot of tiles from the palette, since maps may not work as intended if they would be used.