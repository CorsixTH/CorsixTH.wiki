_Note: This page outlines how to compile the very latest version of CorsixTH._

#### Prerequisite Applications

In order to compile CorsixTH, the following applications need to be installed:

Application | Status | Windows Example | Linux Example | OS X Example | Notes 
------------|--------|-----------------|---------------|-------------|------
 CMake | Required |[CMake Win32 installer](http://www.cmake.org/cmake/resources/software.html) |[CMake Unix/Linux source](http://www.cmake.org/cmake/resources/software.html) | [CMake OS X Universal](http://www.cmake.org/cmake/resources/software.html) | Version 2.8.3 or later is required.
 C++ compiler | Required | [Visual Studio](http://www.visualstudio.com/products/visual-studio-community-vs) | [g++](https://gcc.gnu.org/) | [Xcode](http://developer.apple.com/technology/xcode.html) | The compiler must support C++x14 features.
 Git client | Optional | [GitHub Desktop](http://desktop.github.com/) | [git](http://www.git-scm.com/) | [GitHub Desktop](https://desktop.github.com) | Whilst technically optional, a git client is highly recommended.

#### Prerequisite Libraries

Before compiling, the following development libraries need to be installed. For select platforms compiled prerequisite libraries can be obtained at [The CorsixTH deps repository](https://github.com/CorsixTH/deps):

Library | Minimum Version | Windows | Linux | OS X |Notes
--------|-----------------|---------|-------|------|------
 [SDL](http://www.libsdl.org/index.php) | 2.0 | Required | Required | Required |  
 [Lua](http://www.lua.org/download.html) | 5.1 | Required | Required | Required | LuaJIT is no longer recommended.
 [SDL_mixer](http://www.libsdl.org/projects/SDL_mixer/) | 2.0 | Optional | Optional | Optional<sup>A</sup> | If not present, then there will be no audio. ||
 [wxWidgets](http://www.wxwidgets.org/downloads/) | 2.8 / 2.9.2 | Optional | Optional | Optional | Required to build the AnimView tool, but not the game itself.
 [FreeType2](http://freetype.sourceforge.net/download.html) | 2.5.3 | Optional | Optional | Optional | Required for font support beyond the original game's bitmap Latin fonts. Hence required for translations like Russian and Chinese.
[Timidity](http://timidity.sourceforge.net/) | Any | Not required | Optional | Not required | If not present on Linux, then background MIDIs may not be played.
[msinttypes](http://code.google.com/p/msinttypes/) | Any | Optional | Not required | Not required | Msinttypes is required when compiling using Visual Studio 2012 & earlier.
[FFmpeg](http://ffmpeg.org/) | 2.2.3 | Optional | Optional | Optional | FFmpeg is required for movie support. LibAV can also be used as an alternative.
[LibAV](https://www.libav.org/) | 11.1 | Optional | Optional | Optional | LibAV is required for movie support. FFmpeg can also be used as an alternative.
[Doxygen](http://www.stack.nl/~dimitri/doxygen/) | 1.8 | Optional | Optional | Optional | Only required for building documentation<sup>B</sup>
[LuaFileSystem](http://keplerproject.github.io/luafilesystem/) | 1.5.0 | Required | Required | Required | Required at runtime. Can be obtained through luarocks
[LPeg](http://www.inf.puc-rio.br/~roberto/lpeg/) | 0.9 | Required | Required | Required | Required at runtime. Can be obtained through luarocks
[LuaSocket](https://github.com/diegonehab/luasocket) | 2.0.2 (linux), master<sup>C</sup> (Windows and OS X) | Optional | Optional | Optional | Used for version check and debugging

* Note A - Homebrew installs SDL2_mixer without smpeg by default. For mp3 ability install instead with `brew install sdl2_mixer --with-smpeg2`.
* Note B - Even if you do not intend to build documentation you may have CMake warnings about the missing doxygen executable, which can be safely ignored.
* Note C - Luasocket 2.0.2 and 3.0-rc1 (the last two releases) do not work with Lua 5.2 or above on Windows and OS X. The fix is from [Luasocket PR 69](https://github.com/diegonehab/luasocket/pull/69) and can be applied to 2.0.2 or 3.0-rc1 release with the following command, adjust for luasocket installation path. `curl -fLsS https://patch-diff.githubusercontent.com/raw/diegonehab/luasocket/pull/69.diff | patch -bfN --verbose /usr/local/share/lua/5.3/socket/http.lua` Alternatively, it is in the master branch, confirmed to work with CorsixTH from 6d5e40c32 onwards.

#### Getting the source code

The latest source code can be cloned from the main Git repository. With a command line Git client, the required command is:

    git clone https://github.com/CorsixTH/CorsixTH
If using a graphical Git client (for example, GitHub for Windows), then instruct it to fork https://github.com/CorsixTH/CorsixTH.

If you do not have a Git client, then the source code of the most recent release is available as a tarball from the [releases page](https://github.com/CorsixTH/CorsixTH/releases), or a [tarball of the git repository](http://th.corsix.org/corsix-th-latest.html) is also available.

#### Compiling

### Basic CorsixTH CMake Options

  Option | Default | Description
  -------|---------|------------
  WITH_AUDIO | ON | Activate sound
  WITH_MOVIES | ON | Activate in game movies
  WITH_FREETYPE2 | ON | Enhanced font support
  WITH_LIBAV | OFF | Use LibAV instead of FFMpeg for movies
  BUILD_ANIMVIEWER | OFF | Build the animation viewer as part of the build process.

### Compiling on Linux

The following commands may be suitable for installing the prerequisites; consult your distribution's package manager for full details, or alternatively, build the prerequisites from source.

**For Ubuntu/Debian-based distributions:**

    sudo apt-get install build-essential cmake liblua5.2-0 liblua5.2-0-dev libsdl2-dev libsdl2-mixer-dev timidity libfreetype6-dev lua-filesystem lua-lpeg doxygen

If you would like in game movies you can either use LibAV

    sudo apt-get install libavcodec-dev libavformat-dev libavresample-dev libavutil-dev libavdevice-dev libswscale-dev libpostproc-dev libswresample-dev libavfilter-dev

or use FFmpeg from [Jon Severinsson's PPA](https://launchpad.net/~jon-severinsson/+archive/ffmpeg):

    sudo add-apt-repository ppa:jon-severinsson/ffmpeg
    sudo apt-get update
    sudo apt-get install ffmpeg libavcodec-dev libavformat-dev libavresample-dev libavdevice-dev libavutil-dev libavfilter-dev libswscale-dev libpostproc-dev libswresample-dev

**For Arch Linux:**

    sudo pacman -Sy base-devel cmake lua52 lua52-filesystem lua52-lpeg sdl sdl_mixer timidity++ ffmpeg

Assuming that you have the prerequisites, and `<checkout-path>` is the top-level directory of CorsixTH source code (which should contain a file called `CMakeLists.txt`, and subdirectories called `AnimView`, `CorsixTH`, `LFS`, etc.), then the following commands should compile and run CorsixTH:

    cd <checkout-path>
    cmake .
    cd CorsixTH
    make
    ./CorsixTH

If you also have Lua 5.3 installed, you may have to use the following command for CMake instead of the above:

    cmake -D LUA_INCLUDE_DIR=/usr/include/lua5.3 -D LUA_LIBRARY=/usr/lib/i386-linux-gnu/liblua5.3.so
    # Note that if you had already run CMake you should rm CMakeCache.txt first

If you do not have SDL_Mixer installed, then use the following switch for CMake:

    -D WITH_AUDIO=OFF

### Compiling on Windows

Note: This section assumes usage of Visual Studio 2008 or Visual C++ Express 2008. Other versions of Visual Studio will be similar, and other compilers will be similar for CMake part.

After obtaining the prerequisites and source code, run the CMake (cmake-gui) application. For both the source code and binary directories, browse to the top-level directory of the CorsixTH source code (which should contain a file called `CMakeLists.txt`, and subdirectories called `AnimView`, `CorsixTH`). Next, press the *Configure* button, and choose the version of Visual Studio which you have installed (if you want a 64 bit build of CorsixTH, then choose the 64 bit version here), and then press *Finish*. You will get an error message like the one below - this is normal, so do not be alarmed.

Note: The express editions of Visual Studio do not include 64 bit compilers, even on 64 bit platforms. Hence if using an express edition, do not choose the 64 bit version of Visual Studio in CMake (If using an express edition, you'll also need to trim the `CorsixTH.rc` file to [avoid error RC1015](http://www.graphicscode.com/Articles/VCExpressGotchas.html#RC1015)). The free community editions of Visual Studio do not have these limitations and are recommended instead.

![cmake_build_1](https://f.cloud.github.com/assets/4965487/2261749/872b1882-9e52-11e3-97a2-0afe3115b05b.png)

In order to continue, CMake needs to be told where certain libraries are:
- `LUA_INCLUDE_DIR` - Browse to the `src` folder of the Lua source code.
- `LUA_LIBRARIES` / `LUA_LIBRARY` - Browse to the `lua5.X.lib` or similar created by compiling Lua, where X is the minor version of your chosen Lua version.
- `SDLMAIN_LIBRARY` - This can be left as `SDLMAIN_LIBRARY-NOTFOUND`.
- `SDLMIXER_INCLUDE_DIR` - If you have the SDL_Mixer library, browse to the top-level SDL_Mixer directory.
- `SDLMIXER_LIBRARY` - If you have the SDL_Mixer library, browse to the `SDL_Mixer.lib` file created by compiling SDL_Mixer.
- `SDL_INCLUDE_DIR` - Browse to the `include` directory of the SDL source code.
- `SDL_LIBRARY_TEMP` / `SDL_LIBRARY` - Browse to the `SDL2.lib` file created by compiling SDL.
- `WITH_AUDIO` - If you do not have the SDL_Mixer library, then untick this box.

Note that if the Lua settings do not appear, but you want to set them regardless, then changing the CMake dropdown from *Simple View* to *Grouped View* should reveal them. This will also make the SDL_Mixer settings appear again when they disappear.

Pressing *Configure* again should cause most of the red lines to become white, and the `SDL_LIBRARY_TEMP` line to become `SDL_LIBRARY`. Pressing *Configure* a second time should cause all lines to become white, and the *Generate* button to become enabled. Hence press the *Generate* button. If all went well, CMake should now be looking something similar to the following:

![cmake_build_2](https://f.cloud.github.com/assets/4965487/2261752/8d3a80f0-9e52-11e3-91fb-636d625b3798.png)

By pressing *Generate*, CMake will have produced a file called `CorsixTH.sln` within the `CorsixTH` subdirectory. Open this file with Visual Studio. Change the active configuration from `Debug` to `Release` in the normal way (the dropdown box on the toolbar), and then build the solution in the normal way (<u>B</u>uild -> <u>B</u>uild Solution (F7)).

This will create the file `CorsixTH\Release\CorsixTH.exe`. Note that if DLL versions of Lua, SDL, and/or SDL_mixer were used for compilation, then said DLLs will need to be copied to be alongside `CorsixTH.exe`.

### Compiling on OS X

#### Installing Required Libraries

Most of the libraries can be installed using Homebrew and this is what we will be using to install them, so if you don't have Homebrew (or an alternative) installed then install it now by opening Terminal and using the following command:

    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

If you receive any GUI popups, such as one to install xcode-select, proceed with these. Homebrew depends on Xcode Command Line Tools which includes git and many more useful programs.
A list of the required libraries and the minimum versions required can be found [at the top of this page](https://github.com/CorsixTH/CorsixTH/wiki/How-To-Compile#prerequisite-libraries).

Since we're using Homebrew it's a simple matter of running the following commands to install these libraries:

    brew install lua sdl2 freetype ffmpeg
    brew install sdl2_mixer --with-smpeg2

For Lua version 5.3 rather than 5.2 use `homebrew/versions/lua53`. Now to install the luarocks libraries and patch luasocket. If there are multiple versions of Lua specified use a number in the following, i.e. luarocks-5.2.

    luarocks-5.2 install lpeg
    luarocks-5.2 install luafilesystem
    luarocks-5.2 install luasocket 
    curl -fLsS https://patch-diff.githubusercontent.com/raw/diegonehab/luasocket/pull/69.diff | patch -bfN
	--verbose /usr/local/share/lua/5.2/socket/http.lua

#### Compiling CorsixTH

##### CMake

Now you need to open CMake which you installed earlier. Once you have done this follow the steps below to generate an Xcode project which we will use to compile CorsixTH.

1. From the main window of CMake click **Browse Source...** and navigate to the directory where you cloned the Git repository to.

2. Now click **Browse Build...** and select a directory where you want the project to be generated.

3. Click **Configure** and allow CMake to create any directories if needed. When prompted select **Xcode** as the generator for the project and **Use default native compilers**.

4. The main page will now show a large amount of red lines, this is normal. Check the log at the bottom and you can see a number of red lines stating:

        Building CorsixTH
        SDL found
        Lua found
        SDL_mixer found
        FFmpeg found
        FreeType2 found

5. (Optional) Now scroll to the **CMAKE_INSTALL_PREFIX** option. Set this to the directory where you want the compiled applications to be installed (e.g. /Applications).   

6. Now click **Configure** again to apply the changes.

7. At this stage you may be presented with an error popup stating **Error in configuration process, project files may be invalid**. This is perfectly normal and nothing to worry about. Simply click 'OK' to proceed. 

8. Click **Configure** again to apply the changes.

9. Now you should find you have no red lines in the main window. Click **Generate** to create the Xcode project.

##### Xcode

This stage is relatively straight forward. Navigate to the folder you selected in Step 2 above and open the **CorsixTX_Top_Level.xcodeproj** file. Now follow the steps below:

1. In Xcode you will likely find you have an alert showing in the top bar. Click this, it will expand the drop down menu to the left. Click on **Validate Project Settings**. In the pop up window simply click **Perform Changes**. (If you are prompted to enable project snapshots, select **Enable**.) If you get a popup to install additional components allow these to install by selecting **Install**.

2. In the menu bar select **Product** and then **Build**. The applications will now compile. During this process you will likely see many yellow alerts appear, these are nothing to worry about and the applications will still compile.

3. Assuming everything went well you can now find the compiled applications in the directory you set in CMake step 5. If you did not set one it will be inside the Release or Debug folder.

#### Help!

If you're having issues please come to the [[IRC-(Chat)]] channel or post to the corsix-th-dev Google group. If you suspect there is an issue please create an issue on GitHub.

1. If Xcode reports a missing `<freetype/config/ftheader.h>` file, your include path contains an older, conflicting version of the library. This is expected to be necessary if you have the Mono framework.

2. If Xcode reports errors about a missing `cstdint` file. Click the CorsixTH_Top_Level project, go to Build Settings and scroll down to the **Apple LLVM - Language - C++** section. Set **C++ Language Dialect** to `C++11` and **C++ Standard Library** to `libc++`. You may also need to clear the Other C Flags section if it says "-std=c++11 -stdlib=libc++". This is expected to be necessary for 10.7-8

3. If Xcode reports errors about the bootstrap.cpp file apply the patch at http://pastebin.com/x8mYrJGh, which reverts some of a recent commit that depends on c11. This is expected to be necessary for 10.7. 