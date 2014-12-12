## Getting started

Throughout this guide we're going to be using the Homebrew package manager to install some of the required applications and libraries, so if you don't have Homebrew installed then install it now by opening Terminal and using the following command:

    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

## Installing Required Applications

We're now going to install the required applications to build CorsixTH. For an updated list of the required applications look [here](https://github.com/CorsixTH/CorsixTH/wiki/How-To-Compile#prerequisite-applications).

### Xcode

We need to install Xcode in order to compile CorsixTH. You can install the latest version of Xcode from the Mac App Store.

### CMake

You can get a copy of CMake from [here](http://www.cmake.org/download/). 

### Git

We need Git to clone the source code from the main Git repository. To install this we're going to use Homebrew by opening Terminal and running the command:

    brew install git

Once these applications are installed, you are ready to move on to the next stage, installing the required libraries.

## Installing Required Libraries

Most of the libraries can be installed using Homebrew and this is what we will be using to install them. However, wxWidgets must be statically compiled for it to work correctly, therefore we will need to compile this by hand as explained below.

A list of the required libraries and the minimum versions required can be found [here](https://github.com/CorsixTH/CorsixTH/wiki/How-To-Compile#prerequisite-libraries).

### Installing everything but wxWidgets

Since we're using Homebrew here, it's a simple matter of running the following command to install these libraries:

    brew install luajit sdl sdl_mixer freetype ffmpeg

That's it for this stage. Note that we are using LuaJIT here as this is recommended over standard Lua. You are free to use the standard Lua package if you wish.

### Installing wxWidgets

We're going to compile wxWidgets from source so that we can link it as a static library later in the build process. Note that you don't have to 'install' wxWidgets, and in this guide we won't be doing this. We will simply be compiling the source code to create the required libraries. 

#### Getting the source code

You can get a copy of the source code from [here](https://www.wxwidgets.org/downloads/). Get the latest stable copy of wxWidgets (minimum 3.0+).

#### Compiling wxWidgets

From this point we will be working in Terminal, so ensure you have this open. In Terminal change to the directory where you downloaded the wxWidgets source code. Extract the file with:

    tar jzf wxWidgets-*

Now change in to the extracted directory with:

    cd wxWidgets-*

Create a new directory for the build and change to it:

    mkdir build-release
    cd build-release

Now let's configure the wxWidgets code using the command below:

     ../configure --disable-shared --with-macosx-version-min=10.7 --enable-unicode --with-opengl --with-libjpeg=builtin --with-libpng=builtin --with-libtiff=builtin --with-zlib=builtin --with-expat=builtin

Once this has completed, we're ready to compile using:

    make

That's it for now, we'll be using the files in the build-release directory later in the build process.

Extra Step:

If you want to install wxWidgets system wide, you can execute:

    make install

However, this is not recommended for most cases and we will assume that you haven't done this for the rest of this guide.

## Compiling CorsixTH