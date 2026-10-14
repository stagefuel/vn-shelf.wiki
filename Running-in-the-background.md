# Running in the background

VN Shelf can stay running in the system tray, so your saves keep syncing even when the window is
closed.

## The tray
- **Closing the window** hides VN Shelf to the tray instead of quitting. The first time, a
  notification says where it went.
- **Click the tray icon** to open VN Shelf again.
- **Right-click it → Quit** to close VN Shelf completely. If a game is still open, VN Shelf waits for
  it to close and uploads its saves first.

Prefer the X to quit? Change **Settings → General → When you close the window** to **Quit VN Shelf**.

## Start with Windows
**Settings → General → Start VN Shelf when Windows starts.** VN Shelf then starts in the tray when you
sign in, without opening its window. From there it:
- uploads anything that couldn't upload last time (for example, if you were offline)
- checks again every few minutes

It's off by default, and each PC has its own setting.

## Changes from your other PC
While VN Shelf is running it checks for changes made by your other PC: every 20 seconds with the
window open, every 2 minutes from the tray. New games appear and badges update by themselves. In
Google Drive mode each check is one small request; in folder mode it only compares file sizes and
times. Updating VN Shelf keeps the setting working,
even though the update gives the `.exe` a new name.

On Linux, the same option is called **Start VN Shelf when you log in**. It adds an entry to
`~/.config/autostart`.
