# Netplay

Netplay lets you play a game with friends on their own devices, using Argosy's rollback netcode. One person hosts a room. Two people can play in it, or up to four on some cores, and others can watch.

Rooms are experimental.

Netplay works only with the [Built-in Emulator](Built-in-Emulation) and a limited set of cores.

## Supported cores

| Core | Platforms | Players |
|------|-----------|---------|
| FCEUmm | NES / Famicom, Famicom Disk System | 2 |
| Nestopia | NES / Famicom, Famicom Disk System | 2 |
| Snes9x | SNES / Super Famicom | 2 |
| Genesis Plus GX | Genesis / Mega Drive, Master System, Game Gear, Sega CD | 2 |
| PicoDrive | Genesis / Mega Drive, Master System, Game Gear, Sega CD, 32X | 2 |
| Stella | Atari 2600 | 2 |
| Beetle PCE | TurboGrafx-16 / PC Engine | Up to 4 |
| FBNeo | Arcade, Neo Geo, CPS1 / CPS2 / CPS3 | Up to 4 |

More than two people can play only when the game itself supports it. Argosy goes by the player count your library has for the game, and assumes two when it has none.

Link Cable multiplayer (Game Boy / GBC / GBA cable games, WonderSwan, Neo Geo Pocket) is **not supported**, because those use a different synchronization model than Argosy's rollback netcode.

Core versions must match on both sides. Different Argosy app versions may still work but are not tested for compatibility.

## Hosting a session

Start the game in the built-in emulator, open the in-game menu, and choose **Netplay > Open Netplay Server**. Two rows set the size of the room:

- **Players**: how many people can play, up to 4, counting you. Games for one player don't show this row.
- **Spectators**: how many people can watch, from **None** to 8.

Then pick who gets in:

- **Open to Friends**: anyone can join.
- **Private**: friends ask to join, and you accept or decline each one.
- **Invite Friend...**: pick an online friend to invite.

You keep playing while the room is open. During the session, the netplay menu lets you invite another friend, open the room to all friends, or close it. **Remove Guest...** sends someone out. They need a new invite to come back.

### Hidden and Private games

Friends can see the game you host. You can still host one you'd rather keep to yourself. When the game is **Private**, or you have **Online Status** or **Show Now Playing** turned off, only **Invite Friend...** is offered.

The menu tells you what others will see. **Only friends you invite will see this session.** means the session stays hidden from everyone else. If the server can't hide it, the menu says your friends will see the game while you host.

## Joining a session

A friend who is hosting has **Join** or **Spectate** beside their name in your friends list. You can also be invited: "[Friend] invited you to play [Game]", with Dismiss and Join.

Not everyone in a room has to be your friend, and the people in it can see your IP address. Argosy says so and asks before you join. **Always allow** stops it asking.

After that, Argosy walks through:

1. **Matching core**: fetches the required core. If you don't have it installed, it downloads automatically.
2. **Verifying game**: checks whether your copy of the ROM matches the host's (hash comparison).
   - If your ROM matches, it's used directly.
   - If you have the game but a different variant (region or version), a picker lets you choose which copy to use.
   - If you don't have the game at all, Argosy can download it from RomM before launching.
3. **Joining session**: connects to the host.

The join modal shows progress through each step. If a step fails (core unsupported, no matching ROM, connection rejected), the modal shows the error.

## In-session HUD

A HUD in the top-left corner of the emulator shows:

- Game title
- The players, labeled P1, P2 and so on, with their avatars and a tag on the host
- The spectators
- Ping, color-coded:

| Color | Ping |
|-------|------|
| Green | Under 80 ms |
| Yellow | 80 to 199 ms |
| Red | 200 ms and up |

The host also sees the session mode.

If the connection measures poor at the start, Argosy warns you before starting the game: "Connection quality is [rating] ([N]ms ping, [N]ms jitter). Gameplay may be choppy." You can Continue Anyway or Cancel.

## Single-player games and passing the controller

You can host a single-player game too. One person holds the controller and everyone else watches. **Pass Controller** in the netplay menu hands it to a spectator, and asks who when there are several. The host can get it back with **Take Back Controller**.

## In-session restrictions

| Action | Host | Guest |
|--------|------|-------|
| Quick Save hotkey | Allowed | **Blocked** |
| Quick Load | **Blocked** | **Blocked** |
| [Rewind](Rewind) | **Blocked** (silent) | **Blocked** (silent) |
| Fast Forward | **Blocked** (silent) | **Blocked** (silent) |
| Reset | **Blocked** | **Blocked** |
| [Cheats](Cheats) | Auto-disabled at session start | Auto-disabled at session start |

The in-game menu leaves out the save state, disc swap, cheat, reset and speedrun rows during a session.

Cheats return to their previous state after disconnecting. RetroAchievements are paused, and netplay is not offered in hardcore. A guest's save from the session is not kept.

## Disconnects

- **Someone drops mid-session**: Argosy asks whether to keep the session open. Choose **Keep Open** to wait or **Close and End Game** to stop.
- **Server drops**: session resets to idle; connect to the server again to host or join.
- **You suspend the device** (lock screen, switch apps): Argosy ends the session automatically. Guests leave, hosts close the session entirely. Your single-player game state stays loaded so you can resume on your own.

## Requirements

- Every device must reach the Argosy netplay server. If the server is unreachable, you cannot host or join.
- Every device needs a compatible core installed (Argosy auto-downloads missing cores on join).
- A RomM-synced library makes "join without having the ROM" workable; guests without RomM cannot download missing games during join.
