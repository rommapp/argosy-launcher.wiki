# NetherSX2 BIOS Troubleshooting

## Overview

When launching PlayStation 2 games through Argosy using NetherSX2, some games may boot with the wrong language, fail to start, or crash. This is usually caused by a BIOS region mismatch.

---

## Understanding BIOS Regions

The PlayStation 2 BIOS is region-specific firmware. Using the wrong region BIOS can cause compatibility issues.

| BIOS Region | Game Serial Prefix | Region |
|-------------|-------------------|--------|
| NTSC-U | SLUS, SCUS | North America |
| NTSC-J | SLPS, SCPS, SLPM | Japan |
| PAL | SLES, SCES | Europe, Australia |

**Tip:** You can identify a game's region from its serial number, usually visible in the filename or game metadata.

---

## Solutions

### Solution 1: Enable Fast Boot (Recommended)

Fast Boot skips the BIOS startup sequence, which eliminates region issues for most games.

1. Open **NetherSX2** directly
2. Go to **Settings** > **System**
3. Enable **Fast Boot**

This works for approximately 95% of games.

---

### Solution 2: Configure Games That Need Full Boot

Some games require the full BIOS startup sequence. For these games, configure them directly in NetherSX2:

1. Open **NetherSX2** directly (not through Argosy)
2. Find the game in the game list
3. **Long-press** the game
4. Tap **Game Properties** > **Game Settings**
5. Adjust BIOS or boot settings as needed

Once configured, launching the game through Argosy will use your saved settings.

---

### Solution 3: Set Your Default BIOS

If most of your games are from one region, set that as your default:

1. Open **NetherSX2** > **Settings** > **BIOS**
2. Select a BIOS matching your primary game region

**Recommendation:** NTSC-U (USA) BIOS offers the broadest compatibility for mixed libraries.

---

## Games That May Need Full Boot

- Games with language selection at startup
- Some Japanese exclusives
- Certain region-locked titles

If a game doesn't work with Fast Boot enabled, try configuring it with Solution 2.

---

## FAQ

### Q: Why doesn't Argosy automatically pick the right BIOS?

NetherSX2 uses the BIOS configured in its own settings. Argosy launches games but cannot override NetherSX2's BIOS selection.

### Q: The game boots but shows the wrong language. How do I fix it?

The game is reading the language from your BIOS settings. Configure that specific game in NetherSX2 (Solution 2) to use a BIOS matching the game's region.

### Q: Which BIOS should I use as my default?

- **NTSC-U (USA)** - Best for mixed libraries or primarily North American games
- **PAL (Europe)** - If your library is primarily European
- **NTSC-J (Japan)** - For Japanese-exclusive titles

### Q: I have the right BIOS but the game still won't boot. What now?

1. Verify your BIOS file is valid and not corrupted
2. Try disabling Fast Boot for that specific game
3. Check if the game has known compatibility issues on the [NetherSX2 compatibility list](https://github.com/Trixarian/NetherSX2-patch)

---

## Related Resources

- [NetherSX2 Setup Guide](https://www.joeysretrohandhelds.com/guides/nethersx2-setup-guide/)
- [NetherSX2 GitHub](https://github.com/Trixarian/NetherSX2-patch)
