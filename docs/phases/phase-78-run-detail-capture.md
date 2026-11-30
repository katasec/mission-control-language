# Phase 78 — Run telemetry and viewer

> **Status:** projects-first viewer and authenticated reads pass local verification (2026-11-30).
> Code is in draft PRs. Hosted rollout and two-account acceptance are pending.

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
- ForgeUI binds the cached member to the current issuer and subject and clears the viewer on an
  authentication-state change. Blazor rejects circuit reconnect and resume before a new connection
  can receive a prior circuit's render batches. Reload starts a fresh authenticated circuit and
  reads the run history again. A Conversation Host stream interruption on an active circuit
  keeps the last loaded events. [Blazor SignalR reconnection](https://learn.microsoft.com/aspnet/core/blazor/fundamentals/signalr?view=aspnetcore-10.0)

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

### Authenticated read contract

The browser uses ForgeUI's existing session. ForgeUI sends a fresh request to the internal
Conversation Host with the session member ID and an app-only Entra access token. ForgeAPI and
the runner also authenticate their existing Host reads. The Host validates the token signature,
expiry, workforce-tenant issuer, dedicated GUID audience, app-only `idtyp=app` claim and the
allowlisted managed identity `oid`. Every data route applies its caller policy before reading the
server-provided member header. Missing or invalid tokens return 401. A valid identity outside the
route policy receives 403. The Host still scopes data to the member. [JWT bearer authentication](https://learn.microsoft.com/aspnet/core/security/authentication/configure-jwt-bearer-authentication?view=aspnetcore-10.0) · [Microsoft Entra claims validation](https://learn.microsoft.com/en-us/entra/identity-platform/claims-validation)

| Host read | Allowed calling services | Response |
|---|---|---|
| `GET /mission-projects` | ForgeUI | JSON array of project GUIDs from the member's directory. |
| `GET /mission-conversations/{projectId}` | ForgeUI, ForgeAPI | Existing `ListMissionConversationsResponse`. |
| `GET /conversations/{conversationId}` and `/events?after={sequence}` | ForgeUI, ForgeAPI | Existing `GetConversationResponse` and the ordered SSE `ConversationEvent` stream. |
| `POST /mission-hands/work` | ForgeAPI | Existing Hands work contract. |
| Conversation body and content reads | forge-runner | Existing runner read contracts. |

Use the deployed user-assigned identities with `ManagedIdentityCredential`. Each sender uses
`ConversationHostBaseUrl`, `ConversationHostAuth:Audience` (the API resource client ID) and
`ConversationHostAuth:ClientId` (that sender's managed identity client ID). Request
`api://{audience}/.default`. Host settings are `ConversationReadAuth:TenantId`, `:Audience`,
`:ViewerPrincipalId`, `:ApiPrincipalId` and `:RunnerPrincipalId`. Provision the API resource in
the Azure workforce tenant with v2 access tokens and the `idtyp` access-token claim. Configure and
roll out the ForgeAPI and runner token senders before switching the Host read routes to require
tokens, then release the viewer. The Host's Table and Blob roles stay with its own identity.
[Managed identity](https://learn.microsoft.com/en-us/dotnet/azure/sdk/authentication/user-assigned-managed-identity)

The picker displays the first eight characters of each project ID in this slice. The full ID
remains the route key. Use the pinned launch's root mission name for the run label when present
and the conversation ID otherwise. Display-name metadata requires its own product change.

## Delivery

| Slice | Evidence and remaining work |
|---|---|
| Conversation Host | [forge-conversations#34](https://github.com/katasec/forge-conversations/pull/34). Zero warnings, 357 local tests and independent review passed. Covers existing directory rows, project isolation, JWT and caller policies, and owner-only snapshot and SSE reads. The [package verification job](https://github.com/katasec/forge-conversations/actions/runs/46358500505/job/141648069779) failed at artifact upload because storage quota is full. |
| Token senders | [forge-platform#24](https://github.com/katasec/forge-platform/pull/24) and [forge-runner#37](https://github.com/katasec/forge-runner/pull/37). Zero warnings and 140 ForgeAPI/Billing plus 130 runner tests passed locally. Runner [verification](https://github.com/katasec/forge-runner/actions/runs/46359491614) and [packaging](https://github.com/katasec/forge-runner/actions/runs/46359491624) hit the same artifact storage quota. |
| ForgeUI | [forge-rooms#6](https://github.com/katasec/forge-rooms/pull/6). Zero warnings, four repository tests, and independent review passed. Controlled browser check with development sign-in, disposable Postgres, and a scripted Host confirmed the project list, terminal replay, failed tool details, escaped output, foreign and mismatched run denial, and rejection of a previous account's retained circuit during a running stream. Host SSE retries resume from the last applied event. |
| Hosted rollout | Bootstrap the dedicated Entra API registration and service principal in the workforce tenant. The Terraform CI identity has no Graph app-role assignment or direct directory role. Set the non-secret application ID and existing managed identity IDs through the normal forge-infra PR path. Deploy token senders, then the protected Host, then ForgeUI. Confirm the default path in the browser and verify a normal CLI run. |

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
