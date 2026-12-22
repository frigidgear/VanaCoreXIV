# VanaCoreXIV

Dalamud control panel for Final Fantasy XIV inspired by the spirit of FFXI’s VanaCore — built for **FFXIV + Dalamud**, not a 1:1 port.

**Current version: 1.21.0.0**

## What it does

- **Camera** — optional FOV / zoom unlock (off by default; safe when disabled)
- **UI scale** — chat line height, selection/dialog scale, nameplates
- **UI theme** — per-group chrome tint (panels/frames) + independent text tint; disable restores colors without hiding HUD
- **Game config (live)** — system graphics options, including upscale type modes and native DoF where the client allows
- **Upscale / GPU** — display vs game scale style controls, resolution helpers, disk detection for FSR/DLSS/OptiScaler/ReShade files; does not force exclusive fullscreen
- **Presets** — save / load / built-in presets
- **ReShade bridge (optional)** — in-plugin sliders that map to common `.fx` uniform names when ReShade + `VanaCoreBridge.addon64` are installed
- **Effects / tools** — VFX path tools and pack detection helpers; not a Penumbra replacement

## What it is not

- Not a full ReShade / GShade / OptiScaler installer  
- Not Penumbra, TexTools, EasyEyes, or VFXEditor  
- Not NVIDIA DLSS “in the DLL” — upscaling follows what the game/driver stack actually supports  
- Deep particle glow / FFXI-style zone gates remain limited on FFXIV without separate assets or deeper hooks  

## Install (Dalamud plugin)

1. Add this custom repo URL in Dalamud (Experimental → plugin repositories), **or** install from a release zip:

   `https://raw.githubusercontent.com/frigidgear/VanaCoreXIV/main/repo/pluginmaster.json`

2. Install / update **VanaCoreXIV** from the Plugin Installer.  
3. Command: `/vanacore`

Release zip must contain only:

- `VanaCoreXIV.dll`
- `VanaCoreXIV.json`

## Optional: ReShade bridge

1. Download **VanaCoreXIV_ReShadeDefaults.zip** from the [Releases](https://github.com/frigidgear/VanaCoreXIV/releases) page (separate asset — not the Dalamud zip).  
2. Place `VanaCoreBridge.addon64` next to `ffxiv_dx11.exe`.  
3. Place `VanaCoreDriver.fx` (and any extra shaders you use) in `game\reshade-shaders\Shaders\`.  
4. Do **not** put `.addon64` inside the Dalamud plugin zip.

## Notes

- Prefer **borderless windowed** when using custom scale/resolution-style options.  
- If an upscale mode blanks chat/UI text on your client, leave it off and use a safe mode.  
- Third-party injectors (ReShade, OptiScaler, etc.) are at your own risk regarding stability and ToS.

## Credits

Built for personal/community use with Dalamud. Not affiliated with Square Enix.
