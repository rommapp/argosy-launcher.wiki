# Customization

Argosy is built for handhelds, so most of the default styling is already tuned for small screens and controllers. This page covers the options in the **Launcher** group of Settings: **Theme**, **Presentation**, **Interface**, **Controller**, **Shortcuts**, **Audio** and **Displays**.

## Theme

**Settings > Theme > Mode** cycles through:

- **Light**
- **Dark**
- **System**: follows your Android theme.

## Accent color

**Settings > Theme > Accent Color** exposes a hue slider (0-360 degrees). Tap to reset to the default accent. The app's highlight, focus, and button colors follow this value live, lifted where needed so it stays readable in both light and dark themes.

## Fonts, surfaces, and backdrops

The Theme section also covers:

- **Fonts**: load your own font files and apply them app-wide (dual-screen included), with separate **Display Scale** and **Body Scale** sliders for headings and body text.
- **Surface Tint**: one knob that tints panel surfaces toward your accent, visible even on the near-black dark theme.
- **Backdrop**: subtle monochrome patterns behind the home and menu surfaces, built from your accent color. The **Cover glow** pattern draws soft, drifting colors taken from the focused game's cover instead.
- **Material**, under **Surfaces**, sets how panels and menus sit over the backdrop: **Auto**, **Solid**, **Translucent** or **Glass**. Auto turns translucent over Cover glow. **Material Strength** sets how strongly panels tint what shows through them.

## Icon pack

**Settings > Theme > Icon Pack** swaps the icons of your Android apps for the ones in an icon pack. Argosy works with the standard icon packs made for launchers like Nova and ADW, which you install from the Play Store like any app. Every installed pack is listed by name; **System Icons** puts the original icons back. With no pack installed the row reads **No icon packs installed**.

The pack applies wherever Argosy shows an app icon: the Apps screen, the home screen's app bar, app tiles in the custom grid, and the app pickers. Apps the pack has no icon for keep their own icon. Game cover art is not affected.

## Interface

**Settings > Interface** exposes:

- **Language**: English, French, Spanish, German, Brazilian Portuguese, Simplified Chinese, Traditional Chinese, Russian and Hindi. See [Languages](#languages) below.
- **UI Scale**: **Compact**, **Default**, **Large** or **Extra Large**. Default is the size worked out for the screen. Useful on very small or very large screens.
- **Keyboard Size**: how much of the screen the controller keyboard covers, in Argosy and in other apps: **Comfort**, **Half Screen** or **Full Screen**.
- **Reduced Motion** cuts animations, video previews and looping effects, for smoother performance on slower devices.
- **File Picker**: which browser opens when you choose a file or folder, **Argosy**'s own or the **System** one.
- **Available as Home App**: whether Android offers Argosy as your home screen. It is locked on while Argosy is your home app.
- **Lock Screen Art**: while Argosy is your home app, the lock screen shows your library, or the game you left running, through Argosy's animated lock screen. It replaces your lock screen wallpaper for good. See [Animated lock screen](#animated-lock-screen) below.
- **Lock Screen Style**: how the lock screen shows your library. Appears once Argosy draws the lock screen.
- **Argosy Keyboard**: lets you type with the controller in other apps too. Shown while Argosy is your home app.
- **Status Bar**: show or hide the **Clock**, **Battery** and **Network** indicators. **Compact Status Bar** keeps only the icons and the clock, dropping the song title and the battery percentage. While a VPN is on, a key icon shows beside the network icon.
- **Notifications**: which notices Argosy shows and in which corner, plus **Pre-launch Recaps** and **Monthly Recap**.
- **Overlay**: **Game overlay** and **Customize overlay**. See [Game overlay](#game-overlay) below.

### Animated lock screen

With **Lock Screen Art** on and Argosy set as your home app, Argosy offers an animated wallpaper of your box art, or the game you left running. **Lock Screen Style** picks the look:

| Style | What it shows |
|-------|---------------|
| **Still Mosaic** | Covers stay in place. Lowest battery use |
| **Moving Mosaic** | Covers slide by. The default |
| **Game Hall** | Covers pass on both sides of a hallway. Highest battery use |

While a game is running, the lock screen shows that game instead: how long you have played this session, a fact such as **First time playing** or **Your longest session yet**, and the achievements you have earned over a progress bar, with a badge for any earned this session. Steam games show their Steam achievements here too. At startup Argosy opens Android's wallpaper picker on **Argosy Library**; apply it there. If you skipped it, the **Animated Lock Screen** card in **Settings > Permissions** opens the same picker. Until it is applied, Argosy leaves your lock screen as it is. The animated lock screen also keeps your system theme colors steady, so they no longer change with every game you launch.

### Game overlay

**Game overlay** draws a small readout over every game, in the built-in emulator and in other emulators alike. Turn it on in **Settings > Interface > Overlay**, or from the quick panel's **Performance** page during a game. Over other emulators it needs the **Display over other apps** permission.

**Customize overlay** opens a picture of the screen where you lay it out:

- **Applies to**: **All games**, or **This game** for a layout of its own. **Clear per-game layout** returns a game to the shared one.
- **Look**: **Detail** (**Compact**, or **Expanded** with CPU, GPU and frame meters), **Style** (**Pill** or **Chips**) and **Drag to move**, which lets you move it by touch.
- **Position**: where the **Stats** and **Performance** groups sit, in a corner or against a side of the screen.
- **Readouts**: **Battery**, **Clock**, **Session time**, **Last save**, **FPS**, **CPU and GPU** and **Frame pacing**. Readouts that need root say so.

The in-game menu keeps clear of the overlay while it is on screen.

## Screen

The **Screen** group in **Settings > Displays** has:

- **Screen Orientation** keeps Argosy and built-in games in **Landscape** or **Portrait**, whatever the device's rotation lock says. **Auto** follows the device. The same setting is on the quick panel.
- **Controller Grip**: shifts the interface up out of the area a clamp-on controller covers in portrait.
- **Hide System Navigation Bar** and **Hide System Status Bar**: on by default. Turn either off to keep Android's navigation buttons or status bar visible in the launcher; games and video playback still hide both.

Opening Controller Grip gives it three settings:

| Setting | What it does |
|---------|--------------|
| **Mode** | **Off** never shifts, **On** always shifts in portrait, and **Auto** shifts only while one of your chosen controllers is connected |
| **Controllers** | Which controllers **Auto** watches for. Add one by pressing a button on it |
| **Reserved Height** | How much to keep clear, 5% to 40% in 5% steps |

Controller Grip only applies in portrait, and only on the device's own screen; a connected display or the dual-screen companion is never shifted.

## Performance Profiles (experimental)

On supported rooted Snapdragon handhelds, **Settings > Performance Profiles** caps the CPU and GPU clocks while a game runs. The row is hidden on devices Argosy can't tune.

- **Performance Tuning** turns it on. It is off by default, and the device runs at its own settings until you turn it on.
- A profile holds a top speed for each CPU group and for the GPU. **New Profile** starts from the limits the device holds now. **Stock** leaves every limit at its top.
- **Default Profile** applies to any game with nothing more specific.
- In a game, the quick panel's **Performance** page edits the limits live. Save them as a profile and choose who uses it: this game, its core, its emulator or its platform. Argosy checks those in that order and falls back to the default.
- The **Performance Profiles** page lists every platform with the profile it uses.
- A platform's settings page has a **Performance Profile** row. It shows **Uses default** until you pick one, and offers **Stock** and **No change** too.
- A game's **Per-Game Settings** has a **Performance Profile** row that names the profile the game gets now and where it comes from, for example "from Platform". Pick **Inherit** to go back to that.
- **Auto** (new in v3.5.0) picks a target frame rate and finds the lowest clocks that hold it, learning each game's needs as you play. Above the target choices it shows the rate the game is running at now. Targets stop at the game's own frame rate, or 120 with black frame insertion on, and Auto holds still while a menu pauses the game.
- Games on the built-in emulator get the same **Performance** page from v3.5.0.

Argosy puts the device back the way it was when the game ends.

## Library

**Settings > Presentation > Library**:

- **Layout**: Grid or List. List shows one row per game with its cover, play time, achievements, and save and download state.
- **Grid Density**: Large / Medium / Small. How large covers are, which sets how many fit a row.
- **Box Art**: 2D Cover / 3D Box. With 3D Box, games that have 3D box art show as a box in the grid. Grid layout only, and only shown once a game in your library has 3D box art. See [Home Screen Layouts](Home-Screen-Layouts#box-art) for where the box comes from.
- **Default Sort**, **Sort Direction**, **Installed First** and **Favorites First**: how the Library is ordered when it opens.
- **Default Platform**, **Default Filter**, **Default Region** and **Default Players**: the filters the Library opens with.

**Library Settings**, opened from the **View** button at the top of the Library, changes the layout and density on the spot, and its **Buttons** row sets what the gamepad buttons do in the Library.

## Box Art styling

**Settings > Presentation > Box Art** sets how game covers are drawn:

| Group | Rows |
|-------|------|
| **Styling** | **Shape**, **Corner Radius** (None to XL), **Border Thickness** (None / Thin / Medium / Thick), **Border Style** (Solid / Glass / Gradient), **Glass Tint** (Off to 25%) |
| **System Icon** | **Style** (Off / Tab / Spine), **Display** (Name / Icon / Name + Icon), the corner it sits in, and **Padding** |
| **Outer Effect** | **Effect** (Off / Glow / Shadow / Shine), **Thickness**, **Intensity** and **Color** (Auto / Accent / Theme Gradient / Cover) |
| **Inner Effect** | **Effect** (Off / Glow / Shadow / Glass / Shine) and **Thickness** |
| **Gradient Colors** | **Color Preset**, and **Advanced** for fine-tuning how colors are pulled from the cover |

The Columns home layout draws its focused column's border with the same style and thickness.

## Languages

Argosy is available in English, French, Spanish, German, Brazilian Portuguese, Simplified Chinese, Traditional Chinese, Russian and Hindi. Pick one under **Settings > Interface > Language**. Argosy follows your device language by default.

The non-English translations are machine-produced and have not been reviewed by native speakers. Expect some awkward phrasing, and corrections are genuinely welcome: the language files live in `app/src/main/res/values-<code>/` and a pull request changing a line of one is a completely reasonable first contribution. Requests for languages not listed here are welcome as issues.

A few things stay in English on purpose. Core options for the built-in emulator come from the emulator cores themselves, and platform, emulator and core names are identifiers rather than labels, so translating them would break the settings they belong to.

## Home screen

**Settings > Presentation > Home Screen** is split into Layout, Content, Background and Video Wallpaper.

**Layout** picks between the carousel, games, the custom grid and columns, and exposes the options belonging to whichever one is selected. See [Home Screen Layouts](Home-Screen-Layouts).

Each custom grid page sets its own backdrop, which can be a picture, a GIF or a video file on the device. See [Page backdrop and music](Home-Screen-Layouts#page-backdrop-and-music).

**Content**:

- **Installed Games Only**: hide games you don't have downloaded, so the home screen reflects what you can actually play right now. Hidden under the custom grid, where you place every tile yourself.
- **New Games in Recent**: how many unplayed games added in the last day show in the recent section. Carousel and games only.
- **NEW Badge**: where the NEW badge sits on home cards (Right / Left), or Hidden. Carousel only.
- **Picks**: a row of games picked from your library. Carousel and games only; the columns layout has its own **Picks Column**.

**Background** only appears under the carousel and games layouts; the other layouts fill the screen, leaving nothing behind them to tune. **Video Wallpaper** appears under the carousel and columns layouts.

- **Background**: **Game Art** shows the focused game's artwork, **Backdrop** shows only the backdrop you picked in Theme, and **Custom Image** shows a picture of your own.
- **Custom Image**: picks that picture. Shown while **Background** is set to **Custom Image**.
- **Blur**, **Saturation**, **Opacity**: sliders to tune the picture so foreground text stays readable. Hidden while **Background** is set to **Backdrop**.
- **Show Video Wallpaper**: play a short video preview of the focused game. **Delay Before Playback** is Instant, 1, 3, 5, or 10 seconds, and **Muted Playback** silences it.
- **Video Style**: **Full Screen** moves the menus out of the way. **Behind Menu** keeps them on screen, and **Video Dimming** sets how much the video fades behind them.

## Sound effects

**UI Sounds** and **Volume** are in **Settings > Audio**. **Customize Sounds** there lets you pick a sound for each interaction:

- Navigate, Section Change, Select, Back
- Open Modal, Close Modal
- Favorite / Unfavorite
- Download Start / Complete / Cancel
- Error, Toggle, Volume Preview, Launch Game

Each event is set to one of four sources: **Default** (the built-in tone), **RomM Music** (a short clip from your server's music library; RomM 5.0+ only, hidden on older servers), **Custom File** (any local audio file), or **Silent**. Rows with a RomM track assigned show the track name with its platform and game.

With a sound row focused, press **X** to sample the assigned sound and **Y** to reset it to the default. When browsing RomM music for a sound, results are filtered to short clips; the maximum duration is adjustable in the filter menu (1–5 seconds, default 3).

## Haptics

**Haptic Feedback** in **Settings > Controller** turns vibration in the menus on or off, and **Vibration Strength** sets how hard it is. Argosy plays the device's own click and thud effects rather than timed buzzes, with a distinct feel for opening, going back, toggling, hitting the end of a list, downloads, launching a game and errors.

## Music player

The quick panel's **Music** page is a player for your RomM playlists and game soundtracks. Pick a playlist or a game's soundtrack, and the track list stays beside the controls. On RomM 5.1 and newer, the page may ask you to sign in again before server playlists appear.

**Play in background**, the moon button beside shuffle, keeps the music playing after the screen turns off.

## Background music

**Settings > Audio** also has the launcher's own music:

- **Background Music**: enable / disable toggle.
- **Music Volume**: five levels, 1 to 5.
- **Music Volume During Games**: how loud music plays under a game.
- **Music Playlist**: manage your tracks. Reorder, toggle individual tracks on or off, and see cover art.
- **Browse Server Music**: preview and download tracks from your RomM server (5.0+ only; hidden on older servers).
- **Browse Local Music**: add local files or folders to the playlist.
- **Shuffle**: randomize playback order across all tracks.
- **Game Themes**: when on, opening a game's detail page plays its title theme in place of the playlist (fading back on exit), if the game has soundtrack data on your RomM server (5.0+).
- **Music Location**: choose where downloaded soundtracks are stored; changing it offers to relocate existing files.

Everything plays from the playlist. Standalone tracks can be removed from it. A folder added via Browse Local Music becomes a synced source instead: its contents (subfolders included) appear in the playlist as individual tracks, new files show up automatically, and files deleted from the folder drop off. Folder-managed tracks are toggled off in place rather than removed.

## Ambient LED (supported handhelds only)

Some emulation handhelds have addressable RGB LEDs. On those devices, **Settings > Displays > LED Control** exposes:

- **Enable LEDs**: master toggle.
- **Brightness**: 0–100%.
- **Custom Default Color**: pick a hue for the idle state.
- **Cover Art Colors**: LEDs match a gradient pulled from the focused game's box art.
- **Audio Brightness**: LEDs pulse brightness with the currently playing audio.
- **Audio Colors**: color intensity shifts between bands with the audio.
- **Screen Colors**: LEDs follow the colors on screen while you play. On a rooted device with Android 12 or newer, Argosy reads them through root and asks nothing. Other devices need Android's screen capture permission.
- **Color Selection**: how those colors are picked, **Dominant Colors**, **Vibrant & Muted** or **Hue Families**. Shown while **Screen Colors** is on.
- **Achievement Flash**: flash the LEDs when a RetroAchievement unlocks. Needs **Enable LEDs** on.

If your device doesn't have LEDs, this section is hidden.

## Button icon swaps

The **This Controller** group in **Settings > Controller** has:

- **Controller Layout**: Auto, Xbox or Nintendo. The row shows what Argosy detected, for example **Detected: Nintendo**.
- **Button Icons**: **Position**, **Letters** or **Shapes**. See [Button icons and layout](Navigation#button-icons-and-layout).
- **Swap A/B**: swaps the confirm and cancel buttons both functionally and visually. The button hints update to match, so prompts show the right icon for your physical layout.
- **Swap X/Y**
- **Swap Start/Select**
- **Forget This Controller**: returns the controller to the default layout, button swaps and icons. Shown once the controller has saved settings.

Argosy saves the layout, icons and swaps per controller, and applies them to the controller you used last. Another controller of the same model picks up the same settings.

Useful on devices whose physical buttons use the opposite convention from Android defaults.

## Shortcuts in other apps

The **In Games and Other Apps** group in **Settings > Shortcuts** covers buttons that work outside Argosy:

- **Accessibility Service**: the shortcuts reach other apps through Argosy's accessibility service. The row shows **Needs accessibility** until you turn it on.
- **Hold Home for Game Switcher**: hold the device's Home button in a game Argosy launched to open [Resume](Navigation#resume). Turn it off to leave Home to the device. Needs root.
- **Quick Panel in Other Emulators**: hold Back in an emulator Argosy launched to open the quick panel. Needs the accessibility service. See [Navigation](Navigation#getting-around).
- **System Combos**: controller combos for Home, Back and screenshots. Home and Back work while another app is open. **Home**: hold the combo for 2 seconds; tapping the guide button also goes Home. **Back**: hold the first buttons, then press the last. In a game, holding the Back combo for 3 seconds opens the quick panel instead.
- **Screenshot**: record any combo to take a screenshot over whatever app is in front. Unassigned until you record one.
