# Release Checklist
* Ensure the changelog.txt and LICENSE.txt files are up to date
* Bump the version in CorsixTH/Lua/api_version.lua
* Bump the SAVEGAME_VERSION in CorsixTH/Lua/app.lua
* Add a new version line to App:getVersion in CorsixTH/Lua/app.ua
* Add the release block to CorsixTH/com.corsixth.corsixth.metainfo.xml - validate (appstreamcli validate <file>.xml)
* Bump the release link in CorsixTH/corsix-th.6
* `git commit` and push all of the above changes to CorsixTH organization
* `git tag --sign --annotate -m "<version> release" v<version>` and push the tag
* Draft a new release in GitHub from the tag, and copy the changelog to the description
* Create the release artifacts:

## Source signing file for Debian distros:
```sh
wget https://github.com/CorsixTH/CorsixTH/archive/refs/tags/v<version>.tar.gz
git -C <path_to_clone> archive --format=tar.gz --prefix=CorsixTH-<version>/ -o `pwd`/CorsixTH.tar.gz v<version>
gpg --detach-sign --armor CorsixTH.tar.gz
mv CorsixTH.tar.gz.asc CorsixTH-<version>.tar.gz.sig
gpg --verify CorsixTH-<version>.tar.gz.sig CorsixTH-<version>.tar.gz
```
Finally, assuming it's good, upload the asc file to the release page.

## Windows
* Create Windows Installer: [[How To Create Windows Installer]]
* Create 'portable' zip file, by installing and then zipping the resulting folder. Remove Uninstall.exe from the archive.

## MacOS
[[Compiling for MacOS for distribution purposes]]