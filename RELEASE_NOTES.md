# SapphireCraft 1.4.1 — first public release

A clean-room, CPU-only cinematic effects suite for EffectCraft.

- **261** WebAssembly modules
- **268** effects across **12** categories
- **~1,500** named presets
- **65** transitions

## Install

1. Download `SapphireCraft-1.4.1.zip` below.
2. Unzip it.
3. In EffectCraft: **Effect ▸ Install Effect Plug-in Bundle (Folder)…**
4. Select the **`Prism Suite Bundle`** folder — the one that directly contains the `.wasm` files.

Effects appear in the menu as `S_…`.

## Requirements

- EffectCraft 0.26 or newer (WebAssembly ABI 2)
- CPU only — no GPU required

## Known limits

- Seven time effects need the host `ec.source_at` import and are not in this build: `S_FreezeFrame`, `S_TimeDisplace`, `S_TimeAverage`, `S_TimeSlice`, `S_TimeWarpRGB`, `S_Trails`, `S_TrailsDiffuse`.
- Effects that need a second image input (Z-depth, layer composites, matte matching) or Mocha-style tracking are not included.
- Selecting a preset applies it at render, but the current host does not move the sliders; use **Custom** to keyframe.

## Verify

SHA-256 of `SapphireCraft-1.4.1.zip`:

```
7E4DD06CFD14834110A87ED0577F7783FB92DFB237FC378E32ACD51CB6267FF3
```

## License

Freeware. Free for personal and commercial work; no resale, rebrand or redistribution of modified builds. See `LICENSE`.

SapphireCraft is not affiliated with, endorsed by or sponsored by Boris FX.
