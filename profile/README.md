# The Last of Us | Revival

![The Last of Us | Revival](image.png)

<p align="center">
  <strong>A community PC port of The Last of Us Remastered (PS4), with its own launcher, trophies and mods.</strong>
</p>

<p align="center">
  <em>Core · Launcher · Mods</em>
</p>

---

## Table of contents

- [About the project](#about-the-project)
- [Features](#features)
- [Repository structure](#repository-structure)
- [Project components](#project-components)
  - [Core](#core)
  - [Launcher](#launcher)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Build and development](#build-and-development)
- [Contributing](#contributing)
- [Code of conduct](#code-of-conduct)
- [Bug reports and feature requests](#bug-reports-and-feature-requests)
- [Security](#security)
- [Third-party software](#third-party-software)
- [Disclaimer](#disclaimer)
- [License](#license)
- [Project status](#project-status)

---

## About the project

**The Last of Us | Revival** runs *The Last of Us Remastered* for PS4 (**CUSA00552, update 1.11**) natively on Windows. It has two parts:

- **[Core](https://github.com/TLOUR/core)** is the runtime. It loads the game's own executable, provides the PS4 system libraries the game calls, and draws through Vulkan using the shadPS4 video core.
- **[Launcher](https://github.com/TLOUR/launcher)** is the app you open. In it you choose your game folder, change settings, see your trophies, switch mods on, and press **PLAY**.

> **The project ships no game files.** You need your own decrypted copy of the game.

## Features

### In the game

- **Graphics settings:**
  - Render resolutions from 480p to 4K.
  - FSR upscaling with quality presets.
  - Sharpening, anti-aliasing, anisotropic filtering and texture quality.
- **Display:** windowed, borderless or fullscreen, with VSync.
- **Frame rate limit:** 30 to 120 FPS. With VSync on, a limit above your monitor's refresh rate still runs at that limit, without tearing.
- **Effects:** motion blur and other post-processing effects can be switched off.
- **REVIVAL SETTINGS:** a settings page inside the game's own Options menu, in all of the game's languages.
- **Story only:** Factions is removed from the main menu.
- **Languages:** every language the game has, plus the dubs that are in your game folder.
- **Controls:** mouse and keyboard, with sensitivity and invert settings, plus controller vibration.
- **Loading:** loading screens are faster, because the frame limit is lifted while the game loads.
- **Trophies:** PS4-style trophy pop-ups with each trophy's real name, grade and picture. The time of every unlock is saved.
- **Extras:** extra shadows and Joel's volumetric flashlight. See [`docs/`](https://github.com/TLOUR/core/tree/main/docs).

### Revival Mod Menu

Switch it on in the launcher's **Mods** tab, then press **Insert** in game.

- **No clip** lets you fly through walls:

  | Key | Moves |
  |---|---|
  | Home | Forward |
  | Delete | Back |
  | ← / → | Left / right |
  | Page Up | Up |
  | Page Down | Down |

  The keys and what they do show in the bottom-right corner, like the game's own prompts.
- **Character model** swaps you live between **Joel, Ellie, Sarah, Tess and Tommy**, without restarting the encounter. Only models that are loaded in the current area can be chosen.

### Launcher

- **Tabs:** PLAY, SETTINGS and MODS, styled like the game's menus.
- **Shortcuts:**

  | Key | Action |
  |---|---|
  | F1 | Controls |
  | F2 | Folders |
  | F3 | Open log |
  | F4 | Debug |
  | Enter | Play |

- **Trophies:** a card on the PLAY tab, and a page with all 50 trophies: their real names, descriptions, grades and pictures. Earned trophies show the date and time of the unlock.
- **Discord sign-in (optional):** shows your name, avatar and play time.
- **Updates:** the launcher checks for new versions, and the **UPDATE** button installs one without touching your saves.
- **Shortcuts on disk:** once the game folder is set, the launcher creates a "The Last of Us Remastered" shortcut with the game's icon. **TLOU Game.exe** starts the game directly with your last settings.

## Repository structure

The project has two repositories. Keep them side by side:

```text
TLOUR/
├── core/        # github.com/TLOUR/core: the runtime, tools and analysis data
├── launcher/    # github.com/TLOUR/launcher: the launcher
└── mods/        # optional: one folder per mod, each with a mod.json
```

The launcher looks for `core` next to it. You can also point it there with the `TLOU_CORE` environment variable, or with a `core-path.txt` file beside the launcher.

## Project components

### Core

| Path | Contents |
|---|---|
| `gow3_pc/src/` | The C runtime: the loader and the PS4 system libraries (memory, threads, files, save data, ATRAC9 and MP3 audio, pad, video decoding, services), plus the game's hooks for menus, trophies and mods. |
| `gow3_pc/gpu/` | The GPU library: the shadPS4 video core (command processor, shader recompiler, Vulkan renderer, caches), and `shim/` (window, settings, overlays, trophy pop-ups, mod menu). |
| `gow3_pc/scripts/` | Preparation of the game's executable and of its update. |
| `gow3_pc/tests/` | Unit tests, as CMake targets built on demand. |
| `gow3_pc/packaging/` | Build notes and the player's README for the release packages. |
| `tools/` | `probe_tlou.py`, which prepares the game and starts the runtime, and its helpers. |
| `analysis/` | Analysis data of the game. At run time it also holds the log, the settings and the saves. |
| `docs/` | Notes on individual features. |

The runtime began as the gow3_pc project and keeps its names internally: `gow3-probe.exe` and the `GOW3_*` settings. More in [`gow3_pc/README.md`](https://github.com/TLOUR/core/blob/main/gow3_pc/README.md).

### Launcher

| Path | Contents |
|---|---|
| `tlou_launcher.pyw` | The launcher (Python, Tkinter and Pillow). |
| `bridge.py` | Finds the core folder. |
| `updater.py` | Checks for new versions and installs them. |
| `discord_login.py` | The optional Discord sign-in. |
| `assets/` | Pictures, and the trophy list (`trophies-tlou.txt`). |
| `tlou-launcher.c`, `tlou-game.c`, `build-starters.sh` | The small **TLOU Launcher.exe** and **TLOU Game.exe** starters. |
| `release/` | The bundled Python and the copy of the launcher used in release packages. |

## Getting started

### Requirements

- **Windows:** 64-bit Windows 10 or 11.
- **Graphics card:** one with Vulkan support.
- **The game:** your own decrypted copy of *The Last of Us Remastered* for PS4 (CUSA00552), with update 1.11.
- **Python:** not needed for the release package, which brings its own.

### Installation

1. Download the latest release package and extract it to a folder with plenty of free space.
2. Open **TLOU Launcher.exe**.
3. Press **F2 (Folders)** and choose **Game files**: the folder that has `eboot.bin`. The launcher looks for update 1.11 next to it, in a folder with the same name ending in `-patch` (for example `CUSA00552` and `CUSA00552-patch`).
4. Press **Enter** or click **PLAY**.

The first start takes longer while shaders compile, and there may be some stutter until they are cached.

### Running from source

Build the runtime (see [Build and development](#build-and-development)), then start the launcher:

```bash
python launcher/tlou_launcher.pyw
```

It needs Python 3 with Tkinter and Pillow. The bundled `launcher/release/python/python.exe` has both.

To start the game without the launcher:

```bash
python core/tools/probe_tlou.py --game "<game folder>" --boot --seconds 0
```

## Configuration

Most settings are changed in the launcher's **SETTINGS** tab, or in game under **Options → REVIVAL SETTINGS**.

| File or folder | What it holds |
|---|---|
| `tlou.ini` (in the saves folder) | The game's settings, written by both the launcher and the game. |
| `core/analysis/tlou-user/` | The default saves folder: saves, `tlou.ini`, the launcher's `launcher.json` and the shader cache. |
| `<saves>/trophy/` | `trophy00.txt` (the unlock history) and `names.txt` (trophy names and descriptions). |
| `core/analysis/tlou/boot.log` | The game's log. **F3** opens it. |
| `mods/<id>/mod.json` | A mod: `id`, `name`, `version`, `author`, `description` and `enabled`. |

**Environment variables:**

| Variable | What it does |
|---|---|
| `TLOU_CORE` | Points to the core folder. |
| `TLOU_UPDATE` | Points to the update folder. |
| `GOW3_DATA_DIR` | Moves the player data folder. |
| `GOW3_*` | Diagnostic switches, listed in `gow3_pc/README.md`. |

> Never commit `analysis/tlou-user/`. It holds your saves, your settings and your Discord sign-in.

## Build and development

The runtime builds with **MSYS2's CLANG64 toolchain**. The package list is in [`gow3_pc/packaging/windows/README.md`](https://github.com/TLOUR/core/blob/main/gow3_pc/packaging/windows/README.md).

| Task | Command |
|---|---|
| Get the bundled libraries | `git submodule update --init --recursive` (in `core`) |
| Build the runtime | `gow3_pc/build.sh`. The result is `gow3_pc/out/gow3-probe.exe`. |
| Build and run a unit test | `cmake --build gow3_pc/out/gpu --target menu-exit-hook-test` |
| Run the launcher from source | `python launcher/tlou_launcher.pyw` |
| Build the starters | `launcher/build-starters.sh "TLOU Launcher.exe" "TLOU Game.exe"` |

### Development recommendations

- **Conventions:** follow the conventions already in the code, and explain *why* in comments, with the date of the finding.
- **Focus:** keep each change focused on one thing.
- **Testing:** test in game, and check that `boot.log` has no `Fault:` or `ASSERTION` lines.
- **What not to commit:** saves, settings, sign-in data, shader caches, logs or build output.

## Contributing

Contributions are welcome. Open each change against the repository it belongs to: `core` for the runtime, `launcher` for the launcher.

1. Check existing issues before starting larger work.
2. Create a branch for your change.
3. Test the change in game.
4. Open a pull request that explains what changed and why, with screenshots or log lines where they help.

**Checklist:**
- [ ] The change has a clear purpose and follows the code's conventions.
- [ ] It was tested in game, and `boot.log` shows no faults.
- [ ] No saves, sign-in data or other personal data are included.

## Code of conduct

Be respectful and constructive. Harassment, discrimination, personal attacks and deliberately disruptive behaviour are not accepted.

## Bug reports and feature requests

**A bug report should include:**
- The part affected (core or launcher) and what happened.
- The steps to reproduce it.
- What you expected instead.
- Your `core/analysis/tlou/boot.log`, with personal paths removed.
- Your Windows version, graphics card and driver, and the settings you used.
- Where in the game it happens.

**A feature request should explain** the problem it would solve and how it should work.

## Security

Please don't post vulnerabilities, credentials or private files in public issues. Report security problems to the maintainers privately.

## Third-party software

Core builds on these:
- [shadPS4](https://github.com/shadps4-emu/shadPS4)'s video core
- SDL3
- Vulkan
- FSR
- FFmpeg
- Boost
- fmt
- glslang and the SPIR-V tools
- sirit
- xbyak
- Zydis
- magic_enum
- miniz
- LibAtrac9

The launcher uses Python, Tkinter and Pillow.

Each of these keeps its own license. The release package's `licenses` folder lists them.

## Disclaimer

**The Last of Us | Revival is an independent, community-driven project. It is not affiliated with, endorsed by, sponsored by or connected to Naughty Dog, Sony Interactive Entertainment or any other rights holder.**

*The Last of Us* and related names, characters, images and trademarks belong to their owners. The project ships no game files: you need your own copy of the game.

## License

The runtime includes the shadPS4 video core, which is licensed under the **GNU GPL v2 or later**, so the runtime is distributed under the GPL v2 or later. Bundled libraries keep their own licenses.

## Project status

**In active development.** Expect bugs, and frame-rate drops in heavy areas.

- [Releases](../../releases)
- [Issues](../../issues)

---

<p align="center">
  <sub>Made with care by The Last of Us | Revival contributors.</sub>
</p>
