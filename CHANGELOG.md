# Changelog

## 1.4.3 — 16 December 2026

**Fixed**

- Moving a control (colour, slider or point) while a named preset is selected now keeps your value. Before, the preset overwrote it on every render, so a colour edit under a named look appeared to do nothing. Switching presets still resets every preset-owned control, so a new look can never inherit the previous one.

**Faster**

- `S_TextureLoops` ring pattern now uses a lookup table: about 1.6× faster at preview sizes (36 → 22 ms at 640×360) and 296 → 227 ms at 1080p, with no visible change (maximum per-channel difference below 0.0001).

**Note**

- EffectCraft does not move the sliders when a preset is applied, so switching to **Custom** shows the sliders' values, not the preset's look. This is a host limitation; the preset is applied at render.

**Package**

- Install bundle: `SapphireCraft-1.4.3.zip` (`Prism Suite Bundle/`).

## 1.4.2 — 16 December 2026

Bug-fix release for layers with transparency: text layers, feathered mattes and
sources with an alpha channel.

**Fixed**

- The `S_Texture*` family (TextureLoops, TextureCells, TexturePlasma, TextureFolded, TextureMicro, TextureMoire, TextureNeurons, TextureNoiseEmboss, TextureNoisePaint, TextureRidges, TextureSpots, TextureChromaSpiral) painted the whole frame when applied to a text layer or any layer with transparency. They now stay inside the layer's alpha, matching the default **Copy From Input** opacity behaviour.
- Premultiplied output for `S_Gradient`, `S_GradientMulti`, `S_Grid`, `S_Caustics`, `S_Clouds`, `S_HalfToneRings`, `S_Etching`, `S_Crosshatch`, `S_TextureTiles` and `S_TextureWeave`: soft edges no longer carry full-brightness colour, removing halos around text and feathered mattes.

**Package**

- Install bundle: `SapphireCraft-1.4.2.zip` (`Prism Suite Bundle/`).

## 1.4.1 — 16 December 2026

First public release.

**Package**

- 261 WebAssembly modules for EffectCraft (ABI 2).
- 268 effects across 12 categories, ~1,500 named presets and 65 transitions.
- Install bundle: `SapphireCraft-1.4.1.zip` (`Prism Suite Bundle/`).
- Clean-room build: no Boris FX code, presets, assets or parameter values.

**Preset ownership**

- Selecting a named preset now sets every control that preset mentions — or the control's default when the preset does not mention it. A newly selected preset can no longer inherit the previous look.
- The `RGB Shake` preset now renders its own RGB Split (6) instead of relying on a stored value.
- Mix and Blur Res stay live: a preset only owns the controls it lists, so master opacity and blur resolution can still be keyframed.
- Trade-off: keyframing a preset-owned control needs **Custom**. Use `Custom` for animation and a named preset for a fixed look.

**Host note**

- EffectCraft does not yet move sliders when a preset is selected; the preset is applied at render. Applying a preset to the controls in one undo step needs a small host patch.

**Fixed**

- Preset switches inheriting a previous look's values (for example, Rotation staying after switching presets).
- Neutral BlurMoCurves returning immediately at Z Dist 100 / Rotate 0 / Shift 0 instead of doing needless work.

## Earlier builds

Versions 1.0–1.4 were internal builds. Their changes are documented in the development repository history.
