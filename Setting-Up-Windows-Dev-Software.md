### Page contents
1. [Fork The CorsixTH Repository](#fork)
2. [Installing Software](#InstallingSoftware)
3. [Compiling  CorsixTH](https://github.com/CorsixTH/CorsixTH/wiki/How-To-Compile#compilingOnWindows)
4. [Installing a version of LuaSocket which will work with CorsixTH & Lua >= 5.2](#InstallingLuaSocket)

***
<a name="fork"></a>
### Forking the CorsixTH repository
To get your own online copy of the CorsixTH repository to work with you must fork it by clicking on its fork button which can be found [here](https://github.com/CorsixTH/CorsixTH).

<a name="InstallingSoftware"></a>
### Installing software
#### Installing some programs
Download and install:
* [The Github client](https://windows.github.com/): then run it and clone your online CorsixTH repository.
* [Visual Studio Community Edition](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx)
* [CMake](http://www.cmake.org/download/)	
* [The Rapid Environment Editor](http://www.rapidee.com/en/about)
* [Git](https://git-scm.com/): Choose to install it with support for using Git from the Windows command prompt.

#### Installing Lua 5.3
1. Download the Win64 or Win32 interpreter binaries from [here](https://sourceforge.net/projects/luabinaries/files/5.3.2/Tools%20Executables/).
2. Download the  Win64_vc10 or Wind32_vc10 static library from [here](https://sourceforge.net/projects/luabinaries/files/5.3.2/Windows%20Libraries/Static/).
3. Extract the contents of the Lua interpreter's zip to a Lua folder in your program files directory.
4. Extract the contents of the static libary's zip to this Lua folder as well.
5. After entering your .../Lua/bin directory  left click in the Windows Explorer box which shows the path to this directory.
6. Then with this path selected press CTRL + C to copy it.
3. Now run the "Rapid Environment Editor" with Windows administrator user privileges.
4. In this program's list of your Windows "system environment" variables you will see your PATH variable, right click on this then click "add value". 
5. Finally press CTRL + V to paste your Lua directory's path into the input box.

#### Installing Lua Rocks
1. Download its [Win32 binaries zip](https://github.com/keplerproject/luarocks/wiki/Download).
2. Extract the folder in this zip to your desktop.
3. Open a command prompt and then change this prompt's directory to the LuaRocks install directory you've extracted (you can use your tab key to auto complete names):
<br>`C:\Users\X> cd Desktop\luarocks-X.X.X-win32`
4. Now you can install LuaRocks by executing its "install.bat" batch file telling it to use Lua 5.3 with the /LV parameter:
<br>`install.bat /LV 5.3`
4. When its finished installing you will see a list of paths, right click in the command prompt and then click select all.
5. Now with everything selected press enter to copy all of the command prompt's text and then paste it into Notepad editing this new text file to only contain the paths.
6. Run the "Rapid Environment Editor" as an administrator.
7. Create a "LUA_PATH" system variable for the "LUA_PATH" paths in your paths text file, adding these paths as this new system variable's values. Multiple paths can be provided at once by separating them with a semi-colon.  This program will make this variable red thinking there's a problem when there isn't.
8. Then do this for the "LUA_CPATH" paths. This program will also wrongly make this variable red.
9. Finally update your system PATH variable by adding its new paths listed in your paths text file.
10. With LuaRocks installed and Windows knowing where to find everything for it the `luarocks.bat` command should now be recognised by command prompts.

#### Installing required LuaRocks modules
To be able to compile the Lua modules it downloads LuaRocks must be run in either the "VS2015 x64 Native Tools" or the "VS2015 x86 Native Tools" command prompt because when Windows starts one of these command prompts it will setup the prompt to then be ready to use either Visual Studio's 64 bit build tools or its 32 bit build tools.

The `--local` parameter can optionally be used to only install LuaRocks modules  just for your user account instead of doing a system wide install, removing the need for you to enter a password in order to elevate to Windows admin user privileges.

If you have a 64 bit Windows OS you should use the "VS2015 x64 Native Tools" command prompt to run the module install commands so that their libraries will be compiled as 64 bit binaries making them usable with the 64 bit CorsixTH executable you can then compile later:
```
luarocks.bat install --local lpeg
luarocks.bat install --local luafilesystem
```

The release of LuaSocket LuaRocks has in its repository (3.0-rc1-2) won't work with CorsixTH and Lua 5.2 or above because its broken. Instructions for installing this module are in the last section of this wiki page for you to follow after you've followed the instructions for making CorsixTH compile.

To make sure that Lua can find and use your installed LuaRocks Lua modules you could start your Lua interpreter in a command prompt with the "lua53" command and then try making it load these modules:
```
> require "lpeg"
> require "lfs"
```
You can use CTRL + C to exit the interpreter when your finished.

If the Lua interpreter fails to find one or more of these modules then this is because you made a mistake adding the LuaRocks paths to your system environment variables after you had installed it.

<a name="CompilingCorsixTH"></a>
### Compiling CorsixTH
See ["Compiling on Windows"](https://github.com/CorsixTH/CorsixTH/wiki/How-To-Compile#compilingOnWindows) on the "How To Compile" wiki page.

<a name="InstallingLuaSocket"></a>
### Installing a version of LuaSocket which will work with CorsixTH & Lua >= 5.2
This guide will assume you've compiled CorsixTH in Windows using the "Compiling on Windows" guide linked to above so you will have downloaded the CorsixTH "deps" directory containing the files for a version of LuaSocket which will work.

1. Enter the "deps" sub directory where you obtained the Dlls for the CorsixTH executable from.
2. Open a second instance of Windows Explorer then left click in its box for the current directory's path.
3. Replace the current path with the following and then press enter: `%APPDATA%\luarocks`.
4. Copy the "socket" and "mime" directories from <br>`.../deps/<sub directory your using>/lib` into `...luarocks/lib/lua/5.3".
5. Finally copy everything (except "re.lua") in <br>`.../deps/<sub directory your using>/lua` into `...luarocks/share/lua/5.3`