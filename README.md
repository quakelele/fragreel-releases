<p align="center"><a href="https://github.com/quakelele/fragreel-releases"><img src="media/fragreel-hero.webp" alt="FragReel by Quakelele" width="1200"></a></p>

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a></p>

<h1 align="center">PLAY. CAPTURE. CREATE.</h1>

<p align="center">A Windows desktop studio for CS2 highlights, screen recording and clip editing.</p>

<p align="center">
  <a href="https://github.com/quakelele/fragreel-releases/releases/latest/download/FragReel-Setup.exe"><img src="media/download-windows.webp" alt="Download for Windows" width="240"></a>
</p>

<p align="center">
  <a href="https://github.com/quakelele/fragreel-releases/releases/latest"><img src="https://img.shields.io/github/v/release/quakelele/fragreel-releases?label=Release&amp;color=FF8A24" alt="Latest release"></a>
  <a href="https://github.com/quakelele/fragreel-releases/releases"><img src="https://img.shields.io/github/downloads/quakelele/fragreel-releases/total?label=Downloads&amp;color=FF8A24" alt="GitHub release downloads"></a>
  <img src="https://img.shields.io/badge/Windows-x64-34373B" alt="Windows x64">
</p>

<p align="center"><img src="media/highlight-studio.webp" alt="FragReel Highlight Studio" width="1200"></p>

## Made for your next clip

- **Highlight Studio** — Find multi-kill moments in local CS2 demos, choose a player and export selected highlights to MP4.
- **Screen Recorder** — Record a game, window or monitor with source audio and an optional microphone.
- **Video Editor** — Trim and arrange clips, adjust framing, color and audio, then export to MP4.
- **Movie Maker Studio · Premium** — Choose camera angles, rename the player in the killfeed and export production packages with HLAE render passes.
- **Instant Replay · Premium** — Save recent footage with audio using a global hotkey. The replay buffer keeps running after saving.

## Gallery

| Screen Recorder | Video Editor |
| --- | --- |
| [<img src="media/screen-recorder.webp" alt="Screen Recorder and Instant Replay" width="580">](media/screen-recorder.webp) | [<img src="media/video-editor.webp" alt="Video Editor timeline" width="580">](media/video-editor.webp) |

<p align="center"><a href="media/movie-maker.webp"><img src="media/movie-maker.webp" alt="Movie Maker Studio" width="1000"></a></p>

## Free / Premium

FragReel Free covers the full workflow from finding or recording a moment to editing and exporting a finished MP4.

| Feature | Free | Premium |
| --- | :---: | :---: |
| Find CS2 highlights in local demos and choose a player | ✓ | ✓ |
| Record selected highlights or all kills to MP4 | ✓ | ✓ |
| Set demo export resolution, FPS, FOV and killfeed duration | ✓ | ✓ |
| Record a window or monitor with optional microphone audio | ✓ | ✓ |
| Trim, split and arrange clips on the timeline | ✓ | ✓ |
| Crop the video frame by dragging its edges | ✓ | ✓ |
| Adjust clip color and volume | ✓ | ✓ |
| Export MP4 with three compression presets | ✓ | ✓ |
| Advanced demo export settings (camera angles, flash reduction and clip merging) | — | ✓ |
| Movie Maker Studio and HLAE render passes | — | ✓ |
| Instant Replay | — | ✓ |

## Quick start

1. Download and run `FragReel-Setup.exe`.
2. Open a local CS2 `.dem` in Highlight Studio or select a source in Screen Recorder.
3. Bring your clips into Video Editor and export the finished cut as MP4.

## System requirements

- 64-bit Windows. Screen recording requires Windows Graphics Capture.
- For CS2 demo capture, install Counter-Strike 2 and sign in to Steam.
- Available hardware encoders depend on your GPU and driver. FragReel lists the encoders that pass its local check.

## License activation

Open **License and activation**, copy your device ID to request a license, and import the issued `.lic` file in the same dialog. The features available depend on the license.

## Updates and SHA-256 verification

Open **About → Check for updates** to download and install the latest version from FragReel.

To verify a manually downloaded installer, open PowerShell in the download folder:

```powershell
Get-FileHash .\FragReel-Setup.exe -Algorithm SHA256
```

Compare the result with `SHA256SUMS.txt` from the same release.

## Releases and support

[Release history](https://github.com/quakelele/fragreel-releases/releases) · [Report an issue](https://github.com/quakelele/fragreel-releases/issues)

---

<p align="center"><img src="media/fragreel-mark.webp" alt="FragReel" width="46"><br><strong>FragReel by Quakelele</strong></p>
