# Home Screen Layouts

Argosy has four home layouts -- **Carousel**, **Auto Grid**, **Custom Grid** and **Columns** -- and each one has its own options. A new install starts on **Columns**.

## Choosing a layout

**Settings > Interface > Home Screen > Layout** opens with a live preview of the current layout, and below it a row of four tiles: **Carousel**, **Auto Grid**, **Custom Grid**, **Columns**. Move to the row and press Left/Right (or tap a tile) to switch; the preview updates as you go.

Two things worth knowing before you start:

- There is one layout setting, not one per screen. On a multi-screen setup, Home follows whichever layout you pick on whichever screen holds the controls. See [Multi-Screen](Dual-Screen).
- Each layout keeps its own options. Switching to Auto Grid and back to Carousel does not discard how you had the carousel set up.

The rows underneath the selector change with the layout, so you only ever see the options that apply to the one you're using.

## Box Art

**Box Art** sits right under the layout selector and applies to all of Home: **2D Cover** draws flat covers, **3D Box** shows RomM's own 3D box image for every game that has one, and the flat cover for the rest. With **2D Cover**, a game with no cover shows its 3D box image instead. The title appears only when no image loads. The row only appears once at least one game in your library has 3D box art, or while it is already set to 3D Box. See [RomM Integration](RomM-Integration#artwork-and-media) for where the art comes from.

How covers are drawn, their shape, border and effects, is set in **Settings > Interface > Box Art**. See [Customization](Customization#box-art-styling).

## Carousel

The original home screen: one rail of covers per section, with the focused game enlarged.

| Option | Values | What it does |
|--------|--------|--------------|
| **Row Position** | Top / Center / Bottom | Where the rail sits vertically |
| **Focus Anchor** | Leading / Center | Whether the focused cover sits at the start of the rail or in the middle of the screen |
| **Resting Size** | 50%-100%, in 10% steps | How large unfocused covers are next to the focused one. The focused cover always fills the rail's height, so this is the only size knob |
| **Push Neighbours** | On / Off | Whether the covers beside the focused one are pushed aside by it |
| **Platform Badge** | On / Off | Show the platform badge on covers |
| **Reverse Order** | On / Off | Reverse the reading order of the rail |

Left/Right moves between games, Up/Down between platforms and sections.

## Auto Grid

A grid that fills itself from your library, one home section at a time. Nothing to arrange.

| Option | Values | What it does |
|--------|--------|--------------|
| **Scroll Direction** | Vertical / Horizontal | Which way the grid scrolls |
| **Columns** / **Rows** | 2-8 | How many lanes run across the axis you are *not* scrolling along. The row is labeled **Columns** when scrolling vertically and **Rows** when scrolling horizontally |
| **Show Titles** | On / Off | Show the focused game's title above the grid |
| **Show Every Game** | On / Off | Scroll a platform's whole library instead of stopping at View All |

The D-pad moves within the section. The **shoulder buttons** switch sections, and so does pressing past the last lane on either side.

## Custom Grid

A grid you arrange yourself, in pages of cells. A cell can hold a game, a collection, an installed app, a piece of media, a widget, a folder of other tiles, or a picture, and a tile can be grown to cover more than one cell.

### Options

| Option | Values | What it does |
|--------|--------|--------------|
| **Columns** | a number, ∞ or <-∞-> | A number fixes how many columns a page has. ∞ fits as many as the display holds at the size the other axis sets. <-∞-> turns the grid into one long strip that scrolls sideways instead of paging |
| **Rows** | a number, ∞ or <-∞-> | The same choices for rows. <-∞-> scrolls up and down. Only one axis can scroll at a time |
| **Show Blank Slots** | On / Off | Outline the cells nothing sits on |
| **Auto-fit Cells** | On / Off | Move or shrink tiles a placement lands on, instead of refusing it |
| **Keep Blank Pages** | On / Off | An added page stays even while it holds nothing |
| **Add New Downloads** | Off / Automatically / Ask First | What happens to a game the moment its download finishes. Automatically appends a tile to the last page; Ask First offers it and waits |

### Filling a page

Move the cursor to an empty cell and press **A** to open the **Add to Grid** picker. It has five tabs -- **Games**, **Collections**, **Apps**, **Media**, **Widgets** -- switched with the **shoulder buttons**. **Y** opens search, **A** places the entry on the cell you came from, **B** closes.

Only installed games are offered. A grid you curate is somewhere you reach for something to play rather than something to fetch.

The **Media** tab appears once you have connected a media server, or on a device that can play a video file you already have. See [Media](Media).

The **Widgets** tab holds:

| Entry | What it places |
|-------|----------------|
| **Random game** | Picks a game from your library |
| **Continue** | Jumps back into your last game |
| **RetroAchievements** | Your points and latest unlocks |
| **Library link** | A saved view of your library |
| **Folder** | Groups tiles of any kind under one tile |
| **Auto folder** | Fills itself with the games a rule matches |
| **Image** | A picture that fills its cells |
| **Sticker** | A cut-out picture with an optional outline |

### What a tile does

Pressing **A** on a filled tile depends on what it points at:

- **Game** -- launches it.
- **Collection** -- opens that collection.
- **App** -- launches the app.
- **Media** -- takes hold of the tile so it plays with sound. See below.

A tile whose target has since been deleted stays where it is and shows as missing rather than quietly closing the gap on a page you arranged by hand.

### Media tiles

A media tile is at least two cells by two, and plays where it sits: silently, on a loop, as part of the page. Every media tile on the page you are looking at plays at once, and turning the page lets them go.

You can point one at:

- a single video or GIF on the device
- a film from your media server
- a show, played as **a random episode**, **in order**, **a chosen season**, or **episodes you pick**

Pinned media is played from the device, not streamed, so anything you choose that is not already downloaded is fetched when you place it. The picker says so before you commit, and warns you with a total size when you have chosen more than a few. A tile set to walk a show only plays the episodes you actually hold, and loops back to the first of them at the end.

Pressing **A** on a tile that is playing takes hold of it: sound comes on, and the D-pad belongs to the tile until you let go. On a tile with nothing on the device yet, **A** opens the title instead.

- **A** pauses and resumes
- **Left/Right** seek
- **X** opens it in the full player, for anything from your library
- **B** hands the grid back

Where a tile had reached is remembered, so turning the page and coming back picks up where you left rather than starting again.

**Select** and **Move or resize** still work as they do on any other tile, whether or not it is playing.

### Moving and resizing

Hold **A** on a tile to pick it up, or press **Select** and choose **Move or resize**. While a tile is held:

- The D-pad moves it, or resizes it if you're in resize mode.
- **X** switches between **Move** and **Resize** (a tab on the tile shows which you're in).
- **A** places it, **B** cancels and puts it back.
- Pushing a tile past the left or right edge carries it onto the next page over.

Overlap is allowed while you drag. When you place the tile, anything underneath is pushed clear, then shrunk, then moved to the first free cell -- in that order. With **Auto-fit Cells** off, a placement that lands on another tile is refused instead.

By touch: tap a cell to move the cursor there, tap again to act on it. Long-press a tile to open its menu, then drag the held tile to move it, tap it to switch between Move and Resize, and double-tap to place it.

### The tile menu

**Select** opens the menu for whatever the cursor is on:

- **Open on screen** / **Play on screen** -- offered on app and game tiles when more than one screen is attached. Argosy remembers the screen you pick.
- **Move or resize**
- **Change what it plays** -- offered on a media tile, to repoint it without rebuilding it.
- **Move to folder** -- puts the tile in an existing folder or a new one.
- **Cover picture**, offered on a collection or Library link tile, shows a picture of your choosing in place of its game covers and platform badge. **Use default cover** brings the covers back. With a picture set, **Hide name** takes the name off the tile and **Show name** puts it back.
- **Rename folder** and **Appearance** -- offered on a folder. Appearance sets its **Cover** (Mosaic, Image or Sticker), **Backdrop** (None, Cover, blurred, or Image), accent color and tile size.
- **Add outline**, **Change outline width** and **Change outline color** -- offered on a sticker.
- **Edit decorations** -- works on the page's image and sticker tiles. **Finish editing decorations** ends it.
- **Remove from grid** -- takes the tile off the page. The game itself stays on the device.
- **Make game queue**, **Set the active game** and **Finish/skip game** -- offered on a collection tile, to play it one game at a time.
- **Backdrop for this page** and **Music for this page** -- see [Page backdrop and music](#page-backdrop-and-music).
- **Delete Page** -- offered on any cell, since it acts on the page rather than the tile. The same action sits at the bottom of the Add to Grid picker.
- **Hidden tiles** -- offered when a smaller grid left tiles with nowhere to sit. Argosy keeps those tiles instead of deleting them, and a "hidden" count shows on the grid. Pick one from the list to place it back on the page.

### Pages

Dots below the grid show how many pages there are and which one you're on. The **shoulder buttons** turn pages, as does running the cursor off the left or right edge. Swipe left or right by touch.

The last position in the set is an **Add a page** stub; confirming there moves you onto a new page. The page becomes real once something is placed on it, unless **Keep Blank Pages** is on. The last remaining page cannot be deleted.

### Page backdrop and music

Each Custom Grid page carries its own backdrop and its own music, so a page of racing games can look and sound different from a page of RPGs. Both are set from the tile menu and both follow the page rather than its position, so reordering pages keeps each one's decoration with it.

**Backdrop for this page** offers:

| Choice | What it does |
|--------|--------------|
| **Artwork from a game** | Pick a game, then pick which of its artwork to use |
| **A file on this device** | Any image you have |
| **No backdrop** | Clears it |

**Music for this page** offers:

| Choice | What it does |
|--------|--------------|
| **Launcher music** | The global background music, same as everywhere else |
| **This page's video** | The audio from a video tile on this page, if one is placed |
| **Your soundtracks** | Any track from your soundtrack library |

## Columns

A row of columns side by side, each one a theme of games. Each column heads its games with the theme name and a short reason, such as "A year ago this week". The focused column's border follows the **Border Style** and **Border Thickness** in **Settings > Interface > Box Art**. A game that's running is marked in its column.

| Option | Values | What it does |
|--------|--------|--------------|
| **Columns on Screen** | Auto / 3 / 5 / 7 | How many columns fit across the screen. Auto follows the screen's shape |
| **Info Band** | On / Off | Title, facts and recent play of the focused game below the columns |
| **Show Every Game** | On / Off | Each column holds all of its games instead of a short list |
| **Continue Column** | On / Off | Games you played most recently |
| **Play It Again Column** | On / Off | Games you played this same week a year ago |
| **Almost There Column** | On / Off | Games a few hours from their ending |
| **Friends Playing Column** | On / Off | Games your friends are playing or played lately |
| **Just Added Column** | On / Off | Games added to the library this week |
| **Gathering Dust Column** | On / Off | Games you played, then left alone for months |
| **Favorites Column** | On / Off | Your favorites |
| **Pinned Collection Columns** | On / Off | A column for each pinned collection |
| **Most Played Genre Column** | On / Off | Games in the genre you play most |
| **Platform Columns** | On / Off | A column for each platform after the picked columns |

## Content rows

**Settings > Interface > Home Screen > Content** decides what else home shows:

| Option | Layouts | What it does |
|--------|---------|--------------|
| **Installed Games Only** | All but Custom Grid | Only show downloaded games on home |
| **New Games in Recent** | Carousel, Auto Grid | How many unplayed games added in the last day join the recent section: None, Up to 3, 5 or 10, or All |
| **NEW Badge** | Carousel | Where the NEW badge sits on home cards (Right / Left), or Hidden |
| **Media Libraries** | Carousel, Auto Grid | A row for each library on your media server |
| **Continue Watching** | Carousel, Auto Grid, Columns | Movies and episodes you are part way through |
| **Next Up** | Carousel, Auto Grid, Columns | The next episode of each show you are watching |

The media rows only show anything once a media server is connected. See [Media](Media).

## Options that depend on the layout

Not every row on the Home Screen settings page applies to every layout:

- **Background** (game artwork, custom image, blur, saturation, opacity) only appears under **Carousel**. The grids and Columns fill the screen, so there is nothing behind them for those rows to tune. A Custom Grid page sets its backdrop per page instead, from the tile menu.
- **Video Wallpaper** (playback delay, mute) appears under **Carousel** and **Columns**, and under any layout on a multi-screen setup with the second screen in use.
- **Installed Games Only** is hidden under **Custom Grid**, because you place every tile yourself and the picker already lists installed games only.

See [Customization](Customization) for the background rows themselves.
