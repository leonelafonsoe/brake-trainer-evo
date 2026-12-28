# AGENTS.md — working on Brake Trainer EVO

This file is the short map for contributors using an AI coding agent, and for the agents
themselves. It is not the manual: the detailed pages are linked.

## Read first

- [README.md](README.md) — what the app does and how to run it.
- [CONTRIBUTING.md](CONTRIBUTING.md) — contribution rules, fixtures, AI-assisted policy.
- [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) — full setup, checks and change recipes.
- [docs/DESIGN.md](docs/DESIGN.md) — architecture and the reasons behind it.
- [docs/GUIDE.md](docs/GUIDE.md) — the behaviour the tests protect, plus troubleshooting.
- [docs/GAME_DATA.md](docs/GAME_DATA.md) — storage formats, compatibility, game data and the log.
- [docs/ROADMAP.md](docs/ROADMAP.md) — pending ideas and open product decisions.
- [tests/fixtures/README.md](tests/fixtures/README.md) — real-evidence fixture rules.

## Setup

Python **3.11+** is required. The app runs on Windows only, but the engine and almost all tests
run on Linux and macOS.

```powershell
# Windows
uv sync --extra dev
uv run pre-commit install
```

```bash
# Linux/macOS — the offscreen Qt platform is required by the UI tests
uv sync --extra dev
uv run pre-commit install
export QT_QPA_PLATFORM=offscreen
```

Run it from source with `uv run python -m brake_trainer` (or `uv run brake-trainer`).

## Gates

Run all of these before calling a change done. CI runs the same gates (`.github/actions/gates/action.yml`
plus the pre-commit step):

```bash
uv sync --locked --extra dev
uv run pre-commit run --all-files
uv run ruff format --check .
uv run ruff check .
uv run mypy
uv run mypy --platform win32
uv run pytest -q -W error
uv run pytest -q -W error --cov   # enforces the coverage floor
uv run python scripts/gen_settings_doc.py --check
```

Before tagging a release, also run `uv run python scripts/release_notes.py --tag vX.Y.Z --check`.

- A warning is an error (`filterwarnings = ["error"]`). Fix the warning; do not filter it away.
- Each test has a 60-second timeout, so a hang fails instead of blocking CI.
- Coverage has a floor in `pyproject.toml`. Raise it when coverage improves; never lower it to
  make a change pass.
- Do not reformat or rewrite unrelated files to make a check pass.

## Architecture boundaries

Keep these boundaries; they are what makes the app testable and the data safe.

- **Pure logic** — `models`, `config`, `engine`, `storage`, `timeline`. No Qt. `engine` takes its
  I/O through the injected `TrackStore`; never import the UI from here.
- **Adapters** — `telemetry`, `gamelog`, `audio`, `paths`, `buildinfo`. This is the only code that
  touches the SDK, the game's log, `tasklist`, `winsound`, the environment or the filesystem.
  Inject side effects so tests can run without a game or a display.
- **Provenance** — `metadata` and the build/version from `buildinfo` assemble what a saved file
  records.
- **UI** — `ui/*`, `controller` and `app`. Thin. `ui/status.py` keeps the status-line decision as a
  pure function and `controller.py` keeps the settings/shutdown policy Qt-free, so both are testable
  without a display.

More detail and the thread diagram: [docs/DESIGN.md](docs/DESIGN.md).

## Threading and lifecycle

- The worker thread (`ui/worker.py`) owns the engine. The UI thread must **never** call
  `BrakeEngine.update`, `apply_settings`, `apply_pending` or a store write directly.
- The UI sends immutable values: `EngineWorker.update_settings(Settings)`,
  `request_edit(DataEdit)` and `request_stop()`. They are queued and applied on the worker.
- The worker publishes immutable `ViewState` objects through Qt signals. Do not share mutable
  engine state with the UI.
- Shutdown must flush exactly once. `request_stop()` must work before the thread starts and while
  the loop is still probing. Do not add a second `flush()`.
- A failed save, delete or edit must stay visible; never report a false success.

## Data safety and compatibility

- **Never overwrite a learned-data or settings file this build could not read.** Unsafe files are
  moved to `data/quarantine/`; if the move fails, the path is blocked and saves are refused.
- Saves are atomic: write a temporary file, `fsync`, `os.replace`. On failure, keep the previous
  file and remove the temporary one.
- `DATA_VERSION` guards the learned-data layout. Bump it when a change to `TrackData.to_dict`
  would make an older build misread a file, and add a fixture plus a round-trip/migration test.
- `SETTINGS_VERSION` guards settings. Bump it when renaming or retiring keys: a file with any other
  version is archived and the app starts from defaults. There is no migration code.
- Archive by move, do not delete, when a file is unusable. Deleting learned data is a user action.

Formats and the full policy: [docs/GAME_DATA.md](docs/GAME_DATA.md#files).

## Change recipes

Use the detailed recipes in [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md). In short:

- **New setting** — add a `SettingSpec` to `settings_spec.py`, add the matching typed field and
  default reference to `Settings`, regenerate `docs/SETTINGS.md`, and test the round-trip/clamping.
  If the engine uses it live, apply it in `apply_settings`.
- **Game-log parser** — start from a real, anonymized excerpt in `tests/fixtures/game_log/`; add
  the smallest test for `parse_line`/`line_time`; update `docs/GAME_DATA.md` if the format is
  explained there. Never invent a log format.
- **Learning or sectors** — use the synthetic `Driver` in `tests/conftest.py`; keep crossings
  interpolated between frames; test the boundary, teleport and deferred-line cases you touch.
  Update `docs/GUIDE.md`.
- **Storage schema** — bump the version, keep an old fixture loading, test round-trip and failure
  paths, and update `docs/GAME_DATA.md`.
- **UI** — add an offscreen test (module-level `pytest.mark.usefixtures("close_qt_windows")` for
  widgets); feed `ViewState` in, assert what is shown. Do not put learning logic in the UI.
- **Release** — follow [the release pipeline](docs/DEVELOPMENT.md#release-pipeline). Bump once, add
  the changelog section, run the release check, then push the tag. The workflow is fail-closed.

## Fixtures

Real evidence beats an assumption. Add the smallest excerpt that proves one behaviour under
`tests/fixtures/`, remove names/IDs/paths, and note the game/app build in that folder's README.
Add a new fixture instead of silently replacing an old one. App logs are evidence, not test
input. Full rules: [CONTRIBUTING.md](CONTRIBUTING.md).

## Docs and generated files

- `docs/GUIDE.md` — behaviour and troubleshooting.
- `docs/DESIGN.md` — why.
- `docs/GAME_DATA.md` — game data, SDK, game log, file formats and compatibility.
- `docs/ROADMAP.md` — pending work and product decisions.
- `docs/SETTINGS.md` is generated. **Never hand-edit it**; run
  `uv run python scripts/gen_settings_doc.py`.

Link instead of duplicating a long explanation, and keep each page owning one job.

## Release and versioning

- The version lives in `pyproject.toml` and `src/brake_trainer/__init__.py`; they must match.
- This branch targets **0.8.1**. Bump only as part of a release.
- A version tag must match the project version and have a non-empty changelog section; `## Unreleased`
  must be empty when tagging.
- Pre-release tags use the hyphen form (`v0.4.0-rc1`); the Release workflow treats only those as
  pre-releases.
- The release asserts the installer, zip and checksums, and stamps the commit into the build.

## Definition of done

A change is done when the gates pass, behaviour has a test, `CHANGELOG.md` has a line under
`## Unreleased`, and the affected docs are updated.

## Never do

- Never put Qt in the core modules or call the engine from the UI thread.
- Never overwrite a file the app could not read, or hide a failed write.
- Never invent game fields, log formats, measurements or test results.
- Never lower the coverage floor, silence a warning globally, or delete a test to make a change pass.
- Never commit a full game log, personal data, credentials or generated build output.
- Never do a large unreviewed refactor in a bug-fix change.

<!-- loop:begin -->

## Loop

The `/loop` workflow (architect → builder → reviewer) uses this profile.

- **Repositories:** `brake-trainer-evo` only. There are no submodules or sibling repositories, so
  every spec touches one repository and has one PR.
- **Spec directory:** `docs/plans/`.
- **Branch:** one branch per spec, named by change type and kebab-case topic — `deps/…`,
  `refactor/…`, `docs/…`, `release/…`. Tasks are commits on that branch, never separate branches.
  Dependabot's own `dependabot/…` branches are merged as-is, never edited by hand.
- **Fast gate** (after every task):
  `uv run ruff format --check .` → `uv run ruff check .` → `uv run mypy` →
  `uv run pytest -q -W error <focused paths>`.
- **Full gate** (once, in Phase 3, before the PR): the "Gates" list above, in full — pre-commit
  `--all-files`, both ruff steps, both `mypy` passes (including `--platform win32`), `pytest`
  without and with `--cov`, and `gen_settings_doc.py --check`.
- **Deploy:** none. Nothing is deployed or staged from a PR.
- **Required checks:** the CI jobs `checks`, `tests (ubuntu-latest, 3.11)`,
  `tests (ubuntu-latest, 3.12)`, `tests (windows-latest, 3.12)` and `windows-build`. The Security
  workflow (`audit`) runs on its own schedule and on pushes that change `uv.lock` or
  `pyproject.toml`, so it may not appear on a pull request at all; it is advisory for merge
  purposes.
- **Candidate step:** the PR's `windows-build` artifact, downloaded and driven in-game on a Windows
  PC with the game installed. This is a human step that the loop cannot perform.
- **Merge order:** single repository, so no cross-repository ordering. Merge only after the required
  checks pass **and the candidate gate below has been answered by the user**. Nightly then refreshes
  automatically from `main`; there is no post-merge step. A versioned release is a separate task and
  is not run as part of a spec.

### Candidate gate (blocking before every merge)

The candidate gate is separate from design sign-off, permission to push or open a PR, and the
required checks. None of those answers it.

- **Stop after the required checks pass.** The architect asks the user one standalone question that
  names every PR to be merged (number and commit SHA) and its `windows-build` artifact or run link:
  "Will you test the candidate in-game, or do you explicitly defer testing to the pre-release
  candidate from `main`?"
- **No merge until the user answers that question.** A generic "sign off", "go", or approval given
  earlier is not an answer to the candidate gate, and silence is not an answer.
- **Accepted answers are explicit:** (a) "tested in-game at `<commit/artifact>` — pass", or (b)
  "defer in-game test to pre-release from `main`". Any other reply means stop and ask again.
- **The gate applies to every PR in the delivery queue, in order.** Dependabot and other queued PRs
  are not merged automatically after the spec PR; each merge stops at the gate. A waiver or
  deferral must name the PRs and commits it covers.
- **No "not applicable" without the user.** A PR that changes shipped behaviour, runtime or bundled
  dependencies, packaging, or build/publish workflow requires the gate unless the user explicitly
  waives it by name.
- **Deferred is not passed.** Record a deferral as deferred (not tested), with the commit SHA(s),
  in the delivery report and merge record. Do not tag a release until the user confirms the in-game
  test of the candidate from `main` passed.
- **Record the outcome** for every merged PR in the delivery report: tested or deferred, who
  tested, commit SHA, artifact or run link, and result.

### Deployed environment

- **Access:** `none`. This is a desktop/game build; there is no container, public URL, or browser
  target to inspect.
- **Candidate step:** handled by the blocking candidate gate above; the reviewer records it as not
  run until the user answers, and the architect does not merge on a reviewer PASS or a prior
  sign-off.
- **Browser:** `none`.

<!-- loop:end -->
