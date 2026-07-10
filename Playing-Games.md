# Playing Games

## Starting a game

**From Home:**
Press A to launch immediately. Home surfaces games you're likely to want:

- Recently played
- Favorites
- Recommendations based on your play and download history
- Popular titles (high community ratings)
- Pinned collections

Home launches use the resolved [variant](Variants) without prompting, so the most recent thing you played picks up where you left off.

**From Library:**
Press A to open Game Details. Library is for exploring and managing your full collection. From Game Details, press A to launch.

**From Game Details:**
Press Start to open the context menu for additional options — emulator selection, manage saves, select variant, netplay, etc.

Game Details also shows **Related Games** — titles from the same series and franchise, plus similar games by genre and era (re-sync your library to populate it).

If the game isn't downloaded, Argosy downloads it first automatically. When a save exists — locally or on your RomM server — launching offers **Continue** or **New Game**, so a freshly synced device picks up your cloud progress instead of starting over.

## Emulator selection

Argosy picks an emulator based on your platform settings. To use a different emulator:

- Open Game Details.
- Open the context menu (Start).
- Change the emulator assignment.

Built-in Libretro cores are used by default. External emulators can be assigned per-platform in Settings, or per-game from the context menu.

## Variants and multi-disc

Games with multiple files (regional variants, translations, multi-disc sets) prompt a picker when launched from Library or Game Details. See [Variants](Variants) for how Argosy resolves which file to use and how to pin a default.

Multi-disc games show a disc picker each time you launch (selection is per-session, not persisted), and you can switch discs mid-game from the in-game menu.

## Netplay

To host or join a session with a friend, see the [Netplay](Netplay) page. Netplay is only supported for certain cores on the [Built-in Emulator](Built-in-Emulation).

## Dual-screen devices

On supported handhelds with a secondary display, you can pin a game to the second screen from its detail page. See [Dual-Screen](Dual-Screen).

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
- Exit

## In-game (external emulators)

Argosy launches the game, but the emulator handles controls and menus from there. Argosy detects when the emulator exits and returns to the library.

## After playing

Saves sync to RomM automatically when you exit, if [Save Sync](Save-Sync) is enabled. If you're offline, saves queue locally and upload when the connection returns.
