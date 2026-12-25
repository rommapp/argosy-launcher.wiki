# Navigation

Argosy is designed for controllers. Touch works but isn't the focus.

## Controller Basics

| Button | Action |
|--------|--------|
| D-pad / Left Stick | Move selection |
| A | Select / Confirm. On a game, **Play** |
| B | Back / Cancel. Hold to open the quick panel |
| X / Y | On a game, **Favorite** and **Details** |
| Select | **Options** for the focused game |
| Start | Navigation menu |
| LB / RB | Change page through the floating nav bar |
| LT / RT | Change section, such as the next platform or row |
| Right Stick | Jump through a long list |
| L3 | Quick menu |
| R3 | Quick panel |

These buttons work the same way on every screen. What A, X, Y and Select do to a game is up to you; see [Gamepad Buttons](#gamepad-buttons). **Select + LB** also opens the quick menu and **Select + RB** the quick panel; **Settings > Shortcuts > Select + L** and **Select + R** change them to **Quick Menu**, **Quick Panel** or **None**.

Screens show only the button hints that aren't obvious. **Settings > Navigation > Controls** lists what every button does, for **Home**, **Library** or **Collections**, and **Change Gamepad Buttons** at the bottom opens the settings for them. On a TV with no gamepad connected, it lists the remote's keys instead: **OK** does what A does, **Hold OK** opens **Options**, **Hold Back** opens the quick panel, and **Left** at the edge opens the navigation menu.

Holding a direction on the left stick keeps moving the selection. With more than one controller connected, the button hints and the controller settings follow the controller that was used last.

On rooted devices, the **Virtual Controllers** group in **Settings > Controller** seats up to four controllers once and passes them to every supported emulator as players 1 to 4. See [Virtual Controllers](Virtual-Controllers).

In settings and menus, rows with a few options show them side by side: **Left/Right** step between them, or tap the one you want. Rows with longer lists show the current value, and **A** opens a list of every option. Switches turn on and off with **A**.

After you update to v3.6.0, or finish setup, Home shows **Unified Controls** once: a short tour of the face buttons, shoulders, triggers, quick menu and quick panel. It lets you pick your **Button Icons** and turn on the quick panel over other emulators as you go, and **Controls** on its last card opens the Controls page.

### Gamepad Buttons

**Settings > Navigation > Gamepad Buttons** sets what each button does to a game in a list or grid:

| Button | Default |
|--------|---------|
| A | **Play** (downloads the game first when it isn't on the device) |
| Hold A | **Details** |
| X | **Favorite** |
| Hold X | Nothing |
| Y | **Details** |
| Hold Y | Nothing |
| Select | **Options** |

Each can be **Play**, **Details**, **Options**, **Favorite**, **Add to Collection**, **Filter**, **View Settings** or **Nothing**. **Filter** works only in the Library and inside a collection, and **View Settings** only on Home, Library and Collections. A always does something, and at least one button has to open **Options**.

**Home Buttons**, **Library Buttons** and **Collections Buttons** change single buttons for one screen; everything else stays **Same as Everywhere**. They open from the **Buttons** row of that screen's view settings, or the **Buttons** card in the Home grid editor.

A tap on the game that already has focus does what A does, and a long press opens **Options**.

### Button icons and layout

**Settings > Controller** sets how buttons are drawn, saved per controller:

- **Button Icons**: **Position** (a diamond of four dots with the button's own dot filled in), **Letters** (as printed on the controller) or **Shapes** (cross, circle, square and triangle).
- **Controller Layout**, **Swap A/B**, **Swap X/Y** and **Swap Start/Select**. See [Button icon swaps](Customization#button-icon-swaps).
- **Check Buttons** tests each button.

### Quick menu, search and keyboard

**L3** opens the quick menu; **R3** opens the quick panel. Holding **B** opens the quick panel too.

The quick menu has six pages: **Search**, **Random**, **Most Played**, **Top New**, **Recent** and **Favorites**. **Random** picks a game and offers **Roll again**, **Play**, **Details** and **Favorite**. **Top New** suggests games you have never started, and **Not interested** drops one from the list. On narrow screens the quick menu uses a smaller layout: list pages drop the preview pane, and **Random** shows its buttons as icons.

The top row of Settings is **Search Settings**. Type part of a setting's name to jump to it.

Text fields open Argosy's on-screen keyboard, which you drive with the D-pad and **A**, or by touch. When the clipboard holds text, a **Paste** button appears above the keys. The same keyboard opens for comments, posts, reviews and music search. In posts and reviews, **R3** types a new line. While Argosy is your home app, other apps can use it too; see [Interface](Customization#interface).

## Getting Around

**LB/RB** move between pages through a floating nav bar that appears while you switch and slides away a few seconds later. Choose and order its pages, Downloads included, in **Settings > Navigation > Nav Bar Pages**. **Menu Pages** there hides pages from the navigation menu and the nav bar. **Settings > Shortcuts** lets you assign spare buttons, such as M1/M2, to **Open Navigation** and **Open Quick Panel**.

On a touch screen, tap the bottom edge to bring the nav bar back, then tap a page. Turn on **Keep Nav Bar on Screen** in **Settings > Navigation** to keep it at the bottom of every page it serves. It is off by default.

Settings pages, game details and Library platforms have a back arrow left of the title that does the same as B.

While a game runs, a PlayStation-style controller's touchpad can't click the launcher behind it. Turn off **Ignore Touchpad in Games** in **Settings > Controller** if you want it to.

Prefer the older controls? Turn off **Quick Navigation** in **Settings > Navigation**. With it off there is no floating nav bar: LB/RB change section, such as the platform or tab, and LT/RT jump through long lists, a letter at a time.

The **quick panel** has a page rail; **LB/RB** move between its pages. Pages with nothing to show on your device are left off the rail.

During a game, hold **Back** for half a second to open the quick panel over it. A quick press still goes back. In the built-in emulator this works without setup and pauses the game while the panel is open. For games in other emulators that Argosy launched, turn on **Quick Panel in Other Emulators** in **Settings > Shortcuts**, then hold the system Back key in the game. It needs Argosy's **Accessibility Service**, which you turn on from **Settings > Permissions**; while the service is off the row says so.

- **Friends** -- your friends list, once social is linked. **A** opens a friend's profile and **Y** marks a favorite. A friend hosting a game has **Join** or **Spectate**; see [Netplay](Netplay#joining-a-session).
- **Settings** -- Display: theme (Light / Dark / System), accent color, orientation and brightness. On a dual-screen device it also has a second-screen brightness slider and **Swap screens**. Sound: volume and UI sounds. Controls: haptics, Swap A/B, Swap X/Y and Swap Start/Select.
- **Activity** -- **Now** shows downloads in progress and save syncing. **Recent** lists what finished lately.
- **Performance** -- live CPU, GPU, fan and battery readings where the device reports them. On supported handhelds it also has performance mode, refresh rate, the fan (Quiet / Smart / Sport / Custom, with a speed slider for Custom). Every device gets **Game overlay** and **Customize overlay** here; see [Game overlay](Customization#game-overlay). Which rows appear depends on the device. AYN handhelds offer Standard / High / Max and the fan. The AYANEO Pocket FIT offers Eco / Balanced / Streaming / Gaming / Max and the refresh rate (Auto or a fixed rate), with no fan row. If Argosy needs permission to change these, the page shows an **Allow** button first. With [Performance Profiles](Customization#performance-profiles-experimental) on, it also shows the active profile and the CPU and GPU limits.
- **Controllers** -- while [Virtual Controllers](Virtual-Controllers) is running, shows which controller plays as each player. **Reassign controllers** opens the seat screen.
- **Connections** -- a Wi-Fi tab and a Bluetooth tab, each with its switch at the top. The Wi-Fi tab lists nearby networks with **Scan again**. On rooted devices it also lists saved networks you can **Forget**, and joins a network after you enter its password; elsewhere **Join in Wi-Fi settings** opens Android's Wi-Fi panel. The Bluetooth tab lists paired devices, and **Pair a controller** searches for controllers and shows them under **Found nearby** with a **Pair** button. The same lists are in **Settings > Network and Bluetooth**.
- **Music** -- launcher music playback, playlists and game soundtracks. See [Customization](Customization).
- **Power** -- **Sleep**, plus **Restart** and **Power off** on rooted devices. Restart and Power off upload your saves first; open games are not saved, so save in-game before you use them. Without root, **Restart or power off** saves and closes built-in games, then opens Android's power menu. Without root, Sleep and the power menu need Argosy's accessibility service, and the page offers **Turn on** while it is off. **Open games** lists what is still running.

Use the **sidebar** to switch between sections; it shows your profile. Controller: **Start** to open. Touch: swipe from edge or tap hamburger.

If you're already at the leftmost UI boundary, pressing **Left** also opens the sidebar.

Settings lists its pages in five groups: **Launcher**, **Gameplay**, **Library**, **Connections** and **System**. The rows of the page you're on show beside the list. LT/RT step from page to page, or LB/RB with **Quick Navigation** off.

## Sections

### Home
Your starting point, built to get you into a game without digging through your full library. Home is not one fixed presentation: pick between columns of themed picks, the carousel, an auto grid that fills itself from your library, and a custom grid you arrange yourself. See [Home Screen Layouts](Home-Screen-Layouts).

### Library
The complete view of your games, organized by platform. It opens on a grid of your platforms rather than every game at once, so a large library starts with a short list; pick a platform to browse, filter, and manage what is in it. The filter tabs (source, platform, genre, region, players, series) scroll sideways, and filters combine: several regions or genres match any of them, while different categories must all match. Connected media libraries appear here too, alongside your consoles -- see [Media](Media).

Inside a platform, an A-Z rail on the side jumps to a letter, and the right stick steps through the letter sections: push it down for the next letter and up for the previous one. Hold it to keep stepping. It wraps from the last letter back to the first. The right stick does this whether the floating nav bar is on or off.

With the nav bar on, LT/RT switch to the previous or next platform. With **Quick Navigation** off, LB/RB switch platforms and LT/RT jump between letters as well.

The **View** button at the top of the games opens **Library Settings**: **Layout** (Grid or List), **Density**, **Titles Under Covers**, **Details Pane** and **Buttons**. The game **Options** menu also has **Filter** and **Library Settings**.

Search covers games and media together, so one query finds both.

### Collections
Custom cross-platform groupings. Create themed lists (e.g., "RPGs to finish", "Co-op games") for quick access and batch downloads.

Games in a collection or category answer the same [Gamepad Buttons](#gamepad-buttons) as everywhere else, so **Select** opens a game's **Options**. See [Collections](Collections).

### Music
Your Navidrome, Jellyfin and RomM music libraries, with playlists, Now Playing and listening stats. See [Music](Music).

### Downloads
Active and completed downloads from your RomM server. Monitor progress, retry failures, manage the queue. Multi-file games collapse into one entry with aggregate progress and a per-file breakdown.

### Apps
Installed Android apps on your device. Launch other apps without leaving Argosy.

### Resume
The games and apps still open in the background. Pick one to **Switch To** it, or open its menu to **Close** it or, on a multi-screen setup, move it to another display. **Close All** stops everything in the list.

Holding **Home** opens Resume:

- In a built-in game, when games stay open after you leave them. A tap returns to Argosy.
- In Argosy, while something is running. This needs Argosy's accessibility service and Argosy set as your home app.
- In a game Argosy launched in another emulator, on rooted devices only. Turn on **Hold Home for Game Switcher** in **Settings > Shortcuts**. This also needs the accessibility service and Argosy as your home app.

On a Retroid Pocket Duo, Home goes to the system outside built-in games, so double-tapping it opens the device's own panel.

### Settings
Configure once, forget about it. Display options, emulator assignments, RomM connection, input mapping, and more.

## Touch Shortcuts

| Gesture | Action |
|---------|--------|
| Double-tap empty area | Open the Quick Menu (close again with another double-tap) |

The Quick Menu is the same overlay you'd reach by clicking the L3 stick on a controller. It's handy when you don't have a gamepad attached.
