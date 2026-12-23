# Supervisor workflow

> **Status: governing implementation workflow.** Provider-neutral: the agent the operator works in
> is the supervisor and uses its own subagents.

## Core rules

- **Before every delegation**, apply [Supervisor model selection](supervisor-model-selection.md) to
  choose the model and effort for the assignment and record what ran.
- **Before assigning work**, use [Supervisor skill selection](supervisor-skill-selection.md).
  Record the selected skills and personas for each row and pass their decisions to the implementer.
- **Skills are a hard stop.** Every skill is a plain `SKILL.md` for any agent, either in
  [`skills/`](../../skills/) or installed once per machine with:
  ```bash
  npx skills add dotnet/skills --global --agent claude-code codex github-copilot --skill '*' -y
  npx skills add microsoft/skills --global --agent claude-code codex github-copilot --skill '*' -y
  npx skills add katasec/dotnet-skills --global --agent claude-code codex github-copilot --skill '*' -y
  ```
  If one is missing, stop and report the error; never substitute your own judgement, another skill
  or a manual equivalent. Every subagent return names the skills it actually invoked.
- **Check and Live skills are this repo's copies** in [`skills/`](../../skills/), not a tool's
  built-in skill of the same name: `simplify` = `code-simplification`, `code-review` =
  `code-review-and-quality`, `security-review` = `security-and-hardening`, `run` = `run`. Read and
  follow `{hub}/skills/<skill>/SKILL.md`; in Check, report findings and apply nothing.
- **Microsoft prescribes; we don't invent.** Where .NET provides a facility, use it the way
  Microsoft recommends (`csharp-expert` routes to the specialist, `microsoft-docs` grounds it). Where
  our code already does it, reuse it. New code fills only a gap that neither covers.
- **Collect decisions before implementation.** Follow the [decision review](#decision-review).
  The operator and active design govern. Never infer consent from silence, git history,
  deleted documents or an agent's recommendation.
- **One row, one commit.** Work is a backlog of rows, each describable in one sentence and landable
  in one green commit. Never batch rows; a big multi-issue diff is how slop gets in.
- **Delete before add.** Remove the dead or duplicated path the change replaces in the same task.
- **No net complexity.** The change is no more complex than what it replaces; the Check enforces it.
- **The supervisor owns repo state and evidence.** Subagents run no git command at all, not even
  `git rm` or `git mv`; they edit files only. A subagent's claim is not evidence: the supervisor reads the diff and runs the gates.
- **Stay in scope.** Findings outside the row are listed, not fixed, and routed to the spoke or
  backlog by name.

## Roles

| Role | Persona | Does | Never |
|---|---|---|---|
| Supervisor | this document | Selects the task, builds the backlog, fills prompts from it, verifies, commits, merges, accepts. | Edits product code, decides a design question the spoke leaves open, or accepts a claim without checking it. |
| Lens | the stage's skills | Discovers, read-only, and returns a table. | Edits. |
| Implementer | [implementer](../../personas/implementer.md) | Carves one row at a time; the same agent takes the next row of its group. | Commits, widens scope, or settles a decision by inference. |
| Check | [simplicity](../../personas/simplicity-reviewer.md) + [code style](../../personas/code-style-reviewer.md) + [ownership](../../personas/ownership-reviewer.md) | Reviews the design and plan before edits and the diff after verification. Returns PASS or FAIL with evidence. | Authors or edits. |

## Persona rule

Every subagent assignment includes the **full text** of each persona it uses, after its stage tag.
A link is not enough: rules that live only in a linked file get skipped.

## Decision review

1. **Rehearse the whole change before asking.** Use scratch space outside the product
   repos. Trace representative inputs through the actual callers, owners and dependencies.
   Walk through success, failure, cancellation, security, cost, compatibility, tests,
   release, rollback and default-path verification. Check the plan against the selected
   skills and independent reviews. Collect questions from every row. Agents report gaps
   to the supervisor and continue independent analysis.
2. **Resolve what the evidence answers.** Check the request, active decisions, component
   READMEs and current code. Keep routine engineering choices with the team. Combine
   related cases under the decision they illustrate. Separate genuine operator choices
   from technical blockers and out-of-scope work.
3. **Present the complete list together.** Give each decision a stable number, a concrete
   example, the consequence and a recommendation. Discuss items one at a time if helpful,
   retaining their numbers. Put the answers in the active spoke and recheck affected rows.
   If nothing needs the operator, record that and proceed without a confirmation round.
4. **Close the review before product edits.** Require resolved decisions and independent
   PASS evidence for every planned row. If waiting, state exactly what is blocked and
   what is complete. Never leave an unattended implementation waiting on a routine choice.

Only genuinely unforeseen evidence may reopen a decision during execution. Stop the
affected work, record the exact blocker and why the rehearsal missed it, check the rest
of the plan for consequences, and surface the remaining decisions together. Continue
independent authorized work where the existing gates permit it.

## Stage tags

Tag each assignment `[<stage>:<role>:r<N>] <task>`; round 1 may omit `r1`. Stages: `select`,
`preflight`, `discover`, `review`, `carve`, `verify`, `check`, `commit`, `live`, `close`. Roles: `supervisor`, `lens`,
`implementer`, `check`. Timing uses the assignment boundaries, per
[task-timing](../../tools/task-timing/README.md).

## Loop

| Stage | Who | Skills | Gate |
|---|---|---|---|
| 0. Select | supervisor | — | One task from the spoke, its decisions cited, a one-line `Done when`. |
| 1. Preflight | supervisor | — | `dotnet build -warnaserror` and `dotnet test --filter "Category!=Integration"` pass in every touched repo. Any failure, flaky test or warning stops the task. Record it in `backlog.md` and report what was found on exit, so a person or a later agent can pick it up. |
| 2. Discover | lenses, parallel, read-only | `csharp-expert`, `microsoft-docs`; `dotnet-webapi`, `dotnet-aot-compat` or others where the area needs them | A backlog: one row per carve, with exact symbols and files, code to reuse, code to delete, and the Microsoft Learn page for any platform facility. Sequenced foundation-first. |
| 2a. Pre-implementation review | independent reviewers, read-only | [Selected personas and skills](supervisor-skill-selection.md) | Review the provisional design and every planned row. Report findings and decision gaps together to the supervisor. |
| 2b. Decision review | supervisor | [Decision review](#decision-review) | Rehearse the full plan, present all open choices together and record answers. Resolve findings and repeat affected reviews until every row passes before product edits. |
| 3. Carve | implementer | Approved row's implementation skills | Start only after review passes. Limit edits to the row, build with zero warnings and run affected tests. |
| 4. Verify | supervisor | — | `git status` shows only the carve. Full build `-warnaserror` and test suite with Preflight's filter: no failures. |
| 5. Check | check, read-only | `simplify`; `code-review`; `security-review` when Hands, credentials, network or execution are touched | PASS: no net complexity, no second path to anything, each behaviour in the component the atlas says owns it, no change outside the row. On FAIL, one correction to the same implementer; a second FAIL goes to the operator. |
| 6. Commit | supervisor | — | One row, one commit; the next row starts on a clean tree. |
| 7. Live | supervisor | `run` | When the backlog is empty: the real CLI or service on the [default path](default-path-acceptance.md), with the action and observation recorded. |
| 8. Close | supervisor | — | PR merged after its checks pass; published or deployed through the normal route; evidence as one line in the active spoke; every touched repo on a clean, current `main`. |

Tests marked `Category=Integration` call live services with real credentials, so no gate runs
them; the Live stage is the live check.

Native AOT is checked once, after the managed loop is stable, as the final artifact gate; not on
every row. If previously passing code fails, compare the checkout, commands, dependencies and
environment with the passing run before blaming the code.

Documentation-only tasks are edited and validated by the supervisor; the product stages are N/A
and recorded as such.

## Prompts

Fill every blank from the backlog row or the run header. Nothing invented.

**Discover (one per lens):**
```text
[discover:lens] Lens: {area}. Repo: {repo}  Branch: {branch}  Task: {task}. Read-only. Don't edit.
Decisions (do not reopen): {spoke decisions for this task}
Skills: invoke `csharp-expert` (it routes to the specialist){, plus {skills}}. Ground every
platform facility in Microsoft Learn via `microsoft-docs`.
Find what must change for {task}: existing code to reuse, code to delete, and where .NET already
provides the facility. One prescription per row, never "A or B".
Return ONLY a table: row | symbols (file:lines) | reuse | delete | Learn reference | needs a decision? (none | what)
Report all decision gaps together to the supervisor. Name the skills you actually invoked.
```

**Pre-implementation review (mandatory, before Carve)**
```text
[review:check] {assigned personas, full text}
Read-only. Requirement: {requirement}. Repos: {repos}. Apply {selected review skills}.
For ownership, derive the owner from READMEs before opening the proposed design or plan.
Then review {design and rows}. Check ownership, reuse and deletion, simplicity, code
structure, Microsoft guidance, failure boundaries and regression proof as assigned.
Return PASS or FAIL per row with file or documentation evidence, skills invoked and
the smallest required correction. Flag any unresolved decision.
```

**Carve (one row):**
```text
[carve:implementer] {persona: implementer, full text}
Repo: {repo}  Branch: {branch}
Read and follow: {hub}/docs/design/code-style.md, {hub}/docs/design/engineering-philosophy.md
Before editing, invoke {approved implementation skills}. Follow {specialist guidance}.
Pre-implementation PASS: {evidence}. Owner: {owner}. Regression proof: {tests and observations}.
ROW #{n}: {row}
  Symbols: {symbols}   Reuse: {reuse}   Delete: {delete}   Reference: {reference}
  Next rows (stay out of their lane): {next rows}
RULES: this row only; if the row needs a decision the spoke
doesn't make, STOP and report it verbatim; run no git command (delete files with `rm`, not
`git rm`); zero warnings.
RETURN ONLY: files changed · 3-5 line summary · skills invoked · build and test results ·
behavior changed (none | what) · STOP reason (or none) · other issues noticed (not fixed)
```

**Check (after Verify):**
```text
[check:check] {personas: simplicity-reviewer, code-style-reviewer and ownership-reviewer, full text}
Repo: {repo}. Read-only: report findings, apply nothing. Under review: the uncommitted diff for row #{n}: {row}
Skills: read and follow {hub}/skills/code-simplification/SKILL.md and
{hub}/skills/code-review-and-quality/SKILL.md{, and {hub}/skills/security-and-hardening/SKILL.md}.
Run every skill against {repo} only: work in {repo} and review `git -C {repo} diff HEAD`. State
the repo and diff each skill reviewed; a skill result about any other repo does not count.
Is the change no more complex than what it replaces, needed for this row, free of a second path
to anything, and is each behaviour in the component the atlas says owns it (derive the owner
before reading the diff)? Return PASS or FAIL, each persona's verdict table with evidence from the diff,
and for FAIL the smallest change that would make it PASS. Name the skills you invoked.
```

## Records

Per task, in the spoke's run folder or the active spoke: the Preflight result, the backlog with rows ticked
as committed, the numbered decision list with answers or “none required”, and one line per row:

```text
Row:      #{n} {row}
Commit:   <sha>
Skills:   <invoked>
Review:   <pre-implementation verdicts and evidence per row>
Verify:   build 0 warnings · tests <n passed> · no failures
Check:    PASS | FAIL → corrected → PASS
```

The former Claude/Codex workflow is retired and grants no exception.
