# Local run history contract

**Status: independent source reviews passed.** Scope comes from [local pipeline execution](local-pipeline-execution.md).
Default-path acceptance for this design edit is N/A.

The client runs the existing pipeline and reports its history. ForgeAPI authenticates the member
and uses the existing Conversations ingress and reply queues. Conversation Host admits the run,
assigns event order, commits bodies and events, and serves the canonical view. The same contract
applies when the client swaps its model provider. The pipeline and the model adapter do not hold
Conversation transport or storage credentials.

```mermaid
sequenceDiagram
    participant C as forge-client
    participant A as ForgeAPI
    participant H as Conversation Host
    participant V as Run viewer
    C->>A: Create conversation, stage named inputs, start local turn
    A->>H: Authenticated commands on existing ingress
    H-->>C: Accepted turn and run IDs via reply and API
    C->>C: Run existing PipelineRunner and IChatClient
    loop Ordered history
        C->>A: Append fact or upload output
        A->>H: Stage body, commit fact
        H-->>C: Canonical receipt via reply and API
        H-->>V: Existing live events and replay
    end
    C->>A: Append terminal outcome
    A->>H: Commit final answer or error with status
    H-->>C: Terminal receipt via reply and API
```

## Commands

The names below are proposed Contracts message names. HTTP commands use the existing
`POST /api/{MessageName}` convention with platform-key authentication. ForgeAPI supplies the
authenticated member to the ingress bus. Contracts uses strict source-generated JSON with closed
fact discriminators and the existing body checks. Responses use the existing error envelope.
Extend the existing [source-generated JSON context](https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/source-generation).

| Command | Request | Success response and effect |
|---|---|---|
| `CreateMissionConversation` and `UploadMissionInput` | Existing requests and named input staging. The client uses the same start command ID for each input upload. | Existing responses. Keep the project association, pinned package, and owned input references. |
| `StartLocalMissionTurn` | Existing `SubmitMissionTurnRequest`. Require exactly one of `Text` and `Inputs` and omit `Workspace`. | HTTP 202 with `StartLocalMissionTurnResponse(ConversationId, TurnId, TurnAttemptId, AcceptedSequence, Status, ExpiresAtUtc)`. Reuse turn and attempt IDs derived from `CommandId`. Commit the user input and `Running` in one transition with the local run marker and expiry. There is no dispatch obligation. |
| `AppendLocalRunFact` | `ConversationId, RunId, Ordinal, Fact`. `RunId` is the accepted `TurnAttemptId`. `Ordinal` is a positive 32-bit integer starting at 1 and counts facts in producer order. The table below defines `Fact`. | HTTP 200 with `LocalRunFactReceipt(RunId, Ordinal, AcceptedSequence, Status)`. `AcceptedSequence` is the last event in this transition and `Status` is the status at that point. |
| `UploadLocalRunOutput` | Raw bytes and ordinary content type, following `UploadMissionInput`. Headers `X-Forge-Conversation-Id`, `X-Forge-Run-Id`, `X-Forge-Fact-Ordinal`, `X-Forge-Step-Ordinal`, `X-Forge-Relative-Path` identify the artifact. The client percent-encodes each UTF-8 path segment and keeps the literal slash separators. ForgeAPI decodes once and requires a canonical round trip before it derives the existing output identity from the decoded path. | HTTP 200 with the same receipt as append. API derives length and digest and stages the bytes. The Host validates and adopts them and commits the `Artifact` event at that ordinal. |
| `RenewLocalRun` | `ConversationId, RunId, RenewalNumber`. The first renewal is 1. | HTTP 200 with `LocalRunLease(RunId, RenewalNumber, ExpiresAtUtc)`. Commits the Host's deadline update without adding a history event. |
| `CancelMissionTurn` | Existing `ConversationId, TurnId, TurnAttemptId, CommandId`. | Existing reply. A committed cancellation records `Interrupted` with the existing operator cancellation reason. If the turn is already terminal, return its stored status. |

Start admission retains the existing positive-credit check, validated launch, and
named-input adoption. For the first release the Host permits a `NoHands` launch with a pinned
subscription model or with no reachable LLM step. ForgeAPI applies the current credit check on
each start submission. A start retry that reaches the Host and matches a persisted receipt returns
the original local receipt and deadline. Match on command, local start kind, pinned launch, and
submitted input shape and descriptor. If credit has fallen and a retry returns 402, the client
does not start execution. Any earlier accepted attempt will expire as interrupted. Before
executing after an ambiguous start reply, the client uses the
existing snapshot to confirm that the accepted run is still active and the lease is usable. It
executes the pipeline at most once in the process that submitted it. This contract covers the CLI's
one-turn run in a new conversation. The Host checks exact start receipts first, then rejects a
different start command ID if that conversation already accepted a local run. Client pins
`NoHands` even if the project declares folders.
Pass an empty Core `ChatHistory` as the existing durable executor does on a first turn, preserving
root prompt binding. Stop accepting old hosted submissions before draining their accepted work.
A distinct start message rejects old binaries at the cutover.

## Facts and stored events

The Host derives the fact ID from `(run ID, ordinal)` using a distinct deterministic ID tag.
It writes its own member identity, participant, event ID, conversation sequence, status and
timestamp. A step is identified by the ordinal of its `stepStarted` fact, so the loop attempt
number or expert name alone never joins concurrent or repeated steps. Use the existing Core
`StepKey` and attempt to map traces to that ordinal in the client. Carry a nullable `StepOrdinal`
on stored step events and an optional `StepLocation(MissionPath, ExpertName, StepKey)` on
`ParticipantStarted`. Append `ModelRequested` and `ModelResult` to the existing enum without
renumbering stored values. `ModelRequested.Text` is the hydrated messages JSON. A `ModelResult`
has either `Text` on success or `Reason` on failure. The existing viewer and transcript use
the step ordinal to present both. An older record can still use the existing read projection
where its event shapes remain in use.

| Discriminator | Fields | Host projection and validation |
|---|---|---|
| `stepStarted` | `MissionPath: string[], ExpertName: string, StepKey: string, Attempt: int` | `ParticipantStarted` with the existing expert label and step correlation. Resolve the expert kind from the validated launch. |
| `modelRequested` | `StepOrdinal: int, Messages: [{ Role: user \| assistant \| system, Text: string }]` | `ModelRequested`, text body containing the ordered rendered messages as JSON. The referenced step must be an open LLM step and have no model request yet. |
| `modelSucceeded` or `modelFailed` | `StepOrdinal: int, Text: string` | `ModelResult`, with a success or failure outcome. Record the raw returned text on success or the existing safe model failure message on failure. Require an open request for this step. A raw reply remains in history even when a judge later rejects it. |
| `stepSucceeded` or `stepFailed` | `StepOrdinal: int, Text: string` | `ParticipantMessage` or step `Error` with existing attempt and label. A successful LLM step needs a successful model result. Failed steps may have failed before invocation. If they issued a request, record its result before closing the step. A failed step alone does not end a mission with loops. |
| `output` | Via `UploadLocalRunOutput` only | Existing `Artifact` and `ConversationArtifactReference`. Match an open exec step and its attempt. Check the canonical path against `GetStepOutputDirectory`, reject a repeated path at a different ordinal, and validate and adopt the bytes before the event. |
| `runSucceeded` or `runFailed` | `Text: string` | Commit final top-level `ParticipantMessage` if supplied, or top-level `Error` with the text as its reason, with the terminal `RunStatus` in one Host transition. Success requires contiguous facts, closed steps, and no pending model requests. Preserve the existing treatment of a successful empty reply. |

Model request and result events are inert history. Their wire shapes have no Hands request,
continuation, actor, credit, usage, or dispatch fields. Capture at the common model call
boundary with the invoking step correlation, after rendering the current judge instructions and
before parsing the returned text as expert output. Keep subscription raw JSON text and its
existing safe failure messages. Terminal control comes from the Host's typed transitions.
The requested row stays visibly pending until a result arrives or the run ends. Preserve today's
source order for parallel groups that can invoke a subscription model. The local composition
uses Core's existing ordered dispatch for those groups with either model implementation.
If Core cancels a started parallel sibling and continues the mission, report any pending model
call as `modelFailed` and close the step with the existing failure projection and a cancellation
reason. Use the enclosing run's reporting token so the sibling's cancelled token does not suppress
the record. This frees the step state and distinguishes cancellation from a dropped completion.
Cancel or expiry handles whole-run interruption, where open steps can remain in the trail.
Token deltas are outside the durable contract, as in today's trace.

## Commit and recovery

- **Commit order.** Reuse `ConversationGrain.CommitTransitionAsync` and its confirmed events and
  body intake. The Client reports through one ordered writer with bounded pending work. It starts
  the pipeline after admission. It commits a model request before launching that call, matching
  today's recorded request before inference. Other execution can continue while ordered writes
  drain. The CLI waits for the terminal receipt before printing a successful final answer.
- **Retries.** Before any staging, the Host checks ownership and looks up the receipt for the
  same run and ordinal, even after terminal status. Compare the canonical typed fact metadata
  including all body lengths and digests. Exact matches return the original receipt without
  staging. Store the request fingerprint and receipt within the existing event/idempotency
  transaction. The active checkpoint retains only progress position, open steps, one pending
  fact, and the lease. Prior receipts remain in event storage.
  A 409 rejects a changed duplicate, an ordinal gap, or a new fact after termination. A 404
  covers an inaccessible conversation. A 400 or 413 rejects invalid or oversized content. The
  client retains the same ordinal and bytes and retransmits the identical request after a lost
  reply. SSE is for observation. It never invokes a model again to reconstruct a write.
- **Staging.** A body-bearing command uses one internal `StageLocalRunFactChunk` envelope:
  `ConversationId, RunId, Ordinal, FactHeader, Index, Count, Bytes`. The header carries the
  body descriptor with the exact fact metadata. The Host validates
  metadata, descriptor, run and next ordinal on the first chunk and binds one pending header to
  that ordinal. Require the same header and descriptors for subsequent chunks and final commit.
  A chunk answer is either `202` (continue) or `200` with the exact existing fact receipt (stop).
  Bodyless facts go directly to commit with the same receipt rules. Use the current 4 MiB text
  body and 192 KiB chunk limits. Validate encoded ingress, event, receipt and checkpoint sizes
  before staging. Recheck at commit. Send the chunk bytes as the raw AMQP body and the bounded
  header as metadata. ForgeAPI uses the same request/reply transport, extending the current
  input-only chunk wiring for this typed command. [Service Bus limits](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-quotas)
  Before staging an output the Host checks the existing 32-file / 100 MiB aggregate, descriptor,
  and output path bounds. Preserve the existing content identity computed by
  `Body(runId, "mission-content/" + OutputPathSlot(relativePath))` and that owner and slot in
  `CommitContentAsync`. The fact ID is independent of the content ID. Verify length and digest before
  adopting bytes and publishing the event. The pending header cannot make content visible.
  On terminal state, retain the pending identity for cleanup only until its unadopted staging
  data is removed. The owning grain serializes chunk writes, adoption, and cleanup. Reuse the same
  reminder to retry cleanup after an interruption. The committed receipt takes precedence over
  cleanup. Delete only storage derived from the stored pending header, with adoption checked in
  the owning grain.
  Client retains the same binary input bytes that `RunInputs.BuildAsync` uploaded and verifies
  the accepted references when preparing the local workspace. Later steps use the local output
  registry. ForgeUI continues to read the existing artifact event projection. The current
  byte read endpoint is Runner-only. Local execution needs no replacement download route.
- **Interruption.** The Host persists a renewable five-minute deadline at acceptance. The client
  renews once per minute even during a long step or upload. These are internal constants. The
  interval leaves room for several existing 30-second command reply windows. Renewal requires
  the next renewal number, and repeating the latest committed number returns its old receipt
  without extending the deadline again. Reuse an
  [Orleans durable reminder](https://learn.microsoft.com/en-us/dotnet/orleans/grains/timers-and-reminders#reminders),
  registered before start commits and removed after expiry and cleanup are no longer owed. Its
  callback rereads the persisted deadline and commits `Interrupted` after expiry. The grain rejects
  new progress or renewal after expiry even
  if the reminder is delayed. The client stops local work if it can no longer confirm that the
  run is active before its last confirmed expiry. For its own stop timer the client counts the
  lease duration from the first send of the acknowledged start or renewal on a monotonic clock.
  A terminal event or definitive lease rejection also stops local work.
- **Cancellation and failure.** Ctrl+C cancels local execution first. Give already produced facts
  a bounded chance to flush, then send the existing cancel command with a separate token. If the
  Host remains unavailable, expiry records the interruption. A definitive size failure before
  staging stops execution and records a bounded `runFailed` reason at the unused ordinal, as
  Runner does for oversized output today. An ambiguous append is retried identically up to the
  expiry confirmed when the first ambiguity occurs. The writer makes at most one retry within
  that deadline. On a definitive rejection other than a pre-staging size failure, or when the
  retry cannot confirm the receipt, stop local execution and renewals. Report the recording
  failure and let the Host record interruption. Validate a duplicate cancel against its stored command kind,
  turn and attempt before returning its original outcome.
  Preserve all committed facts. A permanent client loss can leave an in-flight observation
  unrecorded, so the Host reports interruption. First committed terminal outcome wins over later
  expiry, cancel, or completion. A recoverable disconnect uses the existing SSE sequence cursor.

The public edge authenticates and routes. The internal Host owns Conversation Table and Blob state
and validates scoped commands and content before adoption. API has ingress send and reply listen
only. The client has the existing platform key and the selected provider's existing sign-in. These
are Type 1 write contracts through the existing tier boundary. They require no new identity,
datastore, queue or grant. Server persistence and validation are independent of the local
or future cloud model adapter.

## Reuse and verification

| Owner | Code to reuse | Required observation |
|---|---|---|
| Conversations Contracts and Host | `ConversationContractsJsonContext`, `DecideMissionConversationTurnAsync`, `ResolveMissionTurnReceiptAsync`, `CommitTransitionAsync`, existing body intake, content storage, cancel and SSE | Admit with no `DispatchOwed`. Replay identical start, append, output, and terminal writes. Reject changed duplicates, missing prior ordinals and cross-member staging. Test restart, expiry, and terminal races. |
| ForgeAPI | `ConversationEndpoints.MapBodyCommand`, `UploadMissionInputAsync`, existing auth, body staging helpers and credit check | Use the normal ingress and reply queues with member auth and 402 behavior. Verify output bounds and rejection without storage or worker authority at the edge. |
| forge-client and Core | `ProjectConversation`, `PipelineRunOptions.OnTrace`, existing CLI adapter and output collection | Report rendered prompts, raw replies including rejected judge replies, step results and artifacts. Preserve cancellation. A retry after a lost committed reply does not invoke the model again. |
| ForgeUI and CLI | `RunTimelineState`, `RunTranscript`, current stream and artifact event projection | The supervisor uses the installed Native AOT `forge`, normal project, `forge login`, signed-in Claude and Codex, and the default `https://api.forge.katasec.com`. Compare live viewer, replay and terminal for the existing subscription demo. Exercise named and binary input, output reuse, cancellation, failure and interruption. Confirm zero Runner dispatch and settlement. |

Update the governing default-path record with the local execution and zero settlement expectation
at cutover. The phase's cutover and default-path gates still apply.

## Review record

| Assignment | Requested model and effort | Result |
|---|---|---|
| Ownership | Astra medium | PASS after verifying credit-gated start retries and expiry. |
| Simplicity | Sol high | PASS after verifying one-turn admission and closure of cancelled siblings. |
| Security architecture | Astra high | PASS on source review after checking bounded retries, member ownership, staging and terminal recovery. The supplemental `references/security-checklist.md` linked by the security skill is absent, so checklist sign-off remains unverified. |

Effective review model and effort were not reported. This was a design review. Product verification
remains part of implementation acceptance.
