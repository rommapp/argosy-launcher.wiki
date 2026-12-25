# Emulator Compatibility

Argosy supports built-in Libretro emulation plus many external emulators. Some have limitations.

## Known Limitations

| Emulator | Issue | Workaround |
|----------|-------|------------|
| ScummVM (standalone) | Requires `.scummvm` config file | Configure games in ScummVM first, or use the built-in ScummVM core |
| Vita3K | Games must be pre-installed | Install VPK in Vita3K before launching |
| Lemuroid | No intent launching | Open Lemuroid manually |
| Redream | Fails on Android 13+ | Use Flycast instead |
| melonDS | Version-dependent behavior | Use nightly builds |
| XenDroid (Xbox 360) | Launch handoff from Argosy has not been confirmed on real hardware yet | Try launching normally and report whether the game starts; AX360E is available as a fallback |
## Recently Added Platforms

| Platform | Built-in Core | External Option | Notes |
|----------|---------------|-----------------|-------|
| Neo Geo CD | NeoCD (FBNeo without the BIOS) | RetroArch (NeoCD, FBNeo or Geolith) | NeoCD is new in v3.6.0 and needs the Neo Geo CD BIOS (see [BIOS](BIOS#neo-geo-cd)) |
| NAOMI 2 | Flycast | Flycast, or RetroArch (Flycast) | New in v3.6.0. Runs like NAOMI and Atomiswave, with the BIOS in the `dc` folder (see [BIOS](BIOS#naomi-naomi-2-and-atomiswave)) |
| Arduboy | None | RetroArch (Ardens or Arduous) | RetroArch-only, no built-in core |
| Cannonball | None | RetroArch (Cannonball) | New in v3.6.0. RetroArch-only, no built-in core |
| Nintendo 3DS | Azahar | Azahar, Citra, Citra MMJ | New in v2.8.0. 64-bit devices only. Games must be decrypted. Alongside `.3ds`, `.cci`, `.cia`, `.cxi` and `.app`, the compressed dumps `.z3ds`, `.zcci` and `.zcxi` are recognised. No BIOS or firmware needed |
| Windows 3.x, Windows 9x | DOSBox Pure | RetroArch (DOSBox Pure or DOSBox Core) | New in v3.5.0 as platforms of their own. `.dosz` and `.jsdos` files stay whole on download, the way DOSBox Pure reads them |
| Nintendo Switch 2 | None | Eden NX2, Banana Native (experimental) | `.nup` files. Switch keys and firmware are not installed into Eden NX2 by Argosy; set them up in the emulator |
| Original Xbox | None | hakuX | New in v2.6.0. No built-in core. hakuX 1.2 and newer need no BIOS (see [BIOS](BIOS)). Saves sync only on devices with a root access method (see [Save Sync](Save-Sync#original-xbox-saves)) |
| Capcom Play System (CPS 1/2/3) | FBNeo | RetroArch (FBNeo, or FB Alpha 2012 CPS) | Syncs from RomM's cps1/cps2/cps3 platforms. Keep ROM sets zipped |
| Game & Watch | GW | RetroArch (GW or MAME) | Syncs from RomM's g-and-w platform |
| Commodore Amiga | PUAE | RetroArch (PUAE or PUAE 2021) | Kickstart BIOS recommended (see [BIOS](BIOS)); PUAE falls back to AROS without it. Multi-disk games support `.m3u` playlists |
| Xbox 360 | None | XenDroid, AX360E, or RetroArch (Xenia Edge) | New in v2.5.0. No built-in core; the launch handoff to XenDroid has not been confirmed on real hardware yet -- please report whether your games actually start |
| Apple II | None | RetroArch (AppleWin) | New in v2.5.0. RetroArch-only, no built-in core; the core is untested by us |
| Macintosh | None | RetroArch (Mini vMac) | New in v2.5.0. RetroArch-only, no built-in core; the core is untested by us |
| Enterprise | None | RetroArch (ep128emu) | New in v2.5.0. RetroArch-only, no built-in core; the core is untested by us |
| TI-83 | None | RetroArch (Numero) | New in v2.5.0. RetroArch-only, no built-in core; the core is untested by us |
| Java ME | None | RetroArch (SquirrelJME) | New in v2.5.0. RetroArch-only, no built-in core; the core is untested by us |
| Commodore Plus/4 | None | RetroArch (VICE xplus4) | New in v2.5.0. RetroArch-only, no built-in core; the core is untested by us |
| Commodore 128 | None | RetroArch (VICE x128) | New in v2.5.0. RetroArch-only, no built-in core; the core is untested by us |
| Commodore PET | None | RetroArch (VICE xpet) | New in v2.5.0. RetroArch-only, no built-in core; the core is untested by us |
| PC-8800 | None | RetroArch (QUASI88) | New in v2.5.0. RetroArch-only, no built-in core; the core is untested by us |
| Mega Duck | None | RetroArch (SameDuck) | New in v2.5.0. RetroArch-only, no built-in core; the core is untested by us |
| CD-i | SAME CDi | RetroArch (SAME CDi) | Built-in core since v2.8.0. Needs a BIOS (see [BIOS](BIOS#platforms-that-need-bios-in-the-built-in-emulator)) |

## Recently Added Emulators

| Emulator | Platform | Notes |
|----------|----------|-------|
| Eden Duo | Nintendo Switch | A fork of Eden. Argosy launches it the same way as Eden, and its saves sync the same way Eden's do. Pick it per platform or per game like any other emulator. With Eden not installed, **Distribute** in BIOS Files installs Switch keys and firmware into it (see [BIOS](BIOS#switch-eden)) |
| Eden NX2 | Nintendo Switch 2 | A fork of Eden for `.nup` games |
| Pizza Boy Double Slice | DS | Launches the same way as the other Pizza Boy emulators |
| arqGBA (built-in core) | Game Boy, Game Boy Color, GBA | Formerly armGBA. Downloaded from its author's GitHub releases rather than the Libretro buildbot. Pick it in **Settings > Platforms > [Platform] > Core** |
| SUPER ZSNES | SNES | Saves sync from v3.6.0, once the game's folder is picked inside SUPER ZSNES (see [Playing Games](Playing-Games#in-game-external-emulators)) |
| PokeDaisy | Game Boy, Game Boy Color, GBA, DS, 3DS | Opens on the device's main screen since it draws both screens itself. 3DS games need PokeDaisy 1.7 or newer and a decrypted `.3ds` or `.cci`. Start one 3DS game from PokeDaisy's own library first, so it downloads its 3DS part. 3DS saves sync |
| Peanuts Native (experimental) | Nintendo Switch | Plays the builds (`.nup` files) Peanuts Native makes of your Switch games. Argosy finds them in the Switch ROM folder, or in the folder set by **Peanuts Build Folder** in the Switch platform's settings. A game with a build counts as installed while Peanuts Native is its emulator, and deleting the game's download keeps the build. Saves sync. See [Peanuts Native and Banana Native](#peanuts-native-and-banana-native) |
| Joey64 | Nintendo 64 | New in v3.5.0. Saves sync, and carry over to and from RetroArch and the built-in Mupen64Plus-Next |
| azahar-rf | Nintendo 3DS | New in v3.5.0. An Azahar build; launches and syncs saves the same way as Azahar |
| WatermelonU | Wii U | New in v3.12.0. A version of Cemu that draws both screens. Saves sync the same way as Cemu |
| Pizza Boy SC Pro, Pizza Boy SC Basic | Genesis, Master System, Game Gear | New in v3.12.0. Genesis saves from the Basic app sync. Master System and Game Gear saves don't, and neither do any from the Pro app |
| Thread3D | Nintendo 3DS | New in v3.10.0. Saves sync the same way as Azahar |
| ARMSX1 | PlayStation | Saves sync from v3.4.0, from its shared PSX Lab memory cards (see [Save Sync](Save-Sync#shared-memory-cards)) |
| RetroArch newer cores (experimental) | PS2, PS3, PS Vita, Wii U, Xbox 360 and more | New in v3.4.0. RetroArch offers LRPS2, Play! and ARMSX2 (PS2), RPCS3 (PS3), Vita3K (PS Vita), Cemu (Wii U) and Xenia Edge (Xbox 360), plus Panda3DS and Citra 2018 (3DS), MesenCE, SkyEmu, NooDS, Emir, Geolith, Geargrafx and Gearlynx on their platforms. Your RetroArch build has to include the core. Saves for most of them don't sync yet (see [Save Sync](Save-Sync#which-emulators-sync)) |
| Vita3K+ | PS Vita | New in v2.25.0. Launch has not been confirmed on real hardware yet |
| XenDroid+ | Xbox 360 | New in v2.25.0. Launch has not been confirmed on real hardware yet |

## Peanuts Native and Banana Native

Peanuts Native (Switch) and Banana Native (Switch 2) turn a game dump into a build and play from it. Argosy treats a Peanuts Native game as built when Peanuts has a pack for it and either its `.nup` or its "Load NSP / XCI directly" data is still on the device.

- **Launching.** A built game starts straight in by its title ID. An unbuilt game is sent to Peanuts Native as a file, so Peanuts can add it.
- **Remove Original File** appears in the game's menus once a `.nup` exists. It deletes only the original dump; the game keeps playing from the build. It isn't offered for a "Load NSP / XCI directly" build, which still reads the dump.
- **Delete Game** on a built game from your local library (see [RomM-less Mode](RomM-less-Mode)) also deletes its `.nup`.
- **Saves.** Banana Native saves sync on RomM 5.5 and newer, including servers that name the platform `switch-2`.

## Launching a game with any app

A game's emulator picker (**Per-Game Settings > Emulator** in its **Options** menu) ends with **Other app...**. It lists every installed app, and the game launches with the one you pick. The rest of the platform keeps its emulator.

Argosy does not know where an app picked this way keeps its saves, so those games don't sync saves. To have Argosy launch it like a known emulator and sync its saves, check **Save as a custom emulator** before picking the app. See [Custom Emulators](Custom-Emulators).

## Emulator Options

**Settings > Platforms > [Platform] > Emulator Options** shows an external emulator's own config files and the values in them, along with its data folder and how Argosy reads it. An emulator whose config files Argosy does not read shows **Not supported**.

Changing a value needs root. The **Editing** row shows whether it is available. Before the first change, Argosy asks to close the emulator, since progress not saved in a running game is lost. **Undo Change** under a changed setting puts it back.

## Save Sync

Argosy attempts to locate saves for all emulators, but some may not be supported if the emulator stores data in hidden or private directories inaccessible to other apps.

## Android Restrictions

**Android 11+:** Scoped storage limits direct file access. Argosy uses content URIs where possible.

**Android 13+:** Some emulators have launch issues due to stricter intent handling.

## Steam Games

Steam games require a launcher app (GameHub, GameNative or DroidDeck) installed on your device. Argosy detects available launchers automatically. See [Steam Integration](Steam-Integration#other-steam-launchers).

## Missing or Broken Emulator Support?

If an emulator isn't supported or doesn't launch as expected, [create an issue](https://github.com/rommapp/argosy-launcher/issues) and we'll investigate.
