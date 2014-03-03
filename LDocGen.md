LDocGen is a documentation generator for lua written for CorsixTH.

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

Generated documents can be found in LDocGen/output. There is no index.html, instead open class_hierarchy.html, class_index.html or class_list.html.

### LDocGen syntax

LDocGen looks for reference documentation in comments. It's similar to DoxyGen, but its syntax is more limited. (DoxyGen doesn't support lua.)

Syntax explained by example:

    //! This documents func
    void func();

    void func2(); //!< This documents func2

    //! Description of func3 (There's no distinction between short/long description, as with doxygen)
    void func3();

    //! Also works on variables
    int x;

    //! And classes
    class X {};

    //! Describe func4
    //!param x X coord. When negative
    //!  the function will also peel a banana.
    //!  This is still more info about param x.
    //!param y Y coord
    void func4(int x, int y);