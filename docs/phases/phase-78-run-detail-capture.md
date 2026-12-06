# Phase 78 — Run telemetry and viewer

> **Status:** ForgeUI 0.14.0 is live. The unified inspector passed the signed-in ReviewedRogue
> check on 2026-12-06. The hosted HandsDefaultCheck and ReviewReleaseNote rechecks are open.
> See Open acceptance for the remaining Phase 78 checks.

[Project names](phase-78.1-project-names.md) covers naming, rename, and rollout.

## Nested review loops

| Gate | Evidence |
|---|---|
| Local | The actual ForgeUI replayed the complete hosted ReviewReleaseNote trace using Alice dev sign-in. Both loops, named PolicyCheck start #13, raw feedback JSON, and the 20-event log were verified. The release candidate kept the header labels and both loops after the input-description guard. Warning-as-error build passed and 42 tests passed. |
| Release | [ForgeUI #11](https://github.com/katasec/forge-rooms/pull/11) merged as `7510ab2`. [Image CI](https://github.com/katasec/forge-rooms/actions/runs/47610175263) received a private feed 403. The existing Dockerfile built exact merged amd64 source and the ACR operator path published `forge-ui:0.13.0` as digest `sha256:d416c36e6ea176d54c7f046c71238f9c565b7fecca0f829894fb998dfa79235c`. [GitOps #79](https://github.com/katasec/forge-infra/pull/79) changed only the ForgeUI image. |
| Hosted | PASS on 2026-12-06. [Terraform applied](https://github.com/katasec/forge-infra/actions/runs/47610339960), and Azure reported `ca-forge-ui-dev--0000035` healthy with one replica and 100% of traffic. After ordinary Forge sign-in in Safari, [ReviewReleaseNote](https://forge.katasec.com/runs/4995eb22-2c11-4281-ac36-2caa2c4423c6/c91b3db8-8cda-50a3-abc1-005ec058bdca) showed the stacked header, prompt and email draft, Loop 1 feedback at #10, Loop 2 responses at #12/#14, PolicyCheck start #13, all 20 events, raw event JSON and pinned mission source. |

## One Run View

| Decision | Local acceptance |
|---|---|
| Layout | Every run uses one inspector and event-detail renderer. The [UI design system](../design/ui-design-system.md) applies to the stacked header and prompt/answer and to the shared two-pane inspector. Remove the former standalone mission-flow and timeline renderers. |
| Navigation | Event log always offers the ordered replay. Populate the left navigation with supported authored experts, and add attempt groups for a verified loop. When structure or activity is unresolved, the same inspector keeps the ordered log and pinned source. |
| Association | A named step exposes exact same-run starts and resolved Hands activity when the request names that unique mission and expert. Repeated starts remain individual events and responses stay independent. Loop facts retain the validated attempt windows. Hosted Hands requests omit the MCL attempt, so Hands activity for a repeated loop expert stays in the full event log. Only a verified loop supplies a loop label. |
| Defaults | Preserve the completed Hands result and failed/running event defaults in the shared inspector. Start verified loop runs on the first loop when there is no higher-priority Hands result. Keep an explicit selection during replay. Raw JSON remains available. |
| Boundaries | The page retains route, authentication, loading, failure, retry and replay. This is a read-only projection of the existing inputs, with no change to the datastore, identity, authorization, telemetry contract or execution. Capture and loopback replay stay outside the product diff. |
| Local gate | Run actual ForgeUI with dev sign-in and the two recorded histories. HandsDefaultCheck must open the Bash result #7, expose both starts #3/#8 and linked tool facts #5–7, and list all 11 events. ReviewReleaseNote must still expose loops #7–10/#11–14 and all 20 events. Check raw and source disclosure, mobile layout and the repository build/tests before handing back the local links. |

| Local browser evidence | Observation |
|---|---|
| [HandsDefaultCheck](http://localhost:5326/runs/a576aac4-cd17-4379-a3ec-3edd0f3f5b4d/bff85640-e4e5-5f47-b97f-f4be01944126) | Signed in as Alice in local ForgeUI against the recorded hosted history. `CheckHandsCommand` showed starts #3/#8 and linked lifecycle #5–7. The default result #7 showed the Output badge, stdout `forge-stdout`, stderr `forge-stderr`, and exit code 7. The full log showed 11 events, including an empty response #4. |
| [ReviewReleaseNote](http://localhost:5326/runs/4995eb22-2c11-4281-ac36-2caa2c4423c6/c91b3db8-8cda-50a3-abc1-005ec058bdca) | The same inspector showed Loop 1 events #7–10 with the unconfirmed-Friday revision request, Loop 2 events #11–14 with a pass, and all 20 ordered events. The header showed `changes` before “Release change summary” and the recorded email draft below the prompt. |
| [Failed ReviewedRogue](http://localhost:5326/runs/a576aac4-cd17-4379-a3ec-3edd0f3f5b4d/9afe616f-4c2b-5354-8fe5-66c992a7853d) | The shared inspector opened run error #5 in the six-event log. The run showed no final answer, and raw event JSON and pinned mission source both opened. |
| Responsive | Both requested runs fit a 390 px browser frame without horizontal overflow. The inspector stacked beneath the navigation. |
| Build and tests | `dotnet build src/ForgeUI.slnx --no-restore -warnaserror` passed with zero warnings. `dotnet test src/ForgeUI.slnx --no-build` passed all 45 tests with the local Docker socket. |
| Publication | [ForgeUI #12](https://github.com/katasec/forge-rooms/pull/12) merged as `11ed23a`. [Image CI](https://github.com/katasec/forge-rooms/actions/runs/47613529620) received HTTP 403 from the private Conversations.Contracts feed. The release Dockerfile built the merged amd64 source and the documented ACR operator path published `forge-ui:0.14.0` as `sha256:d2f9d6aadf2b982baf6a07b7b7f75b887cf60be05a945edf2c8c42c6f8bf0e80`. [GitOps #80](https://github.com/katasec/forge-infra/pull/80) changed only the ForgeUI image tag. |
| Deployed | [Terraform apply](https://github.com/katasec/forge-infra/actions/runs/47613692309) passed. Azure reported `ca-forge-ui-dev--0000036` healthy with one replica and 100% of traffic. |
| Signed-in browser | [ReviewedRogue](https://forge.katasec.com/runs/a576aac4-cd17-4379-a3ec-3edd0f3f5b4d/543283e3-a3b7-5f7c-969f-2803a1e66e64) opened in an ordinary signed-in Safari session through the deployed ForgeUI and its internal Conversation Host. The combined Run inspector showed 19 events and `WriteRunNote` with starts #11/#16, Output on succeeded result #15, and `Wrote reviewed-hands-proof.txt`. |
| Remaining hosted rechecks | The [HandsDefaultCheck](https://forge.katasec.com/runs/a576aac4-cd17-4379-a3ec-3edd0f3f5b4d/bff85640-e4e5-5f47-b97f-f4be01944126) and [ReviewReleaseNote](https://forge.katasec.com/runs/4995eb22-2c11-4281-ac36-2caa2c4423c6/c91b3db8-8cda-50a3-abc1-005ec058bdca) local replay checks passed. Their signed-in checks on `0.14.0` remain open. |

## Decision: telemetry is the stream the client already receives

`forge run` already receives everything a run does. Nothing new is captured on the server.

| Telemetry | Comes from (already on the event stream) |
|---|---|
| Expert start / response | Individual `participantStarted` / `participantMessage` timestamps. See the correlation review below. |
| Expert and loop attempt | `participantStarted` text (`Mission:Expert`) and `attempt`, the enclosing mission's loop number. |
| Tool call start / end | `missionHandsInFlight` / `missionHandsResult` timestamps |
| Tool call and result | `missionHandsRequested` (tool, arguments), `missionHandsResult` (text, outcome) |
| Provider | The mission's `using` clause |
| Final answer, run status | For a completed `runId`, the last `participantMessage` with `attempt: null` before its terminal `runStatus`, when present. |

Tokens and cost are not needed for the current goal.

Verified 2026-11-28: run `ebe1ec91-0f0e-53f9-8a7e-79ef629636a7` read through ForgeAPI
(`GetConversation`, `StreamConversationEvents`) returned all 11 recorded events for the initial viewer.

### Steps view correlation review

**Blocked on a shared step invocation ID.** Core puts `StepKey` on start and completion traces.
The runner publishes the expert name only on the start and omits the key from both events. The
durable `eventId` identifies one fact, `runId` identifies a turn attempt, and `attempt` is shared by
steps in one mission loop. Concurrent branches can start in the same loop and finish in either
order. Repeated experts, resumed steps, and failures can also leave multiple starts or a missing
counterpart. Matching by sequence adjacency, timestamp, or loop number would guess the expert.
[Core trace](https://github.com/katasec/forge-mcl/blob/67a39fbec90eb5de58a00de2e6af2056df3dd67f/src/ForgeMission.Core/Runtime/PipelineRunner.cs#L495-L532) ·
[Runner mapping](https://github.com/katasec/forge-runner/blob/4a3cd5c87081d3ea75abf9525e90f979c52f3f97/src/ForgeMission.Runner/Conversations/MissionCommandProcessor.cs#L321-L335) ·
[Event contract](https://github.com/katasec/forge-conversations/blob/00f62eb39d6e9eafcb994c90ab3db3e3902390ac/src/ForgeMission.Conversations.Contracts/ConversationContracts.cs#L156-L171)

| Surface | What the current events support |
|---|---|
| Prompt and final answer | Read the prompt from `userMessage` and apply the terminal-answer rule above for the same `runId`. A completed run can omit the answer. Failed or incomplete runs can show their status and error facts without promoting a partial reply. [Runner terminal facts](https://github.com/katasec/forge-runner/blob/4a3cd5c87081d3ea75abf9525e90f979c52f3f97/src/ForgeMission.Runner/Conversations/MissionCommandProcessor.cs#L286-L317) |
| Expert activity | Show named starts and individual responses or errors with their recorded loop numbers. A named row with its own output and tool activity requires a shared invocation ID across the corresponding facts. |
| Nested loop activity | For a completed, validated linear root with one linear child loop between outer steps, verify the authored sequence of named starts against the same run and recorded attempts, then scope independent events to the resulting attempt windows. An incomplete, unsupported, or contradictory trace retains the full ordered log and readable source. |
| Hands activity | The request gives the mission, expert, arguments, and `toolRequestId`. The Host allows one outstanding request and validates that ID on result submission, but replayed lifecycle and result events omit the ID. A complete ordered prefix supports following the single outstanding request. The request's expert name alone cannot tie it to a repeated step invocation. [Host transitions](https://github.com/katasec/forge-conversations/blob/00f62eb39d6e9eafcb994c90ab3db3e3902390ac/src/ForgeMission.ConversationHost/Grains/ConversationGrain.cs#L376-L480) |
| Event log | Render every durable fact in sequence order with its timestamp. Format valid JSON payloads as readable data, with encoded text for arbitrary output and exact raw payloads available for inspection. The current timeline folds Hands lifecycle facts into the request. |

Baseline checked on 2026-12-05 in signed-in Safari at `forge.katasec.com`. Two completed demo runs
showed 12 and eight timeline entries, a failed run opened on its error, and a plain-text run showed
the same expert starting twice around a Hands Write. Default-path acceptance is N/A for this
documentation-only review. Attaching a response to an individual expert awaits a separate
contract decision.

### Local review of the prompt, answer, and event log

| Decision | Implementation and evidence |
|---|---|
| Layout | Place Prompt and Final answer above the Event log using the [UI design system](../design/ui-design-system.md) and the approved interactive mock. On wide screens give event labels enough room and keep the selected final event visible in the 12-event reference run. Stack the event log and inspector on narrow screens. Show the prompt when the active run ID or replayed terminal fact identifies its turn. On completed runs with no recorded answer, say so. Failed or incomplete runs keep their status and recorded errors visible. |
| Event ownership | `RunDetail` owns route, selection, replay, and retry. `RunTimelineState` projects one row per durable fact in sequence order with its recorded timestamp. The completed status record supplies the `runId` for the answer lookup. Keep unnamed responses unnamed. Render plain text and formatted JSON as encoded Razor values and make each recorded event available as JSON in the inspector. |
| Security and failure boundary | ForgeUI's authenticated run route and existing member-scoped Host client remain the only UI entry and read path. This rendering change has no new tier, store, identity, config, or contract. Interrupted reads retain applied facts, show the existing retry action, and do not promote a partial reply. |
| Default-path acceptance | After release of the ForgeUI image through the normal Terraform rollout, sign in normally at `https://forge.katasec.com/runs` and open the two demo runs and an ordinary or failed run through their project. Use the deployed managed identity and internal Conversation Host without overrides. Confirm the prompt and answer, ordered events, failure behavior, and raw disclosure on the released artifact. |
| Local review gate | Run the actual app with the documented local database and dev sign-in. A loopback replay may replace the Azure Host and token endpoint for this browser check only. Keep captures and replay wiring outside the repo and bind to loopback. The user approved continuing through release after the captured-data view passes the local gate below. |
| Local evidence on 2026-12-05 | Preflight passed four tests. Final build had zero warnings and the filtered solution passed ten tests. Independent review passed after prompt matching gained an interrupted multi-turn regression. At `http://localhost:5286/runs`, dev sign-in and bounded replay of four hosted histories showed the expected prompt and response, 12 ReviewedRogue and eight RawRogue events, readable JSON and raw event disclosure, a failed run's selected error, and a plain-text run's 11 events after Retry. RawRogue stacked without horizontal overflow at 390 px. The app is available for the user's review. |

### Captured-data Run View

Use the approved captured-run mock and [UI design system](../design/ui-design-system.md). This is a read-only projection over the pinned launch and durable event stream.

| Decision | Build and acceptance rule |
|---|---|
| Mission definition | Parse the immutable `PinnedLaunch.Package.MissionSource` with the published MCL Parser. Show a paged strip and an all-steps list in authored order for a flat, unconditional, single-pass root pipeline. Preserve the source in encoded text. For unsupported structures, parser diagnostics or historic launches without a supported package, leave source and the log readable. Use `PinnedLaunch.Definition` only as source fallback. |
| Expert facts | Each uniquely named authored expert can show every `ParticipantStarted` whose recorded text exactly matches the root mission and expert name. Repeated authored slots with the same name cannot own individual starts. Responses remain independent. Declared input/output comes only from scalar keys in the pinned expert's YAML front matter. The viewer uses the YAML parser on the delimited header as data and never resolves paths, assets, or providers. |
| Inspector | On wide screens place prompt and answer side by side and place the ordered log to the left of the inspector. Keep declared step inputs and outputs behind disclosures so the Hands result is near the top. Reuse the event inspector, including an explicit message for a recorded empty response and raw event JSON. Hands output shows a single call directly or offers a picker for multiple recorded requests. Reuse the one-outstanding-request association for same-run lifecycle facts. Absent payloads and contradictory or unmatched lifecycle facts remain individually visible in the log. Link views through the page's event selection. Failed runs open on their error, while a completed run with Hands activity can open on its Hands result. |
| Ownership and failure | ForgeUI stays the authenticated edge and owns route state, replay and rendering. The Conversation Host owns event storage and member-scoped reads. Tier, data access, credentials and the wire contract stay on their existing paths. Missing source, metadata or correlation falls back to readable source or individual event facts. Existing retry and failure behavior still applies. Terminal capture and playback controls are deferred. |
| Done when | Before any push, the actual local app replays the 19-event Hands capture, RawRogue and an ordinary or failed history after dev sign-in. Verify starts #11/#16, empty response #12, Write #13/#14/#15, final answer #18, completion #19, and usable source, log and inspector. Then merge the checked ForgeUI PR, publish its image and roll out only the `ui` tag via the verified forge-infra GitOps PR. Final acceptance is a signed-in check on `https://forge.katasec.com` using the deployed managed identity and real Host, with the same details observed. |
| Local gate (2026-12-05) | PASS at `http://localhost:5286/runs` with real captured histories behind a loopback replacement for the Host and identity endpoint. The browser verified all 19 facts, both WriteRunNote starts, the empty response and its raw payload, the linked Write facts and result, source and declared metadata. RawRogue showed eight facts and structured output at 390 px. The failed run opened on its recorded error. Warning-as-error build passed and all 22 tests passed. Focused review passed after contradictory Hands lifecycle facts were kept separate. [ForgeUI PR](https://github.com/katasec/forge-rooms/pull/9) |
| Publication and rollout | [ForgeUI #9](https://github.com/katasec/forge-rooms/pull/9) merged as `a6571c6`. [Image CI](https://github.com/katasec/forge-rooms/actions/runs/47500154689) received HTTP 403 from the private Conversations.Contracts feed. The release Dockerfile built exact merged source for `linux/amd64` and the documented ACR operator path published `0.11.0`, digest `sha256:9d31b30bebf422d0f60a1ce0b5f8bde57c506107bd90c5cd1475f364f7433b64`. [GitOps #76](https://github.com/katasec/forge-infra/pull/76) [applied](https://github.com/katasec/forge-infra/actions/runs/47500390125). Azure showed `ca-forge-ui-dev--0000032` healthy and serving 100% of traffic. |
| Hosted browser gate (2026-12-05) | PASS on `forge-ui:0.11.0`, revision `ca-forge-ui-dev--0000032`, with ordinary External ID sign-in in Safari and the normal managed-identity Conversation Host read path. At [Forge Runs](https://forge.katasec.com/runs), the completed ReviewedRogue capture showed its prompt, answer and all 19 events. Later exposed both WriteRunNote start links, which opened events #11 and #16. Event #12 showed an empty response and raw JSON with empty text. Hands output showed Write, its arguments, Succeeded, lifecycle links #13–#15, and “Wrote reviewed-hands-proof.txt”. Final answer #18 and Completed #19 stayed in the log. RawRogue showed formatted JSON, eight events and an empty Hands panel. The failed run showed six events and opened on its recorded error with no final-answer card. |

### Terminal-style Hands output

| Item | Decision or evidence |
|---|---|
| Display | Use the approved terminal mock when either `stdout` or `stderr` is a string in the top-level result JSON. An empty string is a recorded stream. Display only the recorded streams, the command when available, and a recorded integer exit code beside the status. Keep raw result JSON inspectable and preserve tool event links. Use the [UI Design System](../design/ui-design-system.md). |
| Ownership and failures | `RunHandsOutput` owns projection and rendering. Use the existing Hands result and request. Unrecognized payloads, legacy tool results and failed calls without process fields use the current result display. Blazor encodes command and stream text. Existing authenticated edge, Host reads, identity and store stay in place. |
| Done when locally | ForgeUI builds cleanly and viewer tests pass. Replay the recorded Bash and Write runs through the local signed-in viewer and verify stdout-only and stderr-only results, with optional command and exit code absent or present independently. The narrow layout and dark appearance were checked with the two-stream capture. Hosted release and signed-in acceptance are a separate gate after local review. |
| Local evidence (2026-12-05) | PASS on ForgeUI at `http://localhost:5306` with development sign-in and loopback replay of the real hosted Bash (11 events) and Write (19 events) captures. Bash showed the decoded command, both streams, exit code 7, and expandable raw JSON. The tool event link opened its recorded event. Write showed the original result and request arguments. A separate stdout-only local fixture showed one stream without command, stderr or exit code. At 390 px the console and page stayed within the viewport. The terminal kept its readable colors in light and dark appearance. Warning-as-error build and all 31 tests passed, including stderr-only and optional metadata cases. |

### Hands output indicator

| Item | Decision or evidence |
|---|---|
| Display | Put a subdued **Output** label in the Event log metadata for a Hands result with nonblank recorded text or reason. Request, in-progress, and empty result rows keep their current appearance. Reuse the existing row link and [UI Design System](../design/ui-design-system.md). |
| Ownership | `RunTimeline` renders the label from its existing event data. No new route, action, identity, event field, or data read. |
| Done when locally | In the signed-in local viewer, the recorded Bash and Write results each show one label. Their request and progress rows and a controlled empty result have no label. The existing row link still opens Event details. Build and tests pass. Hosted acceptance follows local review. |
| Local evidence (2026-12-05) | PASS at `http://localhost:5308` with development sign-in and loopback replay. Bash result #7 and Write result #15 each had one Output label, and the empty-result fixture had none. The Bash row opened Event details and the label fit at 390 px without page overflow. Warning-as-error build and all 31 tests passed. |

### Single run inspector

| Item | Decision or evidence |
|---|---|
| Selection | One selected event drives the inspector and the highlighted log row. A Hands result uses the formatted Hands body inside the existing event header and Raw event JSON disclosure. Other events use the current event body. Remove the tab switch and tool picker. Each result is reachable from its existing log row. |
| Defaults | Keep the opening behavior: completed runs with Hands open on the latest finished call for that run, with the existing pending-call fallback. Other runs use the existing default event. An explicit log or mission-flow selection stays selected. |
| Ownership | RunDetail owns selection; RunEventDetail owns the header, rendering choice, and raw event; RunHandsOutput owns formatted result content. Reuse the selected event and its recorded request association for tool metadata and lifecycle links, with no guessed association for orphaned results. Follow the [UI Design System](../design/ui-design-system.md). No new endpoint, identity, data read, or wire field. |
| Done when locally | In the signed-in local viewer, Bash and Write open on their formatted result, their result rows reopen it, and prompts and Hands request/progress events still show their own details. Verify the raw event disclosure and selected-row highlight. The user reviews the local preview before release. |
| Local evidence (2026-12-05) | PASS at `http://localhost:5313` with development sign-in and loopback replay of the recorded Bash and Write runs. Verified default result selection, ordinary event selection, raw JSON, and the active log row. Operator approved the preview. |
| Publication | [ForgeUI #10](https://github.com/katasec/forge-rooms/pull/10) merged as `19787c4` after a zero-warning build and 34 passing tests, including two malformed-output regressions. [Image CI](https://github.com/katasec/forge-rooms/actions/runs/47508742508) received HTTP 403 from the private Contracts feed. The release Dockerfile built exact merged amd64 source and the documented operator path pushed `forge-ui:0.12.0`, digest `sha256:627ff09a145e5f945212d3cec1d5a42e8284590c51dada4bf4e41cf72fd2f5c5`. [GitOps #77](https://github.com/katasec/forge-infra/pull/77) changed only the UI image and [Terraform apply](https://github.com/katasec/forge-infra/actions/runs/47509069643) passed. Azure reported revision `ca-forge-ui-dev--0000033` healthy, ready, and serving 100% of traffic. |
| Hosted browser gate (2026-12-05) | PASS in Safari through ordinary Forge sign-in. The [Bash run](https://forge.katasec.com/runs/a576aac4-cd17-4379-a3ec-3edd0f3f5b4d/bff85640-e4e5-5f47-b97f-f4be01944126) opened on result #7 with both streams and exit code 7 in one inspector. Selecting Prompt and then result #7 changed that same inspector. Its raw event disclosure showed the recorded result. The [Write run](https://forge.katasec.com/runs/a576aac4-cd17-4379-a3ec-3edd0f3f5b4d/543283e3-a3b7-5f7c-969f-2803a1e66e64) showed the write receipt and request arguments on result #15 in the same layout. |

### ForgeUI session stability

| Item | Decision or evidence |
|---|---|
| Incident | Azure scaled ForgeUI to two replicas. Safari showed a run-page error and a redirect loop, and the app logged an OIDC state unprotect failure. ForgeAPI still returned the ReviewedRogue conversation as completed with 19 events. |
| Change | Pin dev ForgeUI to exactly one replica in `forge-infra/dev/terraform/apps.tf`. This is a reversible scale setting. ForgeUI remains the authenticated tier-1 browser entry point, with the same member-scoped Host read path, image, state ownership, identities, and credentials. Only restore scale-out after the deployed app can maintain browser affinity and shared sign-in keys across replicas. |
| Hosted verification (2026-12-05) | [Infra #78](https://github.com/katasec/forge-infra/pull/78) changed only the replica bounds from 0–3 to 1–1. [Terraform apply](https://github.com/katasec/forge-infra/actions/runs/47511541497) passed. Azure showed revision `ca-forge-ui-dev--0000034` healthy with one ready replica and 100% of traffic. In Safari, continued through Forge sign-in and opened [ReviewedRogue](https://forge.katasec.com/runs/a576aac4-cd17-4379-a3ec-3edd0f3f5b4d/543283e3-a3b7-5f7c-969f-2803a1e66e64#run-inspector) as Completed with the Write result at #15. The stored Bash run also rendered its stdout, stderr, and exit code 7 in the Hands inspector. |

## Approved viewer

Use ForgeUI's signed-in shell and the [UI design system](../design/ui-design-system.md). The viewer
is read-only. Missions start and rerun from the CLI.

| Screen | Approved behavior | Visual reference |
|---|---|---|
| Projects | A normal sign-in opens the project picker at `/runs`, sourced from the signed-in member's mission conversations. The Runs tab returns to the same picker. | [Projects](../images/phase-78/approved-projects.webp) |
| Project runs | Show the selected project's runs, newest update first. Each row shows the mission, its short run ID, one current status, and update time. Repeated launches of the same mission remain separate rows. Opening a row preserves project context. | [Project runs](../images/phase-78/approved-project-runs.webp) |
| Failed run | Open the failed event by default, with its reason and any recorded tool arguments and result. The timeline lets the member inspect earlier and later events. | [Failed](../images/phase-78/approved-run-failed.webp) |
| Completed run | Open the final answer by default. Earlier expert responses and tool calls remain selectable. | [Completed](../images/phase-78/approved-run-completed.webp) |
| Running run | Open the active event by default. Show in-flight tool arguments and the waiting state until a result arrives. A member can inspect earlier events while the timeline updates. | [Running](../images/phase-78/approved-run-running.webp) |

The live stream continues beyond run completion. Use the terminal snapshot's `lastSequence` to
finish replay and release the connection after that event has been received.

### ForgeUI layout and state

- Version the shared stylesheet with Razor's `asp-append-version` so every CSS change gets a new
  URL. The detail page places the compact, timestamped timeline next to the selected event and
  stacks them on small screens. Use the same Final answer label in both panes.
- Sign-in from the homepage or without a requested route opens `/runs`. Valid, explicit deep links
  still return to their requested route. The existing Account links and CLI sign-in stay available.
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
| Conversation Host | [forge-conversations#34](https://github.com/katasec/forge-conversations/pull/34). Zero warnings, 357 local tests, independent review and [package CI](https://github.com/katasec/forge-conversations/actions/runs/46358500505/attempts/5) passed. |
| Token senders | [forge-platform#24](https://github.com/katasec/forge-platform/pull/24) and [forge-runner#37](https://github.com/katasec/forge-runner/pull/37). Zero warnings and 140 ForgeAPI/Billing plus 130 runner tests passed locally. Runner [image verification](https://github.com/katasec/forge-runner/actions/runs/46359491614/attempts/5) and [package CI](https://github.com/katasec/forge-runner/actions/runs/46359491624/attempts/5) passed. |
| ForgeUI | [forge-rooms#6](https://github.com/katasec/forge-rooms/pull/6). Zero warnings, four repository tests, and independent review passed. Controlled browser check with development sign-in, disposable Postgres, and a scripted Host confirmed the project list, terminal replay, failed tool details, escaped output, foreign and mismatched run denial, and rejection of a previous account's retained circuit during a running stream. Host SSE retries resume from the last applied event. |
| Identity | Workforce Entra `Forge Conversation Host Read API (dev)` and its service principal were verified in Graph. Single tenant, v2 access tokens with `idtyp`, no client credentials. Existing per-caller managed identities remain in use. |
| ForgeAPI and runner | [forge-infra#70](https://github.com/katasec/forge-infra/pull/70) [applied](https://github.com/katasec/forge-infra/actions/runs/46370621787). API `0.10.2` and runner `0.25.1` were ready. The default CLI launch with a named file input used Hands to write the expected receipt (conversation `16c1db4a-6f7a-5fa1-b219-f0044aae1927`). |
| Protected Host | [forge-infra#71](https://github.com/katasec/forge-infra/pull/71) [applied](https://github.com/katasec/forge-infra/actions/runs/46371013175). Host `0.13.0` reached `--0000022`; a default CLI launch with Hands wrote the expected receipt (conversation `d883359e-35b7-51e6-bb36-5d4afbc94af2`). |
| Live viewer | [forge-infra#72](https://github.com/katasec/forge-infra/pull/72) [applied](https://github.com/katasec/forge-infra/actions/runs/46371356424). ForgeUI `0.9.0` reached `--0000029`. In Safari at the normal [Runs URL](https://forge.katasec.com/runs), ordinary sign-in showed the acceptance project, a completed run with its final answer, and a failed run with its error. The delayed run `1bb92519-d2bc-5745-bd10-0c9af4a04a27` streamed to completion without a reload. A valid run under a mismatched project showed Not found. |
| Projects-first sign-in and run layout | [forge-rooms#7](https://github.com/katasec/forge-rooms/pull/7) passed four local tests. [forge-infra#73](https://github.com/katasec/forge-infra/pull/73) [applied](https://github.com/katasec/forge-infra/actions/runs/46378392971), and ForgeUI `0.9.1` reached `--0000030`. Ordinary Safari sign-in opened the project picker. The hosted project showed two `ViewerAcceptance` runs with distinct IDs and update times (`d883359e` 07:06 and `16c1db4a` 07:04 UTC). The completed run rendered the final answer alongside the timeline with the versioned CSS. |
| ForgeUI publication | The [0.9.0](https://github.com/katasec/forge-rooms/actions/runs/46369653070) and [0.9.1](https://github.com/katasec/forge-rooms/actions/runs/46377792300) image workflows got `403` restoring private Conversations.Contracts. Both releases used the merged source and release Dockerfile, a read-only package credential as a BuildKit secret, and the ACR operator path. The `0.9.1` image from `a130ff8` has digest `sha256:b2fe3ae0fac487f2c25425ee398d242bd507cdbccba22d76de1f66f444c4fe02`. Restore image CI once GitHub Packages grants `forge-rooms` Actions read access. GitOps rolls out the images. |
| Open acceptance | Verify hosted cross-account denial with a second normal External ID sign-in, reconnect/retry, and the small-screen layout. During the delayed run the heading showed Queued while the participant had started. The durable status has no live writer for Running, so decide how to label observed active work. |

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
