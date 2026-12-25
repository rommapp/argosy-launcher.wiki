# Variants

Many retro games exist in multiple versions: regional releases, revisions (rev 1, rev 2), translations, demos, prototypes, or multi-disc sets. Argosy shows each game once in your library and lets you choose which copy you play.

Variants are distinct from modern multi-file systems (DLC, mods via a store). This page is about older platforms where a game may just have multiple ROMs.

## Copies of one game on RomM

When your RomM server has the same game as separate roms, such as the USA, Europe and Japan releases, Argosy groups them into one Library entry. Two roms belong together when RomM matched them to the same game on the same platform. Translations, demos and prototypes join the group the same way.

- **Choosing a copy.** Downloading a grouped game opens a picker listing every copy with its region. The copy you pick becomes the game's **Active Variant** and downloads.
- **Switching later.** Hold **A** on the game in the Library, or open **Active Variant** from the game's options in Game Details. The Library entry, Game Details and the other screen all follow the change.
- **Saves stay apart.** Each copy keeps its own saves and states, on the device and on RomM. Switching the Active Variant never mixes one copy's save into another.
- **Which copy shows first.** Before you have chosen, Argosy shows the copy marked as the main version in RomM. Without one, it picks a full release over a translation or prototype, then the region highest in **Settings > RomM > Sync Settings > Region Priority**.

Your choice is kept on this device only. Another device signed in to the same RomM account keeps its own choice.

A romhack stays its own Library entry even when RomM matched it to the same game. Argosy treats a rom as a hack when it carries a "Hack" or "patched-" tag in RomM.

## Hack and mod folders

Files in a platform's `hack` and `mod` folders are patch files (IPS, BPS, xdelta and similar) meant to be applied to a game, not games you can launch. Argosy never launches them. Keep only the raw patch files in those folders. A patched game you want to play belongs in the platform's normal ROM folder, where it shows up as its own game.

## Versions inside one RomM rom

Variants also cover the versions that sit inside a single RomM rom: revisions, translations, and extra files RomM lists for it. The rest of this page is about those.

## How Argosy resolves a variant at launch

When you launch a game, Argosy picks a file using this order:

1. **Pinned variant**: if you've chosen a default variant for this game, use it.
2. **Last played variant**: otherwise, use whatever you played last.
3. **Primary file**: fall back to the rom's main file.

This means the common "just press A, play the thing I played yesterday" flow keeps working without prompting.

## When the picker shows up

The variant picker opens when:

- You launch from **Game Details** or **Library** and the game has more than one file available.
- You pick **Select Version** from the game's **Options** menu (Select).

It does **not** open from the **Home** screen launch-to-play shortcut. Home always uses the resolved variant (pinned → last played → primary) so you can keep launching fast.

## Picker UI

The picker shows every variant Argosy knows about for the game, labeled with region, version, and language where available. For each, it shows whether the file is currently downloaded.

- **Already downloaded**: tap to launch that variant.
- **Not downloaded**: tap to queue a download; the game launches automatically when finished.

You can also pin a variant as the default from this screen, which makes it the top choice in the resolution order above.

## Saves for each version

Each version keeps its own saves and states, so a translation never picks up the save of the original. The **Version** row in the save manager shows the saves of one version at a time. See [Save Sync](Save-Sync#saves-for-each-version) for what syncs to RomM.

## Local file scan

Argosy scans the platform's ROM folder live when opening the picker so user-added files show up without a library resync. This means you can drop a translation patch ROM or a bugfix revision into your ROM folder and it'll appear in the picker for the game it belongs to.

## Multi-disc games

Multi-disc games are handled separately from variants, and not by the same per-file save isolation described above. RomM organizes a multi-disc game one of two ways: as separate sibling roms each tagged "Disc 1", "Disc 2", and so on, or as a single rom whose folder holds every disc together. Argosy consolidates either shape into one library entry with a registered disc list as soon as your library syncs -- no extra step needed, and no picker at launch.

Launching starts on disc 1. On platforms that build a disc playlist (PS1, Saturn, Dreamcast, Amiga), the whole set of discs launches as one playlist, and you switch discs at any point from the in-game menu's **Swap Disc** option rather than relaunching. Because the game runs from that one playlist, all its discs share a single save file and set of save states -- swapping discs mid-session doesn't touch save data, the same as it wouldn't on original hardware.

A PS1 game stored as a single `.pbp` file that holds several discs also gets **Swap Disc** on the built-in cores, listing the discs inside the file.

You don't need every disc on the device. Download picks which discs to fetch, and **Files** in the game's menu adds or removes single discs later. The game launches with whatever discs are present, starting from the lowest, and the playlist only lists those, so swap to a disc you haven't downloaded by adding it in **Files** and relaunching. Saves stay the same whichever discs you keep: they follow the playlist name and the game's disc 1 title ID from RomM. Only a game with no discs at all asks you to download first.
