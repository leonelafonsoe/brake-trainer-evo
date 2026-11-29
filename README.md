<h1 align="center">Brake Trainer EVO</h1>

<p align="center">
  <strong>Learn your own braking points. Hear them coming.</strong><br>
  <sub>Assetto Corsa EVO · Windows desktop companion</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-informational" alt="Python 3.11+" />
  <img src="https://img.shields.io/badge/Platform-Windows-lightgrey" alt="Windows" />
  <img src="https://img.shields.io/badge/PySide6-6.6%2B-blue" alt="PySide6" />
  <img src="https://github.com/leonelafonsoe/brake-trainer-evo/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI" />
  <img src="https://img.shields.io/badge/License-PolyForm%20Noncommercial%201.0.0-blue" alt="License" />
</p>

<p align="center">
  <img src="docs/images/overlay-learning.png" alt="The Brake Trainer EVO overlay while driving" width="420"><br>
  <sub>The overlay, rendered with the app's own widgets over a placeholder background.</sub>
</p>

A companion app for **Assetto Corsa EVO** that learns where *you* brake on every track and car, then beeps as you approach those points. A small transparent HUD shows the details.

**Quick links:** [Documentation](docs/GUIDE.md) · [Releases](https://github.com/leonelafonsoe/brake-trainer-evo/releases) · [Issues](https://github.com/leonelafonsoe/brake-trainer-evo/issues)

> [!IMPORTANT]
> **This is a heavily "vibe coded" project.** Almost all code and documentation was written by an AI
> assistant ([Claude](https://www.anthropic.com/claude), by Anthropic) in conversation with the
> maintainer, who steers the work and play-tests it. There are automated tests, but no formal code
> review or long-term field testing: expect rough edges, read the code first and report bugs.
> AI-assisted PRs are welcome with a human check; see [CONTRIBUTING.md](CONTRIBUTING.md) and
> [how this was built](#how-it-was-built).

## Overview

Assetto Corsa EVO has no in-game app system, so this runs beside the game as a separate Windows application. It reads the telemetry the game publishes through shared memory, watches where you start braking, and stores the best braking points per track and car. On later laps it plays audio cues as those points come up, while a transparent overlay shows distance, pedal pressure and sector colours without taking your eyes off the road. The app only *reads* game data; it does not modify the game or its files. It is an independent hobby project, not an official Assetto Corsa EVO feature.

## Features

- **Audio cues**: a low beep shortly before each learned braking point, a high beep at the point. Works in every display mode, so you can keep your eyes on the road.
- **Learns by itself**: no setup per track. It watches where you start braking, keeps your best sectors and uses the median of your fastest runs as the cue point.
- **Per track and per car**: every combination has its own marks. A new car borrows another car's points as a rough starting guide.
- **Careful about what it learns**: ignores the warm-up lap, pit laps, invalidated laps and off-track moments, and can be **paused** during a race so your marks stay untouched.
- **Transparent HUD**: next braking point distance, live brake bar, F1-style sector colours and a status line. It can stay on top of the game.
- **Settings window** for sounds, detection thresholds, sectors and overlay look. The Data tab can delete a run, a sector or a whole track and car; the About tab has the credits.
- **Has its own icon** (taskbar, tray, installer), and closes itself when the game exits while keeping a tray icon, your settings and rotating logs.

## Architecture

```mermaid
flowchart LR
  G[Assetto Corsa EVO] -->|shared memory| T[telemetry.py]
  G -->|log file| L[gamelog.py]
  T --> TL[timeline.py] --> E[engine/]
  L --> E
  E --> U[audio, worker and UI]
  E <--> S[(storage.py)]
```

The adapters are where the app touches the SDK, the game log, `tasklist`, `winsound` or the environment. `timeline.py` interpolates line crossings between telemetry frames, and `engine/` holds the pure learning and cue logic. A worker thread owns the engine and publishes immutable `ViewState` objects to the UI, so the interface never calls learning code directly. Persistence writes per track and car JSON files atomically through injected I/O.

This separation keeps the engine, storage and telemetry logic testable without a display, the game or Windows. More detail: [Design notes](docs/DESIGN.md).

## Stack

| Layer | Technology | Version |
|---|---|---|
| Runtime | Python | 3.11+ |
| UI | PySide6 (Qt for Python) | `>=6.6,<7` |
| Telemetry | [acevo-sdk](https://github.com/glebulon/acevo-sdk) | `>=0.2.2,<0.3.0` |
| Packaging | PyInstaller, Inno Setup | PyInstaller `>=6.6` |
| Tooling | uv, ruff, mypy (strict), pytest, pre-commit | — |

## Quick start

### Prerequisites

- Windows 10/11 and Assetto Corsa EVO.
- For source builds: Python 3.11 or newer and [uv](https://docs.astral.sh/uv/).

### Install a release

Get a build from the [Releases page](https://github.com/leonelafonsoe/brake-trainer-evo/releases):

- **`BrakeTrainerEvo-<version>-setup.exe`**: installer for the current user, no admin rights needed.
- **`BrakeTrainerEvo-<version>-windows.zip`**: portable, unzip and run `BrakeTrainerEvo.exe`.
- **Nightly**: a pre-release rebuilt after every change to `main`, for trying the newest code.

The programs are not code-signed, so Windows SmartScreen may warn the first time (see [Troubleshooting](docs/GUIDE.md#installing-and-running)); signing is a planned improvement, but there is no signing step yet. Each versioned release lists its changes and has `SHA256SUMS.txt` to verify the installer and zip. The rolling Nightly pre-release has only the portable zip.

### Run from source

```powershell
git clone https://github.com/leonelafonsoe/brake-trainer-evo
cd brake-trainer-evo
uv sync --extra dev
uv run python -m brake_trainer
```

Start it before or after the game. For the overlay to show over the game, run the game in **borderless / windowed** mode (a normal window cannot draw over exclusive fullscreen; the beeps work either way).

### Build the executable

```powershell
uv run python scripts/build_exe.py            # dist\BrakeTrainerEvo\BrakeTrainerEvo.exe (+ a .zip)
uv run python scripts/build_exe.py --onefile  # a single .exe (slower start, more antivirus false alarms)
```

An installer script for [Inno Setup](https://jrsoftware.org/isinfo.php) is in `packaging/installer.iss`. The folder build is recommended: settings, learned data and logs live in `%APPDATA%\BrakeTrainerEvo\`, so the program folder can be moved or deleted freely.

## Using it

1. **Drive out of the pits.** The first lap is a **warm-up lap**: nothing is learned (cold tyres and brakes make you brake early). On a new track the app also waits for the game's sector lines from its log and says "Waiting for the game's sector lines" while it does.
2. **Keep driving.** From the second lap on, each finished sector is saved if it is among your fastest. The sector bar fills with colours and beeps start as soon as there are marks ahead.
3. **Next time**, everything is loaded from disk and cues work from the first lap.

### The overlay

| Element | Meaning |
| --- | --- |
| Top line | Track and car, with a dot: grey = waiting for the game, amber = game running, green = live |
| NEXT BRAKE / BRAKE | Distance to the next learned point (white, amber when the warning is due, red at the point), and your live brake pedal with speed |
| Sector bar | One segment per game sector, sized to its real share of the lap. Grey = not driven, yellow = slower than your kept runs, green = among your fastest, purple = your fastest; a white outline marks the current sector |
| Status line | What matters now: a sector that won't count, learning paused, warm-up, the last result, the reference car or a summary |

**Controls.** Drag the overlay to move it. Hover it for pause/resume (⏸/▶), settings (⚙) and quit (✕). Right-click for the same actions plus *Always on top* and *Reset position*. The tray icon has the same toggles, including *Overlay click-through*. The overlay opens at the top centre of the main screen by default. The `Ctrl+Alt+P` hotkey pauses or resumes learning globally, so it works with the game focused; change it in Settings → App (empty = off).

## Configuration

Settings live in `%APPDATA%\BrakeTrainerEvo\settings.json` and are edited in the settings window. Changes apply immediately; a few, such as a new reference car or a lower kept-run count, re-read or rebuild the stored marks.

| Setting | Key | Default | Purpose |
|---|---|---|---|
| Volume | `volume` | 0.6 | Loudness of the beeps, from 0 to 1 |
| Warning lead time | `warn_lead_s` | 1.6 s | How long before the point the low beep sounds |
| "Brake now" window | `brake_now_m` | 8 m | Distance at which the high beep sounds |
| Braking starts above | `brake_threshold` | 0.25 | Pedal position that starts a braking event |
| Fastest runs kept per sector | `kept_runs` | 3 | Runs used for the median cue point |
| Pause hotkey | `pause_hotkey` | `Ctrl+Alt+P` | Global pause/resume combination |

Every setting, with its range and effect, is in the [settings reference](docs/SETTINGS.md).

## Development

```powershell
uv sync --extra dev
uv run pre-commit install
uv run ruff format .       # format
uv run ruff check .        # lint
uv run mypy                # type check (strict)
uv run pytest              # tests
uv run python scripts/gen_settings_doc.py   # regenerate docs/SETTINGS.md
```

The app runs on Windows only, but the engine and most tests run on Linux and macOS; set `QT_QPA_PLATFORM=offscreen` for the UI tests there. See [CONTRIBUTING.md](CONTRIBUTING.md) for the contribution rules, [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) for setup and change recipes, and [AGENTS.md](AGENTS.md) if you use an AI agent.

## Testing

CI runs the gates on Ubuntu (Python 3.11 and 3.12) and Windows (3.12), then builds and smoke-tests the packaged app on Windows. Run them locally before calling a change done:

```bash
uv sync --locked --extra dev
uv run pre-commit run --all-files
uv run ruff format --check .
uv run ruff check .
uv run mypy
uv run mypy --platform win32
uv run pytest -q -W error
uv run pytest -q -W error --cov
uv run python scripts/gen_settings_doc.py --check
```

Warnings are errors, each test has a 60-second timeout, and coverage has a floor in `pyproject.toml`. Coverage is measured on the Linux 3.12 leg. The workflow is the source of truth: [ci.yml](.github/workflows/ci.yml).

## Deployment and release

There is no hosted service: distribution is GitHub Releases. GitHub Actions builds the Windows artifacts and the [release pipeline](docs/DEVELOPMENT.md#release-pipeline) publishes a versioned release with the installer, the portable zip and `SHA256SUMS.txt`. A separate workflow refreshes the Nightly pre-release after every change to `main`; it carries only the portable zip. Pull requests also get a downloadable Windows build artifact, but nothing is published from it.

## Project structure

```text
src/brake_trainer/
  models.py        data types
  outcomes.py      typed sector outcomes and their driver-facing wording
  config.py        settings (frozen dataclass, validated, JSON)
  settings_spec.py settings metadata: labels, ranges, tabs and defaults
  engine/          braking-point learning and cues (pure logic: engine, passes, lines,
                   limits, cues, state, constants)
  timeline.py      position history and interpolated line crossings
  fileio.py        atomic JSON writes shared by settings and learned data
  storage.py       per track + car persistence
  telemetry.py     acevo-sdk adapter, restart watchdog, game-exit detection
  gamelog.py       follows the game's log for sector splits and cuts
  audio.py         generated beeps (no audio files)
  hotkey.py        global pause hotkey: parse it and keep the registration in sync
  metadata.py      app/build/save provenance for stored files
  paths.py         per-user app, data and log folders
  buildinfo.py     which build this is (commit or packaged identifier)
  logsetup.py      logging: rotating file + console, verbose mode
  controller.py    settings application and shutdown policy (no Qt)
  app.py           wiring, tray icon
  ui/              overlay, settings/ (window, form, diagnostics/data/about pages), status line,
                   icon, worker thread, theme, Win32 hotkey filter
tests/             pytest: engine scenarios, storage, config, telemetry, status line, docs
scripts/           build_exe.py, make_icon.py, gen_settings_doc.py, release_notes.py, bump_version.py
packaging/         PyInstaller entry point, installer script, icon
.github/           CI, nightly and release workflows, issue and PR templates
docs/              documentation
```

The engine, storage and telemetry layers have no Qt dependency, so most behaviour is tested
without a display, the game or Windows.

## Documentation

| Document | What is in it |
| --- | --- |
| [Guide](docs/GUIDE.md) | Braking events, sectors, warm-up, cues, colours, status line and troubleshooting |
| [Settings reference](docs/SETTINGS.md) | Every setting with defaults, ranges and effect |
| [Design notes](docs/DESIGN.md) | Architecture and the reasoning behind the main decisions |
| [Development](docs/DEVELOPMENT.md) | Setup, checks, architecture map, recipes and release pipeline |
| [Roadmap](docs/ROADMAP.md) | Remaining ideas, open decisions and the next tasks |
| [Game data and files](docs/GAME_DATA.md) | Game data, SDK quirks, log format, storage and compatibility |
| [Security policy](SECURITY.md) | How to report a vulnerability privately |

## Limitations

- Assetto Corsa EVO is in Early Access and the telemetry SDK is alpha: data fields may change between game updates. The app is Windows-only because it uses the game's shared memory, `tasklist` and `winsound`.
- Braking points depend on car, setup, tyres and conditions; a borrowed reference is a hint, not a truth. A braking zone very close to the start/finish line can also wobble between the last and first sector. More in [Design notes](docs/DESIGN.md#known-limitations-and-ideas).
- Track limits follow the game. The game buffers its log, so a cut can be read a minute later; each line is attributed by its own time, and an infraction the game does not locate cannot be pinned to a sector. More in [track limits](docs/GAME_DATA.md#track-limits).

### How it was built

The code, tests and documentation were written by [Claude](https://www.anthropic.com/claude) over a long conversation with the maintainer, who decides what to build and play-tests it in Assetto Corsa EVO. The learning engine, settings, storage and status line are covered by automated tests; the packaged build is smoke-tested in CI. **Real game behaviour** — telemetry values, the overlay over the game, the beeps, game-exit detection and the Windows build — has only been checked by the maintainer, because the AI could not run the game or Windows. Treat this as hobby software: it may have bugs the tests do not cover, the AI can be confidently wrong, and a claim about the game in a document or comment should be checked. AI-assisted PRs are welcome with a human check; see [CONTRIBUTING.md](CONTRIBUTING.md#ai-assisted-contributions).

## Credits

This project would not exist without the work of others:

- **[acevo-sdk](https://github.com/glebulon/acevo-sdk) by Gleb Zverinskiy** (MIT, [PyPI](https://pypi.org/project/acevo-sdk/)): the library that reads Assetto Corsa EVO's shared-memory telemetry. Every number this app uses comes through it. Thank you for making it.
- **[Brake Trainer](https://www.overtake.gg/downloads/brake-trainer.32511/) by AugGust** (OverTake.gg, 2020): the original app for the first Assetto Corsa that learns your braking points and beeps as you approach them. This project is a from-scratch reimplementation of that idea for Assetto Corsa EVO, which has no in-game app system. **No code from it was used**; the concept, the name and the audio-cue approach are all AugGust's. If you play the original Assetto Corsa, go and use theirs.
- **NaniTheCat** ([review](https://www.overtake.gg/downloads/brake-trainer.32511/review/317056/) on the original app): described keeping the best sector's braking points from valid laps and combining the best of several laps, an idea this project also builds on.
- **[PySide6 / Qt for Python](https://doc.qt.io/qtforpython-6/)** for the interface, and the maintainers of PyInstaller, pytest, ruff and mypy. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Disclaimer

This is an independent, unofficial tool. It only *reads* the telemetry the game publishes; it does
not modify the game or its files. I have not checked the game's terms or any server's rules about
telemetry tools in online sessions, so use it at your own risk and check before using it online.
"Assetto Corsa" is a trademark of its owners and this project is not affiliated with them.

## License

[PolyForm Noncommercial License 1.0.0](LICENSE). In plain words: you are free to use, copy, modify, fork and share this software, and to send pull requests, for any **non-commercial** purpose (personal use, hobby projects, learning, charities, schools and so on). You may **not sell it or use it for commercial purposes**. If you share it, keep the license and the `Required Notice` line in [LICENSE](LICENSE). The license text is the legally binding part; this paragraph is only a summary. Third-party components and credits are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

This is an independent, unofficial tool. It only reads the telemetry the game publishes; it does not modify the game or its files. The game's terms and any server's rules about telemetry tools in online sessions have not been checked, so use it at your own risk and verify before using it online. The audio-cue concept comes from [Brake Trainer](https://www.overtake.gg/downloads/brake-trainer.32511/) by AugGust for the original Assetto Corsa; no code from it was used. "Assetto Corsa" is a trademark of its owners and this project is not affiliated with them.
