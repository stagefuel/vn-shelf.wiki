# Getting started

## 1. Download
Get `VN-Shelf-<version>-portable.exe` from the
[Releases page](https://github.com/stagefuel/vn-shelf/releases). It's a single file you run
directly, with nothing to install. Keep it somewhere permanent (for example `Documents\VN Shelf`),
because updates replace this file.

Windows may show **"Windows protected your PC"**, because the file isn't code-signed. Click
**More info**, then **Run anyway**.

## 2. First run
VN Shelf asks two things:
1. **A name for this PC**, such as *Desktop* or *Laptop*. The other PC uses this name when it tells
   you where newer saves came from.
2. **Where to keep saves.** Pick **Google Drive (sign in)**, or one of the synced folders VN Shelf
   found on your PC (Google Drive for desktop, OneDrive, Dropbox, iCloud Drive, MEGA, pCloud,
   Box, Syncthing), or **Another folder…** for a NAS share or USB drive.
   **Choose the same option on every PC.** See [[Where saves are kept]].

You can also pick the language here (Automatic, English or 日本語).

## 3. Add your games
- **One game:** drag its `.exe` (or a shortcut to it) onto the VN Shelf window, or use **+ Add game**.
  Pick the match from VNDB to get its cover, description and tags.
- **On your second PC,** adding a game the first PC already added offers **Set up on this PC**, so it
  isn't added twice.
- **A whole folder of games:** use **Import folder…**. See [[Importing a VN folder]].

![A game page](https://raw.githubusercontent.com/stagefuel/vn-shelf/main/docs/screenshots/game.png)

## 4. Make sure each game has a save folder
Open a game. If **Save locations** is empty, use **Auto-detect**, or just press **Play**: VN Shelf finds the save folder while you play. Or **Choose folder…**.
See [[Finding save folders]]. Games without a save folder still launch, but their saves don't sync.

## 5. Play
Press **▶ Play**. VN Shelf:
1. downloads newer saves from your other PC, if there are any
2. starts the game
3. uploads your saves when you close it

While it checks and downloads, the button reads **Syncing saves…**. A bigger sync shows a progress
bar with how many files and MB are done.

## 6. Leave it running (optional)
Closing the window keeps VN Shelf in the tray, where it keeps your saves in sync. You can also have
it start with Windows. See [[Running in the background]].

## On your second PC
Install VN Shelf the same way and choose the **same** storage option. Your library appears with
each game marked **Not on this PC**. Press **Play** once and show VN Shelf where that game's `.exe`
is on this PC. The save locations are already set up, because they're stored as portable paths that
work on any PC.

To give the second PC the same look, use **Settings → General → Copy settings from another PC…**.
It copies the theme, fonts, background picture, language, sorting and similar preferences. Where
saves are kept, the PC's name and its programs stay as they are.
