# Installation

## Prerequisites

To use Argosy with RomM, you need:
- A running [RomM server](https://github.com/rommapp/romm) with your game library configured
- Your RomM server URL, and a RomM account signed in on another device to approve Argosy (or a pairing code from the RomM web UI)

> No RomM server? Argosy can use the games already on your device instead. See [RomM-less Mode](RomM-less-Mode).

## Download

Download the latest stable release:

**[Latest Release](https://github.com/rommapp/argosy-launcher/releases/latest)**

> Avoid beta releases unless you're comfortable troubleshooting experimental features.

### Which APK?

Each release ships three APKs:

- `argosy-vX.Y.Z-arm64.apk`: 64-bit ARM devices (most modern phones and handhelds)
- `argosy-vX.Y.Z-arm32.apk`: 32-bit ARM devices (older handhelds, some budget tablets)
- `argosy-vX.Y.Z.apk`: universal fallback that runs on either architecture

If you're not sure, the universal APK works everywhere at the cost of a larger file. Once installed, the in-app self-updater will pick the matching ABI APK automatically on subsequent updates.

## Updates

When a new release is out, Argosy shows **Argosy X is available** with its release notes. Choose **Install**, **Skip This Version** or **Later**. **Settings > About** also checks for updates, and **Beta Updates** there opts into pre-release builds.

## Install the APK

1. Transfer the APK to your device (or download directly on device)
2. If prompted, enable "Install from unknown sources" for your file manager or browser
3. Open the APK and tap Install
4. If Play Protect shows a warning, tap **Install anyway**. If it blocks the install instead, see the next section.

## Play Protect blocks the install

Argosy includes an accessibility service for its extended hotkey features. On some devices, Google Play Protect refuses to install an app with one when it comes from a browser or file manager. To install Argosy anyway, pause Play Protect while you install:

1. Open the **Play Store** app.
2. Tap your profile picture, then **Play Protect**.
3. Tap the gear icon and turn off **Scan apps with Play Protect**.
4. Install the Argosy APK.
5. Go back to the same screen and turn scanning back on.

## Accessibility service

Argosy runs fine without its accessibility service. Turn it on for these features:

- **Quick panel in other emulators.** Hold Back during a game in another emulator to open the quick panel over it.
- **Home in the built-in emulator.** Tap Home for the prompt to return to Argosy. Hold it to leave the game running in the background and open Resume.
- **Home in other emulators.** On rooted devices, holding Home in a game Argosy launched opens Resume. Turn it off with **Settings > Shortcuts > Hold Home for Game Switcher**.
- **Home and Back combos.** Controller combos that work as Home and Back while another app is open. Holding the guide button in another app opens Resume.
- **Save screenshots from other emulators.** Argosy captures the screen when a game saves, with no capture prompt. Rooted devices use root for this instead.
- **Screen focus on dual-screen devices.** Moves the controller to the right screen when the device blocks Argosy's usual method.

Android 13 and later lock the accessibility setting for apps installed outside an app store. Tapping Argosy in the accessibility list shows **Restricted setting** until you allow it:

1. Open Android **Settings > Accessibility**, tap Argosy and dismiss the **Restricted setting** message. Argosy is sometimes listed under **Downloaded apps** or **Installed apps**.
2. Open **Settings > Apps > Argosy**.
3. Tap the three-dot menu in the top-right corner and choose **Allow restricted settings**. Confirm with your PIN or fingerprint if asked.
4. Go back to **Settings > Accessibility > Argosy** and turn it on.

Menu names vary between device makers. **Settings > Permissions** in Argosy shows whether the service is on and opens the accessibility settings for you.

## Permissions

Argosy requests several permissions during setup. Here's what each one does:

| Permission | Purpose |
|------------|---------|
| **Storage** (`MANAGE_EXTERNAL_STORAGE`) | Access ROM files and save data on your device |
| **Query Packages** (`QUERY_ALL_PACKAGES`) | Detect which emulators are installed |
| **Usage Stats** | Track play time and detect when games are closed |
| **Internet** | Connect to RomM server, download cores and metadata |
| **Notifications** | Show download progress and sync status |
| **Display over other apps** (recommended) | Argosy's notices, the save sync marker, the quick panel and the resume overlay over emulators |
| **Battery: Unrestricted** (recommended) | Keeps downloads, caching and Argosy running during long sessions |
| **Foreground Service** | Continue downloads/syncs when app is backgrounded |
| **Vibrate** | Haptic feedback during gameplay |
| **Wake Lock** | Keep device awake during gameplay and downloads |
| **Boot Completed** | Resume pending syncs after device restart |
| **Accessibility Service** (optional) | Hotkeys and the quick panel outside Argosy; see [Accessibility service](#accessibility-service) |

All permissions are explained in-app when requested. You can review permission status in Settings > Permissions.

## Root and Shizuku

When Argosy finds Magisk or a running Shizuku, it asks whether to use it. Both let Argosy reach emulator save folders. Root also turns on root features, such as keeping games in other emulators open in the background; Shizuku gives save folder access only.

On a rooted device, **Settings > About > Stop Crashes on Heavy Emulators** makes Argosy a system app so Android doesn't close it when a demanding emulator uses most of the RAM. **Remove from System Apps** undoes it (needs a reboot).

## What's Next

Once installed, open Argosy to begin the [First Launch Setup](First-Launch).
