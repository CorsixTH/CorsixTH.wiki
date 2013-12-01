I started this page to explain the things that I am discovering while I study the code. This is the first time I work using Lua, and I am not native English speaker, I will be greatful for every correction that you will make me.

I let here two websites that helped me to start with Lua.

1º http://www.lua.org/pil/contents.html#P1 this website is a tutorial, and it have a part dedicated to C API

2º http://pgl.yoyo.org/luai/i/_ this website has an explanation for most of the functions.

Well, the executable call to CorsixTH/SrcUnshared/main.cpp

int main(int argc, char** argv){...}

The first thing which we see, it is a struct made to check if the computer have the correct Lua version.

```
struct compile_time_lua_check
    {
       // Lua 5.1, not 5.0, is required
        int lua_5_point_1_required[LUA_VERSION_NUM >= 501 ? 1 : -1];
       // Lua numbers must be doubles so that the mantissa has at least
       // 32 bits (floats only have 24 bits)
        int number_is_double[types_equal<lua_Number, double>::result];
    };
```

After this, we can see different functions to initialize Lua.

```
    bool bRun = true;

    while(bRun)
    {
        lua_State *L = NULL;

        L = luaL_newstate(); // create the lua stack.
        if(L == NULL)
        {
            fprintf(stderr, "Fatal error starting CorsixTH: "
                "Cannot open Lua state.\n");
            return 0;
        }
        lua_atpanic(L, CorsixTH_lua_panic); // it says to Lua, which function have to call if there is an error
        luaL_openlibs(L); // open different Lua librarys.
        lua_settop(L, 0); // initialize the stack.
        lua_pushcfunction(L, CorsixTH_lua_stacktrace);
        lua_pushcfunction(L, CorsixTH_lua_main); // it pushes both function to the stack.

        // Move command line parameters onto the Lua stack
        lua_checkstack(L, argc); //checking if there are space enough
        for(int i = 0; i < argc; ++i)
        {
            lua_pushstring(L, argv[i]);
        }


        // Stack representation [1] = CorsixTH_lua_stacktrace; [2] = CorsixTH_lua_main; [3] = ./CorsixTH

        //call CorsixTH_lua_main with every parameter.
        if(lua_pcall(L, argc, 0, 1) != 0)
        {
            const char* err = lua_tostring(L, -1);
            if(err != NULL)
            {
                fprintf(stderr, "%s\n", err);
            }
            else
            {
                fprintf(stderr, "An error has occured in CorsixTH:\n"
                    "Uncaught non-string Lua error\n");
            }
            lua_pushcfunction(L, Bootstrap_lua_error_report);
            lua_insert(L, -2);
            if(lua_pcall(L, 1, 0, 0) != 0)
            {
                fprintf(stderr, "%s\n", lua_tostring(L, -1));
            }
        }
```

CorsixTH_lua_main_no_eval(L) checks the lua version, clean the registry, loads LuaJIT if it is in the system, loads more functions. And at the end if you passed "--interpreter="filename.lua" as an argument by command line, prepares that file to be called, else prepares CorsixTH.lua and finally return the stack size.

```
int CorsixTH_lua_main(lua_State *L)
{
    lua_call(L, CorsixTH_lua_main_no_eval(L) - 1, LUA_MULTRET);//call the function with all arguments passed to main, -1 because is counting the fuction which we are going to call
    return lua_gettop(L);
}
```
Then lua_call execute the prepared file.






