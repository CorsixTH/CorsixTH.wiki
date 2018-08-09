This page details how to compile CorsixTH on MacOS so that the resulting .app can be distributed for use by others. This process involves manually downloading, compiling and installing all dependencies from the command line (using Terminal), rather than utilising the quicker method of installing Homebrew and using it to download and install the dependencies which results in a .app that will not run on other machines that do not have the dependencies installed.

## Dependencies
### Downloading Dependencies
Xcode and Cmake can just be downloaded and the command line activated.

* **Xcode** - installed from the App Store
* **Xcode command line** - installed from the terminal by running `xcode-select --install`
* **CMake** - https://cmake.org/download/
* **Cmake command line** - installed from terminal by running `sudo "/Applications/CMake.app/Contents/bin/cmake-gui" --install` 
<br>

**The source code must be downloaded for the below dependencies. Do not download any pre-compiled binaries for MacOS**
<br>

All downloads can be performed via the command line using Curl, or via the GUI using a web browser. Extraction can be performed using `tar zxf <name of archive>` or via the GUI. Please note that certain types of archive may require an extractor such as The Unarchiver to be downloaded for free (at the time of writing this) from the App Store.
<br>

* **SDL2** - https://www.libsdl.org/download-2.0.php
* **SDL2_mixer** - http://www.libsdl.org/projects/SDL_mixer/ 
* **Lua** - http://www.lua.org/download.html 
* **LuaRocks** - https://luarocks.github.io/luarocks/releases/ 
* **wxWidgets** - http://www.wxwidgets.org/downloads/ 
* **FreeType2** - https://download.savannah.gnu.org/releases/freetype/
* **Timidity** - https://sourceforge.net/projects/timidity/files/TiMidity%2B%2B/
* **FFmpeg** - https://ffmpeg.org/download.html
* **Doxygen** - http://www.stack.nl/%7Edimitri/doxygen/ 
<br>

The below are downloaded and installed using Luarocks once that dependency has been installed
<br>
* **LuaFileSystem**
* **LPeg**
* **LuaSocket**
<br>

### Compiling and Installing Dependencies
Once all dependencies are downloaded and extracted, the source code for each will need to be configured, compiled and installed. In most cases, this is a simple process via the command line using the following commands:
<br>

1. `cd /path/to/dependency/directory/` <br> Move into the extracted directory.

2. `./configure` <br> Configure the source code so it is ready to compile.

3. `make -j4` <br> Compile the source code. Note - the `-j4` flag is uded to specify how many CPU cores/thread wil be utilised for compiling.

4. `make install` <br> Installs the compiled code.
<br>

In order for certain dependencies to configure, compile and install correctly, the following amendments to the above steps need to be made:

**Lua** <br>
Use `make -j4 macosx test` <br>
instead of `make -j4`<br>

**wxWidgets** <br>
Use `CXXFLAGS="-stdlib=libc++ -std=c++11" OBJCXXFLAGS="-stdlib=libc++ -std=c++11" LDFLAGS="-stdlib=libc++" ./configure` <br>
instead of `./configure`<br>

**FFmpeg** <br>
Use `./configure --disable-everything --enable-asm --enable-yasm --disable-doc --enable-debug --disable-ffmpeg --enable-decoder=smacker --enable-decoder=smackaud --enable-demuxer=smacker --enable-protocol=file --enable-protocol=cache --enable-protocol=pipe --enable-runtime-cpudetect --enable-shared` <br>
instead of `./configure`<br>

**Doxygen** <br>
Replace the whole of the above described process with: <br>
`git clone https://github.com/doxygen/doxygen.git`<br>
`cd doxygen`<br>
`mkdir build`<br>
`cd build`<br>
`cmake -G "Unix Makefiles" ..`<br>
`sudo make install`<br>

**LuaFileSystem, Lpeg and LuaSocket** <br>
After installing Luarocks, run the following to install all 3 Lua dependencies<br>
`sudo -H luarocks install luafilesystem` <br>
`sudo -H luarocks install lpeg` <br>
`sudo -H luarocks install luasocket` <br>
<br>

## Building CorsixTH
### Download

Download and extract the latest version of the source code from from https://github.com/CorsixTH/CorsixTH/releases <br>

or <br>

Get the most up to date version by running `git clone https://github.com/CorsixTH/CorsixTH` <br>

### Configure using Cmake
1. Open **Cmake**.
2. Click **Browse Source** to set the source code directory. This is the directory that was created when the source code was extracted or git-cloned.
3. Click **Browse Build** to set the build directory. This should be an empty or non-existent folder that will be created in the next step.
4. Click **Configure**. If a non-existent directory was specified, click **Yes** in the warning prompt to create it.
5. In the window that appears, select **Xcode as the generator** and leave **Use default native compilers** selected and click **Done**.
6. A check will then be performed to ensure all dependencies are met. Once this has completed, in the main window that contains lots of red highlighted option, set the option for `CMAKE_INSTALL_PREFIX` from `/usr/local` to `/Applications`.
7. **OPTIONAL:** Tick the box for `BUILD_ANIMVIEWER` if a build of Animviewer build is also desired.
8. **OPTIONAL:**  
9. Click **Configure** again so all red highlights disappear.
10. Click **Generate** then click **Open Project**.

### Build and Install using Xcode
1.  With Xcode open, from the menu bar, navigate to **Product** > **Scheme** > **Edit** > **Scheme** > **Run** > **Arguments Passed On Launch**
2. Click the **+** symbol and enter `interpreter=/Users/colin/CorsixTH-gen/CorsixTH-$VERSION/CorsixTH/CorsixTH.lua` into the text box, then click **Close**
3. From the menu bar again, select **Product** > **Scheme** > **ALL_BUILD**
4. Click the **Play button** in the top left of the Xcode window to build CorsixTH
5. If no errors are generated (warnings are fine), from the menu bar again, select **Product** > **Scheme** > **install**
6. Click the **Play button** again in the top left of the Xcode window to install CorsixTH (and Animviewer if selected)
7. The .app should now be located in /Applications.

### Finishing touches
Manually copy the lfs and lpeg dependencies to the .app using the following commands: <br>
`cp /usr/local/lib/lua/5.3/lfs.so /Applications/CorsixTH.app/Contents/Resources/` <br>
`cp /usr/local/lib/lua/5.3/lpeg.so /Applications/CorsixTH.app/Contents/Resources/`
