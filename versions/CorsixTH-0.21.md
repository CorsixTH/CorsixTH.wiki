_released 2013-05-05_

This is simply a bugfix release for version 0.20. The changelog below contains details for this release, but check out [the 0.20 page too](http://code.google.com/p/corsix-th/wiki/AboutVersionZeroTwoZero) for more information.

**Known issue:** The enter key does not work as a shortcut and the Start and Cancel buttons are misplaced at the Campaign menu.

**Debian packages:** Would you like to help us create packages for future releases? Send an e-mail to th (at) corsix.org!

**Android:** If you would like to try out the game on your Android device you can find Alan Woolley´s excellent port on [Google Play](https://play.google.com/store/apps/details?id=uk.co.armedpineapple.cth) or [on his blog](http://www.armedpineapple.co.uk/projects/corsixth-for-android/). Note that it is in its own experimental stage at the moment.

## Downloads

_Note: This release was created when we were hosted at Google Code, which is why the links point there._

  ** Operating System ** | ** Download Type ** | ** Link **
  -|-|-
  Windows | Installer (both 32-bit and 64-bit) | [CorsixTH-0.21-Installer.exe](http://code.google.com/p/corsix-th/downloads/detail?name=CorsixTH-0.21-Installer.exe)
  Windows | Archive (32-bit) | [CorsixTH-0.21-Win32.zip](http://code.google.com/p/corsix-th/downloads/detail?name=CorsixTH-0.21-Win32.zip)
  Windows | Archive (64-bit) | [CorsixTH-0.21-Win64.zip](http://code.google.com/p/corsix-th/downloads/detail?name=CorsixTH-0.21-Win64.zip)
  OS X | Universal Package (32-bit) | [CorsixTH-0.21-OSX32.dmg](http://code.google.com/p/corsix-th/downloads/detail?name=CorsixTH-0.21-OSX32.dmg)
  OS X | Universal Package (64-bit) | [CorsixTH-0.21-OSX64.dmg](http://code.google.com/p/corsix-th/downloads/detail?name=CorsixTH-0.21-OSX64.dmg)
  Linux | 32-bit (x86) Debian Package (stable) `**` | [corsix-th_0.21-1stable_i386.deb](http://code.google.com/p/corsix-th/downloads/detail?name=corsix-th_0.21-1stable_i386.deb)
  Linux | 64-bit (amd64) Debian Package (stable) `**` | [corsix-th_0.21-1stable_amd64.deb](http://code.google.com/p/corsix-th/downloads/detail?name=corsix-th_0.21-1stable_amd64.deb)
  Linux | 32-bit (x86) Debian Package `**` | [corsix-th_0.21-1_i386.deb](http://code.google.com/p/corsix-th/downloads/detail?name=corsix-th_0.21-1_i386.deb)
  Linux | 64-bit (amd64) Debian Package `**` | Go here: [http://debian.crustynet.org.uk/corsix-th](http://debian.crustynet.org.uk/corsix-th/)
  Android | Package | [Google Play](https://play.google.com/store/apps/details?id=uk.co.armedpineapple.cth) or [this blog](http://www.armedpineapple.co.uk/projects/corsixth-for-android/)
  Any | Source Code | [CorsixTH-0.21-Source.tar.gz](http://code.google.com/p/corsix-th/downloads/detail?name=CorsixTH-0.21-Source.tar.gz)


`*` See above in the release description if you are unsure which one to choose. 

## Changelog

This is mainly a bugfix release, but a few minor features are still also
introduced, see the changelog below. 

### Gameplay

- Fix: Staff would sometimes not go for a break.
- Fix: A few crashes related to Handymen.
- Fix: An error could occur if a fax message was removed just as it was animating into view.
- Fix: Patients could sometimes be told to go home multiple times, resulting in a crash.
- Fix: If a queueing patient was heading for a drinks machine just as the player moved that machine the game would crash.



### User Interface

- Added: Scrolling momentum when using the middle button.
- Added: There is now a clock in the right corner of the menu bar that shows the real world time. It can be toggled between AM/PM and 24h in the configuration file.



### Hotkeys

- Added: Hotkeys for the Jukebox (J), Save game menu (Shift + S), Load game menu (Shift + L), to restart the level (Shift + R) and finally quit the current game and take you back to the opening screen (Shift + Q).

- Change: Restart is now Shift + F10 instead of only F10.
- Change: Toggle adviser is now Shift + A instead of only A.
- Change: Key combinations will only trigger if that exact combination is pressed. E.g. Ctrl + R will not trigger R too.
- Change: Alt + F4 is now the hotkey to quit CorsixTH.

- Fix: Added a configuration option to have the possibility to use Shift + C as hotkey to open the Drug casebook instead of C. This is to workaround a bug that when you press on the volume down key on your keyboard the Drug casebook would open.



### Map Editor

- Added: Undo/Redo functionality.
- Added: Street lamps and the dead looking tree.


## Contact Links

- **[Mailing List](http://groups.google.com/group/corsix-th-dev)**
- **[Community Forum](http://www.corsixTH.com/)**
- **[IRC](IRC)**
- **[Facebook](http://www.facebook.com/CorsixTH)**
- **[Twitter](http://twitter.com/CorsixTH)**

## Other Links

- **[Project Homepage](http://th.corsix.org/)**
- **[FAQ](http://code.google.com/p/corsix-th/wiki/FrequentlyAskedQuestions)**