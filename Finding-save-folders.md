# Finding save folders

Each game needs at least one **save location**: the folder (or files) VN Shelf copies between your
PCs. A game page has four ways to set one, and you can combine them.

## Auto-detect
Looks at the game's files and suggests folders, with a count of the files in each. Folders that
already hold files are the most likely.

**Engines it recognises:**

| Engine | Recognised by | Usual save location |
|---|---|---|
| KiriKiri | `*.xp3` | `<game>/savedata` |
| Ren'Py | `renpy/` | `<game>/game/saves`, `<appdata>/RenPy/<name>` |
| RPG Maker MV / MZ | `www/js/rpg_core.js`, `js/rmmz_core.js` | `<game>/www/save`, `<game>/save` |
| RPG Maker XP / VX / Ace | `*.rgss*a` | `Save*.rvdata2` etc. in the game folder |
| RPG Maker 2000 / 2003 | `RPG_RT.ldb` | `Save*.lsd` in the game folder |
| SiglusEngine | `Scene.pck` | `<game>/savedata` |
| BGI / Ethornell | `BGI.exe`, `sysprg.arc` | `<game>/UserData` |
| CatSystem2 | `cs2.exe` | `<game>/savedata` |
| AliceSoft System 4 | `*.ain`, `*.ald` | `<game>/SaveData` |
| Artemis | `*.pfs` | `<game>/save` |
| YU-RIS | `*.ypf` | `<game>/savedata` |
| NScripter / ONScripter | `nscript.dat`, `*.nsa` | `save*.dat`, `gloval.sav` in the game folder |
| Unity | `*_Data/app.info` | `<locallow>/<company>/<product>` |
| age rUGP | `rugp.exe`, `*.rio` | `<documents>/age/<name>` (matched by its `.rio.ici` file) |

It also finds:
- folders named like save folders inside the game folder (`save`, `savedata`, `UserData`,
  `Vmreg`, `*_savedata`…)
- loose `*.sav` / `*.save` files in the game folder
- folders **named after the game** in AppData (Roaming, Local, LocalLow), Documents, `My Games`
  and Saved Games, including one level inside the developer's folder (`AppData\枕\サクラノ刻`)

See [[Known save locations]].

## Save once
For games auto-detect can't place:
1. Press **Save once…** and **Start the game**.
2. In the game, make one save (or start a new game and save).
3. Close the game.

VN Shelf then lists every file created or changed while the game ran, across the game folder,
AppData, Documents and Saved Games. Programs that constantly write files (browsers, Discord,
Windows, caches, logs) are left out. Folders named after the game, and files that look like saves,
are ranked first. Tick the right folder and press **Use selected**.

## Choose folder… / Type a path…
If you already know the folder, pick it, or paste its path. These all work:
- a full path: `C:\Users\you\AppData\Roaming\Studio\Game`
- `%APPDATA%\Studio\Game`, `%LOCALAPPDATA%\…`, `%USERPROFILE%\…`
- a placeholder path: `<appdata>/Studio/Game`

## Portable paths
VN Shelf stores locations with placeholders, so they work on every PC regardless of username,
drive letter or where the game is installed:

| Placeholder | Means |
|---|---|
| `<game>` | the game's folder on this PC |
| `<appdata>` | `%APPDATA%` (AppData\Roaming) |
| `<localappdata>` | `%LOCALAPPDATA%` (AppData\Local) |
| `<locallow>` | AppData\LocalLow |
| `<documents>` | your Documents folder (including when it's moved into OneDrive) |
| `<savedgames>` | Saved Games |
| `<home>` | your user folder |

A folder outside all of these is marked **this PC only**: the other PC needs the exact same path.

## Limiting a location to some files
**Files…** on a save location sets patterns:
- **Only these files**, for example `Save*.rvdata2, *.sav`
- **Skip these files**

`*` matches anything within a name, and `**` matches across folders.

## Safety limits
Some locations are refused, because they would sync far more than saves:
- whole drives, system folders, AppData itself, a whole `My Games`, the whole game folder (pick its
  save subfolder, or limit it to the save files), and the folder VN Shelf syncs through

Programs, videos, archives, caches, logs and files over 64 MB are never synced. A location over
50 MB or 1000 files asks for confirmation; over 500 MB or 5000 files is refused. See
[[Conflicts and safety]].
