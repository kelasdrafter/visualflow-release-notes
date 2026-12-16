# Changelog — VisualFlow for SketchUp

All notable changes to VisualFlow for SketchUp are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions use the
`Major.Minor` format (for example 2.1). Every release increases at least the minor number.

## [2.2] - 2026-12-16

### Changed
- **Edit Image:** the Regenerate button on a Result now also applies an edit. Mark the area with the
  brush, write what should change, then click Regenerate. You do not need to close the edit panel or
  drag a new node first. The edited image replaces the image in that Result, and the brush marks and
  edit prompt are cleared once it is done.
- When a Result has no brush marks or edit prompt, Regenerate works as before. If the Result came from
  an edit, Regenerate makes a new variation of that edit from the original image.
- Generate Edit (drag from the output port) still creates a separate Result and keeps your brush marks,
  so you can compare several edits side by side.
- **Uninstaller:** removing VisualFlow now signs you out and frees this computer's license seat, so you
  can sign in on another computer right away. If the server cannot be reached, you are still signed out
  on this computer and the online session ends on its own when it expires.
- **Uninstaller:** downloaded updates, the upscale engine, and the uninstaller's own files are removed
  as well, so no VisualFlow files are left behind.
- **Updates:** the update window has a new, simpler design. After you click Update, a progress bar
  shows the download and installation, and a message tells you when it is done and that SketchUp needs
  to be reopened. This applies to updates after version 2.2.
- **Gallery:** the refresh button is smaller and spins once when you click it, instead of showing a
  loading spinner.

### Fixed
- **Edit Image:** clicking Regenerate on an edited Result ignored the brush marks and the edit prompt,
  and simply repeated the original render. Regenerate now uses your current brush marks and prompt.
- **Edit Image:** when the source image changed while an edit was waiting in the queue, the brush marks
  could be applied to the new image instead of the one you marked. An edit now always uses the image
  that was shown when you clicked.
- **Uninstaller:** when VisualFlow had been removed through the SketchUp Extension Manager, the
  uninstaller only showed "not installed" and left your sign-in on the computer. It now signs you out
  and removes the leftover files. A new installation after such a removal no longer reuses the old
  sign-in, so you sign in again.
- **Edit Image:** the brush could be used on an image that was still generating, so the marks no longer
  matched the final image. The edit panel now stays locked until the image is finished.

### Upgrading
Close SketchUp and ModraUp, then run `VisualFlow-v2.2-Setup.exe`, or update from inside the plugin.
Your sign-in and settings are kept.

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

[2.2]: #22---2026-12-16
[2.1]: #21---2026-12-13
[2.0]: #20---2026-12-12
