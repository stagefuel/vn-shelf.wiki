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
