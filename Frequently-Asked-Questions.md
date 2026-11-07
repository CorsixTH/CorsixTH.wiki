### General

#### What is Theme Hospital?
[Theme Hospital](https://en.wikipedia.org/wiki/Theme_Hospital) is a business simulation game that was developed by [Bullfrog Productions](https://en.wikipedia.org/wiki/Bullfrog_Productions) and published by [Electronic Arts](https://en.wikipedia.org/wiki/Electronic_Arts). It was originally released for MS-DOS and Windows on March 28th 1997, and later ported to the PlayStation in 1998. It became a huge critical and commercial success, selling more than 4 million copies globally, and has since been re-released on [GOG](https://www.gog.com/en/game/theme_hospital), [Steam](https://store.steampowered.com/app/2229820/Theme_Hospital/), and [EA app](https://www.ea.com/en/games/theme/theme-hospital).

In Theme Hospital, the player must design and successfully manage a series of twelve privately-owned hospitals, making sure that they keep their reputation high, make a profit, and avoid killing too many patients. Patients will arrive with a variety of fictional and comical diseases, such as Bloaty Head (the patient's head inflates up like a balloon), Slack Tongue (the patient's tongue swells in length), and King Complex (the patient believes that they're [Elvis Presley](https://en.wikipedia.org/wiki/Elvis_Presley)), and they will need to be diagnosed and cured. The game is much-remembered for its sense of humour, challenging gameplay, and MIDI soundtrack, and people still play it to this very day!

#### What is CorsixTH?
CorsixTH is an open source reimplementation of Theme Hospital that anyone can contribute towards. As well as faithfully recreating the original game, CorsixTH adds native support for modern operating systems (including Windows, macOS, Linux and BSD), higher screen resolutions, several bugfixes and quality-of-life improvements, new features, and much more.

#### Why is the project called CorsixTH? 

The obvious name of OpenTH was already taken by an existing project. All of the initial code ([6def3b3, was r2 in SVN](https://github.com/CorsixTH/CorsixTH/commit/6def3b5ae32998eb21415010f52d57fcbef9edb0)) was written by someone going by the alias [Corsix](http://www.corsix.org), and so by shortening _Corsix's Theme Hospital_, the name _CorsixTH_ was obtained.

#### What operating systems are supported?

  * All modern versions of **Windows** (i.e. 11, 10, 8, 7, Vista) are fully supported and testing takes place on them regularly.
  * **Linux** is fully supported, with testing happening regularly on Ubuntu, Arch Linux, and Fedora.
  * **macOS** is supported from 10.15 (Catalina) to 14 (Sonoma).
  * **Android** has a port of CorsixTH available [here.](https://www.armedpineapple.co.uk/projects/corsixth-for-android/)
  * Other platforms are not supported at this time, but CorsixTH should work as long as a C++ 14 compiler, CMake, and SDL 2 are available.

#### Why is a copy of the original game required? 

Like [OpenTTD](http://en.wikipedia.org/wiki/OpenTTD) (up until 2010), we have taken the approach of loading the original game's data files. At some point in the future, there may be an effort to recreate all of the game's graphics and sounds from scratch, at which point the original will no longer be required. People are more likely to put in the effort required to recreate all the assets once there is a mature codebase which needs them. However, in order to create a mature codebase, some assets are required, and hence the original game assets are used.

#### How do I play the game in my own language?

If you want to play the game in a language not present in the original game, please read our [Localization](https://github.com/CorsixTH/CorsixTH/wiki/Localization) page.

#### Isn't it a waste of time to recreate something which works fine in DOSBox? 

The original game does work in DOSBox, but it retains all of the problems which the original had, including:
  * Resolution limited to 640x480
  * Sound is always temperamental
  * Lack of useful features such as [Handyman zoning](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#zones)
  * Lack of accessibility options such as subtitles
  * Limited set of levels
  * The beta 5 crash in the [French Version](http://fr.wikipedia.org/wiki/Theme_Hospital#Bug_de_la_version_fran.C3.A7aise)
  * Miscellaneous bugs and glitches

By creating an open source clone, we can fix the problems of the original, add new features, and natively support a wider range of hardware and operating systems.

#### Why are you sticking to 2D? Surely it would be better to recreate Theme Hospital in 3D? 

Firstly, moving from 2D to 3D would lose some of the charm of the original game. The commercial [Hospital Tycoon](http://en.wikipedia.org/wiki/Hospital_Tycoon) went down the 3D route and was not well received (although obviously, being in 3D was not the sole reason why it flopped).

Secondly, re-doing everything in 3D would require 3D assets. Until there is a full recreation of the original game's assets, we can only use the original game graphics, which are all in 2D.

If you would like to play a 3D management simulation that's similar to Theme Hospital, we recommend checking out the spiritual successor, [Two Point Hospital](https://www.twopointstudios.com/en/games/two-point-hospital).

#### Is multiplayer support planned? 

Since there was a multiplayer mode in the original game, CorsixTH eventually will feature a multiplayer mode. However, there are **lots** of other things which need to be implemented first.

#### I've found a bug/CorsixTH just crashed! How do I report it?

Please read through our [Issue Reporting](https://github.com/CorsixTH/CorsixTH/wiki/Issue-Reporting) guide before creating a bug report.

#### When will [insert feature here] be implemented?

The short answer is that it will be implemented when somebody decides to code it. If you are a programmer, then you can assist in implementing a specific feature by contributing code. Alternatively, you can contact the team via social media or [Discord](https://discord.gg/Mxeztvh) to show that there is a desire for a given feature, which _might_ encourage existing developers to consider it.

#### How can I help if I'm not a coder?

* Teach yourself the basics of [Lua](https://www.lua.org), an programming language that's easy to learn and suitable as a first experience in programming.
* [Report any bugs or crashes](https://github.com/CorsixTH/CorsixTH/wiki/Issue-Reporting) that you've encountered.
* Spread the word on social media whenever a new release is announced.
* Upload a Let's Play or stream yourself playing CorsixTH.
* Create art - see [Issues](https://github.com/CorsixTH/CorsixTH/issues) and [CorsixTH-Graphics](https://github.com/CorsixTH/CorsixTH-Graphics) project, or get in contact to see what's needed.
* Write documentation, such as by contributing towards this very wiki!
* [Join our Discord](https://discord.gg/Mxeztvh) and ask how you can help (or simply say hello and chat!)

### Configuration

#### Where do I find the folder with my saved games? 

The save game folder is located in the same directory as the configuration file by default. Information about that file can be found [here](https://github.com/CorsixTH/CorsixTH/wiki/Configuration-File).

#### Can I import my saves from Theme Hospital?

Unfortunately, CorsixTH is not compatible with Theme Hospital's save files. However, you can skip to any level from [[the original campaign|Campaign Guide]] by using [[cheats]] or enabling the debug menu in the [[configuration file]].

#### Where do I find the configuration or the gamelog file?

Information about the configuration file can be found [here](https://github.com/CorsixTH/CorsixTH/wiki/Configuration-File). You can find gamelog.txt at the same location as the config file.

#### How do I use CorsixTH with the macOS version of Theme Hospital from gog.com? 

1. Install the game from the .pkg by double clicking and following the steps onscreen.
2. Find the installed game in the ``/Applications`` folder, right click it and select "Show package contents".
3. Open ``/Contents`` then ``Resources``
4. Inside it find the folder ``/game``
5. Copy that folder to an easy to locate spot like your ``/Documents`` or ``/Desktop`` folders.
6. Select that folder (if necessary) when first opening CorsixTH
7. (optional) You can delete the installed Theme Hospital from ``/Applications`` folder.

### Gameplay

#### The game is in two languages at the same time

If the main menu is in German but a lot of other strings are in English, go to the DATA folder of your Theme Hospital installation and switch the two files "LANG-0.DAT" and "LANG-2.DAT"

## Technical problems 

### All Operating Systems
#### The game crashes on startup or after clicking start game

_The game worked just fine prior to CorsixTH 0.20, but now it crashes before I get a chance to play or I can't read the text!_

This is most often due to corrupt Theme Hospital data files. Please try copying them from your source once again, such as the game CD. Note that pirated versions from the Internet are known to crash CorsixTH, so please acquire Theme Hospital from a legal source (such as from [GOG.com](https://www.gog.com/en/game/theme_hospital) or [Steam](https://store.steampowered.com/app/2229820/Theme_Hospital/)). You can usually tell if you have the correct files by the size of the Theme Hospital folder: The correct size is over 150 MB, so if it is around 16 MB, it won't work.

There are other issues caused by using pirated versions, such as odd looking fonts. If you obtained your copy in this way, please do not ask us to try and fix any problems that you have with it or ask us for the missing files, as we will not help you. Theme Hospital is not abandonware as it is still being sold by the publisher (and it isn't that expensive either!)

### Windows 

#### The game won't start at all or hangs when playing

If you find that Windows is blocking you from opening CorsixTH, you can right-click on the .EXE, select Properties, click the Security tab, then and then unblock it.

It could also be that your firewall/antivirus software is mistaking CorsixTH for a virus and is blocking CorsixTH from running or causing it to freeze. AVG is an example of anti-virus software that has been known to do this. This is a false positive. Try temporarily disabling your firewall/antivirus software or set the CorsixTH executable as an exception. **CorsixTH is perfectly safe and will not damage your computer.**

#### MIDI Music is too loud and/or volume setting is ignored in-game

Microsoft has changed GeneralMidi Output considerably from Windows Vista and onwards. Depending on your hardware and drivers, changing the volume might not work (system-wide). You can try the freeware [VirtualMIDISynth](http://coolsoft.altervista.org/en/virtualmidisynth) to get around this problem. It has a mixer with a master volume controller that's usable from the systray every time a MIDI Song is played, not restricted to CorsixTH. The last volume setting will also be saved. If you have VirtualMIDISynth installed, you can profit even more by using one of the various free SoundFonts (also available on the same site), which will deliver a much better instrument quality for MIDI songs in general. 

#### Cannot run after compiling using Visual Studio 
If the game cannot start because it can't find a function entry point in some file, try switching to advanced mode in cmake and remove all references to "INCREMENTAL".

#### Cannot hire staff or/and no patients enter the hospital or the message ''There are no diseases on this level! Please add some to your level!'' is displayed.

First of all, you need to open the [HIRE STAFF](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-hire-staff-panel) menu to hire staff, not the [STAFF MANAGEMENT](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-staff-management) panel. Make sure you have built a Reception Desk and hired a Receptionist, as you will not receive any patients until you have a staffed reception.

Check to see if the [Build Timer](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-the-build-timer) is still running. It will terminate itself automatically after several months, but you can manually dismiss this when you are ready for patients to arrive. Patients will not start to arrive if the Build Timer is still running.

If this doesn't solve your issue, you might be using corrupt .SAM files (original level files from Theme Hospital). You can solve this issue by directly copying the HOSP folder from the Theme Hospital CD and making sure that CorsixTH uses these files.
 
#### CorsixTH skips the intro movie

If CorsixTH can't find the intro movie in the installation folder of Theme Hospital, it will skip playing it. To resolve this, copy the INTRO folder from the original Theme Hospital CD to the folder where you've installed Theme Hospital on your computer.

#### Some hotkeys don't work (any more)
It is likely that the settings of your keyboard are wrong or have been changed. Changing the settings of your keyboard to something like ''United States (international)'' or US English should resolve the problem. You can do this via the Taskbar in Windows (the little keyboard icon.) *This solution also works on macOS.*

### macOS
By default, most files from the internet are quarantined. To open CorsixTH, you may need to right click and choose Open (for the first time only) or un-quarantine the file from the command line app Terminal by typing `xattr -d -r com.apple.quarantine ~/Applications/CorsixTH/CorsixTH.app` (adjusting the path to where you have the app).

### Linux

#### The mouse is out of control (Ubuntu) 

Some games can have problems with the mouse pointer jumping around if using Ubuntu, SDL, and the X server.

To fix this error, use the following solution, open the xorg.conf file, find the "Module" section, and add the following line: `Option "omit xfree86-dga"`

This means the file will look something like this:

```
Section "Module"
SubSection "extmod"
Option "omit xfree86-dga"
EndSubSection
EndSection
```

#### No background music is playing
Ensure that timdity and timidity-freepats are installed. Audio may be turned off in the cmake flag WITH-AUDIO or the configuration file.