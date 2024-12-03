# Adding new end game criteria
The minimum requirement for a new criterion is the local_criteria_variable in endconditions.lua and both of the english.lua sections. The value of the criteria must be directly comparable by Lua. If using numbers, it must be a whole number in the level file. The value can be modified for display in the progress report (e.g. divided by 100), and added to by the strings (e.g. percentage signs).

## endconditions.lua
 The `local_criteria_variable` (L25) is the list used to interpret the level file.  
 Icons and icon_files can be chosen from the Sprite Viewer
 Field | Required | Purpose | Example
 ----|----|---|---
 name | Yes | Internal name, not displayed | staff_happiness
 icon | Yes | Icon number in the sprite table | 3
 icon_file | No | A loaded sprite table in progress_report.lua, defaults to QData/Rep02V | MPointer
 formats | No | The display format in the progress report | 3
 two_tooltips | No | Tells the progress report to use separate over and under tooltips | true
 comment | No | Give necessary information to others reading this table | Value represents the hospital's value

When put together, it can look like this: `{name = "staff_happiness", icon = 16, icon_file = "MPointer", formats = 2, two_tooltips = true}, -- comment`

The `get_custom_criteria` (L41) table holds functions to read current criteria values that aren't directly read from a hospital attribute of that name. These functions will take precedence over the hospital attribute if both exist. It should take a parameter named hospital, and return the value. For example, to measure the cash balance minus the loan would be: `balance = function(hospital) return hospital.balance - hospital.loan end,`. Some ideas, e.g. staff retention, can't be done purely in this measure function and need broader changes.

## english.lua
 The information.level_lost (L781) string tells the player why they lost the level, in the past tense. This is the whole number, not changed by the display format in the progress report.  
 The tooltip.status (L984) string, in the future tense, is used by the progress report to give helpful detail. The number put in this string is affected by the display format. If this criterion set two_tooltips as true in endconditions.lua, it should be two strings in over/under tables, otherwise just one in the status table.

## progress_report.lua
 A new icon_file if needed (L43)
  Add a new line to the table with the folder and filename relative to HOSP. True and palette are needed if you used complex mode in Sprite Viewer
  `Rep02V = gfx:loadSpriteTable("QData", "Rep02V", true, palette)`
 A new display format if needed (L75)
  The number returned by the criteria's function in the get_custom_variable may need to be changed for display, eg divide by 1000.

## example.level
 The number in the local_criteria_variable, description, range
 7 Average staff happiness (0-100)
 8 Average patient happiness (0-100)
#win_criteria[0].Criteria.MaxMin.Value.Group.Bound 7 1 70 1 50
#lose_criteria[0].Criteria.MaxMin.Value.Group.Bound 8 0 30 2 50
