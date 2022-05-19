## General
* Update changelog.txt
* Update LICENSE.txt
* Announce first beta date, get buy in from packagers
* Add beta release information to `CorsixTH/com.corsixth.corsixth.metainfo.xml`
* Update `CorsixTH/corsix-th.6`, in particular to point to the new tag for the license
* Increase the `SAVEGAME_VERSION` and add a line to `getVersion` in `CorsixTH/Lua/app.lua` for the new version (include -beta1 for now).
* Commit and push the changes
* Tag and sign the beta. Use the alternative workflow described by [Debian](https://wiki.debian.org/Creating%20signed%20GitHub%20releases).
```
git tag -s v<ver> -m "CorsixTH <ver>" 
```
* Create a draft release page in github for the new tag, attach changelog (ensure prerelease is checked)
* Create sig file for the release and put it on the release page
* Announce to packagers that tag is available
* On previously announced date, publish the release
* Repeat every two weeks for further betas, and finally a release candidate.
* Repeat for final version but do not flag as prerelease - there should be no new changes from the last release candidate EXCEPT the version bumping commits mentioned above.

## Windows Packager
### Before new version is tagged
* Update vcpkg dependencies, submit any non-CorsixTH specific changes upstream
* Copy new vcpkg git hash into `CMake\VcpkgDeps.cmake` replacing the old `VCPKG_COMMIT_SHA`
* Create new build folders for new version x64 and x86
* Create packages for the new builds:
```
mkdir build_<ver>_x64
cd build_<ver>_x64
cmake .. -G "Visual Studio 17 2022" -A x64 -DUSE_VCPKG_DEPS=1
cmake --build . --config RelWithDebInfo

cd ..
mkdir build_<ver>_x86
cd build_<ver>_x86
cmake .. -G "Visual Studio 17 2022" -A Win32 -DUSE_VCPKG_DEPS=1
cmake --build . --config RelWithDebInfo
```
* Smoke test the above builds. You will need to specify `--interpreter=<path to source>/CorsixTH/CorsixTH.lua`
* Push vcpkg changes to CorsixTH repository

### When each new version is tagged
* Perform a clean build
```
cd build_<ver>_x64
cmake --build . --config RelWithDebInfo --clean-first
cd ..
cd build_<ver>_x86
cmake --build . --config RelWithDebInfo --clean-first
```
* Delete everything from "WindowsInstaller\x86" and "WindowsInstaller\x64"
* Copy all `dll`, `exe`, and `lua` files and folders in `build_<ver>_x64\CorsixTH\RelWithDebInfo` to `WindowsInstaller\x64"
* Copy all `dll`, `exe`, and `lua` files and folders in `build_<ver>_x86\CorsixTH\RelWithDebInfo` to `WindowsInstaller\x86"
* Copy the needed visual studio runtime redistributable files into the above locations.
```
cp "C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Redist\MSVC\14.32.31326\x64\Microsoft.VC143.CRT\*.dll" "<corsix_root>\build_<ver>_x64\WindowsInstaller\x64"
cp "C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Redist\MSVC\14.32.31326\x86\Microsoft.VC143.CRT\*.dll" "<corsix_root>\build_<ver>_x64\WindowsInstaller\x86"
```
Note: To determine the appropriate version of the runtime if there are multiple installed, check `CMakeCache.txt` in the build folder.
The same version will be in the CMAKE_AR variable. 
* Edit Win32Script.nsi and set PRODUCT_VERSION to the version being released
* Run NSIS and compile Win32Script.nsi
* Add the resulting CorsixTHInstaller.exe to the release page