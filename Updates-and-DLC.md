# Updates and DLC

Argosy can download game updates and DLC from your RomM server and place them next to the base game so your emulator picks them up. There is no separate "install" step inside Argosy -- once a file is downloaded into the game's folder, it is in the right place.

## Picking files at download time

When you download a game that has more than one file on the server -- updates, DLC, patches, manuals, and so on -- Argosy opens a file picker so you can cherry-pick exactly what to grab. Files are grouped by category with a live count and size summary, and the selection is pre-checked from your download defaults (below). Single-file games skip the prompt and download immediately.

## Managing files later

For a downloaded game, open **Files** in the game's **Options** menu (Select). The same picker opens in manage mode: files already on disk are checked, the base game is locked, and you adjust from there.

- **Check** a missing file to queue its download.
- **Uncheck** a downloaded file to delete it from disk.

The footer summarizes pending additions and removals before you apply.

Files inside folders show as a tree. Each folder row counts the files it holds, and Left/Right fold it away or open it. Ticking a folder selects or clears every file inside it, subfolders included.

## Download defaults

**Settings > RomM > Sync Settings > Download Defaults** has an include toggle per file category (updates, DLC, patches, translations, mods, manuals, soundtracks, cheats, and more). These control what gets pre-selected in the picker and what silent downloads (launching an un-downloaded game from Home, batch downloads) include.

Each platform can override any category: **Settings > Platforms > [Platform] > Download Defaults**. Overrides are tri-state -- inherit the global value, always include, or always exclude.

## Where files go

- Extra files are written inside the game's own folder, mirroring their folder layout on the RomM server. A single-file game stays as a flat file; the per-game folder is created the first time the game gains an extra file.
- **Nintendo Switch (Eden):** updates and DLC are placed in an `extcontent/` subfolder. Eden auto-discovers external content from the game's folder via its **external content from game directories** setting (on by default), so nothing else is required.

Restart your emulator after adding content so it rescans the folder.

## Convert NSZ and XCZ (Switch)

**Settings > Platforms > Nintendo Switch > Convert NSZ and XCZ** unpacks compressed `.nsz` and `.xcz` downloads to `.nsp` and `.xci`, along with any updates and DLC beside the game. It is on by default. Turn it off to keep the downloads compressed, if your emulator reads them as they are.

## Combine Content (Switch)

**Settings > Platforms > Nintendo Switch > Combine Content** switches the Switch folder to a flat layout: every game sits directly in the platform folder, and all updates and DLC pool into a single shared `extcontent/` beside them. Manuals, cheats and other extras stay in the game's own folder, and soundtracks still go to your Music folder.

It is off by default and appears only when Eden is the platform's emulator. Files are not moved when you flip it -- games are converted as you launch them, and new downloads follow the layout straight away.

Because Eden reads the whole shared folder at once, this pairs well with the intent-launch limitation below: everything is visible in Eden's own content manager, so you can pick what is active there.

Turning it off asks whether to move games with updates or DLC back into their own folders. Decline and they stay flat -- nothing is lost either way.

## Download queue

The Downloads section groups all transfers for one game into a single record with aggregate progress, plus a per-file breakdown underneath. Pause, resume, and cancel act on the whole group.

## Eden updates and DLC

> [!IMPORTANT]
> Eden currently does **not** apply external updates/DLC to games launched from a frontend like Argosy (launched via intent). It only applies them when the game is launched from inside Eden's own library. This is an upstream Eden bug, tracked at [eden-emulator/Issue-Reports#367](https://github.com/eden-emulator/Issue-Reports/issues/367).

Until that is fixed, to use updates/DLC with Eden you can either:

- Let Argosy download the files (they land in the correct folder), then **launch the game from inside Eden** rather than from Argosy, or
- Install the update/DLC to NAND from within Eden (**File > Install Files to NAND**).

Argosy will continue to download files into the right place either way, so once the Eden fix ships, frontend launches will pick them up automatically with no change on your side.

## Removing updates and DLC

To free space without deleting a whole game, open **Settings > Storage > Games**, pick the platform and game, highlight the Updates, DLC, or Soundtrack category, and delete just that. Add-on content re-downloads from your library whenever you want it back. See [Storage and Paths](Storage-and-Paths#the-storage-hub).
