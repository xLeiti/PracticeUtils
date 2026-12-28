# PracticeUtils
 
A practice sandbox for **Counter-Strike 2**, built only with tools provided by Valve. Pushing the limits of what is possible with configs, cs_script and bot-ai.
 
> **Author:** Leiti
 
PracticeUtils turns any map into your own practice server. Save positions and jump between them, place and control bots, rethrow every grenade from a rolling grenade history, record whole executes with up to ten players and play them back, or let LineupFinder search for throws that land exactly where you want them to land. Further QoL improvements include NoBlind, QuickSpectate, QuickTeamSwitch, RestoreProps, a Keypress-Overlay, a Strafe-Graph and extensive grenade and damage logging.
 
<img width="1920" height="1080" alt="20CDF0~1" src="https://github.com/user-attachments/assets/90d632a9-a3d7-4c5a-b501-63f4cdf3ea56" />
 
 
## Contents
 
- [Features](#features)
- [Screenshots](#screenshots)
- [**Installation**](#installation)
- [Controls](#controls)
- [Host and other players](#host-and-other-players)
- [Commands](#commands)
- [Settings](#settings)
- [Custom spawns](#custom-spawns)
- [**FAQ**](#faq)
- [Pricing](#pricing)
- [Shoutouts](#shoutouts)
- [Links](#links)
 
---
 
## Features
 
- **Positions**: save up to 10 positions per map and teleport to them with the toolbar, a menu, or by aiming at their triangles in the world. Spawn points show up as squares.
- **Teleports**: move any player or bot to any player, bot or saved position, swap places, or go back to where you were.
- **Bots**: place them on your positions or where you aim, make them shoot, scope, use, duck or inspect, and give them your weapon with [USE].
- **Rethrow**: rethrow your last grenade or the last of each type. The history keeps the last 30 grenades of every player, with air time and flight path.
- **Export to CSAFAP**: a checklist that sets up the pictures and the position for a CSAFAP HUB lineup.
- **Replays**: record executes with up to 10 players and let bots play them back. Loop, pause, manage the roles, export and share them.
- **LineupFinder**: mark target zones, throw once, and the script simulates throws around your angle to find the ones that land there.
- **Logging**: damage, flash duration, grenade air time and who spotted whom first in a message feed, plus floating damage numbers.
- **Visuals**: X-Ray, NoBlind, zoom, the grenade preview camera, trails, a camera that follows your grenade, wallbang impacts, your weapon's spread where your bullets go, glowing dots where bullets hit and the C4 damage preview.
- **Practice helpers**: noclip, godmode, health regeneration, kevlar mending, clearing grenades, and repairing broken windows and doors.
- **QuickSpectate and QuickTeamSwitch**: press [TAB] on a player to spectate them, and switch teams without losing your position.
- **Weapon menu**: every weapon, item and every knife.
- **Keypress overlay**: your keys, speed and position on screen, wherever you want it.
- **Strafe graph**: your speed over the last 5 seconds, colored by whether you could shoot accurately. Every shot is marked (accurate, inaccurate or a hit), every jump shows whether it gained speed, plus your top speed and perfs in a row.
- **Settings window**: every setting with a description, the message history and the changelog.
 
---
 
## Screenshots
 
<img width="1920" height="1080" alt="20261211235931_1" src="https://github.com/user-attachments/assets/e546a7e9-c3b2-4481-ae51-b72dace0dcaa" />

*Everything is one button click away.*
 
<img width="1920" height="1080" alt="20261212000225_1" src="https://github.com/user-attachments/assets/07677e8a-2d85-4dc9-93b9-93f7c72e7de3" />

*Aim at a spawn or position marker and press [USE] or [ATTACK] to teleport.*
 
<img width="1920" height="1080" alt="20261212011953_1" src="https://github.com/user-attachments/assets/f585f37e-823b-466c-af54-530231658912" />

*Manage Replay: The paths of every recorded role.*
 
<img width="1920" height="1080" alt="20261212012524_1" src="https://github.com/user-attachments/assets/4c90811f-56db-420f-89ad-1b2a37919daa" />

*LineupFinder: Searching for throws into the target zones.*

<img width="2560" height="1440" alt="20261221163120_1" src="https://github.com/user-attachments/assets/92f70a66-cb24-425a-94c5-cc6878f60e53" />

*LineupFinder: The scan range on screen while you line up the reference throw.* 
 
<img width="1920" height="1080" alt="20261212013114_1" src="https://github.com/user-attachments/assets/562a9f84-2820-4d31-a06e-ee820d2f479b" />

*Grenade History: The last 30 grenades, saved per map in a rolling history, ready to be rethrown.*
 
<img width="1920" height="1080" alt="20261212013723_1" src="https://github.com/user-attachments/assets/74ad76c4-6358-466f-9d3c-47220e26ed13" />

*Easily create CSAFAP HUB lineups with the export tool.*
 
<img width="2560" height="1440" alt="20261221163849_1" src="https://github.com/user-attachments/assets/80b4f720-586d-4325-a8cb-319d49535736" />

*Damage, flashes, air time and spotted logging.*
 
<img width="1920" height="1080" alt="20261212014647_1" src="https://github.com/user-attachments/assets/6c0ee5a0-355b-4939-a122-1e63cba7350f" />

*See keypresses, speed and position of whoever you spectate.*

<img width="2560" height="1440" alt="20261221163447_1" src="https://github.com/user-attachments/assets/9362c411-febf-4bb7-b9aa-3b008dbb9896" />

*Strafe graph: Speed, accuracy, shots, hits and jumps of the last 5 seconds.*
 
<img width="1920" height="1080" alt="20261212014949_1" src="https://github.com/user-attachments/assets/22419646-d5b1-4665-bcb4-cec73fb5b5fb" />

*Weapon Menu: Equip every weapon or knife.*
 
<img width="1920" height="1080" alt="20261212015140_1" src="https://github.com/user-attachments/assets/c96f06aa-f6ca-44c3-a9aa-7ced06e0177d" />

*Settings: All settings in one place.*
 
---
 
## Installation
 
### 0. Download PracticeUtils

On this page, click the green **Code** button and choose **Download ZIP**.

<img width="1280" height="720" alt="0-download-zip" src="https://github.com/user-attachments/assets/a70ecae8-571f-4737-8d01-b3901ad765b4" />

### 1. Open the game properties

In your Steam **Library**, right-click **Counter-Strike 2** and choose **Properties...**

<img width="1280" height="720" alt="1-open-properties (1)" src="https://github.com/user-attachments/assets/3febd512-de4e-4c71-a149-d64012b9a554" />

### 2. Add the launch options

On the **General** tab, scroll down to **Launch Options** and add:

```
-disable_workshop_command_filtering +exec practiceutils/main
```

`-disable_workshop_command_filtering` is required for the script to work on workshop maps.

<img width="1280" height="720" alt="2-launch-options (1)" src="https://github.com/user-attachments/assets/488ecde1-bcf8-48d5-853c-07c62caf9fcb" />

### 3. Open the game folder

Still in Properties, go to **Installed Files** and click **Browse...**

<img width="1280" height="720" alt="3-browse-files (1)" src="https://github.com/user-attachments/assets/a42a3d5a-2fc5-432c-a35d-396489d320d2" />

### 4. Go to the `cfg` folder

Open **`game`** → **`csgo`** → **`cfg`**.

With a default Steam install, the full path is:

```
C:\Program Files (x86)\Steam\steamapps\common\Counter-Strike Global Offensive\game\csgo\cfg
```

<img width="1280" height="720" alt="4-open-cfg-folder (1)" src="https://github.com/user-attachments/assets/164a7616-ad6c-40fd-8251-ff6a5857c28b" />

### 5. Copy the `practiceutils` folder

Open the downloaded zip and drag the **`practiceutils`** folder into `cfg`.

<img width="1280" height="720" alt="5-copy-practiceutils" src="https://github.com/user-attachments/assets/bdc76422-4a08-48e6-b5fb-6d57efcfb54b" />


> [!IMPORTANT]
> Make sure `main.cfg` sits directly inside `cfg\practiceutils\` and not in a nested folder like `cfg\practiceutils\practiceutils\`.

### 6. Open `main.cfg`

Open **`cfg\practiceutils\main.cfg`** in the text editor of your choice. We use VS Code: right-click `main.cfg` → **Open with Code**.

<img width="1280" height="720" alt="6-open-main-cfg" src="https://github.com/user-attachments/assets/68985e10-b93f-4d46-82bb-46c19fde222e" />

### 7. Set your binds

Search the file for **`<YOUR_`** (<kbd>Ctrl</kbd> + <kbd>F</kbd>) and replace every placeholder, including the `< >`, with your own keys and binds. Each section in the file explains what goes there.

```diff
- bind "<YOUR_KEY>" "+practiceutils"
+ bind "n" "+practiceutils"
```

<img width="1280" height="720" alt="7-edit-binds" src="https://github.com/user-attachments/assets/aadaeb3e-4820-4acb-99de-ad6e7447fb21" />

Save the file. That's it. Start Counter-Strike 2 and the config loads automatically.

Join an offline map and press your `+practiceutils` key. Enjoy!
 
---
 
## Controls
 
Press **[RELOAD]** to open the toolbar. The hint line at the bottom of the screen always shows the keys for whatever is open. If you'd rather use another key, turn off `reload_open_toolbar` and bind `prac_toolbar` instead.
 
| Key | Action |
|---|---|
| [RELOAD] | Opens the toolbar. In a menu: back, or close. |
| [USE] | Selects, runs or toggles. |
| [INSPECT] | A second action in some menus (delete, teleport, ...). |
| ESC | Closes the menus one by one. With none open it opens the game menu as usual. |
| `menu_left` / `menu_right` | Move through the menu. |

The toolbar is built so your mouse focus is never unnecessarily taken away. Instead of navigating bulky menus, you control everything with the keys above—keeping your hands on your mouse and keyboard at all times.

Almost everything also has a console command. Type `practiceutils` in the console for the full list.
 
---
 
## Host and other players
 
The toolbar, the menus, the settings window and the console commands are host only. Settings apply to the whole server: godmode, NoBlind, X-Ray and so on affect everybody.
 
| Feature | Host | Other players |
|---|---|---|
| Toolbar, menus, settings window | yes | no |
| Console commands | yes | no |
| Chat commands (`.weaponsmenu`, `.switch`, `.spectate`, `.equip`) | yes | yes |
| Teleport with position triangles and spawn squares | yes | yes |
| QuickSpectate with [TAB] | yes | yes |
| Give a bot your weapon with [USE] | yes | yes |
| Weapon menu | yes, with knives | yes, own menu without knives |
| Recorded in REPLAY (when not in noclip) | yes | yes |
| Rethrow buttons | own grenades | no |
| Grenade history, air time, damage and flash lines | everybody's | everybody's |
| Keypress overlay | own keys (ON) and the watched player's (SPEC) | the watched player's, while spectating |
| Strafe graph | own speed, or the watched player's while spectating | own speed, or the watched player's while spectating |
| Show spread, show game decals | yes | no |
| Show custom impacts | everybody's | everybody's |
 
---
 
## Commands
 
| Command | Description |
|---|---|
| **General** | |
| `practiceutils` | Lists all commands. |
| `-practiceutils` | Removes every entity the script created. |
| `prac_toolbar [on/off]` | Opens or closes the toolbar. |
| `prac_toolbar_focus` | Switches between the category row and the button row of the toolbar. |
| `menu_left` / `menu_right` | Moves left / right in the open menu. |
| `menu_use` | Activates the selected entry in the open menu. |
| `prac_settings [on/off]` | Opens or closes the settings window. |
| `-prac_hud` | Closes the toolbar and the settings window. |
| `-prac_menu` | Closes only the top menu, for example the settings window first and the toolbar next. |
| `prac_teleport [on/off]` | Opens or closes the teleport menu. |
| `weaponmenu` / `wmenu` `[on/off]` | Opens or closes the weapon menu. |
| **Positions** | |
| `savepos` | Saves your position, view, stance, weapon and team. |
| `loadpos --pos <n> --player <name\|me>` | Teleports a player to a saved position. |
| `backpos` | Teleports you to where you were before your last teleport. Again: back there. |
| `listpos` | Lists the saved positions. |
| `clearpos [index]` | Deletes one saved position, or all of them without an index. |
| `managepos [on/off]` | Opens or closes the POS MANAGE menu. |
| `tp [source] <target>` | Teleports the source (default: you) to the target. |
| `swap [player]` | Swaps positions with the player in your crosshair or the named one. |
| `printpos` | Prints your position and angles. |
| `printplayerpos` | Prints the positions of all players. |
| `listspawns` | Lists the spawn points of the map. |
| `spawnsquares [on/off]` | Spawn squares. |
| `postriangles [on/off]` | Position triangles. |
| **Bots** | |
| `placebots [T/CT]` | Places bots on the saved positions, optionally only one team's. |
| `bot_place2` | Places a bot at your crosshair (adds one if there are none). |
| `bot_attack [name] [0/1]` | The bot shoots / stops (crosshair or name). |
| `bot_attack2 [name] [0/1]` | The bot holds attack2 / lets go. |
| `bot_attack2_tap [name]` | The bot presses attack2 once (one zoom step, for example). |
| `bot_use [name] [0/1]` | The bot holds use / lets go (doors, defusing, picking up). |
| `bot_duck [name] [0/1]` | The bot ducks / stands. |
| `bot_inspect [name]` | The bot inspects its weapon. |
| `bot_weapon [name] [weapon]` | Gives a bot a weapon (default: the one in your hand). |
| `banish` | Moves the player in your crosshair to the spectators, or kicks the bot. |
| `kickbots` | Kicks all bots. |
| **Grenades** | |
| `rethrow [type]` | Rethrows your last grenade, or your last `smoke`, `flash`, `he`, `molotov` or `decoy`. |
| `rethrow_history [on/off]` | Opens or closes the grenade history. |
| `clearnades` | Clears all grenades, smokes and fires included. |
| `csafap_export [on/off]` | Opens or closes EXPORT TO CSAFAP. |
| `screenshot_callback` | Bind it together with your screenshot key: EXPORT TO CSAFAP's photo mode then ends right after the screenshot. |
| **Replay** | |
| `execute_record` | Starts or stops a recording. |
| `execute_play` | Starts the replay, or aborts it (countdown included). |
| `execute_pause` | Pauses or unpauses the replay. |
| `execute_loop [on/off]` | The replay starts over when it ends or all its bots are dead. |
| `execute_manage [on/off]` | Opens or closes REPLAY MANAGE. |
| `execute_export [on/off]` | Opens or closes EXPORT REPLAY: writes all replays into the console, to save them as a file. |
| `execute_import [on/off]` | Opens or closes IMPORT REPLAY: loads a replay file saved with EXPORT REPLAY. |
| `execute_clear_last` | Deletes the last recording. |
| `execute_clear_all` | Deletes all recordings. |
| **LineupFinder** | |
| `lineup_target [1-6]` | Opens the target zone editor, optionally with a zone selected. |
| `lineup_scan [on/off]` | Opens the scan setup (yaw, pitch, step). Throw a grenade to start. |
| `lineup_abort` | Aborts a running scan. |
| `lineup_menu [on/off]` | Opens or closes the results. |
| `lineup_dump` | Prints all found lineups to the console and opens it. |
| `lineup_clear` | Deletes all zones and results. |
| **Toggles** | |
| `xray [on/off]` | X-Ray glow on all players. |
| `noblind [on/off]` | Flashbangs blind nobody. |
| `godmode [on/off]` | Players and bots take no damage. |
| `autoregen [on/off]` | Health regeneration. |
| `mending [on/off]` | Kevlar is restored as soon as it drops. |
| `printdamage [on/off]` | Damage lines in the message feed. |
| `printflash [on/off]` | Flash duration lines. |
| `printnade [on/off]` | Grenade air time lines. |
| `printspotted [on/off]` | Who spotted whom first. |
| `strafegraph [on/off]` | Everybody's strafe graph. |
| **Map props** | |
| `repair_props` | Respawns every broken prop (`prop_dynamic`, `prop_door_rotating`). |
| `autorepair_props [on/off]` | Repairs props as soon as they break. |
| `list_props [filter]` | Lists the tracked props (filter, e.g. `broken`, `door`, `glass`). |
| **Spectating** | |
| `spectate [name]` | Spectates the named player or the one in your crosshair. Again to leave. |
| `spectate_stop` | Everybody stops spectating. |
| **Settings** | |
| `settings` | Lists all settings with their values. |
| `settings --<setting> <value> ...` | Changes settings (see [Settings](#settings)). |
| `settings --addspawn { ... }` | Adds a custom spawn (see [Custom spawns](#custom-spawns)). |
| `settings --clearspawns` | Removes the custom spawns of the map. |
| **Chat (every player)** | |
| `.weaponsmenu` / `.weaponmenu` | Opens your own weapon menu. |
| `.switch` | Switches your team (keeps your position). |
| `.spectate [name]` | Spectates a player; again to leave. |
| `.equip [name] [weapon]` | Gives a bot a weapon (default: the one in your hand). |
 
On/off arguments take `on`/`off`, `true`/`false`, `yes`/`no` or `1`/`0`; without one the toggle flips.
 
---
 
## Settings
 
Change them in the settings window, or with `settings --<setting> <value>`. To keep them, export them from the settings window (EXPORT SETTINGS) into `settings.log`, which runs at every map start.
 
| Setting | Default | Values | Description |
|---|---|---|---|
| **POS UTIL** | | | |
| `postriangles_keepangle` | off | on/off | Teleporting with a position triangle keeps your view angle. |
| `postriangles_keepweapon` | off | on/off | Teleporting with a position triangle keeps the weapon in your hand. |
| `postriangles_reach` | 300 | 50-1000 units | How far away you can use a triangle. |
| `spawnsquares_keepangle` | on | on/off | Teleporting with a spawn square keeps your view angle. |
| **MISC** | | | |
| `godmode` | on | on/off | Players and bots take no damage. |
| `autoregen` | off | on/off | Health regeneration (`sv_regeneration_force_on`). |
| `mending` | on | on/off | Kevlar is restored as soon as it drops. |
| `teamswitch_keepposition` | on | on/off | A team switch keeps your position instead of respawning you. |
| `teamswitch_keepweapon` | off | on/off | A team switch keeps your equipment. |
| `autorepair_props` | off | on/off | Repairs props as soon as they break. |
| `autorepair_delay` | 1 | 0-640 ticks | Delay before a prop is repaired (64 ticks = 1 s). |
| `debugmode` | off | on/off | Debug output for development. |
| **REPLAY** | | | |
| `exec_countdown` | on | on/off | Countdown before recording and replaying. Everybody who isn't in noclip is held in place until it ends. Spawn squares and position triangles still work. |
| `exec_countdown_seconds` | 3 | 1-10 s | Length of the countdown. |
| `exec_max_length` | 120 | 10-600 s | A recording stops by itself after this long. |
| **LINEUPS** | | | |
| `lineup_max_projectiles` | 200 | 1-400 | Simulated grenades in flight at once during a scan. |
| `lineup_scan_speed` | 3.0 | 1.0-8.0 | `host_timescale` during a scan. |
| `lineup_zone_padding` | 8.0 | 0-64 units | Space added around each target zone. |
| `csafap_photo_timeout` | 10 | 3-30 s | EXPORT TO CSAFAP's photo mode ends after this long without a screenshot. |
| **VISUALS** | | | |
| `xray` | on | on/off | See all players through walls. |
| `postriangles` | off | on/off | Position triangles. |
| `spawnsquares` | on | on/off | Spawn squares. |
| `noblind` | on | on/off | Flashbangs blind nobody. |
| `floating_damage_text` | on | on/off | Floating damage numbers. |
| `floating_damage_color` | 0 | 0-5 | Their color: red, white, yellow, orange, lime, cyan. |
| `tab_spectate` | on | on/off | QuickSpectate with [TAB]. |
| `use_equip_weapon` | on | on/off | Give a bot your weapon with [USE]. |
| `pip_preview` | on | on/off | Grenade preview camera. |
| `grenade_trails` | on | on/off | Grenade flight trails. |
| `follow_nades` | off | on/off | A fullscreen camera follows your grenade. |
| `toolbar_help` | on | on/off | The help line above the toolbar. |
| `reload_open_toolbar` | on | on/off | [RELOAD] opens the toolbar. Off: bind `prac_toolbar` to a key instead. |
| `esc_close_menus` | on | on/off | ESC closes the menus one by one. Off: bind `-prac_menu` to a key instead. |
| `show_spread` | off | on/off | Your weapon's true inaccuracy and spread where your bullets go, with a static crosshair in the center (`weapon_debug_spread_show`). |
| `show_game_decals` | on | on/off | Show the game's bullet holes and blood (`r_csgo_render_decals`). Only changes your own screen. |
| `show_impacts` | off | on/off | A glowing dot where the bullets of players and bots hit, visible through walls: green for an accurate shot, red for an inaccurate one. |
| `impact_mode` | first | first/all/last (0-2) | Shows a dot at a bullet's first impact, at all of its impacts or only at its last impact. |
| `impact_double_brightness` | off | on/off | Two effects on top of each other for every dot, so it is twice as bright. |
| `impact_stay` | 1 | 0-5 s | How long the last dot stays when no bullet follows. |
| `impact_trail` | 0.1 | 0-0.5 s | How long older dots take to fade out once the next bullet hits. With an AK, 0.1 shows one older dot, 0.3 three and 0.5 five. |
| `impact_fade` | 0.5 | 0-2 s | How long the last dot takes to fade out after it has stayed. |
| **SOUNDS** | | | |
| `play_sounds` | on | on/off | Play the script's sounds. Off: no sounds at all. |
| `sound_volume` | 0.2 | 0-1 | Volume of the host's sounds (sets `snd_toolvolume` before each one). |
| `ai_voices` | on | on/off | Spoken confirmations. Off: a generic feedback sound instead. |
| `no_ambient_sound` | off | on/off | Turns off the map's ambient sound until the map is loaded again. |
| **LOGGING** | | | |
| `print_damage` | on | on/off | Damage lines. |
| `print_flash` | on | on/off | Flash duration lines. |
| `print_nade` | on | on/off | Grenade air time lines. |
| `print_spotted` | off | on/off | Who spotted whom first. |
| `message_lifetime` | 8 | 1-60 s | How long a line stays in the message feed. |
| `strafe_graph` | off | on/off | Your speed of the last 5 s, with your shots and jumps rated. |
| `strafe_graph_x` | 0 | -2047 to 2047 | Graph position right of its place above the toolbar (set it with MOVE in the settings window). |
| `strafe_graph_y` | 0 | -2047 to 2047 | Graph position below its place above the toolbar. |
| `strafe_graph_low_fps` | off | on/off | A simpler graph for more fps, drawn half as often. |
| `strafe_graph_footsteps` | on | on/off | A blue line at 135 u/s, the speed from which your steps can be heard. |
| `strafe_graph_pause` | off | on/off | Stops after 0.5 s standing still, so your last movement stays in view. |
| `strafe_graph_share_toolbar` | off | on/off | Sits in the toolbar's place and gives way while the toolbar is open. |
| `keypresses` | spec | off/spec/on (0-2) | Keypress overlay: off, only while spectating, or always. |
| `keypresses_x` | 5 | 0-8191 | Overlay position from the left edge (set it with MOVE in the settings window). |
| `keypresses_y` | 690 | 0-8191 | Overlay position from the top edge. |
 
---
 
## Custom spawns
 
On unsupported maps the script automatically places spawn squares at any spawn location, including wingman and casual spawns. 
For only competitive spawns, you can add official support to a map by creating a map-specific cfg file in `\game\csgo\cfg\practiceutils\maps`.
 
Spawns are added with this command:
 
```
settings --addspawn { label "..." id "..." origin "x y z" angles "pitch yaw roll" color "r g b a" [idangle "pitch yaw roll"] [idcolor "r g b a"] }
```
 
- `label`: the name shown on the square.
- `id`: the number on the square.
- `origin`, `angles`: where you spawn and where you look.
- `color`: the square's color.
- `idangle` (optional): how the number and square are turned. The default is `0 0 0`.
- `idcolor` (optional): how the number is colored. The default is white at half the square's alpha.
 
```
settings --addspawn { label "[T] Spawn" id "1" origin "-2994 1312 -127.07" angles "0 -27 0" color "222 155 53 255" }
```
 
`settings --clearspawns` removes them again.
 
---
 
## FAQ
 
**Q1: Is it safe to use PracticeUtils?**
 
> Yes. PracticeUtils is built completely with tools provided by Valve. It requires sv_cheats 1 to work, so it's limited to your local practice server.
 
**Q2: Does it work on workshop maps?**
 
> Yes, with the launch option `-disable_workshop_command_filtering`.
 
**Q3: I get an error when trying to `exec practiceutils/main`, or when starting the game...?**
 
> If you get the following error, you put the practiceutils folder in the wrong location.
>
> ```
> exec practiceutils/main
> [InputService] exec: couldn't exec '{*}cfg/practiceutils/main.cfg', unable to read file
> ```
>
> Most likely you accidentally placed it in the directory for the old game CS:GO (instead of CS2).
>
> `..\steamapps\common\Counter-Strike Global Offensive\game\csgo\cfg\practiceutils` ✅
>
> `..\steamapps\common\Counter-Strike Global Offensive\csgo\cfg\practiceutils` ❌ 
>
> `..\steamapps\common\Counter-Strike Global Offensive\game\csgo\cfg\practiceutils\practiceutils` ❌ 
>
> `..\steamapps\common\Counter-Strike Global Offensive\game\csgo\cfg\practiceutils-main\practiceutils` ❌ 
>
> If you are on Linux, make sure you wrote `exec practiceutils/main` correctly, as it is case-sensitive.
 
**Q4: Does it support multiplayer? Can my friends join me?**
 
> Yes. The toolbar, the menus and the console commands are limited to the host. Everybody can use the position triangles and spawn squares, QuickSpectate, the chat commands and their own weapon menu, and gets recorded in replays. See [Host and other players](#host-and-other-players).
 
**Q5: How do I open the toolbar?**
 
> First activate PracticeUtils with `+practiceutils` or your defined bind, if not done already. Then press [RELOAD]. Navigate the toolbar with `menu_left` / `menu_right`, [USE] selects, [RELOAD] goes back. The line at the bottom of the screen always shows the keys for whatever is open. `menu_left` / `menu_right` need to be bound in the main.cfg. See [Installation](#installation). If you'd rather open it with another key, turn off `reload_open_toolbar` and bind `prac_toolbar`.
 
**Q6: How do I see all commands?**
 
> Type `practiceutils` in the console. Every command can be bound to a key.
 
**Q7: My settings are gone after a restart. How do I keep them?**
 
> Open the settings window and click EXPORT SETTINGS. The script writes your changed settings into the console. Save them as `settings.log` with the console's "Save to Log" feature, then click TEST to check the file. From then on it runs at every map start. A gold dot marks settings that aren't exported yet.
 
**Q8: Are my saved positions and the grenade history kept?**
 
> Yes, per map.
 
**Q9: How do I record an execute?**
 
> 1. Open REPLAY in the toolbar and press Record. Everybody who isn't in noclip is recorded.
> 2. Play your part and press [RELOAD] to finish.
> 3. Record the next role. The roles you already have play along, so the timing fits.
> 4. Press Replay: bots play every role back, with their movement, aim, shots, grenades, weapon switches and bomb plants.
>
> In Manage you can switch roles on and off, delete them and see their paths in the world.
 
**Q10: How do I share a replay?**
 
> Press EXPORT in REPLAY. The replays are written into the console; follow the instructions on screen to save them as a file ("Save to Log"). This file can then be shared with anyone. To load a replay file, press IMPORT and type the file name in the chat.
 
**Q11: How do I use LineupFinder?**
 
> 1. **Target**: first you need to define at least one target zone. Open the **Target** menu for that.
> 2. **Scan**: set the yaw and pitch range and the angle step, then throw a grenade. Its technique (left, right or both clicks, jump, duck, W / A / S / D jump throws) is used for every simulated throw. While you line up the throw, the scan range is drawn on screen.

> [!TIP]
> Use [INSPECT] for desubticked W-Jumpthrows. Without desubticking W-Jumpthrows are very inaccurate, leading to distorted scan results.

> 3. Wait for the scan. [RELOAD] aborts and jumps to the **Results** menu if lineups were already found, [INSPECT] hides the simulated grenades.
> 4. **Results**: step through the throws that landed in a zone; [USE] teleports you to the lineup. The dots next to the menu show if the scan steps around it hit too (grey: no hit). This helps identifying lineups with more room for error. **Dump** prints them all to the console as setpos lines.
 
**Q12: Can I make a scan faster?**
 
> Scan a smaller yaw and pitch range, or use a bigger angle step: the number of throws drops fast. A higher `lineup_scan_speed` or `lineup_max_projectiles` doesn't automatically make a scan faster, but depending on your PC specs playing around with the values could help.
 
**Q13: Can I reposition the keypress overlay or the strafe graph?**
 
> Yes. In the settings window (LOGGING > Keypress overlay or Strafe graph), click MOVE. Pick up the box, move the mouse, click to drop it, and press [USE] to confirm.
 
 
**Q14: I found a bug or have an idea. Where do I go?**
 
> For bugs, open an issue here on GitHub. Enable DebugMode if possible and attach your console log and a screenshot/recording. For feature discussions join [CSAFAP Discord](https://discord.com/invite/FdRTp3XaCG).
 
---
 
## Pricing
 
**PracticeUtils is strictly non-commercial, so absolutely free!**
 
I've created this project as an easy-to-install and easy-to-use alternative to all the subscription-based practice tools, which are usually written in CounterStrikeSharp.
 
If you want to support this passion project, feel free to leave a star on this repo.
 
If you insist on leaving a donation: [**Steam Trade Link**](https://steamcommunity.com/tradeoffer/new/?partner=147615456&token=BeNwKutA)

Huge thanks to Becke for supporting this project with a donation 🤍
 
## Shoutouts
 
| | |
|---|---|
| [**.FNScence**](https://www.youtube.com/@FNScence) | Check out the 'CSAFAP HUB' website and his YouTube channel for hundreds of grenade lineups and advanced strategies! His work brought me into CS2 configs. |
| [**SneakyBikiMeh**](https://github.com/sneakybikimeh) | Helped a lot with feedback, ideas and styling. Watch out for 'Pragwee' - another cfg + cs_script project pushing the limits of what's possible. |
| [**Mii Fanboy**](https://www.youtube.com/@miifanboy) | Check out his cs_script tutorial series on YouTube. Episode 10 'Run your scripts in any map easily' inspired me to create PracticeUtils. |
| [**ValveResourceFormat**](https://github.com/ValveResourceFormat) | Thanks to all the people working on the 'Source 2 Viewer'. Developing this script wouldn't be possible without their amazing work. |
| [**HOUNGOUNGAGNE**](https://www.youtube.com/@HOUNGOUNGAGNE69) | Our strafe graph is heavily inspired by HOUNGOUNGAGNE's COPE. Check out his YouTube channel and his amazing COPE workshop map. |
| [**Aveyo**](https://github.com/AveYo) | I learned some advanced console tech from his cfgs. The logflag toggle is stolen from his benchmark config. |
| **LLMs** | DeepSeek and Claude were used to speed up the development. |
| **TTS** | Kokoro was used to generate the AI voices. |
 
## Links
 
| | |
|---|---|
| [**DISCORD**](https://discord.com/invite/FdRTp3XaCG) | For discussions and questions about PracticeUtils join the CSAFAP discord server. Read the rules and behave. |
| [**YOUTUBE**](https://www.youtube.com/@xLeiti) | Here you can see new WIP features before they get officially released to PracticeUtils. |
| [**CSAFAP HUB**](https://csafap.com) | The all-in-one CS2 library for meta nades, strategies, instant cheat sheets, gameplay guides and much more. |
| [**PracticeAim**](https://github.com/xLeiti/PracticeAim) | Do you want to train your aim instead? Download PracticeAim - the strafe graph in its own lightweight config. |
 
---
 
 
[![License: PolyForm Noncommercial 1.0.0](https://img.shields.io/badge/License-PolyForm%20Noncommercial%201.0.0-lightgrey.svg)](https://polyformproject.org/licenses/noncommercial/1.0.0)
