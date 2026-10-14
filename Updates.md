# Updates

From 0.3.0, VN Shelf updates itself.

- **Automatic check:** when VN Shelf starts, it asks GitHub whether there's a newer release. If there
  is, a pop-up appears in the corner:
  - **View & update** shows what's new and lets you update.
  - **Hide** dismisses it until the *next* version comes out.

  A small **Update … available** pill stays in the top bar either way.
- **Check by hand:** **Settings → Updates → Check now**.
- **Turn the automatic check off:** untick **Check for updates when VN Shelf starts**.

## What "Update and restart" does
1. Downloads the new portable `.exe` from the GitHub release.
2. Checks its size and SHA-256 checksum against what GitHub publishes. A mismatch is refused.
3. Closes VN Shelf, replaces the old `.exe` with the new one, and starts it again.

Your settings, library and saves aren't touched: they live outside the `.exe`.

Each step is logged to `vnshelf-update-<number>.log` in your Temp folder (`%TEMP%`). If an update
ever doesn't finish, download the new version from the Releases page by hand. (0.3.0's own updater
had this problem; it was fixed in 0.3.1, so update from 0.3.0 by hand once.)

Close running games first; VN Shelf asks you to.

If you run VN Shelf from the **zip** download rather than the portable `.exe`, the button opens the
download page instead.

Each release's notes are in the [changelog](https://github.com/stagefuel/vn-shelf/blob/main/CHANGELOG.md).
