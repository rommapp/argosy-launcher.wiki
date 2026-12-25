# RomM-less Mode

Argosy can run without a RomM server and play the games already stored on your device. It scans your game folder, identifies each game, and fills in details and box art from free online sources. This mode is experimental.

## Setting up

In the [first-launch wizard](First-Launch), **Where are your games?** offers **Sign in to RomM** and **Use games on this device**. Choose **Use games on this device**. The wizard then asks for:

1. **Permissions**, the same as a RomM setup.
2. **Metadata providers** (optional). See [Metadata providers](#metadata-providers) below.
3. **Game folder**, where your games are stored. Argosy starts scanning it in the background as soon as you confirm it.
4. **Button shortcuts** (optional).

The screen, controller and customization pages follow as usual. There is no sign-in, save sync or platform page. The final page shows the lookup's progress beside **Metadata**.

## Metadata providers

**Settings > Metadata Providers** holds the services that identify games and supply their details and art. The same page appears in the wizard.

| Provider | What it does |
|----------|--------------|
| Hasheous | Identifies games by their file hash. No account needed. On by default |
| libretro-thumbnails | Box art found by game name, used when IGDB has no cover. No account needed. On by default |
| IGDB | Adds descriptions, genres, release years and screenshots. Needs a **Client ID** and **Client Secret** from your own Twitch developer application (register one at dev.twitch.tv). **Status** checks them |
| RetroAchievements | A **Web API Key** finds games and art by their RetroAchievements hash |

Your IGDB credentials stay on this device.

The **Library** group on the same page has:

- **Refresh Metadata** looks up games on this device that have no match yet.
- **Scan for Games** looks through your game folder for files that aren't in your library yet. It asks how far to go. **Find New Games** only adds new files. **Find New Games and Update Matched Games** also looks up every game on this device again and replaces its details; games you matched by hand stay as they are.
- **Missing ROMs** appears when games have lost their file. See [Missing ROMs](#missing-roms).

A scan also imports BIOS files from your game folder. See [BIOS](BIOS#bios-files-on-this-device).

If a game on this device was matched to the wrong title, open its **Options** menu and choose **Match a Different Game** to search IGDB yourself. This needs IGDB credentials.

## Missing ROMs

When a scan finds that a game's file is gone, the game leaves Home and the Library and is listed under **Settings > Metadata Providers > Missing ROMs**. If the scan can't read the game folder at all, or finds none of your games' files, it marks nothing missing, since an unmounted SD card looks the same.

A file you moved to another folder inside the game folder is picked up again by the next scan, as long as its file name is unchanged. On the Missing ROMs page:

- **Find all on this device** searches the device's storage for every listed game's file.
- Selecting one game offers **Find on this device**, and **Delete from library**. When several files could be the game, Argosy asks which one it is.
- **Delete all** removes every listed game from your library.

Deleting from this page removes the game with its achievements, collection places and per-game settings. Save files on this device are kept.

## Deleting and hiding games

**Delete Game** in a game's options deletes the game's own files from the device and removes it from your library. Files that another game also uses are left in place. **Hide** keeps the file and only stops listing the game.

## Saves and achievements

Saves and save states stay on the device. Once a game has more save versions than the limit, Argosy keeps the newest one of each day for the older ones instead of deleting the oldest first.

Games matched to RetroAchievements show their achievement list in game details. See [RetroAchievements](RetroAchievements).

Without a server, **Library Sync** and **Save Sync** are hidden from the drawer.

## Using it beside RomM

A device signed in to RomM can also scan for local games. **Scan for Games** skips a file whose title matches a game from RomM, so no game appears twice. Each platform shows once in the Library with local and RomM games together, and both share that platform's emulator settings.

When a RomM library sync finds a game you already have locally, it links the two instead of adding a copy. A match needs the same platform and the same file hash, title ID or file name. The game keeps its play time, favorite, status and saves, and picks up RomM's title and metadata. A file that matches more than one local game is left unlinked.
