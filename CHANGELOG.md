# Changelog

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
