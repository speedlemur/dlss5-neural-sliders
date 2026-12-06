# DLSS 5 Neural Sliders (`renodx-dlss5sliders.addon64`)

A ReShade addon that adds 6 live in-game sliders and quick presets for NVIDIA DLSS 5 (`nvngx_dlssnr.dll`, Preset A & Preset B) at **0.00 ms steady-state GPU overhead**.

> **Recommended:** Install and keep this addon updated automatically via **[RHI (ReShade HDR Installer)](https://github.com/RankFTW/RHI)**, or grab `renodx-dlss5sliders.addon64` directly from [**Releases**](../../releases/latest).

## What it does

- **6 live neural sliders** (0–200%, `100%` = NVIDIA default):
  - **Lighting Boost** — direct/added lighting and reflections
  - **Local Shadows** — contact ambient occlusion and local shadowing
  - **Tone Compression** — dynamic-range compression (`0%` punchier contrast, `200%` flatter/softer)
  - **Detail** — local texture/skin detail and dark-crease sharpening
  - **Coolness** — cools warm and well-lit areas
  - **Warmness** — warms cool and shadowed areas
- **Compare toggle:** `Raw Input` (vanilla game, no DLSS 5) / `Active` (your sliders) / `NVIDIA Default`
- **Quick Presets:** `AO Only`, `Purist`, `Balanced`, `Enthusiast`, `Default`, `Deep Fried`
- **Zero steady-state cost:** Only uploads patched weights when you move a slider or toggle Compare.
- **No NVIDIA weights redistributed:** Patches `nvngx_dlssnr.dll`'s weights in memory at runtime after verifying the original weight hash.

## Requirements & Compatibility

- **ReShade with full add-on support** (64-bit)
- **NVIDIA DLSS 5 (`nvngx_dlssnr.dll` v310.9.16)** — Preset A & Preset B supported
- **Works alongside:**
  - Any RenoDX HDR game mod (uses no shader, swapchain, or pipeline hooks)
  - DLSS 5 injectors including ShortFuse (`renodx-dlss`), LeCram (`renodx-dlss5`), and GITC-Uplift
- **APIs:**
  - Native **D3D12**
  - **D3D9 / D3D10 / D3D11 / OpenGL** games using a D3D12-bridged DLSS 5 injector
  - Native **Vulkan** (experimental / untested)

## Installation

### Recommended: RHI (ReShade HDR Installer)

Use **[RHI (ReShade HDR Installer)](https://github.com/RankFTW/RHI)** to install and manage ReShade, DLSS 5, and `renodx-dlss5sliders.addon64` automatically.

### Manual Installation

1. Install **ReShade (with full add-on support)** for your game and set up your DLSS 5 injector + `nvngx_dlssnr.dll` (`310.9.16`) as usual.
2. Download `renodx-dlss5sliders.addon64` from [Releases](../../releases/latest) and place it next to your game executable (the same folder as ReShade).
3. Launch the game, open ReShade, and open the **DLSS 5 Neural Sliders** tab.

## Usage Notes

- Keep NVIDIA's **Local Tone** and **Local Structure** at `100%` (default), and leave **Auto Skin Mask** off unless you specifically want to lower **Skin Structure** on faces separately.
- Slider percentages behave differently between **Preset A** and **Preset B** — tune them separately when switching presets.
- Pushing **Lighting Boost** or **Local Shadows** above ~`120%` can break the image.
- If the status line shows `Unsupported DLSS 5 weights hash`, your `nvngx_dlssnr.dll` is a different version than `310.9.16` and the addon will safely pass through vanilla DLSS 5 untouched.

---

*NVIDIA, DLSS, and related trademarks belong to NVIDIA Corporation.*
