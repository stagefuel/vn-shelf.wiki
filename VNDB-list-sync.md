# VNDB list sync

From 0.8.0, VN Shelf can keep your library and your [VNDB](https://vndb.org) list the same. Change a
status, rating or label on either side, and the other side follows.

## Connecting
1. Log in on vndb.org and open **My Profile → Applications**.
2. Create a token with **Access to my list** and **Edit my list** ticked, and copy it.
3. In VN Shelf, open **Settings → VNDB**, paste the token and press **Connect**.

The first sync starts straight away. **My List** then appears in the sidebar.

About the token:
- It's stored on **this PC only**, encrypted with Windows' credential protection.
- It's never put in your shared storage, and **Copy settings from another PC** doesn't copy it.
  Connect on each PC where you want the sync. One connected PC is enough, because the results
  reach your other PCs with the library anyway.
- **Disconnect** (Settings → VNDB) deletes it. You can also delete the token on vndb.org.
- A token with only **Access to my list** works too. VN Shelf then reads your list but sends nothing
  back, and Settings → VNDB says so.

## What syncs
Only games **linked to VNDB** take part, meaning games matched with **Find on VNDB…** or when they
were imported. For each one:

| In VN Shelf | On VNDB |
|---|---|
| Reading statuses: Reading, Finished, On hold, Dropped, Plan to read (several allowed) | The labels Playing, Finished, Stalled, Dropped, Wishlist |
| A category | Your own label with the same name (upper/lower case ignored) |
| Your rating (1–10) | Your vote |
| Started / Finished dates | Start date / finish date |

- **Notes never sync**, in either direction.
- Categories without a matching label stay in VN Shelf only. Make a label on vndb.org (in your list's
  label settings) to start syncing a category. On a game's page, categories that sync carry a small
  **VNDB** mark.
- **Statuses work like VNDB's labels.** A game can have several (Playing and Finished when
  re-reading, for example). Ticking or unticking one in VN Shelf adds or removes only that label on
  VNDB. Your other status labels are never removed. VNs with several status labels on VNDB get all
  of them in VN Shelf.
- VNs on your **Blacklist** are left alone.

### Rating and dates
The **Your rating & dates** box on each game's page has your rating and the Started and Finished
dates. You don't have to fill them in yourself:
- **Started** is set to today when the game first becomes **Reading**, whether you choose it or play
  the game for over a minute.
- **Finished** is set to today when you mark the game **Finished**.

Neither is changed if it's already set. This works with or without VNDB.

VNDB doesn't let apps **clear** a date. If you clear Started or Finished in VN Shelf, it stays cleared
here, but VNDB keeps its date until you remove it on vndb.org. A date set or changed later on either
side syncs as usual. Clearing **your rating** works on both sides.

## My List
The **My List** page in the sidebar shows the VNs on your list that **aren't in your library**:
cover, status and your rating, with a status filter.
- **+ Add** puts the VN in your library with its VNDB info and cover. It shows as *Not on this PC*
  until you find its program (**Find…** on its page, or press Play).
- **Link to "…"** appears when your library has a game with the same name that isn't linked to VNDB
  yet. Linking it is the same as picking that VN in **Find on VNDB…**, and its status and labels sync
  from then on.
- Click a cover to open the VN on vndb.org.

The page opens instantly from the copy kept on your PC, and syncs in the background if the last sync
was more than two minutes ago.

## Not in Library
Clicking a reading status in the sidebar, or a category named like one of your VNDB labels, also lists
the VNs with that status or label on your list that aren't in your library. They're in a separate
**Not in Library** group below your own games. Untick **Show Not in Library** in the toolbar (or in
Settings → VNDB) to hide them.

## When it syncs
- when VN Shelf starts
- every 15 minutes while it runs (also in the tray)
- about 5 seconds after you change a status, category, rating or date (changes made close together
  go in one sync)
- when you press **Sync with VNDB now**, in Settings → VNDB or on the list page

Usually a sync is one or two requests: VN Shelf asks only for entries changed since the last sync.
Every few hours it reads the whole list, to notice VNs you removed on the website. Requests are sent
at most one per second, and if VNDB says to slow down, VN Shelf waits and tries again.

## How changes are merged
VN Shelf remembers what both sides agreed on at the last sync, stored with the game, so all your PCs
share it. At each sync, each field is compared with that:
- **Changed on one side only:** that change wins.
- **Changed on both sides:** the **newer** change wins, without asking (rating and dates).
- **Different fields changed on each side:** both are kept. For example, a status ticked in VN Shelf
  and a vote changed on the website are both kept.
- **Statuses, categories and labels** merge one at a time. One added on either side is added to the
  other, and one removed on either side is removed from the other. Changes to different statuses on
  each side are all kept, so a status is never overwritten by a different one.

**The first sync of a game** never takes away categories or labels: those from both sides are
combined. A field that's empty on one side takes the other side's value. When both sides have a
different value (or different statuses), the newer side wins.

**Removed from your VNDB list:** the game's status, rating and dates are cleared in VN Shelf too.
Anything you changed in VN Shelf since the last sync is kept, and puts the VN back on the list.

**Offline, or VNDB refused a change:** nothing is lost. The change stays and is sent at the next
sync. Settings → VNDB shows the last error.

## Troubleshooting
- **"VNDB didn't accept the token."** The token was deleted or mistyped. Make a new one and connect
  again.
- **A category doesn't sync.** Check that a VNDB label with the same name exists. Settings → VNDB
  lists the labels it found. Labels you just made on vndb.org are picked up at the next sync.
- **A game doesn't sync.** It needs to be linked to VNDB: on its page, **Find on VNDB…**.
- **Changes on the website take a while to appear.** Press **Sync with VNDB now**, or wait for the
  15-minute sync.

## Parts on one VNDB entry
Some VNs came out in parts that VNDB lists as one entry (for example Schwarzesmarken: 紅血の紋章 and
殉教者たち). In VN Shelf each part is its own game, with its own program, saves and play time, and
when several games are on the same VNDB entry they sync to your list as one VN:
- **Reading status:** Playing while you're partway through (a part started or finished, but not
  all); Finished only once every part is Finished. Stalled, Dropped and Wishlist come from any part.
- **Rating:** the part you rated last.
- **Started:** the earliest part's. **Finished:** the last part's, once every part is finished.
- **Labels:** every part's.
- A change made on VNDB (status, rating, a date, a label) applies to every part.
