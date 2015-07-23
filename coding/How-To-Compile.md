_Note: This page outlines how to compile the very latest version of CorsixTH._

#### Prerequisite Applications

In order to compile CorsixTH, the following applications need to be installed:

Application | Status | Windows Example | Linux Example | OSX Example | Notes 
------------|--------|-----------------|---------------|-------------|------
 CMake | Required |[CMake Win32 installer](http://www.cmake.org/cmake/resources/software.html) |[CMake Unix/Linux source](http://www.cmake.org/cmake/resources/software.html) | [CMake OSX Universal](http://www.cmake.org/cmake/resources/software.html) | Version 2.8.3 or later is required.
 C++ compiler | Required | [Visual Studio](http://www.visualstudio.com/products/visual-studio-community-vs) | [g++](https://gcc.gnu.org/) | [Xcode](http://developer.apple.com/technology/xcode.html) | The compiler must support C++x11 features.
 Git client | Optional | [GitHub for Windows](http://windows.github.com/) | [git](http://www.git-scm.com/) | [GitHub for Mac](https://mac.github.com) | Whilst technically optional, a git client is highly recommended.

#### Prerequisite Libraries

Before compiling, the following development libraries need to be installed:

Library | Minimum Version | Windows | Linux / OSX |Notes
--------|-----------------|---------|-------------|------
 [SDL](http://www.libsdl.org/index.php) | 2.0 | Required | Required | 
 [Lua](http://www.lua.org/download.html) / [LuaJIT](http://luajit.org/download.html) | 5.1 / 1.1 | Required | Required | Lua is the preferred choice. LuaJIT 1 only supports x86.
 [SDL_mixer](http://www.libsdl.org/projects/SDL_mixer/) | 2.0 | Optional | Optional | If not present, then there will be no audio. ||
 [wxWidgets](http://www.wxwidgets.org/downloads/) | 2.8 / 2.9.2 | Optional | Optional | Required to build the AnimView and MapEdit tools, but not the game itself. Note that MapEdit cannot be compiled using SDL2 at the moment.
 [FreeType2](http://freetype.sourceforge.net/download.html) | 2.5.3 | Optional | Optional | Required for font support beyond the original game's bitmap fonts. Hence required for translations like Russian and Chinese.
[Timidity](http://timidity.sourceforge.net/) | Any | Not required | Optional | If not present on Linux, then background MIDIs may not be played.
[msinttypes](http://code.google.com/p/msinttypes/) | Any | Optional |Not required | Msinttypes is required when compiling using Visual Studio 2012 & earlier .
[FFmpeg](http://ffmpeg.org/) | 2.2.3 | Optional | Optional | FFmpeg is required for movie support. LibAV can also be used as an alternative.
[LibAV](https://www.libav.org/) | 11.1 | Optional | Optional | LibAV is required for movie support. FFmpeg can also be used as an alternative.
[LuaFileSystem](http://keplerproject.github.io/luafilesystem/) | 1.5.0 | Required | Required | Required at runtime. Can be obtained through luarocks
[LPeg](http://www.inf.puc-rio.br/~roberto/lpeg/) | 0.9 | Required | Required | Required at runtime. Can be obtained through luarocks
[LuaSocket](https://github.com/diegonehab/luasocket) | 2.0.2 (linux), 6d5e40c32 (windows) | Optional | Optional | Used for version check and debugging

#### Getting the source code

The very latest source code can be cloned from the main Git repository. With a command line Git client, the required command is:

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
  WITH_LUAJIT | OFF | Use LuaJIT rather than Lua
  BUILD_ANIMVIEWER | OFF | Build the animation viewer as part of the build process.  Requires WITH_OPENGL
  BUILD_MAPEDITOR | OFF | Build the map editor as part of the build process.  Requires WITH_OPENGL

### Compiling on Linux

The following commands may be suitable for installing the prerequisites; consult your distribution's package manager for full details, or alternatively, build the prerequisites from source.

**For Ubuntu/Debian-based distributions:**

    sudo apt-get install build-essential cmake liblua5.1-0-dev libsdl2-dev libsdl2-mixer-dev timidity libfreetype6-dev libluajit-5.1-dev lua-filesystem lua-lpeg

If you would like in game movies you can either use LibAV

    sudo apt-get install libavcodec-dev libavformat-dev libavresample-dev libavutil-dev libavdevice-dev libswscale-dev libpostproc-dev libswresample-dev libavfilter-dev

or use FFmpeg from [Jon Severinsson's PPA](https://launchpad.net/~jon-severinsson/+archive/ffmpeg):

    sudo add-apt-repository ppa:jon-severinsson/ffmpeg
    sudo apt-get update
    sudo apt-get install ffmpeg libavcodec-dev libavformat-dev libavresample-dev libavdevice-dev libavutil-dev libavfilter-dev libswscale-dev libpostproc-dev libswresample-dev

**For Arch Linux:**

    sudo pacman -Sy base-devel cmake lua51 lua51-filesystem lua51-lpeg sdl sdl_mixer timidity++ ffmpeg

Assuming that you have the prerequisites, and `<checkout-path>` is the top-level directory of CorsixTH source code (which should contain a file called `CMakeLists.txt`, and subdirectories called `AnimView`, `CorsixTH`, `LFS`, etc.), then the following commands should compile and run CorsixTH:

    cd <checkout-path>
    cmake .
    cd CorsixTH
    make
    ./CorsixTH

If you also have lua 5.2 installed, you may have to use the following command for CMake instead of the above:

    cmake -D LUA_INCLUDE_DIR=/usr/include/lua5.1 -D LUA_LIBRARY=/usr/lib/i386-linux-gnu/liblua5.1.so .  # if using lua51
    cmake -D LUA_INCLUDE_DIR=/usr/include/luajit-2.0 -D LUA_LIBRARY=/usr/lib/i386-linux-gnu/libluajit-5.1.so .  # if using luajit
    # Note that if you had already run cmake you should rm CMakeCache.txt first

If you do not have SDL_Mixer installed, then use the following command for CMake instead of the above:

    cmake -D WITH_AUDIO=OFF .

In a similar vein, if you want to use the OpenGL renderer rather than the SDL renderer, then add `-D WITH_OPENGL=ON` to the `cmake` command line.

### Compiling on Windows

Note: This section assumes usage of Visual Studio 2008 or Visual C++ Express 2008. Other versions of Visual Studio will be similar, and other compilers will be similar for CMake part.

After obtaining the prerequisites and source code, run the CMake (cmake-gui) application. For both the source code and binary directories, browse to the top-level directory of the CorsixTH source code (which should contain a file called `CMakeLists.txt`, and subdirectories called `AnimView`, `CorsixTH`, etc.). Next, press the *Configure* button, and choose the version of Visual Studio which you have installed (if you want a 64 bit build of CorsixTH, then choose the 64 bit version here), and then press *Finish*. You will get an error message like the one below - this is normal, so do not be alarmed.

Note: The express editions of Visual Studio do not include 64 bit compilers, even on 64 bit platforms. Hence if using an express edition, do not choose the 64 bit version of Visual Studio in CMake (If using an express edition, you'll also need to trim the `CorsixTH.rc` file to [avoid error RC1015](http://www.graphicscode.com/Articles/VCExpressGotchas.html#RC1015)). The free community editions of Visual Studio do not have these limitations and are recommended instead.

![cmake_build_1](https://f.cloud.github.com/assets/4965487/2261749/872b1882-9e52-11e3-97a2-0afe3115b05b.png)

In order to continue, CMake needs to be told where certain libraries are:
- `LUA_INCLUDE_DIR` - Browse to the `src` folder of the Lua 5.1 source code.
- `LUA_LIBRARIES` / `LUA_LIBRARY` - Browse to the `lua5.1.lib` or similar created by compiling Lua 5.1.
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

### [Compiling on OS X](https://github.com/CorsixTH/CorsixTH/wiki/Compiling-on-OS-X)