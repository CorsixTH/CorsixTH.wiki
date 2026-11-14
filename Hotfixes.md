Hotfixes should be highly avoided in CorsixTH. However, there may be times where a bug not caught before release has such a significant impact it requires addressing.

It is useful to refer to [[New-Releases]] as it contains an overarching view of our release process.

### Identifying bugs for a hotfix
1. Make sure an issue exists for the bug.
2. Discuss with the developers the bug and the impact it will have on playing the game.
    - If the bug can be worked around or rarely encountered a hotfix is likely not necessary.
    - If the bug was found near the end of a release cycle (usually less than 6 weeks), can it wait until the release?
3. If agreed the issue should be marked as ``P1 Critical`` to denote an urgent fix.

### Creating the hotfix
Note: Multiple patches may be bundled as a single hotfix, across several PRs.\
It is important to establish what broke in the code and work the proper solution. Then, check if the hotfix can be applied in the same manner. In most cases, this is likely the case.

CorsixTH, on release, assigns 10 savegame versions for hotfixes. These are expected to be enough until the next release. Each hotfix, regardless of the number of afterloads, must use the same savegame version number.

Once these steps are done, make a Pull Request targeting the current release branch (not master).

### Finalisation
Add an entry to the `release_table` once hotfix(es) are finalised e.g `0.70.1` with the savegame version used. Additionally, follow updating of other files as mentioned in [[Cutting a version]]. Stage the release and inform relevant packaging channels as necessary.


### Applying the permanent solution
Once a hotfix goes live, the release branch should be merged into master. If there are additional, more permanent fixes to be applied, complete them as regular PRs against master.