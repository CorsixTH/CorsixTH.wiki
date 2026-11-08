### The short version

1. Download the appropriate installer or package from the [Releases page](https://github.com/CorsixTH/CorsixTH/releases).

2. Run the installer/package and follow the instructions, or move it to your preferred location.

3. Either insert your Theme Hospital CD, or download Theme Hospital from [GOG](https://www.gog.com/en/game/theme_hospital) or [Steam](https://store.steampowered.com/app/2229820/Theme_Hospital/).

4. If you're using a CD, you may optionally copy the HOSP directory to a safe place on your hard drive so that you don't have to put the CD in your computer to play CorsixTH.

5. Run the CorsixTH executable. The first time you start the game, it may ask for the location of your Theme Hospital data files. Select the HOSP directory and you're done! :-)

6. Have fun!

### The long version

If you're having trouble with the steps above, here's the more detailed version.

#### 1. Operating Systems

Before you begin, it is worth checking that your operating system is supported:
  * **Windows** - Supported. Please note that for Windows 8 and later, you can only run CorsixTH in Desktop mode. There is currently no Modern-UI version. (A [more detailed, Windows-specific version of this page](https://web.archive.org/web/20150210142241/http://edwardh.se/2010/03/26/installing-corsixth-and-theme-hospital/) with lots of pictures might be of interest, but bear in mind that this was written several years ago.)
  * **Linux** - Supported.
  * **macOS** - Supported.
  * **Android** - [Third party project, including Chromebook support.](https://www.armedpineapple.co.uk/projects/corsixth-for-android/)
  * **Others** - As long as you've got a C/C++ compiler and the SDL library available, then it should work.

#### 2. Prerequisite Data

Currently, game assets (such as graphics, sounds, levels, and movies) are loaded from the original game files. Therefore, **you will require either an original CD or digital copy of Theme Hospital** in order to play CorsixTH. If you've got a physical copy of Theme Hospital lying around, then great! Copy the `HOSP` folder (which should contain subdirectories called `Data`, `QData`, `Levels`, etc.) from the root of the CD and save it somewhere on your hard drive. Otherwise, point CorsixTH to either a Theme Hospital installation or the CD itself (the HOSP folder).

If you don't have Theme Hospital on CD, you can either buy a second-hand physical copy (such as from [eBay](https://www.ebay.com/sch/i.html?_nkw=theme%20hospital%20pc), [CeX](https://uk.webuy.com/product-detail/?id=5030930010591), or your local charity shop), buy it digitally from either [GOG](https://www.gog.com/en/game/theme_hospital) or [Steam](https://store.steampowered.com/app/2229820/Theme_Hospital/), or download [the demo](https://th.corsix.org/Demo.zip). If you buy the original game from GOG (DRM-free!) and install it on Windows using default settings, you will want to point CorsixTH to `C:\Program Files\GOG.com\Theme Hospital` on first startup.

If you are unable to acquire the full game data files, you can download and use [the demo version](https://th.corsix.org/Demo.zip) instead. Please note that the demo only has one level and lacks most management screens.

Linux users can extract the files from the installer with a third-party tool such as `innoextract`:
```bash
sudo apt-get install innoextract
innoextract setup_theme_hospital_2.0.0.5.exe
```

Then use the `app` folder which was extracted as the root of your data files in CorsixTH.

An alternative approach is to use Wine to run the GOG installer, then point CorsixTH to `~/.wine/drive_c/Program Files/GOG.com/Theme Hospital` (or wherever the game was installed).

#### 3. Downloading and Compiling 

There are four ways to obtain a copy of CorsixTH:
  1.  A **ready-to-use executable** (compiled binary) or **installer** for the latest stable release can be downloaded from the [release page](https://github.com/CorsixTH/CorsixTH/releases). Linux users may be able to use a package manager to get a stable copy of CorsixTH on Debian and Fedora based distributions. You can see what release is available [here](https://repology.org/project/corsixth/versions) and, if supported, you may be able to install using:
 * **Debian-based**: `sudo apt install corsix-th` or `sudo apt install corsixth` (distro dependent)  
 * **Fedora**: `sudo dnf install corsix-th`  
 * A **Flatpak** is also available on [Flathub](https://flathub.org/apps/details/com.corsixth.corsixth). It contains all the needed dependencies (except the original game assets) and runs in a sandboxed environment.

  2. A development build from the master branch (Windows only). Go to the [Actions](https://github.com/CorsixTH/CorsixTH/actions) page, open a recent Windows workflow run and download the artifact. [Shortcut](https://nightly.link/CorsixTH/CorsixTH/workflows/Windows/master/CorsixTH).

  3. The **source code** of the latest stable release can be downloaded as a tarball from the [release page](https://github.com/CorsixTH/CorsixTH/releases). 
<!-- This is out of date since 2015 --  * Windows only: A ready-to-use executable of the latest development version can be downloaded from the youngest (last) in [this folder](https://www.armedpineapple.co.uk/cth/builds/) **Beware** that this version could be unstable at times. Not currently up to date  -->
  4. The latest development source code can be downloaded from the [project home page](https://github.com/CorsixTH/CorsixTH/archive/master.zip) or checked out with the Git client.

If you've gone with option 3 or 4, then you will now need to compile CorsixTH. See [[How To Compile]] for more information.

#### 4. Runtime Configuration 

_Note: If using the Windows installer, this step is done at install time._

The next step is to decide where to keep your saved games and other configuration files. The default location is the current user's `AppData` folder for Windows, and `XDG_CONFIG_HOME` or equivalent for Linux and macOS. If you want to put these files somewhere else, then create a file in the CorsixTH root directory called `config.path.txt` and make sure it contains a single row specifying where to put these files instead (e.g. `~/.config/CorsixTH` where ~ is your home directory)

Detailed information about the Configuration File can be found [[here|Configuration File]].

#### 5. Go Play! 

By this point, you should be ready to play CorsixTH.

When you run the CorsixTH executable for the first time, you may be prompted for the original Theme Hospital install location. Find where the original installation of Theme Hospital is stored on your PC. Depending on which version of the game that you have (e.g. CD, GOG, EA App/Origin), the specific folder may be slightly different. CorsixTH will highlight the correct folder in green when you mouse-over the folder. It may be the main Theme Hospital folder, or it might be a folder such as `/Data/Game/`. Select this folder and click OK. The game should now launch.

Other settings such as resolution can be changed in-game or edited directly in the `config.txt` file, located as specified in Step 4.

If things don't go smoothly, then consult the [[FAQ|Frequently Asked Questions]] wiki page and the [list of common errors](https://github.com/CorsixTH/CorsixTH/wiki/How-To-Compile#Common_errors), or ask on the chat channels found on the homepage.

### How to install on a Mac from GoG
1. Buy [Theme Hospital on GoG](https://www.gog.com/game/theme_hospital).
2. Download the **Mac** version as a back up on your Mac. You should now have the file `theme_hospital_enUS_1_0_3_33062.pkg`. (Please note that the exactl number may have changed.)
3. Install the game from the .pkg by double clicking and following the steps onscreen.
4. Find the installed game in the ``/Applications`` folder, right click it and select "Show package contents".
5. Open ``/Contents`` then ``Resources``
6. Inside it find the folder ``/game``
7. Copy that folder to an easy to locate spot like your ``/Documents`` or ``/Desktop`` folder.
8. (Optional) You can delete the installed Theme Hospital from ``/Applications`` folder.
9. Download the latest CorsixTH release
10. Run the `CorsixTH.app`
11. Select the `game` folder (if necessary). It should be highlighted in green.


#### What next?

After trying CorsixTH, you may be interested in sticking around to help the project. If you'd like to get involved, then there are a number of ways to do so:
  * **Bug reports** - If you've noticed something weird or your game crashes, please report it using the [issue tracker](https://github.com/CorsixTH/CorsixTH/issues?state=open).
  * **Testing the latest code** - From time to time, when developers try to fix something, they end up breaking something else. Hence, it is useful if people regularly build from GitHub and report things as they break.
  * **Contributing documentation** - If you're good at writing and think that these wiki pages could do with some improvements, then please edit the wiki pages.
  * **Translations** - If you'd like to see the game use your preferred language, or if the existing translation contains mistakes or omissions in the existing translation, you can help improve the [[Localization]].
  * **Contributing code** - If you'd like to contribute code, then pull requests are always welcomed with open arms. You may want to [join our Discord](https://discord.gg/Mxeztvh) for ideas on what to work on, and to get assistance with coding. To contribute code, please submit it as a pull request here on GitHub.