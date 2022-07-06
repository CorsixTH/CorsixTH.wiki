Note that some links and graphics on this page may decay over time.

## Index
| Version | Release Date | Summary |
| ------- | ------------ | ------- |
| **[0.21](#Version-021)** | _5th May 2013_ | This is mainly a bugfix release, but a few minor features are still also introduced, see the changelog |
| **[0.20](#Version-020)** | _24th March 2013_ | In this version major new features include in-game movies, objects that occupy only the edge of a tile (such as the radiator) and the graph window with statistics. |
| **[0.11](#Version-011)** | _17th November 2012_ | This is a bugfix release. For known issues etcetera, check out the changelog of 0.10 |
| **[0.10](#Version-010)** | _24th September 2012_ | Most notable new features this time are the addition of earthquakes and that handyman priorities are functional. |
| **[0.01](#Version-001)** | _24th March 2012_ | New features include awards at the end of the year, a new mode called "Free Build Mode" and priorities for adviser messages. Furthermore there are as usual of course a lot of bugs that have been squashed! |
| **[Beta 8](#Beta-8)** | _24th September 2011_ | The most noticeable new feature in this release is VIP visits! Happy gaming! |
| **[Beta 7](#Beta-7)** | _24th June 2011_ | Routine release |
| **[Beta 6](#Beta-6)** | _24th March 2011_ | Routine release |
| **[Beta 5](#Beta-5)** | _24th December 2010_ | Bugfixes and Avatar custom level added |
| **[Beta 4](#Beta-4)** | _12th November 2010_ | Landmark build where most main features were implemented |
| **[Beta 3](#Beta-3)** | _24th June 2010_ | Improvements towards a fully playable game |
| **[Beta 2](#Beta-2)** | _24th March 2010_ | Improvements towards a fully playable game, translations system added |
| **[Beta 1](#Beta-1)** | _24th December 2009_ | CorsixTH, an open source clone of the classic game Theme Hospital, has released Playable Beta 1, making it the first open source Theme Hospital clone to reach playable status |

## Changelog

### Version 0.21

**Gameplay**
- Fix: Staff would sometimes not go for a break.
- Fix: A few crashes related to Handymen.
- Fix: An error could occur if a fax message was removed just as it was animating into view.
- Fix: Patients could sometimes be told to go home multiple times, resulting in a crash.
- Fix: If a queueing patient was heading for a drinks machine just as the player moved that machine the game would crash.

**User Interface**
- Added: Scrolling momentum when using the middle button.
- Added: There is now a clock in the right corner of the menu bar that shows the real world time. It can be toggled between AM/PM and 24h in the configuration file.

**Hotkeys**
- Added: Hotkeys for the Jukebox (J), Save game menu (Shift + S), Load game menu (Shift + L), to restart the level (Shift + R) and finally quit the current game and take you back to the opening screen (Shift + Q).
- Change: Restart is now Shift + F10 instead of only F10.
- Change: Toggle adviser is now Shift + A instead of only A.
- Change: Key combinations will only trigger if that exact combination is pressed. E.g. Ctrl + R will not trigger R too.
- Change: Alt + F4 is now the hotkey to quit CorsixTH.
- Fix: Added a configuration option to have the possibility to use Shift + C as hotkey to open the Drug casebook instead of C. This is to workaround a bug that when you press on the volume down key on your keyboard the Drug casebook would open.

**Map Editor**
- Added: Undo/Redo functionality.
- Added: Street lamps and the dead looking tree.

[Top](#Index)
***
### Version 0.20

**Promo Video**\
[![Watch a video at youtube](http://img.youtube.com/vi/6-oZjCtyeko/0.jpg)](http://www.youtube.com/watch?v=6-oZjCtyeko)

**Gameplay**

- Added: Radiators and other "edge tile" objects now occupy just one edge of the tile, inline with the original game. As a result one tile corridors can now be heated properly. An addition is that you can place many such objects on a single tile as long as they face different directions.
- Added: Possibility to play movies in-game. At the moment the intro movie, advancement between levels and the win/lose movies have been added.
- Added: The atom analyzer can now be built in the research department if it is available on the map.
- Added: User actions are no longer allowed by default (for new games) when the game is paused. When trying this it might seem like it doesn't work correctly, but we try to mimic the original as much as possible. This for example means that a staff member being placed as you pause will disappear from the cursor. We might change this behaviour in the future though.
- Added: Some background sounds, coughs, phones ringing etc.
- Change: Placing a member of staff inside a room that is already occupied will now replace that person.
- Fix: Earthquakes could be four times as severe as intended. Still todo: A tremor before a coming big earthquake.
- Fix: Crashes in certain situations involving receptionists and reception desks.
- Fix: Patients being handled at a reception desk even if no receptionist is present.
- Fix: Allow patients to be sent to the research room only if the corresponding room is not yet researched (so not if it is researched but not built).
- Fix: Don't cancel a place staff action just because the player happens to click on a door.
- Fix: The VIP would try to sit down if there was a queue for the reception desk. The VIP will no longer ever try to sit down, and he will have priority in the queue anyway.
- Fix: If a member of staff was done resting at the same time as he/she was also finished using the pool table or the video game another object in the room could get reserved indefinitely.
- Fix: Handymen teleporting between hospital plots.

**User Interface**

- Added: You can now see in the bank statement which drug company a certain  drug was bought from. It has no effect on gameplay though.
- Added: The adviser now tells you why the research screen can't be opened before you have built a research department.
- Added: The Town Map functionality has been extended inline with Theme Hospital. For example, if you right-click somewhere in your hospital the view will be moved there.
- Added: Available options on open faxes now gets updated if for example a room explodes or the player builds a research department.
- Added: Keyboard shortcuts F1 - F9 for the fullscreen windows. They are NOT the same as in original TH but instead correspond to the order on the bottom panel.
- Added: Possibility to choose font file in the options dialog.
- Added: Player name is now customizable in the new game dialog.
- Added: CorsixTH icon, publisher and website to the Windows add/remove programme dialogue.
- Removed: Keyboard shortcuts F8 and F9 for debug fax and debug patients.
- Change: Don't require debug mode to be able to dump the gamelog.
- Change: The shortcut for dumping strings is now Ctrl+T instead of Ctrl+Shift+D.
- Change: Restructured options window to make it more consistent, less clutter-y and smaller.
- Change: It is now possible to concentrate research on operating theatre diseases and redistribution of research is automatically done when a category has been completely researched.
- Change: Add disease name to patients' treatment history when they are diagnosed.
- Change: Buttons on the bottom panel for fullscreen windows are now toggle buttons.
- Change: Reordered entries of charts dropdown menu to correspond with order in bottom panel.
- Fix: Colour selection algorithm for freetype fonts resulted in unreadable text on faxes for some languages.
- Fix: When an unanswered fax became meaningless (e.g. if you built the required room), it was only removed if its message button was visible at the bottom panel (not if it was queued because of 5 buttons being there already).
- Fix: Update the drug casebook if the last room of one kind explodes.
- Fix: The directory browser was not always shown if the chosen Theme Hospital install directory was illegal.
- Fix: Settings changed in the game will be saved immediately so that they persist to the next session regardless of how the game is shut down.
- Fix: The bottom panel is no longer always on top, making fullscreen dialogs truly fullscreen on 640x480.
- Fix: Don't play any announcements if there is no receptionist to do it.
- Fix: The adviser would not idle again if a new message arrived as he was idling from a previous message.
- Fix: While a player viewed the confirm dialog to delete a room he/she could continue to edit the room and complete it again resulting in an inconsistent game state.

**Graphics**

- Added: The graph dialog now actually displays graphs and statistics information.
- Added: It is now possible to choose among three colour scales for warmth level. Look in the top menu for this choice.
- Added: Print some info in the command prompt when the user wants to take a screenshot, so he can see if and why it failed.
- Added: Screenshot functionality for OpenGL version.
- Change: Screenshots get saved to a dedicated screenshot folder now, which can be changed in the config.
- Fix: Loading a game on startup where a fullscreen window was open would open with the font messed up.
- Fix: Taking a screenshot (Ctrl+S) is now possible under windows without fiddling in a lua file.

**Translations**

- Added: The beginning of Brazilian Portuguese and Hungarian.
- Change: The "utf8" prefix has been obsolete for some time and has been removed from all language files.

**When using Demo files**

- Fix: The game would crash if the player tried to open the staff management dialog by clicking on a staff portrait in the staff dialog.

[Top](#Index)
***
### Version 0.11

**Promo Video**\
[![Watch a video at youtube](http://img.youtube.com/vi/ElKXm65W2qg/0.jpg)](http://www.youtube.com/watch?v=ElKXm65W2qg)

**Gameplay**

- Fix: Patients were not fully diagnosed according to settings in the policy screen.
- Fix: The game now handles a player trying to cheat into an earthquake on levels 1-4.
- Fix: It was not possible to sell equipment in rooms if you had a negative balance.
- Fix: Handymen could not be placed inside rooms.
- Fix: Handymen would get called to clean soot in blown up rooms.
- Fix: Machines that need to be repaired will now cancel that request if they are blown up.
- Fix: If a cured patient was leaving a room just as it crashed because of an earthquake the game would throw an error.
- Fix: Alien DNA could under some circumstances not have the "concentrate research" button clicked without triggering a crash.
- Fix: A crash occurring under some circumstances if the player picked up a staff member.

  
**User Interface**

- Enchancement: Since consultants are unable to learn new skills icons for not yet fully learned skills are now removed when a doctor is promoted.
- Fix: Disabling background music no longer disables sound effects on Windows.
- Fix: Checking if a sound exists crashed the game if there was no sound archive at all.
- Fix: If the player paused the game from the top menu bar while an earthquake was active it would be impossible to scroll.

**Graphics**

- Fix: On a few levels some sliding doors would not animate correctly.
- Fix: Vomiting standard males had the wrong animation.

[Top](#Index)
***
### Version 0.10
**Known Issues**

- If the X-Ray Viewer is inaccessible in the Operating Theatre no image will be shown on it.
- If the user exits the game via "the cross" when in windowed mode settings are not saved.
- Radiators and other "edge tile" objects occupy a whole tile instead of just one edge of the tile.

**Gameplay**

- Added: Earthquakes have recently been reported!
- Added: Handyman priorities have been added. They can also be told to stay and respond to calls in one building (parcel) only.
- Added: Staff's happiness will change due to more environmental factors.
- Change: The files containing dumped strings are now created alongside the config file instead of in the installation directory.
- Fix: Handymen will now meander inside a room until the machine which needs repair is free for use.
- Fix: The URL in the config file pointing to better quality music was outdated. Note that this only affects new installations.
- Fix: Two identical entries were shown in the drug casebook if a new disease was discovered when it was open.
- Fix: Don't crash when a saved game with the town map open is loaded.
- Fix: Too large rooms could make them unusable.
- Some graphical glitches have been fixed.

**User Interface**

- Added: The Map Editor and Animation Viewer have new icons.
- Change: In debug mode all gamelog output is now also displayed in the command prompt.
- Fix: Don't initiate a window move if it happens to be below a top menu selection.
- Fix: Don't show the main menu under any circumstances when closing the options menu in-game.

**Map Editor**

- Fix: The "Save" and "Save As" buttons now do what they should do.
- Fix: There were some strange log messages on opening the editor.
- Added: The arrow keys can now be used to scroll the map.
- Change: Removed a lot of tiles from the palette, since maps may not work as intended if they would be used.

[Top](#Index)
***
### Version 0.01
**Promo Video**\
[![Watch a video at youtube](http://img.youtube.com/vi/ILu-Wb8YHR0/0.jpg)](http://www.youtube.com/watch?v=ILu-Wb8YHR0)

**Known Issues**

- If the X-Ray Viewer is inaccessible in the Operating Theatre no image will be shown on it.
- If the user exits the game via "the cross" when in windowed mode settings are not saved.
- Radiators and other "edge tile" objects occupy a whole tile instead of just one edge of the tile.

**Gameplay**

- Added: A host of awards given at year end.
- Added: A new mode: Free Build Mode. In this mode you don't have to worry about money. All custom maps can be played in this mode.
- Added: Patient animations such as yawning and checking watch when waiting.
- Change: The queue size for a room can be set to 0 to prevent patients from going there.
- Change: Patients now spend some more time in the ward.
- Fix: Crash when removing a room that has humanoids on their way to it.
- Fix: Patients sitting down, but about to get a soda got ordered to sit down again.
- Fix: A crash could occur if a new room was accepted when there were multiple types of objects left to place.
- Fix: Emergencies with diseases not available on a level no longer happen.
- Fix: The VIP no longer makes staff be called to the rooms he visits.
- Fix: With multiple reception desks new patients now find their way to the reception with the least queue size.
- Fix: The wrong amount of money was returned when selling a room.
- Fix: Aliens could not be cured on the last two levels.
- Fix: The transparent walls setting made new rooms remove outer walls.
- Fix: Sometimes patients who had left the hospital could still wait for a new room, making said room impossible to build.
- Fix: A crash when the staff member left a room before the patient.
- Fix: Build cost of objects were not always correct.

**User Interface**

- Added: The save and load dialogs can now sort both ascending and descending and are a little more spacy.
- Added: More messages in the progress report dialog.
- Added: More advice in different situations from the adviser.
- Added: Adviser messages now has priorities, making more important messages appear faster.
- Change: When the mouse cursor leaves the game window it will stop scrolling the in-game world.
- Change: The message when a crash occurs is now a little more informative, and humanoids no longer get stuck as easily.
- Fix: The staff management window is now updated when staff is hired or fired from outside the window itself.
- Fix: If the desired language cannot be loaded on startup the game now reverts to English instead of crashing.
- Fix: The game could not autosave if the save or load dialog was open.
- The auto-scroll setting is now saved between sessions.
- The adviser can now be turned off from the top menu.
- The game uses a new icon.

**Map Editor**

- Fix: The game no longer crash just because the map builder has not added any access roads from the edge of the map.

[Top](#Index)
***
### Beta 8
**Promo image**\
![First glimpse of CorsixTH Beta 8](http://th.corsix.org/lego3/screenshot-beta8.png)

**Gameplay**
- Fix: Patients should manage to use benches more often now.
- Fix: Staff will never have the "waiting for patient" mood when in a training room or a staff room anymore.
- Change: Which diagnosis rooms different patients go to have been changed to be more like the original game.
- Change: No patients will arrive until you have both a receptionist and a reception desk. There will be no emergencies or VIP visits either until this criterion is met.
- Added: People may now puke or pee on the floor.
- Added: Various things such as litter and plants affect patient happiness.
- Added: A doctor may now get crazy if he is waaay too tired.
- Added: VIP visits. Watch out for those picky black suit visitors!
- Added: The "guess cure" fax message will now properly pop up.

**User Interface**

- Change: The save and load dialogs now look a little different. Autosaves are stored in a separate folder and there can be up to 12 autosaves at the same time. One for each month. The dialogs now show when a save was made, and the list can also be sorted by this criterion.
- Added: It is now possible to cycle through owned machines by right-clicking the machine name in the machine dialog.
- Added: Sound, announcement and music volumes and on/off settings are now saved between sessions.s

**Graphics**

- Added: Waiting patients may sometimes check their watch or start to tap their foot.
- Added: Soda machines now sell more than soda cans. This can be seen through the litter people throw on the floor after using said machines.
- Added: (Animation Viewer) A new export function has been added. Note that there is currently no import equivalent, so it is mostly for people to try out and see what graphics there are in the game. In the future we hope to make it possible to import these graphics after changing them in your favourite graphics program.

**Translations**

- New language: Polish

[Top](#Index)
***
### Beta 7
**Promo image**\
![First glimpse of CorsixTH Beta 7](http://th.corsix.org/lego3/screenshot-beta7.png)

**Known Issues**
- If the X-Ray Viewer is inaccessible in the Operating Theatre the whole room will be unusable.
- There are still many features which are not yet implemented including trash, earthquakes, epidemics and awards.
- The graph window doesn't show any graphs.
- Handyman priorities are not yet fully implemented.

**Gameplay**
- Added: Staff severance pay.
- Added: Patients may die if they don't get treated in time.
- Added: Doctors slowly gain skill when working.
- Added: Extra objects and the number of trainees influence speed of training in the training room.
- Added: Even with no research new machines will eventually become available.
- Added: Some patients have started littering your hospital with soda cans! Make sure you have enough handymen to keep your hospital clean.
- Added: Modern heating systems aren't as reliable as they used to be. Prepare for breakdowns now and then.
- New disease: Alien DNA! Note that there are still a few glitches to fix concerning this new disease.
- Change: Vending maintenance costs have increased throughout the world and as a result Sodas now cost $20, up from $15.
- Change: Heating costs are calculated on a per day basis, rather than per month.
- Change: Machine and drug improvements are now made evenly across all eligible objects rather than maxing one at a time.
- Change: Humanoids never meander outside anymore.
- Fix: Handymen no longer crash the game when trying to water an unreachable plant.
- Fix: Staff resting in the staff room should keep their sofa until fully rested if there's nothing else to do.
- Fix: The player can't hire new staff or pay bonuses without a positive balance.

**User Interface**
- Added: The graph window, no graphs yet though.
- Added: Right click menu in the queue dialog.
- Added: Confirmation dialog when about to fire a member of staff.
- Fix: If there is only one person who is in an emergency, use the singular form in the sentence.
- Fix: The pickup item button in the edit room dialog is now fully functional.
- Fix: The pointer should no longer jump around in Linux when using SDL.

**Graphics**
- Added: The scanner uses more than one animation.
- Fix: Some objects were cut in half after a relocation.

**Translations**
- Change: If the specified language is not found, try to revert to English.
- Fix: Competitor names are now translatable.

[Top](#Index)
***
### Beta 6
**Promo Video**\
[![Watch a video at youtube](http://img.youtube.com/vi/4OvNZjoe_JE/0.jpg)](http://www.youtube.com/watch?v=4OvNZjoe_JE)

**Gameplay**
- Feature: Staff speed!
- Added: All parts of research have been implemented, including machine strength improvements, drug improvements and the "concentrate research" button in the drug casebook.
- Added: Overdraft charges for having a negative balance.
- Fix: The length of a day was about half as long as it should be.
- Fix: A few occurrences of bone-idle patients have been resolved.
- Fix: Juniors were not correctly labeled as Doctors after promotion.
- Fix: Some crashes regarding receptionists.
- Fix: Never charge less than initial cost when reputation is below 500.
- Fix: Some repair animations were too short.
- Fix: Don't check winning and losing conditions so often.
- Fix: Taking loans can now make the player avoid losing.
- Fix: Level 7 had an emergency with an unavailable disease.
- Fix: Doctors on their way back to the research room or training room will no longer answer to any calls.
- Fix: Don't crash if a patient in a machine is sent home.
- Fix: Various tweaks to the operating theatre logic.
- Fix: Don't crash if the staff window of a leaving staff member is open when he/she leaves the world.
- Fix: Persistant data (salary, built rooms etc) are no longer lost after restarting a level.

**User Interface**
- Feature: The drug casebook now shows if you can treat a disease or not, and in the latter case the tooltip tells you what is missing. Actual price is shown after some time, instead of charge %.
- Feature: Press and hold on value buttons will now make the value continue to increase until the button is released again.
- Feature: The Theme Hospital installation path can be changed from the  options menu.
- Added: The adviser will help out in a few more situations.
- Fix: Mouse position events such as moving staff around didn't work when scrolling using the arrow keys.
- Fix: Tooltips are now updated more frequently, most evidently in the research pane.

**Translations**
- Feature: CorsixTH now supports TrueType fonts via FreeType2!
- Feature: To assist translators a new diff file is now created when you choose the debug option "dump strings" (with languages other than English). It contains those strings which are either found in English but not in the given language, or found in the given language but not in English.

**Translations**
- New languages: Traditional Chinese, Simplified Chinese, Russian.

[Top](#Index)
***
### Beta 5

**Promo Video**\
[![Watch a video at youtube](http://img.youtube.com/vi/NE0E_KzSiBc/0.jpg)](http://www.youtube.com/watch?v=NE0E_KzSiBc)

**Gameplay**
- Feature: (Some) Cheats added. Type 24328 into the fax machine to get access to them.
- Feature: Custom map "Avatar" added.
- Feature: Player's "salary" (read: score) now increases over your level progress.
- Feature: Level based interest rate.
- Feature: Level based "starting staff" (e.g. original level 5).
- Feature: "No deaths" trophy added.
- Fix: Error could occur when losing a game.
- Fix: Multiple handymen watering the same plant at the same time.
- Fix: Some placements of opposite doors/objects were wrongly forbidden.
- Fix: Error could occur when building a surgery.
- Fix: Autopsy now has an appropriate impact on research.
- Fix: Salaries for doctors were too high.
- Fix: In some cases lose conditions were not triggered.
- Fix: Research room door could disappear after autopsy.
- ... and various other bugs fixed.

**User Interface**
- Feature: The player is now told the reason why he lost, when he loses, instead of being left in the dark.
- Fix: Wrong winning faxes shown for levels 5-11.
- Fix: Weird scrolling behavior could occur after loading a game.
- Fix: No tutorial when playing with demo files.
- Fix: Adviser disappeared too quickly during tutorial.
- Some improvements to textboxes.
- Some improvements to windows.
- ... and various other small improvements and fixes.

**Translations**
- Fix: Error caused by some winning faxes in Norwegian.

[Top](#Index)
***
### Beta 4

**Promo Video**\
[![Watch a video at youtube](http://img.youtube.com/vi/QOG4ySb8z9U/0.jpg)](http://www.youtube.com/watch?v=QOG4ySb8z9U)

**Gameplay**
- Feature: The Research Department and research policy dialog.
- Feature: The Operating Theatre.
- Feature: Not all parcels are owned by the player from the beginning, but can now be bought from the Town Map dialog.
- Feature: Calculate staff wages and properties for those for hire based on the level files.
- Added 7 new diseases related to the operating theatre.
- Added treatment room: Operating Theatre.
- Fix: The adviser no longer complains about watering of plants all the time.
- Fix: Some crashes related to crashed rooms has been fixed.

**User Interface**
- Feature: Possibility to choose difficulty level when starting a new game.
- Feature: Zooming (only when using DirectX or OpenGL).
- Feature: The Annual Report dialog.
- Feature: Lua Console for debugging
- Graphics: Improved the main menu background.
- Fix: Improved non-English keyboard layout handling.

**Translations**
- New languages: Finnish and Danish
- Fix: When playing the game in French it no longer crashes upon completion of a level.

**Other**

- A [[map editor|Map Editor]] is now available, which allows you to create your own maps.

[Top](#Index)
***
### Beta 3

**Promo Video**\
[![Watch a video at youtube](http://img.youtube.com/vi/yPodUV8ZrP0/0.jpg)](http://www.youtube.com/watch?v=yPodUV8ZrP0)

**Promo image**\
![CorsixTH in action](http://th.corsix.org/CorsixTH09.jpg)

**Gameplay**
- Added three new diagnosis rooms: Blood Machine, Ward, and Scanner.
- Added two new treatment rooms: Jelly Vat and Decontamination.
- Each level now has its own goals, shown at the beginning of the level and in the new status dialog. When the goals have been achieved, the player may advance to the next level.
- The available rooms and diseases are now limited by level, hence giving a purpose to progressing through the levels.
- Added 6 new diseases.
- Improved heating / cooling system.
- Existing rooms can now be edited and deleted.
- Plants now need regular watering by a Handyman.
- Handyman priorities are now adjustable.
- Improved patient queueing algorithms for when there are size limits set on queues.
- Rooms and items can no longer be purchased if you cannot afford them.
- Added watch / timer for controlling the initial opening of the hospital at the start of each level.
- Added support for custom levels with their own maps and level scripts.
- Many assorted fixes.

**User Interface**
- New dialog: Progress Report (Status), which shows how close you are the completing the current level's goals.
- New dialogs: Load Game, Save Game, and Custom Level.
- Unlimited savegame slots, rather than the archaic system of 8 slots plus autosave (note that saves from beta 2 are not compatible with beta 3).
- Added temperature / heat overlay to the Town Map dialog.
- Fullscreen mode, screen resolution and the interface language can be changed from the new options dialog, which is accessible from the menu, and in-game. This removes much of the need to manually edit the configuration file.
- Hovering the mouse cursor over a room will now show all patients queueing for the room in question.
- Room queues can now be re-ordered from the queue dialog by dragging patients, thus allowing more micro-management.
- Added new background image for the main menu.
- Added option to disable map scrolling when the mouse cursor is near the screen edge.
- Added all tool-tips that were still missing.

**Miscellaneous**
- The configuration file and saved games are now, at least by default, stored in the user's home directory (or equivalent).
- Translations: Italian and Spanish: added new strings not available in vanilla TH, Portuguese (WIP) and Dutch (WIP).
- Improved handling of case-sensitive file-systems (i.e. Linux and OS X).

**Known Issues**
Go to the [[FAQ|Frequently Asked Questions]] page for solutions to some of the known issues in this release.

**Custom Levels**
If you're eager to try making your very own level, go [[here|Custom Levels]] to check out what can be done at the moment.

**Options**
A few options such as resolution can now be changed within the game, but more importantly the actual configuration file and saved games can now be stored either at the same location as CorsixTH or in the user's home folder. For example on windows this means the AppData folder. This change is important if the install directory is not writable by default by the user, for example the Program Files folder in Windows 7 with UAC enabled.
For more information, consult the [[Configuration page|Configuration File]].

**Heating**
More information about the new heating system can be found [[here|Heating]].

[Top](#Index)
***
### Beta 2

**Promo Video**\
[![Watch a video at youtube](http://img.youtube.com/vi/X8-DJccLRy0/0.jpg)](http://www.youtube.com/watch?v=X8-DJccLRy0)

**Promo Image**\
![CorsixTH in action](http://th.corsix.org/CorsixTH08.jpg)

**New General Features**
- Save / Load functionality.
- A tutorial is offered to the player at the start of the game.
- Emergencies may happen every now and then.
- Patients and staff now have a need for heat (from radiators) in order to stay happy. Patients will also get thirsty (build drinks machines) and will need a bathroom sooner or later, and staff will ask for a salary raise when unhappy.
- Machines will need repair now and then. A dialog that shows necessary information is displayed when the machine is clicked.
- The training room can now be built, where doctors can increase their skill and get additional traits if a consultant is present.
- When a patient cannot be cured or a room is missing a fax will arrive and ask the player what to do.
- A new string system that allows us to add new (translatable) text to the game, correct mistakes in existing languages and add new languages.
- Tooltips are displayed when hovering over buttons for some time.
- Hospital reputation system.
- Humorous disease description faxes are now shown when a disease is first diagnosed.
- Room blueprints can be resized during the build process.
- A lot of other small improvements.
- A great number of bugs have been squashed. Most remaining bugs are no longer fatal, and can be continued from.

**New UI Features**
- Dynamic information bar in the bottom right corner of the UI added. It shows information about entities beneath the mouse cursor.
- New Dialogs: Hospital Policy, Drug Casebook, Bank Manager, Staff Management, Town Map (work in progress), Main Menu
- Many new key shortcuts (see [[Hotkeys]] wiki page for full list).
- Dialogs can now be re-positioned by dragging them to where they are wanted.
- Added floating money signs to better indicate where money is coming from.
- Added comments from the advisor in more situations.

**New Diseases / Rooms**
- 10 new diseases.
- Additional functional diagnosis rooms: General Diagnosis, Ultrascan, X-Ray
- New treatment room: Hair Restorer
- Room queues should now re-balance themselves when new rooms are built.

**New Translations**
- Norwegian (bokmål).

[Top](#Index)
***
### Beta 1

**Promo Video**\
[![Watch a video at youtube](http://img.youtube.com/vi/TdIojoYX59k/0.jpg)](http://www.youtube.com/watch?v=TdIojoYX59k)

**Promo Image**\
![First glimpse of CorsixTH](http://corsix.org/TH/CorsixTH07.jpg)

Please note Beta-1 is missing a changelog. 😢 

[Top](#Index)