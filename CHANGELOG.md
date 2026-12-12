# Changelog — VisualFlow for SketchUp

All notable changes to VisualFlow for SketchUp are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions use the
`Major.Minor` format (for example 2.1). Every release increases at least the minor number.

## [2.1] - 2026-12-13

### Added
- **ModraUp support.** VisualFlow can now be installed and used in ModraUp, in addition to SketchUp.
- The installer detects SketchUp and ModraUp at the same time. When both are present, VisualFlow can be
  installed into all of them in a single run.
- The uninstaller lists every SketchUp and ModraUp installation that contains VisualFlow, so it can be
  removed from each app individually.

### Changed
- The installer detects SketchUp 2021 and every later version, including future SketchUp releases,
  without waiting for a new installer.
- SketchUp installed in a custom folder (outside the default location) is now detected.
- The installer and uninstaller ask you to close SketchUp and ModraUp before installing or removing
  VisualFlow, so plugin files are never replaced while in use.

### Fixed
- **Import Image:** on some computers, the file picker kept reopening in an endless loop after choosing
  Import Image. The picker now opens exactly once. Extra clicks while it is open are ignored, and
  canceling no longer leaves an empty node behind.
- **Installer:** SketchUp 2026 was not detected and the message "No SketchUp installation was found"
  appeared even though SketchUp was installed. This was caused by the new folder layout in SketchUp 2026.
  The installer now recognizes both the old and the new layout.

### Upgrading
Close SketchUp and ModraUp, then run `VisualFlow-v2.1-Setup.exe`. Your sign-in and settings from
version 2.0 are kept.

## [2.0] - 2026-12-12

First release of VisualFlow for SketchUp version 2.

### Added
- **VisualFlow Studio:** AI-powered architectural and interior visualization straight from the SketchUp viewport.
- Node-based workflow: Scene, Scene Analyzer, Prompt, Fast Mode, Custom Prompt, Import Image,
  Color Correction, and Result.
- **Gallery:** every render is saved to your project folder and can be reopened at any time.
- **2x and 4x Upscale**, running locally on your computer's GPU.
- VisualFlow account: sign in, Premium license, and balance top-up directly inside SketchUp.
- Toolbar tools: **Safe Frame** (image ratio and field of view), **Preview Mirror** (reflections on
  glass), and **Strip Light** (LED strip paths with a glow effect).
- Windows installer and uninstaller, plus automatic updates from inside the plugin.

[2.1]: #21---2026-12-13
[2.0]: #20---2026-12-12
