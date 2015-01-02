<a name="contents"></a>
### Page Contents
1. [Fork The CorsixTH Repository](#fork)
1. [Set Up Github Client](#setup_windows_github_client)
1. [Setting up VS Express 2013 to compile CorsixTH:](#vse_13_compile_setup)
 1. [Install Compile Software](#install_compile_sw)
 1. [Download Library Files](#download_library_files)
 1. [Configuring CMake](#vse_13_configure_cmake)
 1. [Compiling](#vse_13_compile_corsixth)
1. Setting up Eclipse (WIP)

***
<a name="fork"></a>
### Fork The CorsixTH Repository
To get your own copy of the CorsixTH repository to work with you must fork it by clicking on its fork button which can be found [here](https://github.com/CorsixTH/CorsixTH):
<br>
![fork button screenshot](https://www.mediafire.com/convkey/6982/hfyjdtbztusgxqm6g.jpg)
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
![clone + button](https://www.mediafire.com/convkey/ac0b/0tzxpa0mxo2aglw6g.jpg)
4. Finally use the displayed prompt's list of your forks to select your CosixTH fork and then click on the clone button to create a repository for it on your computer by cloning your fork's internet repository.
<br>
![clone button](https://www.mediafire.com/convkey/063a/iwvc1avx91d24fg6g.jpg)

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
3. Download: [msinttypes-r26.zip](https://code.google.com/p/msinttypes/downloads/detail?name=msinttypes-r26.zip)(or newer)
4. Download the Lua 5.1 development libraries: [lua-5.1.5_Win32_dll12_lib.zip](http://sourceforge.net/projects/luabinaries/files/5.1.5/Windows%20Libraries/Dynamic/lua-5.1.5_Win32_dll12_lib.zip/download)
4. Create a “Libraries” folder in your Github folder.
5. Extract the zips from step 1,2,3 and 4 into your Libraries folder.
6. Now delete those zips.
<br>
![Extracted library folders](https://www.mediafire.com/convkey/2345/z54l91z5u9xu9un6g.jpg)

<a name="vse_13_configure_cmake"></a>
#### Configuring CMake & generating a compile file for CorsixTH
_Copy = CTRL+C , Paste = CTRL+V_
```
1) C:/Users/[user]/Documents/Github/CorsixTH
2) C:/Users/[user]/Documents/Github/Libraries/SDL-devel-1.2.15-VC/SDL-1.2.15/include
3) C:/Users/[user]/Documents/Github/Libraries/SDL-devel-1.2.15-VC/SDL-1.2.15/lib/x86/SDL.lib
4) C:/Users/[user]/Documents/Github/Libraries/SDL_mixer-devel-1.2.12-VC/SDL_mixer-1.2.12/include
5) C:/Users/[user]/Documents/Github/Libraries/SDL_mixer-devel-1.2.12-VC/SDL_mixer-1.2.12/lib/x86/SDL_mixer.lib
6) C:/Users/[user]/Documents/Github/Libraries/lua-5.1.5_Win32_dll12_lib/include
7) C:/Users/[user]/Documents/Github/Libraries/lua-5.1.5_Win32_dll12_lib/lua5.1.lib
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
13. Copy & paste these paths:
 * LUA_INCLUDE_DIR = Path 6
 * LUA_LIBRARY = Path 7
14. Then click configure again: the configuring process should succeed now.
15. Finally click “Generate” and then close CMake.
<p> You will only need to use Cmake before compiling CorsixTH.exe again when you want to change the compile settings which will be used. </p>

<a name="vse_13_compile_corsixth"></a>
#### Compiling a CorsixTH.exe with VS Express 2013
1. Open a git command shell for CorsixTH:
<br>
![Opening git command shell](https://www.mediafire.com/convkey/c107/g1ov5dqh2gcc52p6g.jpg)
1. Enter the following command to make Git ignore "CorsixTH/CorsixTH.rc":
<br>`git update-index --assume-unchanged CorsixTH/CorsixTH.rc`
1. Now change CorsixTH/CorsixTH.rc by deleting everything below: <br>`#include "resource.h"`
1. Start Visual Studio Express.
1. Click “Open Project...”:
<br>
![Open Project](https://www.mediafire.com/convkey/0d8a/wmgb7sdhfg6d8g36g.jpg)
1. In the “Open Project” file browser double click on CorsixTH.sln.
</p> If you can't see file extensions then you can identify this file from its different Visual Studio icon or you can type its filename into the filename box and then press enter. </p>
<br>
![CorsixTH.sln](https://www.mediafire.com/convkey/8455/qonuh1hc1w2d5656g.jpg)
1. Now select the CorisxTH solution in the solution explorer and then click on “Configuration Manager” in the build menu.
<br>
!["Configuration Manager"](https://www.mediafire.com/convkey/d136/j0pd9p5sh91odig6g.jpg)
1. Use the “Active debug solution” drop down box to select the “Release” option.
1. Compile a CorsixTH executable by clicking on the “Build Solution” option shown above or by pressing F7.
1. Find the files shown below in your Libraries folder and then copy them into the Release folder:
![Files to copy into Release folder](https://www.mediafire.com/convkey/e7da/wibag16a4l24gd06g.jpg)