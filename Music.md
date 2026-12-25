# Music

The **Music** page plays your music from a Navidrome or Jellyfin server and the game soundtracks on your RomM server, side by side. It appears in the nav bar and the sidebar once at least one of them is connected.

For the launcher's own background music and the quick panel's music page, see [Customization](Customization#music-player).

## Connecting a music server

Navidrome is set up in **Settings > Navidrome**:

1. **Music Server** takes your server address. You can leave off `http://` or `https://`; see [RomM Integration](RomM-Integration#connection) for how Argosy picks one.
2. **Account** > **Sign In** takes your Navidrome username and password.
3. **Connection** shows whether Argosy reached the server. Select it to check again.

**Sign Out** makes this device forget the login. Your music and playlists stay on the server.

Jellyfin music needs nothing extra once you are signed in under **Settings > Jellyfin** and your server has a music library with something in it. See [Media](Media#connecting-a-server).

RomM soundtracks need nothing extra. With a RomM server connected, each game's soundtrack shows up as an album.

With no source connected, the Music page offers **Set up Navidrome**.

## Browsing

The library is a row of columns. **Group by** picks what each column holds: **Playlists**, **Artists**, **Albums**, **Years** or **Genres**. A **Recently played** column sits at the front. **Filter** limits the page to one source, or **All sources**.

Open a column to see its albums and tracks. In a playlist, **Play all** starts from the top. In an artist, album, year or genre column, **Play all** at the top plays every track in it.

**Options** on a column or track offers **Play**, **Shuffle**, **Download**, **Add to playlist** and **Now Playing**.

## Playlists

Playlists from Navidrome, Jellyfin and RomM appear together. A playlist with the same name on more than one server shows as one list.

- **Add to playlist** adds tracks to a playlist, or **New playlist...** creates one.
- **Rename playlist**, **Reorder**, **Reset order** and **Delete playlist** are in a playlist's options. Deleting removes it from every server it is on. Its tracks stay in your library.
- **Remove from playlist** is in a track's options.

Editing RomM playlists needs a newer RomM permission. When it is missing, Argosy shows **Playlist editing needs RomM permission**. Sign in again in **Settings > RomM** as the same user. Nothing is cleared.

## Now Playing

**Now Playing** shows the playing track with the running order beside it. Open it from a column's options, from the quick panel's **Music** page, or by tapping the track name in the status bar.

- The waveform is the seek bar. Tap a point on it, or highlight it and press Left/Right to move 10 seconds. The right stick also skips 10 seconds.
- The buttons below it are **Add to playlist**, shuffle, previous, play/pause, next, repeat and **Play in background**.
- Repeat cycles through **Repeat all**, **Repeat one** and **Repeat off**.
- **Play in background** keeps music playing after the screen turns off.

The **Now Playing** options set **Style** (**Record**, **CD** or **Cover**), **Spin** for the record and CD, and **Layout** (**Shelf** or **Simple**) for single-screen use.

While music plays, the status bar shows the track and artist, or just an icon with **Compact Status Bar** on. Tap it to open Now Playing.

## The Resume page

While music is queued, the [Resume](Navigation#resume) page shows a player card beside its heading with the track and previous, play/pause and next buttons. The queue button at its end drops the **Running order** down under the card, and picking a track there plays it. Tapping the cover opens Now Playing.

## Offline listening

**Download** in a column's or track's options keeps those tracks on the device. When the server cannot be reached, the page shows **Offline. Showing downloaded music.** and plays what you downloaded.

## Music during games

Music from the Music page keeps playing when you start a game in the built-in emulator. In another emulator it keeps playing only when **Quick Panel in Other Emulators** and its accessibility service are on, so you can pause or skip it from the quick panel. See [Navigation](Navigation#getting-around). The launcher's own background music still stops for games.

**Music Volume During Games** in **Settings > Audio** sets how loud it plays under the game. The row shows while **Background Music** is on.

## Your listening

**Your listening** in the Music page header opens your listening history:

- **This month** has your top tracks, albums and artists.
- **Flashback** brings back what you played on this date and in this month in earlier years.
- **With your games** groups what you listened to by game, platform, genre and series.

**Music for this game** in a game's **Options** menu plays music picked from your listening history for that game. It appears once there is something to pick.

## On two screens

On a dual-screen device the art and track details move to the other screen and the controls stay with you. See [Multi-Screen](Dual-Screen#music-on-both-screens).
