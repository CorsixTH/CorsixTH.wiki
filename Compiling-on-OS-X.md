## Getting started

Throughout this guide we're going to be using the Homebrew package manager to install some of the required applications and libraries, so if you don't have Homebrew installed then install it now by opening Terminal and using the following command:

    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

If you receive any GUI popups, such as one to install xcode-select, please proceed with these.

## Installing Required Applications

We're now going to install the required applications to build CorsixTH. For an updated list of the required applications look [here](https://github.com/CorsixTH/CorsixTH/wiki/How-To-Compile#prerequisite-applications).

### Xcode

We need to install Xcode in order to compile CorsixTH. You can install the latest version of Xcode from the Mac App Store.

### CMake

You can get a copy of CMake from [here](http://www.cmake.org/download/). Make sure you get the Mac OS X 64-bit version.

### Git

We need Git to clone the source code from the main Git repository. To install this we're going to use Homebrew by opening Terminal and running the command:

    brew install git

Once these applications are installed, you are ready to move on to the next stage, installing the required libraries.

## Installing Required Libraries

Most of the libraries can be installed using Homebrew and this is what we will be using to install them. However, wxWidgets must be statically compiled for it to work correctly, therefore we will need to compile this by hand as explained below.

A list of the required libraries and the minimum versions required can be found [here](https://github.com/CorsixTH/CorsixTH/wiki/How-To-Compile#prerequisite-libraries).

### Installing everything but wxWidgets

Since we're using Homebrew it's a simple matter of running the following command to install these libraries:

    brew install luajit sdl2 sdl2_mixer freetype libav

That's it for this stage. Note that we are using LuaJIT here as this is recommended over standard Lua. You are free to use the standard Lua package if you wish.

### Installing wxWidgets

We're going to compile wxWidgets from source so that we can link it as a static library later in the build process. Note that you don't have to 'install' wxWidgets, and in this guide we won't be doing this. We will simply be compiling the source code to create the required libraries. 

#### Getting the source code

You can get a copy of the source code from [here](https://www.wxwidgets.org/downloads/). Get the latest stable copy of wxWidgets (minimum 3.0+).

#### Compiling wxWidgets

From this point we will be working in Terminal, so ensure you have this open. In Terminal change to the directory where you downloaded the wxWidgets source code. Extract the file with:

    tar jxf wxWidgets-*

Now change in to the extracted directory with:

    cd wxWidgets-*

Create a new directory for the build and change to it:

    mkdir build-release
    cd build-release

Now let's configure the wxWidgets code using the command below:

     ../configure --disable-shared --with-macosx-version-min=10.7 --enable-unicode --prefix="$(pwd)/build-install" --with-opengl --with-libjpeg=builtin --with-libpng=builtin --with-libtiff=builtin --with-zlib=builtin --with-expat=builtin

Once this has completed, we're ready to compile using:

    make

Now we're going to 'install' wxWidgets to a directory named build-install in the current build-release directory. To do this use the command: 

    make install

Don't worry, this won't install wxWidgets system wide. If you want to install wxWidgets system wide you need to remove the --prefix flag from the configure command. However, this is not recommended and we will assume that you haven't done this for the rest of the guide.

That's it for now, we'll be using the files in the build-install directory later in the build process.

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
        LuaJIT found
        SDL_mixer found
        FFmpeg found
        FreeType2 found

5. Now we're going to set some CMake options (in the centre Window with the red lines).   
5.1. Scroll down to the **BUILD_ANIMVIEWER** and **BUILD_MAPEDITOR** options. Select both of these to build AnimView and MapEdit.  
5.2. Now scroll to the **CMAKE_INSTALL_PREFIX** option. Set this to the directory where you want the compiled applications to be installed (e.g. /Applications).  
5.3. Finally, scroll to the bottom to the **WITH_OPENGL** option. Select this option. This is not required but is recommended with OS X.  

6. Now click **Configure** again to apply the changes.

7. At this stage you should be presented with an error popup stating **Error in configuration process, project files may be invalid**. This is perfectly normal and nothing to worry about. Simply click 'OK' to proceed. (Note: If you installed wxWidgets system wide then you won't get this error as CMake should automatically find wxWidgets).

8. Now you should see only one red line for the option **wxWidgets_CONFIG_EXECUTABLE**. Click in the **Value** box for this option and click the **...** button. Now in the Finder window navigate to the directory where you compiled wxWidgets and go into the **build-release** directory. Go to the directory **build-install** then **bin** then and select **wx-config**.

9. Click **Configure** again to apply the changes.

10. You should find you now have two red lines. Click in the **Value** box for the **wxWidgets_wxrc_EXECUTABLE** option. Click **...** and navigate to the wxWidgets directory and go into the **build-release** directory. Navigate to **build-install** then **bin** and this time select **wxrc**.

11. Click **Configure** again to apply the changes.

12. Now you should find you have no red lines in the main window. Click **Generate** to create the Xcode project.

#### Xcode

This stage is relatively straight forward. Navigate to the folder you selected in Step 2 above and open the **CorsixTX_Top_Level.xcodeproj** file. Now follow the steps below:

1. In Xcode you will likely find you have an alert showing in the top bar. Click this, it will expand the drop down menu to the left. Click on **Validate Project Settings**. In the pop up window simply click **Perform Changes**. (If you are prompted to enable project snapshots, select **Enable**.) If you get a popup to install additional components allow these to install by selecting **Install**.

2. In the menu bar select **Product** and then **Build**. The applications will now compile. During this process you will likely see many yellow alerts appear, these are nothing to worry about and the applications will still compile.

3. Assuming everything went well you can now find the compiled applications in the directory you set in CMake step 5.2.

## Help!

If you're having issues, please post to the corsix-th-dev Google group. I will do my best to help, and if you suspect there is an issue please raise an issue on GitHub.