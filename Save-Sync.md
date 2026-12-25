# Save Sync

Argosy syncs your game saves to your [RomM](RomM-Integration) server so you can stop on one device and continue on another. Sync runs automatically in the background; most users never have to think about it.

## What syncs

- **Battery saves** (SRAM, game-internal saves)
- **Quick save states** (from the quick-save hotkey)
- **Numbered save states** (from the in-game menu)
- **Platform-specific live saves** (Switch, 3DS, Vita, PSP, PS3, Wii, Wii U, PS2, Xbox 360, GameCube, Dreamcast, each with format-specific handling)

Numbered save states upload with their **thumbnail**, so RomM shows it beside the state.

## Which emulators sync

Sync quality depends on the emulator:

- **Built-in emulator**: full sync support.
- **RetroArch**: full sync support; Argosy reads save paths from `retroarch.cfg` automatically. The exception is 14 newer cores whose save locations Argosy has not verified yet: MesenCE, SkyEmu, NooDS, Panda3DS, Citra 2018, Emir, Geolith, LRPS2, Play!, ARMSX2, RPCS3, Vita3K, Cemu and Xenia Edge. Their saves stay on the device. A crossed-out cloud marks them in the game's core picker and on the **Core** row in **Settings > Platforms > [Platform]**.
- **DuckStation**: syncs its per-game memory cards on AYN, Retroid and Ayaneo devices, which give Argosy the access DuckStation's private cards need.
- **hakuX** syncs Original Xbox saves on the same devices; see [Original Xbox saves](#original-xbox-saves).
- **Eden** stable and nightly each keep their own save folder. Sync reads and writes the folder of the build you launch the game with.
- **Lemon** syncs Switch saves the same way Eden does.
- **Ryujinx, Kenji-NX, Skyline and Strato** sync from the save folders each of them actually writes to.
- **PPSSPP** (standalone and Gold) syncs from the memory stick it is actually running from. Argosy recognises that stick by the settings file PPSSPP keeps on it, so an old `PSP` folder left elsewhere on the device is ignored, and if PPSSPP's storage moves to another of its usual locations Argosy follows it. A **Save Path** you set yourself in Argosy takes priority.
- **ARMSX1** syncs PlayStation saves from its two shared PSX Lab memory cards, one game at a time; see [Shared memory cards](#shared-memory-cards).
- **ARMSX3** syncs PS3 saves from its save data folder.
- **ScummVM** games on the built-in emulator and RetroArch sync every save slot of a game together, as one save.
- **SUPER ZSNES** syncs SNES saves once the game's folder has been picked inside the emulator; see [Playing Games](Playing-Games#in-game-external-emulators).
- **Azahar** syncs saves for `.bcci`, `.bcxi` and `.bcia` games too.
- **WatermelonU** syncs Wii U saves the same way Cemu does.
- **Pizza Boy SC Basic** syncs Genesis saves. Its Master System and Game Gear saves stay on the device, and so do all saves from Pizza Boy SC Pro.
- **Peanuts Native** syncs from a **Saves** folder you picked, and for games kept only as a `.nup`.
- **Other external emulators**: sync works only if the emulator stores saves in a path Argosy can access. Some emulators store saves in private directories (especially on Android 11+); Argosy will show "Save folder access blocked" for those, and you'll need to configure a save path the emulator can write to.
- **Games launched with Other app...** skip save sync, since Argosy does not know where that app keeps saves. Saving the app as a custom emulator lets its saves sync; see [Custom Emulators](Custom-Emulators).

### PS2 folder memory cards

When a PS2 emulator (AetherSX2, NetherSX2, ARMSX2, PCSX2) is using folder memory cards, Argosy needs to know which card to sync against. With one folder card present, it's auto-selected. With two or more, you'll be prompted to pick at first launch, and the selection is also editable in Settings.

A standard `.ps2` card file, such as the `Mcd001.ps2` most PS2 emulators create, holds every game's saves on one card. Argosy syncs those cards too, one game at a time; see [Shared memory cards](#shared-memory-cards) below.

**ARMSX2 note:** if you picked a custom system folder in ARMSX2's setup wizard, your memory cards live in `<that folder>/memcards` instead of the app's default directory. Point the emulator's **Save Path** in Argosy's settings at that `memcards` folder. Folder-type cards on a custom system folder require ARMSX2 Refresh 2.4.8 or newer. Folder cards on an SD card sync too. A memory card you set for one game in ARMSX2's per-game settings is the card Argosy syncs for that game.

### Shared memory cards

Some emulators keep every game's saves on one shared memory card, like the `Mcd001.ps2` and `Mcd002.ps2` cards the built-in PS2 core uses for all PS2 games, or the `card1.mcd` and `card2.mcd` cards ARMSX1 uses for all PlayStation games. Argosy syncs only the current game's saves from that card, and stores them on the server as a memory card that holds that one game. When a save comes back down, Argosy writes that game's saves into your shared card and leaves every other game on it as it was.

This works with every RomM version Argosy supports.

### Core companion files

Some cores keep more than one file per game: Game Boy, Game Boy Color and SNES clock data, Sega CD and Saturn backup RAM, PlayStation memory cards, DS saves and arcade NVRAM. Argosy syncs those with the save as one unit for the built-in emulator and RetroArch.

### Dreamcast VMU saves

Dreamcast sync works through the **built-in emulator**, which gives each game its own memory card.

### Wii and GameCube saves

Wii saves from the **built-in Dolphin core** sync as whole save folders, one per game, kept under the built-in saves folder at `User/Wii/title/00010000/<title id>`. Standalone Dolphin uses the same layout, so a Wii save carries over when you move a game between the built-in core and standalone Dolphin, in either direction. Wii saves from RetroArch's Dolphin core sync too.

GameCube saves are placed in Dolphin's USA, EUR or JAP memory card folder by the game's region. Korean games use the JAP folder, as Dolphin does.

### Original Xbox saves

hakuX 1.2 and newer keep each game's saves as a folder in the app's private storage. hakuX has no setting to move them, so Argosy can only reach them through a device's root access method. Original Xbox saves sync on AYN and Retroid handhelds and on Ayaneo devices that offer root access; on other devices they stay on the device. Xbox 360 is unaffected and syncs normally.

Saves made in hakuX 1.2 carry over between devices as they are, unless you imported your own console's EEPROM into hakuX.

## Ownership across accounts

If [multiple RomM accounts](Accounts) are paired on this device, the bytes at a save or save-state path carry no account information by themselves, since the path comes from the ROM and is the same no matter who is playing it. Argosy stamps who last wrote a save internally and will not let a different account silently adopt it: switching accounts archives the outgoing account's saves and states off disk before placing the incoming account's own copies back, so progress is never mixed even though both accounts use the same on-disk path.

Save Sync itself and its settings (below) are shared across every account on the device; it is the saves and their sync bookkeeping that are kept apart. See [Accounts](Accounts) for the full breakdown of what is shared and what is not, and what switching does when it is interrupted mid-run.

## Secure Saves

**Secure Saves** sits next to Save Sync in **Settings > Saves** and is **on by default**. It controls how Argosy handles the saves it syncs:

- **On (default)**: Argosy manages and enforces save files through its own save cache. This is the right mode when Argosy is your primary launcher.
- **Off**: Argosy stops enforcing its cache and instead detects and syncs save files **in place**, wherever they are written. Turn it off if you want to use Argosy purely as a downloader and save manager while you launch and play from a different frontend.

Either way, Argosy backs up the save on disk before it writes over it, and cancels the write if the backup fails.

Save states work a little differently. If you made a newer state by opening the emulator yourself, Argosy keeps it and uses it, with Secure Saves on or off.

## Moving a game to another emulator

When you change the emulator or core a game launches with, its save follows it. Before the game starts, Argosy converts your active save into the format the new emulator uses and puts it where that emulator looks for it. A PS2 game moving from NetherSX2 to the built-in core keeps its progress this way, and so does a Wii game moving between the built-in Dolphin core and standalone Dolphin.

If the new emulator already has a save for the game:

- When it is the same save, nothing changes.
- With **Secure Saves** on, Argosy backs up the save it finds and puts your active version in its place.
- With **Secure Saves** off, a save that changed outside Argosy wins. Argosy makes it your new active version and keeps the previous one in the save history. A save that did not change outside Argosy is backed up and replaced, as with Secure Saves on.

A save made in RetroAchievements hardcore mode is not moved this way; the [hardcore conflict](#retroachievements-hardcore-conflict) prompt decides what happens to it.

If Argosy can't move the save, it tells you with a notice titled "Couldn't move the save for [game]" and the reason, for example "Argosy can't convert saves between these two emulators" or "The memory card is full". The game then starts with whatever save the new emulator already has. Argosy shows the notice once for each save, not on every launch.

## When sync runs

- **On game exit** -- the current save is uploaded to RomM. A save that has not changed, or whose only change is the game's clock data, is not uploaded again.
- **On game launch**: Argosy first compares the save on disk with your active version. With Secure Saves on, a save changed outside Argosy is backed up and your active version is put back; with it off, the save on disk becomes your new version. Then Argosy asks RomM for a newer save and pulls it if found.
- **Background worker**: runs every 6 hours (with a 1-hour flex window) to catch any queued work.
- **Manual**: the **Save Sync** screen (in the menu, or **Settings > Saves > Manage Save Sync**) lists your games' saves with a button to sync now.
- **On ROM download**: if you download a game from RomM that already has a save, it's fetched alongside the ROM.
- **Switching emulators** moves your active save to the new emulator before the game starts. See [Moving a game to another emulator](#moving-a-game-to-another-emulator).
- **Manual save selection is respected**: if you restore an older save from the save manager, pre-launch sync won't replace it with a newer server version. The pin clears when your next play session uploads a save, or when you make a different manual selection.

If you're offline, changes queue locally and upload when the connection returns.

A few things worth knowing:

- An empty save file counts as no save, so it never replaces a real one.
- Argosy waits for the emulator to finish writing before it collects a save at session end, and saves made while you play upload after the session ends.
- The end of a session never writes the server's save over yours.
- A save the server refuses as too large waits until it changes, with one notice.
- Save states sync for games that have no save of their own.
- A save is matched to its game by the ROM's name, never to a game with a similar title.

## Save slots

This section and the next are for RomM servers older than 5.5. Newer servers use [snapshots](#snapshot-save-sync).

A game can carry more than one save. Open **Manage Cached Saves** from the game's **Options** menu. **New Slot** names a new slot, and the slot list lets you move between them.

A slot you create is kept from the moment you make it, before anything has been written into it, so the name stays in the list and your next save lands in it. Empty slots are local to the device -- there is nothing to sync until something is saved.

## Archival saves

Saves uploaded from older clients (before slot-based syncing) appear in the save manager under **Archived** rather than as your active autosave. You can preview each one, restore it, and use **Copy to Slot** to put it in a slot. At that point it becomes part of normal cross-device sync.

To free space, delete an older version from a slot's history, or every archived save at once from the **Archived** slot. This removes the copies on this device only. When a copy was never uploaded, the dialog says this device holds the only one.

## Snapshot save sync

Snapshot save sync needs RomM 5.5 or newer. Argosy turns it on by itself once your server supports it; there is no setting to change.

With it on, each save Argosy syncs becomes a snapshot: the save together with its save states, kept on the server in order. The save manager then shows **channels** in place of save slots. A channel is a named line of saves for one game, and **New channel** starts another, for example a second playthrough.

Open **Manage Cached Saves** from the game's **Options** menu. Your channels are under **Mine**, with **Backups** and **Community** below them. The panel beside the list shows the highlighted save and its states:

- **Apply save** makes that save the one you play from on this device. The save in use reads **Active save** instead.
- **A** on a channel opens its older saves.
- **X**, or holding **A**, opens **Options**. There you can copy a save to another channel, start a new channel from it, or pin it so it is never cleaned up. **Use this channel**, **Rename**, **Share** and **Delete** act on the whole channel.
- **Y** opens the **Timeline**, which lays every channel out side by side so you can walk back through older saves.

### Saves for each version

When a game has more than one [version](Variants), each version keeps its own saves and states. With several versions on the device, a **Version** row at the top of the save manager picks whose saves you see, and Play starts the version you picked.

- Two versions can use the same save spot in an emulator. Argosy keeps the first version's save before it starts the other. A version with no save of its own starts from the one on the device.
- A version whose file is not on RomM keeps its saves on this device only.
- On servers older than RomM 5.5, only the main version's saves sync.

When the save on this device and the server's save have both changed since they last matched, Argosy asks before the game starts:

- **Keep Mine**: this device's save becomes the latest on the server.
- **Use Server Save**: replace this device's save with the server's latest. Argosy backs up the save on the device first.
- **Keep Both**: move this device's save to a new channel.
- **Revert**: go back to the save this device last synced. Argosy backs up the save on the device first.

## Conflict resolution

When the server supports it (RomM 4.9 and newer), Argosy uses the server's per-device sync state to decide whether your local save is the latest version, the server's is, or there's a real conflict. The launcher only prompts you when the two clearly disagree. Older RomM servers skip the pre-launch check; background sync reconciles after each session instead.

When a conflict prompt does appear, you pick the winning save directly from the list of candidates rather than a blind keep/overwrite choice.

The **Save Sync** screen lists your games with their sync state, and saves not yet sent read **Not uploaded yet**. Your devices sit under the title, and **Scan RomM** looks for saves this device has not seen. Conflicts stay in their own group at the top until you resolve them.

Press A on a game to open its save detail: beside the list on a wide screen, or as a panel on a 4:3 one. It shows one playthrough's save history at a time as a timeline, with a mark for each save's sync state. A game with more than one playthrough has a **Playthrough** choice to switch between them. A again opens the game.

### RetroAchievements hardcore conflict

If the server's save no longer meets the requirements for hardcore mode, for example because it was changed outside Argosy, Argosy stops and asks what to do:

- **Keep Hardcore** -- upload your local save to the server. You keep earning hardcore achievements.
- **Downgrade to Casual** -- use the server save. You keep its progress, but lose hardcore status.
- **Skip Sync** -- launch without syncing.

Hardcore mode requires save integrity, so the app cannot silently merge across modes.

Pre-launch prompts appear in the launch overlay, and each one has a **Cancel launch** option. **B** cancels the launch rather than picking an answer. On a dual-screen device the prompt shows on the screen you're controlling; the other screen keeps showing the game.

### Save couldn't be restored

If Argosy can't put the synced save in place before a launch, it asks instead of overwriting the server with whatever is on the device. Choose **Use Synced Save** to try again with the server's save, or **Launch Without Syncing** to play on what's local. A save the server has already flagged as a conflict also asks before it downloads.

## Path overrides

Save and state paths default to sensible locations per emulator, but you can override them per platform.

Go to **Settings > Platforms > [Platform] > Storage & Sync**:

- **Save Path**: where battery saves live. Tap to browse for a folder. The reset button reverts to the default.
- **State Path**: where save states live. Same behavior.

An overridden path shows a "(custom)" suffix. For RetroArch platforms these fields are read-only information pulled from `retroarch.cfg`.

A single game can also override its save path via **Per-Game Settings > Save Path** in the game's **Options** menu (file-based emulators only). The per-game path takes precedence over the platform override, and sync reads and writes that game's saves there. It is tied to the game's current emulator; changing the game's emulator resets it.

## Sync status

Each game's detail page shows its sync status (synced, pending, failed, not configured). If a sync fails you'll see a toast with the error; the next background run retries automatically.

## Offline use

Once a game is downloaded, you can play without a RomM connection. Local saves queue and upload the next time you're online. You can also mirror a full library offline by pre-downloading games through the [Collections](Collections) batch download.
