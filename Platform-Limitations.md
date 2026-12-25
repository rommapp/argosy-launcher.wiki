# Platform Limitations

Some platforms have restrictions due to emulator design, Android limitations, or technical constraints.

## External Emulator Setup Requirements

Several emulators require manual setup before Argosy can launch games:

### ScummVM (Point-and-Click Adventures)
- **Requirement:** Games must be added to the standalone ScummVM app's game list first
- **Steps:** Open ScummVM, add your game directories, let it detect games
- **Why:** Argosy launches via game ID, which requires ScummVM to know about the game

This applies to the standalone app only. The built-in emulator has its own ScummVM core.

### Vita3K (PS Vita)
- **Requirement:** Games must be installed within Vita3K
- **Steps:** Extract/install VPK files directly in Vita3K before launching from Argosy
- **Why:** Argosy passes the title ID; the game must already exist in Vita3K's library

### Switch Emulators (Yuzu, Ryujinx, Sudachi, etc.)
- **Requirement:** Encryption keys (`prod.keys`) and firmware
- **Eden and Eden Duo:** Argosy installs both from your RomM server with **Distribute** in Settings > BIOS Files (see [BIOS](BIOS#switch-eden))
- **Other Switch emulators, including Eden NX2:** place `prod.keys` in the emulator's keys directory yourself (varies by emulator)

### General First-Run
Most external emulators should be opened at least once to complete their own setup (permissions, directories) before launching games from Argosy.

## BIOS Distribution

Argosy can auto-distribute BIOS files to supported emulators from Settings > BIOS Files.

**Supported:**
- RetroArch, DuckStation, NetherSX2, ARMSX2, ARMSX1, melonDS, Flycast, Redream, Pizza Boy GBA, Saturn.emu, Eden

ARMSX1 boots the BIOS for the console model selected in its own settings, so after distributing, pick the model whose BIOS you have (for example SCPH-5501 for US games).

**Manual setup required:**
- Switch emulators other than Eden and Eden Duo (keys, not BIOS)
- Dolphin, PPSSPP, 3DS emulators (no BIOS needed)
- Arcade emulators (ROM-specific)
- Xbox 360 (XenDroid, AX360E) -- no BIOS needed
- Original Xbox (hakuX) -- no BIOS needed from hakuX 1.2 on (see [BIOS](BIOS)). Saves sync only on devices with a root access method: AYN, Retroid and some Ayaneo handhelds, because hakuX 1.2 keeps them in private storage with no way to set a custom save path (see [Save Sync](Save-Sync#original-xbox-saves))
- PS3 (aPS3e) -- needs `PS3UPDAT.PUP` firmware, imported through the emulator's own installer (see [BIOS](BIOS))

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
- PSP, NDS, 3DS

See [Rewind](Rewind#default-state) for the full list. Performance varies by device.

### Dolphin and Flycast

Dolphin (GameCube / Wii) and Flycast (Dreamcast) can crash when asked for a save
state. When you leave one of these games, Argosy writes its battery save but takes no
automatic save state.

Save states are off by default for both cores. They can restore audio and game logic
while leaving the video black. An experimental toggle, **Settings > Built-in Emulator >
Saves > Dolphin and Flycast Save States**, turns them back on for casual
games, from the next launch. Expect black screens or crashes when it is on.

PSP, 3DS and CD-i have no save states in the built-in emulator. Other
hardware-rendered cores, including Mupen64Plus-Next and ParaLLEl N64, keep their save
states.

## Emulators That Don't Support External Launch

| Emulator | Issue |
|----------|-------|
| Lemuroid | Does not support intent launching - must open manually |
| Redream | Launch failures on Android 13+ - use Flycast instead |
