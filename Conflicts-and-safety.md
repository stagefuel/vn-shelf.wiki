# Conflicts and safety

## When both PCs saved
If you played on both PCs without syncing in between (for example one was offline), both have new
saves. VN Shelf doesn't guess which is newer; it asks:
- **Keep this PC's:** this PC's saves become the latest; the other PC's version goes to History.
- **Use <other PC>'s:** the other PC's saves replace this PC's; this PC's go to History first.

Either way, nothing is lost. See [[History, backups and export]].

## Safety rules
- **Nothing is overwritten without a copy in History first.**
- **Half-synced storage is never copied.** VN Shelf checks every file against its fingerprint
  before using it. If a sync app hasn't finished downloading, you get *Still downloading* and can
  retry, instead of a broken save.
- **Open on the other PC.** While a game is running, a lock in your storage says so. Pressing
  Play on the other PC warns you first (you can still play).
- **Offline.** If storage can't be reached, you can play anyway; saves upload when it's back.
  VN Shelf retries on start and every 5 minutes.
- **Partly written files.** Uploads go to a temporary place first and are swapped in at the end.
  Leftovers from an upload that was cut off (a crash, a power cut) are cleaned up after a day.
- **The game is open.** Saves never come down while that game is running (started outside VN Shelf,
  say): the open game could write its older saves back over them. You're asked to close it first.
- **An empty save folder never wipes the cloud copy.** If a game's save folder is missing or empty
  (a drive not plugged in, a reinstall), the saves come back down instead of the emptiness going up.
- **A half-downloaded sync record** (`state.json` in folder mode) is refused with "try again in a
  moment", never read as "nothing in the cloud".
- **One sync at a time per game.** Background uploads, Play, Sync now, Restore and Import never
  touch the same game's files at once. Quitting waits for running syncs to finish.
- **Files still held open** by a game that just closed (or by antivirus) are retried for about a second.
- **Sync apps' duplicates** ("… (1)", "… (conflicted copy)", "競合コピー") are ignored: a duplicated game
  folder doesn't show up as a second game, and duplicated backups are skipped.
- **Saves made outside VN Shelf** upload by themselves (at start-up and every 5 minutes), but only
  when the cloud copy hasn't changed meanwhile. The background never downloads or asks anything.
- **Unexpected errors** are written to `error.log` in VN Shelf's settings folder.

## Save-folder limits
These stop VN Shelf from syncing something huge by accident:

| Rule | Detail |
|---|---|
| Refused locations | whole drives, system folders, AppData / Documents themselves, all of `My Games`, the whole game folder, the folder VN Shelf syncs through |
| Never synced | programs and libraries, videos, archives and disc images, caches, logs, files over 64 MB |
| Asks first | a location over 50 MB or 1000 files |
| Refused | a location over 500 MB or 5000 files |

Game save formats such as `.dat`, `.sav`, `.bin`, `.sys`, `.rvdata2`, `.ksd` and `.json` are never
blocked.
