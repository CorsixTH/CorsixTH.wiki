# Release Checklist
* Ensure the changelog.txt and LICENSE.txt files are up to date
* Announce first beta date, get buy in from packagers
* Bump the version in CorsixTH/Lua/api_version.lua
* Bump the SAVEGAME_VERSION in CorsixTH/Lua/app.lua
* Add a new version line to App:getVersion in CorsixTH/Lua/app.ua
* Add the release block to CorsixTH/com.corsixth.corsixth.metainfo.xml - validate (appstreamcli validate <file>.xml)
* Bump the release link in CorsixTH/corsix-th.6
* `git commit` and push all of the above changes to CorsixTH organization
* `git tag --sign --annotate -m "<version> release" v<version>` and push the tag
* Draft a new release in GitHub from the tag, and copy the changelog to the description
* Announce to the packagers that the tag and draft page are available and they can upload their assets.
* Create and attach the release artifacts
  - Debian asc file
  - Windows Installer
  - Windows Portable Zip
  - MacOS DMG
  - Flatpak (not attached)
* Publish the release

## Source signing file for Debian distros (asc file):
```sh
wget https://github.com/CorsixTH/CorsixTH/archive/refs/tags/v<version>.tar.gz
git -C <path_to_clone> archive --format=tar.gz --prefix=CorsixTH-<version>/ -o `pwd`/CorsixTH.tar.gz v<version>
gpg --detach-sign --armor CorsixTH.tar.gz
mv CorsixTH.tar.gz.asc CorsixTH-<version>.tar.gz.sig
gpg --verify CorsixTH-<version>.tar.gz.sig CorsixTH-<version>.tar.gz
```

## Windows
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
* Create 'portable' zip file, by installing and then zipping the resulting folder. Remove Uninstall.exe from the archive.

### See Also:
[[How To Create Windows Installer]]

## MacOS
[[Compiling for MacOS for distribution purposes]]