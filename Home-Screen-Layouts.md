# Home Screen Layouts

Argosy has four home layouts -- **Carousel**, **Games**, **Custom Grid** and **Columns** -- and each one has its own options. A new install starts on **Columns**.

## Choosing a layout

**Settings > Presentation > Home Screen** opens with a live preview of the current layout, and below it a row of four choices: **Carousel**, **Games**, **Custom Grid**, **Columns**. Move to the row and press Left/Right (or tap one) to switch; the preview updates as you go.

On Home itself, **Home Settings** at the bottom of a game's **Options** menu opens the current layout's choices without leaving Home. A button set to **View Settings** in [Gamepad Buttons](Navigation#gamepad-buttons) opens them too, and their **Buttons** row sets what the gamepad buttons do on Home.

Two things worth knowing before you start:

- There is one layout setting, not one per screen. On a multi-screen setup, Home follows whichever layout you pick on whichever screen holds the controls. See [Multi-Screen](Dual-Screen).
- Each layout keeps its own options. Switching to Games and back to Carousel does not discard how you had the carousel set up.

The rows underneath the selector change with the layout, so you only ever see the options that apply to the one you're using.

## Box Art

**Box Art** sits right under the layout selector and applies to all of Home: **2D Cover** draws flat covers, **3D Box** shows RomM's own 3D box image for every game that has one, and the flat cover for the rest. With **2D Cover**, a game with no cover shows its 3D box image instead. The title appears only when no image loads. The row only appears once at least one game in your library has 3D box art, or while it is already set to 3D Box. See [RomM Integration](RomM-Integration#artwork-and-media) for where the art comes from.

How covers are drawn, their shape, border and effects, is set in **Settings > Presentation > Box Art**. See [Customization](Customization#box-art-styling).

## Carousel

One row of covers per section, with the focused game enlarged.

| Option | Values | What it does |
|--------|--------|--------------|
| **Game Info** | Ratings / Ratings and Play | What shows beside the covers: the ratings and achievements, or those plus time played and when you last played |
| **Platform Badge** | On / Off | Show the platform badge on covers |
| **Games per Row** | 5 / 10 / 20 / 30 / 40 / All | How many games each row holds. 20 by default |

Left/Right moves between games, Up/Down between platforms and sections. **LT/RT** also step between rows, or **LB/RB** with **Quick Navigation** off.

## Games

The games of one home section at a time, drawn the way the Library draws them. Nothing to arrange.

| Option | Values | What it does |
|--------|--------|--------------|
| **Layout** | Grid / List | Covers in a grid, or one row per game |
| **Density** | Large / Medium / Small | How large covers are, which sets how many fit a row. Grid only |
| **Scroll Direction** | Vertical / Horizontal | Which way the grid scrolls. Grid only |
| **Show** | 5 / 10 / 20 / 30 / 40 / All | How many games a section shows. 20 by default |
| **Titles Under Covers** | On / Off | Show each game's name under its cover. Grid only |
| **Details Pane** | On / Off | Show the focused game's details beside the games |

The D-pad moves within the section. **LT/RT** switch sections (the shoulder buttons with **Quick Navigation** off).

## Custom Grid

A grid you arrange yourself, in pages of cells. A cell can hold a game, a collection, an installed app, a piece of media, a widget, a folder of other tiles, or a picture, and a tile can be grown to cover more than one cell. You arrange it on Home itself, in edit mode.

### Edit mode (experimental)

Open edit mode any of these ways:

- Hold **A** on an empty cell or a tile that isn't a game. On a game tile, holding A does what [Gamepad Buttons](Navigation#gamepad-buttons) sets for it.
- **Edit Home** in a game tile's **Options** menu.
- **Edit Home** in the side menu.
- **Settings > Presentation > Home Screen > Edit Home**.

Edit mode has three levels. **LT** and **RT** switch between them:

| Level | What it edits |
|-------|---------------|
| **Tile** | The tile under the cursor: move it, resize it, change its look, put it in a folder, remove it |
| **Page** | The page on screen: its backdrop, blur, dim and music. On a grid that scrolls, these belong to sections instead, and **New section here** starts one at the cursor |
| **All pages** | The grid's shape and the settings every page shares |

A strip of cards along the bottom holds the settings of the level you're on. **X** moves between the grid and the strip. **A** on a card flips it or takes hold of it, the D-pad changes the value, then **A** keeps it and **B** puts it back. Cards that choose something, such as a backdrop or a game, open a drawer over the grid. **Remove tile**, **Delete page** and **Delete section** only act while you hold **A** on them.

**Start** leaves edit mode, as does **B** at the Tile level. Changes are saved as you make them.

**All pages** holds:

| Card | What it does |
|------|--------------|
| **Columns** / **Rows** | A number fixes how many cells a page has across or down. **Fit screen** fits as many as the display holds at the size the other axis sets. **Scroll** turns the grid into one long strip along that axis instead of paging. Only one axis can scroll at a time |
| **Show empty slots** | Outline the cells nothing sits on |
| **Auto fit** | Move or shrink tiles a placement lands on, instead of refusing it |
| **Add new games** | What happens to a game the moment its download finishes: **Off**, **Automatically** (a tile is appended to the last page) or **Ask first** |
| **Keep blank pages** | An added page stays even while it holds nothing. Paged grids only |

### Filling a page

Move the cursor to an empty cell and press **A** to open the **Add to Grid** picker, which also turns on edit mode. It has five tabs -- **Games**, **Collections**, **Apps**, **Media**, **Widgets** -- switched with the **shoulder buttons**. **Y** opens search, **A** places the entry on the cell you came from, **B** closes.

Only installed games are offered. A grid you curate is somewhere you reach for something to play rather than something to fetch.

The **Media** tab appears once you have connected a media server, or on a device that can play a video file you already have. See [Media](Media).

The **Widgets** tab holds:

| Entry | What it places |
|-------|----------------|
| **Random game** | Picks a game from your library |
| **Continue** | Jumps back into your last game |
| **RetroAchievements** | Your points and latest unlocks |
| **Library link** | A saved view of your library |
| **New folder** | An empty folder to drop tiles into |
| **Auto folder** | Fills itself with the games a rule matches |
| **Image** | A picture that fills its cells |
| **Sticker** | A cut-out picture with an optional outline |

### What a tile does

Pressing **A** on a filled tile depends on what it points at:

- **Game** -- launches it.
- **Collection** -- opens that collection, or takes hold of its card stack. See [Card stacks](#card-stacks).
- **App** -- launches the app.
- **Folder** -- opens it.
- **Media** -- takes hold of the tile so it plays with sound. See below.
- **RetroAchievements** -- opens the game's achievement list at your latest unlock. A RetroAchievements tile that follows one game launches it instead, and **Y** opens its achievement list.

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

In edit mode a media tile moves and resizes like any other. On a show, its **Playlist** card changes which episodes it plays.

### Moving and resizing

At the Tile level of edit mode, **A** lifts the tile under the cursor. Holding **A** on it jumps to its cards instead. While a tile is lifted:

- The D-pad moves it. Pushing it past the left or right edge carries it onto the next page over.
- **LB**/**RB** make it narrower or wider, **LT**/**RT** shorter or taller.
- **Y** steps through its looks, on a tile that has more than one.
- **A** places it, **B** puts it back.
- Placing it on a folder puts it inside.

Overlap is allowed while you move. When you place the tile, anything underneath is pushed clear, then shrunk, then moved to the first free cell -- in that order. With **Auto fit** off, a placement that lands on another tile is refused instead.

By touch: tap a cell to move the cursor there, tap again to act on it. Long-press a cell to open edit mode, and drag a lifted tile to move it.

### Tile cards

Most tiles have **Width**, **Height**, **Move to folder** and **Remove tile**. Removing a tile leaves the game itself on the device. The rest depend on the tile:

- **Look** -- **Crop** or **Fit** for a cover, **Cover** or **Stack** for a collection or Library link tile, and the outline color of a sticker.
- **Cover picture** -- on a collection or Library link tile, shows a picture of your choosing in place of its game covers. On a collection with a picture set, **Name** takes the name off the tile or puts it back.
- **Start queue** -- on a collection tile, plays it one game at a time. A running queue offers **Mark finished** and **Choose next game**.
- **Picture** -- on an image or sticker tile. A sticker with an outline also has **Outline** for its width.
- **Open folder**, **Cover**, **Backdrop**, **Accent color**, **Tile size** and **Rename** -- on a folder.

### Folders

**New folder** in the **Widgets** tab places an empty folder. To fill it, place a lifted tile on it, or use a tile's **Move to folder** card, which can also start a new folder.

Outside edit mode, **A** opens a folder. In edit mode, **LT** on a folder, or its **Open folder** card, zooms into it. Inside, **A** lifts a tile to reorder it, and its cards offer **Take out of folder** and **Remove tile**. **RT** zooms back out.

An **Auto folder** fills itself from its rule, so tiles cannot be placed in it by hand.

### Card stacks

With **Look** set to **Stack**, a collection or Library link tile shows its games as a stack of covers. **A** takes hold of the stack. Left/Right flip through it and **LB**/**RB** jump ten at a time. **A** plays the game on top, and on the last card opens the whole collection or library view. **B** lets go. By touch, tap a card to bring it to the top.

### Pages

Dots below the grid show how many pages there are and which one you're on. **LT/RT** turn pages (the shoulder buttons with **Quick Navigation** off), as does running the cursor off the left or right edge. Swipe left or right by touch.

The last position in the set is an **Add a page** stub; confirming there moves you onto a new page. The page becomes real once something is placed on it, unless **Keep blank pages** is on. **Delete page** at the Page level of edit mode removes the page on screen. The last remaining page cannot be deleted.

When a smaller grid leaves tiles with nowhere to sit, Argosy keeps them instead of deleting them, and a "hidden" count shows on the grid. The **Hidden tiles** card at the Page level lists them. Pick one to place it back on the page.

### Page backdrop and music

Each Custom Grid page carries its own backdrop and its own music, so a page of racing games can look and sound different from a page of RPGs. Both are set at the Page level of edit mode, and both follow the page rather than its position, so reordering pages keeps each one's decoration with it.

The **Backdrop** card offers:

| Choice | What it does |
|--------|--------------|
| **Artwork from a game** | Pick a game, then pick which of its artwork to use |
| **A file on this device** | A picture, a GIF or a video |
| **Cover glow** | Soft colors from the focused game's cover |
| **No backdrop** | Clears it |

**Blur** softens a picture backdrop and **Dim** darkens any backdrop.

The **Music** card offers:

| Choice | What it does |
|--------|--------------|
| **Launcher music** | The global background music, same as everywhere else |
| **No music** | Silence while the page is shown |
| **This page's video** | The audio from a video tile on this page, if one is placed |
| **Your soundtracks** | Any track from your soundtrack library |

On a multi-screen setup, the edit mode's controls appear on the other screen. See [Multi-Screen](Dual-Screen).

## Columns

A row of columns side by side, each one a theme of games. Each column heads its games with the theme name and a short reason, such as "A year ago this week". The focused column's border follows the **Border Style** and **Border Thickness** in **Settings > Presentation > Box Art**. A game that's running is marked in its column.

| Option | Values | What it does |
|--------|--------|--------------|
| **Info Band** | On / Off | Title, facts and recent play of the focused game below the columns |
| **Games per Column** | 5 / 10 / 20 / 30 / 40 / All | How many games each column holds. 20 by default |
| **Columns** | A checklist | Which columns show. The row counts how many you picked |
| **Platform Columns** | On / Off | A column for each platform after the picked columns |

The **Columns** checklist holds:

| Column | What it shows |
|--------|---------------|
| **Continue Column** | Games you played most recently |
| **Picks Column** | Games picked from your library |
| **Play It Again Column** | Games you played this same week a year ago |
| **Almost There Column** | Games a few hours from their ending |
| **Friends Playing Column** | Games your friends are playing or played lately |
| **Just Added Column** | Games added to the library this week |
| **Gathering Dust Column** | Games you played, then left alone for months |
| **Favorites Column** | Your favorites |
| **Pinned Collection Columns** | A column for each pinned collection |
| **Most Played Genre Column** | Games in the genre you play most |

## Content rows

The **Content** group in **Settings > Presentation > Home Screen** decides what else home shows:

| Option | Layouts | What it does |
|--------|---------|--------------|
| **Installed Games Only** | All but Custom Grid | Only show downloaded games on home |
| **New Games in Recent** | Carousel, Games | How many unplayed games added in the last day join the recent section: None, Up to 3, 5 or 10, or All |
| **NEW Badge** | Carousel | Where the NEW badge sits on home cards (Right / Left), or Hidden |
| **Picks** | Carousel, Games | A row of games picked from your library. Columns has its own **Picks Column** |
| **Media Libraries** | Carousel, Games | A row for each library on your media server |
| **Continue Watching** | Carousel, Games, Columns | Movies and episodes you are part way through |
| **Next Up** | Carousel, Games, Columns | The next episode of each show you are watching |

The media rows only show anything once a media server is connected. See [Media](Media).

## Options that depend on the layout

Not every row on the Home Screen settings page applies to every layout:

- **Background** (game art, backdrop or custom image, plus blur, saturation and opacity) only appears under **Carousel** and **Games**. Custom Grid and Columns fill the screen, so there is nothing behind them for those rows to tune. A Custom Grid page sets its backdrop per page instead, from edit mode.
- **Video Wallpaper** (playback delay, mute, style) appears under **Carousel** and **Columns**, and under any layout on a multi-screen setup with the second screen in use.
- **Installed Games Only** is hidden under **Custom Grid**, because you place every tile yourself and the picker already lists installed games only.

See [Customization](Customization) for the background rows themselves.
