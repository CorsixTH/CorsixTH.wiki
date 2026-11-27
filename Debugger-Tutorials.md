## Lua Debuggers

There are many debuggers for Lua code of which a few that are known to work with CorsixTH are included here.

<b>[ZeroBrane Studio](https://studio.zerobrane.com/)</b> is a small Lua IDE providing a conventional integrated experience for developing and debugging. It uses [MobDebug](https://github.com/pkulchenko/MobDebug) which communicates over a TCP socket (using luasocket) back to the IDE. You might choose ZeroBrane for the ability to add/remove breakpoints on the fly, or for the conventional GUI experience with nice features like the ability to hover over a symbol and see the value. You might not choose ZeroBrane because of the additional effort to setup, because LuaSocket doesn't work in your environment, or because it slows down execution when enabled.

<b>[Debugger.lua](https://github.com/slembcke/debugger.lua)</b> is a single standalone lua script that can be loaded into the application and interacts with the developer through stdin/out on the terminal. You might choose Debugger.lua because you like debugging from the terminal, because it is relatively easy to integrate, or because other debuggers don't work in your environment. You might not choose Debugger.lua because it doesn't support live updating of breakpoints, or because you prefer debuggers that integrate with a code view or editor.

You may prefer some other lua debugger library alternative than `Debugger.lua` listed [here](http://lua-users.org/wiki/DebuggingLuaCode).

<details>
<summary><h2>Using ZeroBrane Studio</h2></summary>

Instructions below based on `ZeroBrane Studio v2.01 2023`
1. Install ZeroBrane Studio: instructions and downloads can be found on their homepage.

At that point follow the instructions for Remote Debugging.
Setting up CorsixTH for Debugging:

2. Launch ZeroBrane Studio and set the Project directory (`Project > Project Directory > Choose...`) to your `.../CorsixTH/CorsixTH` path (where `Lua` folder located). 

3. Set the Lua Interpreter to Lua 5.4 (`Project > Lua Interpreter > Lua 5.4`).

4. Start Debugger Server (`Project > Start Debugger Server`).

5. Open `CorsixTH.lua` from the project tree view (`View > Project/FileTree Windows`). 

6. At the top of `CorsixTH.lua` add the following:

Windows:
```lua
local zbs = 'D:/path/to/ZeroBraneStudio'
package.path = zbs .. '/lualibs/?/?.lua;' .. zbs .. '/lualibs/?.lua;' .. package.path
package.cpath = zbs .. '/bin/?.dll;' .. zbs ..'/bin/clibs54/?.dll;' .. package.cpath
require('mobdebug').start()
```

Linux:
```lua
local zbs = '/path/to/ZeroBraneStudio'
package.path = zbs .. '/lualibs/?/?.lua;' .. zbs .. '/lualibs/?.lua;' .. package.path
package.cpath = zbs .. '/bin/linux/x64/?.dll;' .. zbs ..'/bin/linux/x64/clibs54/?.dll;' .. package.cpath
require('mobdebug').start()
```

macOS:
```lua
local zbs = '/path/to/ZeroBraneStudio.app/Contents/ZeroBraneStudio'
package.path = zbs .. '/lualibs/?/?.lua;' .. zbs .. '/lualibs/?.lua;' .. package.path
package.cpath = zbs .. '/bin/?.dylib;' .. zbs ..'/bin/clibs54/?.dylib;' .. package.cpath
require('mobdebug').start()
```

Save the file.
Some adjustment may be necessary, e.g. if you are not using 64bit Lua 5.4

7. Launch CorsixTH as normal. If everything worked properly the game will freeze and ZeroBrane Studio's output window will say "Debugging session started in ..."

If on CorsixTH launch you get error:
`core.dylib' not valid for use in process: mapping process and mapped file (non-platform) have different Team IDs.` try to run `codesign --remove-signature CorsixTH.app` where `CorsixTH.app` is app you launch.

You can unfreeze game window by press `Project > Continue` and it will continue normal execution.

Consult the documentation for more information.

</details>
<details>
<summary><h2>Using <code>debugger.lua</code> for debugging</h2></summary>

1. Download [debugger.lua](https://raw.githubusercontent.com/slembcke/debugger.lua/refs/heads/master/debugger.lua) from the [repo](https://github.com/slembcke/debugger.lua) and put it in the `../CorsixTH/CorsixTH/Lua` directory (or somewhere else in the lua path).

2. In the `.lua` file you want to break in add `local dbg = require('debugger')` at the top and at the points you want the breakpoint call `dbg()`

3. Now run CorsixTH from a terminal window in command-line mode:

for macOS:

* Open `Terminal.app`. In Terminal:
* Execute command `cd path_to_your_CorsixTH.app`.
* Execute command `cd Contents/MacOS/`.
* Execute command `./CorsixTH`.

4. When your breakpoint is hit you will be prompted in Terminal window e.g.:

```
debugger.lua: Loaded for Lua 5.4
break via dbg() => /home/stephen/projects/CorsixTH/CorsixTH/CorsixTH.lua:36 in chunk at /home/stephen/projects/CorsixTH/CorsixTH/CorsixTH.lua:0
debugger.lua>
```

At this point you can use the commands documented in their [README.md](https://github.com/slembcke/debugger.lua?tab=readme-ov-file#-debugger-commands) or see the list by typing `h[enter]`

If the game closed at this step this mean that something went wrong.

Unlike debuggers that depend on `luasocket` or other C modules, `debugger.lua` is compatible with a statically compiled CorsixTH.
</details>
<details>
<summary><h2>Using The Eclipse LDT plugin's Lua Debugger</h2></summary>

Instructions for setting up Eclipse to debug CorsixTH's Lua scripts when they are executed by Lua 5.3 can be found [here](https://github.com/CorsixTH/CorsixTH/wiki/Setting-Up-Eclipse-(Any-OS)#setup_lua_debugging).

You must have LuaSocket installed: to install it using [LuaRocks](http://luarocks.org/en/Download) use this command:

```
luarocks install luasocket
```

#### Tutorial

1. Make sure that you have Eclipse installed. If not Install Eclipse instruction can be found [here](https://github.com/CorsixTH/CorsixTH/wiki/Setting-Up-Eclipse-(Any-OS)).

2. Copy & paste these statements into debug_script.lua (any CorsixTH Lua script can be debugged):

 ```
 local function doubleNumber(var)
   return var * 2
 end

 print "\nBefore loop.\n"

 for counter_one = 1, 4, 1 do
   print("Counter = " .. counter_one)
   local doubled = doubleNumber(counter_one)
   print("Counter x 2 = " .. doubled)
   print("----------------")
 end
 ```

3. Make the "debug" setting in your CorsixTH configuration file equal true.
4. With your CorsixTH project open in Eclipse start CorsixTH.
5. Set it to not run in fullscreen mode
6. Now in the script editing view for debug_script.lua insert a breakpoint next to the first print statement by double clicking in the grey space left of this statement:

 ![Screenshot of the debug script with the practice statements & breakpoint](http://www.mediafire.com/convkey/4303/kjjim64qqhgqyil6g.jpg)

7. In the Eclipse toolbar there's a debug button with a bug icon, click on the triangle next to it and then in the displayed menu click on "Debug Configurations".
8. Select your CorsixTH debugging configuration and then click on the "Debug" button to start the LDT plugin's Eclipse DBGp server.
9. Now switch your perspective to the "Debug" perspective:

 ![Screenshot of the debugging perspective when the interpreter is running normally.](http://www.mediafire.com/convkey/2677/3cyum66biy62w8c6g.jpg)

10. If the breakpoint statement isn't visible in your script view make it visible along with the statements below it, you can resize views.
11. In CorsixTH press "CTRL + C" to connect CorsixTH to the Eclipse's running DBGp server.

 CorsixTH can be connected to a running DBGp server before the App class & main menu are loaded by starting it
with this startup argument:
 >> --connect-lua-dbgp

 Now that CorsixTH has connected its DBG protocol client to the DBG protocol server your running in Eclipse, its Lua interpreter is ready to be controlled by Eclipse's debugger.
12. Start a new hospital and then press SHIFT + D to run the code in your debug script.

 CorsixTH will freeze because its Lua interpreter is now waiting for you to tell it to continue executing lua statements from the statement you inserted the breakpoint at in your debug script.

13. Display Eclipse:

 ![Screenshot of the debugging perspective](https://www.mediafire.com/convkey/87fb/9rhrdimc85ce8am6g.jpg)

14. Tell CorsixTH's Lua interpreter to execute this statement by pressing F6 in Eclipse. 

 You will now see that this statement has been executed and its text has been printed in Eclipse's Console view.

 Now the interpreter will be waiting at the next statement which is the for loop's control statement.

15. This time execute this statement by pressing F5 to "step into" it. 

 The LDT plugin's Lua debugger doesn't allow loops to be stepped over.

16. Step over (F6) the first print statement because we don't want to step through the print function's statements.
17. Step into (F5) the next statement: 

 ``` 
 local doubled = doubleNumber(counter_one)
 ```

 Now the Lua interpreter will be waiting at the first statement in the doubleNumber() function. 

18. Display the "Variables" view:

 ![Screenshot of the Variables view](https://www.mediafire.com/convkey/a453/ccm80a0e5nyk08s6g.jpg)

 As you can see this function's parameter, named "var", is listed with its current value. 

 If you wanted you could change the value of a variable listed in this view before its used to help you debug a problem.

19. Step into/over this function's return statement.
20. Now step over the two remaining statements in this loop's body.

 Having completed the first iteration of this loop CorsixTH's Lua interpreter will now be waiting back at this loop's control statement where it checks if the loop's end condition has become true after each iteration

21. Let's no longer step through this loop's statements: press F8 to tell the Lua interpreter to resume executing CorsixTH's Lua scripts normally until its next asked to execute a breakpoint statement.

 Breakpoints can be toggled on and off in the "Breakpoints" view.

 To delete a breakpoint in the "Breakpoints" view right click on it and then click on: "Remove" and to remove it from your view of a script you can just double click on it.

22. With CorsixTH running normally again exit it.

 Exiting CorsixTH will also terminate Eclipse's DBGp server. 

 **Terminating a DBGp server in Eclipse which is connected to a CorsixTH DBGp client will also terminate the execution of CorsixTH.**

23. Display Eclipse:

  ![Screenshot of the debugging perspective with a terminated server.](https://www.mediafire.com/convkey/8206/7sjq9lyscu3u8h66g.jpg)

 As you can see the perspective now mentions that the server has been terminated.

 You can relaunch this server by right clicking on "Debugging Engine (idekey = ..." and then clicking on "Relaunch".

#### Breakpoint Conditions

To set a condition for enabling a break point right click on it and then click "Breakpoint Properties": a window will then be displayed which will allow you to set a condition. 

A breakpoint inside the debug script's loop could be enabled when this loop's counter variable equals two by either using a hit count condition or by using this "Use Condition":

```
counter_one == 2
```

#### The "Expressions" View

This view will be available in the "Debug" perspective: its purpose is to allow you to define expressions to be re-evaluated as you step through code:

!["Expressions" View Screenshot](https://www.mediafire.com/convkey/6f37/3p9anqxulxargam6g.jpg)


### Live Code Reloading

A developer mode which dynamically reloads Lua.

See the [github patch](https://gist.github.com/4034387).

Put this in the classes you need to reload data from.
This should also work from parent classes.

#### Example

    function UIBottomPanel:dialogStatus()
      self:reloadFile("dialogs/fullscreen/progress_report.lua")
      self:addDialog(UIProgressReport(self.ui))
    end

This will reload the ProgressReport dialog every time you click the progress report button.

</details>

> [!WARNING]
> Eclipse LDT has not been updated in many years and is no longer recommended by the CorsixTH developers

> [!IMPORTANT]
> Debuggers that depend on luasocket may not work if CorsixTH is compiled statically as is the case of the default linux-vcpkg and all macos CMake presets. If you see errors such as function set_top is not defined you may need to compile CorsixTH with dynamic libs.

<details>
<summary><h2>Using VSCode for Lua Debugging (Linux/WSL2) </h2></summary>

### Prerequisites

This guide was written based on an installation with Ubuntu 24.04 inside WSL2, but it should work the same on any ordinary Linux installation.

You should clone and configure the build of CorsixTH as per the [Linux compilation instructions](https://github.com/CorsixTH/CorsixTH/wiki/How-To-Compile#compilingonlinux) tells you. (or you can use the C/C++ extension of VSCode which autodetects the `CMakePresets.json`, choose `linux-dev` as preset when asked)

- Install the Lua extension to VSCode: https://marketplace.visualstudio.com/items?itemName=sumneko.lua
- Install the Lua MobDebug adapter extension in VSCode: https://marketplace.visualstudio.com/items?itemName=AlexeyMelnichuk.lua-mobdebug
- Install Lua 5.3 interpreter (or what version the actual CorsixTH Linux compilation guide recommends for `liblua`): `sudo apt install lua5.3`
- Install luarocks via it's guide: https://luarocks.org/#quick-start
- Install luasocket with luarocks: `sudo luarocks install luasocket`

### Add debugger hook to CorsixTH source

- Open `CorisxTH/CorisxTH.lua` and add the following on top of the file (change the path where your VSCode extension folder resides, in this example I'm using the remote VSCode server's extension path):

        package.path = '/home/user/.vscode-server/extensions/alexeymelnichuk.lua-mobdebug-0.0.5/lua/?.lua' .. ';' .. package.path
        require('mobdebug').start()

- Open `CorsixTH/Lua/app.lua` and find `App:run()` function, insert the following to the coroutine function's body as the first line:

        require('mobdebug').on()

### Create VSCode run configuration and test

- Switch to the Run & Debug tab in VSCode and create a new "Lua MobDebug: Listen" type debug configuration. <br/>
In the `launch.json` file replace the autogenerated block with the following (don't forget to edit your executable path where the compiled `corsix-th` executable resides):

        {
            "name": "Lua MobDebug: CorsixTH",
            "type": "luaMobDebug",
            "request": "attach",
            "workingDirectory": "${workspaceFolder}",
            "sourceBasePath": "${workspaceFolder}",
            "listenPublicly": false,
            "listenPort": 8172,
            "stopOnEntry": false,
            "sourceEncoding": "UTF-8",
            "executable": "${workspaceFolder}/build/dev/CorsixTH/corsix-th"
        }

- Test your setup, place a breakpoint into `CorsixTH/Lua/room.lua` at `Room:initRoom()`. Launch the debug configuration `Lua MobDebug: CorsixTH` from VSCode's menu. Begin a game and try to place a room. Once you try to move to next step from the blueprint, the game should stop and VSCode will jump to the breakpoint and show the stacktrace.


</details>