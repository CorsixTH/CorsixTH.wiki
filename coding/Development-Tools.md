### Tools for development and debugging

<wiki:toc />

#### Developer mode

A developer mode which dynamically reloads Lua.

See the [github patch](https://gist.github.com/4034387).

Put this in whatever classes you need to reload data from
This should also work from parent classes.

##### Example

_function UIBottomPanel:dialogStatus()
  self:reloadFile("dialogs/fullscreen/progress_report.lua")
  self:addDialog(UIProgressReport(self.ui))
end_

This will reload the ProgressReport dialog every time you click the progress report button.