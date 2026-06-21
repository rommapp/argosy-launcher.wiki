# RomM Integration

RomM is the backbone of Argosy - it provides your game library, metadata, artwork, and cloud saves.

## What RomM Provides

- Game library and metadata
- Box art and screenshots
- Platform organization
- Save file synchronization
- Collections synced from RomM

## Connection

Configure your RomM server in Settings > Sync > RomM Connection, or during the [first-launch wizard](First-Launch). You'll need your server URL (e.g. `http://192.168.1.100:8080`). On RomM 5.0+ Argosy uses device-managed registration (approve the device by scanning a QR code); older servers use an 8-character pairing code from the RomM web UI.

## Library Sync

Argosy syncs your library metadata from RomM. Games appear in your Library but aren't downloaded until you choose to play them.

Resync manually from Settings if your RomM library changes.

## Downloading Games

Games download on-demand when you launch them, or batch-download from Collections. Monitor progress in the Downloads section.

## Offline Use

Once games are downloaded, they work without a RomM connection. Local changes (saves, ratings, favorites) queue and sync when reconnected.
