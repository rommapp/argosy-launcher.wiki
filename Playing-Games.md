# Playing Games

## Starting a game

**From Home:**
Home is built for getting into a game quickly, and surfaces games you're likely to want:

- Recently played
- Favorites
- Picks, chosen from your play and download history
- Pinned collections

Depending on your [home layout](Home-Screen-Layouts) the focused thing may not be a game at all, so exactly what A does follows from what you're pointing at.

Launching a game from Home uses the resolved [variant](Variants) without prompting, so the most recent thing you played picks up where you left off.

**From Library or Collections:**
Press A to play the focused game, Y or hold A to open Game Details, and Select for its **Options**. Library is for exploring and managing your full collection. These are the defaults; [Gamepad Buttons](Navigation#gamepad-buttons) changes what each button does, everywhere or per screen.

**From Game Details:**
Press A on **Play** to launch. Press Select, or hold A, to open **Options** for everything else: manage saves, select a version, manage files, and **Per-Game Settings** for emulator, core, and path overrides (see below). **X** makes the game a favorite.

A menu at the side of the page lists its sections, such as Overview, Play Time, Screenshots and Achievements. LT/RT step through them, or LB/RB with **Quick Navigation** off. Only sections the game has something for are listed.

**Play Time** shows how long and on how many days you have played the game. Its **Calendar** tab marks those days; pick one to see its sessions, with their start time, length and device. The **Hours** tab shows when in the week you usually play it. Below are when you first played it, how many sessions you had, and your average and longest session.

Game Details shows a game's 3D box, or its whole cover uncropped when it has none, and all three HowLongToBeat times. Steam games list their Steam achievements here, and Home shows them too.

Game Details also shows **Related Games**: titles from the same series and franchise, plus similar games by genre and era (re-sync your library to populate it).

If the game isn't downloaded, Argosy downloads it first automatically. To stream it from your RomM server instead, see [RomM Integration](RomM-Integration). When a save exists, locally or on your RomM server, launching offers **Continue** or **New Game**, so a freshly synced device picks up your cloud progress instead of starting over.

While a game starts, a progress overlay shows each step: checking and syncing your save, downloading the core, preparing system files, and launching. Press **B** or tap **Cancel** to stop the launch. A save or core already downloading finishes in the background, so nothing is left half-written. If you launch again right away, Argosy waits for the cancelled launch to finish first.

Once the game launches, its cover stays on screen until the game is ready to play, so you don't watch the emulator start up. In the built-in emulator it holds until the first frame. Other emulators get a short cover when Argosy has the **Display over other apps** permission. On rooted single-screen devices, GameNative games keep the cover through the container's startup and shader caching, for up to 30 seconds after the game starts.

Launching a game that is still open in the background brings it straight back, with no save check, since the emulator still holds the save. If its emulator is busy with a different game, Argosy asks before closing that one (**Close and Launch**). When the built-in emulator has no room for another open game, Argosy asks which open game to close; it saves first.

## Emulator selection and Per-Game Settings

Argosy picks an emulator based on your platform settings. To override it for a single game, open Game Details, press Select for **Options**, and choose **Per-Game Settings**. The modal covers:

- **Emulator** and **Core**: override the platform assignment for this game.
- **Save Path**: where this game's save files live (file-based emulators only). For a game on the built-in emulator it shows the folder the launch actually saves into.
- **Display Target**: which screen the game launches on (devices with more than one screen).
- **File Extension**: preferred file type when a game has multiple formats.
- **Performance Profile**: the CPU and GPU limits this game runs with, on devices that support [Performance Profiles](Customization#performance-profiles-experimental).
- A shortcut to the platform's full settings page.

Each row shows the platform-inherited default live, so you can see what the game would use before overriding anything. Overridden rows are marked and can be reset to inherit again. Changing the game's emulator resets its core to that emulator's default and clears its save location, since neither carries across emulators; the file extension, display target, and controller type overrides carry over.

Built-in Libretro cores are used by default. External emulators can be assigned per-platform in Settings, or per-game from Per-Game Settings.

## Variants and multi-disc

Games with multiple files (regional variants, translations) prompt a picker when launched from Library or Game Details. See [Variants](Variants) for how Argosy resolves which file to use and how to pin a default.

Multi-disc games are a separate case and don't show a picker at launch: Argosy registers every disc under one library entry as soon as your library syncs, whether RomM stored them as separate discs or as one folder holding all of them. Launching starts you on disc 1. On platforms that build a disc playlist (PS1, Saturn, Dreamcast, Amiga), switch discs at any point from the in-game menu's **Swap Disc** option instead of relaunching. You can keep only some discs on the device: pick them when downloading, or add and remove them from **Files** in the game's menu, and the game launches with what's there. See [Variants](Variants) for more on how the two RomM shapes are handled.

## Netplay

To host or join a session with a friend, see the [Netplay](Netplay) page. Netplay is only supported for certain cores on the [Built-in Emulator](Built-in-Emulation).

## Manuals and walkthroughs

If RomM has a manual or walkthrough for a game, it downloads with the game and opens in a page-turning reader from the game's detail page. Manuals show as two-page spreads you can swipe through and pinch to zoom. In a walkthrough, long-press a passage to highlight it and tap the bookmark to change its colour. Your place and highlights are remembered across devices.

## Multiple screens

On a device with more than one screen, **Display Target** picks which screen a game opens on, per platform or per game. Emulators that draw both of a console's screens (Azahar, MelonDualDS, PokeDaisy, and the built-in DS and 3DS cores) open on the screen that can show both, unless you pick a screen as you launch. See [Multi-Screen](Dual-Screen).

## In-game (built-in emulator)

| Combo | Action |
|-------|--------|
| Start + Select | Open in-game menu |

Other hotkeys (save/load, fast-forward, rewind, suspend) are bound in **Settings > Built-in Emulator > Controls > Hotkeys**. See [Hotkeys](Hotkeys) for defaults and configuration.

The in-game menu includes:

- [Save / Load state](Save-States)
- Swap disc (multi-disc games)
- [Cheats](Cheats) (where supported)
- Settings (video, audio, input, overrides)
- Netplay controls (open session, manage connection)
- **View Manual** and **View Walkthrough**, and on wide screens **Walkthrough Beside Game**, which moves the game over and keeps the walkthrough open next to it while you play
- Quit Game

Press Home to go back to Argosy. **Return to Argosy?** asks first; turn this off with **Settings > Built-in Emulator > Controls > Confirm Return to Argosy**. A netplay session always asks, because leaving ends it. While games stay open in the background, holding Home leaves the game running and opens **Resume**, the list of open games. Home needs the [accessibility service](Installation#accessibility-service).

## In-game (external emulators)

Argosy launches the game, but the emulator handles controls and menus from there. Two things from Argosy still work over it: the [game overlay](Customization#game-overlay), and the quick panel when you hold the system Back key, once **Quick Panel in Other Emulators** is on (see [Navigation](Navigation#getting-around)).

**SUPER ZSNES** (SNES) opens games, and writes their saves, only inside a folder it was given. Until you pick the game's folder in it, launching shows **Set Up SUPER ZSNES for Save Sync** with the steps (in SUPER ZSNES, **Game > Load > Pick Folder**, then the folder Argosy names) and **Play Now** to start anyway. That game's saves sync once the folder is picked.

## Games left open

By default a game stays open in the background when you go back to Argosy, and launching it again picks up where you left it. Built-in games stay open on any device; games in other emulators stay open only on rooted devices.

When you leave a game in another emulator, Argosy keeps its play session going for five minutes. Go back to the game within that time and the same session carries on; after it, the session ends and its save syncs.

**Settings > Platforms > Close Games When Returning to Argosy** closes the game once its save has synced instead. Progress you haven't saved in the game is lost when it closes.

## After playing

Saves sync to RomM automatically when you exit, if [Save Sync](Save-Sync) is enabled. If you're offline, saves queue locally and upload when the connection returns.
