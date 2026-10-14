# Where saves are kept

VN Shelf never stores your saves on a server of its own. You pick where they go, and every PC must
use the same choice.

## Google Drive (sign in)
- Sign in with your Google account in a browser window. **No Google Drive app is needed** on the PC.
- VN Shelf asks only for the `drive.file` permission. It can see and change only the files it
  created (a **VN Shelf** folder), and nothing else in your Drive.
- Saves are stored by content: each file is uploaded once, and a small list records which files make
  up each version. Only changed files upload, and older versions take almost no extra space.
- **Start-up:** the library from last time shows at once, then the current one replaces it a moment
  later. Game details are cached on the PC (`drive-cache.json`), so only games changed since last
  time are downloaded. If you press **Play** before Drive has answered, the button reads
  **Syncing saves…** until the newest saves are down; the game then starts by itself.
- The sign-in is stored encrypted on your PC. **Settings → Saves & sync → Google account → Sign out** removes it.
  You can also revoke access at <https://myaccount.google.com/permissions>.

## A synced folder
Choose a folder that a sync app already keeps in sync between your PCs. VN Shelf finds these on
first run:

| Service | Where VN Shelf finds it |
|---|---|
| Google Drive for desktop | `My Drive` on its drive letter (usually `G:`) |
| OneDrive | the OneDrive folder in your user folder (personal or work) |
| Dropbox | the folder Dropbox records in its settings |
| iCloud Drive | `iCloudDrive` in your user folder |
| MEGA, pCloud, Box | their default sync folders |
| Syncthing | every folder in Syncthing's configuration |

**Another folder…** works with anything else: a NAS share, a USB drive, or any synced folder.
VN Shelf creates a `VNShelf` folder inside the folder you choose.

In this mode the sync app does the uploading, so it must be running and signed in on both PCs.

## Which should I pick?
- **No sync app installed, or you only want it for VN saves:** Google Drive (sign in).
- **You already use OneDrive, Dropbox, Syncthing and so on:** the synced folder. Nothing new to
  sign in to.
- **No internet between the PCs:** a Syncthing folder, or a USB drive.

## Switching later
Settings lets you choose a different option, but games already added don't move over. Add them
again on the new storage. (Exporting saves first is a good idea: see
[[History, backups and export]].)
