## Getting started

Throughout this guide we're going to be using the Homebrew package manager to install some of the required applications and libraries, so if you don't have Homebrew installed then install it now by opening Terminal and using the following command:

    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

If you receive any GUI popups, such as one to install xcode-select, proceed with these. Homebrew depends on Xcode Command Line Tools which includes Git and more useful programs.

## Installing Required Applications

We're now going to install the required applications to build CorsixTH. For an updated list of the required applications look [here](https://github.com/CorsixTH/CorsixTH/wiki/How-To-Compile#prerequisite-applications).

### Xcode

We need to install Xcode in order to compile CorsixTH. You can install the latest version of Xcode from the Mac App Store.

### CMake

You can get a copy of CMake from [here](http://www.cmake.org/download/). Make sure you get the Mac OS X 64-bit version.

## Installing Required Libraries

Most of the libraries can be installed using Homebrew and this is what we will be using to install them. 
A list of the required libraries and the minimum versions required can be found [here](https://github.com/CorsixTH/CorsixTH/wiki/How-To-Compile#prerequisite-libraries).

Since we're using Homebrew it's a simple matter of running the following command to install these libraries:

    brew install lua53 sdl2 sdl2_mixer freetype ffmpeg

That's it for this stage.

## Compiling CorsixTH

### Getting the source code

We're going to use Git to get the very latest version of the source code from the main Git repository. In Terminal use the following command to clone to repository:

    git clone https://github.com/CorsixTH/CorsixTH

### Compiling

#### CMake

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

#### Xcode

This stage is relatively straight forward. Navigate to the folder you selected in Step 2 above and open the **CorsixTX_Top_Level.xcodeproj** file. Now follow the steps below:

1. In Xcode you will likely find you have an alert showing in the top bar. Click this, it will expand the drop down menu to the left. Click on **Validate Project Settings**. In the pop up window simply click **Perform Changes**. (If you are prompted to enable project snapshots, select **Enable**.) If you get a popup to install additional components allow these to install by selecting **Install**.

2. In the menu bar select **Product** and then **Build**. The applications will now compile. During this process you will likely see many yellow alerts appear, these are nothing to worry about and the applications will still compile.

3. Assuming everything went well you can now find the compiled applications in the directory you set in CMake step 5. If you did not set one it will be inside the Release or Debug folder.

## Help!

If you're having issues please come to the [[IRC-(Chat)]] channel or post to the corsix-th-dev Google group. If you suspect there is an issue please create an issue on GitHub.

1. If Xcode reports a missing `<freetype/config/ftheader.h>` file, your include path contains an older, conflicting version of the library. This is expected to be necessary if you have the Mono framework.

2. If Xcode reports errors about a missing `cstdint` file. Click the CorsixTH_Top_Level project, go to Build Settings and scroll down to the **Apple LLVM - Language - C++** section. Set **C++ Language Dialect** to `C++11` and **C++ Standard Library** to `libc++`. You may also need to clear the Other C Flags section if it says "-std=c++11 -stdlib=libc++". This is expected to be necessary for 10.7-8

3. If Xcode reports errors about the bootstrap.cpp file apply the patch at http://pastebin.com/x8mYrJGh, which reverts some of a recent commit that depends on c11. This is expected to be necessary for 10.7. 