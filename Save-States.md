# Save States

Save states capture the exact emulator state at a moment in time, separate from the in-game save system. You can return to that exact moment by loading the state.

This page covers save states for the [Built-in Emulator](Built-in-Emulation).

Not every core can produce one -- some cores can't serialize their state at all. Argosy checks this per game, and when a core can't, **Quick Save**, **Quick Load**, and **Manage States** don't appear in the in-game menu rather than failing when tapped.

## Quick saves

Use the quick-save and quick-load hotkeys (configurable -- see [Hotkeys](Hotkeys)), or **Quick Save** / **Quick Load** in the in-game menu. Quick save keeps a rolling history of your recent saves instead of a single slot -- each save adds one and the oldest drops off once it's full; quick load restores the newest. To reach an older one, open the history from the timeline icon next to **Quick Load** in the in-game menu. Loading a state from the menu lists asks you to confirm first, with a screenshot and timestamp.

## Numbered slots (in-game menu)

Open the in-game menu with the menu hotkey. **Save State** and **Load State** let you pick a numbered slot so you can keep multiple snapshots for a single game.

## Save state sync

If RomM save sync is enabled, quick-slot and numbered-slot states sync to the server alongside battery saves, so you can resume on another device. Sync happens on exit; if you're offline, states queue locally and upload when the connection returns. The newest quick save is also carried as the auto state, so your most recent moment travels with your saves rather than only the numbered slots.

States you made in RomM's web player load here too, when both sides use the same core. A state from another core shows "This state was saved by a different core and can't load here".

## Restores and auto-resume

Restoring a save from the save manager always wins: the next launch loads exactly what you restored, and any lingering auto-resume state that would override it is cleared. Auto-resume only applies when you haven't made an explicit choice.

A newer save from another device wins too. When a launch downloads a save that is newer than this device's auto-resume state, Argosy clears the older state, so the game boots on the downloaded save instead of resuming from before it. Turn off **Prefer Newer Server Save** (**Settings > Built-in Emulator > Saves**, or a platform's **Built-in Saves**) to keep resuming the local state.

## Deleting states

Deleting a state from the in-game menu removes it on the device, and if save sync is on, the deletion is remembered so the state doesn't reappear on the next sync. Deleting a state removes the server's copy too, not just the one on this device. Each numbered slot holds a single state; if more than one ever lands in the same slot, Argosy keeps the newest and clears the rest.

## Managing states from the second screen

On a multi-screen setup, the in-game dashboard on the other screen shows the game's recent states with their screenshots, and has a **Save State** button. Tap a state twice to load it. See [Multi-Screen](Dual-Screen#during-play).

## RetroAchievements interaction

Hardcore mode requires a clean run, so **Quick Save**, **Quick Load**, and **Manage States** are removed from the in-game menu entirely rather than just blocked when selected. On a multi-screen setup, the in-game dashboard's state actions are hidden the same way during a hardcore session. Casual mode has no restriction.

## Netplay interaction

During a netplay session, save states are disabled entirely for guests; hosts can save with the Quick Save hotkey but not load. See [Netplay](Netplay) for the full list of in-session restrictions.
