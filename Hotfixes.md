Hotfixes should be highly avoided in CorsixTH. However, there may be times where a bug not caught before release has such a significant impact it requires addressing.

### Identifying bugs for a hotfix
1. Make sure an issue exists for the bug.
2. Discuss with the developers the bug and the impact it will have on playing the game.
    - If the bug can be worked around or rarely encountered a hotfix is likely not necessary.
    - If the bug was found near the end of a release cycle, can it wait until the release?
3. If approved the issue should be marked as ``P1 Critical`` to denote an urgent fix.

### Creating the hotfix
It is important to establish what broke in the code and work the proper solution. Then, check if the hotfix can be applied in the same manner.\
**Note: Hotfixes do not follow regular ``SAVEGAME_VERSION`` checks and instead should follow their own numbering.**

#### Use the following templates for the hotfix.
Replace `xxx` with the class the hotfix is applied to\
Replace `Y` with the hotfix number for the release (starting at 1)\
Assign the affected class (e.g. `Map:Map()`) with a flag for this hotfix: ``self.hotfixY = true``\
Hotfix function (inserted above xxx:afterLoad(old, new))
```lua
--! Apply a hotfix to this save.
--!param num (int) the hotfix number
--!param issue (int) the issue number
function xxx:applyHotfix(num, issue)
  assert((num and issue), "Hotfix parameters given are undefined!")
  if num == Y then
    -- Put hotfix code here
    self.hotfixY = true
    local string = "Game successfully patched with hotfix " .. num .. " (Issue #" .. issue .. ")"
    self.app.world:gameLog(string)
  else
    local string = "Hotfix " .. num .. " not found. The game may result in unexpected behavior."
    self.app.world:gameLog(string)
  end
end
```
Add the following to `afterLoad(old, new)` -- `i` is the relevant issue number of github.
```lua
  -- Comment, if desired
  if not self.hotfixY then
    self:applyHotfix(Y, i)
  end
```
Remember to adjust the version number in `App:getVersion()` e.g. `0.65` to `0.65.Y` and finally add an entry to `changelog.txt`.

Once these steps are done, make a Pull Request targeting the current release branch (not master).

### Applying the permanent solution
Make your fixes on the master branch too as your normally would. However, in your ``afterLoad`` make sure you delete the hotfix parameter for next release:\
``self.hotfixY = nil``\
You also need to delete the `applyHotfix` function; or at the least delete the specific hotfix from it.