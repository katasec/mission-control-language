# MCL — Implementation Plan

> **Active work only.** Deferred candidates and external conditions are in
> [backlog.md](backlog.md). Finished work is deleted; git history keeps it.

## Now (2026-12-21)

| | |
|---|---|
| **In progress** | [OpenAI cache accounting](phases/openai-cache-accounting.md) through existing Runner settlements and Billing rates. |
| [Anthropic prompt caching](phases/anthropic-prompt-cache.md) | Deployed. Live cache verification awaits Anthropic API credit. |
| [Deslop replay](phases/deslop-replay.md) | Blocked by Anthropic credit during ownership review. Findings parity remains unverified. |
| **NEXT STEP** | [Resume a failed mission](phases/failed-mission-recovery.md) after a provider error without repeating completed Hands work. |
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
