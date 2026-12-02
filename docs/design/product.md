# Forge — Product

The test for every keep/delete and build decision across the Forge repos. If a component, test or
doc does not serve what is described here, it goes. Decided with the operator on 2026-11-14; the
question-by-question record is in [Phase 79](../phases/phase-79-product-focus.md#open-questions).

## What Forge is

**MCL is to AI workflows what Terraform is to cloud.** A mission composes experts into a workflow
with loops, branches and parallel steps; missions chain other missions. Missions ship over OCI like
container images, so a workflow is pulled and run, not rebuilt. Any LLM backs them: the provider is
set in `forge.toml`, not in the mission.

## Why it matters

- **Expert machinery for everyone.** The skill stacks and working methods that only power users can
  wire up and supervise today become OCI missions anyone can run, with editions per stack (.NET,
  TypeScript, Go, …). The expertise lives in the mission, not in the person running it.
- **No more babysitting the process.** The stages, gates and roles are declared in the mission
  instead of hoped for in a prompt.
- **Fix the machinery, not the output.** When a result is wrong, the user does not hand-edit the
  generated code. They correct the mission (experts, context, instructions, gates) and rerun it.
  Better machinery yields better code.
- **Anyone can publish a software factory.** A mission is code its author writes and owns, as with
  Terraform. People publish their own workflows as missions, and others pull, run, fork and improve
  them. See [After stage 1](#after-stage-1--published-workflows).

## Skills are parts; missions are workflows

A skill (`SKILL.md`) is prose that the model may or may not follow. It has no order, loops, gates or
code between steps. A mission is a program the runtime executes:

| Capability | Skill | MCL mission |
|---|---|---|
| Order | Suggested in prose | Steps compose with `->` and run in sequence |
| Loops | "repeat until…" in prose | `loop(N)` reruns until the last step passes, passing `feedback` back |
| Branching | "if X, then…" in prose | `when()` |
| Parallel work | "spawn N agents" in prose | `parallel {}` |
| Code between AI steps | The model decides whether to run it | `kind: exec` steps run deterministically (build, test, lint) |
| Gates | "verify before done" in prose | `kind: rule` checks pass or fail without an LLM; reviewer experts gate loops |
| Which skill runs | The model chooses, and may skip it | Each step is an expert with its skill loaded |

**Evidence from this project:** skills alone did not hold quality.
- Microsoft's `dotnet/skills` and `microsoft/skills` were installed while the Forge code was written,
  and the code still needed a full audit, deletion pass and deslop ([Phase
  79](../phases/phase-79-product-focus.md)). Of 110 `dotnet/skills` and 13 `microsoft/skills`, only
  the test skills helped find slop ([Lens Gaps](../playbooks/dotnet-deslop-lens-gaps.md)).
- Asking the agent to use the skills consistently failed while it wrote .NET code (operator
  observation). The [supervisor workflow](supervisor-workflow.md) carries the prompt rules added in
  response: "skills are a hard stop", "name the skills you actually invoked", use this repo's copy and
  not a built-in skill with the same name, and a result about another repo does not count. Each rule
  asks the model to remember; a mission enforces the step instead.
- The quality came from the playbook wrapped around the skills (personas, phase order, one fix per
  commit, a build/test baseline), not from the skills themselves. That wrapper is what a mission
  encodes.

## Market context (checked 2026-12-03)

Work is moving from writing code in IDEs to directing agents in harnesses. Primary evidence:

| Finding | Source |
|---|---|
| ~47% of developers' code is fully written by agents, ~27% fully manual; over half write <20% by hand; one in five writes no code without AI | [JetBrains DevEco 2026: How much code do developers let agents write](https://blog.jetbrains.com/research/2026/08/how-much-code-do-developers-really-let-agents-write/) (15,000+ developers, May–Jul 2026) |
| 90% use coding agents at work weekly, 68% daily | [JetBrains DevEco 2026: Adoption trends](https://blog.jetbrains.com/research/2026/08/ai-coding-agent-adoption-2026/) |
| Claude Code (a terminal harness) 18% → 39% at work in Jan → May–Jul 2026 (47% in the US); Codex 3% → 16%; GitHub Copilot (IDE plugin) 29% → 21% over a year; Cursor 18% → 12% | same |
| JetBrains launched a Voluntary Departure Programme ("a smaller team overall") and is reorienting around agents (JetBrains Air, Air Teams for running agents and repeatable tasks, Air Governance) | [JetBrains at 26: Our Priorities](https://blog.jetbrains.com/blog/2026/12/01/jetbrains-at-26-our-priorities/) (2026-12-01) |
| JetBrains ended its Fleet IDE for an agentic platform and retired CodeCanvas | [heise](https://heise.de/-11107960), [Neowin](https://www.neowin.net/news/jetbrains-retires-codecanvas-will-be-unusuable-on-march-31-2026/) |

Practitioners are packaging how they work as skill packs, and those packs are already
workflow-shaped: a router that picks the workflow, stages with gates, separate roles, required
evidence, per-repo setup, and steps that improve the process itself. All are prose, so they depend on
the model following them. These are the first candidates to port as missions (all MIT licensed; port
with credit, not as rebrands):

| Pack | Shape |
|---|---|
| [pstack](https://github.com/cursor/plugins/tree/main/pstack) (poteto) | `/poteto-mode` routes a task to one of 22 playbooks (bug fix, perf, feature, refactor, babysit, shipping, overnight run, …); ~35 skills; 24 principles; a model per role; multi-model `arena`/`swarm`/`interrogate`; `reflect`/`correct`/`automate-me` improve the process. Its `/deslop` ships in Cursor's `cursor-team-kit`. |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | 26 skills over DEFINE → PLAN → BUILD → VERIFY → REVIEW → SHIP; `/spec` `/plan` `/build` `/test` `/review` `/ship`; 5 reviewer personas; every skill ends with required evidence. |
| [mattpocock/skills](https://github.com/mattpocock/skills) | `/ask-matt` router; grill-with-docs → to-spec → to-tickets → implement → code-review (parallel standards and spec reviewers); shared project glossary; `/retro`. |

## The loop

1. **Consume or author** a mission.
2. **Run** it.
3. **Read the flight recorder**: the complete, permanent record of what each expert was given, what
   it did, which tools it ran and what came back.
4. **Correct** the mission where the record shows it went wrong.
5. **Rerun**, until the output is right.

## Fundamentals

| Part | Role | State |
|---|---|---|
| MCL language | Defines missions | Built (forge-mcl) |
| `forge` CLI | Runs missions, pulls them over OCI | Built |
| Forge cloud runs | Where missions execute | Built |
| Hands | Run tools on the user's machine | Built (files) |
| MCP wrapper | Forge inside the user's own agent | Built |
| Flight recorder | Read-only view of a run's existing event stream | Telemetry decided, viewer to design: [Phase 78](../phases/phase-78-run-detail-capture.md) |
| Code-execution isolation | Mission code never reaches platform keys or other users' runs | Research only: [references](code-execution-isolation-references.md) |

## Stage 1 — MVP

**Who:** the operator only. **Surface:** runs start from the `forge` CLI; a read-only web viewer in
ForgeUI shows the flight recorder (Runs list and run detail, from the
[Phase 78 mockups](../phases/phase-78-run-detail-capture.md#mockups-high-level-reference-not-final)),
reusing ForgeUI's login, accounts, billing and design system. Correction means editing the mission
locally and rerunning from the CLI.

**Proving mission:** the existing [supervisor workflow](supervisor-workflow.md), ported to MCL with
the same stages, gates, roles and skills, so Forge is dogfooded on its own development.

**Done when:**
1. A parity check passes: one very small task run by subagents once with the markdown workflow and
   once with the MCL mission shows similar quality and behaviour (an assessment; LLMs are not
   deterministic).
2. The operator runs the mission on a real task, finds in the viewer where it went wrong, edits the
   mission, reruns, and sees the improvement.

## Out of stage 1

- In the viewer: Discuss, Missions, Prepare run, Pause/Stop, human decisions, acceptance criteria.
- `forge chat` TUI: deleted, recoverable from a git tag when needed.
- Forge Desktop: removed; its repo is archived on GitHub.
- Forge Rooms: deleted from ForgeUI.

## Multi-user gate

Forge is always meant to be multi-user, but stage 1 has one user and sign-up is not restricted
(accepted risk: the system is not public). **Before any second user:** code-execution isolation is
designed and built, and sign-up is revisited. Anyone running anyone's mission from OCI means running
untrusted code by design.

## After stage 1 — published workflows

Direction, not scheduled work. It starts after stage 1 and after the multi-user gate above.

- **Missions as software factories.** Authors publish workflows as OCI missions; others consume,
  fork and correct them through the loop. Candidates: the operator's own supervisor and deslop
  playbooks, then ports of the packs in [Market context](#market-context-checked-2026-12-03).
- **Stack editions.** A workflow's method is shared; its tools are per stack. Example, the
  [deslop playbook](../playbooks/dotnet-deslop.md):

  | Part | Shared method | .NET edition | Go edition (sketch) |
  |---|---|---|---|
  | Rules | Stages 1→2→3; three phases per stage; one discovery scan per phase; one fix per commit; each commit builds; refactors keep behavior; STOP and record design calls; baseline and run log | same | same |
  | Skill packs | — | `dotnet/skills`, `microsoft/skills`, `katasec/dotnet-skills` | [`samber/cc-skills-golang`](https://github.com/samber/cc-skills-golang) |
  | Baseline check | — | `dotnet build -warnaserror && dotnet test` | `go build ./... && go vet ./... && go test ./...` |
  | Phase 1: structure and idiom | — | `csharp-expert`, `dotnet-webapi` | `golang-project-layout`, `golang-code-style`, `golang-naming`, `golang-error-handling` |
  | Phase 2: duplication and complexity | — | `find-duplicate-methods`, `coverage-analysis` | `golang-refactoring`, `golang-modernize`, `golang-lint` (no duplicate finder: gap) |
  | Phase 3: tests | — | `test-anti-patterns`, `test-smell-detection`, `test-gap-analysis`, `code-testing` | `golang-testing`, `golang-stretchr-testify` |
  | Reviewer personas | in-repo [personas](../../personas/README.md) | same | same |

- **Any harness.** A mission runs from the `forge` CLI or inside the user's own agent through the MCP
  wrapper, so it does not depend on which harness wins.
- **Tools the ports need.** The packs call git, `gh`, CI and browser control from inside the user's
  agent. A mission port needs Hands to provide those; stage 1 Hands covers files only.

## How the work is ordered

**Code is memory.** Agents predict new code from the code they read, so building on slop copies and
multiplies it. The order is therefore:

1. Audit every Forge repo against this doc, and delete what does not serve it. Delete rather than
   archive; git history is the archive. Docs keep only current truth and active work.
2. Deslop in place, or rewrite clean, what survives.
3. Build stage 1 on the clean code.

Detail and status: [Phase 79](../phases/phase-79-product-focus.md).
