<h1 align="center">Orchestral Tools Tallinn - Estonian Orchestral Sample Library on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-3fb950?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><i>Orchestral Tools Tallinn - Estonian orchestra samples, film scoring library, cinematic strings, chamber ensembles</i></p>

<p align="center"><img src="./assets/cover.png" alt="Orchestral Tools Tallinn on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🖱️ Setup Button</h2>

<p align="center">
  <a href="https://amirakapoor07.github.io/orchestral-tools-tallinn/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a dedicated Baltic Strings articulation page inside the Articulation Editor, with legato, spiccato, and con sordino switches grouped per section.
* Fixed a sample streaming stall that occurred when switching between Tallinn patches while the Kontakt purge menu was open.
* Improved disk streaming performance for the multi-mic positions, cutting initial patch load time by roughly 18 percent on NVMe drives.
* Updated the bundled Tallinn Engine dependency to 3.2.1, which resolves a memory leak in the convolution reverb module.
* Removed the legacy 96 kHz lite patches from the patch browser; existing projects that reference them fall back to the full 96 kHz set automatically.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Baltic Strings articulation page, streaming stall fix, faster loads |
| 2026.1 | 2026-01-14 | New choir mics, articulation editor rework, engine 3.2.0 |
| 2025.4 | 2025-11-20 | Convolution reverb presets, purge menu fixes, installer update |
| 2025.3 | 2025-09-03 | Chamber strings legato expansion, reduced RAM footprint |
| 2025.2 | 2025-07-08 | Tallinn Engine 3.1.4, patch browser search, batch resave |

## Core features

* Estonian orchestral ensembles recorded in hall, with strings, brass, woodwinds, and choir sections.
* Multi-mic positions for close, tree, and hall perspectives with per-mic level control.
* Articulation Editor for building custom keyswitch maps and saving them per patch.
* Time-aligned legato transitions tuned for scoring tempo changes.
* Purge and batch resave tools for managing memory while keeping large articulations loaded.
* Kontakt library format with NKI patches, NKC containers, and NCW sample archives.
* Tallinn Engine convolution reverb with presets matched to the recording hall.
* Patch browser with keyword search, favorites, and per-project patch recall.

## Migration from previous versions
​
Version 2026.2 keeps the 2026.1 library layout unchanged, so existing projects open without resaving. The one breaking change is the removal of the 96 kHz lite patches, and the per-mic settings file moved from the Tallinn folder in Documents to `%APPDATA%\OrchestralTools\Tallinn\mic_profiles.json`. Any project that relied on the lite patches will silently load the full 96 kHz samples instead.

To upgrade, back up your current `mic_profiles.json` and any custom keyswitch maps from the Tallinn install folder, then run the 2026.2 installer over the existing library. The installer writes the new sample packages and leaves your user presets in place. Afterward, use Batch Resave in the Tallinn patch browser to rebuild NCK containers, then import your backed-up mic profiles from the Settings menu.

## FAQ

### Do I need to reinstall the full sample content for 2026.2?

No. The 2026.2 installer detects an existing Tallinn library and only downloads the changed sample packages and updated engine files.

### Will my custom keyswitch maps survive the articulation editor rework?

Yes, maps saved under the Articulation Editor's export format load automatically. Maps built before 2026.1 need to be reimported once from the backup you made.

### Can I keep the removed 96 kHz lite patches by skipping the installer step?

No, the installer deletes them during the package update, but the full 96 kHz patches cover the same articulations at the same mic positions.

### How do I roll back to 2026.1 if a project breaks?
​
Reinstall the 2026.1 installer, restore your backed-up `mic_profiles.json`, and run Batch Resave to rebuild the earlier containers.

## Notes

Tallinn is a sample library published by Orchestral Tools. Kontakt is a trademark of Native Instruments. Windows is a trademark of Microsoft Corporation. Sample content, patch formats, and engine versions are subject to change between releases.

<!-- m:0b1d0ba3c8 -->

