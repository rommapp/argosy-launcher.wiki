# Built-in Emulation

Argosy bundles its own emulator powered by the Libretro core specification, so many systems play without installing a separate emulator app. It is a fork of LibretroDroid tightly integrated with Argosy's save sync, RetroAchievements, cheats, and netplay.

Built-in emulation is separate from RetroArch. Settings, saves, and hotkeys for built-in do not transfer to RetroArch and vice versa. External emulators (including RetroArch) are covered in [Emulator Compatibility](Emulator-Compatibility); the pages linked below are only about the built-in experience.

## Feature pages

- [Save States](Save-States) -- quick slot, numbered slots, sync behavior
- [Rewind](Rewind) -- defaults, per-platform behavior, restrictions
- [Hotkeys](Hotkeys) -- default bindings, configuration, Player 1 limit
- [Video](Video) -- shaders, filters, aspect ratio, rotation, frames, Immersion mode, audio toggles
- [Custom Shader Chain](Custom-Shader-Chain) -- the chain editor and shader catalog
- [Cheats](Cheats) -- CheatDB, variants, memory scanner
- [Speedrun Mode](Speedrun) -- split tracking, timer panel, hotkeys
- [BIOS](BIOS) -- RomM firmware sync and distribution

## Core Downloads

Cores are not bundled with the APK. Argosy downloads the appropriate core from the Libretro buildbot the first time you need it:

    https://buildbot.libretro.com/nightly/android/latest/<abi>/

arqGBA (Game Boy, Game Boy Color, GBA), formerly armGBA, is the exception. Libretro does not build it, so Argosy downloads it from its author's latest GitHub release. Updates keep working after the rename.

If you launch a game for a platform that has no core installed yet, Argosy downloads the default core for that platform automatically before the game starts. You can also opt into bulk core downloads during first-run setup, or fetch cores ahead of time from **Settings > Built-in Emulator > Manage Cores**.

In Manage Cores, each core shows:

- Install status (installed vs. available)
- Whether an update is available
- Netplay support

From here you can download a core on demand (e.g. to swap from FCEUmm to Nestopia for NES) or update an installed core to the latest nightly. When any installed core has a newer build, an **Update all N cores** row appears at the top of Manage Cores (**Update 1 core** when there is only one). Select it to download every pending update in turn; the row shows which core it is on, and how many failed if some could not update. It needs a connection; offline, Argosy shows "Cannot update cores while offline" and changes nothing.

If a launch fails because the device is offline and the core hasn't been downloaded yet, Argosy surfaces the error and lets you retry once you're back online.

If a core crashes, Argosy notices on the next launch and offers to roll back to a previously installed version of that core. It keeps the recent core builds it has downloaded so a known-good binary is available to restore, and verifies a core's integrity when checking for updates.

For some cores, Argosy also downloads supporting assets the first time you launch the platform. PPSSPP (PSP) pulls a small bundle of fonts and helper files so in-game menu text renders. ARMSX2 (PS2) pulls its compatibility overrides file and a font. These happen automatically and silently; you'll just notice the first launch takes a little longer. If the ARMSX2 download fails the game still starts, and Argosy tries again on the next launch.

## ARM Architecture (ARMv7 vs ARMv8)

Argosy is built for modern 64-bit Android devices. ARMv7 (32-bit) works and is community-tested -- see the notes below before installing the 32-bit APK.

### ARMv8 (arm64-v8a) -- supported

This is the default for every modern emulation handheld and the only ABI Argosy is actively tested against. Grab `argosy-vX.Y.Z-arm64.apk` from the release page, or the universal APK if you are unsure.

When Argosy needs a core, it downloads the matching ARMv8 build from the Libretro buildbot:

    https://buildbot.libretro.com/nightly/android/latest/arm64-v8a/

### ARMv7 (armeabi-v7a) -- community-tested

A 32-bit APK (`argosy-vX.Y.Z-arm32.apk`) is published alongside each release. Every Libretro core Argosy ships is available for ARMv7 on the upstream buildbot **except Dolphin (GameCube / Wii) and Azahar (3DS)**, which are 64-bit only. Launching a GameCube, Wii, or 3DS game on a 32-bit device fails with "Core is not published for armeabi-v7a." ARMSX2 (PS2) is also 64-bit only; the 32-bit APK does not offer it, so PS2 games launch in a standalone emulator.

Confirmed working: an Amazon Fire TV Cube (3rd gen, Fire OS 7 / Android 9) runs SNES, N64 and PlayStation at full speed with the built-in emulator, and a Fire TV Stick 4K runs Argosy as well. Both are 32-bit-only devices.

Things to know on 32-bit hardware:

- **Performance** depends on the system. PPSSPP, Parallel N64, Beetle PSX HW, Beetle Saturn, melonDS and Flycast all download for ARMv7, but the heavier systems may not reach full speed on older devices.
- **64-bit devices remain the main test target.** Report anything that behaves differently on 32-bit at [GitHub Issues](https://github.com/rommapp/argosy-launcher/issues).
- When a core download fails on a 32-bit device, the error includes the ABI (e.g. "Core is not published for armeabi-v7a"), which tells an ABI mismatch apart from a network failure.

### Architecture override (advanced)

**Settings > Built-in Emulator > Architecture** lets you force Argosy to request 32-bit or 64-bit cores regardless of the auto-detected ABI. This is intended for development and testing; changing it deletes already-downloaded cores and forces a re-download. Most users should leave it on the auto-detected value.

## Per-Platform Cores

Most systems have a default core chosen for broad compatibility. Some platforms offer alternatives -- for example, NES has FCEUmm (default) and Nestopia, SNES has Snes9x (default) and bsnes, N64 has Mupen64Plus-Next in GLES3 and GLES2 variants plus Parallel N64, and PS1 has Beetle PSX HW (default), PCSX ReARMed and SwanStation.

Beetle PSX HW needs a PlayStation BIOS (`scph5500.bin`, `scph5501.bin` or `scph5502.bin`). When none of them is on the device, PlayStation games start in PCSX ReARMed instead, which boots without one. This only happens while you have left the core on its default; a core you pick for the platform or the game is always used.

SwanStation is new in v3.1.0. It takes the same BIOS files as Beetle PSX HW, and also `psxonpsp660.bin` or `ps1_rom.bin`. Multi-disc games change discs with **Swap Disc** in the in-game menu.

To switch cores:

- **For a whole platform** -- **Settings > Platforms > [Platform] > Core**. Affects every game on that platform that doesn't have a per-game override.
- **For a single game** -- open the game's **Options** menu, select **Per-Game Settings**, and change the Core row. Overrides the platform default for that game only.

If you switch to a core that isn't installed yet, Argosy downloads it on the next launch.

Game Boy, Game Boy Color and GBA can also use arqGBA, and ScummVM games run on the built-in ScummVM core.

Neo Geo CD runs on NeoCD, new in v3.6.0, which keeps a save for each game. It needs the Neo Geo CD BIOS (see [BIOS](BIOS#neo-geo-cd)). Without it, Neo Geo CD games start in FBNeo instead. As with PlayStation, this only happens while you have left the core on its default.

Some systems have no alternative in the built-in emulator (e.g. GameCube uses Dolphin, PSP uses PPSSPP). In those cases the platform setting only exposes the one option.

## Core Options

Some cores expose their own settings -- renderer, screen layout, BIOS behavior, and the like. Argosy ships curated options for the cores that support them, saved per core and persisted across launches. You can reach them in three places:

- **Settings > Built-in Emulator > Core Options** -- pick a platform and core, then adjust its options.
- **Settings > Platforms > [Platform] > Core Options** -- the same options for that platform's core.
- **In-game** -- open the in-game settings overlay and switch to the **Core Options** tab to change the running core's options without leaving the game.

Most options apply immediately; a few only take effect after the game is relaunched, and those say so in their description. The in-game tab is greyed out for cores that have no configurable options.

Retro-8 (PICO-8) is considered **unstable** until it has gone through real-device testing. Report crashes or rendering issues at [GitHub Issues](https://github.com/rommapp/argosy-launcher/issues).

ARMSX2 is the built-in PlayStation 2 core. It runs on 64-bit devices only (see [ARM Architecture](#arm-architecture-armv7-vs-armv8) above). It is **unstable** until it has been through real-device testing; report crashes, rendering issues or save problems at [GitHub Issues](https://github.com/rommapp/argosy-launcher/issues).

- **BIOS** -- ARMSX2 needs a PS2 BIOS. Argosy copies it from RomM for you; see [BIOS](BIOS#ps2-built-in-armsx2).
- **Memory cards** -- every PS2 game shares the two cards `Mcd001.ps2` and `Mcd002.ps2` in the core's `pcsx2/memcards` folder. There is no per-game card choice for the built-in core. [Save Sync](Save-Sync#shared-memory-cards) still keeps each game's saves separate on the server.
- **Save states** -- not available for ARMSX2. Use the game's own saves.
- **Graphics** -- the renderer defaults to Vulkan and switches to OpenGL on devices without Vulkan 1.1. ARMSX2 always runs on the system GPU driver, so a custom GPU driver never applies to PS2. See [Video](Video#graphics).

If you already played PS2 games through NetherSX2, ARMSX2 (standalone) or another installed PS2 emulator, Argosy keeps launching them there; pick the built-in from **Settings > Platforms > PlayStation 2** to switch.

PC-FX (Mednafen PC-FX), Philips CD-i (SAME CDi) and Atari Jaguar (Virtual Jaguar) were added in v2.8.0. As with every newly added libretro core, treat them as **unstable** until they have been through real-device testing, and report crashes or rendering issues at [GitHub Issues](https://github.com/rommapp/argosy-launcher/issues).

## DS screen layout

**Settings > Platforms > DS** has a **Screen Layout** group that sets how a DS game arranges its two screens. **Upright** and **Sideways** each keep their own layout, one for each way you hold the device. Bind **Next Screen Layout** in [Hotkeys](Hotkeys) to switch layouts while you play.

## Game overlay

**Game overlay** and **Customize overlay** in **Settings > Built-in Emulator** put a small readout over the game, such as the battery, clock or FPS. They are the same settings as in **Settings > Interface**. See [Game overlay](Customization#game-overlay).

## Per-Game Settings

Core options and controller mappings can be overridden for a single game, leaving your global defaults untouched. The two are independent: a game can use custom controls with global core settings, or custom core settings with global controls -- neither implies the other.

- **Core options** -- in the in-game settings overlay, open the **Core Options** tab and turn on **Game-specific settings**. Changing an option then forks it to this game only; options you leave alone keep inheriting your global defaults.
- **Controller mapping** -- open the **Controls** tab and turn on **Game-Specific Controls**, then use **Input Mapping** to remap buttons for this game only. The same toggle also scopes the per-port controller type below.

Per-game overrides are stored against the game and persist across relaunches. Turn the toggle off to fall back to your global settings.

## Controller Type per Port

Some cores let a single port accept more than one kind of controller -- a PlayStation core offering standard pad, analog, or Multitap, or an N64 core offering controller vs. mouse. Where a port has more than one option, the in-game settings overlay's **Controls** tab shows a **Player N Controller** row for it. The choices and their labels come straight from that core's own advertised device list, so they vary by core, and the row does not appear at all for a port where the running core only advertises one device.

Changing a port's controller type is stored the same way as the rest of your emulator settings: globally by default, or per-game when **Game-Specific Controls** is on (see [Per-Game Settings](#per-game-settings) above). Each core keeps its own choice, so switching a system to a different core never carries over a controller type that core does not have. Reassigning a running core's input device can hang some cores, so a change made in-game is saved but shows **Applies next time you launch** -- it takes effect on the next launch rather than immediately.

You can also set the controller type before playing, in **Settings > Built-in Emulator > Controls** with a platform picked in the header instead of the global settings. A **Player N Controller** row appears for each port where the platform's selected core offers more than one device, listing that core's own devices: for example light guns and the Arkanoid paddle on NES, the Super Scope on SNES, 6-button pads and multitaps on Genesis, DualShock and neGcon on PlayStation, or the Wii Remote with a Nunchuk, Classic Controller or MotionPlus on Wii. Cores that only take a standard pad show no row. A choice made here also applies the next time a game starts.

Triggers that sense how far you press them send that to the core, so a half-pressed trigger counts as half in games that read it. A trigger you bound to a hotkey is not sent to the game. On controllers whose triggers are plain buttons, holding one counts as pulling it all the way, so the Wii Classic Controller's L and R work in Dolphin.

## Select as Back

Some controllers send Back where a Select button would be, which opens the in-game menu instead of pressing Select. **Select as Back** in **Settings > Built-in Emulator > Controls** (also in the in-game settings) plays that Back press as Select: **Auto** does it for controllers without a Select button, **On** always, **Off** never.

## Motion Controls

Games that read tilt or rotation use your device's own motion sensors in these built-in cores:

| Core | Games |
|------|-------|
| mGBA | Game Boy and Game Boy Advance tilt and gyro cartridges, such as WarioWare: Twisted!, Yoshi Topsy-Turvy and Kirby Tilt 'n' Tumble |
| VBA-M | The same tilt and gyro cartridges |
| melonDS DS | DS games with a Motion Pak in Slot-2 (set in the core options) |
| Azahar | 3DS games that use the gyroscope |
| Dolphin | Wii games, through the Wii Remote's motion |

**Motion Controls** in **Settings > Built-in Emulator > Controls** turns this on or off, globally or per platform. The in-game settings overlay's **Controls** tab has the same switch. It is on by default and shows for Game Boy, Game Boy Color, Game Boy Advance, DS, 3DS and Wii. With it off, a core that has stick controls for tilt (Dolphin, VBA-M) uses those instead. Motion is never sent during netplay.

### Gyro aim

On Wii, turning the device moves the Wii Remote's aim. **Gyro Aim Sensitivity**, **Invert Gyro Aim Horizontally** and **Invert Gyro Aim Vertically** sit under **Motion Controls**. Bind **Recenter Gyro Aim** in [Hotkeys](Hotkeys) to make the way the device points now the center of the aim.

### Sunlight

Boktai and other solar-sensor cartridges read sunlight. Bind **Sunlight Up** and **Sunlight Down** in [Hotkeys](Hotkeys) to set the level from 0 (dark) to 10, shown on screen as you change it. The level starts at 0 each time a game launches.

- **mGBA**: set the **Solar Sensor Level** core option to **Use Sensor**.
- **melonDS DS**: put a Boktai cartridge in Slot-2 and leave its host sensor option on.

Without a Sunlight hotkey bound, each core uses its own solar controls instead.

## Controller Order

Without any setup, each controller takes the lowest free player port the first time you press a button on it in a game. A handheld's built-in controls leave Player 1 open while an external controller is connected that has no port yet, so the external controller ends up as Player 1.

When a game starts with only one controller connected, that controller plays as Player 1 and becomes the only saved seat. When a saved controller isn't connected at launch, the connected ones move up in their saved order for that session; the saved order itself stays as it is.

To fix who plays as whom, open **Controller Order** from **Settings > Built-in Emulator > Controls**, or from the **Controls** tab of the in-game settings overlay. It opens full screen with four seats, all open:

- On each controller in player order, press **A** or hold **LB + RB** together. Each one claims the next open seat, and the seat shows that controller's picture and battery. A handheld's own controls show the handheld itself, with two screens on a dual-screen device.
- Press **A** on a controller that already has a seat when the order is right. That closes Controller Order.
- Press **B** on a seated controller, or tap its seat, to give the seat up.
- **Y** clears every seat. **B** on a controller without a seat closes Controller Order.

A connected controller that nobody seats stays out of the game.

Handhelds from AYN, Retroid and AYANEO count as built-in controls even in their Xbox controller mode.

Your first claim replaces the saved order. Seats are saved per controller as you claim them and apply to every game until you clear them. With [Virtual Controllers](Virtual-Controllers) on, the same seats apply in RetroArch and other supported emulators too.

### Prompt at launch

When a game starts with two or more controllers connected, built-in controls included, and they aren't the same controllers as the last time seats were chosen, Argosy pauses the game and opens Controller Order first. It also asks again at the first launch after Argosy restarts or the device sleeps. Press **A** on a seated controller when the seats are right. **B** on a controller without a seat cancels the launch. The prompt does not appear in netplay sessions.

### Docked play

With the handheld's own screen off and an external display connected, the external controller you launched the game with plays as Player 1 for that session, and the built-in controls move to the next free port. Your saved seats are not changed.

## Platform Restrictions

Not every feature is available on every system -- cheats are disabled on dynamic-memory platforms, rewind is disabled on heavy platforms, netplay is only supported for some cores. See the relevant feature pages above and [Platform Limitations](Platform-Limitations) for the cross-emulator view.
