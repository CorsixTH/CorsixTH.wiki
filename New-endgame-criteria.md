# Adding new end game criteria
The minimum requirement for a new criterion is to add a line to the local_criteria_variable table in endconditions.lua and to both of the tables in english.lua detailed below. The value of the criteria must be directly comparable by Lua. If using numbers, it must be a whole number in the level file. The value can be modified for display in the progress report (e.g. divided by 100), and added to by the strings (e.g. percentage signs).  
The four sections below are the four files that may be edited in adding criteria.

## endconditions.lua
 The `local_criteria_variable` (L25) is the list used to interpret the level file.  
 Icons and icon_files can be chosen from the Sprite Viewer
 Field | Required | Purpose | Example
 ---|---|---|---
 name | Yes | Internal name, not displayed | staff_happiness
 icon | Yes | Icon number in the sprite table | 3
 icon_file | No | A loaded sprite table in progress_report.lua, defaults to QData/Rep02V | MPointer
 formats | No | The display format in the progress report | 3
 two_tooltips | No | Tells the progress report to use separate over and under tooltips | true
 comment | No | Give necessary information to others reading this table | Value represents the hospital's value

When put together, it can look like this: `{name = "staff_happiness", icon = 16, icon_file = "MPointer", formats = 2, two_tooltips = true}, -- comment`

The `get_custom_criteria` (L41) table holds functions to read current criteria values that aren't directly read from a hospital attribute of that name. These functions will take precedence over the hospital attribute if both exist. It should take a parameter named hospital, and return the value. For example, to measure the cash balance minus the loan would be: `balance = function(hospital) return hospital.balance - hospital.loan end,`. Some ideas, e.g. staff retention, can't be done purely in this measure function and need broader changes. Note: take care over a difference in the comparisons made in checking if a game has been won or lost. Win criteria are met when the hospital meets or exceeds the goal, but lose criteria must be exceeded. If a lose goal should be met sooner, add a small number (eg 0.001) in this function, so that the comparison will perform as planned (eg 5.001 > 5).

## english.lua
 The information.level_lost (L781) string tells the player why they lost the level, in the past tense. This is the whole number, not changed by the display format in the progress report.  
 The tooltip.status (L984) string, in the future tense, is used by the progress report to give helpful detail. The number put in this string is affected by the display format. If this criterion set two_tooltips as true in endconditions.lua, it should be two strings in over/under tables, otherwise just one in the status table, in a field using the internal name set above.

## progress_report.lua
 A new icon_file (L43) is needed if the value given in the local_criteria_variable is new.  Add a new line to the table with the folder and filename relative to HOSP. True and palette are needed if you used complex mode in Sprite Viewer. For example - `Rep02V = gfx:loadSpriteTable("QData", "Rep02V", true, palette)`.  
 A new display format (L75) is needed if the criteria value (returned by the criteria's function in the get_custom_variable or the hospital attribute) needs to be changed for display, e.g. divide by 100 to show two decimal points of precision.

## example.level
Under the "Winning and Losing Conditions" heading near the end of the file, add an example end condition. The comment (which has no prefix) should have the number in the local_criteria_variable, description and range. The criteria setting (with a hash prefix) may be a plausible level end.
```
7 Average staff happiness (0-100)
8 Average patient happiness (0-100)
#win_criteria[0].Criteria.MaxMin.Value.Group.Bound 7 1 70 1 50
#lose_criteria[0].Criteria.MaxMin.Value.Group.Bound 8 0 30 2 50
```
