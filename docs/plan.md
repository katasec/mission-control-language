# MCL — Implementation Plan

> **Active work only.** Deferred candidates and external conditions are in
> [backlog.md](backlog.md). Finished work is deleted; git history keeps it.

## Now (2026-12-23)

| | |
|---|---|
| [Local pipeline execution](phases/local-pipeline-execution.md) | Move all `forge run` mission execution local; keep the complete cloud conversation trail and retire Forge Runner. |
| [Deslop economics](phases/deslop-economics.md) | Address the remaining coverage gaps. Forge with Claude matched 16/21 and Codex 17/21 against a 19/21 target. |
| [Deslop replay](phases/deslop-replay.md) | Opus comparison paused for Anthropic credit. |
| [Mission recovery](phases/failed-mission-recovery.md) | Resume a failed mission after a provider error without repeating completed Hands work. |
| [Stage 1 supervisor mission](design/product.md#stage-1--mvp) | Planned after recovery. |

## Design docs

| Doc | Description |
|-----|-------------|
| [Product](design/product.md) | What Forge is, the loop, stage 1, and the test for every keep/delete decision. |
| [How conversations work](design/how-conversations-work.md) | Current conversation design reference. |
| [Backlog](backlog.md) | Deferred candidates, paused work, and external conditions. |
| [UI Design System](design/ui-design-system.md) | Forge UI tokens, themes, reusable primitives, and local-run gotchas. |
| [Architecture](design/architecture.md) | Components, boundaries, dependency flow. |
| [Security Architecture](design/security-architecture.md) | Mandatory design gate. |
| [Command-bus architecture](design/command-bus-architecture.md) | Governing target: Service Bus carries every command; queries direct. |
| [Engineering Philosophy](design/engineering-philosophy.md) | Mandatory design and implementation gate. |
| [Default-Path Acceptance](design/default-path-acceptance.md) | Mandatory real-user configuration and end-to-end acceptance gate. |
| [Deploy Runbook](design/deploy.md) | Operational hosted-app deployment reference. |
