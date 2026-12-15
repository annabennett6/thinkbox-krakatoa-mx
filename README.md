<h1 align="center">Thinkbox Krakatoa Mx - Volumetric Particle Renderer on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-2563eb?style=flat" alt="Release 2026"></p>

<p align="center"><i>Thinkbox Krakatoa Mx - volumetric particle renderer, particle shading, deep image output, render farm support</i></p>

<p align="center"><img src="./assets/cover.png" alt="Thinkbox Krakatoa Mx on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Download for Windows 10/11</h2>

<p align="center">
  <a href="https://annabennett6.github.io/thinkbox-krakatoa-mx/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release
​
* Added support for loading OpenVDB density grids directly into the PRT Volume and PRT Surface map slots without an intermediate caching pass.
* Fixed a crash in the Partition tool when splitting a PRT sequence whose frame range exceeded 2000 frames on network shares.
* Improved deep image output speed in the Deep Image Writer by roughly 18 percent on EXR files with more than 12 deep layers.
* Removed the legacy Krakatoa Partition Cache format from the File menu; existing .kpc files are converted automatically on first load.
* Updated the bundled Reproducible Render License client to version 5.2 and bumped the installer to Windows 11 24H2 code signing.

## Recent releases
​
| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-18 | OpenVDB grid loading, faster deep EXR, Partition fix |
| 2026.1 | 2025-11-04 | Deep layer sorting, KCM import fix, memory reduction |
| 2025.3 | 2025-08-22 | Motion blur subframe count, farm heartbeat tuning |
| 2025.2 | 2025-05-13 | PRT loader rewrite, Volumetric shading UI |
| 2025.1 | 2025-02-27 | Multi machine deadline submission, EXR compression |
​
## Core features

* Renders dense particle sets of hundreds of millions of points with per particle volumetric shading.
* Writes deep image output in EXR format with per sample opacity, holdout, and ID channels.
* Supports motion blur with configurable subframe sampling and shutter alignment.
* Loads native PRT, PRT Volume, PRT Surface, and PRT FumeFX particle sequences.
* Distributes frames across multi machine render farms through a deadline and command line submission path.
* Provides a Partition tool for splitting particle caches by voxel grid or particle count.
* Includes a macOS and Windows render node installer with headless licensing for farm workers.
* Exposes shading controls for density, absorption, scattering, and emission per particle or per channel.

## Migration from previous versions

Version 2026.x changes two things that affect existing scenes. The legacy Partition Cache format (.kpc) is no longer written and is converted on load, so archive workstations that must stay read only should keep an older build available. Deep output channel naming moved to the new ID channel convention, which means deep EXR compositing scripts need their channel names reviewed before rerendering. Particle caches in PRT format remain unchanged and load as before.

Before upgrading on Windows, export your Krakatoa settings folder from `%LOCALAPPDATA%\Thinkbox\Krakatoa\Settings` to a backup location, then run the 2026.2 installer over the existing installation. On first launch, use the Import Settings option in the Krakatoa menu to bring in the backed up presets and render node list. Render farm nodes can be updated in place; the license server does not need a restart.

## FAQ

### Do PRT caches written by earlier versions still load in 2026.2?

Yes. The PRT format and its header layout are unchanged, so caches from 2025.x and earlier load without conversion.
​
### Can I keep rendering on a farm while some nodes are on the old version?

Mixed version farms can render, but deep EXR output differs between versions, so keep a single version per shot to avoid channel mismatches in compositing.

### Where did the Partition Cache file option go?

It was removed in 2026.2. Existing .kpc files are converted automatically when loaded, and new partitions are written as PRT sequences.

### Does the installer require a reboot on Windows 11?

No reboot is needed for the application. Only the optional license client service asks for a restart after its own update.

## Notes

Thinkbox and Krakatoa are trademarks of their respective owner. Windows is a trademark of Microsoft Corporation. Render farm integration names and file format names belong to their respective vendors and are referenced for compatibility only.

<!-- m:b63d37074e -->
