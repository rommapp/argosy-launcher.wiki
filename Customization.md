# Customization

Argosy is built for handhelds, so most of the default styling is already tuned for small screens and controllers. This page covers the options you can change under **Settings > Theme** and **Settings > Interface**.

## Theme

**Settings > Theme > Mode** cycles through:

- **Light**
- **Dark**
- **System** — follows your Android theme.

## Accent and secondary color

**Settings > Theme > Accent Color** and **Secondary Color** each expose a hue slider (0–360°). Tap to reset to the default accent. The app's highlight, focus, and button colors follow these values live, lifted where needed so they stay readable in both light and dark themes.

**Settings > Theme > Accent Color Footer** tints the footer hint bar with your accent color.

## Fonts, surface tint, and backdrops

The Theme section also covers the 2.0 additions:

- **Font** — load your own font files and apply them app-wide (dual-screen included), with separate **Display Scale** and **Body Scale** sliders for headings and body text.
- **Surface Tint** — one knob that tints panel surfaces toward your accent, visible even on the near-black dark theme.
- **Backdrop** — subtle monochrome patterns behind the home and menu surfaces, built from your accent color.

## Icon pack

**Settings > Theme > Icon Pack** swaps the icons of your Android apps for the ones in an icon pack. Argosy works with the standard icon packs made for launchers like Nova and ADW, which you install from the Play Store like any app. Every installed pack is listed by name; **System Icons** puts the original icons back. With no pack installed the row reads **No icon packs installed**.

The pack applies wherever Argosy shows an app icon: the Apps screen, the home screen's app bar, app tiles in the custom grid, and the app pickers. Apps the pack has no icon for keep their own icon. Game cover art is not affected.

## Interface

**Settings > Interface** exposes:

- **Language** — English, French, Spanish, German, Simplified Chinese, Traditional Chinese, Russian and Hindi. See [Languages](#languages) below.
- **UI Scale** — 50% to 150% in 5% increments. Useful on very small or very large screens.
- **Compact Footer** — a thinner control guide bar, for when you want the hints without the height.
- **Hide System Navigation Bar** and **Hide System Status Bar** — on by default. Turn either off to keep Android's navigation buttons or status bar visible in the launcher; games and video playback still hide both.
- **Controller Grip** — shifts the interface up out of the area a clamp-on controller covers in portrait.
- **Screen orientation** keeps Argosy and built-in games in **Landscape** or **Portrait**, whatever the device's rotation lock says. **Auto** follows the device. The same setting is on the quick settings panel.
- **Quick Panel in Other Emulators** lets you hold Back in a game running in another emulator to open the quick panel. It needs Argosy's Accessibility Service, from **Settings > Permissions**. See [Navigation](Navigation#getting-around).
- **Status Bar** — show or hide the **Clock**, **Battery** and **Network** indicators.
- **Presentation** — how the other screen shows the focused game on a multi-screen setup. See [Multi-Screen](Dual-Screen#the-presentation-screen).
- **Lock Screen Art** — while Argosy is your home app, the lock screen shows your library, or the game you left running, through Argosy's animated lock screen. It replaces your lock screen wallpaper for good. See [Animated lock screen](#animated-lock-screen) below.

### Animated lock screen

With **Lock Screen Art** on and Argosy set as your home app, Argosy offers an animated wallpaper: rows of your box art scrolling across the lock screen, or the game you left running. At startup Argosy opens Android's wallpaper picker on **Argosy Library**; apply it there. If you skipped it, the **Animated Lock Screen** card in **Settings > Permissions** opens the same picker. Until it is applied, Argosy leaves your lock screen as it is. The animated lock screen also keeps your system theme colors steady, so they no longer change with every game you launch.

Opening Controller Grip gives it three settings:

| Setting | What it does |
|---------|--------------|
| **Mode** | **Off** never shifts, **On** always shifts in portrait, and **Automatic** shifts only while one of your chosen controllers is connected |
| **Controllers** | Which controllers **Automatic** watches for. Pick them from the ones your device has seen |
| **Reserved Height** | How much to keep clear, 5% to 40% in 5% steps |

Controller Grip only applies in portrait, and only on the device's own screen — a connected display or the dual-screen companion is never shifted.

## Library

**Settings > Interface > Library**:

- **Layout** — Grid or List. List shows one row per game with its cover on the right, play time against HowLongToBeat, achievements, friends playing, save and download state, and a footer with platform, year, genre and ratings. Collections use the same rows.
- **List Style** — Relaxed or Compact, for the List layout. Compact packs the rows tighter and draws a row's background only while it is focused.
- **Grid Density** — Compact / Normal / Spacious. Controls how tight game tiles and list rows pack together.
- **Box Art** — 2D Cover / 3D Box. With 3D Box, games that have 3D box art show as a box in the grid. Grid layout only, and only shown once a game in your library has 3D box art. See [Home Screen Layouts](Home-Screen-Layouts#box-art) for where the box comes from.
- **Default Region** and **Default Players** — the filters the Library opens with.

## Languages

Argosy is available in English, French, Spanish, German, Simplified Chinese, Traditional Chinese, Russian and Hindi. Pick one under **Settings > Interface > Language**. Argosy follows your device language by default.

The non-English translations are machine-produced and have not been reviewed by native speakers. Expect some awkward phrasing, and corrections are genuinely welcome: the language files live in `app/src/main/res/values-<code>/` and a pull request changing a line of one is a completely reasonable first contribution. Requests for languages not listed here are welcome as issues.

A few things stay in English on purpose. Core options for the built-in emulator come from the emulator cores themselves, and platform, emulator and core names are identifiers rather than labels, so translating them would break the settings they belong to.

## Home screen

**Settings > Interface > Home Screen** is split into Layout, Content, and Background.

**Layout** picks between the carousel, the auto grid, and the custom grid, and exposes the options belonging to whichever one is selected. See [Home Screen Layouts](Home-Screen-Layouts).

**Content**:

- **Installed Games Only** — hide games you don't have downloaded, so the home screen reflects what you can actually play right now. Hidden under the custom grid, where you place every tile yourself.

**Background** and **Video Wallpaper** only appear under the carousel layout; a grid fills the screen with covers, leaving nothing behind it to tune.

- **Background** — cycles between Game Art and the backdrop Pattern. Only shown while the Theme backdrop is on; with it off the art layer always draws.
- **Game Artwork** — use the focused game's cover as the background.
- **Custom Image** — pick your own image instead (shown when Game Artwork is off).
- **Blur**, **Saturation**, **Opacity** — sliders to tune the backdrop so foreground text stays readable.
- **Show Video Wallpaper** — play a short video preview behind the focused tile. **Delay Before Playback** is Instant, 1, 3, 5, or 10 seconds, and **Muted Playback** silences it.

## Sound effects

**Settings > Audio > Sounds** lets you pick a sound for each interaction:

- Navigate, Section Change, Select, Back
- Open Modal, Close Modal
- Favorite / Unfavorite
- Download Start / Complete / Cancel
- Error, Toggle, Volume Preview, Launch Game

Each event is set to one of four sources: **Default** (the built-in tone), **RomM Music** (a short clip from your server's music library — RomM 5.0+ only, hidden on older servers), **Custom File** (any local audio file), or **Silent**. Rows with a RomM track assigned show the track name with its platform and game.

With a sound row focused, press **X** to sample the assigned sound and **Y** to reset it to the default. When browsing RomM music for a sound, results are filtered to short clips; the maximum duration is adjustable in the filter menu (1–5 seconds, default 3).

## Haptics

**Settings > Navigation > Feedback** turns haptic feedback on or off and sets its strength. Argosy plays the device's own click and thud effects rather than timed buzzes, with a distinct feel for opening, going back, toggling, hitting the end of a list, downloads, launching a game and errors.

## Music player

The quick panel's **Music** page is a player for your RomM playlists and game soundtracks. Pick a playlist or a game's soundtrack, and the track list stays beside the controls. On RomM 5.1 and newer, the page may ask you to sign in again before server playlists appear.

**Play in background**, the moon button beside shuffle, keeps the music playing after the screen turns off.

## Background music

**Settings > Audio > Music**:

- **Background Music** — enable / disable toggle.
- **Volume** — five levels from 2% to 35%.
- **Music Playlist** — manage your tracks: reorder, toggle individual tracks on or off, and see cover art.
- **Browse Server Music** — preview and download tracks from your RomM server (5.0+ only; hidden on older servers).
- **Browse Local Music** — add local files or folders to the playlist.
- **Shuffle** — randomize playback order across all tracks.
- **Game Themes** — when on, opening a game's detail page plays its title theme in place of the playlist (fading back on exit), if the game has soundtrack data on your RomM server (5.0+).
- **Music Location** — choose where downloaded soundtracks are stored; changing it offers to relocate existing files.

Everything plays from the playlist. Standalone tracks can be removed from it. A folder added via Browse Local Music becomes a synced source instead: its contents (subfolders included) appear in the playlist as individual tracks, new files show up automatically, and files deleted from the folder drop off. Folder-managed tracks are toggled off in place rather than removed.

## Ambient LED (supported handhelds only)

Some emulation handhelds have addressable RGB LEDs. On those devices, **Settings > Displays > LED Control** exposes:

- **Enable** — master toggle.
- **Brightness** — 0–100%.
- **Custom Default Color** — pick a hue for the idle state.
- **Cover Art Colors** — LEDs match a gradient pulled from the focused game's box art.
- **Audio Brightness** — LEDs pulse brightness with the currently playing audio.
- **Audio Colors** — color intensity shifts between bands with the audio.
- **Screen Colors** — LEDs mirror the dominant colors on screen (requires screen capture permission).
- **Achievement Flash**: flash the LEDs when a RetroAchievement unlocks. Independent of the master toggle, so it works even with ambient LEDs otherwise off.

If your device doesn't have LEDs, this section is hidden.

## Button icon swaps

**Settings > Navigation** has toggles for:

- **Swap A/B** — swaps the confirm and cancel buttons both functionally and visually. The footer hints update to match, so prompts show the right icon for your physical layout.
- **Swap X/Y**
- **Swap Start/Select**

Useful on devices whose physical buttons use the opposite convention from Android defaults.
