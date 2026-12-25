# Storage and Paths

Argosy can download gigabytes of games, saves, and emulator data. This page covers where that data lives and how to reorganize it.

## Global ROM path

**Settings > Storage > Global ROM Path** is the default folder where downloaded ROMs land. It shows the current folder in a friendly format (for example, "Internal" for `/storage/emulated/0`) and the free space remaining on that volume. Tap to change the folder.

Changing the global path applies to new downloads and to platforms that don't have their own override.

Single-file games download as a flat file in the platform folder. A game with several files gets its own folder that keeps the layout it has on the RomM server. **Name Folders After the ROM** in **Settings > Storage** names that folder after the game's main ROM file, extension included, so other frontends recognise it; it applies to new downloads. See [Updates and DLC](Updates-and-DLC).

A game's folder name follows the same rule Peanuts Native uses for its build folders. Argosy drops the characters `\ / : * ? " < > |` and control characters, turns runs of spaces into one space, and cuts the name at 80 characters. Older releases swapped those characters for `_` instead. When Argosy starts, it renames the folders of games it downloaded from RomM under the old rule. If a Peanuts Native build folder already has the new name, Argosy moves the game's files into it. A game that is running at the time keeps its folder until a later start.

**Use Server Folder Names** in **Settings > Storage** names each platform folder the way your RomM server does, so the device's library matches the server's layout. Turning it on or off offers to move downloaded games into the new folders; Argosy renames them in place rather than copying.

A ROM download goes into a work folder Argosy keeps on the same storage as the game's destination, and moves into the ROM folder once it has finished. **Unpack on Internal Storage** in **Settings > Storage** decides where a compressed game is unpacked. On, Argosy unpacks it in the work folder and moves the finished game into the ROM folder. Off, the archive moves into the ROM folder and is unpacked there. When that storage is short on space for unpacking, Argosy unpacks in the ROM folder whatever the setting.

Every custom folder -- the ROM paths, image cache, music location and BIOS folder -- has a reset button that returns it to Argosy's default.

## Per-platform ROM path

Any platform can override the global ROM path. Go to **Settings > Platforms > [Platform] > Storage & Sync > ROM Path**. Tap to pick a folder; tap the reset button to remove the override and fall back to the global path.

Argosy resolves ROMs by checking the override first, then the global path. This means you can keep large platforms (PS1, PS2, Dreamcast) on external storage while leaving small ones (NES, SNES) on internal.

An overridden path displays a "(custom)" suffix.

## Save and state paths

The same Storage & Sync page exposes:

- **Save Path**: where battery saves live.
- **State Path**: where save states live.

Both have the same override pattern (browse, reset). For RetroArch platforms these are read-only values pulled from `retroarch.cfg`. See [Save Sync](Save-Sync) for how Argosy uses these paths.

## Emulator save folders with Magisk or Shizuku

When Argosy finds Magisk or a running Shizuku on the device, it asks to use it to reach emulator save folders. Shizuku covers save folders only; keeping games running in the background needs root.

## Per-game save path

A single game can override the platform's save path: open the game's **Options** menu and pick **Per-Game Settings > Save Path** (file-based emulators only). The per-game path wins over the platform override and the emulator default, and can be reset to inherit again. It is tied to the game's current emulator, so changing the game's emulator resets it.

For a game on the built-in emulator, the row shows the folder the launch saves into: the game's own path if you set one, otherwise beside the ROM when that option is on, otherwise the platform or global save folder.

## BIOS directory

**Settings > BIOS Files > BIOS Directory** controls where downloaded BIOS files live. Details are on the [BIOS](BIOS) page.

## Music directory

Downloaded soundtracks are tracks fetched from the music browser and soundtrack files included in multi-file ROM downloads. They are stored in the device's public Music folder as `Music/RomM/<Platform>/<Game>/NN - Title.ext`, where other music apps can see them.

Deleting a game's download keeps every save and save state that exists only on this device. Versions RomM already holds are removed from the cache and come back when you download the game again.

Deleting a game never removes its music by default. To delete downloaded soundtracks, either deselect them in the game's file picker, delete the Soundtrack category from **Storage > Games**, or choose "Delete game and soundtrack" when removing the whole game.

## Media directory

Downloaded films and shows are kept in Argosy's own app storage by default. **Settings > Jellyfin > Media Location** points them somewhere else -- an SD card is the usual reason. Media is stored apart from your games and does not follow the ROM path.

Downloaded media counts toward the Storage hub the same way games do, so you can see what it is using and clear it from there. See [Media](Media).

## Scan for files

**Settings > Platforms > [Platform] > Scan for Files** walks the platform's ROM folder and reconciles the library: it picks up ROMs you added manually, and flags ROMs that have been deleted from disk. Useful after moving files around. Changing a platform's ROM path rescans it for you, so you don't have to run this afterwards.

Argosy matches existing files against each synced game's RomM-reported filename, so an already-built RomM library (flat folders with `Game (USA).rvz`-style names, ES-DE-style layouts, etc.) is recognized without re-downloading. Games that live in a folder rather than a single file, such as Wii U, PS3, and similar, are matched by folder name the same way. This also works when a platform's ROM path points at a custom folder outside Argosy's default tree.

## Scan for games (Android)

The Android platform is always present, whether or not your RomM server has an Android platform of its own. **Settings > Platforms > Android > Scan for Games** looks through your installed apps for anything that declares itself a game and adds it to your library, pulling its name and artwork from its Play Store listing.

Running it again also fills in anything missing from apps it added earlier, so a game that came in without a cover or description picks them up on a later scan. Apps you added by hand from the app drawer are left alone, and so are Android games that came from RomM.

## Weekly integrity check

**Settings > Storage > Games > Weekly ROM Integrity Check** (on by default) runs the same reconcile on app startup, at most once per week. It's background work, so you can keep using the app while it runs. The goal is to catch "my game is showing up as downloaded but the file is gone" cases without the user having to trigger a scan manually.

## The Storage hub

**Settings > Storage** is a management hub built around a live usage breakdown.

- **Usage meters** at the top show each volume (internal, SD card) filled by category:
  Games, Steam & PC, Apps, Caches & System, Music, and "Other apps & files". A
  legend lists each size. Figures come from a cached snapshot and appear instantly; the
  **Recompute** row re-checks them (hold to force a full re-scan of large PC-game folders).
- **Games** drills into a per-platform, then per-game breakdown. Each game splits its
  downloaded content into Base game, Updates, DLC, Hacks, and Soundtrack, with sizes.
  Highlight a category and delete just that; updates, DLC, and soundtracks re-download
  from your library. Deleting the Base game removes the whole game, with the option
  to keep or also remove its soundtrack. Each game also shows which drive it is on and
  whether RomM has it. The platform list sorts by **Platform Order** or **Largest First**,
  and a platform's game list by **Largest First**, **A to Z** or **Least Recently Played**.
- **Local-only** lists games on this device that RomM does not have. LT and RT switch
  between **All**, **Internal**, **SD card** and **Unknown** to filter by drive.
- **Caches & System** lists every cache (cover art, save/state, screenshots, extracted
  ROMs, shaders, BIOS, cores) with a clear action for each. Clearing the
  save cache is blocked while you have saves waiting to upload.

Each platform's detail page also shows a downloaded count, and the global ROM path display
shows free space on the volume.

## Hard Reset

**Settings > Storage > Danger Zone > Hard Reset** wipes all downloaded games, the library
database, and every cache, while keeping your settings and sign-ins. It requires a
5-second hold to confirm and is blocked while saves are pending upload. Use it to start
fresh without redoing setup. The separate **Reset Library** clears the database and image
cache but leaves your downloaded ROM files on disk.

## External SD card and USB OTG

Argosy can target external SD cards and USB OTG drives as ROM or save paths, with two caveats:

- **Android's scoped storage** limits direct file access on Android 11+. Argosy uses content URIs where possible. If an emulator can't read a scoped-storage path, consider keeping its ROMs on internal storage or in a shared-storage location the emulator can access.
- **"Waiting for Storage"** during downloads means the destination volume is low on free space. Argosy reserves a 50 MB buffer to avoid filling storage completely. Free up space and press Resume.
