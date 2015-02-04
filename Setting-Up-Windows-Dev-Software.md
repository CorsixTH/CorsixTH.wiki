<a name="contents"></a>
### Page Contents
1. [Fork The CorsixTH Repository](#fork)
1. [Set Up Github Client](#setup_windows_github_client)
1. [Setting up VS 2013 Community Edition to compile CorsixTH:](#vse_13_compile_setup)
 1. [Install Compile Software](#install_compile_sw)
 1. [Download Library Files](#download_library_files)
 1. [Configuring CMake](#vse_13_configure_cmake)
 1. [Getting additional libraries](#vse_13_get_luafilesystem_and_lpeg)
 1. [Compiling](#vse_13_compile_corsixth)
1. [Setting up Eclipse (Separate Page)](https://github.com/CorsixTH/CorsixTH/wiki/Setting-Up-Eclipse-For-CorsixTH-Programming-(Any-OS))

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
### Setting up VS 2013 Community Edition to compile CorsixTH
**NOTE: Visual Studio 2013 Community Edition only supports: Windows 7 SP1, Windows 8, Windows 8.1 and some Windows Server operating systems.**
<br>More instructions about compiling CorsixTH, including Linux instructions can be found [here](https://github.com/CorsixTH/CorsixTH/wiki/How-To-Compile).
#### Download and install required software <a name="install_compile_sw"></a>
1. Download and install [Visual Studio 2013 Community Edition](http://www.visualstudio.com/en-us/news/vs2013-community-vs.aspx).
2. Download and use CMake's [Win32 Installer](http://www.cmake.org/download/).
3. Download and install Luarocks, where you will later on get luafilesystem and lpeg: http://luarocks.org/en/Download.
3. If you need font support beyond the original game for translations you will need: [FreeType2](http://freetype.sourceforge.net/download.html)

<a name="download_library_files"></a>
#### Download required library files
Visual Studio 2012 & earlier versions require the [msinttypes](https://code.google.com/p/msinttypes/downloads/detail?name=msinttypes-r26.zip) compatibility library to compile CorsixTH.

Create a “Libraries” folder in your Github folder and then extract the following libraries into it:

1. Download the SDL 2 development libraries zip & extract its contained folder: [Download SDL2-devel-2.0.3-VC.zip](https://www.libsdl.org/download-2.0.php)(or newer)
1. Download the SDL 2 mixer development libraries zip & extract its contained folder: [Download SDL2_mixer-devel-2.0.0-VC.zip](http://www.libsdl.org/projects/SDL_mixer)(or newer)
1. Download the Lua 5.1 development libraries zip & extract its contents into a folder called "lua-5.1.5-Win32": [Download  lua-5.1.5_Win32_dll12_lib.zip](http://sourceforge.net/projects/luabinaries/files/5.1.5/Windows%20Libraries/Dynamic/lua-5.1.5_Win32_dll12_lib.zip/download)(or newer)
![Screenshot of libraries directory containing CorsixTH library folders](https://www.mediafire.com/convkey/386d/t964bqwxs64ak4l6g.jpg)

<a name="vse_13_configure_cmake"></a>
#### Configuring CMake & generating a compile file for CorsixTH
_Copy = CTRL+C , Paste = CTRL+V_
```
1) C:/Users/[user]/Documents/Github/CorsixTH
2) C:/Users/[user]/Documents/Github/Libraries/SDL2-2.0.3/include
3) C:/Users/[user]/Documents/Github/Libraries/SDL2-2.0.3/lib/x86/SDL2.lib
4) C:/Users/[user]/Documents/Github/Libraries/SDL2_mixer-2.0.0/include
5) C:/Users/[user]/Documents/Github/Libraries/SDL2_mixer-2.0.0/lib/x86/SDL2_mixer.lib
6) C:/Users/[user]/Documents/Github/Libraries/lua-5.1.5-Win32/include
7) C:/Users/[user]/Documents/Github/Libraries/lua-5.1.5-Win32/lua5.1.lib
```
To reset CMake's configuration for compiling CorsixTH use: "File>Delete Cache".

1. Select the paths above then copy & paste them into Notepad. These paths will be referred to below as: path 1, path 2 etc.
1. Replace the instances of [user] using the “Replace” tool (CTRL+H).
1. Make sure the paths to your "Libraries" folder are correct.
1. Start CMake.
1. Copy and paste path 1 for:
 * “Where is the source code”
 * "Where to build the binaries"
1. For "Where to build the binaries" append `\build` to the path.
1. Click on the configure button.
1. “Specifying the generator for this project” = “Visual Studio 12 2013”
1. When you've clicked finish there will be an Error message, click OK.
1. Copy & paste these paths:
 * SDL_INCLUDE_ DIR = Path 2
 * SDL_LIBRARY_TEMP = Path 3
1. Disable: 
 * WITH_LUAJIT
 * WITH_MOVIES
 * WITH_FREETYPE_2 (If you don't need it).
1. Now click configure again.
1. Copy & paste these paths:
 * SDL_MIXER_INCLUDE_DIR = Path 4
 * SDL_MIXER_LIBRARY = Path 5
 * LUA_INCLUDE_DIR = Path 6
 * LUA_LIBRARY = Path 7
1. Then click configure again: the configuring process should succeed now.
1. Finally click “Generate” and then close CMake.
<p> You will only need to use Cmake before compiling CorsixTH.exe again when you want to change the compile settings which will be used. </p>

<a name="vse_13_get_luafilesystem_and_lpeg"></a>
#### Getting luafilesystem and lpeg
CorsixTH requires two small Lua help libraries called luafilesystem and lpeg. They are most easily fetched using Luarocks, as installed earlier in this tutorial. In order to be able to download and compile you need to open a Visual Studio Command prompt. There are many command prompt available through Visual Studio, but one called "Developer Command Prompt for VS2013" or "VS2012 x86 Native Tools Command Prompt" should be available in your start menu at this point. Open one of them and run
1. luarocks install lpeg
2. luarocks install luafilesystem
If you get a "luarocks is not recognized as an internal or external command operable program or batch file." error you need to add the luarocks path to your environment variables first. On Windows 7 or 8, write "environment" in your start menu. You will get an option called "Edit the system environment variables". Choose "Environment Variables..." at the lower right corner and edit the system variable "Path". Add ";<luarocks_path>" to the end of the string, where <luarocks_path> is something like "C:\Program Files (x86)\LuaRocks\2.2". Now restart the command prompt and try the commands once more.

<a name="vse_13_compile_corsixth"></a>
#### Compiling a CorsixTH.exe with VS 2013 Community Edition
[How to make Windows 7 & 8 show file extensions.](http://www.pcadvisor.co.uk/how-to/software/3341794/how-show-or-hide-file-extensions/)

1. Start Visual Studio 2013 Community Edition.
1. Click on: “Open Project”
1. In the “Open Project” file browser double click on: .../Github/CorsixTH/build/CorsixTH/CorsixTH.sln
1. Compile a CorsixTH executable by selecting the CorsixTH solution and then clicking on the “Build Solution” option in the "Build" menu:
!["Configuration Manager"](https://www.mediafire.com/convkey/d136/j0pd9p5sh91odig6g.jpg)
The warnings don't matter and are to be expected.
1. Copy the following files into: .../Github/CorsixTH/build/CorsixTH/Debug:
 * .../Github/Libraries/SDL2_mixer-2.0.0/lib/x86/SDL2_mixer.dll
 * .../Github/Libraries/SDL2-2.0.3/lib/x86/SDL2.dll
 * .../Github/Libraries/lua-5.1.5-Win32/lua5.1.dll
 * .../Github/Libraries/lua-5.1.5-Win32/lua51.dll
 * C:/Program Files (x86)/LuaRocks/systree/lib/lua/5.1/lfs.dll
 * C:/Program Files (x86)/LuaRocks/systree/lib/lua/5.1/lpeg.dll

<a name="contents"></a>
### Page Contents
1. [Fork The CorsixTH Repository](#fork)
1. [Set Up Github Client](#setup_windows_github_client)
1. [Setting up VS 2013 Community Edition to compile CorsixTH:](#vse_13_compile_setup)
 1. [Install Compile Software](#install_compile_sw)
 1. [Download Library Files](#download_library_files)
 1. [Configuring CMake](#vse_13_configure_cmake)
 1. [Compiling](#vse_13_compile_corsixth)
1. [Setting up Eclipse](#setting_up_eclipse)
 1. Installing Eclipse (WIP)
 1. [Import A Pre-Configured CorsixTH Eclipse Project](#import_eclipse_project)
 1. [Install The Lua & C++ Plugins](#install_eclipse_plugins)
 1. [Setup A Lua Debugger Configuration](#setup_lua_debugger_config)
 1. [Setup debugger.lua](#setup_debugger_lua)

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
### Setting up VS 2013 Community Edition to compile CorsixTH
**NOTE: Visual Studio 2013 Community Edition only supports: Windows 7 SP1, Windows 8, Windows 8.1 and some Windows Server operating systems.**
<br>More instructions about compiling CorsixTH, including Linux instructions can be found [here](https://github.com/CorsixTH/CorsixTH/wiki/How-To-Compile).
#### Download and install required software <a name="install_compile_sw"></a>
1. Download and install [Visual Studio 2013 Community Edition](http://www.visualstudio.com/en-us/news/vs2013-community-vs.aspx).
2. Download and use CMake's [Win32 Installer](http://www.cmake.org/download/).
3. If you will require font support beyond the original game for translations you will need: [FreeType2](http://freetype.sourceforge.net/download.html)

<a name="download_library_files"></a>
#### Download required library files
Visual Studio 2012 & earlier versions require the [msinttypes](https://code.google.com/p/msinttypes/downloads/detail?name=msinttypes-r26.zip) compatibility library to compile CorsixTH.

Create a “Libraries” folder in your Github folder and then extract the following libraries into it:

1. Download the SDL 2 development libraries zip & extract its contained folder: [Download SDL2-devel-2.0.3-VC.zip](https://www.libsdl.org/download-2.0.php)(or newer)
1. Download the SDL 2 mixer development libraries zip & extract its contained folder: [Download SDL2_mixer-devel-2.0.0-VC.zip](http://www.libsdl.org/projects/SDL_mixer)(or newer)
1. Download the Lua 5.1 development libraries zip & extract its contents into a folder called "lua-5.1.5-Win32": [Download  lua-5.1.5_Win32_dll12_lib.zip](http://sourceforge.net/projects/luabinaries/files/5.1.5/Windows%20Libraries/Dynamic/lua-5.1.5_Win32_dll12_lib.zip/download)(or newer)
![Screenshot of libraries directory containing CorsixTH library folders](https://www.mediafire.com/convkey/386d/t964bqwxs64ak4l6g.jpg)

<a name="vse_13_configure_cmake"></a>
#### Configuring CMake & generating a compile file for CorsixTH
_Copy = CTRL+C , Paste = CTRL+V_
```
1) C:/Users/[user]/Documents/Github/CorsixTH
2) C:/Users/[user]/Documents/Github/Libraries/SDL2-2.0.3/include
3) C:/Users/[user]/Documents/Github/Libraries/SDL2-2.0.3/lib/x86/SDL2.lib
4) C:/Users/[user]/Documents/Github/Libraries/SDL2_mixer-2.0.0/include
5) C:/Users/[user]/Documents/Github/Libraries/SDL2_mixer-2.0.0/lib/x86/SDL2_mixer.lib
6) C:/Users/[user]/Documents/Github/Libraries/lua-5.1.5-Win32/include
7) C:/Users/[user]/Documents/Github/Libraries/lua-5.1.5-Win32/lua5.1.lib
```
To reset CMake's configuration for compiling CorsixTH use: "File>Delete Cache".

1. Select the paths above then copy & paste them into Notepad. These paths will be referred to below as: path 1, path 2 etc.
1. Replace the instances of [user] using the “Replace” tool (CTRL+H).
1. Make sure the paths to your "Libraries" folder are correct.
1. Start CMake.
1. Copy and paste path 1 for:
 * “Where is the source code”
 * "Where to build the binaries"
1. For "Where to build the binaries" append `\build` to the path.
1. Click on the configure button.
1. “Specifying the generator for this project” = “Visual Studio 12 2013”
1. When you've clicked finish there will be an Error message, click OK.
1. Copy & paste these paths:
 * SDL_INCLUDE_ DIR = Path 2
 * SDL_LIBRARY_TEMP = Path 3
1. Disable: 
 * WITH_LUAJIT
 * WITH_MOVIES
 * WITH_FREETYPE_2 (If you don't need it).
1. Now click configure again.
1. Copy & paste these paths:
 * SDL_MIXER_INCLUDE_DIR = Path 4
 * SDL_MIXER_LIBRARY = Path 5
 * LUA_INCLUDE_DIR = Path 6
 * LUA_LIBRARY = Path 7
1. Then click configure again: the configuring process should succeed now.
1. Finally click “Generate” and then close CMake.
<p> You will only need to use Cmake before compiling CorsixTH.exe again when you want to change the compile settings which will be used. </p>

<a name="vse_13_compile_corsixth"></a>
#### Compiling a CorsixTH.exe with VS 2013 Community Edition
[How to make Windows 7 & 8 show file extensions.](http://www.pcadvisor.co.uk/how-to/software/3341794/how-show-or-hide-file-extensions/)

1. Start Visual Studio 2013 Community Edition.
1. Click on: “Open Project”
1. In the “Open Project” file browser double click on: .../Github/CorsixTH/build/CorsixTH/CorsixTH.sln
1. Compile a CorsixTH executable by selecting the CorsixTH solution and then clicking on the “Build Solution” option in the "Build" menu:
!["Configuration Manager"](https://www.mediafire.com/convkey/d136/j0pd9p5sh91odig6g.jpg)
The warnings don't matter and are to be expected.
1. Copy the following files into: .../Github/CorsixTH/build/CorsixTH/Debug:
 * .../Github/Libraries/SDL2_mixer-2.0.0/lib/x86/SDL2_mixer.dll
 * .../Github/Libraries/SDL2-2.0.3/lib/x86/SDL2.dll
 * .../Github/Libraries/lua-5.1.5-Win32/lua5.1.dll
 * .../Github/Libraries/lua-5.1.5-Win32/lua51.dll

[Setting Up Eclipse](https://github.com/CorsixTH/CorsixTH/wiki/Setting-Up-Eclipse-For-CorsixTH-Programming-(Any-OS))