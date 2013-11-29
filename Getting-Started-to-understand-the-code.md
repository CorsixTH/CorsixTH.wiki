I started this page to explain the things that I am discovering while I study the code. This is the first time I work using Lua, and I am not native English speaker, I will be greatful for every correction that you will make me.

I let here two websites that helped me to start with Lua.

1º http://www.lua.org/pil/contents.html#P1 this website is a tutorial, and it have a part dedicated to C API

2º http://pgl.yoyo.org/luai/i/_ this website has an explanation for most of the functions.

Well, the executable call to CorsixTH/SrcUnshared/main.cpp

int main(int argc, char** argv){...}

The first thing which we see, it is a struct to check if the computer have the correct Lua version.

After this, we can see different functions to initialize Lua.

luaL_newstate(); // create the lua stack.
lua_atpanic(L, CorsixTH_lua_panic) // it say to Lua, which function have to call if there is an error
luaL_openlibs(L); // open differents Lua librarys.
lua_settop(L,0); // initialize the stack.
lua_pushcfunction(L, CorsixTH_lua_stacktrace);
lua_pushcfunction(L, CorsixTH_lua_main); //both function push a function to the stack.

lua_checkstack(L,argc) // check if there are space in the stack for the arguments from main, because now we are going to give all this arguments to Lua.
 





