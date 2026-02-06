# Platform Limitations

Some platforms have restrictions due to emulator design, Android limitations, or technical constraints.

## External Emulator Setup Requirements

Several emulators require manual setup before Argosy can launch games:

### ScummVM (Point-and-Click Adventures)
- **Requirement:** Games must be added to ScummVM's game list first
- **Steps:** Open ScummVM, add your game directories, let it detect games
- **Why:** Argosy launches via game ID, which requires ScummVM to know about the game

### Vita3K (PS Vita)
- **Requirement:** Games must be installed within Vita3K
- **Steps:** Extract/install VPK files directly in Vita3K before launching from Argosy
- **Why:** Argosy passes the title ID; the game must already exist in Vita3K's library

### Switch Emulators (Yuzu, Ryujinx, Sudachi, etc.)
- **Requirement:** Encryption keys must be installed manually
- **Steps:** Place `prod.keys` in the emulator's keys directory (varies by emulator)
- **Why:** Legal reasons prevent Argosy from distributing or managing Switch keys

### General First-Run
Most external emulators should be opened at least once to complete their own setup (permissions, directories) before launching games from Argosy.

## BIOS Distribution

Argosy can auto-distribute BIOS files to supported emulators from Settings > BIOS.

**Supported:**
- RetroArch, DuckStation, NetherSX2, melonDS, Flycast, Redream, Pizza Boy GBA

**Manual setup required:**
- Switch emulators (keys, not BIOS)
- Dolphin, PPSSPP, 3DS emulators (no BIOS needed)
- Arcade emulators (ROM-specific)

## Built-in Emulator Limitations

### Cheats Unavailable

These platforms don't support cheats due to dynamic memory allocation:

- GameCube, Wii
- PS2, PSP, PS Vita
- Dreamcast, Saturn
- NDS, DSi, 3DS
- 3DO, Jaguar

CheatDB and memory scanning won't work on these systems.

### Heavy Platforms

Rewind is disabled on resource-intensive systems:

- N64, PS1, PS2
- Saturn, Dreamcast
- PSP, NDS

Performance varies by device.

## Emulators That Don't Support External Launch

| Emulator | Issue |
|----------|-------|
| Lemuroid | Does not support intent launching - must open manually |
| Redream | Launch failures on Android 13+ - use Flycast instead |
