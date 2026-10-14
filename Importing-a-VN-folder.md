# Importing a VN folder

**Import folder…** (top bar) adds many games at once. It's the fastest way to set up a big
collection such as `D:\VN` or `E:\Games\Visual novels`.

![Import folder: every game found and matched on VNDB](https://raw.githubusercontent.com/stagefuel/vn-shelf/main/docs/screenshots/import.png)

## What happens
1. **Choose the folder.** VN Shelf looks through it and its subfolders (up to four levels deep).
2. **Each game's folder and main program are found.** A folder counts as a game once it holds a
   program that isn't one of these:
   - an installer or uninstaller (`setup.exe`, `unins000.exe`)
   - a config tool (`MalieCfg.exe`, `config.exe`)
   - a crack or patcher (`Cracker.exe`, `*patch*.exe`)
   - an updater, or a Locale Emulator / ntleas helper

   When there are several programs, VN Shelf prefers:
   - the one named like the folder
   - Unity's `Game.exe` next to `Game_Data`
   - otherwise, the largest one
3. **Folder names are cleaned up into titles.** Brand tags in brackets (`[light]`, `【…】`) and
   version numbers (`v1.05`, `+v115`) are removed.
4. **Each game is matched on VNDB**, one at a time, so VNDB isn't flooded.
5. **You review the list:**
   - untick anything that isn't a game
   - pick a different program from the drop-down
   - type a better title and press **Search** to match on VNDB again
   - press **×** to not link a game to VNDB
6. **Import selected.** Each game gets:
   - its VNDB cover, description and tags
   - its **save folder, set automatically** when auto-detect finds one that already has files in it
     and passes the safety checks

At the end, VN Shelf tells you how many games got a save folder. Open the others and use
**Auto-detect**, or just press **Play** and VN Shelf finds the save folder while you play (see [[Finding save folders]]).

Games already in your library (same program or folder) are left out of the list.

## Tips
- Import works best on folders laid out as one folder per game. Brand folders above them
  (`light\`, `age\`) are fine.
- Disc images (`.iso`, `.mdf`) and archives (`.rar`, `.zip`) aren't games until they're installed or
  extracted.
- VNDB matches are usually right, but check games with very short or generic names.
