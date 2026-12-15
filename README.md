<h1 align="center">Topaz Gigapixel AI 7 - AI Photo Upscaler on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0969da?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><i>Topaz Gigapixel AI 7 - image upscaling, detail recovery, batch processing, RAW photo enlargement</i></p>

<p align="center"><img src="./assets/cover.png" alt="Topaz Gigapixel AI 7 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Open Install Guide</h2>

<p align="center">
  <a href="https://best-deep-sand-402.github.io/topaz-gigapixel-ai-7/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release
​
* Added a Face Recovery Gen 2 model that reconstructs eyes, hair, and skin texture on faces under 128 pixels wide.
* Fixed an export bug where 16-bit TIFF output from batch queues dropped the embedded color profile on Windows 11.
* Improved GPU memory handling so 8K upscales on 8 GB VRAM cards no longer fall back to CPU processing.
* Added drag-and-drop import for CR3 and DNG files directly onto the canvas without opening the file dialog.
* Removed the legacy Sharpen AI plugin bridge from the Filters menu; sharpening now runs through the Upscale pipeline only.

## Recent releases
​
| Version | Date | Highlights |
| --- | --- | --- |
| 7.4.2 | 2026-02-18 | Face Recovery Gen 2, CR3 and DNG drag-and-drop, VRAM fallback fix |
| 7.4.1 | 2026-01-27 | Batch queue stability, 16-bit TIFF color profile fix |
| 7.4.0 | 2025-12-09 | New Standard v3 model, preview speed gains, UI scaling |
| 7.3.2 | 2025-11-04 | RAW decoding update, crash fix on multi-monitor setups |
| 7.3.1 | 2025-10-15 | Export presets, keyboard shortcuts for compare view |

## Core features

* Upscale images up to 16x with the Standard, High Fidelity, and Low Resolution model families.
* Recover facial detail with dedicated Face Recovery models that run as a separate pass after upscaling.
* Process large folders through the batch queue with per-image model selection and output naming rules.
* Decode and upscale RAW files from Canon, Nikon, Sony, Fujifilm, and other camera makers.
* Preview results with split-screen and side-by-side compare views before committing an export.
* Export to JPEG, PNG, TIFF, and DNG with control over bit depth and color profile embedding.
* Run as a standalone Windows application or as a plugin from Photoshop and Lightroom Classic.

## Migration from previous versions

Version 7 replaces the per-image model dropdown with a unified model selector and moves the old Sharpen AI bridge out of the Filters menu, so sharpening now happens inside the upscale pipeline. Custom model downloads from version 6 are not carried over and must be re-downloaded from the in-app model manager. Saved batch presets stored under the version 6 settings folder use an older schema and will not load until converted.

Before upgrading, back up your version 6 presets by copying the contents of `%APPDATA%\Topaz Labs LLC\Gigapixel AI\` to a separate folder. After installing version 7, open the Model Manager to re-download any models you used, then use the Import Presets option in the batch panel to bring in the JSON files from your backup. Version 6 can remain installed alongside version 7 during the transition.

## FAQ

### Why does my GPU show as unsupported after updating?

Version 7 requires a Vulkan 1.3 capable driver. Update your graphics driver to the latest release from NVIDIA, AMD, or Intel, then restart the application and re-run the hardware check in Preferences.

### Can I keep using version 6 presets in batch mode?

Yes, but they need conversion. Export them from version 6 as JSON, then use Import Presets in the version 7 batch panel. Presets that reference the Sharpen AI bridge will import with sharpening disabled.

### Does upscaling change the EXIF data in my files?

Version 7 preserves the original capture date, camera model, and lens fields, and appends a software tag identifying Gigapixel AI as the processing application. GPS coordinates are retained unless you turn off metadata carryover in Export settings.

### How do I roll back to version 6 if needed?

Uninstall version 7 from Apps and Features, then reinstall version 6 from your original installer. Your version 6 presets remain in the backup folder you created before upgrading and can be restored to `%APPDATA%\Topaz Labs LLC\Gigapixel AI\`.

## Notes
​
Topaz Gigapixel AI is a product of Topaz Labs LLC. Windows is a trademark of Microsoft Corporation. Model names, version numbers, and release dates listed here reflect published updates and may change with future releases.

<!-- m:403579d1b0 -->

