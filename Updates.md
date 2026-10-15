# Updates

From 0.3.0, VN Shelf updates itself.

- **Automatic check:** when VN Shelf starts, it asks GitHub whether there's a newer release. If there
  is, a pop-up appears in the corner:
  - **View & update** shows what's new and lets you update.
  - **Hide** dismisses it until the *next* version comes out.

  A small **Update … available** pill stays in the top bar either way.
- **Check by hand:** **Settings → Updates & about → Check now**.
- **See what's in your version:** **Settings → Updates & about → View patch notes**, with
  **Show every version** for the full history. **GitHub page** opens the project.
- **Turn the automatic check off:** untick **Check for updates when VN Shelf starts**.

## Installing updates automatically
**Settings → Updates & about → Install updates → Install automatically** skips the pop-up. When
VN Shelf finds a new version (at start, and twice a day while it keeps running), it:
1. downloads it quietly, checked the same way as below;
2. waits for a quiet moment: no game running or starting, no saves being copied, and the window
   closed, hidden or minimized, or no keyboard/mouse use for five minutes;
3. restarts into the new version. If it was in the tray, it starts in the tray again.

The next start shows **Updated to …**. **Ask first** (the default) keeps the pop-up.

## What "Update and restart" does
1. Downloads the new portable `.exe` from the GitHub release.
2. Checks its size and SHA-256 checksum against what GitHub publishes. A mismatch is refused.
3. Closes VN Shelf and waits until it has fully exited.
4. Saves the new version under its own name (`VN-Shelf-0.4.1-portable.exe` becomes
   `VN-Shelf-0.5.0-portable.exe`), removes the old file, and starts the new one. If you renamed the
   `.exe` to something without a version in it, your name is kept.

From 0.5.0 on, the file name follows the version. Earlier versions kept the old file name, so an
updated exe could still say 0.4.1. If you start VN Shelf with Windows, that entry follows the new
file automatically.

Your settings, library and saves aren't touched: they live outside the `.exe`.

Each step is logged to `vnshelf-update-<number>.log` in your Temp folder (`%TEMP%`). If an update
ever doesn't finish, download the new version from the Releases page by hand. (0.3.0's own updater
had this problem; it was fixed in 0.3.1, so update from 0.3.0 by hand once.)

Close running games first; VN Shelf asks you to.

If you run VN Shelf from the **zip** download rather than the portable `.exe`, the button opens the
download page instead.

Each release's notes are in the [changelog](https://github.com/stagefuel/vn-shelf/blob/main/CHANGELOG.md).
