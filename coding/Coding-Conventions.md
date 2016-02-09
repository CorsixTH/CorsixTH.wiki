### All code

#### Line widths

Where it makes sense, lines should be broken to avoid having more than 80 characters on a line.

### C/C++ code

#### License (C/C++)

Each source file must be MIT licensed, and should have a header along the lines of:

    /*
    Copyright (c) <year> <forename> "<nickname>" <surname>
    
    Permission is hereby granted, free of charge, to any person obtaining a copy of
    this software and associated documentation files (the "Software"), to deal in
    the Software without restriction, including without limitation the rights to
    use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies
    of the Software, and to permit persons to whom the Software is furnished to do
    so, subject to the following conditions:
    
    The above copyright notice and this permission notice shall be included in all
    copies or substantial portions of the Software.
    
    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
    IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
    FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
    AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
    LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
    OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
    SOFTWARE.
    */

#### Indentation (C/C++)

Code should be indented using 4 spaces, not tabs. Braces for control statements should go on their own line, with indentation equal to that of the control statement:

    do_something();
    if(some_var)
    {
        do_another_thing();
        do_third_thing();
    }
    do_final_thing();

#### Include guards

To prevent preprocessor inclusion loops, each `.h` file should have an include guard immediately after the license header, like the following:

    #ifndef CORSIX_TH_<filename>_H_
    #define CORSIX_TH_<filename>_H_
    /* File contents */
    #endif // CORSIX_TH_<filename>_H_

Where `<filename>` is the name of the file translated to upper-case, and without the `.h` extension.

#### Class & structure naming

Class names should use CamelCase, starting with an upper-case character. Plain old data structures should have lower-case names, with underscores between words, and the `*t` suffix. For example:

    class SomeComplexClass
    {
    public:
        SomeComplexClass();
        virtual ~SomeComplexClass();
        void method();
    protected:
        /* members, etc. */
    };
    
    struct some_data_container_t
    {
        int iSomeIntegerValue;
        bool bSomeBoolean;
    };

#### Variable naming

All variables, with the exception of local variables, should have a prefix on their name giving their scope:


  **Variable Scope** | **Prefix**
  -------------------|-----------
  Global | `g*`
  Local | (none)
  Class Member | `m_`
  Class Static Member | `ms_`
  Struct Member | (none)

*Note: In the past variable names would start with a type indicator prefix. This is no longer recommended and should be excluded from any new variables. Old variables will be left alone unless they otherwise need to be refactored*

After the prefixes, variable names should use CamelCase, with the first character being lower-case:

    int64_t g_someGlobal64BitInteger;
    class SomeClass
    {
        std::vector<int> m_someIntegers;
        void method()
        {
            double someLocalFloatingPointVariable;
        }
        static bool ms_someStaticBoolean;
    };

#### Function naming (C/C++)

Method names should use CamelCase, starting with a lower-case character. Private and protected method names should be prefixed by a single underscore.

Functions intended to be called from Lua should have the `l_` prefix, and then be lower-case and underscore-separated. Functions which are Lua helpers should have the `luaT_` prefix, and then be lower-case. Other functions should either use CamelCase, starting with an upper-case character, or be lower-case and underscore-separated.

### Lua code

#### License (Lua)

Each source file must be MIT licensed, and should have a header along the lines of:

    --[[ Copyright (c) <year> <forename> "<nickname>" <surname>
    
    Permission is hereby granted, free of charge, to any person obtaining a copy of
    this software and associated documentation files (the "Software"), to deal in
    the Software without restriction, including without limitation the rights to
    use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies
    of the Software, and to permit persons to whom the Software is furnished to do
    so, subject to the following conditions:
    
    The above copyright notice and this permission notice shall be included in all
    copies or substantial portions of the Software.
    
    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
    IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
    FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
    AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
    LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
    OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
    SOFTWARE. --]]

#### Indentation, line length, and splitting lines

Code should be indented using 2 spaces, not tabs. Line length is about 80 characters, a little longer is allowed if it looks better.

When a line must be split, end the previous line with an operator. Also, the second and all next lines get 2 x 2 spaces indent to make clear they are continuations of the first line. (1 x 2 spaces indent would not work with an if condition). Some examples

    local x = 28 + value +
        3 + 4 * self.length

    if x > 28 and x < 102 and
        y > 17 then
      z = 1
    end

The colon operator goes at the start of the line however

    local newx = self:ui.world
        :getHospital(self)

#### Globals

Global variables and global functions should be used sparingly, and must be explicitly declared using `strict_declare_global`. There are several reasons for discouraging the use of globals:
- Typos in variable names can (in most cases) be caught as accesses to non-existent globals
- Local variables are much faster to use compared to globals
- All variables must be defined (using `local` or `strict_declare_global`), preventing cases of variables which were intended to be local, but the local definition forgotten
- The global namespace is kept cleaner

#### Aliasing globals to locals

Invariant global functions and variables which are used a lot in a source file should be aliased at the top of the source file to improve the time it takes to use them. For example:

    local ipairs, _G, table_remove
        = ipairs, _G, table.remove

Similarly, packages should be saved to a local variable when they are loaded, for example:

    local TH = require "TH"

#### Class naming

Class names should use CamelCase, starting with an upper-case character.

#### Variable & field naming

Global variables should use CamelCase, starting with an upper-case character.

Local variables and table fields should use lower case underscore-separated names (unless they are functions, in which case function-style naming can be used instead).

Local variables which need to exist in order to discard parts of a multiple-return-value function, but are never otherwise used, should be given a single underscore as a name.

#### Function naming (Lua)

Function names should use CamelCase. Global function names should begin with an upper-case character, whereas locals and method names should begin with a lower-case character.

#### Idioms

The following Lua idioms are noted as being useful in certain situations and being not immediately obvious to those beginning Lua programming.

#### Continue Statements

Lua has no continue statement, using a repeat-until loop is not allowed (though a few exist in the code base). Rewrite the code to eliminate the need for continue (usually by negating the condition).

#### pairs and ipairs

When iterating over tables, `pairs` or `ipairs` should be used in the generic for loop, unless there are good reasons against it (for example, when `table.remove` can be called from the body of an `ipairs`-based loop, or when fields can be added to a table from the body of a `pairs`-based loop).

#### Inline if

If it is convenient to place an if-statement inside an expression, then the following idiom can be used, provided that `value_if_true` is neither nil nor false:

    condition and value_if_true or value_if_false

for example

    y = (x > 3) and 3 or 0

which is equivalent to

    if x > 3 then
      y = 3
    else
      y = 0
    end

#### Bracketless function calls

While Lua allows function calls without using parenthesis in some cases, for clarity and consistency CorsixTH always uses parentheses with function calls. Some examples are

    print "Hello World"          -- Wrong
    print("Hello World")

    table.concat {"a", "b", "c"} -- Wrong
    table.concat({"a", "b", "c"})


There are a few exceptions, declaration-like short statements that are normally at the top of the file

    require "TH"
    dofile "hospital"

### Automatic Document Generation

LDocGen is a documentation generator for lua written for CorsixTH.

#### Install dependencies

- luafilesystem (LFS)
- LPeg (Pattern matching library for lua)

Dependencies can be installed with (on linux, at least):

    luarocks install luafilesystem
    luarocks install lpeg

#### Arch-linux

Install luarocks for lua 5.2 as LDocGen will be ran with lua v5.2

    pacman -S lua luarocks


#### LDocGen syntax

LDocGen is similar to DoxyGen, though more limited. (DoxyGen doesn't support lua.)

Syntax explained by example:

    --! Description of func3 (There's no distinction between short/long description)
    --! Continuation of description
    function func3();

    --! Supports the class construct used in CorsixTH
    class "GameUI" (UI);

    //! Describe func4
    //!param x (integer) X coord. When negative
    //!  the function will also peel a banana.
    //!  This is still more info about param x.
    //!param y (integer) Y coord
    //!return (integer) A glorious number derived from x, y
    //!example
    //! retval = func(1, 3)
    function func4(x, y);

#### Installation of DoxyGen

Required packages:

- DoxyGen

#### Linux

Install the `doxygen` package with your package manager.

#### Usage

    cd $repo_root
    cmake .
    make doc

Output can be found in `$repo_root/doc`