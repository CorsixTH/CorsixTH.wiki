Note: This is a draft, doxygen hasn't been added yet

### Installation

Required packages:

- DoxyGen
- DoxyGen::Lua from cpan

#### Linux

Install the `doxygen` package with your package manager.

Install Doxygen::Lua like so:

        cpan DoxyGen::Lua   

If this is your first time running cpan, it will ask you to configure, be sure to select 'sudo' during configuration instead of 'local::lib', use the defaults for the other settings.

#### Windows

Install doxygen.

Install DoxyGen::Lua from cpan by following instructions [here](http://www.cpan.org/modules/INSTALL.html).

### Usage

    cd $repo_root
    cmake .
    make doc

Output can be found in `$repo_root/doc`