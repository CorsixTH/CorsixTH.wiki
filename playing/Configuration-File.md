#### Configuration Process 

When you first run CorsixTH (or use the Windows installer), a configuration file will be created. If the game cannot find the Theme Hospital data, you'll be prompted for their location. This will be remembered in the configuration file for future usage. Once the Theme Hospital directory is properly set, other common settings like language and screen resolution can be set from the [Settings Menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-settings) on the main menu. finally, some in-game options like the speed of the game or whether announcements should be turned on can be changed from within the game's [Options menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-menu-bar).

#### Location of Configuration File 

Should you need to edit your configuration file by hand, you'll need to find it first. By default, the CorsixTH configuration file is stored in the following location:

**NOTE:**  If after making changes (either direct in the config file or from one of the menus) you find the game will no longer start, you can delete the config.txt file and then try and run the game again.  The game will now ask you where the TH data is located just as it did on the first install (unless the installer did it for you the first time) and it will create a new config file for you with standard settings.

| *Operating System* | *Location (typical)* |
|--------------------------|--------------------------------------------------|
| Linux / macOS | `${XDG_CONFIG_HOME}/CorsixTH/config.txt` or `~/.config/CorsixTH/config.txt` |
| Linux (Flatpak) | `~/.var/app/com.corsixth.corsixth/config/CorsixTH/config.txt` |
| Windows | `%AppData%\Roaming\CorsixTH\config.txt` |

You can override the location of the configuration file by passing the `--config-file=filename` command-line option, or by creating a file called `config.path.txt` alongside `CorsixTH.lua` and writing a filename in that file.

### Configuration Options 

Some of these can also be changed from within the game. Any marked N/A can presently only be changed in the config.txt file.

| *Option* | *Description* | *Location in the game* |
|----------------|-----------------------------------------------------------|----------------|
| fullscreen | Controls whether CorsixTH runs in full-screen mode or in a window. |[Settings menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-settings)|
| width | Sets the width of the game window (in pixels). Must be at least 640. |[Settings menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-settings)|
| height | Sets the height of the game window (in pixels). Must be at least 480. |[Settings menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-settings)|
| language | The name or code of the language to use for in-game text and speech (if applicable). |[Settings menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-settings)|
| audio | Global on/off setting for in-game speech and sound effects. Enabled by default. |[Settings menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-settings)|
| free_build_mode | Removes win/lose conditions and money restrictions when playing custom maps. Disabled by default. | [Custom Game menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#single-scenario)|
| play_sounds | Toggles all sounds. Enabled by default. | [Options menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-menu-bar)|
| sound_volume | Sets the volume level for sounds. Default value is 0.5. | [Options menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-menu-bar) |
| play_announcements |Toggles the receptionist's announcements. Enabled by default. |[Options menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-menu-bar)|
| announcement_volume | Sets the volume level for announcements. Default value is 0.5. | [Options menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-menu-bar) |
| play_music | Toggles the background music. Enabled by default. |[Options menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-menu-bar)|
| music_volume | Sets the volume for the background music. Default value is 0.5. | [Options menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-menu-bar) |
| prevent_edge_scrolling | Prevents the view from scrolling when the cursor is at the edge of the screen. Disabled by default. |[Options menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-menu-bar)|
| capture_mouse | Prevents the user from moving the cursor outside the game window while in-game. Enabled by default. |[Options menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-menu-bar)|
| right_mouse_scrolling | When enabled, the user can move the view by holding down the right mouse button. When disabled, the view can be moved by holding down the middle mouse button. Disabled by default. | N/A |
| adviser_disabled| Turns the adviser off. Disabled by default. |[Options menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-menu-bar) |
| scrolling_momentum | Determines the amount of momentum when scrolling the map with the mouse. Should be a value between 0 (no momentum) and 1. Default value is 0.8. |N/A|
| twentyfour_hour_clock | Sets the menu bar clock to use a twenty-four hour display instead of AM/PM. Enabled by default. |[Options menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-menu-bar)|
| check_for_updates | Checks for and alerts you to newer version of CorsixTH on startup. Enabled by default. | [Settings menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-settings)| |
| warmth_colors_display_default | Specifies which display method is used for warmth colours on the Map screen. Possible values: 1 (Red, default), 2 (Blue Green Red) and 3 (Yellow Orange Red). |[Options menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-menu-bar)|
| grant_wage_request | When enabled, wage increase requests are automatically granted when they expire. Otherwise, the staff member quits. Disabled by default. | [Options menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-menu-bar)|
| movies | Global control for all in-game videos. Enabled by default. | [Customise menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-customise)|
| play_intro | Determines whether to play Theme Hospital's intro movie on startup. Enabled by default. |[Customise menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-customise)|
| play_demo | Determines whether to play Theme Hospital's demo movie after remaining idle on the main menu. Enabled by default. | N/A |
| allow_user_actions_while_paused | Allows the player to build rooms, move objects, access menus, and otherwise interact with their hospital while paused. Disabled by default. | [Customise menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-customise) |
| volume_opens_casebook | Sets the Drug Casebook's shortcut to Shift + C (resolves an issue where both C and the keyboard volume down could open the Drug Casebook. Disabled by default. |[Customise menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-customise)| 
| alien_dna_only_by_emergency| Prevents patients with [Alien DNA](https://github.com/CorsixTH/CorsixTH/wiki/Alien-DNA-(Disease)) from visiting your hospital outside of Emergencies. Enabled by default. |[Customise menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-customise)
| alien_dna_must_stand | Prevents patients with Alien DNA from using benches. Enabled by default (due to missing animation). | N/A |
| alien_dna_can_knock_on_doors | Allows patients with Alien DNA to knock on doors. Disabled by default (due to missing animation). | N/A |
| disable_fractured_bones_females| Prevents female patients with Fractured Bones from visiting your hospital. Disabled by default (due to poor animation) |[Customise menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-customise) |
enable_avg_contents | The game will remember extra objects added for each room and automatically select them in the future. Disabled by default. | [Customise menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-customise) |
remove_destroyed_rooms | Allows player to delete destroyed rooms for a fee. Disabled by default | [Customise menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-customise) |
| theme_hospital_install | A directory which contains the original data files for Theme Hospital (or the demo version). Should contain subdirectories called `DATA`, `QDATA`, `LEVELS`, etc. | [Folders menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-folder-locations)|
| unicode_font | Specifies a [font](https://github.com/CorsixTH/CorsixTH/wiki/Fonts) file. Change this to play the game in a non-European language (such as Russian, Chinese, or Polish)  | [Folders menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-folder-locations)|
| savegames | Specifies a directory in which to store saved games. | [Folders menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-folder-locations) |
| levels | Specifies a directory containing custom levels. | N/A
| campaigns | Specifies a directory containing custom campaigns. | N/A
| use_new_graphics | Uses new graphics created by the CorsixTH project instead of Theme Hospital's original graphics. (For developer use only, disabled by default - the game will very likely crash!) | N/A
| new_graphics_folder | Specifies a directory containing custom graphics. | N/A
| levels | A directory containing custom levels. | N/A
| screenshots | A directory to store in-game screenshots in. |[Folders menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-folder-locations)|
| audio_music | A directory containing music files to play instead of Theme Hospital's MIDI soundtrack. The filenames must be valid on your operating system. | [Folders menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-folder-locations)|
| soundfont | Windows uses and other OS version compiled with the FluidSynth software synthesiser can specify a SoundFront file to use for playing MIDI files. CorsixTH uses FluidR3 SoundFont by default. |N/A|
| audio_frequency | The number of audio samples per channel per second to play. Higher frequency may result in better audio, but only if your computer is fast enough. Default value is 22050. |N/A|
| audio_channels | The number of audio channels (1 for mono, or 2 for stereo). Default value is 2. |N/A|
| audio_buffer_size | The number of samples per channel to store in a buffer. Lower buffer size may result in better audio, but only if your computer is fast enough. Default value is 2048. |N/A|
| debug | Toggles more detailed information in the terminal and the debug menu. Disabled by default. |N/A|
| track_fps | Displays the frames-per-second, Lua memory usage, and entity count in the Dynamic Information Bar. If enabled, the FPS limiter will also be disabled, resulting in higher CPU utilisation. Disabled by default. |N/A|
| zoom_speed | Controls how fast the player zooms in and out (not available with SDL). Accepts any number value between 10 (very slow) and 1000 (very fast). Default value is 80. |N/A |
| scroll_speed | Controls how fast the player scrolls in-game. Accepts any number value between 1 (very slow) and 10 (very fast). Default value is 2. | [Settings menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-settings)|
| shift_scroll_speed | Controls how fast the player scrolls in-game while holding Shift. Accepts any number value between 1 (very slow) and 10 (very fast). Default value is 4. | [Settings menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-settings) |
| room_information_dialogs | Displays information about new rooms after building for the first time during the campaign. Enabled by default. | N/A |
| allow_blocking_off_areas | Allows players to make parts of their hospital inaccessible by blocking the path with rooms/objects. Disabled by default. | N/A
| direct_zoom | Avoid rendering to an intermedia texture wheen zooming. Improves performance and reliability on some hardware. Default value is nil. | N/A
| new_machine_extra_info | When replacing a machine, displays the new machine's initial strength in the confirmation window. Enabled by default. | N/A
| player_name | The name you wish to be referred to as in-game  |[Campaign menu](https://github.com/CorsixTH/CorsixTH/wiki/Game-Guide#wiki-campaign)|