# RomM Integration

RomM is the backbone of Argosy - it provides your game library, metadata, artwork, and cloud saves.

## What RomM Provides

- Game library and metadata
- Box art and screenshots
- Platform organization
- Save file synchronization
- Collections synced from RomM

## Supported RomM versions

Argosy targets the latest three RomM releases. Older servers may still work, but expect compatibility issues the further back you are — features gate themselves on the server version, so an older RomM quietly gives you less rather than failing outright.

## Connection

Configure your RomM server in **Settings > RomM > Rom Manager**, or during the [first-launch wizard](First-Launch). You'll need your server URL (e.g. `http://192.168.1.100:8080`). On RomM 5.0+ Argosy uses device-managed registration (approve the device by scanning a QR code); older servers use an 8-character pairing code from the RomM web UI.

The connection rides out outages on its own. A failed attempt no longer drops you to disconnected; Argosy keeps retrying on a backoff for a few minutes and reconnects the moment the network returns (for example after wifi re-associates on wake). No re-login is needed after a server restart or a spotty connection.

Argosy can hold more than one RomM account on the same device, each with its own library view, saves, and achievements while sharing one connection to the server. See [Accounts](Accounts).

## Library Sync

Argosy syncs your library metadata from RomM. Games appear in your Library but aren't downloaded until you choose to play them. The library itself (games, box art, platform structure) is shared across every account on the device; only things like favorites, hidden games, and ratings differ per account.

Resync manually from **Settings > RomM > Sync Library** if your RomM library changes.

Argosy also syncs on its own once a week. That sync fetches only the games that changed on RomM, and a full sync runs when the last one is more than two weeks old. A manual sync is always a full sync.

A large platform you rarely change can be left out of full syncs with **Skip in Full Sync** on its page under **Settings > Platforms**. The weekly sync still picks up its new and changed games.

**Regional releases**: when your RomM library has the same game in several regions (RomM sibling roms), the Library shows it once and you choose which copy to play. Each copy keeps its own saves. See [Variants](Variants#copies-of-one-game-on-romm). **Settings > RomM > Sync Settings > Metadata Filters** can include or exclude regions from sync; these filters are per RomM account, while which platforms sync at all (Platform Filters) is shared by every account on the device.

**Remote installs**: on RomM 5.4 and later, you can send a game to this device from RomM's web UI and it downloads here. Turn it on with **Settings > Storage > Allow Remote Installs**.

**Platform handling**: local and RomM Android games merge into a single Android platform, and FBNeo and MAME arcade folders appear as separate platforms with their own cores and BIOS handling.

## Artwork and media

- **3D box art**: in the Library and on Home (with **Box Art** set to **3D Box**), Argosy shows RomM's own 3D box image, and the flat cover for games without one. In game details and as the **3D Box** art on the presentation screen, Argosy builds a box from the cover and the ScreenScraper spine scan (enable box2d_back and box2d_side in scan settings, then re-scan); game details render it as a rotating box. Without a spine scan these fall back to RomM's 3D box image, then the flat cover. A missing scan downloads again on its own. **Cache 3D Box Art** in **Settings > RomM > Sync Settings** controls whether those back and spine scans are downloaded.
- **Screenshot uploads**: screenshots taken during play upload to your RomM gallery automatically on RomM 5.0+. Disable in **Settings > RomM > Sync Settings** if unwanted.
- **Custom artwork**: the **Artwork** menu in a game's details sets the cover, background, logo and 3D box. Search **SteamGridDB** (when it is enabled on your RomM server) or choose an image file on the device; the 3D box has no SteamGridDB search. Your choice replaces the RomM art on this device only, and **Revert** brings the RomM art back.

## Music

On RomM 5.0+ servers, Argosy can browse the music your server hosts for each game. Open **Settings > Audio > Music > Browse Server Music** to browse tracks by game, stream previews, and download tracks into the background music playlist. The same browser backs the **RomM Music** option when assigning UI sounds, filtered there to short clips. On older servers these entries are hidden.

Downloaded tracks land in the device's public Music folder under `Music/RomM/<Platform>/<Game>/`, where other music apps can see them. See [Storage and Paths](Storage-and-Paths).

## Downloading Games

Games download on-demand when you launch them, or batch-download from Collections. Monitor progress in the Downloads section.

## Offline Use

Once games are downloaded, they work without a RomM connection. Local changes (saves, ratings, favorites) queue and sync when reconnected.
