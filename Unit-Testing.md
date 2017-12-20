# Unit Testing in CorsixTH
Unit testing provides developers with a mechanism for detecting regressions or new bugs automatically. 
Whenever code is re-factored or developed a new unit test which exercises that code, or validates a bug is fixed, should be added.

These tests are run automatically by the Travis CI job so any failures which are flagged need resolving.

*Note this guide is aimed towards \*nix based development. Additional material for Windows is welcome*

This guide assumes you have successfully built and ran CorsixTH locally ([see](https://github.com/CorsixTH/CorsixTH/wiki/How-To-Compile)).

## Installing busted
CorsixTH uses busted as the testing framework. To install busted locally:

- Install luarocks as the lua package manager. Install as follows on Ubuntu based systems

      sudo apt install luarocks

- Install busted framework

      sudo luarocks install busted

## Running the unit tests

- Navigate into to the Luatest folder within CorsixTH

      cd <build_folder>/CorsixTH/LuaTest

- Run busted within the folder

      busted