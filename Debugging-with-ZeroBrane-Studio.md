First install ZeroBrane Studio: instructions and downloads can be found on their [homepage](https://studio.zerobrane.com/).

At that point follow the instructions for [Remote Debugging](https://studio.zerobrane.com/doc-remote-debugging).

### Setting up CorsixTH for Debugging:
Launch ZeroBrane Studio and set the Project directory (Project > Project Directory > Choose...) to your CorsixTH/CorsixTH path. Set the Lua Interpreter to Lua 5.4.

Select Project > Start Debugger Server

Open CorsixTH.lua from the project tree view. At the top of CorsixTH.lua add the following:

Windows/MacOS:
```
local zbs = 'D:/path/to/ZeroBraneStudio'
package.path = zbs .. '/lualibs/?/?.lua;' .. zbs .. '/lualibs/?.lua;' .. package.path
package.cpath = zbs .. '/bin/?.dll;' .. zbs ..'/bin/clibs54/?.dll;' .. package.cpath
require('mobdebug').start()
```

Linux:
```
local zbs = '/path/to/ZeroBraneStudio'
package.path = zbs .. '/lualibs/?/?.lua;' .. zbs .. '/lualibs/?.lua;' .. package.path
package.cpath = zbs .. '/bin/linux/x64/?.dll;' .. zbs ..'/bin/linux/x64/clibs54/?.dll;' .. package.cpath
require('mobdebug').start()
```
**Some adjustment may be necessary, e.g. if you are not using 64bit Lua 5.4**

Save the file and launch CorsixTH as normal. If everything worked properly the game will freeze and ZeroBrane Studio's output window will say "Debugging session started in ..."

Consult the [documentation](https://studio.zerobrane.com/documentation.html) for more information.