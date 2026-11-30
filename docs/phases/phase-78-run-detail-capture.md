# Phase 78 — Run telemetry and viewer

> **Status:** telemetry verified (2026-11-28). Projects-first viewer and member-only access approved
> (2026-11-30). Start with the Host's member-scoped project discovery.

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

## Approved viewer

Use ForgeUI's signed-in shell and the [UI design system](../design/ui-design-system.md). The viewer
is read-only. Missions start and rerun from the CLI.

| Screen | Approved behavior | Visual reference |
|---|---|---|
| Projects | The Runs tab opens a project picker sourced from the signed-in member's mission conversations. | [Projects](../images/phase-78/approved-projects.webp) |
| Project runs | Show the selected project's runs, newest update first. Each row shows the mission, status, and update time. Opening a row preserves project context. | [Project runs](../images/phase-78/approved-project-runs.webp) |
| Failed run | Open the failed event by default, with its reason and any recorded tool arguments and result. The timeline lets the member inspect earlier and later events. | [Failed](../images/phase-78/approved-run-failed.webp) |
| Completed run | Open the final answer by default. Earlier expert responses and tool calls remain selectable. | [Completed](../images/phase-78/approved-run-completed.webp) |
| Running run | Open the active event by default. Show in-flight tool arguments and the waiting state until a result arrives. A member can inspect earlier events while the timeline updates. | [Running](../images/phase-78/approved-run-running.webp) |

The live stream continues beyond run completion. Use the terminal snapshot's `lastSequence` to
finish replay and release the connection after that event has been received.

### ForgeUI layout and state

- Keep Account at `/` and `/account`. Add Runs to the existing signed-in navigation.
- Use `/runs` for the picker, `/runs/{projectId}` for the project list, and
  `/runs/{projectId}/{conversationId}` for detail. The authenticated run snapshot must match the
  route's project before the page opens its event stream.
- Each page owns its read state and uses one server-side read client. The detail page owns the
  sequence cursor and selected event. It preserves a member's selection during live updates,
  cancels reads when navigation changes, and renders tool arguments and output as encoded text.

## Ownership

- ForgeUI resolves the member server-side from the authenticated session. All project, run, and
  event reads use that member. Project and conversation IDs identify records within the member's
  scope.
- The internal Conversation Host owns the directory and conversation state in Table and Blob.
  Keep the existing member-scoped directory and conversation lookups. Foreign project lists
  reveal no runs. Foreign and unknown conversation detail and event streams both return not found.
- ForgeUI calls a trusted internal Host read contract using its service identity. Scope the
  identity to viewer reads. The CLI keeps the existing platform-key route through ForgeAPI.
  ForgeUI needs no conversation datastore credentials and no CLI platform key.

### Open decisions for authenticated reads

| Decision | Design to settle |
|---|---|
| Workload authentication | Use the existing Azure managed identities for ForgeUI, ForgeAPI, and the runner. Proposed Host policy validates an Entra workload token for a dedicated audience and permits each identity only the routes it needs. Install token senders before enforcing the policy across the Host read routes. Confirm workforce-tenant registration and the principal policy before handoff. [Validate claims](https://learn.microsoft.com/en-us/entra/identity-platform/claims-validation) · [Managed identity](https://learn.microsoft.com/en-us/dotnet/azure/sdk/authentication/user-assigned-managed-identity) |
| Project label | The project declaration and Host directory currently carry the project ID. Choose the display-name source and behavior for existing projects before extending the contract. |

## Build order

| Slice | Work and verification |
|---|---|
| Host project discovery | Extend `IProjectMissionConversationDirectoryStore` with `Task<Guid[]> ReadProjectIdsAsync(Guid memberId, CancellationToken ct)`. Query the existing directory with a [PartitionKey range](https://learn.microsoft.com/en-us/rest/api/storageservices/designing-a-scalable-partitioning-strategy-for-azure-table-storage). Start at the exact member prefix ending in `:` and stop before the same prefix ending in `;`. Select only partition keys, parse and deduplicate project IDs, and return them in ID order. The Host owns this read and propagates storage failure. Verify two members with overlapping project IDs, multiple runs in one project, and an empty member. Default-path acceptance is N/A for this internal slice, which adds no endpoint. |
| Authenticated viewer reads | Lock the workload authentication configuration and project display-name source before implementing the internal API. Reuse member-scoped project runs, snapshots, and event replay. |
| ForgeUI pages | Wire the four approved screens to the authenticated read contract. Show an empty state for no projects or runs, an explicit retryable error for a failed read, and the last loaded events on stream interruption. Reconnect from the last applied sequence. |

## Earlier concept mockups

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

On the published ForgeUI at `https://forge.katasec.com/` and the normal hosted Conversation Host,
sign in, open Runs, and choose a project populated by real `forge run` invocations. Compare the
approved screens and run states in a browser. Confirm that a second test member sees only
their projects and runs, and receives not found for the first member's run and event stream.
Confirm that a finished run replays through its terminal sequence and a running run displays
new events. For an interrupted read, verify that the existing timeline stays visible and retry
resumes from the last applied event.
