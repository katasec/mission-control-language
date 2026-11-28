# Phase 78 — Run telemetry and viewer

> **Status:** telemetry decided (2026-11-28). The viewer's design is deferred to a later
> discussion. This replaces the 2026-11-10 draft, which added server-side capture; git keeps it.

## Decision: telemetry is the stream the client already receives

`forge run` already receives everything a run does. Nothing new is captured on the server.

| Telemetry | Comes from (already on the event stream) |
|---|---|
| Turn start / end | `participantStarted` / `participantMessage` timestamps |
| Expert and attempt | `participantStarted` text (`Mission:Expert`) and `attempt` |
| Tool call start / end | `missionHandsInFlight` / `missionHandsResult` timestamps |
| Tool call and result | `missionHandsRequested` (tool, arguments), `missionHandsResult` (text, outcome) |
| Provider | The mission's `using` clause |
| Final answer, run status | The last `participantMessage`, `runStatus` |

Tokens and cost are not needed for the current goal.

Verified 2026-11-28: run `ebe1ec91-0f0e-53f9-8a7e-79ef629636a7` read through ForgeAPI
(`GetConversation`, `StreamConversationEvents`) returned all 11 events with every field above.

## Viewer — deferred

The viewer stays ([product.md](../design/product.md#stage-1--mvp)); its design is a later
discussion. Facts found so far, for that discussion:

| Fact | Source |
|---|---|
| ForgeAPI accepts only a platform key; ForgeUI signs members in with a cookie and calls only Billing today | forge-platform `PlatformKeyAuth.cs`; forge-rooms `Program.cs` |
| `ListMissionConversations` takes one `ProjectId`; no route lists a member's projects | forge-platform `ConversationEndpoints.cs:58-61` |
| The event stream stays open after a run ends; the snapshot's `lastSequence` says where it ends | Live read, 2026-11-28 |

## Mockups (high-level reference, not final)

Shared by the operator on 2026-11-14.

| # | Screen | Image |
|---|---|---|
| 1 | Discuss: chat and work item draft | [1-discuss.webp](../images/phase-78/1-discuss.webp) |
| 2 | Missions list | [2-missions.webp](../images/phase-78/2-missions.webp) |
| 3 | Prepare run | [3-prepare-run.webp](../images/phase-78/3-prepare-run.webp) |
| 4 | Runs, grouped by status | [4-runs.webp](../images/phase-78/4-runs.webp) |
| 5 | Run that needs input | [5-run-needs-input.webp](../images/phase-78/5-run-needs-input.webp) |
| 6 | Run ready for review | [6-run-ready-for-review.webp](../images/phase-78/6-run-ready-for-review.webp) |
| 7 | Jobs detail: turns, expert messages, Hands output, tool calls | [7-jobs-detail.webp](../images/phase-78/7-jobs-detail.webp) |

## Done when

Set in the viewer discussion.
