# Library, categories and tags

## Home
VN Shelf opens on **Home**. At the top is the game you played last on this PC: its cover, title,
developer, release year, time played, when you last played and the start of its description, with a
big **▶ Play** button and a **Game page** button. Below it is a row of your other recent games.
Before you've played anything, Home shows the newest games instead.

Clicking **VN Shelf** in the top-left corner always brings you back to Home.

![Home](https://raw.githubusercontent.com/stagefuel/vn-shelf/main/docs/screenshots/home.png)

## The library
![Library](https://raw.githubusercontent.com/stagefuel/vn-shelf/main/docs/screenshots/library.png)

**All games** (sidebar) shows everything. The toolbar shows how many games match, any active
filters (with **×** to clear them), and **Sort by**:
- Title, Last played, Recently added, Release date, VNDB rating, Length, Time played, Reading status,
  Your rating, Started, Finished, **My order**

Each view keeps its own sort: All games, every category and every reading status. Renaming a
category keeps its sort.

**My order:** drag a cover (or a list line) onto another game to move it there. Hold it near the
top or bottom edge to scroll. The order is shared by every view that uses My order, and syncs to
your other PCs with your settings.

**Views** (the switch at the top right):
- **Covers:** the cover grid.
- **List with covers:** one line per game with a small cover.
- **Compact list:** one text line per game.

Both lists have columns for reading status, your rating, Started, Finished and time played; click a
column header to sort by it. Your sort and view are remembered.

**Play time** is the time the game itself ran, on all your PCs together (hover over it on a game's
page to see each PC's share). Launchers, the wait after a game closes and time the PC was asleep
don't count.

Badges on covers show each game's sync state: **Synced**, **To upload**, **Newer saves**,
**Conflict**, **Offline**, **No save folder**, **Not on this PC**, **Playing**.

## Search
The search box matches titles, alternative titles and aliases, developers, categories and VNDB
tags. Several words must all match.

As you type, a list suggests what you might mean:
- **Game:** opens that game's page
- **Tag:** lists every game with that VNDB tag
- **Developer:** shows that developer's games
- **Category:** opens that category

Pick one with the mouse, or with **↑** / **↓** and **Enter**. **Esc** closes the list.

## Reading status
Each game can have reading statuses: **Plan to read**, **Reading**, **On hold**, **Finished** and
**Dropped**. Like the labels on a VNDB list, a game can have more than one, for example Reading and
Finished when you re-read something. Click the status button next to **Play** and tick or untick
them. They sync to your other PCs with the game.
- Statuses in use appear in the sidebar under **Reading status**, with counts. A game is listed under
  each of its statuses; click one to list those games.
- Each cover has a coloured ribbon in the top-left corner for its main status (hover for all of
  them), and the line under the cover shows the main status (in the order Finished, Reading, On
  hold, Dropped, Plan to read) and "+1" for each other one. **Sort by → Reading status** sorts by the main status.
- Playing a game for more than a minute adds **Reading** if it had no status, or only **Plan to
  read**. Nothing is taken away.

The statuses match VNDB's list labels (Playing, Finished, Stalled, Dropped, Wishlist). Connect
your VNDB account and they sync with your list: see [[VNDB list sync]].

## Rating and dates
Each game's page has a **Your rating & dates** box: a 1–10 rating and the dates you started and
finished it. **Started** fills itself in when a game becomes Reading, and **Finished** when you mark it
Finished. Both sync to your other PCs with the game, and with your VNDB list if it's connected.

## Categories
Categories are your own groups (*Reading*, *Finished*, *Favourites*, a brand, anything). They
appear in the sidebar like folders, with a count.

- **Create one:** **+** next to *Categories* in the sidebar, or **+ New** in the *Categories* box on a
  game's page.
- **Put a game in a category:** on the game's page, click the category chips (a game can be in
  several).
- **Rename or delete:** open the category from the sidebar, then **✎**. Deleting removes only the
  category; the games stay.
- **Reorder:** drag categories in the sidebar.

Categories are saved with each game, so every PC sees them.

## VNDB info
Games linked to VNDB show an **About** section:
- the description, with spoilers hidden until you click them
- release date
- length, both VNDB's category (very short to very long) and the average from votes
- VNDB rating with the number of votes
- languages and platforms

**Refresh from VNDB** updates the info. Games added before 0.3.0 show **Get info from VNDB** instead.
To link a game, or change its match, use **Find on VNDB…** under *Details*.

## Screenshots, related VNs, characters and staff
Below the rest of a linked game's page, VN Shelf shows more from VNDB. It needs no VNDB account.

- **Screenshots:** click one to view it full size. ← and → move between them, and Escape closes the
  viewer.
  - Only the **Japanese** release's screenshots are shown.
  - If VNDB has none from a Japanese release, the **English** release's are shown instead.
  - If there are neither, the section isn't shown. Screenshots from other languages' releases never
    are.
- **Related:** prequels, sequels, fandiscs, side stories, same series or setting, alternative
  versions and so on. Each is marked **In your library**, with its statuses on your VNDB list, or
  **On your VNDB list**. Click one to open it in VN Shelf (if it's in your library) or on vndb.org.
  **+ Add** puts it in your library.
- **Characters:** protagonists first, then main, side and minor characters. Click one for their
  details, description and traits. Characters whose existence is a spoiler, and spoiler traits, stay
  hidden until you ask to see them.
- **Staff:** the brand, director, scenario, character design, art, music and songs, with everyone else
  under **Other staff**. Point at a name to see their notes for this game.
  - **Click any name** to see everything that person or brand worked on, newest first, with their
    role in each. Those in your library are marked, and **+ Add** adds the others.
    **Back** returns to the game.

These are kept on your PC for a week, so the page opens instantly next time. When VNDB can't be
reached, the last copy is shown.

## Tags
The game's strongest VNDB tags appear under its description. **Spoiler tags** (dashed outline) stay
hidden until you press **Show N spoiler tags**. Click any tag to list every game in your library
with that tag.

## Look and navigation
- **Back and forward:** the mouse's side buttons and **Alt+←** / **Alt+→** move through Home, the
  library (with its filters) and game pages, like a browser. The **← Back** button appears on game
  pages and tag lists; Home, All games and categories are in the sidebar, so it's hidden there.
- **Top bar (Windows):** the window's title bar is merged into VN Shelf's own bar. Drag it to move the
  window, and double-click it to maximise.
- **Colours:** **Settings → Look → Colours**. Pick a theme (Night, Midnight, Sakura, Matcha, Ink, or
  the light Paper), then change any colour: click a swatch or type a code like `#3B3B3B`. The window
  updates as you go, and VN Shelf warns you if some text would be hard to read.
- **Fonts:** **Settings → Look → Fonts**. Choose a font for the English interface and one for the
  Japanese interface (each fills in characters the other lacks), from the fonts installed on your PC
  or a `.ttf` / `.otf` file you add. A preview shows both.
- **Play statistics on covers:** **Settings → Look → Show play time and when you last played on
  covers** (on by default).
- **Background image:** **Settings → Look → Background (this PC)**. Pick any image, then adjust **Darken** and
  **Blur**; the bars turn see-through over it. The image is copied into VN Shelf's settings folder,
  so it stays even if you move the original. Each PC can have its own.

![Home with a background image](https://raw.githubusercontent.com/stagefuel/vn-shelf/main/docs/screenshots/home-background.png)

## Titles from the game's window
For a game that isn't linked to VNDB and still has the title guessed from its folder name, VN Shelf
uses the name the game shows in its window title when you play it, tidied up (without version
numbers, "trial" markers or engine names). A title you typed, or one from VNDB, is never replaced.

## Games that aren't on VNDB
In a game's **Find on VNDB…** dialog, **Search IGDB instead** searches IGDB. Picking a result sets the
title, developer and cover, and the game page shows IGDB's description, release date and platforms.
IGDB is only searched when you press that button, never while adding or importing games. Searches go
through VN Shelf's proxy, which holds IGDB's key and keeps no request logs.

## Covers
**Change cover…** (Details box on a game's page) lists every cover VNDB has for the game: the VN's own
and each release's front and digital covers, Japanese releases first. Or choose **Upload image…** and
crop your picture to the cover shape: drag to move it, scroll or use the slider to zoom.

## Notes
Each game has a **Notes** box for routes you've finished, where you stopped, or anything else.
Notes save automatically as you type and sync to your other PCs with the game.
