# Built-in Emulation

Argosy includes Libretro-based emulation, so you can play many systems without installing separate emulator apps.

## Core Management

Cores are downloaded during first-run setup or on-demand when you launch a game. Manage cores in Settings > Emulators > Core Management.

Each platform may have multiple core options. The default is pre-selected for best compatibility.

## Video Settings

- Aspect ratio
- Shader chains (CRT filters, etc.)
- Frame blending
- Overscan crop

## Audio Settings

- Low latency mode
- Skip duplicate frames

## Save States

The in-game menu provides quick-save and quick-load using a single slot. Multi-slot save states are not yet available.

States are stored locally and optionally synced to RomM.

Rewind is available on lighter platforms but disabled on heavy systems (N64, PS1, etc.) for performance.

## Cheats

Cheats can be:
- Fetched from CheatDB for known games
- Discovered during gameplay using built-in memory scanning tools

Toggle cheats from the in-game menu. Not available on all platforms - see [Platform Limitations](Platform-Limitations).
