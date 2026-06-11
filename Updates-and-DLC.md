# Updates and DLC

Argosy can download game updates and DLC from your RomM server and place them next to the base game so your emulator picks them up. There is no separate "install" step inside Argosy -- once a file is downloaded into the game's folder, it is in the right place.

## Downloading

From a game's detail screen, open **Updates & DLC** in the options menu. Any files RomM has tagged as an update or DLC for that game appear in the list.

- **Download** the focused file, or **Download All** to grab every available file.
- Files are written into the game's own folder. Already-downloaded files are marked as such.

## Where files go

- **Most platforms:** updates and DLC are placed in `update/` and `dlc/` subfolders alongside the game.
- **Nintendo Switch (Eden):** files are placed in an `extcontent/` subfolder. Eden auto-discovers external content from the game's folder via its **external content from game directories** setting (on by default), so nothing else is required.

Restart your emulator after adding content so it rescans the folder.

## Eden updates and DLC

> [!IMPORTANT]
> Eden currently does **not** apply external updates/DLC to games launched from a frontend like Argosy (launched via intent). It only applies them when the game is launched from inside Eden's own library. This is an upstream Eden bug, tracked at [eden-emulator/Issue-Reports#367](https://github.com/eden-emulator/Issue-Reports/issues/367).

Until that is fixed, to use updates/DLC with Eden you can either:

- Let Argosy download the files (they land in the correct folder), then **launch the game from inside Eden** rather than from Argosy, or
- Install the update/DLC to NAND from within Eden (**File > Install Files to NAND**).

Argosy will continue to download files into the right place either way, so once the Eden fix ships, frontend launches will pick them up automatically with no change on your side.
