# Install SapphireCraft

## Requirements

- **EffectCraft 0.26 or newer** with WebAssembly ABI 2 support.
- Windows is the tested platform; the modules are portable WebAssembly.
- About 7 MB of disk space.

## Install

1. Download **`SapphireCraft-1.4.2.zip`** from [Releases](https://github.com/justanshh/sapphirecraft/releases/latest).
2. Unzip it. You get a **`Prism Suite Bundle`** folder containing 261 `prism-*.wasm` files.
3. In EffectCraft, choose **Effect ▸ Install Effect Plug-in Bundle (Folder)…**
4. Select the **`Prism Suite Bundle`** folder — the one that directly contains the `.wasm` files.
5. The effects appear in the Effect menu as `S_…`.

Do not rename the `.wasm` files. The host identifies each module by its internal key.

## Upgrade

1. Quit EffectCraft.
2. If the installer reports that a module is already installed, delete the old `prism-*.wasm` files from the plug-ins folder (or just the module it names).
3. Install the new bundle the same way.

Presets saved in projects refer to control names, so they keep working unless a control was renamed — see [CHANGELOG.md](CHANGELOG.md).

## Uninstall

1. Quit EffectCraft.
2. Delete `prism-*.wasm` from the plug-ins folder.
   - Windows default: `%APPDATA%\EffectCraft\Plug-ins`
3. Delete the `Prism Suite Bundle` folder.

## Troubleshooting

### "Already installed"

The host refuses to overwrite an existing module. Delete the old `prism-*.wasm` files (or the specific one named in the message) and install again.

### Effects do not appear

- Make sure the folder you selected directly contains the `.wasm` files, not a parent folder.
- Confirm EffectCraft 0.26 or newer.
- Restart the host after installing.

### Sliders do not move when I choose a preset

Expected in the current host. A preset sets the render values, but EffectCraft has no manifest-level preset support yet, so the controls do not update. Use **Custom** to keyframe a control.

### A time effect is missing

Seven time effects need the host `ec.source_at` import and are not included yet: `S_FreezeFrame`, `S_TimeDisplace`, `S_TimeAverage`, `S_TimeSlice`, `S_TimeWarpRGB`, `S_Trails`, `S_TrailsDiffuse`. They will ship when the host exposes it.

### A module fails to load

Note the file name and your EffectCraft version, then open an [issue](https://github.com/justanshh/sapphirecraft/issues).
