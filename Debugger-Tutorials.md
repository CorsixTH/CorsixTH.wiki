## Lua Debuggers

### Developer mode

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

### Using The Eclipse LDT plugin's Lua Debugger

Instructions for setting up Eclipse to debug CorsixTH's Lua scripts when they are executed by Lua 5.3 can be found [here](https://github.com/CorsixTH/CorsixTH/wiki/Setting-Up-Eclipse-(Any-OS)#setup_lua_debugging).

You must have LuaSocket installed: to install it using [LuaRocks](http://luarocks.org/en/Download) use this command:

```
luarocks install luasocket
```

#### Tutorial

1. Copy & paste these statements into debug_script.lua (any CorsixTH Lua script can be debugged):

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

1. Make the "debug" setting in your CorsixTH configuration file equal true.
1. With your CorsixTH project open in Eclipse start CorsixTH.
1. Set it to not run in fullscreen mode
1. Now in the script editing view for debug_script.lua insert a breakpoint next to the first print statement by double clicking in the grey space left of this statement:

 ![Screenshot of the debug script with the practice statements & breakpoint](http://www.mediafire.com/convkey/4303/kjjim64qqhgqyil6g.jpg)

1. In the Eclipse toolbar there's a debug button with a bug icon, click on the triangle next to it and then in the displayed menu click on "Debug Configurations".
1. Select your CorsixTH debugging configuration and then click on the "Debug" button to start the LDT plugin's Eclipse DBGp server.
1. Now switch your perspective to the "Debug" perspective:

 ![Screenshot of the debugging perspective when the interpreter is running normally.](http://www.mediafire.com/convkey/2677/3cyum66biy62w8c6g.jpg)

1. If the breakpoint statement isn't visible in your script view make it visible along with the statements below it, you can resize views.
1. In CorsixTH press "CTRL + C" to connect CorsixTH to the Eclipse's running DBGp server.

 CorsixTH can be connected to a running DBGp server before the App class & main menu are loaded by starting it
with this startup argument:
 >> --connect-lua-dbgp

 Now that CorsixTH has connected its DBG protocol client to the DBG protocol server your running in Eclipse, its Lua interpreter is ready to be controlled by Eclipse's debugger.
1. Start a new hospital and then press SHIFT + D to run the code in your debug script.

 CorsixTH will freeze because its Lua interpreter is now waiting for you to tell it to continue executing lua statements from the statement you inserted the breakpoint at in your debug script.

9. Display Eclipse:

 ![Screenshot of the debugging perspective](https://www.mediafire.com/convkey/87fb/9rhrdimc85ce8am6g.jpg)

10. Tell CorsixTH's Lua interpreter to execute this statement by pressing F6 in Eclipse. 

 You will now see that this statement has been executed and its text has been printed in Eclipse's Console view.

 Now the interpreter will be waiting at the next statement which is the for loop's control statement.

11. This time execute this statement by pressing F5 to "step into" it. 

 The LDT plugin's Lua debugger doesn't allow loops to be stepped over.

12. Step over (F6) the first print statement because we don't want to step through the print function's statements.
13. Step into (F5) the next statement: 

 ``` 
 local doubled = doubleNumber(counter_one)
 ```

 Now the Lua interpreter will be waiting at the first statement in the doubleNumber() function. 

14. Display the "Variables" view:

 ![Screenshot of the Variables view](https://www.mediafire.com/convkey/a453/ccm80a0e5nyk08s6g.jpg)

 As you can see this function's parameter, named "var", is listed with its current value. 

 If you wanted you could change the value of a variable listed in this view before its used to help you debug a problem.

15. Step into/over this function's return statement.
16. Now step over the two remaining statements in this loop's body.

 Having completed the first iteration of this loop CorsixTH's Lua interpreter will now be waiting back at this loop's control statement where it checks if the loop's end condition has become true after each iteration

17. Let's no longer step through this loop's statements: press F8 to tell the Lua interpreter to resume executing CorsixTH's Lua scripts normally until its next asked to execute a breakpoint statement.

 Breakpoints can be toggled on and off in the "Breakpoints" view.

 To delete a breakpoint in the "Breakpoints" view right click on it and then click on: "Remove" and to remove it from your view of a script you can just double click on it.

18. With CorsixTH running normally again exit it.

 Exiting CorsixTH will also terminate Eclipse's DBGp server. 

 **Terminating a DBGp server in Eclipse which is connected to a CorsixTH DBGp client will also terminate the execution of CorsixTH.**

19. Display Eclipse:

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