<h1 align="center">Genarts Sapphire - VFX Plugin Suite for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-6f42c1?style=flat&labelColor=161b22" alt="Release v1.0"></p>

<p align="center"><i>Genarts Sapphire - lens flare plugin, glow effects, stylized transitions, compositing effects</i></p>

<p align="center"><img src="./assets/cover.png" alt="Genarts Sapphire on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Launch the Installer</h2>

<p align="center">
  <a href="https://davidmittal.github.io/genarts-sapphire/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added Prism Blur, a new effect under the Blur and Sharpen category that splits highlights into spectral color bands.
* Fixed a crash when stacking Lens Flare 3D over footage with non-square pixel aspect ratios in After Effects 2025.
* Improved GPU render throughput on NVIDIA cards by roughly 18 percent for multi-layer Glow and Rays presets.
* Removed the legacy 32-bit installer and the deprecated Sapphire_Old preset folder from the default install path.
* Updated the OFX host bridge to support the revised parameter API in DaVinci Resolve 20.1 and Fusion 20.
​
## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Prism Blur effect, faster GPU glow, Resolve 20.1 host bridge |
| 2026.1 | 2025-11-04 | Preset search in Effect Builder, flare light position keyframes |
| 2025.3 | 2025-08-19 | Transition browser panel, color space fixes, 12 new presets |
| 2025.2 | 2025-05-27 | Speed fixes for Rays, builder UI refresh, installer cleanup |
| 2025.1 | 2025-02-13 | HDR timeline support, rewrite of Glow Kernel, crash fixes |

## Core features

* Lens flare generation with 3D light placement, occlusion and streak controls.
* Glow, rays and light-bloom effects tuned for multi-layer compositing timelines.
* Stylized transitions including light leaks, warp dissolves and film burn wipes.
* Effect Builder for nesting multiple Sapphire effects into a single custom preset.
* Preset library organized by category with search and per-host favorites.
* OFX plugin support across After Effects, Premiere Pro, DaVinci Resolve and Fusion.
* Native 16-bit and floating-point processing with GPU acceleration.
* Color management awareness for Rec.709, Rec.2020 and ACES working spaces.

## Migration from previous versions

Version 2026.x drops the 32-bit plugin binaries and the legacy Sapphire_Old preset folder, so projects that referenced those presets by name will fall back to the default preset for that effect. Preset files saved under the 2025 layout are read automatically on first launch, and the parameter names for Flare Light Position and Glow Kernel have been renamed, which means a few saved expressions referencing the old names need updating.

Before installing, export your custom presets from the Effect Builder to a folder outside the plugin directory, then close all host applications. Run the 2026.2 installer, launch your host once so the preset paths are rebuilt, then re-import the exported preset pack through the Effect Builder's Import option. Keep the previous version's installer until a full project has opened cleanly.
​
## FAQ

### Do Sapphire presets carry over between After Effects and Resolve?

Presets use the same internal format but the parameter mapping differs per host, so a preset built for After Effects may need its light position and kernel size adjusted after import into Resolve. The Effect Builder shows which parameters are host-specific.

### Why does a Lens Flare look dimmer after upgrading to 2026.2?

The Glow Kernel was rewritten for floating-point timelines, which changes the default falloff. Open the effect and raise Brightness by roughly 0.15, or load the updated default preset to restore the previous look.
​
### Can I run two Sapphire versions side by side?

Yes, but only one version can register the OFX plugin path at a time. Switch between them using the version selector in the installer, and restart the host application after switching.

### Where are my custom presets stored on Windows?

Effect Builder presets live under the user Documents folder in the Sapphire Presets directory. Back that folder up before running an installer, since the installer rebuilds the plugin directory on upgrade.

## Notes

Genarts Sapphire is a trademark of Boris FX, Inc. Windows is a registered trademark of Microsoft Corporation. Host application names and logos belong to their respective vendors. Effect availability and preset counts may differ between host applications and plugin formats.

<!-- m:a8be3e6cf3 -->
