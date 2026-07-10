# RetroAchievements

Argosy integrates with [RetroAchievements](https://retroachievements.org/) (RA) for achievement tracking across supported games played through the [Built-in Emulator](Built-in-Emulation).

## Setup

1. Go to **Settings > RetroAchievements**.
2. Sign in with your RA username and password.
3. Achievements track automatically when playing supported games.

RA integration is only active for games played on the built-in emulator. External emulators handle their own RA support (or don't).

## Casual and Hardcore modes

Each game launch chooses a mode:

- **Casual** — achievements unlock normally. Save states, cheats, rewind, and fast-forward all work without restriction.
- **Hardcore** — stricter rules for leaderboard eligibility. Save states and rewind are blocked. Cheats are silently not applied, and enabling one taints the session so you know a subsequent unlock wouldn't count.

The hardcore toggle is per-launch — pick the mode when starting the game. Your choice is tied to the save channel you're using, so mode and save stay consistent.

A **Default to Hardcore** setting (Settings > Built-in Emulator) makes hardcore the default launch mode for games that have achievements, so quick launches from Home or the library go straight into hardcore without the picker.

Hardcore never restricts battery saves — only save states. If you launch in hardcore and only a casual save exists, the game continues from it and shows "Continuing casual save in hardcore" so you know where the progress came from.

## During gameplay

Achievement notifications appear when you unlock something. Progress syncs to the RA servers in the background.

If you're offline, achievements queue locally and sync when the connection returns.

## Viewing progress

Game Details shows achievement count and completion percentage for RA-supported games.

## Interactions

- **Save states** — blocked in hardcore; see [Save States](Save-States).
- **Rewind** — blocked in hardcore; see [Rewind](Rewind).
- **Cheats** — blocked in hardcore; enabling one taints the session. See [Cheats](Cheats).
- **Save sync** — a hardcore save can't be silently merged with a casual save. When there's a cross-mode conflict, Argosy shows a Keep Hardcore / Downgrade to Casual / Keep Local modal. See [Save Sync](Save-Sync).
