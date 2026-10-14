# History, backups and export

## History
Every time VN Shelf is about to overwrite saves, it keeps a copy first. Each game's **History**
lists these versions, newest first:

| Entry | Made when |
|---|---|
| **Uploaded** | another version replaced this one in your storage |
| **Backup before download** | saves from another PC replaced the saves on this PC |
| **Backup before restore** | you restored an older version |
| **Backup before import** | you imported saves from a .zip |

**Restore** puts that version back on this PC (after backing up what's there now) and makes it the
latest version for every PC.

The newest **10** versions are kept by default. Change it in **Settings → Saves & sync → Older versions to keep
per game**.

## Export saves
**Save backup → Export saves…** writes this PC's current saves for the game to a `.zip`. The zip
also contains `vnshelf-export.json`, which records the game and its save locations.

Use exports to:
- keep a copy somewhere safe before something risky (a patch, a new route)
- move saves to a PC that doesn't use VN Shelf's sync (unzip the `saves` folder by hand)
- move saves between two different VN Shelf storages

## Import saves
**Save backup → Import saves…** takes a zip made by **Export saves**:
1. This PC's current saves are copied to History.
2. Only the save locations that are in the zip are replaced; others are left alone.
3. The result is uploaded, so your other PCs get it too.

Save locations are matched by id, then by path, so a zip from the same game added separately on
another PC works. A zip that doesn't match any of the game's save locations is refused, and nothing
changes.
