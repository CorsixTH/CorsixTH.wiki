# Release Checklist
* Ensure the changelog.txt and LICENSE.txt files are up to date
* Cut a release branch: release/<version>
* Add a new version line to App:getVersion in CorsixTH/Lua/app.ua
* Add the release line to CorsixTH/com.corsixth.corsixth.metainfo.xml
* Bump the release link in CorsixTH/corsix-th.6
* `git commit` and push all of the above changes
* `tag --sign --annotate --message="<version> release" v<version>` and push the tag
* Draft a new release in GitHub from the tag, and copy the changelog to the description
* Create the release artifacts:

## Sig file for Debian distros:
```sh
wget https://github.com/CorsixTH/CorsixTH/archive/v<version>.tar.gz
git -C <path_to_clone> archive --format=tar.gz --prefix=CorsixTH-<version>/ -o `pwd`/CorsixTH.tar.gz v<version>
gpg --detach-sign CorsixTH.tar.gz
mv CorsixTH.tar.gz.sig v<version>.tar.gz.sig
gpg --verify v0.65-beta1.tar.gz.sig v0.65-beta1.tar.gz
```
Finally, assuming it's good, upload the sig file to the release page.

## Windows
[[How To Create Windows Installer]]

## MacOS
[[Compiling for MacOS for distribution purposes]]