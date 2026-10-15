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

**When the files don't show the engine:** for a game linked to VNDB, VN Shelf asks VNDB which
engine the game's release uses and suggests that engine's usual save folder. Auto-detect then says
"VNDB says this is a … game".
- It uses the engine of the official Japanese Windows release first, then other official Windows
  releases. Fan ports and console versions are skipped.
- Only the most likely engine counts. If VN Shelf doesn't know that engine (Ever17's official
  release uses "MAGES. Engine", for example), there's no hint.
- It's only a hint. An engine recognised from the files always wins, VNDB isn't asked at all in
  that case, and a save folder that already has files in it still ranks higher. Folders you set
  yourself are never changed.
- The game page header shows **Engine (VNDB): …** for these games. VNDB's answer is kept on that
  PC for a week.

See [[Known save locations]].

## Found while you play
For a game without a save folder, just press **▶ Play**:
1. Play as usual, and save at least once.
2. Close the game.
3. VN Shelf asks **Where does this game save?** and lists the places that changed while the game
   ran: the game folder, AppData, Documents and Saved Games, plus registry keys (see below). Tick
   the right one and press **Use selected**. The first upload follows straight away (or, if your
   other PC already uploaded saves for this game, you choose which to keep).

How it decides:
- Programs that constantly write files are left out: browsers, Discord, Steam, sync apps, GPU and
  shader caches, Windows itself, logs and temp files.
- Folders named after the game, and files that look like saves, are ranked first and ticked.
- **Ask me next time** if you didn't save that session: it looks again the next time you play.
- **Somewhere else…** to pick the folder yourself.

## Registry saves
A few games (mostly older ones) keep their saves or cleared-route data in the Windows registry,
under `HKEY_CURRENT_USER\Software\<maker>\<game>`, instead of in files. VN Shelf can sync those:
- **Found while you play** also lists registry keys named after the game that changed while it ran.
  It's ticked when no save folder was found; otherwise tick it to sync it alongside the files.
- **Type a path…** also accepts a key: `HKEY_CURRENT_USER\Software\Maker\Game` (or `HKCU\…`).

The key is stored as a small file next to the save files, so conflicts, History and Restore work
exactly as for files. For safety, VN Shelf only ever touches keys at least two levels inside
`HKEY_CURRENT_USER\Software`, never anything machine-wide or belonging to Windows, and it checks
an export is complete before writing anything into the registry. Registry saves sync on Windows only.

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
