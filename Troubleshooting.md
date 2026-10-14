# Troubleshooting

**"Windows protected your PC" when starting VN Shelf.**
The `.exe` isn't code-signed. Click **More info**, then **Run anyway**.

**The game closed, but VN Shelf still says Playing.**
Some games keep a helper process running, or start in an unusual way. Press **Stop tracking** on
the game's page. VN Shelf then treats the game as closed and uploads.

**A game I just added on my other PC isn't in the list yet (Google Drive).**
VN Shelf first shows the library from last time, then refreshes it from Drive a second or two
later. Give it a moment. If it's still missing, the other PC may not have finished uploading.

**I closed VN Shelf but it's still running.**
Closing the window keeps it in the tray so saves keep syncing. Right-click the tray icon and choose
**Quit**, or make the X quit in **Settings → General → When you close the window**.

**"The game is open".**
VN Shelf won't download saves while that game is running, because the open game could write its
older saves back over them. Close the game (check the system tray too), then press **Try again**.

**A game asks for administrator rights.**
Some games need them. VN Shelf shows Windows' permission prompt; choose **Yes** to start the game.
Choosing **No** starts nothing and changes nothing.

**"Shared folder not reachable".**
In synced-folder mode, the sync app (Google Drive, OneDrive, Dropbox…) must be running and signed
in. You can play anyway; saves upload once the folder is back.

**"Still downloading".**
The other PC's saves haven't finished arriving through your sync app. Wait a moment and press
**Retry**. VN Shelf never copies a half-downloaded save.

**"Open on <other PC>?"**
VN Shelf thinks the game is running on your other PC. If you closed it there, give the sync a
moment and retry, or press **Play anyway**.

**Auto-detect finds nothing.**
Press **Play**, save once and close the game: VN Shelf then shows what changed (see [[Finding save folders]]). For games that only write their save file when
you return to the title screen, do that before closing.

**A save location says "this PC only".**
The folder isn't under AppData, Documents, Saved Games or the game folder, so the other PC needs
the exact same path. Move the location, or make sure both PCs use the same path.

**"Can't sync that folder" / "unusually big".**
See the limits in [[Conflicts and safety]]. Pick the game's save subfolder, or use **Files…** to
limit the location to the save files.

**Google Drive: "Signed out of Google Drive".**
Your sign-in expired or was revoked. Sign in again in **Settings → Saves & sync**. You can play in the meantime.

**The game needs Japanese locale.**
Set Locale Emulator's `LEProc.exe` in **Settings → Games & tools**, then tick **Start through Locale Emulator** on the
game's page.

**An update didn't finish (VN Shelf closed but didn't come back, or is still the old version).**
Download the latest `VN-Shelf-<version>-portable.exe` from the
[Releases page](https://github.com/stagefuel/vn-shelf/releases) and replace your old one. 0.3.0's
built-in updater had this bug, fixed in 0.3.1. The updater writes `vnshelf-update-<number>.log`
to your Temp folder (`%TEMP%`), which shows how far it got.

**Changing the language.**
**Settings → General → Language**: Automatic (follows Windows), English or 日本語.

![The Japanese interface](https://raw.githubusercontent.com/stagefuel/vn-shelf/main/docs/screenshots/game-ja.png)

Still stuck? [Open an issue](https://github.com/stagefuel/vn-shelf/issues). If it's about save
locations, include the game, its engine and what VN Shelf found after you played.
