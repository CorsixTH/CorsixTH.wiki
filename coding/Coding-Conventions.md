[C++](#cc-code)<br>
[Lua](#lua-code)<br>
[LDocGen](#ldocgen-syntax)<br>

### C/C++ code
Where it doesn't conflict with this file, the official [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#c-core-guidelines) should be followed.

#### License (C/C++)

Each source file must be MIT licensed, and should have a header along the lines of:

```cpp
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
```

#### clang-tidy and clang-format

Where possible coding guidelines for C++ are enforced through the clang tools clang-tidy and clang-format.

clang-tidy is a C/C++ linter. The warnings should be observed. If one is a false positive then use a `[[clang::suppress]]` attribute to ignore as little code as possible. Include a explanation comment for every suppression.

clang-format applies a consistent format to source files.

CorsixTH uses a recent version of these tools, to find the exact version in use right now look in the [Linux github action](https://github.com/CorsixTH/CorsixTH/blob/master/.github/workflows/Linux.yml).

If you are running a Debian or Ubuntu based system it is easy to obtain specific versions of clang-tidy and clang-format. If the one we are using is not available in your distributions packages you can use packages provided by [LLVM](https://apt.llvm.org/). For other operating systems and distributions there are third party statically compiled binaries [available](https://github.com/muttleyxd/clang-tools-static-binaries/releases). 

#### Formatting/Style

Formatting should follow the [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html). This is enforced through the use of the included `.clang-format` file.

#### Include guards

To prevent preprocessor inclusion loops, each `.h` file should have an include guard immediately after the license header, like the following:
```cpp
#ifndef CORSIX_TH_<filename>_H_
#define CORSIX_TH_<filename>_H_
/* File contents */
#endif // CORSIX_TH_<filename>_H_
```

Where `<filename>` is the name of the file translated to upper-case, and without the `.h` extension.

#### Class & structure naming

Class names should use CamelCase, starting with an upper-case character. Plain old data structures should have lower-case names, with underscores between words, and the `*t` suffix. For example:
```cpp
class SomeComplexClass {
public:
  SomeComplexClass();
  virtual ~SomeComplexClass();
  void method();
private:
  /* members, etc. */
};

struct some_data_container_t {
  int iSomeIntegerValue;
  bool bSomeBoolean;
};
```

#### Variable naming

In the past variable names would start with a type indicator prefix. This is no longer recommended and should be excluded from any new variables.

Variable names should use CamelCase, with the first character being lower-case:
```cpp
int64_t g_someGlobal64BitInteger;
class SomeClass {
  std::vector<int> someIntegers;
  void method() {
    double someLocalFloatingPointVariable;
  }
  static bool someStaticBoolean;
};
```

#### Function naming (C/C++)

Method names should use CamelCase, starting with a lower-case character. Private and protected method names should be prefixed by a single underscore.

Functions intended to be called from Lua should have the `l_` prefix, and then be lower-case and underscore-separated. Functions which are Lua helpers should have the `luaT_` prefix, and then be lower-case. Other functions should either use CamelCase, starting with an upper-case character, or be lower-case and underscore-separated.

### Lua code

#### License (Lua)

Each source file must be MIT licensed, and should have a header along the lines of:
```lua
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
```

#### Indentation, line length, and splitting lines

Code should be indented using 2 spaces, not tabs. Line length is about 80 characters, a little longer is allowed if it looks better.

When a line must be split, end the previous line with an operator. Also, the second and all next lines get 2 x 2 spaces indent to make clear they are continuations of the first line. (1 x 2 spaces indent would not work with an if condition). Some examples:
```lua
local x = 28 + value +
    3 + 4 * self.length
```
```lua
if x > 28 and x < 102 and
    y > 17 then
  z = 1
end
```
The colon operator goes at the start of the line however:
```lua
local newx = self:ui.world
    :getHospital(self)
```


#### Globals

Global variables and global functions should be used sparingly, and must be explicitly declared using `strict_declare_global`. There are several reasons for discouraging the use of globals:
- Typos in variable names can (in most cases) be caught as accesses to non-existent globals
- Local variables are much faster to use compared to globals
- All variables must be defined (using `local` or `strict_declare_global`), preventing cases of variables which were intended to be local, but the local definition forgotten
- The global namespace is kept cleaner

#### Aliasing globals to locals

Invariant global functions and variables which are used a lot in a source file should be aliased at the top of the source file to improve the time it takes to use them. For example:
```lua
local ipairs, _G, table_remove
    = ipairs, _G, table.remove
```
Similarly, packages should be saved to a local variable when they are loaded, for example:
```lua
local TH = require "TH"
```


#### Class naming

Class names should use CamelCase, starting with an upper-case character.

#### Variable & field naming
> camels walk globally, snakes slide locally
>
> -- <cite>Alberth289346</cite>

Global variables should use CamelCase, starting with an upper-case character.

Local variables and table fields should use lower case underscore-separated names (unless they are functions, in which case function-style naming can be used instead). Localising a class for later use (e.g. `SeekRoom`) should also use snake_case in lowercase.

Local variables which need to exist in order to discard parts of a multiple-return-value function, but are never otherwise used, should be given a single underscore as a name.

Class fields which should not be referenced externally should have names beginning with an underscore. A field beginning with an underscore should not be referenced outside of the Class it is defined in. A local field beginning with an underscore represents an unused value and should not be accessed at all.

#### Function naming (Lua)

Function names should use CamelCase. Global function names should begin with an upper-case character, whereas locals and method names should begin with a lower-case character.

Function parameters should use snake_case, in lower case.

Private method names should start with an underscore.

#### Nested Functions

Nested functions are a useful language feature for constructing closures, avoiding code redundancy within a limited scope, for simple callbacks, and for passing specializations to generalized algorithms. However nested functions can detract from the locality and readability of the overall function if they are too large or there are too many of them. Because of this trade off, nested functions should be short (there is no fixed limit, but 10 lines is probably far too long), and used sparingly. They should be defined near to the point of use rather than the top of the function.

Larger nested functions should instead be converted to top level local functions. If closure functionality is needed then a small nested function establishing the closure can be used to call a larger top level local function consisting of the logic.

#### Scope

Variables or functions which do not need to be accessed outside of a given chunk (file) should be declared local in that chunk.

#### Local variables

Local variables within a function should be declared at or as close as possible to their first use.

#### Idioms

The following Lua idioms are noted as being useful in certain situations and being not immediately obvious to those beginning Lua programming.

#### Continue Statements

Lua has no continue statement, using a repeat-until loop is not allowed (though a few exist in the code base). Rewrite the code to eliminate the need for continue (usually by negating the condition).

#### pairs and ipairs

When iterating over tables, `pairs` or `ipairs` should be used in the generic for loop, unless there are good reasons against it (for example, when `table.remove` can be called from the body of an `ipairs`-based loop, or when fields can be added to a table from the body of a `pairs`-based loop).

#### Inline if

If it is convenient to place an if-statement inside an expression, then the following idiom can be used, provided that `value_if_true` is neither nil nor false:
```lua
condition and value_if_true or value_if_false
```
For example:
```lua
y = (x > 3) and 3 or 0
```
Which is equivalent to:
```lua
if x > 3 then
  y = 3
else
  y = 0
end
```

#### Bracketless function calls

While Lua allows function calls without using parenthesis in some cases, for clarity and consistency CorsixTH always uses parentheses with function calls. Some examples are:
```lua
print "Hello World"          -- Wrong
print("Hello World")

table.concat {"a", "b", "c"} -- Wrong
table.concat({"a", "b", "c"})
```

There is one exception. We normally write 'class "ClassName' without parenthesis:
```lua
class "Hospital"
```

#### Luacheck

Luacheck is a Lua linter. Its warnings are a useful development aid and should be followed. Intentional errors can be ignored with a comment such as the following, which ends the line of the offending code and includes a reason. Do not add filewide ignores in .luacheckrc.
```lua
-- luacheck: ignore 212 keep args from parent class
 ```

### Automatic Document Generation

LDocGen is a documentation generator for lua written for CorsixTH.

#### Install dependencies

- luafilesystem (LFS)
- LPeg (Pattern matching library for lua)

Dependencies can be installed with (on linux, at least):
```sh
luarocks install luafilesystem
luarocks install lpeg
```
#### Arch-linux

Install luarocks for lua 5.2 as LDocGen will be ran with lua v5.2
```sh
pacman -S lua luarocks
```

#### LDocGen syntax

LDocGen is similar to DoxyGen, though more limited. (DoxyGen doesn't support lua.)

Syntax explained by example:
```lua
--! Optional short description of func3.
--! Longer description of the function, which may
-- span several lines, without leading exclamation mark.
function func3();

--! Supports the class construct used in CorsixTH
class "GameUI" (UI);

--! Describe func4
--!param x (integer) X coord. When negative
--!  the function will also peel a banana.
--!  This is still more info about param x.
--!param y (integer) Y coord
--!return (integer) A glorious number derived from x, y
--!example
--! retval = func(1, 3)
function func4(x, y);
```

#### Installation of DoxyGen

Required packages:

- DoxyGen

#### Linux

Install the `doxygen` package with your package manager.

#### Usage

```sh
cd $repo_root
cmake .
make doc
```

Output can be found in `$repo_root/doc`