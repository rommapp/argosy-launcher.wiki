# Multi-Screen

Argosy works with any number of screens: the second display on a dual-screen handheld, a dock driving a television, or an external monitor. They all use the same system. Each screen gets a job, and you can change which screen does what.

## Screen roles

Every attached screen holds one role:

- **Control**: menus open here and the controller drives it.
- **Presentation**: shows what you are looking at, with no controls of its own: the focused game's art and details, play time and storage breakdowns, and friends' activity.
- **App Screen**: games and apps sent to this screen open here, with no launcher.
- **Off**: Argosy puts nothing on this screen.

Built-in screens are assigned by panel size and external screens by plug order. External monitors show Argosy content, not a mirror of the handheld.

## Settings

Everything lives in **Settings > Displays**:

- **Enable Dual-screen Mode**: turns on the second screen. With it off, Argosy runs on one screen only.
- **Control Screen**: which screen menus open on: **Auto** or one of the screens by number. The other one becomes the presentation screen.
- **Navigation Menu**: the screen the side menu opens on. The controller keeps driving the control screen.
- **App Dock** sets which screen holds the bar of pinned apps under Home: **Control screen** or **Presentation screen**. On the presentation screen the dock responds to touch only.
- **Match Game Screen Sizes** (AYN Thor): a DS game in the built-in emulator shows both screens at the same size, meeting at the hinge.
- **Screen Layout**: a map of every attached screen, drawn where it sits on the device. Pick a screen to give it a role.

Each combination of attached screens remembers its own layout, so plugging a monitor in or out restores the arrangement you set for it last time.

## Swapping screens and moving the controller

- **Swap Screens** on the app bar, or holding **Select** on most screens, trades the control and presentation roles. A short press of Select keeps the screen's own action, such as opening a game's **Options**. **Settings > Shortcuts > Screen Swap** switches this around so a press swaps. While a game is running, Select keeps each screen's own action.
- On the AYN Thor, swapping screens while a built-in game runs carries the game to the other screen without restarting it. A DS or 3DS game swapped to the Thor's lower screen shows both of its screens there.
- The **monitor button** on the app bar sends controller input to any screen. Screen numbers appear on the screens themselves so you can tell them apart.

## The presentation screen

**Settings > Displays > Presentation Screen** controls how the other screen shows the focused game:

- **Layout**: Cinematic or Logo Only (the game's clear logo).
- **Shade**: Gradient, Solid, Blur, or None, with **Shade Strength**. Gradient also has **Background Blur**.
- **Cover Art**: Cover, 3D Box, or Title Only. Shown for the Cinematic layout. **3D Box** draws a box from the cover and spine scans, then falls back to RomM's 3D box image and then the cover; see [RomM Integration](RomM-Integration#artwork-and-media).
- **Stats**: which details appear: developer, release year, players, genre, ratings, difficulty, play time, time to beat, achievements, and friends playing.

When you move to another game, the background fades to the new one, and the cover and details fade in once you stop. Paging quickly through games only changes the background. On the Logo Only layout, a game's logo bobs gently while it is on screen; a game with no logo image shows its title, which stays still. With **Reduced Motion** on (Settings > Interface), every change is instant.

With **Show Video Wallpaper** on, the presentation screen plays the focused game's gameplay video from RomM, or its YouTube trailer when RomM has none. It doesn't play for a game that is running or with Reduced Motion on.

The presentation screen follows Home, Library and Collections, showing the focused game or collection. On the **Save Sync** screen it shows the highlighted game's play history instead: a calendar with the days you saved, when in the week you usually play, and how much you've played it on each device.

While you edit one platform's settings, the presentation screen shows that platform's name and games. That covers a platform's detail page, built-in emulator video and controls set for a platform, core options, a platform opened in BIOS, and a platform's games in Storage. A platform with no games leaves the screen on its usual background.

## Choosing where games and apps open

**Settings > Displays > Display Targets** sets the defaults:

- **Games**: the screen games open on unless a platform or game says otherwise: Presentation, Control, or App Screen when one is set in Screen Layout.
- **Apps**: the screen apps open on. It starts on the App Screen when there is one, otherwise Presentation.
- **By Platform and App**: every platform and app, grouped under the screen it opens on now. Press A on one to pick its screen or **Use default**, and Y to reset it. LB and RB jump between screens.

**Display Target** in platform settings, or in a game's options on its detail page, overrides the default for that platform or game. **Default** follows the Games setting above. Emulators that draw both of a console's screens (Azahar, MelonDualDS, PokeDaisy) and the built-in DS and 3DS split open on the screen that can show both, whatever the Display Target, unless you pick a screen as you launch.

To reorder pinned apps on the app bar, hold A on one and choose **Reorder**, then move it with Left/Right and press A to save or B to cancel. On a touch screen, press and hold an app and drag it.

To pick a screen as you launch, hold A on an app or game: in the Apps screen, the app bar, the app drawer, a custom grid tile, or the Home game menu. Argosy opens it on the screen you choose and remembers that choice for next time.

While you edit the custom grid, the editor's level switch and setting cards appear on the other screen, where you can work them by touch. See [Home Screen Layouts](Home-Screen-Layouts#edit-mode-experimental).

## During play

While a game runs on one screen, the other shows an in-game dashboard, driven by touch, with your status bar (clock, battery) at the top:

- **Session**: play time for this session, total time, sync status, and recent save states. Tap a state twice to load it.
- **States**, **Trophies**, **Cheats** and **Settings** for the running game.
- **Manual** and **Guide**: the game's manual and walkthrough, if it has them.
- **Quit**: opens **Leave the game?**. **Return to Argosy** leaves the game running in the background; **Close game** stops it, and anything not saved in the game is lost. A game that can't be closed from here offers Return to Argosy only.

## Docks and televisions

When a dock drives a television, the layout for that set of screens applies. If the dock blanks the handheld's built-in screens (a firmware setting on some devices), Argosy runs on the television instead.

## Media on both screens

Your [Jellyfin](Media) libraries appear on Home beside your games, and play from there the same way a game launches.

Video opens on the larger screen unless a game already holds it. While something plays, the other screen browses that library: a show lists its seasons and episodes and marks the one playing, so you can jump to a different episode without leaving what you are watching. Episodes otherwise continue on their own.

The controller stays with playback rather than with the browsing, so skipping and pausing keep working while the second screen is on something else. That screen takes touch instead. Left idle during playback it dims to 40% after 30 seconds and goes fully dark after a minute, and a touch wakes it without acting on whatever it lands on.

## Music on both screens

On the [Music](Music) page, the presentation screen shows the focused album and where it sits in its column. In Now Playing, the presentation screen shows the art, the track's position and what plays next, while the control screen keeps the seek waveform, the playback buttons and the running order. **Swap screens** in the guide bar trades the two.

On the Resume page, moving to the player card puts the Now Playing art on the presentation screen. The card's queue button drops the running order down under it on the control screen.

Tapping the track name in the presentation screen's status bar opens Now Playing on the control screen.

## The console's second screen

DS, DSi and 3DS games played on the built-in emulator put the console's lower screen on your second display, with the top screen on the main one. It covers melonDS (DS, DSi) and Azahar (3DS), and needs no setting of its own: if dual-screen is active and a second display is present, the split happens on launch.

The **GBA DS** core (new in v3.5.0) does the same for Game Boy, Game Boy Color and GBA games, drawing its second screen on the other display. Pick it in **Settings > Platforms > [Platform] > Core**. It is also a RetroArch core choice; RetroArch only loads cores installed through its own menu, so on a rooted device Argosy installs it for you, and otherwise it places the core in RetroArch's downloads folder and shows how to install it from RetroArch's **Install or Restore a Core**.

Touch the lower display and the game receives it, so DS stylus input and 3DS touch controls land where you expect. While the split is running Argosy sets the core's screen layout itself, so a layout you picked in Core Options is not used for its duration. Single-screen games are untouched and keep whatever layout you set.

## Known limitations

- The standard loading interstitial and launch sound may not play when a game launches on another screen.
- Detecting when an external emulator (like RetroArch) has closed is less reliable across screens, so Argosy may take longer to notice you've exited a game there.
- Nintendo DS touch is tied to the DS bottom screen. melonDS only accepts stylus taps when the bottom screen is part of the active layout, so a single-screen "top only" layout disables touch, even after you swap which physical display shows it.

If you hit odd behavior on a multi-screen setup, report it at [GitHub Issues](https://github.com/rommapp/argosy-launcher/issues) with your device model and what was attached.
