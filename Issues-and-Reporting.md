## For users

Reporting bugs in CorsixTH helps us be better informed of things going wrong that may have otherwise been missed. Before reporting an issue, make sure to check the following:

1. Are you playing on the latest stable release of the game? You can find the latest release [here](https://github.com/CorsixTH/CorsixTH/releases)
2. Is the are you playing with a recent savegame? (e.g. you started a new campaign in the current or recent release of the game)
3. Are you using a supported (paid for or demo) version of the original game from CD/ISO, GOG, or Origin?
4. Have you searched the issues page to see if it is already reported?

If you believe you have done these then proceed to report an issue. If you are unsure, report it as advice can always be given.

### Filling out a bug report
The issue template is set out to collect all the data needed to assist in investigation. Fill it out as much as possible.

**Describe the issue**\
Here be as informative as possible about what has gone wrong. If possible, try to detail what you were doing at the time of the error and/or shortly before it.

**Steps to reproduce**\
Break down the actions you did to get the issue. It can help if you are able to reproduce the issue on reloading the game. If you don't know what steps produce the error, simply provide details about what to focus on in a savegame (see below).

**Save game**\
This is one of the most important parts of reporting an issue. Having a savegame just before the error occurs can help greatly. CosixTH automatically makes autosaves every month of your game. Usually the most recent autosave will be sufficient enough to capture what happens up to the error. Sometimes a save after the event (if it doesn't crash the game) can also be helpful.

Savegame files aren't supported directly as uploads on GitHub, so you will need to upload the file on an externally and link back to it.
Recommended options are:
- [Dropbox](https://dropbox.com)
- [Google Drive](https://google.com/drive)
- [OneDrive](https://onedrive.live.com)

It is important to keep the file available for as long as possible to help the developers.

**Expected Behaviour**\
This section is what should happen in the game, i.e. if the bug/issue wasn't present.

**System Information**\
In this section we want to check to see if your operating system, CorsixTH version, or Theme Hospital file source is having an impact.

**gamelog.txt**\
The gamelog is a text file located within the CorsixTH directory of your Appdata folder. It also outputs to the console window in the result of a crash. You should include this if an error happens that results in a pop-up on the game screen, or the console window. More information on finding this file is below.

**Additional info**\
Here it can be helpful to include screenshots of any visual errors that happen on the game. They can assist where the problem may not be easily reproducible. 

### Additional guidance
*Where do I find my savegames/gamelog.txt?*\
These files and folders are located in the paths below. Savegames will be in their own Saves directory.
 *Operating System* | *Location (typical)* |
|--------------------------|--------------------------------------------------|
| Linux / OS X | `${XDG_CONFIG_HOME}/CorsixTH/Saves` or `~/.config/CorsixTH/` |
| Windows (7, 8, 10) | `C:\Users\<username>\Appdata\Roaming\CorsixTH\` |
| Windows (2000 / XP) | `C:\Documents and Settings\$(User)\Application Data\CorsixTH\` |

*How can I take a screenshot?*\
CorsixTH supports native screenshots through the Ctrl+S key combination. They save as BMP images to the directory mentioned above. You can also do the following options:\
Windows: `PrtSc` (whole screen) or `Alt+PrtSc` (current window), which save to your clipboard. You can also use the snipping tool to take screenshots (click and drag capture box).\
Mac: `Shift + Command + 3` (whole screen) or `Shift + Command + 4` (click and drag capture box). These save to your desktop.\
Linux (based on Ubuntu): `PrtSc` (whole screen) or `Alt+PrtSc` (current window). These should then prompt where to save the screenshot.

*I can develop/code and want to try and help solve this issue*\
If you are able to spare any free time to helping the CorsixTH project it is greatly appreciated. Even providing ideas or sleuthing can help out.

## For maintainers
TBD