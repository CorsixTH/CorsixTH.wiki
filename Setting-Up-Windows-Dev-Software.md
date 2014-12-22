<a name="contents"></a>
### Page Contents
1. [Fork The CorsixTH Repository](#fork)
1. [Set Up Github Client](#setup_windows_github_client)
1. [Setting up VS Express 2013 to compile CorsixTH:](#vse_13_compile_setup)
 1. [Install Compile Software](#install_compile_sw)
 1. [Download Library Files](#download_library_files)
 1. [Configuring CMake](#vse_13_configure_cmake)
 1. [Compiling](#vse_13_compile_corsixth)
1. [Setting up Eclipse (WIP)](#setting_up_eclipse)
 1. [Make Git Ignore The Eclipse CorsixTH Project](#setting_up_eclipse-setup_ignore)
 1. [Download The Eclipse CorsixTH Project](#setting_up_eclipse-download_project)
 1. [Install Eclipse](#setting_up_eclipse-install_eclipse)
 1. [Import The Eclipse CorsixTH Project](#setting_up_eclipse-import_project)
 1. [Install Perspectives](#setting_up_eclipse-install_perspectives)
 1. Setting Up Eclipse's Lua Debugger

***
<a name="fork"></a>
### Fork The CorsixTH Repository
To get your own copy of the CorsixTH repository to work with you must fork it by clicking on its fork button which can be found [here](https://github.com/CorsixTH/CorsixTH):
<br>
<img align=left src="https://www.mediafire.com/convkey/6982/hfyjdtbztusgxqm6g.jpg">
<br><br><br><br><br><br>
<p> Why “fork”? because a forked repository will be related to:</p>
1. The repository it originated from.
2. Its internet repository for your Github account.
3. The offline repositories you will make for it on your computers.

<a name="setup_windows_github_client"></a>
### Setting up the Windows Github Client
1. Download the Windows Github client from: https://windows.github.com/
2. Install it on the desktop it will be used on and then login to it when it starts.
3. When you've completed the startup setup steps click on the + button in this program's window and then click clone:
<br>
<img align=left src="https://www.mediafire.com/convkey/ac0b/0tzxpa0mxo2aglw6g.jpg">
<br><br><br><br><br><br><br><br><br>
4. Finally use the displayed prompt's list of your forks to select your CosixTH fork and then click on the clone button to create a repository for it on your computer by cloning your fork's internet repository.
<br>
<img align=left src="https://www.mediafire.com/convkey/063a/iwvc1avx91d24fg6g.jpg">
<br><br><br><br><br><br><br><br><br><b><br><br><br><br><br>

<a name="vse_13_compile_setup"></a>
### Setting up VS Express 2013 to compile CorsixTH
**NOTE: Visual Studio Express 2013 only supports: Windows 7 SP1, Windows 8, Windows 8.1 and some Windows Server operating systems. Also the Express versions don't support compiling 64 bit executables.**
<br>More instructions about compiling CorsixTH, including Linux instructions can be found [here](https://github.com/CorsixTH/CorsixTH/wiki/How-To-Compile).
#### Download and install required software <a name="install_compile_sw"></a>
1. Download and install [Visual Studio Express 2013](http://www.visualstudio.com/downloads/download-visual-studio-vs#d-express-windows-desktop).
2. Download and use CMake's [Win32 Installer](http://www.cmake.org/download/).
3. Download and use the ["Lua For Windows" installer](https://code.google.com/p/luaforwindows/downloads/list).
4. If you will require font support beyond the original game for translations you will need: [FreeType2](http://freetype.sourceforge.net/download.html)

<a name="download_library_files"></a>
#### Download required library files
1. Download the development libraries for SDL: [SDL-devel-1.2.15-VC](https://www.libsdl.org/download-1.2.php)(or newer)
2. Download: [SDL_mixer-devel-1.2.12-VC](http://www.libsdl.org/projects/SDL_mixer/release-1.2.html)(or newer)
3. Create a “Libraries” folder in your Github folder.
4. Extract the zips from step 1 and 2 into your Libraries folder.
5. Now delete these zips.
<br>
<img align=left src="https://www.mediafire.com/convkey/2345/z54l91z5u9xu9un6g.jpg">
<br><br><br><br><br>

<a name="vse_13_configure_cmake"></a>
#### Configuring CMake & generating a compile file for CorsixTH
_Copy = CTRL+C , Paste = CTRL+V_
```
1) C:/Users/[user]/Documents/Github/CorsixTH
2) C:/Users/[user]/Documents/Github/Libraries/SDL-devel-1.2.15-VC/SDL-1.2.15/include
3) C:/Users/[user]/Documents/Github/Libraries/SDL-devel-1.2.15-VC/SDL-1.2.15/lib/x86/SDL.lib
4) C:/Users/[user]/Documents/Github/Libraries/SDL_mixer-devel-1.2.12-VC/SDL_mixer-1.2.12/include
5) C:/Users/[user]/Documents/Github/Libraries/SDL_mixer-devel-1.2.12-VC/SDL_mixer-1.2.12/lib/x86/SDL_mixer.lib
```
To reset CMake's configuration for compiling CorsixTH use: "File>Delete Cache".

1. Select the paths above then copy & paste them into Notepad.
2. Replace the instances of [user] using the “Replace” tool (CTRL+H).
3. Make sure the paths to your "Libraries" folder are correct.
4. Start CMake.
5. Copy and paste path 1 for:
 * “Where is the source code”
 * "Where to build the binaries"
6. Click on the configure button.
7. “Specifying the generator for this project” = “Visual Studio 12 2013”
8. When you've clicked finish there will be an Error message, click OK.
9. Copy & paste these paths:
 * SDL_INCLUDE_ DIR = Path 2
 * SDL_LIBRARY_TEMP = Path 3
10. Disable: 
 * WITH_LUAJIT
 * WITH_MOVIES
 * WITH_FREETYPE_2 (If you don't need it).
11. Now click configure again.
12. Copy & paste these paths:
 * SDL_MIXER_INCLUDE_DIR = Path 4
 * SDL_MIXER_LIBRARY = Path 5
13. Then click configure again: the configuring process should succeed now.
14. Finally click “Generate” and then close CMake.
<p> You will only need to use Cmake before compiling CorsixTH.exe again when you want to change the compile settings which will be used. </p>

<a name="vse_13_compile_corsixth"></a>
#### Compiling a CorsixTH.exe with VS Express 2013
1. Open a git command shell for CorsixTH:
<br>
<img align=left src="https://www.mediafire.com/convkey/c107/g1ov5dqh2gcc52p6g.jpg">
<br><br><br><br><br><br><br><br><br><br><br>
1. Enter the following command to make Git ignore "CorsixTH/CorsixTH.rc":
<br>`git update-index --assume-unchanged CorsixTH/CorsixTH.rc`
1. Now change CorsixTH/CorsixTH.rc by deleting everything below: <br>`#include "resource.h"`
1. Start Visual Studio Express.
1. Click “Open Project...”:
<br>
<img align=left src="https://www.mediafire.com/convkey/0d8a/wmgb7sdhfg6d8g36g.jpg">
<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>
1. In the “Open Project” file browser double click on CorsixTH.sln.
</p> If you can't see file extensions then you can identify this file from its different Visual Studio icon or you can type its filename into the filename box and then press enter. </p>
<br>
<img align=left src="https://www.mediafire.com/convkey/8455/qonuh1hc1w2d5656g.jpg">
<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>
1. Now select the CorisxTH solution in the solution explorer and then click on “Configuration Manager” in the build menu.
<br>
<img align=left src="https://www.mediafire.com/convkey/d136/j0pd9p5sh91odig6g.jpg">
<br><br><br><br><br><br><br><br><br><br><br><br>
1. Use the “Active debug solution” drop down box to select the “Release” option.
1. Compile a CorsixTH executable by clicking on the “Build Solution” option shown above or by pressing F7.
1. Find the files shown below in your Libraries folder and then copy them into the Release folder:
<img align=left src="https://www.mediafire.com/convkey/e7da/wibag16a4l24gd06g.jpg">
<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>

<a name="setting_up_eclipse"></a>
###Setting up Eclipse
<a name="setting_up_eclipse-setup_ignore"></a>
####Make Git Ignore The Eclipse CorsixTH Project
**This setup section's steps won't be required after the Eclipse directory has been added to the trunk.**

1. Edit the following text file (.git is a hidden folder):
<br>`.../Github/CorsixTH/.git/info/exclude`
2. Add this to a new line: Eclipse

<a name="setting_up_eclipse-download_project"></a>
####Download The Eclipse CorsixTH Project
**This setup section's steps won't be required after the Eclipse directory has been added to the trunk.**

1. Open a Git command shell for your local repository:
<br>![screenshot](https://www.mediafire.com/convkey/c107/g1ov5dqh2gcc52p6g.jpg)<br>
1. Your active branch will be named in square brackets if its not the master branch then make this your active branch with the command: `git checkout master`
1. Download the Eclipse folder: `git pull https://github.com/J-Shep/CorsixTH issue_342`

<a name="setting_up_eclipse-install_eclipse"></a>
####Install Eclipse
1. Eclipse is a Java program so to run it you will need to install the Java Runtime Environment: [JRE Download page](http://www.oracle.com/technetwork/java/javase/downloads/java-se-jre-7-download-432155.html)
1. To install Eclipse you simply have to download it and then extract its directory: ["Eclipse IDE for Java Developers"](it to be located: https://eclipse.org/)
1. Start Eclipse and choose where your default workspace directory will be.
1. When Eclipse has loaded you will be presented with a welcome message in a text editor view tab, close this.

<a name="setting_up_eclipse-import_project"></a>
####Import The Eclipse CorsixTH Project
1. Right click in the "Project Explorer" view and then click import:<br>
![screenshot](https://www.mediafire.com/convkey/71b5/7reatobobazs3u26g.jpg)
1. Now expand the "general" category, then select "existing projects into workspace" and then click next.
1. Tell Eclipse where the root directory is for the CorsixTH project: <br>.../Github/CorsixTH/Eclipse/Luna/CorsixTH
1. Finally click finish.

<a name="setting_up_eclipse-install_perspectives"></a>
####Install Perspectives
<a name="setting_up_eclipse-install_perspectives-lua"></a>
#####The Lua Perspective
1. Open the help menu and then click on: "Install New Software"
1. Now copy (CTRL + C) and paste (CTRL + V) the path below into the "Work With:" text box, then press return:
<br> http://download.eclipse.org/koneki/releases/stable
1. When its listed expand "Lua Development Tools - Koneki".
1. Tick "Lua Development Tools"
1. Finally click next and then install this perspective.
1. Don't restart Eclipse yet.

<a name="setting_up_eclipse-install_perspectives-source"></a>
#####The Source Code Perspective
1. Open the "Install New Software" Window again.
1. Now copy (CTRL + C) and paste (CTRL + V) the path below into the "Work With:" text box, then press return:
<br> http://download.eclipse.org/releases/luna
1. Expand "Programming Languages" and then tick: "C/C++ Development Tools"
1. Finally click next and then install this perspective.

<a name="setting_up_eclipse-install_perspectives-open"></a>
#####Open These Perspectives
1. Now restart Eclipse.
1. Click on the "Open Perspective" button and then open the Lua perspective:
![screenshot](https://www.mediafire.com/convkey/d344/r33lp8o1i2m8tw26g.jpg)
1. Now open the "C/C++" perspective.