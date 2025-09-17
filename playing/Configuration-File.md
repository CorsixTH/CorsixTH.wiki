#### Configuration Process 

When you first run CorsixTH (or use the Windows installer), a configuration file will be created. If the game cannot find Theme Hospital's data on your computer, you'll be prompted for its location. This will be remembered in the configuration file for future usage. Once the Theme Hospital directory is properly set, other common settings such as language and screen resolution can be set from the [Settings Menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-settings) on the Main Menu. Finally, some in-game options such as game speed and whether to play the receptionist's announcements can be changed from within the game's [Options menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-menu-bar).

#### Location of Configuration File 

Should you need to locate and manually edit your configuration file, the CorsixTH configuration file is stored in the following default location:

| *Operating System* | *Location (typical)* |
|--------------------------|--------------------------------------------------|
| Linux / macOS | `${XDG_CONFIG_HOME}/CorsixTH/config.txt` or `~/.config/CorsixTH/config.txt` |
| Linux (Flatpak) | `~/.var/app/com.corsixth.corsixth/config/CorsixTH/config.txt` |
| Windows | `%AppData%\Roaming\CorsixTH\config.txt` |

You can override the location of the configuration file by passing the `--config-file=filename` command-line option, or by creating a file called `config.path.txt` alongside `CorsixTH.lua` and writing a filename in that file.

**NOTE:**  If after making changes (either directly in the configuration file or from one of the menus) you find that CorsixTH no longer starts, you can delete the config.txt file and then try running the game again. The game will now ask you where the Theme Hospital data is located, just as it did on the first install (unless the installer did it for you the first time) and it will create a new configuration file with default settings.

### Configuration Options 

Some of these can also be changed from within the game. Any marked N/A can presently only be changed in the config.txt file.

| *Option* | *Description* | *Default value* | *Location in the game* |
|----------------|---------------------------|-------------------------------|----------------|
| fullscreen | Controls whether CorsixTH runs in full-screen mode or in a window. | |[Settings menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-settings)|
| width | Sets the width of the game window (in pixels). Must be at least 640. | |[Settings menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-settings)|
| height | Sets the height of the game window (in pixels). Must be at least 480. | |[Settings menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-settings)|
| language | The name or code of the language to use for in-game text and speech (if applicable). | |[Settings menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-settings)|
| audio | Global on/off setting for in-game speech and sound effects. | true |[Settings menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-settings)|
| free_build_mode | Removes win/lose conditions and money restrictions when playing custom maps. | false | [Custom Game menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#single-scenario)|
| play_sounds | Toggles all sounds. | true | [Options menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-menu-bar)|
| sound_volume | Sets the volume level for sounds. Should be a value between 0 (muted) and 1 (loudest). | 0.5 | [Options menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-menu-bar) |
| play_announcements |Toggles the receptionist's announcements. Should be a value between 0 (muted) and 1 (loudest). | true |[Options menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-menu-bar)|
| announcement_volume | Sets the volume level for announcements. Should be a value between 0 (muted) and 1 (loudest). | 0.5 | [Options menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-menu-bar) |
| play_music | Toggles the background music. | true |[Options menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-menu-bar)|
| music_volume | Sets the volume for the background music. Should be a value between 0 (muted) and 1 (loudest). | 0.5 | [Options menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-menu-bar) |
| prevent_edge_scrolling | Prevents the view from scrolling when the cursor is at the edge of the screen. | false |[Options menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-menu-bar)|
| capture_mouse | Prevents the user from moving the cursor outside the game window while in-game. | true |[Options menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-menu-bar)|
| right_mouse_scrolling | When enabled, the user can move the view by holding down the right mouse button. When disabled, the view can be moved by holding down the middle mouse button. | false | N/A |
| adviser_disabled| Turns the adviser off. | false | [Options menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-menu-bar) |
| scrolling_momentum | Determines the amount of momentum when scrolling the map with the mouse. Should be a value between 0 (no momentum) and 1. | 0.8 |N/A|
| twentyfour_hour_clock | Sets the menu bar clock to use a twenty-four hour display instead of AM/PM. | true |[Options menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-menu-bar)|
| check_for_updates | Checks for and alerts you to newer version of CorsixTH on startup. | true | [Settings menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-settings)| |
| warmth_colors_display_default | Specifies which display method is used for warmth colours on the Map screen. Possible values: 1 (Red), 2 (Blue Green Red) and 3 (Yellow Orange Red). | 1 |[Options menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-menu-bar)|
| grant_wage_request | When enabled, wage increase requests are automatically granted when they expire. Otherwise, the staff member quits. | false | [Options menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-menu-bar)|
| movies | Global control for all in-game videos. | true | [Customise menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-customise)|
| play_intro | Determines whether to play Theme Hospital's intro movie on startup. | true | [Customise menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-customise)|
| play_demo | Determines whether to play Theme Hospital's demo movie after remaining idle on the main menu. | true | N/A |
| allow_user_actions_while_paused | Allows the player to build rooms, move objects, access menus, and otherwise interact with their hospital while paused. | false | [Customise menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-customise) |
| volume_opens_casebook | Sets the Drug Casebook's shortcut to Shift + C (resolves an issue where both C and the keyboard volume down could open the Drug Casebook. | false |[Customise menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-customise)| 
| alien_dna_only_by_emergency| Prevents patients with [Alien DNA](https://github.com/CorsixTH/CorsixTH/wiki/Alien-DNA-(Disease)) from visiting your hospital outside of Emergencies. | true |[Customise menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-customise)
| alien_dna_must_stand | Prevents patients with Alien DNA from using benches (due to missing animation). | true | N/A |
| alien_dna_can_knock_on_doors | Allows patients with Alien DNA to knock on doors (note: this has a missing animation). | false | N/A |
| disable_fractured_bones_females| Prevents female patients with Fractured Bones from visiting your hospital (due to poor animation). | false |[Customise menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-customise) |
enable_avg_contents | The game will remember extra objects added for each room and automatically select them in the future. | false | [Customise menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-customise) |
remove_destroyed_rooms | Allows player to delete destroyed rooms for a fee. | false | [Customise menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-customise) |
| theme_hospital_install | A directory which contains the original data files for Theme Hospital (or the demo version). Should contain subdirectories called `DATA`, `QDATA`, `LEVELS`, etc. | | [Folders menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-folder-locations)|
| unicode_font | Specifies a [font](https://github.com/CorsixTH/CorsixTH/wiki/Fonts) file. Change this to play the game in a non-European language (such as Russian, Chinese, or Polish) | nil | [Folders menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-folder-locations)|
| savegames | Specifies a directory in which to store saved games. | nil | [Folders menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-folder-locations) |
| levels | Specifies a directory containing custom levels. | nil | N/A
| campaigns | Specifies a directory containing custom campaigns. | nil | N/A
| use_new_graphics | Uses new graphics created by the CorsixTH project instead of Theme Hospital's original graphics. (For developer use only - the game will very likely crash!) | false | N/A
| new_graphics_folder | Specifies a directory containing custom graphics. | nil | N/A
| levels | A directory containing custom levels. | nil | N/A
| screenshots | A directory to store in-game screenshots in. | nil |[Folders menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-folder-locations)|
| audio_music | A directory containing music files to play instead of Theme Hospital's MIDI soundtrack. The filenames must be valid on your operating system. | nil | [Folders menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-folder-locations)|
| soundfont | Windows uses and other OS version compiled with the FluidSynth software synthesiser can specify a SoundFront file to use for playing MIDI files. CorsixTH uses FluidR3 SoundFont by default. | nil |N/A|
| audio_frequency | The number of audio samples per channel per second to play. Higher frequency may result in better audio, but only if your computer is fast enough. | 22050 |N/A|
| audio_channels | The number of audio channels (1 for mono, or 2 for stereo). | 2 |N/A|
| audio_buffer_size | The number of samples per channel to store in a buffer. Lower buffer size may result in better audio, but only if your computer is fast enough. | 2048 |N/A|
| debug | Toggles more detailed information in the terminal and the debug menu. | false | N/A |
| track_fps | Displays the frames-per-second, Lua memory usage, and entity count in the Dynamic Information Bar. If enabled, the FPS limiter will also be disabled, resulting in higher CPU utilisation. | false | N/A |
| zoom_speed | Controls how fast the player zooms in and out (not available with SDL). Accepts any number value between 10 (very slow) and 1000 (very fast). | 80 |N/A |
| scroll_speed | Controls how fast the player scrolls in-game. Accepts any number value between 1 (very slow) and 10 (very fast). | 2 | [Settings menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-settings)|
| shift_scroll_speed | Controls how fast the player scrolls in-game while holding Shift. Accepts any number value between 1 (very slow) and 10 (very fast). | 4 | [Settings menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-settings) |
| room_information_dialogs | Displays information about new rooms after building for the first time during the campaign. | true | N/A |
| allow_blocking_off_areas | Allows players to make parts of their hospital inaccessible by blocking the path with rooms/objects. | false | N/A
| direct_zoom | Avoid rendering to an intermedia texture when zooming. Improves performance and reliability on some hardware. | nil | N/A
| new_machine_extra_info | When replacing a machine, displays the new machine's initial strength in the confirmation window. | true | N/A
| player_name | The name you wish to be referred to as in-game |  |[Campaign menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-campaign)|