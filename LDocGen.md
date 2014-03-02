LDocGen is a documentation generator written for CorsixTH.

### Install dependencies

- luafilesystem (LFS)
- LPeg (Pattern matching library for lua)

Dependencies can be installed with (on linux, at least):

    luarocks install luafilesystem
    luarocks install lpeg

#### Arch-linux

First

    pacman -S luarocks5.1

Then install with luarocks as noted in previous section, where the binary name is luarocks-5.1 instead of luarocks.

### Usage

    cd $root_of_repo/LDocGen
    lua main.lua # or luajit, lua5.1 (as long as it's lua v5.1)

Generated documents can be found in TODO