# Steam Integration

Argosy shows your Steam library alongside your emulated games and launches Steam games through **GameNative**, **DroidDeck** or **GameHub**. Those apps install the games; Argosy does not download Steam games itself.

Steam support is experimental. It depends on a Steam launcher being installed on your device, and on whatever hardware and driver requirements each specific game has.

## Requirements

- **GameNative**, **DroidDeck** or **GameHub** installed on the device. Argosy detects them automatically.
- A **Steam account** with the games you want to play.
- Hardware capable of actually running the game. Argosy can't guarantee any Steam title will work. That's between the game, GameNative, and your device.

## Signing in

Go to **Settings > Steam**:

1. Argosy shows a QR code.
2. Open the Steam mobile app and scan it.
3. Approve the sign-in on your phone.

Your session token stays on the device. Argosy never sees your password.

If the session expires, whether from a password change, a two-factor reset, or just a long time away, the Steam section prompts you to scan a fresh QR.

## Your Steam library

Once signed in, Argosy pulls in your owned Steam games and displays them alongside the rest of your library. Covers, hero art, descriptions, and genres are fetched automatically. There's no scraper to configure.

The library auto-syncs after login and has a 24-hour cooldown on repeat syncs to avoid hammering Steam. You can force a full refresh from the Steam settings section at any time.

> If you remove a game from your Steam account, it stays in Argosy's library until you delete it manually. Argosy doesn't prune removed entitlements on its own.

## Installing a game

Install Steam games inside GameNative, DroidDeck or GameHub, using that app's own download and storage settings. Once the launcher has the game, [Frontend Sync](#frontend-sync-which-games-are-installed) tells Argosy it is installed and the detail page offers Play.

You can also mark a game installed by hand: **Mark as Installed** in the game's details menu lets you pick which installed launcher has it.

## Frontend Sync: which games are installed

GameNative can export a marker file for every game it has installed. Argosy reads those markers to decide which of your Steam games show as installed, so the list stays honest in both directions: install something in GameNative and it appears as installed here, remove it there and Argosy stops claiming you have it.

1. In GameNative, open its settings and configure **Export to Frontend**. Each store gets its own folder, and Steam is one of them.
2. In Argosy, go to **Settings > Steam > GameNative Library**, choose **Folders**, and point each store at the matching folder. Pointing several stores at one folder works too, since the markers are distinguishable.
3. Choose **Scan**. Argosy reports what it found per store.

Steam markers only ever change whether a game is marked installed. They never add or remove games from your library, because your Steam library comes from your Steam account. A marker for a game your account doesn't own is reported as "not in library" and otherwise ignored.

Argosy also rescans at startup, so the list keeps itself current without you visiting settings. Games already sitting in GameNative's install folder are still detected directly, as before.

If you pinned a game to a specific launcher yourself, a scan won't override that choice.

**DroidDeck** exports the same kind of marker for Steam games. Point Argosy at DroidDeck's export folder in the same settings screen and its installed games are picked up the same way. When GameNative and DroidDeck both report a game as installed, Argosy asks which one to launch it with.

## Launching a Steam game

Press A (or tap) on a Steam game's detail page. Argosy hands the launch off to the game's launcher. From that point the launcher owns everything: its settings, controller mapping and per-game configuration.

If no Steam launcher is installed, Argosy points you to the setup section first. If the launcher a game was pinned to has been uninstalled, Argosy falls back to another installed launcher instead of getting stuck.

## Other Steam launchers

GameNative is not the only app that can run your Steam games. Argosy also hands Steam games to **GameHub** and **DroidDeck** when they are installed. Argosy passes the game's Steam app ID, and the launcher takes it from there, the same way GameNative does.

GameNative and DroidDeck are listed in **Settings > Managed Installers**, so you can install them and keep them updated from their GitHub releases inside Argosy. **Include Prereleases** on an entry also offers its beta and nightly builds. **Add Repository** tracks another app from a GitHub repository link.

Each Steam game launches with **Auto** unless you choose otherwise. Auto uses the first installed launcher in this order: GameHub, then GameNative, then DroidDeck. To pin a game to one launcher, open the game's details menu and choose **Change Launcher**. A launcher you pin stays in place until you change it.

## Steam achievements

A Steam game's detail page lists its Steam achievements, each with the share of players who have it. They also show on Home, in recaps, and on the [lock screen](Customization#animated-lock-screen) while the game is running.

## Deleting

**Delete** on a Steam game's detail page clears it from the installed list. The game stays in your Steam library. Files a launcher installed stay where they are; uninstall the game in that launcher to free the space. Games Argosy downloaded itself in earlier versions have their files removed.

## Steam Cloud backups (experimental)

Steam Cloud keeps only the latest copy of a save. If that copy goes bad, Steam has nothing older to restore. Argosy backs up each new Steam Cloud state to your RomM server, so older copies stay available.

Backups need a RomM account and a Steam sign-in in Argosy. Argosy adds a Steam game to RomM the first time a scan finds it installed, and backs up only games that are on RomM.

Argosy checks Steam Cloud 15 seconds after you launch a game and again when the session ends. It keeps a backup only when Steam Cloud changed since the last one. Neither check delays the launch.

Open a game's details, then **Options > Steam Cloud Backups** to see the backups on this device, delete one, or choose **Back Up Now**. If a backup reaches this device but the RomM upload fails, it stays on the device and the list says so.

Argosy only reads Steam Cloud. It never uploads anything to Steam, and GameNative, DroidDeck and GameHub still manage the save files themselves.

## Windows games from RomM

GameNative can also run non-Steam Windows games stored on your RomM server (platform `windows` or `pc`).

1. Download the game from RomM in Argosy like any other title.
2. Open GameNative and add the downloaded folder as a **Custom Game**. This is a one-time step per game; GameNative records its launch id inside the game folder.
3. Launch from Argosy from then on. If you skip step 2, launching shows a prompt reminding you to add the game in GameNative first.

Saves live inside GameNative's Wine containers and are not covered by Save Sync.

## Store game imports (GOG, Epic, Amazon)

Games installed inside GameNative from other storefronts can appear in Argosy as their own library shelves. They use the same **GameNative Library > Folders** setup described above: GOG, Epic and Amazon each get their own folder.

Unlike Steam, these three have no separate library to sync against, so their markers *are* the library: a marker appears and the game is added, a marker disappears and the game is removed. Point them at the right folders and leave them there.

Argosy scans at every launch and keeps the shelves in sync as you install and uninstall in GameNative. GOG games get full metadata (cover, description, screenshots) from their store id; Epic and Amazon titles are matched by name against the Steam store for art, so store exclusives may show a plain name tile. Launching hands straight into GameNative.

## Known limitations

- **Not every Steam game works.** Compatibility is defined by the launcher and its Windows runtime. Games with intrusive anti-cheat, unusual drivers, or unsupported APIs can fail to launch, crash on load, or behave badly.
- **Steam rate limits apply.** If you hit one, Argosy shows a "try again in an hour" message and backs off automatically.
- **Session tokens can expire.** A QR re-scan fixes it.
- **Region and account restrictions apply.** Argosy only shows games your Steam account owns.
