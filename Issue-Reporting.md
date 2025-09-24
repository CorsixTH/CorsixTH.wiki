## For users

Reporting bugs helps us to identify and understand problems in CorsixTH that may have otherwise been missed. Before reporting an issue, please make sure to check the following:

1. Are you playing on the latest stable release of the game? (You can download the latest release from [here](https://github.com/CorsixTH/CorsixTH/releases).)
2. Are you playing with a recent save game? (e.g. You started a new level in the current or most recent release of CorsixTH.)
3. Are you using a supported (paid for or demo) version of the original game from CD/ISO, GOG, or EA App (formerly Origin)?
4. Have you searched the issues page to check if it has already been reported?

If the answer to all these questions is yes, then please go ahead and report an issue! If you are unsure, you can ask us about it on our [Discord](https://discord.gg/Mxeztvh) or simply report it anyway and we'll look into it.

### Filling out a bug report
The issue template is designed to collect all the data needed to begin an investigation. Please fill it out as much as possible.

**Title**\
Give a very short summary of the problem (try to keep it below ten words)

**Describe the issue**\
Be as detailed and informative as possible about what went wrong. If you can, tell us what you were doing at the time of the error and/or shortly before it.

**Steps to reproduce**\
Break down the individual actions that you took that produced the issue. It will help considerably if you can consistently reproduce the issue after reloading the game. If you don't know which steps caused the error, simply provide details about what to focus on in a save game (see below).

**Save game**\
This is one of the most important parts of reporting an issue. Having a save game just before the error occurs can help us greatly. CorsixTH automatically creates an autosave at the start of every month in-game. The most recent autosave will usually be sufficient to capture what happens up to the error. A save created after the error occurred (assuming that it doesn't crash the game) can also be helpful.

Save game files aren't directly supported as uploads on GitHub, so you will need to compress it into a ZIP file first. After that, you can paste the file into the textbox, or click on "Attach files by dragging & dropping, selecting or pasting them." at the bottom of the text field. Alternatively, you can upload the file on an external site and link back to it.

Some recommended options include:
- [Dropbox](https://dropbox.com)
- [Google Drive](https://google.com/drive)
- [OneDrive](https://onedrive.live.com)

It is important to keep the file available for as long as possible so that future contributors can look into the issue.

**Expected Behaviour**\
This section is what should happen in the game (i.e. if the bug/issue wasn't present).

**System Information**\
In this section, we want to check if your version of CorsixTH, operating system, or Theme Hospital file source is having an impact.

* **CorsixTH Version** - This can be a release version (e.g. 0.69.1) or a commit id (e.g. 7d886f35ca) [if built from master](https://github.com/CorsixTH/CorsixTH/wiki/How-To-Compile).
* **Operating System** - This can be found under your computer's System Info (e.g. Windows 10/Mac OS Monteray/Ubuntu 20.04 LTS/Linux Mint Cinnamon 22.2)
* **Theme Hospital Version** - CorsixTH requires a copy of Theme Hospital to run as we use its game assets. This can be set to CD, GOG, Origin (now known as EA App), or demo.

**gamelog.txt**\
The gamelog is a text file located within the CorsixTH directory of your Appdata folder. It also outputs to the console window in the event of a crash. You should always include this if an error happens that results in a pop-up on the game screen, or appears in the console window. More information on finding this file is below.

**Additional info**\
It can be helpful to include screenshots of any visual errors that happen in the game, video footage of the bug in action, or links to gameplay footage demonstrating what the correct behaviour should be. They can assist where the problem may not be easily reproducible. 

### Additional guidance
**Where do I find my savegames/gamelog.txt?**\
These files and folders are located in the paths below. Save games will be in their own Saves directory.
| *Operating System* | *Location (typical)* |
|--------------------------|--------------------------------------------------|
| Linux / OS X | `${XDG_CONFIG_HOME}/CorsixTH/Saves` or `~/.config/CorsixTH/` |
| Windows (7, 8, 10) | `C:\Users\<username>\Appdata\Roaming\CorsixTH\` |
| Windows (2000 / XP) | `C:\Documents and Settings\$(User)\Application Data\CorsixTH\` |

**How can I take a screenshot?**\
CorsixTH supports native screenshots through the `Ctrl+S` key combination. They will be saved as BMP images in the directory mentioned above. You can also create screenshots by performing the following actions:
* **Windows** - `PrtSc` (whole screen) or `Alt+PrtSc` (current window), which are saved to your clipboard. You can also use the snipping tool to take screenshots (click and drag capture box).
* **Mac** - `Shift + Command + 3` (whole screen) or `Shift + Command + 4` (click and drag capture box). These are saved to your desktop.
* **Linux (based on Ubuntu)** - `PrtSc` (whole screen) or `Alt+PrtSc` (current window). These should bring up a prompt that asks where to save the screenshot.

**I'm a developer who wants to help solve this issue**\
If you are able to spare any free time to helping the CorsixTH project, your assistance will be greatly appreciated! Even providing ideas or some initial sleuthing can help out.

## For maintainers
Issues are broken down into various components to better signify the affected area, severity of the issue, the kind of issue, and its status. The tables below aim to mark general definitions of each part. The priority label of an issue is often important to signify what needs working on sooner than later. If you plan to fix a reported issue it is important to signify you are doing so; as suggested in the [Contributing Guidelines](https://github.com/CorsixTH/CorsixTH/blob/master/CONTRIBUTING.txt)

**META issues**\
The CorsixTH GitHub currently has two meta issues that encompass a varied set of issues for better tracking. Any issues related to these should be linked as such.\
[\[META\] Support for blocking off areas of the hospital](https://github.com/CorsixTH/CorsixTH/issues/826)\
[\[META\] Graphical Glitches in game](https://github.com/CorsixTH/CorsixTH/issues/1638)

<!-- lewri note: Should I end up doing work on labels this table will have to change -->
### Priority
The effect this issue has on gameplay
| Priority | Definition | Example |
|----------|------------|---------|
| P1 Critical | A very significant game-breaking bug that needs urgent addressing. Most of these would normally be caught during RC testing | Game does not launch across all Windows 10 systems
| P2 High | A significant bug that may be game-breaking, and requires addressing before the next release | Exploding rooms can crash the game
| P3 Medium | A bug that has a reasonable impact on the game but may not be game-breaking. The bug may cause some erroneous game behaviour | A room gets locked out to all patients and staff
| P4 Low | A bug that has a small impact on the game; and is usually fully recoverable or easily worked around. | Having jukebox window open prevents saving game |
| P5 Future | A bug that has little or no impact on the game; and does not cause any hurdles with play-through. May be due to a missing feature. | Competing hospitals graph is missing |


### States
Breakdown the progress of an issue
| State | Definition |
|-------|------------|
| Needs info | Information is missing from the issue, or additional insight is needed from the reporter |
| Needs 'before problem' savegame | Either a save is missing from the report (and is needed), or the save provided can't be used to reproduce the issue |
| Investigating | Issue is being looked into for further
| Reproducible | Issue verified it happens |
| Accepted | Issue accepted to be fixed |
| Discussion | Attached to issues that do not have clear guidance on resolution |
| Help wanted | Issue may have been worked on by another developer but since orphaned/abandoned. Or is awaiting development |
| Duplicate | Issue already exists |
| Invalid | Issue report did not have enough information, or reported on an outdated version of CorsixTH |
| Upstream | Issue lies with a 3rd party component |
| Wontfix | Issue is not an issue, or it is very insignificant |

### Reported
Several environmental factors that are specific to an issue
| Reported | Definition |
|----------|------------|
| Windows | Issue specifically affecting Windows |
| OSX | Issue specifically affecting Mac OS |
| Linux | Issue specifically affecting Linux |
| Lua x.x | Issues related to version of Lua |
| LuaJIT | Issues related to Lua's Just-in-time compiler |

### Component
Issues relating to components of CorsixTH
| Component | Definition |
|-----------|------------|
| AnimView | <!-- --> |
| Graphical | The graphical components of CorsixTH such as tiles, objects etc. |
| LevelEdit | Refers to the level editor |
| MapEdit | Refers to the map editor |
| SDL2 | Handles the audio/graphical/hardware components that communicate with the operating system |
| Translation | Deals with the various languages CorsixTH supports |
| UI | The user interface of CorsixTH |

### Type
Defines the general nature of the issue
| Type | Definition |
|------|------------|
| Bug | Generic label for issues |
| Re-code | A request to change the code of a specific function/element |
| Enhancement | An improvement to part of the game |
| Regression | Breakage of an existing feature caused by introduction of new code |
