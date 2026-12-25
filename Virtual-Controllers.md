# Virtual Controllers

> **Experimental.** Virtual Controllers is new in v3.11.0. It works on AYN, Retroid and AYANEO handhelds, and on any device rooted with Magisk, running 64-bit Android. Report anything that misbehaves at [GitHub Issues](https://github.com/rommapp/argosy-launcher/issues).

Virtual Controllers lets you seat up to four controllers once in Argosy and play with them as players 1 to 4 in every supported emulator, with no controller setup inside each emulator. Argosy hands each real controller to games as one of four controllers named **Argosy P1** to **Argosy P4**, in the order you seated them and with your Argosy button mappings. If a seated controller disconnects during a game, the game pauses and the seat screen opens over it, so you can plug it back in or give the seat to someone else.

## Requirements

- An AYN, Retroid or AYANEO handheld, which Argosy can set up through the handheld's own system access, or any device rooted with Magisk.
- A 64-bit Android system.

On any other device the **Virtual Controllers** rows don't appear.

## Turning it on

Open **Settings > Controller**. The **Virtual Controllers** group is the last one on the page. Turn on **Virtual Controllers**.

Before anything changes, Argosy checks your installed emulators and shows what each one needs (see [Emulator support](#emulator-support)). Select **Turn On** to start, or **Cancel** to leave it off.

Before you confirm, know that:

- Argosy P1 to P4 always count as connected. Emulators that hide their on-screen touch controls while a controller is connected keep them hidden.
- Your button mappings reach emulators other than the built-in one only while Argosy's accessibility service is on. Turn it on from **Settings > Permissions**.
- You should turn Virtual Controllers off before you uninstall Argosy. Otherwise emulators stay set up for controllers that no longer exist.

The group has these rows:

| Row | What it does |
|-----|--------------|
| **Virtual Controllers** | Turns the feature on or off. |
| **Status** | Shows whether virtual controllers are running and which controller holds each seat, such as **P1 Xbox Wireless Controller**. Before anyone is seated it reads "No controller seated yet. Press a button to take a seat." It also warns when the accessibility service is off, or when Argosy has lost root access and can't put emulator settings back. |
| **Emulator Bindings** | Lists your installed emulators and how each one reaches Argosy P1 to P4. Select an emulator Argosy sets up to set it up again, or **Set Up Again Now** to redo all of them. |
| **Restore Emulator Controls** | Puts each emulator's own controller settings back. Appears only when there is something to put back and virtual controllers are off, suspended or have stopped working. |
| **Close Game and Turn Off** | Appears when you turn the switch off while a game is running. It ends the game, then puts every emulator's controller settings back. |

## Emulator support

| Emulator | What Argosy does |
|----------|------------------|
| Built-in emulator | Works with no setup. |
| RetroArch | Sets it up for you. Players 1 to 4 are reserved for Argosy P1 to P4, each gets its own controller profile, and RetroArch's **Android disconnect workaround** setting is turned on. RetroArch remaps and overrides that would change controller settings are set aside while Virtual Controllers is on, and put back when you turn it off. |
| PPSSPP, PPSSPP Gold, PPSSPP Legacy, Azahar, AzaharPlus, Borked3DS, PSX2, Vita3K | Nothing to set up. These read any controller as player 1. |
| ARMSX1, MAME4droid | These seat players in the order their controllers are first pressed. Press a button on Argosy P1 first, then Argosy P2. |
| Every other emulator | Argosy doesn't set these up yet. Map Argosy P1 through Argosy P4 to players 1 through 4 once in the emulator's own controller settings. |

**Emulator Bindings** shows the same thing per emulator: **Set up**, **Sets up at next launch**, **Works with no setup**, **Seats by first press**, **Map once in the emulator** or **Could not set up**, with the reason underneath. An emulator can't be set up while it is running a game.

## Seating controllers

Seats are shared with the built-in emulator's [Controller Order](Built-in-Emulation#controller-order): the order you set there is the order Argosy P1 to P4 follow everywhere. Controllers that already have a saved seat take it as soon as they connect. A controller without one takes the next open seat when you press a button on it.

The seat screen shows four seats. On each controller in player order:

- Press **LB + RB** together, or **A**, to take the next open seat. The seat shows that controller's picture and battery.
- Press **A** on a controller that already has a seat to finish.
- Press **B** on a seated controller to give up its seat.
- Press **Y** to clear every seat.

A connected controller that nobody seats stays out of the game.

Controllers with player lights show their seat number on them.

### When the seat screen appears

- **At launch in the built-in emulator.** When a game starts with two or more controllers connected, built-in controls included, and they aren't the same controllers as the last time seats were chosen, the game waits on the seat screen. It also asks again at the first launch after Argosy restarts or the device sleeps. **B** on a controller without a seat cancels the launch. With one controller connected, it plays as player 1 and nothing is asked.
- **From the quick panel.** While virtual controllers are running, the quick panel has a **Controllers** page listing **Player 1** to **Player 4** with the controller in each seat, or **No controller**. **Reassign controllers** opens the seat screen.
- **When a seated controller disconnects.** See below.

## When a controller disconnects

If a seated controller disconnects during a game, the game pauses and the seat screen opens over a blurred view of it. The missing controller's seat reads **Disconnected** and stays reserved for 10 seconds:

- Reconnect it within 10 seconds and it takes its seat back.
- After 10 seconds the seat opens, and any controller can take it.

**B** doesn't close this screen while none of the seated controllers is connected, so the game can't resume with nobody in control. Press **A** on a seated controller to carry on, or seat another controller and press **A** on it.

## Hotkeys and button mappings

Built-in emulator [Hotkeys](Hotkeys) keep working through the virtual controllers. With **Limit Hotkeys to Player 1** on, only the controller seated as P1 triggers them.

## Turning it off

Turn off **Virtual Controllers** in **Settings > Controller**. Argosy puts every emulator's own controller settings back and your controllers return to normal. Settings you changed in an emulator since Argosy set them are left as you made them.

If a game is running, the switch reads **Turns off when the game closes**, and Argosy restores the emulators once you exit the game. **Close Game and Turn Off** ends the game and does it straight away.

## If controllers stop responding

Hold **Select + Start + LB + RB** for 5 seconds. On a controller without a Select button, hold **Start + LB + RB + LT**. Argosy hands every controller straight back to Android and the **Status** row reads **Suspended**. Use **Restore Emulator Controls** to put emulator settings back, and restart Argosy or turn **Virtual Controllers** off and on again to start it again.

If virtual controllers stop several times in a row, **Restore Emulator Controls** reads "Virtual controllers stopped working. Put each emulator's own controller settings back."
