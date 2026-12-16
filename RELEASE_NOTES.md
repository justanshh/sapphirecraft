# SapphireCraft 1.4.2 — transparency fix

A clean-room, CPU-only cinematic effects suite for EffectCraft.

- **261** WebAssembly modules
- **268** effects across **12** categories
- **~1,500** named presets
- **65** transitions

## What's fixed

Effects applied to a text layer, a feathered matte or any source with an alpha
channel no longer paint over the whole frame.

- The `S_Texture*` family now stays inside the layer's alpha (the default
  **Copy From Input** opacity behaviour).
- `S_Gradient`, `S_GradientMulti`, `S_Grid`, `S_Caustics`, `S_Clouds`,
  `S_HalfToneRings`, `S_Etching`, `S_Crosshatch`, `S_TextureTiles` and
  `S_TextureWeave` now write premultiplied colour, so soft edges no longer halo
  around text.

Opaque layers render exactly as before.

## Install

1. Download `SapphireCraft-1.4.2.zip` below.
2. Unzip it.
3. In EffectCraft: **Effect ▸ Install Effect Plug-in Bundle (Folder)…**
4. Select the **`Prism Suite Bundle`** folder — the one that directly contains the `.wasm` files.

If the host reports a module is already installed, delete the old
`prism-*.wasm` files from the plug-ins folder first.

Effects appear in the menu as `S_…`.

## Requirements

- EffectCraft 0.26 or newer (WebAssembly ABI 2)
- CPU only — no GPU required

## Known limits

- Seven time effects need the host `ec.source_at` import and are not in this build: `S_FreezeFrame`, `S_TimeDisplace`, `S_TimeAverage`, `S_TimeSlice`, `S_TimeWarpRGB`, `S_Trails`, `S_TrailsDiffuse`.
- Effects that need a second image input (Z-depth, layer composites, matte matching) or Mocha-style tracking are not included.
- Selecting a preset applies it at render, but the current host does not move the sliders; use **Custom** to keyframe.

## Verify

SHA-256 of `SapphireCraft-1.4.2.zip`:

```
9396449C65CB7967C88E15D8241AEFF07ED9D30D58F62979FEB066621C498FF0
```

## License

Freeware. Free for personal and commercial work; no resale, rebrand or redistribution of modified builds. See `LICENSE`.

SapphireCraft is not affiliated with, endorsed by or sponsored by Boris FX.
