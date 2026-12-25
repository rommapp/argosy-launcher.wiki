# BIOS

Some platforms need proprietary BIOS files to boot. Argosy syncs BIOS from your RomM server or imports it from your game folder, stores it locally, and copies it into emulators' BIOS folders so games can boot.

## How it works

When you sync your library, RomM returns firmware metadata (filename, size, hash) for each platform alongside the game list. Argosy uses that metadata to show which BIOS files are available for your platforms and lets you download them on demand.

Every platform your server holds firmware for is listed, including platforms you have turned game sync off for. Bulk download still covers only the platforms you sync; anything else is offered rather than fetched, so a large library you keep untracked does not pull its BIOS unasked.

## Downloading BIOS

Go to **Settings > BIOS Files**. You'll see:

- A summary card with totals ("N of M BIOS files downloaded") and top-level **Download** and **Distribute** actions. The download button counts the files still missing, and reads **Redownload** once you have them all.
- A per-platform list showing "downloaded / total" counts. Platforms with all files present get a green checkmark; incomplete ones show a memory-chip icon.
- Expanding a platform reveals the individual firmware files -- name, size, and whether each one is downloaded.

Tap **Download** (global or per-platform) to fetch BIOS from your RomM server. Files are verified against the RomM-reported MD5 hash; a mismatched download is discarded and retried.

Firmware removed from your RomM server drops off this list at the next library sync, and so does firmware RomM reports as missing from its folder. A file you already downloaded stays on your device and in the list while RomM reports it missing, so a short outage on the server doesn't take it away.

## BIOS files on this device

Argosy can also import BIOS files you already have, with or without a RomM server. Select **Find BIOS Files on This Device** in **Settings > BIOS Files**. The same search runs after every scan for games (see [RomM-less Mode](RomM-less-Mode)).

Argosy looks in three places inside your game folder:

| Where | What is imported |
|-------|------------------|
| A `bios` folder in the game folder | Files the built-in emulator needs, recognised by name or by checksum |
| A `bios` folder in each platform's folder | The same. For PS2, any file in this folder |
| Loose files in each platform's folder | Only files whose name and checksum both match a BIOS the built-in emulator needs |

Files are copied, never moved, so the originals stay where you put them. Imported files show **From this device** in the list and go straight into the built-in emulator. A file with the right name but different contents is not used; Argosy names it as a different version than the built-in emulator reads.

When RomM has the same file:

- A copy you already downloaded from RomM is kept, and the file on the device is ignored.
- A RomM copy you have not downloaded is replaced by the file on the device, unless RomM's copy is the known good version and the device's file differs from it.
- A file you removed in Settings is not imported again.

## Distributing BIOS to emulators

Once downloaded, BIOS has to be placed where each emulator looks for it:

- **Built-in emulator** -- Argosy copies required BIOS into the built-in libretro system directory every time you launch a game. You don't have to do anything.
- **External emulators that scan a BIOS folder** (e.g. RetroArch) -- tap **Distribute** in Settings > BIOS Files. Argosy writes BIOS into each emulator's known folder path; the emulator picks them up the next time it scans. Filename mapping is handled automatically (RetroArch, for example, expects specific names and Argosy maps them by hash). RetroArch gets BIOS for every platform that launches with it, and the built-in emulator is skipped while it is turned off.
- **Before an external launch** -- from v3.5.0, Argosy also places any missing BIOS for the game's platform into the emulator's folder right before it launches, so you don't have to remember to Distribute first.
- **External emulators that import BIOS through their own UI** (NetherSX2 is the common example -- see [NetherSX2 BIOS Troubleshooting](NetherSX2-BIOS-Troubleshooting)) -- Argosy cannot inject files into these apps. You need to point them at the Argosy BIOS folder from inside that emulator's own import flow.

## Original Xbox (hakuX)

hakuX 1.2 and newer boot games without a BIOS, MCPX ROM or hard disk image. Two files are optional:

| File | What it is |
|------|------------|
| `Complex_4627.bin` | Flash ROM / BIOS. Also ships as `Complex_4627v1.03.bin` |
| `mcpx_1.0.bin` | Xbox MCPX boot ROM |

hakuX reads them only to re-sign saves you copy over from a real console. They appear in Settings > BIOS Files under the Xbox platform and download from RomM like any other firmware.

Argosy no longer downloads `xbox_hdd.qcow2`, and removes any copy from its BIOS folders to free the space. The file on your RomM server is left alone.

## PS3 (aPS3e)

PS3 needs one file, `PS3UPDAT.PUP`, the system software update Sony publishes. Commercial games will not run without it.

It appears in Settings > BIOS Files under the PS3 platform and downloads from RomM like any other firmware.

**Distribute cannot reach aPS3e either.** The emulator unpacks the update into its own storage rather than reading the file where it sits, so it has to be imported from inside aPS3e. Set a BIOS download location you can browse to, then use aPS3e's firmware installer and select the file from there.

## PS2 (built-in ARMSX2)

The built-in PS2 core, ARMSX2, needs a PS2 BIOS. Upload it to RomM under the PS2 platform and download it from **Settings > BIOS Files** like any other firmware.

You don't have to place it. Every time you launch a PS2 game in the built-in core, Argosy copies the PS2 BIOS files you have downloaded into the core's own `pcsx2/bios` folder. ARMSX2 recognises a BIOS by its contents, so the file name doesn't matter; keep whatever name RomM has.

If that folder is still empty at launch, Argosy stops and shows "Missing BIOS for ps2. Install it in Settings before launching." Download the BIOS in Settings > BIOS Files and launch again.

Standalone PS2 emulators are different. NetherSX2 imports its BIOS through its own setup; see [NetherSX2 BIOS Troubleshooting](NetherSX2-BIOS-Troubleshooting).

## Switch (Eden)

Switch games need your console's `prod.keys` and a firmware dump. Upload both to RomM under the Switch platform, the firmware as a `.zip` or as its loose `.nca` files. They appear in Settings > BIOS Files and download like any other firmware. With no firmware `.zip` downloaded, Argosy installs the loose `.nca` files once every one your server lists is on the device.

**Distribute** installs them into Eden: the keys go into Eden's `keys` folder and the firmware is unpacked into its system storage. If Eden is not installed, they go to Eden Duo instead. Argosy checks the keys against the firmware first; when they don't match, it shows "Keys don't match this firmware" and installs nothing.

Eden NX2 and the other Switch emulators are not covered. Install keys and firmware from inside those emulators.

## Neo Geo CD

The built-in NeoCD core needs the Neo Geo CD BIOS. Upload it to RomM under the Neo Geo CD platform and download it from **Settings > BIOS Files**. Argosy places each file in the `neocd` folder of the built-in system directory, where NeoCD looks for it. NeoCD accepts `neocd_f.rom`, `neocd_sf.rom`, `front-sp1.bin`, `neocd_t.rom`, `neocd_st.rom`, `top-sp1.bin`, `neocd_z.rom`, `neocd_sz.rom`, `neocd.bin`, `ng-lo.rom`, `000-lo.lo` and `uni-bioscd.rom`.

With none of them on the device, Neo Geo CD games start in FBNeo instead.

## NAOMI, NAOMI 2 and Atomiswave

These arcade boards run on Flycast. Their BIOS romsets (`naomi.zip`, `naomi2.zip`, `awbios.zip` and the game-specific ones such as `hod2bios.zip`, `f355bios.zip`, `f355dlx.zip` and `airlbios.zip`) go in the `dc` folder, and Argosy puts them there for the built-in core and for RetroArch.

## Where BIOS is stored

By default, downloaded BIOS lives in Argosy's internal app directory, which is private to Argosy and not visible to other apps. That is fine for the built-in emulator and for emulators that accept a distributed copy.

If you use an emulator that imports BIOS through its own UI, change **Settings > BIOS Files > BIOS Directory** to a location that emulator can read (typically shared external storage). Argosy migrates existing downloads to the new location and future downloads land there. You can then point the other emulator at that directory from its import flow.

## Platforms that need BIOS in the built-in emulator

BIOS is required for cores covering these platforms:

- **PlayStation** (PS1) -- for Beetle PSX HW, the default core. Without `scph5500.bin`, `scph5501.bin` or `scph5502.bin`, games start in PCSX ReARMed instead (see [Built-in Emulation](Built-in-Emulation#per-platform-cores)).
- **PlayStation 2** -- see [PS2 (built-in ARMSX2)](#ps2-built-in-armsx2) above
- **Nintendo DS**
- **Game Boy Advance**
- **Atari 5200**, **Atari 7800**, **Atari Lynx**
- **Intellivision**
- **3DO**
- **Odyssey (Magnavox)**
- **Amiga**, **Amiga CD32**, **CDTV**
- **Channel F**
- **Pokemon mini**
- **PC-FX**
- **Philips CD-i**

CD-i is the one platform whose core does not read the system root: SAME CDi looks for its romsets in `same_cdi/bios/` (`cdimono1.zip` required, `cdimono2.zip` and `cdibios.zip` optional). Argosy distributes them there for you.

The per-platform BIOS page in Settings is the authoritative list of exactly which files each platform needs and whether you currently have them.

## Obtaining BIOS

BIOS files are proprietary firmware. Argosy does not bundle or redistribute them; obtain them legally (e.g. dumped from hardware you own) and upload them to your RomM server, where Argosy can then sync them to the device, or put them in a `bios` folder in your game folder (see [BIOS files on this device](#bios-files-on-this-device)).
