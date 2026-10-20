# Archive downloads

If you have an account on a [Filebrowser Quantum](https://github.com/gtsteffaniak/filebrowser)
server that keeps a VN index, VN Shelf can download VNs from it and add them to your library.

## Connecting
**Settings → Archive**: enter the server address, your username and your password, then **Connect**.

- VN Shelf logs in once and makes an API token named `VN Shelf (<this PC's name>)`. Only that token
  is kept, encrypted, on this PC. Your password isn't stored, and the token never goes to your
  other PCs.
- Your account must be allowed to make API tokens. If it isn't, ask the server's admin.
- **Disconnect** deletes the token on this PC and on the server.
- **Archive** and the download buttons only appear while you're signed in. If the server stops
  accepting the token (it was deleted, or your access changed), VN Shelf signs out and they go
  away until you connect again. A server without a VN index doesn't sign you in at all.

## Browsing
**Archive** in the sidebar lists every VN in the index, with covers from VNDB.
- Search by title (Japanese or English), group, developer or VNDB id.
- Show **All**, **Not in library**, or **On My List** (with your VNDB account connected).
- A card's badge shows whether the VN is already in your library, on My List, or downloading.
- Click a card for its size, edition or part, folder, and VNDB/IGDB links.
- My List cards get a **↓** button for VNs the archive has.
- **Versions and parts:** a VN with several versions (an original disc and an HD build, say) or parts
  released separately has one card. Clicking it, or its ↓, lists them with their size and whether
  each is in your library; parts also have **↓ All parts**.
- **New in the archive** on Home lists VNs added in the last 30 days (counted from when this PC
  first connected) that aren't in your library.

## Downloading
**↓** puts a VN in the download queue at the top of the Archive page.
- One download at a time, in order.
- **❚❚** pauses and **▶** resumes. A download that was stopped (paused, closed VN Shelf, lost
  connection) carries on from where it stopped instead of starting over.
- **✕** cancels and deletes the partly downloaded file. Finished files are kept.
- Files go to **Documents\VN Shelf downloads\\<title>** unless you choose another folder under
  **Download to**.

## After the download
- **Archives** (.rar, multi-part .rar, .zip, .7z, .lzh) are unpacked with [7-Zip](https://www.7-zip.org/)
  into the same folder, and the archives are then deleted (tick **Keep archives after unpacking**
  to keep them). VN Shelf finds 7-Zip in its usual install folder; otherwise point to `7z.exe` under
  **7-Zip**.
- The game is then added to your library **already linked to its VNDB entry**, with its save folder
  found the same way as [[Importing a VN folder]].
- A **part** of a VN (released separately, but one entry on VNDB) is added as its own game named
  with its part, for example "Schwarzesmarken 紅血の紋章". See [[VNDB list sync]] for how parts sync.
- **Disc images** (.iso, .mdf, .bin/.cue…) and installers can't be set up automatically. The download
  shows **Install it, then add it** with **Show folder**: mount or run it, install, then add the game
  with **+**. **✕** takes it off the list, keeping or deleting the downloaded files.

## Uploading
Accounts that are allowed to upload to the archive also get:
- **↑ Upload to the archive…** on a game's page, for a game in your library.
- **↑ Upload** on the Archive page, for any folder or file (an installer, a disc image, an archive).

In the upload window:
- **VNDB:** the VN it is (filled in from the game; search to change it). **Release:** optionally the
  exact VNDB release. **Part** / **Edition:** optional labels.
- **Group:** the folder it goes in (the developer's folder is suggested; **New folder…** makes one).
  The line under it shows exactly where it will go. If that VN is already there, the upload goes
  next to it as "<title> (<edition or part>)", so nothing is mixed or overwritten.
- **Leave out save folders** (on by default): your own saves stay out. From a game's page, the
  game's save locations are left out too.

A folder is packed into one .zip with 7-Zip first (it needs free space about the size of the game),
then uploaded in pieces: **❚❚** pauses, **▶** carries on from where it stopped, even after closing VN
Shelf. A `vnshelf.json` beside the upload records what you pinned it to, and the archive's index
uses that instead of guessing.

## For server admins: the index
VN Shelf looks for a file named `vnshelf-index.json` anywhere the account can see (using the
server's search) and reads it. Paths in it are relative to the folder it's in:

```json
{
  "version": 1,
  "generated": "2026-10-15T00:00:00Z",
  "items": [
    {
      "path": "Brand/Title",
      "kind": "folder",
      "group": "Brand",
      "title": "Original title",
      "titleEn": "Romanized title",
      "vids": ["v1234"],
      "igdb": null,
      "edition": "Limited edition",
      "part": null,
      "size": 123456789,
      "files": [{ "path": "Brand/Title/game.rar", "size": 123456789, "mtime": 1700000000 }]
    }
  ]
}
```

- `kind`: `folder`, `file`, `multipart`, or `files` (some files of a folder, e.g. the original disc image next to other versions; paths are relative to that folder).
- `vids`: VNDB ids. One disc that holds several VNs lists them all.
- `igdb`: an IGDB id for games that aren't on VNDB.
- `part`: for parts of one VNDB entry that were released separately (each part is its own item).
- Several items with the same `vids` and no `part` are versions or editions of one VN; `edition` labels each.
- `size` and each file's `size` are checked after downloading.
- `added`: when the item first appeared (ISO time), for "New in the archive".
- A folder with a `vnshelf.json` (written by a VN Shelf upload: `vids`, `igdb`, `release`, `part`,
  `edition`, `uploader`) should be indexed with those values.
