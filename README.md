<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/TanushriKhatri/reelforge"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/TanushriKhatri/reelforge/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/TanushriKhatri/reelforge/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="TanushriKhatri/reelforge star, fork and clone history" src="https://opensourceads.com/api/widget/TanushriKhatri/reelforge/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/TanushriKhatri/reelforge"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/TanushriKhatri/reelforge/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/TanushriKhatri/reelforge/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="TanushriKhatri/reelforge sponsor" src="https://opensourceads.com/api/widget/TanushriKhatri/reelforge/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/TanushriKhatri/reelforge/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/TanushriKhatri/reelforge/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/TanushriKhatri/reelforge/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->

<h1 align="center">reelforge</h1>

<p align="center">
  <a href="https://github.com/TanushriKhatri/reelforge/stargazers"><img src="https://img.shields.io/github/stars/TanushriKhatri/reelforge?style=social" alt="GitHub stars"></a>
  <img src="https://img.shields.io/github/last-commit/TanushriKhatri/reelforge" alt="Last commit">
  <img src="https://img.shields.io/github/issues/TanushriKhatri/reelforge" alt="Open issues">
  <img src="https://img.shields.io/github/languages/top/TanushriKhatri/reelforge" alt="Top language">
</p>

<p align="center">Folder-driven batch video editing for Windows: pick a folder, pick an operation, get a folder of finished videos.</p>

<p align="center"><img src="assets/logo.png" width="96" alt="reelforge logo"></p>

## Table of contents

- [About this repository](#about-this-repository)
- [What it does](#what-it-does)
- [Features](#features)
- [Output naming](#output-naming)
- [Quick start](#quick-start)
- [Usage](#usage)
- [Configuration](#configuration)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## About this repository

reelforge is a Windows desktop toolkit for processing many video files at once. Instead of editing one clip on a timeline, you fill in a form: source folders, an operation, and its parameters. The app then writes a folder of results, using FFmpeg for all media work and a PySide6 Fluent-style interface for the front end.

This repository mirrors the upstream project `jaikydota/kk-mix`. Its history has been re-authored under this owner; see [Provenance and credits](#provenance-and-credits).

## What it does

reelforge offers 15 batch operations in four groups:

| Group | Operations |
|---|---|
| Compose | Transition concat, Narrated concat, Split-screen merge, Picture-in-picture |
| Cut & adjust | Batch split, Batch speed / reverse, Batch rotate / flip, Batch aspect crop |
| Brand & audio | Batch titles, Batch watermark, Batch background music, Batch volume |
| Deliver | Batch compress, Batch convert, Batch frame extract |

Every operation reads a folder and writes a folder. Files are processed in name order, so outputs line up with inputs.

## Features

### Compose

- **Transition concat.** Takes the *i*-th file from each of N folders and joins them in order. Three folders of 20 clips give 20 different videos. Clips are normalized to the first clip's resolution and frame rate using crop-to-fill, and silent audio is added where a clip has none. The app offers 20 `xfade` transitions with matching `acrossfade` audio, and a transition of 0 gives a hard cut.
- **Narrated concat.** Works like Transition concat with a script. Each line of text becomes speech for one video, synthesized by a self-hosted Index-TTS service that clones one reference voice. See [docs/index-tts-api.md](docs/index-tts-api.md).
- **Split-screen merge.** Places folder 1 and folder 2 side by side in a 1080×1080 output. Each half is letterboxed, not stretched. The output is cut to the shorter clip.
- **Picture-in-picture.** Overlays a foreground folder on a background folder. The foreground is scaled to 10–100 % of the background and pinned to a corner.

### Cut & adjust

| Feature | What it does |
|---|---|
| Batch split | Cuts each video into fixed-length segments (1 s to 1 h), optionally with an MP3 per segment. |
| Batch speed / reverse | 0.1× to 5× speed with audio kept in sync; optional reverse. |
| Batch rotate / flip | 90° clockwise, 180°, 90° counter-clockwise, horizontal flip, vertical flip. |
| Batch aspect crop | Center-crop to 9:16, 16:9, 1:1, 4:3, 3:4, 4:5 or 21:9, for videos and images. |

### Brand & audio

- **Batch titles.** Burns a headline into each video with a chosen font, size, position and colour. Text wraps to the video width and has an outline and drop shadow. Use one fixed title, or a TXT file with one line per video.

| Feature | What it does |
|---|---|
| Batch watermark | Overlays a PNG, JPG or WebP at one of five positions, with 5–100 % opacity and 2–50 % of video width. |
| Batch background music | Pairs each video with a track from a music folder. Replaces or mixes with the original audio. |
| Batch volume | 0.1× to 10× gain. |

### Deliver

| Feature | What it does |
|---|---|
| Batch compress | Target bitrate from 0.5M to 8M, using H.264 or H.265. |
| Batch convert | Re-encodes to mp4, avi, mov or mkv. |
| Batch frame extract | Saves one JPG every N seconds (0.1 to 600) from each video. |

### Every operation

- Pause or stop at any point. The current file finishes, and the rest wait or are skipped.
- A live log with a per-file result and a final tally. Enable *Verbose log* in Settings to see each FFmpeg command.
- An *Open folder* button on the completion notice.
- Global turbo mode (`ultrafast` preset) and a bitrate-or-CRF setting that apply to every encode.

### Worked example: 3 folders to 20 videos

1. Put 20 hook clips in `hooks\`, 20 product shots in `product\` and 20 outros in `outro\`.
2. Open **Transition concat**, point folders 1 to 3 at them, choose *Dissolve* at 0.5 s and press **Start**.
3. You get `concat_001.mp4` through `concat_020.mp4`, where each file is `hooks[i] + product[i] + outro[i]`.
4. Optionally run **Batch titles** on that output, then **Batch watermark**, then **Aspect crop** to 9:16.

Each step takes a folder and writes a folder, so chaining operations means pointing the next one at the previous output.

## Output naming

<details>
<summary>Show output file patterns for all operations</summary>

| Operation | Output file |
|---|---|
| Split-screen merge | `merge_001_<left>_<right>.mp4` |
| Transition concat | `concat_001.mp4` |
| Narrated concat | `sub_concat_001.mp4` |
| Batch split | `<name>_part001.mp4` (plus `<name>_part001.mp3`) |
| Picture-in-picture | `pip_001_<background>.mp4` |
| Speed / reverse | `speed_001_<1.5x or reverse>_<name>.mp4` |
| Rotate / flip | `rotate_001_<op>_<name>.mp4` |
| Watermark | `watermark_001_<name>.mp4` |
| Volume | `volume_001_<factor>x_<name>.mp4` |
| Titles | `title_001_<name>.mp4` (default folder `<source>\title_output`) |
| Background music | `music_001_<name>.mp4` |
| Aspect crop | `crop_9x16_001_<name>.<ext>` (default folder `<source>\crop_output`) |
| Compress | `compress_<bitrate>_001_<name>.mp4` |
| Convert | `convert_001_<name>.<ext>` |
| Frame extract | `<name>_0001.jpg`, `<name>_0002.jpg`, ... |

The number is the file's position in the sorted source folder. Unless noted, the default output folder is `Desktop\VideoOutput`.

</details>

## Quick start

### Prerequisites

- Windows 10 or 11, x64
- Python 3.10 or newer (the upstream project was developed on 3.14)
- [uv](https://docs.astral.sh/uv/) for dependency management
- `ffmpeg.exe` and `ffprobe.exe`. These are **not bundled** in this repository.

### Install

```bash
git clone https://github.com/TanushriKhatri/reelforge.git
cd reelforge
uv sync
```

`uv sync` creates a `.venv` and installs the dependencies pinned in `uv.lock`.

Place `ffmpeg.exe` and `ffprobe.exe` where the app can find them. The upstream quick-start steps describe this; the mirrored README is incomplete at this point.

### Launch

Run `start.cmd` from the repository root, as listed in the project files.

## Usage

1. Open the tab for the operation you want.
2. Set the source folder or folders. For Transition concat, add as many folders as you need.
3. Set the parameters and an output folder if the default does not suit you.
4. Press **Start**. Use **Pause** or **Stop** at any point.
5. When the batch finishes, use **Open folder** to see the results.

## Configuration

- Settings include the verbose log toggle, turbo mode and the bitrate-or-CRF choice. They apply across operations.
- `settings.example.json` is included in the repository as a template for settings.
- `build_secrets.env.example` is included as a template for build-time secrets. Do not commit a filled-in copy.

## Project structure

<details>
<summary>Show the repository layout</summary>

```text
reelforge/
├── kk_qt.py                  # application entry point
├── kk_qt.spec                # PyInstaller build spec
├── build_qt.cmd              # build script
├── start.cmd                 # launcher
├── setup_cython.py           # Cython build setup
├── pyproject.toml            # project metadata and dependencies
├── uv.lock                   # locked dependency versions
├── settings.example.json     # settings template
├── qt/
│   ├── main_window.py        # main window
│   ├── settings_window.py    # settings window
│   ├── core/                 # worker, FFmpeg helper, fonts, i18n, paths, TTS client
│   └── tabs/                 # one module per operation
├── tools/
│   ├── check_i18n.py         # translation key checker
│   └── make_screenshots.py   # screenshot generator
├── docs/
│   ├── index-tts-api.md      # Index-TTS service notes
│   └── screenshots/          # en and zh screenshots

