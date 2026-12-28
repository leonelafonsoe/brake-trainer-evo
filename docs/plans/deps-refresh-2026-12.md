# Technical Design Specification — dependency refresh, December 2026

**Spec branch:** `deps/refresh-2026-12`
**Base commit:** `9c2ac18957a070bc84ec79708f0b261267455c76` (`main`, "docs: Fix the README docs checks")
**Repositories:** `brake-trainer-evo` only
**Status:** draft for approval.

## 1. Objective

Settle the December 2026 dependency queue: refresh the transitive packages that Dependabot does not
open pull requests for, clear the `pip-audit` failure that is already red on `main`, replace the
stale `action-gh-release` 3.1.0 proposal with the current 3.1.1 release, and record the queue.

The queue is in a different shape from the November batch
([`deps-batch-2026-11-22.md`](deps-batch-2026-11-22.md)):

- the six open Dependabot pull requests are all green on every **required** check, and none needs a
  code change; the only red required-looking check is the advisory `audit` job, which fails because
  the **transitive** `filelock` 4.2.4 has 30 published advisories fixed in 4.2.12/4.3.0 and later;
- `uv lock --upgrade` would also bump the three direct dependencies already proposed by #88, #93 and
  #94, duplicating those pull requests and breaking the "merge the Dependabot branches as-is" rule;
- #95 proposes `softprops/action-gh-release` 3.1.0, but 3.1.1 was published on 25 December 2026 and
  fixes regressions in 3.1.0.

Deliverables:

1. a targeted lockfile refresh of the 24 transitive packages that are behind latest, moving
   `filelock` to 4.7.0 and leaving every direct dependency at its current version so the five
   remaining Dependabot pull requests still apply cleanly (Task 1);
2. `softprops/action-gh-release` moved to v3.1.1 in the two workflows that use it, superseding
   #95 (Task 2);
3. the refresh recorded in `docs/ROADMAP.md` and `CHANGELOG.md`, with the queue state dated at
   merge time (Task 3);
4. a merge order that lands this PR first (making `main` audit-clean before the Dependabot pull
   requests merge), then the five direct-update pull requests as-is, and closes #95 as superseded
   (Delivery).

## 2. Non-goals

- **No direct dependency bump in this spec.** `PySide6` 6.12.1 (#88), `mypy` 2.5.0 (#93) and `ruff`
  0.17.8 (#94) stay in their Dependabot pull requests, merged as-is. No `pyproject.toml` change.
- **No blanket `uv lock --upgrade`.** It would move the three direct packages and absorb those
  pull requests. Task 1 names the 24 transitive packages explicitly with `--upgrade-package`.
- **No edit to any `dependabot/…` branch.** They are merged as-is or rebased by Dependabot.
  #95 is closed as superseded, not edited.
- **No CI workflow change** beyond the two `action-gh-release` pins. `security.yml` and the gates
  stay as they are; the audit failure is fixed by the dependency, not by silencing the job.
- **No new Python tests.** There is no behaviour change; the existing pin, dependency and docs
  checks are the gate.
- **No version bump, no release, no changelog section cut.** 0.8.1 stays current; the entry goes
  under `## Unreleased`.
- **No `AGENTS.md` change.** The `## Loop` profile already describes the real triggers and checks.
- **New pull requests are out of scope.** If Dependabot opens another PR after this spec is signed
  off, it is a different batch.

## 3. Investigation (checked 28 December 2026)

### 3.1 The open queue

| PR | Branch | Package | Change | Files | Required checks | Audit |
|---|---|---|---|---|---|---|
| #95 | `dependabot/github_actions/softprops/action-gh-release-3.1.0` | `softprops/action-gh-release` | 3.0.4 → 3.1.0 | `nightly.yml`, `release.yml` | green | n/a (no `uv.lock`) |
| #94 | `dependabot/uv/ruff-0.17.8` | `ruff` | 0.17.6 → 0.17.8 | `uv.lock` | green | red (filelock 4.2.4) |
| #93 | `dependabot/uv/mypy-2.5.0` | `mypy` | 2.4.1 → 2.5.0 | `uv.lock` | green | red (filelock 4.2.4) |
| #92 | `dependabot/pre_commit/…ruff-pre-commit-0.17.8` | `ruff-pre-commit` | v0.17.6 → v0.17.8 | `.pre-commit-config.yaml` | green | n/a |
| #88 | `dependabot/uv/pyside6-6.12.1` | `PySide6` (+ addons/essentials/webengine/shiboken) | 6.12.0 → 6.12.1 | `uv.lock` | green | red (filelock 4.2.4) |
| #86 | `dependabot/github_actions/astral-sh/setup-uv-10.4.2` | `astral-sh/setup-uv` | 10.4.0 → 10.4.2 | the four workflows | green | n/a |

All six are `MERGEABLE`. #95 is stale: `v3.1.1` was published on 25 December 2026 (annotated tag
`9f4e577e47828b3cac2364788467c2c2707c8762` → commit
`4b16ca36ffa01f3b44351ceb81325d21f48602d5`). Its notes say it fixes 3.1.0 regressions (rerun of
renamed assets, unclear final publish responses).

### 3.2 The audit failure is `filelock` 4.2.4

The scheduled `Security` run on `main` (28 December, 15:02 UTC) and the push-triggered runs on
#94, #93 and #88 fail in the `audit` step with:

```text
Found 30 known vulnerabilities in 1 package
filelock 4.2.4   CVE-2026-144333 … CVE-2026-144405   fixed in 4.2.12 or 4.3.0+
```

`filelock` is transitive through `pre-commit` → `virtualenv`; the shipped app's runtime
dependencies (`PySide6`, `acevo-sdk`) are unaffected. It is still a real dev-toolchain finding and
it turns `main`'s Nightly red at the audit step on the next push (Nightly runs the gates with
`audit: "true"`). The `audit` job is advisory for merge purposes, but this spec treats clearing it as
an acceptance criterion. The local audit command from `security.yml` reproduces the same 30
findings on `main` at the base commit.

### 3.3 Why the refresh is targeted

`uv lock --upgrade --dry-run` at the base commit resolves 32 updates: 8 entries belonging to the
three direct-bump PRs (#94 `ruff`, #93 `mypy`, #88 `PySide6` and its five companion packages) and
24 transitive entries. Restricting the upgrade to the 24 transitive names with `--upgrade-package`
produces exactly those 24 updates and leaves every direct version untouched (verified with
`uv lock --dry-run` at the base commit):

| Package | Current | Target |
|---|---|---|
| `cachecontrol` | 0.14.4 | 0.15.0 |
| `certifi` | 2026.10.23 | 2026.11.20 |
| `charset-normalizer` | 3.5.2 | 3.5.3 |
| `coverage` | 7.17.0 | 7.18.1 |
| `cyclonedx-python-lib` | 11.12.0 | 11.14.0 |
| `distlib` | 0.4.4 | 0.4.5 |
| `filelock` | 4.2.4 | 4.7.0 |
| `idna` | 3.20 | 3.22 |
| `librt` | 0.16.0 | 0.17.0 |
| `markdown-it-py` | 4.2.0 | 4.4.0 |
| `msgpack` | 1.2.3 | 1.2.4 |
| `mypy-extensions` | 1.1.0 | 1.2.0 |
| `nodeenv` | 1.11.0 | 1.12.0 |
| `packaging` | 26.3 | 26.4 |
| `pip` | 26.2.2 | 26.3.1 |
| `platformdirs` | 4.13.5 | 4.16.0 |
| `py-serializable` | 2.1.0 | 2.2.0 |
| `pygments` | 2.21.0 | 2.21.1 |
| `pyinstaller-hooks-contrib` | 2026.9 | 2026.11 |
| `pyparsing` | 3.3.3 | 3.3.4 |
| `python-discovery` | 1.6.4 | 1.9.16 |
| `pyyaml` | 6.0.3 | 6.0.5 |
| `urllib3` | 2.8.0 | 2.8.1 |
| `virtualenv` | 21.14.13 | 21.19.0 |

Direct dependencies that must **not** change in T1: `acevo-sdk` 0.2.3, `PySide6` 6.12.0 (and
`pyside6-addons`/`pyside6-essentials` 6.12.0, `pyside6-pdf`/`pyside6-webengine` 6.12.0.140,
`shiboken6` 6.12.0), `pytest` 9.2.0, `pytest-asyncio` 1.5.0, `pytest-cov` 7.1.0, `pytest-timeout`
2.4.0, `pre-commit` 4.7.0, `pip-audit` 2.10.1, `ruff` 0.17.6, `mypy` 2.4.1, `pyinstaller` 6.22.3,
`setuptools` 84.2.1.

### 3.4 Why this PR merges before the Dependabot queue

Every push to `main` triggers Nightly, whose gates run `pip-audit` with `audit: "true"`. Merging
any of #88/#93/#94 first would keep `main` on `filelock` 4.2.4 and make Nightly fail until the
refresh lands. Merging this spec PR first makes `main` audit-clean before the direct bumps arrive;
the five direct-update PRs then merge as-is and stay green. The targeted refresh leaves their diffs
valid: `uv.lock` entries for ruff/mypy/PySide6 are untouched, and #93's `mypy` block is adjacent to
T1's `mypy-extensions` block but the two changes never touch the same lines. If a Dependabot PR
becomes unmergeable after this lands, the only repair is `@dependabot rebase` (never a hand edit).
A 3-way merge of a rebased Dependabot branch keeps `main`'s filelock 4.7.0; verify that after each
merge.

### 3.5 `action-gh-release` usage in this repository

The action is used twice: `nightly.yml:65` and `release.yml:114`, both at
`softprops/action-gh-release@8a0cd651e5b2365bd640854a3fa5dfc70e4875f3 # v3.0.4`. Nightly publishes
one asset (`BrakeTrainerEvo-nightly-windows.zip`); release publishes three distinct assets
(`BrakeTrainerEvo-<version>-windows.zip`, `-setup.exe`, `SHA256SUMS.txt`). No boolean inputs
(`draft`, `overwrite_files`, `prerelease` is the workflow expression, not an input) or glob patterns
are passed, so the 3.1.0 safety rules (unique asset names per local path, verified uploads, no
unintended deletions) and the 3.1.1 fixes (renamed-file reruns, publish-response reconciliation) do
not require an input change. The Node 24 runtime is unchanged from 3.0.4.

## 4. Constraints

1. `uv.lock` is only ever changed by `uv`, never by hand; `uv sync --locked` and CI's
   `uv sync --locked --extra dev` prove it.
2. One branch per spec (`deps/refresh-2026-12`), tasks as commits on it, one PR.
3. No code, test, `pyproject.toml`, `AGENTS.md`, or CI file outside the file maps.
4. Do not hand-edit any `dependabot/…` branch; do not merge before the required checks.
5. Any relative Markdown link written in this spec must stay inside a fenced block if it is
   illustrative; real links added to `docs/ROADMAP.md` must resolve from `docs/`.
6. A skipped candidate check is recorded and the user is asked for explicit acceptance before
   merging.

---

## Task 1 — Refresh the transitive lock and clear the audit blockers

**Task ID:** T1
**Depends on:** nothing (branch base `9c2ac18`).

### Outcome

`uv.lock` advances the 24 transitive packages in §3.3, including `filelock` 4.2.4 → 4.7.0. The
locked audit exits clean (`No known vulnerabilities found`), while every direct dependency keeps
its current version so the five open Dependabot PRs remain applicable and merge as-is.

### Current behaviour

`uv.lock` pins `filelock` 4.2.4 (and the 23 other packages at the versions in §3.3). The
`security.yml` audit over the exported locked requirements prints 30 advisories for `filelock` and
exits 1; the same audit runs inside Nightly on the next push to `main`. Direct pins are current
except the three covered by #88/#93/#94.

### File map

| File | Change |
|---|---|
| `uv.lock` | regenerate with `uv lock --upgrade-package …` for the 24 names in §3.3; no hand edits |
| `docs/plans/deps-refresh-2026-12.md` | already written; commit it unchanged |

Nothing else.

### Design

1. Confirm a clean working tree and the spec branch. Record `uv --version` (the base check used
   uv 0.13.1; the lockfile header is `version = 1`, `revision = 5`).
2. Run exactly this targeted lock command from the repository root (rewrap line continuations as
   needed, keep all 24 flags):

   ```bash
   uv lock \
     --upgrade-package cachecontrol \
     --upgrade-package certifi \
     --upgrade-package charset-normalizer \
     --upgrade-package coverage \
     --upgrade-package cyclonedx-python-lib \
     --upgrade-package distlib \
     --upgrade-package filelock \
     --upgrade-package idna \
     --upgrade-package librt \
     --upgrade-package markdown-it-py \
     --upgrade-package msgpack \
     --upgrade-package mypy-extensions \
     --upgrade-package nodeenv \
     --upgrade-package packaging \
     --upgrade-package pip \
     --upgrade-package platformdirs \
     --upgrade-package py-serializable \
     --upgrade-package pygments \
     --upgrade-package pyinstaller-hooks-contrib \
     --upgrade-package pyparsing \
     --upgrade-package python-discovery \
     --upgrade-package pyyaml \
     --upgrade-package urllib3 \
     --upgrade-package virtualenv
   ```
3. Inspect the generated diff in `uv.lock` and verify only the 24 names in §3.3 changed, each to the
   listed target. If any other package changed, or a direct dependency in §3.3 changed, stop and
   report — do not edit `uv.lock` by hand and do not force versions. If a named package resolves to
   a newer release than the table, stop and report for the spec to be revised.
4. Run `uv sync --locked --extra dev` so the working environment matches the lock (`.venv` is
   ignored; not part of the diff).
5. Run the audit command from `security.yml` on the new lock and confirm it exits 0:

   ```bash
   uv export --locked --all-extras --no-hashes --format requirements-txt \
     > /tmp/opencode/requirements-audit.txt
   uv run --locked --no-sync pip-audit -r /tmp/opencode/requirements-audit.txt \
     --no-deps --disable-pip --desc
   ```

### Tests

No new tests: there is no behaviour change, and the lockfile is a generated artifact. Existing
`tests/test_release_tools.py` guards the locked-sync and Dependabot invariants; `test_docs_links.py`
covers the spec file once committed.

**Required proofs** (report every command and its exact result):

1. `git diff --stat` and `git diff -- uv.lock`: only `uv.lock` plus the new spec; exactly the 24
   packages above changed; direct list in §3.3 unchanged.
2. `uv sync --locked --extra dev` → exit 0.
3. The audit command above → exit 0 with `No known vulnerabilities found` (the pre-change version
   reports 30 vulnerabilities for `filelock` 4.2.4).
4. Fast gate:
   ```bash
   uv run ruff format --check . && uv run ruff check . && uv run mypy
   uv run pytest -q -W error tests/test_release_tools.py
   ```
5. Full suite on the new environment (dependency compatibility check):
   ```bash
   uv run pytest -q -W error
   ```

### Acceptance criteria

1. `uv.lock` changes exactly the 24 packages in §3.3 to the listed versions; no direct dependency
   changes (evidence: parsed lock diff).
2. `uv sync --locked --extra dev` exits 0.
3. The exported-requirements `pip-audit` command exits 0 and reports no known vulnerabilities.
4. Fast gate and full test suite exit 0; `uv.lock` is the only changed tracked file besides the
   spec.
5. `pyproject.toml`, `.pre-commit-config.yaml`, workflows, Python source and tests are untouched.
6. The spec file is present and unchanged from the approved text.

### Rollback

Revert the commit. `uv.lock` returns to `filelock` 4.2.4 and the 23 other previous pins; the audit
failure returns (advisory for merges but red on Nightly). Run `uv sync --locked --extra dev` to
restore the old environment. No runtime code, data or schema is involved.

---

## Task 2 — Move `action-gh-release` to v3.1.1 and supersede #95

**Task ID:** T2
**Depends on:** nothing. Independent of T1; same PR.

### Outcome

Both workflows that publish releases use `softprops/action-gh-release` at the v3.1.1 commit, and
Dependabot PR #95 (3.1.0) is superseded instead of landing a release later described as
regressed.

### Current behaviour

`nightly.yml:65` and `release.yml:114` pin
`softprops/action-gh-release@8a0cd651e5b2365bd640854a3fa5dfc70e4875f3 # v3.0.4`. Open PR #95
proposes 3.1.0 (`dependabot/github_actions/softprops/action-gh-release-3.1.0`), which is one
release stale. `v3.1.1` was published 25 December 2026 and its annotated tag peels to commit
`4b16ca36ffa01f3b44351ceb81325d21f48602d5`.

### File map

| File | Change |
|---|---|
| `.github/workflows/nightly.yml` | line 65: replace the action SHA and `# v3.0.4` comment with v3.1.1 |
| `.github/workflows/release.yml` | line 114: same replacement |

Nothing else.

### Design

1. In both files replace exactly:

   ```yaml
   uses: softprops/action-gh-release@8a0cd651e5b2365bd640854a3fa5dfc70e4875f3 # v3.0.4
   ```

   with:

   ```yaml
   uses: softprops/action-gh-release@4b16ca36ffa01f3b44351ceb81325d21f48602d5 # v3.1.1
   ```

   Keep the existing indentation and all inputs unchanged. Do not touch any `astral-sh/setup-uv`
   line (owned by #86), any other action, or the workflow logic.
2. Verify the SHA is the peeled commit of the v3.1.1 tag (`gh api
   repos/softprops/action-gh-release/git/tags/9f4e577e47828b3cac2364788467c2c2707c8762` or
   `git ls-remote`), and confirm it is 40 hex characters so the pin test accepts it.
3. No input changes are required (§3.5): the published asset names are unique per workflow, no
   boolean inputs are used, and no globs are passed.

### Tests

No new test. Existing `test_third_party_actions_are_pinned_by_commit_sha` accepts only 40-hex pins;
`pre-commit`'s `check-yaml` validates the workflows.

**Required proofs**:

1. `grep -rn "softprops/action-gh-release@" .github/workflows` → exactly two lines, both the new
   SHA with `# v3.1.1`; `grep -rn 8a0cd651e5b2365bd640854a3fa5dfc70e4875f3 .github` → no matches.
2. Fast gate:
   ```bash
   uv run ruff format --check . && uv run ruff check . && uv run mypy
   uv run pytest -q -W error tests/test_release_tools.py
   ```
3. `uv run pre-commit run --all-files` → all hooks pass (check-yaml, end-of-file-fixer,
   trailing-whitespace).

### Acceptance criteria

1. `nightly.yml` and `release.yml` use
   `softprops/action-gh-release@4b16ca36ffa01f3b44351ceb81325d21f48602d5 # v3.1.1`; no other line
   in either file changed.
2. The old SHA is absent from `.github/`.
3. The pin test and YAML/hook checks pass; fast gate exits 0.
4. The diff is limited to the two workflow lines (plus nothing else from this task).
5. In delivery, #95 is closed as superseded by this PR, with a comment naming the 3.1.1 bump.

### Rollback

Revert the commit. Both workflows return to 3.0.4. #95 can be reopened/merged manually if 3.1.0 is
ever wanted; it is not needed for 3.1.1. Publishing is unaffected beyond the action version.

---

## Task 3 — Record the refresh in the roadmap and changelog

**Task ID:** T3
**Depends on:** T1 and T2 (records their versions; can be committed after them in the same PR).

### Outcome

`docs/ROADMAP.md` states the 28 December refresh, the audit fix, the `action-gh-release` 3.1.1
change and the five direct-update pull requests still queued at merge time. `CHANGELOG.md` carries
one `### Changed` bullet under `## Unreleased`. Both are true on the tree this PR delivers.

### Current behaviour

`docs/ROADMAP.md` heading is `## State (24 November 2026)`; its newest state bullet is the
24 November dependency batch; the line `- No other pull request is open.` is false, and immediate
queue item 1 stops at the 22 November paragraph. `CHANGELOG.md` `## Unreleased` is empty.

### File map

| File | Change |
|---|---|
| `docs/ROADMAP.md` | state heading date, one new state bullet, replace the open-PR line, one paragraph in immediate queue item 1 |
| `CHANGELOG.md` | one `### Changed` bullet under `## Unreleased` |

Nothing else. In particular do not edit `AGENTS.md`, `docs/DEVELOPMENT.md` or any older plan.

### Design

**1. `docs/ROADMAP.md`, state.** Change the heading to:

```markdown
## State (28 December 2026)
```

After the "Dependency batch (checked 24 November 2026)" bullet, insert exactly:

```markdown
- **Dependency refresh (checked 28 December 2026):** the lock advances 24 transitive packages
  (including `filelock` 4.7.0, which clears the 30 `pip-audit` findings on 4.2.4, `virtualenv`
  21.19.0, `coverage` 7.18.1 and `pyyaml` 6.0.5) and `softprops/action-gh-release` moves to
  **3.1.1**, superseding #95. The full table and merge order are in
  [the refresh spec](plans/deps-refresh-2026-12.md).
```

Replace the line `- No other pull request is open.` with:

```markdown
- **Dependabot queue (checked 28 December 2026):** five direct-update pull requests are open and
  merge after this refresh, as-is: #86 (`astral-sh/setup-uv` 10.4.2), #88 (`PySide6` 6.12.1),
  #92 (`ruff-pre-commit` v0.17.8), #93 (`mypy` 2.5.0) and #94 (`ruff` 0.17.8).
```

(`#95` is covered by the new state bullet; it is closed as superseded and is not in the queue.)

**2. `docs/ROADMAP.md`, "Immediate queue" item 1.** After the 22 November paragraph, add exactly:

```markdown
The 28 December 2026 refresh is lock-only and workflow-only: 24 transitive packages advance in
`uv.lock` (including `filelock` 4.7.0, clearing the audit failure) and
`softprops/action-gh-release` moves to 3.1.1, superseding #95. The merge order — this refresh
first, then the five open direct-update pull requests as-is — is in
[the refresh spec](plans/deps-refresh-2026-12.md).
```

The blocks above are shown fenced because this spec lives under `docs/plans/`: the same relative
link written here would resolve to `docs/plans/plans/…` and break `tests/test_docs_links.py`. The
real `docs/ROADMAP.md` links resolve from `docs/` to `docs/plans/deps-refresh-2026-12.md`.

**3. `CHANGELOG.md`.** Add under `## Unreleased`:

```markdown
### Changed

- Dependencies refreshed: 24 transitive packages in `uv.lock` (including `filelock` 4.7.0, which
  clears the `pip-audit` findings in 4.2.4, and `virtualenv` 21.19.0) and
  `softprops/action-gh-release` 3.1.1. These are tooling updates with no change to the app's
  behaviour.
```

Wording must not claim the direct `ruff`/`mypy`/`PySide6` bumps have landed: they merge after this
PR and their entries are recorded by the release task.

### Tests

No new automated test; both files are prose. The existing link scanner validates the two new
relative links and the new spec file.

**Required proofs**:

1. `uv run pytest -q -W error tests/test_docs_links.py tests/test_docs.py` → exit 0 (links resolve;
   no existing doc rule regressed).
2. Fast gate:
   ```bash
   uv run ruff format --check . && uv run ruff check . && uv run mypy
   uv run pytest -q -W error tests/test_release_tools.py tests/test_docs_links.py
   ```
3. `uv run pre-commit run --all-files` → exit 0 (end-of-file-fixer, trailing-whitespace, check-yaml).

### Acceptance criteria

1. `docs/ROADMAP.md` has the 28 December heading, the new state bullet, the replaced queue line
   listing the five PRs and the new queue paragraph with all named versions and the spec link.
2. `CHANGELOG.md` has one `### Changed` bullet under `## Unreleased` matching the text above, and
   it does not claim the direct Dependabot bumps are already merged.
3. Relative links resolve (`tests/test_docs_links.py` passes); no link is written as a live link
   inside this spec.
4. No file outside the file map changed; fast gate exits 0.
5. `git diff --name-only` for the task is exactly `docs/ROADMAP.md` and `CHANGELOG.md`.

### Rollback

Revert the commit. Documentation only; no code, build or runtime behaviour depends on it. The
roadmap returns to the 24 November state and the changelog `## Unreleased` becomes empty again.

---

## 5. Delivery

### 5.1 Repositories and branches

| Repository | Spec branch | PR |
|---|---|---|
| `brake-trainer-evo` | `deps/refresh-2026-12`, created from `main` at `9c2ac18` | one PR carrying T1, T2 and T3 as three commits |

Tasks are commits on that branch, never separate branches. No `dependabot/…` branch is edited.

### 5.2 Deploy, candidate and environment

**No deploy, no staging, no deployed environment.** The profile's `access` is `none`; the
deployed-environment pass is **not applicable** and there is no unverifiable gap.

**Candidate step:** no shipped behaviour or runtime dependency changes (T1 is dev/tooling
transitive only, T2 is release/nightly publishing, T3 is docs), so the in-game `windows-build`
candidate check is **not applicable and recorded as not run**. The `windows-build` job still builds
and smoke-tests the executable as a required check. Per the profile, the architect asks the user
for explicit acceptance of the skipped candidate check before merging.

### 5.3 Required checks

On the spec PR and on every Dependabot PR merged afterwards, all five required jobs must pass:

- `checks`
- `tests (ubuntu-latest, 3.11)`
- `tests (ubuntu-latest, 3.12)`
- `tests (windows-latest, 3.12)`
- `windows-build`

The Security `audit` job is advisory. On the spec PR it is expected to appear (same-repository
branch push touching `uv.lock`) and to pass after T1; a stale red audit on a Dependabot PR's older
head does not block. Nightly runs `audit: "true"` on every push to `main`; its first run after the
spec PR merges must pass the audit step.

### 5.4 Merge order

Merge one pull request at a time, wait for required checks on each, and verify the version landed
in `main`'s `uv.lock` before moving on.

| # | PR / action | What lands | Why here |
|---|---|---|---|
| 1 | spec PR (`deps/refresh-2026-12`) | T1 + T2 + T3 | Makes `main` audit-clean (`filelock` 4.7.0) before any push-triggered Nightly or Dependabot PR can fail on it; lands `action-gh-release` 3.1.1 before #95 is closed |
| 2 | #94 | `ruff` 0.17.8 in `uv.lock` | Direct bump as-is; opens the ruff hook/lock window |
| 3 | #92 | `ruff-pre-commit` v0.17.8 hook | Closes the window one merge later; must be back-to-back with #94 |
| 4 | #93 | `mypy` 2.5.0 | Direct bump as-is; `mypy` block is adjacent to T1's `mypy-extensions` block, expect a clean 3-way merge or `@dependabot rebase` |
| 5 | #88 | `PySide6` 6.12.1 (and companions) | Direct bump as-is; same rebase rule |
| 6 | #86 | `astral-sh/setup-uv` 10.4.2 | Workflow-only; last so it is exercised by the following main/Nightly runs |
| — | close #95 | superseded by T2's 3.1.1 | Comment with the spec PR link; never edit the Dependabot branch |

Rules:

- Never hand-edit a `dependabot/…` branch. If a PR is not mergeable after the spec PR lands,
  comment `@dependabot rebase` and wait for a green run; do not resolve `uv.lock` by hand.
- After each Dependabot merge, verify `main`'s `uv.lock` still has `filelock` 4.7.0 (or newer) and
  the expected direct version; if a rebase re-resolves a package outside the expected names or a
  named version differs, stop and report before the next merge.
- If a required check goes red, stop; do not merge. Advisory `audit` red on an old Dependabot head
  is not a block, but Nightly's audit on the resulting `main` push must pass.
- The spec PR must not be rebased onto a Dependabot branch; enqueue Dependabot merges after it.

### 5.5 Post-merge

Nightly refreshes automatically from `main`; there is no submodule or release step. The dated
"checked 28 December 2026" queue entry in `docs/ROADMAP.md` may be closed out in a follow-up docs
change after the five Dependabot PRs merge; deliberately not part of this spec.

## 6. Risks and what will not be tested

| Risk | Mitigation |
|---|---|
| Lock resolution drifts from §3.3 because a newer release appeared or uv's resolver changed | Task 1 stops if any package outside the 24 moves or a named version differs; `uv.lock` is never hand-edited; rollback is one commit |
| `virtualenv` 21.19.0 / `python-discovery` 1.9.16 / `filelock` 4.7.0 change pre-commit behaviour | Full gate runs `pre-commit run --all-files`; full pytest suite; rollback re-pins the old toolchain |
| A later Dependabot rebase conflicts in `uv.lock` or re-resolves a direct bump | Spec PR lands first and touches only disjoint package entries; conflicts are resolved by `@dependabot rebase`, never hand; verify filelock stays ≥ 4.7.0 after each merge |
| `action-gh-release` 3.1.1 behaves differently when publishing (renamed-file reruns, unique asset names) | No boolean/glob inputs; unique asset names in both workflows; version pinned by SHA and comment; actual publish is only exercised by Nightly/tag, recorded as not tested on the PR |
| Merging the spec PR first makes Nightly run with `action-gh-release` 3.1.1 and the new lock before the direct bumps | That is the intended state; Nightly audit must pass; if Nightly fails on the spec merge, stop and report rather than merging further PRs |
| A Dependabot run opens or updates a PR mid-delivery | Out of scope; if #95 is re-resolved to 3.1.1 before closure, close it as superseded by T2 (same commit) and do not merge both |
| Audit failure is treated as a merge blocker though profile says advisory | Profile keeps `audit` advisory; T1 acceptance still requires the audit command to exit 0, and Nightly audit is verified after merge |

**Not tested by this spec, and to be reported as such:** an actual Nightly or tagged Release publish
with `action-gh-release` 3.1.1; the in-game candidate check (skipped; explicit acceptance
required); network-dependent pip-audit results beyond the recorded 28 December run; Windows-only CI
legs and the packaged build (CI's authority).
