# Custom Shader Chain

Setting the shader preset to **Custom** unlocks the shader chain editor -- a stack of shader passes applied in order, each with tunable parameters. Access it through **Settings > Built-in Emulator > A/V & Performance > Shader > Custom** (or tap Filter when Custom is selected).

This is a deeper dive than the preset picker on [Video](Video); use it when one of the named presets isn't enough.

## Adding shaders

**Add shader** opens the picker. It lists:

- **Argosy's own shaders**, grouped by look: CRT, Handheld, Scaling, Scanlines, Sharpening, Anti-aliasing and Other.
- **Shader library** -- every preset in RetroArch's GLSL shader collection, one row per category (crt, handheld, xbrz, ntsc and so on). Open a category to see its presets; LB/RB jumps between its subfolders.
- **Your sources** -- shader repositories you add from GitHub, and **Import file**.

Library and source presets download the first time you add them, along with every file they need, and stay on the device after that. The picker keeps working offline from the last list it fetched.

### GitHub sources

**Add from GitHub** takes a repository address, such as `github.com/libretro/slang-shaders`. Add `/tree/<branch>/<folder>` to list one branch or folder. The repository shows up as one row under **Your sources**, with its folders as sections. Press X on a source to remove it; presets you already downloaded stay installed.

### Import file

**Import file** (in Settings) picks a file from storage:

- a `.zip` of shaders, unpacked into its own folder
- a `.glslp` or `.slangp` preset, copied with every shader and texture it references. If any are missing, nothing is imported and the missing files are listed.
- a single `.glsl` or `.slang` shader

### GLSL and slang

Argosy runs RetroArch's GLSL presets (`.glslp`) and its newer slang presets (`.slangp`), including multi-pass chains, lookup textures, frame history and feedback. Slang presets compile the first time you use them, which can take several seconds for large chains like CRT Royale; the game keeps running on its current shader until the new one is ready, and later launches load it instantly.

A few presets use shader features phone GPUs reject, and fall back to no shader. Known examples: crt-hyllian, xbr-lv2 and crt-guest-dr-venom. Slang presets need OpenGL ES 3.

## Building a chain

- **Add shader** -- picks from the list above.
- **Reorder** -- drag to change pass order. Order matters: an upscaler before a CRT produces a different look than the reverse.
- **Remove** -- drops a pass from the chain.
- **Live preview** -- the editor shows a sample frame so you can see the effect as you tune.

## Parameters

Many shaders expose parameters (brightness, curvature, scanline intensity, sharpness weights, etc.). Select a shader in your chain to reveal its parameter list; adjust values with the controller or touch.

## Motion

Custom GLSL shaders can read the device's motion sensors through the same uniforms RetroArch uses. Argosy defines `_HAS_SENSOR_UNIFORMS` in every pass, so a shader can declare these inside `#ifdef _HAS_SENSOR_UNIFORMS`:

| Uniform | Value |
|---------|-------|
| `vec3 Gyroscope` | Rotation rate in radians per second |
| `vec3 Accelerometer` | Acceleration in g, gravity included, so a device lying flat reads about (0, 0, 1) |
| `vec3 AccelerometerRest` | The accelerometer reading captured shortly after the sensors start or the game resumes, to measure tilt from how you were holding it. Zero until it is captured |

Axes follow the screen's orientation. The sensors run only while a shader in the chain uses one of these uniforms and the game is in front, and read zero when the device has no sensor.

## Performance

Each pass costs GPU time. A long chain on a demanding system (PS1, N64, PSP) may drop frames. If performance suffers, trim passes or swap expensive CRT variants (CRT Lottes) for lightweight ones (CRT Lottes Fast, zFast CRT).

Custom chains are saved globally but can be overridden per platform -- e.g. keep a heavy CRT chain for NES and a lightweight one for N64.
