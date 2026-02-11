# Unit Testing in CorsixTH
Unit testing provides developers with a mechanism for detecting regressions or new bugs automatically. 
Whenever code is re-factored or developed a new unit test which exercises that code, or validates a bug is fixed, should be added.

These tests are run automatically by the Github Actions workflow so any failures which are flagged need resolving.

*Note this guide is aimed towards \*nix based development. Additional material for Windows is welcome*

This guide assumes you have successfully built and ran CorsixTH locally ([see](https://github.com/CorsixTH/CorsixTH/wiki/How-To-Compile)).

## Installing busted
CorsixTH uses [Busted](https://lunarmodules.github.io/busted/) as the testing framework. To install busted locally:

- Install luarocks as the lua package manager, then install busted and luacheck. Install as follows on Ubuntu based systems

      sudo apt install luarocks
      sudo luarocks install busted
      sudo luarocks install luacheck

- Install on macOS (luarocks can be installed in other ways)

      brew install luarocks
      luarocks install busted
      luarocks install luacheck

## Running the unit tests

- Run busted tests

      busted --verbose --directory=CorsixTH/Luatest

After run you should get output like that (in this case 3 tests got error):

<img width="626" height="59" alt="Screenshot 2026-02-11 at 19 15 29" src="https://github.com/user-attachments/assets/8778f222-b7a8-4a07-b465-e7709d3144e3" />


- Run luacheck tests

      luacheck --quiet --codes --ranges CorsixTH

After run you should get output like that:

<img width="602" height="35" alt="Screenshot 2026-02-11 at 19 19 07" src="https://github.com/user-attachments/assets/fa9c11a1-92ac-4170-b7ca-d0ae3921f088" />



