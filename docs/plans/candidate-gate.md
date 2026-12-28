# Technical Design Specification — blocking candidate gate in the Loop profile

**Spec branch:** `docs/candidate-gate`
**Base commit:** `53748ab700a711f3e12de599552be551e0b394f4` (`main`, "Merge pull request #86 …")
**Repositories:** `brake-trainer-evo` only
**Status:** approved for implementation (user GO, 28 December 2026).

## 1. Objective

Make the in-game candidate check a blocking, explicitly answered gate before every merge, so the
December 2026 dependency refresh cannot repeat: PR #96 was merged after a bundled "sign off" was
mistaken for acceptance of a skipped Windows/in-game candidate test, and the five Dependabot PRs
were then merged without asking at all.

The user's preferred mode is to test the candidate from `main` before a release. The profile must
let the user choose that explicitly at each gate (recorded as **deferred**, never as passed), and
must prevent a release until the user confirms the `main` candidate test passed.

This spec changes the project profile only. No application code or CI changes.

## 2. Current behaviour

`AGENTS.md` `## Loop` (lines 191-195) says the candidate step is "a human step that the loop cannot
perform; when it is skipped the report says so". The deployed-environment block (lines 201-203) says
the reviewer records it as not run and "the architect asks the user for explicit acceptance before
merging". Neither text says that approval to push/open a PR is not candidate acceptance, that the
gate must be asked after required checks pass, that it applies to queued Dependabot PRs, or that
deferral is not a pass and blocks a release.

## 3. Non-goals

- No change outside the `<!-- loop:begin --> … <!-- loop:end -->` block in `AGENTS.md`.
- No change to CI workflows, required checks, deploy settings, app code, or tests.
- No retroactive change to merged history; the merged December batch stays as delivered.
- No change to other repositories' profiles (each needs its own spec if wanted).

---

## Task 1 — Add the blocking candidate gate to the Loop profile

**Task ID:** T1
**Depends on:** nothing.

### Outcome

`AGENTS.md` `## Loop` states a blocking candidate gate that the architect cannot bypass: after
required checks pass, the architect asks one standalone question naming every PR/commit to merge and
its `windows-build` artifact; no merge occurs until the user explicitly answers; the gate applies
to every PR in a delivery queue; a deferral is recorded as deferred (not passed) and blocks release
tagging until the user confirms the `main` candidate test.

### Current behaviour

See §2. The candidate wording lives at `AGENTS.md:191-193` and `AGENTS.md:201-203`.

### File map

| File | Change |
|---|---|
| `AGENTS.md` | only inside the Loop profile block: replace the candidate bullet, amend the merge-order bullet, add the `### Candidate gate (blocking before every merge)` section, and replace the deployed-environment candidate bullet |
| `docs/plans/candidate-gate.md` | this spec, committed unchanged |

Nothing else.

### Design

Replace `AGENTS.md` lines 191-203 (from `- **Candidate step:**` through the deployed-environment
candidate bullet) with the following exact text. Keep the surrounding blank lines, headings and
`<!-- loop:begin -->` / `<!-- loop:end -->` markers unchanged.

```markdown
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
```

The fenced block above is illustrative because this spec lives under `docs/plans/`; the real file
contains no Markdown links, so `tests/test_docs_links.py` remains green.

### Tests

Documentation-only; no test changes. Existing checks that cover it:

- `uv run pytest -q -W error tests/test_docs_links.py tests/test_docs.py`
- `uv run pre-commit run --all-files` (end-of-file-fixer, trailing-whitespace)
- Fast gate: `uv run ruff format --check . && uv run ruff check . && uv run mypy` and
  `uv run pytest -q -W error tests/test_release_tools.py`

Required proofs:

1. `git diff --name-only` is exactly `AGENTS.md` and `docs/plans/candidate-gate.md`.
2. The new section heading exists once and the strings "A generic \"sign off\"", "Deferred is not
   passed", "each merge stops at the gate", and "Do not tag a release" are present.
3. The old sentence "when it is skipped the report says so" and the old deployed-environment
   sentence "the architect asks the user for explicit acceptance before merging" are gone.
4. `<!-- loop:begin -->` and `<!-- loop:end -->` markers and everything outside that block are
   unchanged.
5. Fast gate and pre-commit exit 0.

### Acceptance criteria

1. `AGENTS.md` contains the blocking `### Candidate gate (blocking before every merge)` section
   with all seven rules above; candidate step refers to Windows PC with the game installed.
2. Merge order requires both required checks and an answered candidate gate; a release is blocked
   until the user confirms the `main` candidate test after a deferral.
3. The gate explicitly separates itself from sign-off/PR permission, applies to every PR in the
   delivery queue, and forbids "not applicable" without the user.
4. Only the Loop profile section of `AGENTS.md` changed; `<!-- loop:begin -->` and
   `<!-- loop:end -->` remain; no other file changed besides the spec.
5. Fast gate, docs tests and pre-commit exit 0.

### Rollback

Revert the commit. The profile returns to its previous candidate wording; no code or runtime
behaviour depends on it.

---

## 4. Delivery

- **Repositories / branch:** `brake-trainer-evo` only; `docs/candidate-gate`, created from `main` at
  `53748ab`; one PR carrying T1.
- **Deploy / candidate:** none; this PR changes only the profile text. The new gate takes effect
  for subsequent specs (including the release step that must confirm the user's `main` candidate
  test after a deferral).
- **Required checks:** `checks`, `tests (ubuntu-latest, 3.11)`, `tests (ubuntu-latest, 3.12)`,
  `tests (windows-latest, 3.12)`, `windows-build`; `audit` is advisory.
- **Merge order:** single PR; merge after required checks. Per the new rule, this PR is docs-only
  and its user-visible artifact is unchanged, so the architect asks for final sign-off and an
  explicit candidate answer before merging.
- **Post-merge:** none.

## 5. Risks

| Risk | Mitigation |
|---|---|
| Future agent still merges on a bundled reply | The rule is explicit that generic "sign off"/"go" is not an answer and the gate is asked only after checks pass |
| Queued Dependabot PRs bypass the gate again | Profile says every PR in the delivery queue stops at the gate in order |
| Deferral silently treated as a pass | "Deferred is not passed"; release tagging blocked until the user confirms `main` candidate test |
| Other projects still have the old profile | Out of scope; each project needs the same profile change separately |
