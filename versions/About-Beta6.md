_released 2011-03-24_

Beta 6 of CorsixTH was released on March 24th, 2011, in line with our three-month release schedule. A number of new features and bugfixes have been implemented since the last beta.
The changelog can be found at the bottom of the page.

For information about how to use the new font support have a look at [[Fonts|this page]].

## Downloads

_Note: This release was created when we were hosted at Google Code, which is why the links point there._

  ** Operating System ** | ** Download Type ** | ** Link **
  -----------------------|---------------------|-----------
  Windows | Installer (both 32-bit and 64-bit) | [CorsixTH-Beta6-Installer.exe](http://code.google.com/p/corsix-th/downloads/detail?name=CorsixTH-Beta6-Installer.exe&can=2&q=)
  OS X | Universal Package | [CorsixTH-Beta6-OSX.dmg](http://code.google.com/p/corsix-th/downloads/detail?name=CorsixTH-Beta6-OSX.dmg&can=2&q=)
  Linux | 32-bit (x86) Debian Package | [corsix-th_0.6-beta_i386.deb](http://code.google.com/p/corsix-th/downloads/detail?name=corsix-th_0.6-beta_i386.deb&can=2&q=)
  Linux | 64-bit (amd64) Debian Package | [corsix-th_0.6-beta_amd64.deb](http://code.google.com/p/corsix-th/downloads/detail?name=corsix-th_0.6-beta_amd64.deb&can=2&q=)
  Any | Source Code | [CorsixTH-Beta6-Source.tar.gz](http://code.google.com/p/corsix-th/downloads/detail?name=CorsixTH-Beta6-Source.tar.gz&can=2&q=)


## Media

_(Click on this image to watch a video on Youtube)_
[![Watch a video at youtube](http://img.youtube.com/vi/4OvNZjoe_JE/0.jpg)](http://www.youtube.com/watch?v=4OvNZjoe_JE)

## Contact Links

- **[Mailing List](http://groups.google.com/group/corsix-th-dev)**
- **[Community Forum](http://www.corsixth.com/)**
- **[Facebook](http://www.facebook.com/pages/CorsixTH/163114513721075)**
- **[Twitter](http://twitter.com/CorsixTH)**

## Other Links

- **[Project Homepage](http://th.corsix.org/)**
- **[[FAQ|Frequently Asked Questions]]**

## Changelog

### Gameplay

- Feature: Staff speed!
- Added: All parts of research have been implemented, including machine strength improvements, drug improvements and the "concentrate research" button in the drug casebook.
- Added: Overdraft charges for having a negative balance.
- Fix: The length of a day was about half as long as it should be.
- Fix: A few occurrences of bone-idle patients have been resolved.
- Fix: Juniors were not correctly labeled as Doctors after promotion.
- Fix: Some crashes regarding receptionists.
- Fix: Never charge less than initial cost when reputation is below 500.
- Fix: Some repair animations were too short.
- Fix: Don't check winning and losing conditions so often.
- Fix: Taking loans can now make the player avoid losing.
- Fix: Level 7 had an emergency with an unavailable disease.
- Fix: Doctors on their way back to the research room or training room will no longer answer to any calls.
- Fix: Don't crash if a patient in a machine is sent home.
- Fix: Various tweaks to the operating theatre logic.
- Fix: Don't crash if the staff window of a leaving staff member is open when he/she leaves the world.
- Fix: Persistant data (salary, built rooms etc) are no longer lost after restarting a level.

### User Interface

- Feature: The drug casebook now shows if you can treat a disease or not, and in the latter case the tooltip tells you what is missing. Actual price is shown after some time, instead of charge %.
- Feature: Press and hold on value buttons will now make the value continue to increase until the button is released again.
- Feature: The Theme Hospital installation path can be changed from the  options menu.
- Added: The adviser will help out in a few more situations.
- Fix: Mouse position events such as moving staff around didn't work when scrolling using the arrow keys.
- Fix: Tooltips are now updated more frequently, most evidently in the research pane.

### Translations

- Feature: CorsixTH now supports TrueType fonts via FreeType2!
- Feature: To assist translators a new diff file is now created when you choose the debug option "dump strings" (with languages other than English). It contains those strings which are either found in English but not in the given language, or found in the given language but not in English.

- New languages: Traditional Chinese, Simplified Chinese, Russian.