# Video and Audio

This page covers video and audio settings for the [Built-in Emulator](Built-in-Emulation). Settings live at **Settings > Built-in Emulator > A/V & Performance**. Each setting has a global value and can be overridden per platform (open the same screen via **Settings > Platforms > [Platform]** for the platform-scoped view).

## Graphics

The **Graphics** rows sit at the top of **A/V & Performance**: **Backend** and **GPU Driver**.

### Backend

**Backend** picks the renderer a built-in core draws with, for example Vulkan or OpenGL. The row appears only with a platform selected, and only for cores that offer a choice of renderer: PPSSPP (PSP), Beetle PSX HW (PlayStation), Azahar (3DS), Mupen64Plus-Next and Parallel N64 (N64), melonDS (DS), ARMSX2 (PS2), Dolphin (GameCube and Wii) and Flycast (Dreamcast). The values use each core's own names for its renderers.

For most of these cores the renderer is one of the core's own options, so a change covers every platform that uses that core, and the row says so. Dolphin and Flycast keep their Backend per platform instead, so GameCube and Wii can each have their own.

Where a core has a Vulkan renderer, Argosy starts it on Vulkan if the device supports Vulkan 1.1. On a device without Vulkan 1.1 the core runs on its non-Vulkan renderer, usually OpenGL, whatever the row is set to.

To change it for a single game, open the game's details, select **Per-Game Settings** from the left-hand menu, and change the **Backend** row. **Inherit** follows the platform's choice, which it shows in brackets.

### GPU Driver

**GPU Driver** picks the Vulkan driver built-in cores load. **System Driver** is the one that ships with your device and is the default. The other choices are custom Vulkan drivers for Adreno GPUs, such as Turnip, which you download once and install from this row.

Custom drivers need an Adreno GPU and the 64-bit Argosy APK. On any other device the row reads **Custom drivers need an Adreno GPU** and stays on the system driver.

The driver can be set at three levels, and the most specific one wins:

- **Everywhere** -- in **A/V & Performance** with no platform selected.
- **Per platform** -- with a platform selected in the header, or from **Settings > Platforms > [Platform] > Built-in A/V & Performance**. A platform override shows the global choice as **Global: ...** underneath, and the reset button returns the platform to it.
- **Per game** -- **Per-Game Settings > GPU Driver** on the game's details. **Inherit** follows the platform.

The row explains itself when a driver choice doesn't apply:

- **Applies when Backend is Vulkan** -- the platform or game is set to a non-Vulkan renderer.
- **Not supported by [core]** -- the core has no Vulkan renderer.
- **ARMSX2 uses the system driver** -- ARMSX2 always runs on the device's own driver, so custom drivers never apply to PS2.
- **Missing Driver (System in Use)** -- the driver you picked is no longer installed, so the system driver runs until you pick another.

### Getting Turnip drivers

**Settings > GPU Drivers** shows your device's GPU and the driver Argosy recommends for it, then lists the driver sources: Mr. Purple Turnip, StevenMX Turnip, GameHub Adreno 8xx and KIMCHI Turnip. Open a source to see its releases and download one. Downloaded files are saved to the `drivers` folder in your device's `Download` folder and listed under **Downloaded**.

A downloaded driver still has to be installed before a core can use it. Open any **GPU Driver** row: its list ends with an **Install [file]** entry for each downloaded driver package that isn't installed yet. Picking one installs it and selects it, and from then on it appears in every GPU Driver list by name. A driver `.zip` you got elsewhere works the same way once it is in `Download/drivers`.

## Shader presets

- **Default** -- no shader; the emulator's native output.
- **CRT** -- scanlines and curvature for an old-TV look.
- **LCD** -- pixel grid for a handheld-screen look.
- **Sharp** -- nearest-neighbor, emphasizes clean pixel edges.
- **Custom** -- opens the shader chain editor. See [Custom Shader Chain](Custom-Shader-Chain) for the catalog and how to stack passes.

## Filter

Texture filtering applied to the emulator output:

- **Auto** -- lets the core pick.
- **Nearest** -- crisp pixels, no smoothing.
- **Bilinear** -- smooth interpolation.

## Aspect ratio

- **Core Provided** -- the core's native aspect ratio (recommended for authenticity).
- **4:3** -- forces classic CRT aspect.
- **16:9** -- widescreen stretch.
- **Integer** -- snaps to whole-pixel multiples of the native resolution for pixel-perfect scaling.
- **Stretch** -- fills the viewport regardless of aspect.

## Rotation

Auto, 0, 90, 180, or 270 degrees. Useful for vertical arcade boards and Virtual Boy.

## Overscan crop

Trims the black or garbage edges older consoles produced around the visible image. Cycle until the bad edges are gone.

## Frame and Black Frame Insertion

**Frame** toggles a decorative frame around the emulator viewport; opening the frame config lets you pick the asset. When you browse frames in-game, any asset that isn't installed yet can be downloaded on the spot with X. **Black Frame Insertion** (available on 120Hz+ displays) inserts a black frame between rendered frames to reduce motion blur.

## Immersion mode

**Immersion mode** fills the empty bars beside the game with a blurred, dimmed copy of the game picture, so the screen has no black edges. It is off by default. Like the other rows here it can be set globally or per platform, and the in-game settings overlay has the same switch.

A frame takes the same space, so Immersion mode is off while a **Frame** is set, and its row in Settings is locked. Set **Frame** to **None** to use it.

## Fast-forward speed

Multiplier for the Fast Forward hotkey: 2x, 4x, or 8x. See [Hotkeys](Hotkeys) for the binding.

## Low Latency Audio

Enabled by default. Routes audio through Android's low-latency path so input-to-sound delay stays small. Turn this off only if you are troubleshooting audio glitches or popping -- on some devices the low-latency path has buffer issues that the standard path doesn't.

## Audio Latency

Sets the size of the audio buffer. **Auto** sizes it from the core's frame timing; the other values fix it at 32 to 256 ms, in 16 ms steps. A change applies to a running game straight away.

## Skip Duplicate Frames

When the emulator's native refresh rate doesn't divide evenly into your display's refresh rate, frames can be repeated to fill the gap. Skipping those duplicates keeps audio tempo closer to the emulator's intended timing, at the cost of occasional visible stutter. Most users should leave this off; enable it only if audio sounds pitched or wobbly.
