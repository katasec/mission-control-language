# MCL — Implementation Plan

> **Active work only.** Deferred candidates and external conditions are in
> [backlog.md](backlog.md). Finished work is deleted; git history keeps it.

## Now (2026-11-28)

| | |
|---|---|
| **NEXT STEP** | [Phase 78](phases/phase-78-run-detail-capture.md): close its open questions, then build the recorder and the Jobs viewer. The Stage 1 build ([Phase 79 Q9](phases/phase-79-product-focus.md#open-questions)) follows it. |

## Active phases

| Phase | Status |
|---|---|
| [Phase 78 — Full-fidelity run detail](phases/phase-78-run-detail-capture.md) | Draft design, open questions block the build. |
| [Phase 79 — Product focus](phases/phase-79-product-focus.md) | Done (2026-11-20). |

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
