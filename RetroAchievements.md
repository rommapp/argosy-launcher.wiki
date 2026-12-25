# RetroAchievements

Argosy integrates with [RetroAchievements](https://retroachievements.org/) (RA) for achievement tracking across supported games played through the [Built-in Emulator](Built-in-Emulation).

## Setup

1. Go to **Settings > RetroAchievements**.
2. Sign in with your RA username and password.
3. Achievements track automatically when playing supported games.

RA integration is only active for games played on the built-in emulator. External emulators handle their own RA support (or don't).

If you start a game that has achievements before signing in, the built-in emulator reminds you once to sign in from Settings.

## Casual and Hardcore modes

Each game launch chooses a mode:

- **Casual**: achievements unlock normally. Save states, cheats, rewind, and fast-forward all work without restriction.
- **Hardcore**: stricter rules for leaderboard eligibility. Save states and rewind aren't offered. Cheats are silently not applied, and enabling one taints the session so you know a subsequent unlock wouldn't count.

The hardcore toggle is per-launch, so pick the mode when starting the game. Your choice is tied to the save channel you're using, so mode and save stay consistent.

Until RetroAchievements approves Argosy, hardcore rules still apply on the device but RetroAchievements records each unlock as softcore. The play options and the Play Mode Preference setting say so.

A **Play Mode Preference** setting (Settings > RetroAchievements) controls what happens when launching a game that has achievements:

- **Ask**: prompt on launch to choose between Casual and Hardcore.
- **Default to Casual**: launch in casual without asking.
- **Default to Hardcore**: launch straight into hardcore, so quick launches from Home or the library skip the picker.

Hardcore never restricts battery saves, only save states. If you launch in hardcore and only a casual save exists, the game continues from it and shows "Continuing casual save in hardcore" so you know where the progress came from.

## During gameplay

Achievement notifications appear when you unlock something. Progress syncs to the RA servers in the background.

The built-in emulator earns casual achievements offline, even when the game is started without a connection. Argosy saves each game's achievement list when it downloads and refreshes it at every online launch, and games installed before you signed in are filled in shortly after sign-in. Achievements earned offline queue on the device and upload when the connection returns. Hardcore always needs a connection.

## Viewing progress

Game Details shows achievement count and completion percentage for RA-supported games.

Press A on an achievement (or tap it) in Game Details, the in-game **Achievements** menu or the companion screen to read its RetroAchievements comments. Comments need your **web API key**: in a game you can enter it right there with the on-screen keyboard, and from Game Details Argosy takes you to the key in RetroAchievements settings.

## Session recaps

Before you launch a RetroAchievements game you last played more than a week ago, Argosy shows what you unlocked that session and where you left off. Press A to start the game or B to cancel.

On the first Home screen of each month, a recap of the month before shows your play time, top games, unlocks and awards. Double-press Select on Home to open it again, or use **Last Month's Recap** in **Settings > Play Time**. **Pre-launch Recaps** and **Monthly Recap** in **Settings > Interface** turn them off. Games you mark **Private** are left out of the monthly recap and of Play Time stats.

To remove a game's play records, highlight it in **Settings > Play Time > Top Games** and press **Y** (or tap the highlighted row). Its play history is removed from this device and the sessions are never synced back. RomM keeps its own copy of sessions it already received.

A game's play time everywhere in Argosy counts your sessions from every device signed in to the same RomM account, once they sync down.

Recaps work from your RomM server's achievement data. Adding your RetroAchievements **web API key** in RetroAchievements settings fills them out with unlock times, awards and the rich-presence line describing where you left off. The key is stored on the device only; you can find it on the RetroAchievements website under your account's settings.

## Interactions

- **Save states**: not offered in hardcore, including from a paired companion screen; see [Save States](Save-States).
- **Rewind**: blocked in hardcore; see [Rewind](Rewind).
- **Cheats**: blocked in hardcore; enabling one taints the session. See [Cheats](Cheats).
- **Save sync**: a hardcore save can't be silently merged with a casual save. When there's a cross-mode conflict, Argosy shows a Keep Hardcore / Downgrade to Casual / Skip Sync modal. See [Save Sync](Save-Sync).
