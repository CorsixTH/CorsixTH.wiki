_released 2012-11-17_

This version is a bugfix release only, which means that there are no new features. You will hopefully find this release quite stable. If you want to know more about known problems and not yet implemented features you can have a look at the [0.10 changelog](AboutVersionZeroOneZero#Changelog).

**Debian packages:** There are two versions of debian packages. If you are running Debian "stable", or Ubuntu 12.04 or earlier, choose the one with "stable" in the name, if you are running Debian "testing" or "unstable" releases, or Ubuntu 12.10 or later, choose the other one. Under some circumstances music does not play. We are investigating this.

**Android:** If you would like to try out the game on your Android device you can find Alan Woolley´s excellent port on [Google Play](https://play.google.com/store/apps/details?id=uk.co.armedpineapple.cth) or [on his blog](http://www.armedpineapple.co.uk/projects/corsixth-for-android/). Note that it is in its own experimental stage at the moment.

## Downloads

_Note: This release was created when we were hosted at Google Code, which is why the links point there._

  ** Operating System ** | ** Download Type ** | ** Link **
  -----------------------|---------------------|-----------
  Windows | Installer (both 32-bit and 64-bit) | [CorsixTH-0.11-Installer.exe](http://code.google.com/p/corsix-th/downloads/detail?name=CorsixTH-0.11-Installer.exe)
  Windows | Archive (32-bit) | [CorsixTH-0.11-Win32.zip](http://code.google.com/p/corsix-th/downloads/detail?name=CorsixTH-0.11-Win32.zip)
  Windows | Archive (64-bit) | [CorsixTH-0.11-Win64.zip](http://code.google.com/p/corsix-th/downloads/detail?name=CorsixTH-0.11-Win64.zip)
  OS X | Universal Package | [CorsixTH-0.11-OSX.dmg](http://code.google.com/p/corsix-th/downloads/detail?name=CorsixTH-0.11-OSX.dmg)
  Linux | 32-bit (x86) Debian Package (stable) `**` | [corsix-th_0.11-1stable_i386.deb](http://code.google.com/p/corsix-th/downloads/detail?name=corsix-th_0.11-1stable_i386.deb)
  Linux | 64-bit (amd64) Debian Package (stable) `**` | [corsix-th_0.11-1stable_amd64.deb](http://code.google.com/p/corsix-th/downloads/detail?name=corsix-th_0.11-1stable_amd64.deb)
  Linux | 32-bit (x86) Debian Package `**` | [corsix-th_0.11-1_i386.deb](http://code.google.com/p/corsix-th/downloads/detail?name=corsix-th_0.11-1_i386.deb)
  Linux | 64-bit (amd64) Debian Package `**` | [corsix-th_0.11-1_amd64.deb](http://code.google.com/p/corsix-th/downloads/detail?name=corsix-th_0.11-1_amd64.deb)
  Android | Package | [CorsixTH for Android 0.4.1](http://www.armedpineapple.co.uk/downloads/?did=13) (also available on Google Play!)
  Any | Source Code | [CorsixTH-0.11-Source.tar.gz](http://code.google.com/p/corsix-th/downloads/detail?name=CorsixTH-0.11-Source.tar.gz)


`*` See above in the release description if you are unsure which one to choose.

## Media

_(Click on this image to watch a video on Youtube)_
[![Watch a video at youtube](http://img.youtube.com/vi/ElKXm65W2qg/0.jpg)](http://www.youtube.com/watch?v=ElKXm65W2qg)

## Contact Links

- **[Mailing List](http://groups.google.com/group/corsix-th-dev)**
- **[Community Forum](http://www.corsixTH.com/)**
- **[Facebook](http://www.facebook.com/CorsixTH)**
- **[Twitter](http://twitter.com/CorsixTH)**

## Other Links

- **[Project Homepage](http://th.corsix.org/)**
- **[[FAQ|Frequently Asked Questions]]**

## Changelog

This is a bugfix release. For known issues etcetera, check out the
changelog for [[About Version Zero One Zero|version 0.10 here]].


### Gameplay

- Fix: Patients were not fully diagnosed according to settings in the policy screen.
- Fix: The game now handles a player trying to cheat into an earthquake on levels 1-4.
- Fix: It was not possible to sell equipment in rooms if you had a negative balance.
- Fix: Handymen could not be placed inside rooms.
- Fix: Handymen would get called to clean soot in blown up rooms.
- Fix: Machines that need to be repaired will now cancel that request if they are blown up.
- Fix: If a cured patient was leaving a room just as it crashed because of an earthquake the game would throw an error.
- Fix: Alien DNA could under some circumstances not have the "concentrate research" button clicked without triggering a crash.
- Fix: A crash occurring under some circumstances if the player picked up a staff member.

  
### User Interface

- Enchancement: Since consultants are unable to learn new skills icons for not yet fully learned skills are now removed when a doctor is promoted.
- Fix: Disabling background music no longer disables sound effects on Windows.
- Fix: Checking if a sound exists crashed the game if there was no sound archive at all.
- Fix: If the player paused the game from the top menu bar while an earthquake was active it would be impossible to scroll.

  
### Graphics

- Fix: On a few levels some sliding doors would not animate correctly.
- Fix: Vomiting standard males had the wrong animation.