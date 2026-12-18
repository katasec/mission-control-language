# Dotnet De-slop — Stage 1: Behavior-Preserving Cleanup

> **v1.** The **first stage** of a
> multi-stage de-slop. This stage is *behavior-preserving cleanup* — "clean the floor" so
> signal separates from noise before any design work. Point it at a folder; skill/persona
> lenses **discover** issues; you **address** them one at a time, **coarse → fine**, over
> three internal phases (structure/idiom → redundancy/complexity → tests).
>
> **Out of scope (a later stage):** re-engineering and design — e.g. adopting MS DI,
> consolidating duplicate paths, adding/removing features. An item that can't be done as a
> pure relocation (it needs a design decision, or it changes observable behavior) **STOPs and
> records why, verbatim** — that reason is the only thing carried forward; it is not
> characterized or scoped here.
>
> Uses [personas](../../personas/README.md) + dotnet/skills. Agent-agnostic (Copilot or Claude Code).

## Prerequisites

Install the skill packs first (global, all skills, for whichever agent you run):

```bash
npx skills add dotnet/skills --global --agent claude-code codex github-copilot --skill '*' -y
npx skills add microsoft/skills --global --agent claude-code codex github-copilot --skill '*' -y
npx skills add katasec/dotnet-skills --global --agent claude-code codex github-copilot --skill '*' -y
```

Skills this playbook invokes: `csharp-expert` · `csharp-refactoring` · `dotnet-webapi` · `coverage-analysis` · `find-duplicate-methods` · `test-anti-patterns` · `test-smell-detection` · `test-gap-analysis` · `code-testing`. The `*-reviewer` lenses are in-repo [personas](../../personas/README.md) — no install.

## Core rules

- **One issue per carve** — fix one backlog item per pass, then stop. Not "clean the file."
- **Each carve ends building and committed** — incremental build `-warnaserror`, then commit.
  Tests run once per group of about 4 carves.
- **Refactors preserve behavior** — behavior changes go in their own commit, labeled.
- **Coarse before fine** — structure first; it reshapes everything, so later lenses run on
  the new shape, not the old mess.

## Inputs

**You provide: a folder on a branch.**

| Placeholder | Meaning |
|---|---|
| `{repo}` | Target repo — e.g. `forge-mcl` |
| `{scope}` | Folder to clean — e.g. `src/ForgeMission.Cli` |
| `{branch}` | Branch the carves land on — e.g. `adeen/dotnet-deslop-test-1` |
| `{hub}` | Path to this hub checkout (holds the personas + design docs) — e.g. `~/progs/mission-control-language` |

**Produced by discovery (per backlog row) — you never type these:**

| Value | Meaning |
|---|---|
| `{issue}` | One concrete issue a lens found — e.g. "triplicated mission-loading path". |
| `{locations}` | Where it sprawls, as the lens found it — e.g. `Program.cs:149-193, 848-930, 1497-1540`. |
| `{owner}` | The code component that should own the behavior (per the ownership atlas). Not the person running this. |

## How it runs

**Run start (once):** the supervisor runs `dotnet build -warnaserror && dotnet test` from
`{repo}` and records the failing tests in the run-log header. That is the **baseline**; a
carve passes only if it adds no failure to it.

Three phases, in order. **Each phase: one Discover scan → Address → Verify.** Discover runs once per phase. Verify
checks only that each issue in the phase backlog is resolved; it does not look for new issues and
cannot add work.
Earlier phases change what later ones find, so don't skip ahead.

| Phase | Discover with | Fixes |
|---|---|---|
| **1 — Structure & idiom** | `csharp-expert` (entry) + `dotnet-webapi` where relevant + `ownership-reviewer` + `code-style-reviewer` | folder/project structure, DI, idiomatic patterns, ownership/placement |
| **2 — Redundancy & complexity** | `find-duplicate-methods` (the only duplicate finder) + `coverage-analysis` (project-wide CRAP; complexity gate >15) + `simplicity-reviewer` (knobs, abstractions, legacy paths) | collapse duplicates, split god-methods, cut cyclomatic complexity |
| **3 — Tests** | `test-anti-patterns` + `test-smell-detection` + `test-gap-analysis` (logic no test would catch breaking) → `code-testing` | remove slop tests, strengthen the rest, add the missing ones |

A row an earlier phase defers to Phase 3 ("add tests") becomes a Phase 3 backlog row as it is; the
Phase 3 lenses do not have to rediscover it.

**Known gaps:** what these lenses miss today is listed in [Lens Gaps](dotnet-deslop-lens-gaps.md).

**Tests as safety net:** in P1/P2 the existing suite is your net — keep it green, don't
delete tests; add characterization tests in-carve if a move is risky. Test *cleanup* is P3.

---

## Discover (per phase)

Four steps. The output is the phase's **issue backlog** — one row per one-carve-sized issue.

### D1 — Run the lenses (parallel, read-only)

Run each of the phase's lenses over `{scope}`. They're independent and read-only, so run
them as **parallel subagents** — one per lens — and keep only their findings. `csharp-expert`
is the entry point for the idiom lens (it routes to the specialist that owns each area).

**Prompt (per lens):**
```
Use {lens} on {scope} in {repo}. Read-only. Find {phase focus for this lens}. Don't edit.
There is no diff: read every file in {scope} in full. There is no requirement: the README of
the component that holds {scope} states what the code is for. Read callers in other repos where
a finding depends on how the code is used.
Return ONLY a table: issue | locations (file:lines) | severity | suspected owner | lens.
Name the skill/persona you actually invoked.
```

### D2 — Merge + dedupe

Parallel lenses overlap. Collapse any issue flagged by more than one lens into a single
row and note all lenses on it (e.g. `style+idiom`). One defect = one row.

### D3 — Split oversized issues

Every row must be **one-carve-sized** — describable in a sentence, landable in one green
commit. An issue too big for that (e.g. "decompose the god-file") is campaign-sized: break
it into per-unit carves (one command/class at a time) as sub-rows.

### D4 — Sequence (foundation-first)

Order by **dependency, then severity** — not severity alone. An enabler issue (e.g.
introduce DI) comes before the issues that ride on it (extracting commands, moving owners).
Record the order in the backlog; each phase has its own Discover, so this order is per-phase.

A backlog row **is** an issue. The ordered backlog is the work for this phase.

## Address (one issue at a time)

Work the backlog top to bottom. For each issue: **fix → verify → commit.** One issue per
commit — never batch (a big multi-issue diff is unreviewable, which is how slop gets in).

| Step | What | Gate |
|---|---|---|
| Carve | run the carve prompt below (one subagent) | behavior-preserving; stops before commit |
| Build | incremental `dotnet build -warnaserror` from `{repo}` | 0 warnings, 0 errors |
| Commit | one issue, small commit; a forced behavior change gets its own commit | tree clean → next issue |
| Group test | after each group of about 4 carves: `dotnet test -warnaserror` (builds and tests in one step; no separate build first) | no new failures vs baseline |

No local AOT publish: the CI release build does it. At the end of the phase: PR, merge, release,
install, and one real `forge run`.
**Carve prompt (one issue → one subagent). Every blank fills from the backlog row + run header — nothing invented:**
```
You are the IMPLEMENTER for ONE carve in the Dotnet De-slop Playbook.
Repo: {repo}   Branch: {branch}   Scope: {scope}

Read and follow (do not restate):
- {hub}/personas/implementer.md
- {hub}/docs/design/code-style.md
- {hub}/docs/design/engineering-philosophy.md

Skill: invoke `csharp-refactoring` to drive the change.

ISSUE TO CARVE — backlog run {run-id}, phase {phase}:
  #{n} [{sev}] {issue}
  Locations: {locations}
  Target owner: {owner}

RULES (non-negotiable):
- Behavior-preserving ONLY. If a behavior change is unavoidable, STOP and report it — never bundle it.
- Scope is THIS issue only. Ignore anything else you notice; do not fix or report it.
- Keep existing tests green. Do NOT delete tests (that's Phase 3). Add a characterization test only if the carve is risky.
- House style: progressive disclosure, small named functions, explicit errors, <=2 nesting, side effects isolated, zero warnings.

DO:
1. Make the change at {locations}, moving behavior to {owner}.
2. Run from {repo}:  dotnet build -warnaserror   (incremental; tests run per group)
3. Do NOT commit.

RETURN ONLY:
- Files changed (paths)
- 3-5 line summary: what moved where
- Build result (warnings) + test result (pass/fail)
- Any forced behavior change, flagged (or "none")
```
When the phase backlog is empty, run Verify: check each backlog item is resolved, and nothing
else. Then advance to the next phase. Do not run Discover again for that phase.

---

## Where results live

In this hub (the cross-repo control plane), grouped by playbook → target → **timestamped run**:

```
docs/playbooks/runs/dotnet-deslop/<repo>-<scope-slug>/<YYYY-MM-DD-HHMMSS>/
  phase-1-backlog.md   ← discovered issues, ticked off as carved
  phase-2-backlog.md
  phase-3-backlog.md
  run-log.md           ← one run record appended per carve
```
e.g. `docs/playbooks/runs/dotnet-deslop/forge-mcl-cli/2026-10-25-080731/`.

**Each playbook run gets a fresh timestamped folder** (local time, sortable) so re-runs
never overwrite earlier history. Each backlog + run-log header records the run metadata:
run-id, repo, scope, branch, lenses. Code changes stay as commits in the target repo,
cited here by sha.

## Forge discovery mission

The [Forge mission](https://github.com/katasec/forge-mcl/tree/main/missions/dotnet-deslop)
runs Stage 1 discovery one phase at a time and drafts the first carve's handoff.
The [OCI package](https://github.com/orgs/katasec/packages/container/package/forge-mission-dotnet-deslop)
is private. Run it inside an existing Forge project with the registry credential
and a file containing the scoped source, paths, and supporting evidence.

```powershell
forge run ghcr.io/katasec/forge-mission-dotnet-deslop:0.1.0 "Repo: forge-mcl. Scope: src/ForgeMission.Cli/Commands/RunInputs.cs. Branch: main." --input phase=1 --input "evidence=@./forge-mcl-review.md" --verbose
```

The local supervisor owns skills, builds, tests, and commits. The 2026-12-18
[RunInputs review](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/19d4580b-7760-535e-ac4f-f23d010768a9)
completed against forge-mcl `393f7e0`. The expected backlog for that file was empty.
The reviewer misread a ternary as two allocations, proposed extracting existing
`FilePath` validation, and flagged checks that intentionally report different errors.
Use that run to check whether the next prompt revision filters out those suggestions.

## Run record

Append to `run-log.md` per carve; keep it short.

```
Phase:        <1 | 2 | 3>
Issue:        {issue}
Locations:    {locations}
Owner chosen: {owner}
Commits:      <refactor sha> + <behavior-change sha, if any>
Verify:       build 0 warnings · tests <n passed>
```
