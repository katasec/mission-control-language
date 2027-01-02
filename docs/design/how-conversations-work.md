# How conversations work

The [default-path verification](default-path-acceptance.md#local-run-verification) records the live evidence.
The [local run history contract](local-run-history.md) defines the messages,
receipts, and recovery rules. Paths without a repo prefix are in
`forge-conversations/src/ForgeMission.ConversationHost/`.

## `forge run` decisions

| Decision | Rule |
|---|---|
| Project file | Every run needs `forge.project.json` (or `--project <file>`); without one, `forge run` stops with a clear message. `forge project create` writes it. There is no mission version pinning and no `<Mission>@1` declaration. |
| Execution | Forge Client opens the project and starts one new conversation per launch. It runs the mission locally through Core's `PipelineRunner`, using the selected signed-in subscription CLI for reachable LLM steps and the project's folders for agent reads. |
| Complete turn | Forge Client records rendered model requests, raw replies, expert steps, artifacts, errors and the final outcome. `forge run` prints the final answer to stdout, and prints diagnostics, the conversation ID and optional verbose history to stderr. |
| Code steps | A mission can mix `exec`, `onnx` and other expert steps with `llm` steps. Local `exec` inherits the user's authority, with package assets, verified inputs and accepted outputs staged for the mission. |
| State ownership | Conversation Host owns the durable event log, mission content, input and output bytes, and live replay. Forge Client owns the local execution and its workspace. |
| Inputs | `forge run <mission> "<prompt>"` fills the mission's one parameter. Named input text and UTF-8 files go in `Strings`. Binary files use forge-client's `UploadInputAsync` and named `Artifacts`. `@file` is one file up to 100 MiB. `--input` cannot name the root input. |
| Config file | On first use `forge` writes `~/.forge/config.json` with `api.endpoint` (default `https://api.forge.katasec.com`) and `oci.endpoint` (default `ghcr.io/katasec`), keeping settings already there. A fully qualified OCI reference works without changing it. If the file cannot be written, `forge` stops at startup. |
| Deleted | `forge exec`, `--mode`, the stateless one-shot `ExecuteMission` path, and forge-client's mission version lifecycle (drafts, candidates, evaluations, approvals, submissions). |

## Overview

```mermaid
flowchart LR
  CLI["forge run<br/>Forge Client + Core PipelineRunner"] -->|"model calls"| PROVIDER["IChatClient<br/>Claude or Codex CLI"]
  CLI -->|"HTTPS, platform key"| API["ForgeAPI edge"]
  API -->|"commands + body chunks"| ING[["conversation-ingress"]]
  ING --> HOST["Conversation Host<br/>ConversationGrain"]
  HOST -->|"receipts"| REP[["conversation-reply"]]
  REP --> API
  API -->|"authorized queries and SSE"| HOST
  UI["ForgeUI run viewer"] -->|"authorized replay and live events"| HOST
  HOST <-->|"events, state and receipts"| TBL[("Table<br/>forgeconversationevents")]
  HOST <-->|"bodies and artifacts"| BLOB[("Blob<br/>forgeconversationartifacts")]
```

| Part | Owns |
|---|---|
| Forge Client | Local mission execution, workspace and ordered reporting of run facts. |
| ForgeAPI | Platform-key authentication, start credit check, and transport to the Conversation Host. |
| Conversation Host | Admission, lease, event ordering, canonical receipts, bodies, artifacts, and live and historical reads. |
| ForgeUI | Presentation of the same durable events during a run and on reload. |

Commands go through Service Bus. Queries and event streams use authorized direct HTTP reads.
See [command-bus architecture](command-bus-architecture.md) and the Host README for identity rules.

## 1. A turn's life

1. **Prepare.** `forge run` validates the mission locally, opens the selected project and creates a new
   conversation with a [history definition](local-run-history.md#commands). Assets and expert bodies
   stay on the client. Binary named inputs are staged with the same command ID as the start
   request. Named text is included with the request.
2. **Admit.** ForgeAPI checks credit and sends `StartLocalMissionTurn` through ingress. The Host
   checks inputs against the saved declaration, commits the user input and `Running`, and returns the turn and
   attempt IDs, accepted sequence and lease deadline. The attempt ID is the run ID.
3. **Execute.** Forge Client runs Core's `PipelineRunner` with the selected `IChatClient`. It
   records the ordered model request before invoking the model. It records the raw reply before
   the expert applies its result handling, and records each step outcome and produced artifact.
4. **Finish.** The Host commits the final answer or error with the terminal status. The CLI
   waits for the receipt before printing a successful result. The current run viewer uses the
   same events for live display and replay.

## 2. Storage

For local runs, the executable package stays on the computer that runs it. The Host
stores a [history definition](local-run-history.md#commands) once. The project directory
uses the conversation ID as its run key. It holds no copy of the definition or status.
The run list reads the latest snapshot for each indexed conversation.

```mermaid
flowchart LR
  Folder[Mission folder or extracted OCI] --> Client[Forge Client and Core]
  Client -->|Definition once, inputs, events and outputs| API[ForgeAPI]
  API -->|Authenticated commands| Host[Conversation Host]
  Host -->|Conversation ID| Directory[Project directory]
  Host -->|Definition and run state| State[Conversation state]
  Host -->|Ordered events and receipts| Events[Conversation history]
  Host -->|Content| Bodies[Blob storage]
  Host -->|Snapshots and events| Viewer[Run viewer]
```

### One commit = one entity-group transaction

```mermaid
flowchart TB
  subgraph P["One partition per conversation in forgeconversationevents"]
    S["s-state<br/>Version + ConversationState JSON<br/>in 64 KiB binary chunks"]
    E1["0-{seq:D19}<br/>EventJson, Bodies, RunId"]
    E2["0-{seq+1}"]
    R1["1-{eventId:N}<br/>receipt: Sequence, EventJson,<br/>AcceptedCommandJson, Bodies"]
    R2["1-{eventId2:N}"]
  end
  T["One SubmitTransaction"] -->|"Add first time, else Replace If-Match ETag"| S
  T -->|"Add"| E1
  T -->|"Add"| E2
  T -->|"Add"| R1
  T -->|"Add"| R2
```

The partition key is `v1|{tenant}|{conversationId:N}`. `ConversationGrain` is a
`JournaledGrain<ConversationState, ConversationTransition>` on Orleans' `CustomStorage` provider
(`Grains/ConversationGrain.cs`, `Program.cs`). The grain itself is the storage adapter:
`ReadStateFromStorage` reads the `s-state` row; `ApplyUpdatesToStorage` writes the state row, the
new event rows and their receipt rows in **one** Table transaction
(`Persistence/AzureTableConversationEventStore.cs:59-81`). Either all rows land or none do, so
a state update and its event rows become visible together.

| Row | Key | Holds |
|---|---|---|
| State | `s-state` | Journal `Version`, the serialized state in 64 KiB binary chunks (max 960 KiB) |
| Event | `0-{sequence:D19}` | Public event JSON (max 30 KiB, bodies excluded), body references, run id |
| Receipt | `1-{eventId:N}` | Sequence, event JSON, the accepted command (max 32 KiB) or `LocalRunFactReceiptJson`, which holds the fact fingerprint and canonical response |

Limits are in `Persistence/ConversationJsonLimits.cs`. The 30 KiB event cap keeps JSON inside a
Table string property (32K UTF-16 units).

### Conditional events

```mermaid
flowchart LR
  D["decide against<br/>confirmed State"] --> V["validate sizes,<br/>unused event ids"]
  V --> RC["RaiseConditionalEvent"]
  RC -->|"true"| PUB["publish events,<br/>reply"]
  RC -->|"false, version moved"| D2["re-read, decide again<br/>receipt decides"]
  D2 -->|"second loss"| X["throw, message redelivered"]
```

Every mutating call goes through `CommitTransitionAsync` (`Grains/ConversationGrain.cs`).
It never uses unconditional `RaiseEvent`, because Orleans would retry that on top of newer state
without re-validating. A conditional event that loses (412 on the state ETag, or 409 on the
first-write Add) is re-decided once; on the retry the receipt row turns a duplicate into
"already accepted". A method returns only after its commit is confirmed, so queue consumers
complete a message only once it is durable.

### Bodies in Blob

The edge stages command bodies in chunks before the enclosing command. Events keep references to
bodies in Blob while the Host enforces length and digest before accepting them. The receipt and
fact are committed with state changes in the same Table transaction. `ConversationBodyHydrator`
loads the saved text and reasons on reads. Existing events with historical tool arguments and
results use the same hydration. Named inputs and produced artifacts keep their binary bytes.

See [staging and commit rules](local-run-history.md#commit-and-recovery) for
exact replay, conflicts and cleanup.

## 3. Live events

### Fan-out: grain → observers → hub → SSE

```mermaid
flowchart LR
  G["ConversationGrain<br/>ObserverManager<br/>in memory, 2 min lease"] -->|"OneWay OnEventsAsync<br/>after a confirmed commit"| O1["Observer<br/>Host A"]
  G -->|"OneWay"| O2["Observer<br/>Host B"]
  O1 --> HUB1["ConversationEventHub A<br/>64-item channel per reader"]
  O2 --> HUB2["ConversationEventHub B"]
  HUB1 --> R1["SSE reader 1"]
  HUB1 --> R2["SSE reader 2"]
  HUB2 --> R3["SSE reader 3"]
  REN["ConversationObserverRenewal<br/>every 30 s"] -->|"resubscribe + CatchUp item"| HUB1
```

- Each Host keeps one observer per conversation it has readers for. The first reader subscribes
  it on the grain; the last one leaving unsubscribes it (`Api/ConversationEventHub.cs:10-22`).
- The grain notifies observers one-way after a confirmed commit, so a dead or slow Host never
  blocks a commit (`IConversationEventObserver`, `ConversationGrain.NotifyObservers`).
- The observer list lives in memory and is lost if the grain reactivates elsewhere. Every 30 s
  each Host resubscribes and tells its readers to catch up from the Table
  (`Api/ConversationObserverRenewal.cs`). So a lost list costs at most ~30 s of live delay, never
  a lost durable event.
- A reader whose 64-item channel is full is dropped; its stream ends and the client reconnects.

### SSE cursor and gap rule

```mermaid
flowchart TB
  START["connect with after = cursor"] --> REP1["replay Table rows after cursor"]
  REP1 --> SUB["subscribe to hub"]
  SUB --> REP2["replay Table again, closes the race"]
  REP2 --> LOOP{"next live item"}
  LOOP -->|"CatchUp"| REP3["replay Table from cursor"] --> LOOP
  LOOP -->|"seq at or below cursor"| SKIP["skip"] --> LOOP
  LOOP -->|"seq = cursor + 1"| WRITE["write with id = seq<br/>cursor = seq"] --> LOOP
  LOOP -->|"seq beyond cursor + 1"| GAP["replay missing range"]
  GAP -->|"filled"| LOOP
  GAP -->|"Table lacks it"| CLOSE["close stream<br/>client reconnects from last id"]
```

Sequences are contiguous, so the writer only ever writes `cursor + 1`
(`Api/ConversationSseWriter.cs:73-117`). A live event further ahead means a publish was missed (an
ambiguous commit publishes nothing), so the gap is filled from the Table first. Writing it directly
would move the client's `id:` past an event it never saw. Each event is hydrated before writing.

## 4. The `forge run` client

`ForgeDurableRun` in forge-mcl prepares the mission and delegates to forge-client. The client
handles the workspace and history writes. Core handles the experts, loops, branches, conditions,
and step execution. `--verbose` displays committed run events on stderr. The final answer goes
to stdout.

### Ctrl-C

Ctrl-C requests cancellation through the existing attempt-scoped `CancelMissionTurn`. The Host
records `Interrupted` with the operator reason for an active run. The CLI stops the local run and
exits 130. If the process disappears without cancelling, the Host expires its unrenewed lease.

### Selecting a model

`forge.toml` selects `[providers.default]` or the profile named by `using`. A mission with
reachable LLM steps selects `provider = "cli"` and `cli = "claude"` or `cli = "codex"`, with
its model. The selected signed-in CLI receives the rendered prompt through the existing
subscription adapter and owns the provider account and model limits. A missing sign-in or an
invalid reply fails the step. The client checks subscription sign-in before opening a conversation. See [Default-Path Acceptance](default-path-acceptance.md) for the
supported configuration.

Claude Code and Codex profiles can set `effort` to a quoted string. Forge forwards the value
to the signed-in CLI, which owns accepted levels and defaults. The launcher omits the effort
argument when the profile leaves it unset. The history definition identifies the
provider and model.

The model is passed as an `IChatClient` to Core's `DirectExpertRunner`. A future cloud model
provider can supply another `IChatClient` to the same pipeline and reporting path. This phase
implements the subscription CLI provider.

## 5. Hands

When the project declares folders and the mission can reach an LLM agent, Forge Client
pins `ProjectWorkspace`. Other local launches retain `NoHands`. Only agents receive
read-only access. The client checks each read against the selected project. Codex and
Claude use the same dispatcher without an MCP server. See [local run history](local-run-history.md)
for what reaches the provider and the Host.

Mission `exec` steps still run with the initiating user's authority within the
mission's trust model. The viewer still renders Hands requests and results in existing
hosted history. See the [historical Hands design](https://github.com/katasec/mission-control-language/blob/0268886ca0e128ed6541d7a160d32b513863f30f/docs/design/how-conversations-work.md#5-hands)
for the old hosted handoff.

## 6. Failure and recovery

| Failure | Outcome |
|---|---|
| Lost reply after an admitted start | An exact retry can recover the original start receipt. The client confirms the attempt is active before running. |
| Lost reply after a history write | An exact retry returns the original receipt. The client does not repeat the model call. |
| Changed duplicate, gap, or new fact after termination | The Host rejects the write. |
| Cancelled execution or expired lease | The Host commits `Interrupted` and retains previously confirmed events. |
| Disconnected or slow live reader | The reader reconnects from the last committed sequence and replays any gap. |
