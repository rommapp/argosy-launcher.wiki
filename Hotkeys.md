# Hotkeys

Hotkeys are controller button combos that trigger emulator actions during gameplay. This page covers hotkeys for the [Built-in Emulator](Built-in-Emulation).

For buttons that work across Argosy and other apps, such as the Home and Back combos, see [Shortcuts in other apps](Customization#shortcuts-in-other-apps).

The built-in emulator has these actions:

| Action | Default binding |
|--------|-----------------|
| In-Game Menu | Start + Select |
| Reset Game | hold Start + Select for 1 second |
| Quick Save | unbound |
| Quick Load | unbound |
| Fast Forward | R2 |
| Rewind | L2 |
| Quick Suspend | unbound |
| Split, Undo Split, Skip Split, Start/Pause Timer, Reset Timer | unbound |
| Sunlight Up, Sunlight Down | unbound |
| Recenter Gyro Aim | unbound |
| Next Screen Layout | unbound |

Defaults are applied the first time you launch a game. Anything left unbound is inactive until you assign it.

## Configuring hotkeys

Open **Settings > Built-in Emulator > Controls > Hotkeys**. For each action you can:

- Rebind by pressing a new combo (**A**, then hold 1-3 buttons).
- Set a **Hold delay** (**X**) so the combo has to be held for 1, 2 or 3 seconds before it fires.
- Disable without clearing the combo.
- Clear the binding (**Y**).

You can also open this screen from the in-game menu so you can tweak bindings without leaving the game.

## Per-platform bindings

Hotkey bindings are **per platform**: each system keeps its own combos, so you can bind Fast Forward one way on Game Boy and another on PS2. When you open the hotkeys screen for a game, you are editing that platform's set.

Each console also uses its **own button set and labels**, matching the layout that console is known for. Argosy warns you when a hotkey combo is shadowed by a button that console already uses on that platform, so you don't bind over a control you need in-game.

## Limit hotkeys to Player 1

Under **Settings > Built-in Emulator > Controls** there is a **Limit Hotkeys to Player 1** toggle (on by default). When on, only the controller assigned to Player 1 can trigger hotkeys -- useful for local co-op so Player 2 doesn't accidentally save-state mid-match. Turn it off to allow any connected controller to fire hotkeys.

## Action reference

- **In-Game Menu** -- opens the quick menu (save/load, cheats, settings, exit).
- **Reset Game** -- restarts the game. Not available during netplay.
- **Fast Forward** -- speeds up emulation. Choose **hold** (default -- release to stop) or **toggle** (press once to start, again to stop) with the **Toggle Fast Forward** switch in **Settings > Built-in Emulator > Controls**. Silently ignored during netplay.
- **Rewind** -- hold to scrub backwards. Disabled during netplay and in RetroAchievements hardcore mode; see [Rewind](Rewind).
- **Quick Save / Quick Load** -- use the per-game quick-save history; quick load restores the newest. Blocked in hardcore mode; guests cannot save during netplay. See [Save States](Save-States).
- **Quick Suspend** -- auto-saves a state, flushes SRAM, and exits the game. Designed for "stop now and resume later" on the same device.
- **Sunlight Up / Sunlight Down** -- step the sunlight level that solar-sensor cartridges such as Boktai read, from 0 to 10. Unassigned by default; binding either one turns on sunlight for the cores that support it. See [Motion Controls](Built-in-Emulation#sunlight).
- **Split / Undo Split / Skip Split / Start/Pause Timer / Reset Timer** -- control the speedrun timer. See [Speedrun Mode](Speedrun).
- **Recenter Gyro Aim** -- recenters gyro aiming. See [Motion Controls](Built-in-Emulation#motion-controls).
- **Next Screen Layout** -- switches a DS game to the next arrangement of its two screens. See [DS screen layout](Built-in-Emulation#ds-screen-layout).

## Core hotkeys

Alongside the built-in actions, you can bind a hotkey to a core's own special controls for the platform you're playing - for example flipping the Nintendo DS screens. These show under a **Core Hotkeys** section in the hotkey menu for the current core, and are scoped to that core, so they only apply while you're playing it. A core hotkey either steps a core option through its values (**Cycle Core Option**) or presses one of the core's buttons (**Core Input**).
