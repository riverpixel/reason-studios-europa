<h1 align="center">Reason Studios Europa - Wavetable Synthesizer on Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-3178c6?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><i>Reason Studios Europa - wavetable synth, spectral modulation, evolving tones, VST instrument</i></p>

<p align="center"><img src="./assets/cover.png" alt="Reason Studios Europa on Windows, reference page banner" width="100%"></p>

<h2 align="center">✅ Open the Setup Guide</h2>

<p align="center">
  <a href="https://riverpixel.github.io/reason-studios-europa/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a spectral morph modulation source that can drive the harmonic engine from any envelope or LFO in the Mod Matrix.
* Fixed a wavetable browser crash that occurred when scanning folders containing more than 2,000 `.wt` files on Windows 10.
* Improved voice allocation so 16-voice unison patches render roughly 18 percent lower CPU on multi-core systems.
* Added drag-and-drop import for single-cycle waveforms in `.wav` format directly onto the oscillator display.
* Removed the legacy 32-bit VST2 build; the installer now ships only VST3 and standalone versions.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 12.4.2 | 2026-02-11 | Spectral morph mod source, browser crash fix, CPU improvements |
| 12.4.1 | 2026-01-20 | Wavetable undo history, preset tagging, reduced startup time |
| 12.4.0 | 2025-12-09 | New harmonic editor, unison spread control, filter curve redraw |
| 12.3.4 | 2025-11-04 | VST3 sidechain fix, MIDI learn persistence, installer cleanup |
| 12.3.3 | 2025-10-15 | Wavetable sync fix, UI scaling on 4K displays |

## Core features
​
* Load and edit wavetables in `.wt` and single-cycle `.wav` formats with real-time waveform display.
* Modulate spectral harmonics per partial using the Mod Matrix and spectral morph source.
* Run up to 64 voices with unison spread, detune curves, and per-voice filter routing.
* Sweep between table positions with the oscillator shape knobs or external modulation.
* Route modulation from envelopes, LFOs, velocity, and MIDI CC to any parameter.
* Save and recall patches in Reason's `.repatch` format, with tagging and category filters.
* Operates as a VST3 plug-in or standalone application on Windows 10 and 11.

## Migration from previous versions

Version 12.4 drops the 32-bit VST2 plug-in and moves all plug-in data to the new VST3 preset directory under `%APPDATA%\Reason Studios\Europa\Presets`. Existing patches saved as `.repatch` files continue to load, but VST2 automation lanes in older projects will not map automatically to the VST3 parameters. The legacy modulation matrix slot labels were renamed, so review any patch that used named slots.

Before upgrading, back up your `Presets` and `Wavetables` folders from the previous install directory, then run the 12.4 installer and let it migrate user data. On first launch, open Settings > Library and point Europa at your backup folders if the automatic migration skipped them, then rescan wavetables from the browser.

## FAQ

### Can Europa load wavetables exported from other synthesizers?

Yes. Europa reads standard `.wt` files and single-cycle `.wav` waveforms. Tables with odd frame counts are padded to the nearest supported size on import, and the original file is left untouched on disk.

### Why does my VST2 project show missing automation after upgrading?

The 32-bit VST2 build was removed in 12.4. Open the affected project with the VST3 version, then remap automation lanes from the Europa parameter list in the host. Parameter names are unchanged, but the plug-in identifier differs.

### Where are my presets stored after the 12.4 update?

Presets live in `%APPDATA%\Reason Studios\Europa\Presets` as `.repatch` files. The Settings > Library page shows the active path and lets you add secondary folders for shared or downloaded preset packs.

### Does Europa support MPE controllers for per-note modulation?

Europa recognizes MPE input in the standalone version and in hosts that pass per-note expression to VST3 plug-ins. Enable MPE in Settings > MIDI, then route note expression to the Mod Matrix slots marked for per-note sources.

## Notes

Reason Studios and Europa are trademarks of Reason Studios AB. This page provides release notes and download information for the Windows build; plug-in hosting behavior depends on your DAW and Windows version. All product names are used for identification only.

<!-- m:309f88a178 -->
