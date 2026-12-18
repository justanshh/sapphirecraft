<p align="center">
  <img src="media/banner.webp" alt="SapphireCraft — 261 modules, 268 effects, 12 categories, ~1,500 presets, 65 transitions">
</p>

# SapphireCraft

**A clean-room, CPU-only cinematic effects suite for [EffectCraft](https://effectcraft.studio).**

261 ship modules · 268 effects · 12 categories · ~1,500 named presets · 65 transitions

[**Download the latest release**](https://github.com/justanshh/sapphirecraft/releases/latest) · [Install guide](INSTALL.md) · [All effects](docs/effects.md) · [Changelog](CHANGELOG.md)

Languages: **English** · [简体中文](README.zh-CN.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [日本語](README.ja.md) · [العربية](README.ar.md)

---

SapphireCraft brings the cinematic looks editors reach for — bloom, light rays, aurora, glint, film damage, grain, wipes — to EffectCraft as standalone WebAssembly modules. It runs on the CPU you already have, installs in one step, and gives every effect named presets plus a fully editable **Custom** mode.

No GPU. No scripts. No external assets. No Boris FX code, presets or assets.

## What's inside

| | |
| ---: | --- |
| **261** | ship modules |
| **268** | effects across 12 categories |
| **~1,500** | named presets |
| **65** | transitions |
| **0** | GPU required |

- Every effect is its own `.wasm` module (WebAssembly ABI 2), with named presets and a full slider set.
- Names start with `S_`, so the whole suite groups together in the effect menu.
- Effects are added on **Custom**, so they start at neutral defaults instead of the first named look.
- Time-varying effects (shake, flicker, film damage, light sweeps) animate while you scrub.
- Conservative memory use and reduced-resolution stages keep previews responsive on CPU.

261 of the 268 effects ship in this build. The other seven are time effects waiting on a host import — see [Known limits](#known-limits).

## Categories

| Category | Effects |
| --- | ---: |
| Adjust | 8 |
| Blur & Sharpen | 19 |
| Color Correction | 15 |
| Composite | 1 |
| Distort | 38 |
| Generate | 27 |
| Keying | 4 |
| Light | 25 |
| Render | 3 |
| Stylize | 53 |
| Time | 10 |
| Transition | 65 |
| **Total** | **268** |

See **[docs/effects.md](docs/effects.md)** for every effect and what it does.

## Install

1. Download **`SapphireCraft-1.4.3.zip`** from [Releases](https://github.com/justanshh/sapphirecraft/releases/latest).
2. Unzip it.
3. In EffectCraft, choose **Effect ▸ Install Effect Plug-in Bundle (Folder)…**
4. Select the **`Prism Suite Bundle`** folder — the one that directly contains the `.wasm` files.

The effects appear in the Effect menu as `S_…`. See **[INSTALL.md](INSTALL.md)** for upgrades, uninstall and troubleshooting.

## Presets and Custom

Every effect ships five to eight named looks, plus **Custom** for the full control set.

Selecting a preset applies its values at render time. The current EffectCraft host does not move the sliders when a preset is selected — that is a host limitation, not a missing control. To keyframe a control, use **Custom**; a named preset owns the controls it mentions.

## Requirements

- **EffectCraft 0.26 or newer** with WebAssembly ABI 2 support.
- **CPU only** — no GPU, CUDA or Metal required.
- Windows is the tested platform; the modules themselves are portable WebAssembly.

### Known limits

- Seven time effects need the host `ec.source_at` import and are not in this build: `S_FreezeFrame`, `S_TimeDisplace`, `S_TimeAverage`, `S_TimeSlice`, `S_TimeWarpRGB`, `S_Trails`, `S_TrailsDiffuse`.
- Effects that need a second image input (Z-depth, layer composites, matte matching) or Mocha-style tracking are not included.
- Preset selection does not move the sliders yet (host limitation).
- These are clean-room approximations built from public behavior descriptions, not copies of any commercial product.

## Clean-room

SapphireCraft is an independent implementation. It contains no Boris FX / Sapphire code, presets, parameter values, assets, thumbnails or decompiled binaries. It was built from public behavior descriptions and original code.

**SapphireCraft is not affiliated with, endorsed by or sponsored by Boris FX.**

## Feedback

Open an [issue](https://github.com/justanshh/sapphirecraft/issues) with:

- your EffectCraft version and OS,
- the effect name and preset (or the Custom settings),
- what you expected and what happened, plus a frame or short clip if you can.

## License

SapphireCraft is **freeware**: free to download and use for personal and commercial work. You may not sell, rebrand or redistribute modified builds. See [LICENSE](LICENSE).

---

Made by **Prism Studio**.
