<h1 align="center">Bitwig Essentials - Modular DAW and Sound Design Workstation for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-e11d48?style=flat" alt="Version 2026"></p>

<p align="center"><i>Bitwig Essentials - modular DAW, clip launcher, modulation routing, piano roll editing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Bitwig Essentials on Windows, reference page banner" width="100%"></p>

<h2 align="center">🖱️ Deploy on Windows 10/11</h2>

<p align="center">
  <a href="https://svetlana-silva.github.io/bitwig-essentials/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added per-note modulation lanes to the piano roll editor, accessible from the Note Inspector panel.
* Fixed a bug where clip launcher scenes failed to re-trigger after a loop brace change during playback.
* Improved device chain scanning speed on project load by caching modulator assignment graphs in the .bwe preset index.
* Removed the legacy MIDI clock sync option from Preferences > Synchronization in favour of the unified transport sync panel.
* Updated the bundled VST3 host layer to version 3.7.4 for better plugin window resizing on high-DPI displays.
​
## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Per-note modulation, faster chain scanning, transport sync panel |
| 2026.1 | 2026-01-14 | Scene re-trigger fixes, piano roll note inspector, VST3 host 3.7.1 |
| 2025.4 | 2025-11-20 | Modulation routing undo, clip launcher quantize options, arranger loop capture |
| 2025.3 | 2025-10-08 | Device chain drag reorder, MPE pitch bend smoothing, preset browser filters |
| 2025.2 | 2025-08-26 | Piano roll scale highlighting, scene follow actions, Windows audio driver fixes |

## Core features

* Clip launcher with per-scene launch modes, follow actions and quantized clip triggering.
* Modulation routing between devices, note lanes and project-level parameters with visual modulators.
* Device chains that combine native instruments, audio effects and third-party VST3 plugins in one rack.
* Piano roll editing with multi-note selection, scale highlighting, velocity and expression lanes.
* Arranger timeline that records clip launches and modulation movement as editable automation.
* Preset browser with tagging, collection folders and file type filters for .bwpreset and .bwe files.
* Transport sync panel for MIDI clock, Ableton Link and internal tempo sources.
* Per-project undo history covering modulation edits, device chain changes and clip launcher actions.

## Migration from previous versions

Version 2026.2 stores device chain graphs in a new index format inside project folders, so projects saved in 2025.x open with their modulation assignments intact but cannot be re-opened by 2025.4 or earlier once saved. The legacy MIDI clock sync setting has been removed from Preferences and now lives in the transport sync panel, and any custom sync offset values are read once on first launch and migrated there. Piano roll note data is unchanged between versions.

Before upgrading, copy your preset library folder and any project folders you want to keep a 2025.x copy of to a separate drive or backup location. Run the 2026.2 installer from the download page, let it finish, then launch Bitwig Essentials once so the transport sync settings import. If you keep presets outside the default location, re-point Preferences > Browser > Preset locations after the first launch.

## FAQ

### Do per-note modulation lanes work with third-party VST3 plugins?
​
Per-note modulation applies to native devices and to VST3 plugins that expose note expression input. Plugins without note expression support still receive standard note data, and their modulation lanes stay hidden.

### What happened to my custom MIDI clock offset settings?

They are imported automatically the first time 2026.2 launches and appear under Synchronization > Transport sync. If the offset value was zero, no entry is created and the panel uses the default.
​
### Can I open a 2026.2 project in an older Bitwig Essentials build?

No. The new device chain index format is not readable by 2025.x builds. Keep a copy of older projects before saving them in 2026.2 if you need backward access.

### Does the clip launcher still quantize scene launches to the loop brace?

Scene launch quantization is now set per scene in the Scene Inspector rather than globally. Existing projects inherit the previous global value on first load, so behaviour stays the same until you change it.

## Notes

Bitwig and Bitwig Studio are trademarks of Bitwig GmbH. Bitwig Essentials is an independent Windows distribution and is not affiliated with or endorsed by Bitwig GmbH. Plugin compatibility depends on the VST3 versions installed on your system.

<!-- m:f381fa2d32 -->

