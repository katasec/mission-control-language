# Supervisor model selection

Use this table only for the [supervisor workflow](supervisor-workflow.md). The operator’s
coding environment determines the column. Mission providers belong in `forge.toml`.

## Assignment defaults

| Assignment | Codex | Claude Code | Effort |
|---|---|---|---|
| Supervisor and architecture design | Astra | Opus | High |
| Discovery lens | Sol | Sonnet | Medium |
| Implementation | Sol | Sonnet | High |
| Test implementation only | Sol | Sonnet | Medium |
| Simplicity and duplicate path review | Sol | Sonnet | High |
| Code style review | Luna | Haiku | Medium where supported |
| Ownership review | Astra | Opus | Medium |
| Security review | Astra | Opus | High |
| Delegated documentation | Luna | Haiku | Medium where supported |
| Build, test and deployment verification | Supervisor runs commands | Supervisor runs commands | — |

The supervisor row recommends a starting session. The operator controls the active session.
For documentation-only tasks the supervisor edits and verifies the work directly.

## Model identifiers

| Codex family | Model ID | Claude Code family | Model alias |
|---|---|---|---|
| Astra | `gpt-6.3-astra` | Opus | `opus` |
| Sol | `gpt-6.2-sol` | Sonnet | `sonnet` |
| Luna | `gpt-6-luna` | Haiku | `haiku` |

## Applying the table

1. Select one row per assignment. For a combined review, security takes precedence, then
   ownership, then simplicity, then style. For example, a combined simplicity and style
   review uses the simplicity row and returns both verdicts. An implementation that
   includes tests uses the implementation row. Keep reviewers independent of the author.
2. Pass the model and effort explicitly through the coding tool’s delegation controls
   where supported. For a Codex model override, start a fresh agent with
   `fork_turns="none"` and supply the task context, full personas and required skills.
   In Claude Code use the model alias and supported effort for the subagent.
3. Reuse the assigned agent for its group and corrections. If the tool or account
   overrides a selection, record the effective setting where visible and the reason.
   Mark unobservable settings as unknown.

## Escalation and evidence

Use the supervisor row for implementation involving complex concurrency, security
boundaries or cross-service contracts. The supervisor may override a default for a
specific reason. A failed Check gets one correction from the same implementer. If that
correction fails, return to the operator as the workflow requires. Use the supervisor
row for any further implementation the operator authorizes.

Add one line per assignment to the existing task record. Include the stage and role,
requested and observed model and effort, and the reason for any override. For the first
CLI simplification trial, also capture elapsed time, reported token usage where available,
review failures and correction rounds to assess these defaults.
