# Save States

Save states capture the exact emulator state at a moment in time, separate from the in-game save system. You can return to that exact moment by loading the state.

This page covers save states for the [Built-in Emulator](Built-in-Emulation).

## Quick saves

Use the quick-save and quick-load hotkeys (configurable -- see [Hotkeys](Hotkeys)), or **Quick Save** / **Quick Load** in the in-game menu. Quick save keeps a rolling history of your recent saves instead of a single slot -- each save adds one and the oldest drops off once it's full; quick load restores the newest. To reach an older one, open the history from the timeline icon next to **Quick Load** in the in-game menu. Loading a state from the menu lists asks you to confirm first, with a screenshot and timestamp.

## Numbered slots (in-game menu)

Open the in-game menu with the menu hotkey. **Save State** and **Load State** let you pick a numbered slot so you can keep multiple snapshots for a single game.

## Save state sync

If RomM save sync is enabled, quick-slot and numbered-slot states sync to the server alongside battery saves, so you can resume on another device. Sync happens on exit; if you're offline, states queue locally and upload when the connection returns.

## Restores and auto-resume

Restoring a save from the save manager always wins: the next launch loads exactly what you restored, and any lingering auto-resume state that would override it is cleared. Auto-resume only applies when you haven't made an explicit choice.

## Deleting states

Deleting a state from the in-game menu removes it on the device, and if save sync is on, the deletion is remembered so the state doesn't reappear on the next sync. Each numbered slot holds a single state; if more than one ever lands in the same slot, Argosy keeps the newest and clears the rest.

## RetroAchievements interaction

Loading a save state in **hardcore mode** is blocked -- hardcore requires a clean run. Casual mode has no restriction.

## Netplay interaction

During a netplay session, save states are disabled entirely for guests; hosts can save but not load. See [Netplay](Netplay) for the full list of in-session restrictions.
