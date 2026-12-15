# First Launch Setup

Argosy's first-run wizard walks you through everything it needs to get from a fresh install to a playable library. You can revisit most of these steps later in Settings, so it's fine to skip something and come back.

## Wizard steps

1. **Where are your games?** Choose **Sign in to RomM**, enter your server address and choose **Continue**, then approve the device (see [Sign-in methods](#sign-in-methods)). This sets up the first account on the device; you can pair additional RomM accounts later without repeating the wizard, see [Accounts](Accounts). To play games already on the device without a server, choose **Use games on this device** instead (see [Without a RomM server](#without-a-romm-server)).
2. **Allow access.** The required permissions are All files access (ROMs, saves, covers and downloads), Usage access (knowing when an external emulator closes, resuming it, accurate play time) and Notifications (keeping Argosy running during play). Display over other apps and Battery: Unrestricted are recommended. Tap a row to open its Android settings page. If Usage access can't be turned on, choose **Continue without usage access**. On a rooted device Argosy turns the required ones on itself.
3. **Button shortcuts** (optional). Turn on Argosy's accessibility service so Home and button combos reach Argosy while another app is open. See [Accessibility service](Installation#accessibility-service).
4. **Game folder.** Pick where games are stored; new downloads go there too. Below it, **Covers and screenshots** picks private or public storage for artwork. See [Storage and Paths](Storage-and-Paths) for per-platform overrides.
5. **Save sync.** **Sync saves** backs up saves and states and restores them before you play. **Keep saves on this device** uploads nothing. You can change this later in Settings.
6. **Metadata providers** (optional). IGDB credentials and a RetroAchievements Web API key. See [RomM-less Mode](RomM-less-Mode#metadata-providers).
7. **Platforms** (only with more than 10 platforms, or when built-in emulators are missing). Pick which platforms to sync. **Download built-in emulators** fetches the [Built-in Emulator](Built-in-Emulation) cores your platforms need up front.
8. **Home app** and **Screens** (dual-screen devices only). Make Argosy the home app so both screens work together, then pick the screen for menus.
9. **Is this your controller?** Pick the Xbox or Nintendo layout. With a controller connected, **Check your buttons** tests each button and offers Swap A/B, Swap X/Y and Swap Start/Select. **Your controls** then shows what each button does; the same page is in **Settings > Navigation > Controls**.
10. **Theme**, **Home layout** and **Library** (optional). Pick how Argosy looks. **Skip customization** jumps to the end.
11. **You're set.** A summary of your library, game folder, save sync and emulator downloads, with an offer to make Argosy your home app if it isn't already.

After setup, **Building your Library** shows the first sync platform by platform. Choose **Browse while it finishes** to start using Argosy before it's done. Home then shows the **Unified Controls** tour once; see [Navigation](Navigation#controller-basics).

## Without a RomM server

**Use games on this device** (experimental) skips signing in. The wizard asks for permissions, then **Metadata providers**, then the **Game folder**, then button shortcuts, and continues with the screen, controller and customization pages. There is no save sync or platform page. Argosy scans the game folder in the background once you confirm it. See [RomM-less Mode](RomM-less-Mode).

## RomM connection notes

Your RomM server must be reachable from the device. If you're on the same LAN, use your server's local IP. If you're connecting from outside your network, you need to expose RomM externally (reverse proxy, VPN, Tailscale, etc.); Argosy doesn't provide a tunnel.

If the connection test fails, double-check the URL (including `http://` vs `https://`), the port, and that RomM is actually reachable from a browser on the same device.

The address page also has **Add Certificate**, for a server whose certificate issuer the device doesn't recognise, and **Add Client Certificate**, for a server that demands a client certificate (`.p12` or `.pfx`).

## Sign-in methods

After you choose **Continue** on the address page, Argosy detects how to sign in:

- **Approve this device (RomM 5.0+)**: Argosy shows a QR code and short code. Scan it with your phone (or choose **Open sign-in page**) and approve the device in RomM; the wizard finishes as soon as it's approved.
- **Pairing code**: choose **Use a pairing code**; older servers go straight to it. Create an API token in the RomM web UI, then enter its 8-character code. It's single-use and expires after a short window; a wrong code clears the field so you can retry.

Device approval and pairing codes are the two sign-in methods; Argosy has no password login.

## Skipping steps

You can skip the optional steps (button shortcuts, metadata providers, platforms, controller, customization). Choosing where your games are, the required permissions, the game folder and, with RomM, the save sync choice are needed to finish the wizard.
