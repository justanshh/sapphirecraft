# SapphireCraft 1.4.3 - preset edits and faster TextureLoops

A clean-room, CPU-only cinematic effects suite for EffectCraft.

- **261** WebAssembly modules
- **268** effects across **12** categories
- **~1,500** named presets
- **65** transitions

## What's fixed

- Moving a control (colour, slider or point) while a named preset is selected now keeps your value. Before, the preset overwrote it on every render, so a colour edit under a named look appeared to do nothing. Switching presets still resets every preset-owned control.

## What's faster

- `S_TextureLoops`: about 1.6x faster at preview sizes and 296 -> 227 ms at 1080p, with no visible change.

## Note on Custom

EffectCraft does not move the sliders when a preset is applied, so switching to **Custom** shows the sliders' values, not the preset's look. This is a host limitation; the preset is applied at render.

## Install

1. Download `SapphireCraft-1.4.3.zip` below.
2. Unzip it.
3. In EffectCraft: **Effect ▸ Install Effect Plug-in Bundle (Folder)…**
4. Select the **`Prism Suite Bundle`** folder - the one that directly contains the `.wasm` files.

If the host reports a module is already installed, delete the old
`prism-*.wasm` files from the plug-ins folder first.

Effects appear in the menu as `S_…`.

## Requirements

- EffectCraft 0.26 or newer (WebAssembly ABI 2)
- CPU only - no GPU required

## Known limits

- Seven time effects need the host `ec.source_at` import and are not in this build: `S_FreezeFrame`, `S_TimeDisplace`, `S_TimeAverage`, `S_TimeSlice`, `S_TimeWarpRGB`, `S_Trails`, `S_TrailsDiffuse`.
- Effects that need a second image input (Z-depth, layer composites, matte matching) or Mocha-style tracking are not included.
- Selecting a preset applies it at render, but the current host does not move the sliders; use **Custom** to keyframe.

## Verify

SHA-256 of `SapphireCraft-1.4.3.zip`:

```
571C1F74DA30386A70B297976A415DD9E487E52746442BA6DE9F6EE59D0ED1F0
```

## License

Freeware. Free for personal and commercial work; no resale, rebrand or redistribution of modified builds. See `LICENSE`.

SapphireCraft is not affiliated with, endorsed by or sponsored by Boris FX.
