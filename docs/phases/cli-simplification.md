# CLI simplification

**Decision review only.** The [current release](local-cli-execution.md) runs the interpreter on
Forge Runner. Move that work to the initiating client for Claude and Codex. Keep `forge run`,
`forge.toml`, subscription sign-in and live and replayable history. No product edits until the
operator resolves the following list and each affected row passes independent review.

## Decisions for the operator

All four recommendations are open. Examples belong to the numbered decision.

| ID | Question | Recommendation and consequence |
|---|---|---|
| 1 | What can a mission run on the laptop? | Start with supplied text and UTF-8 files, tool-free LLMs, judges, bounded rules and MCL control flow. Reject unsupported steps by name before launch. This covers the saved deslop C2 replay. The original repo-searching version needs Hands. A downloaded `exec-demo` could otherwise run `python3 ./analyse.py` directly as the user. Keep `exec`, HTTP, search, ONNX and binary inputs off this path. No project file changes. |
| 2 | What happens to existing profiles at cutover? | Move CLI profiles only. Preserve explicit hosted profiles and the existing hosted default for genuinely unconfigured missions. A CLI profile that fails to resolve must stop, including a mismatched `using` or no reachable model. No fallback. Require an updated CLI for subscription runs and retain old history. All 24 example missions with an adjacent provider TOML currently name OpenAI or Anthropic. |
| 3 | How should Forge accept, display and charge for local runs? | Keep sign-in. Send client-reported events through ForgeAPI to Conversations, with the same inputs, rendered prompts, step results, errors and final status visible in the existing viewer. No new history fee, credit check, Runner work or Forge debit on this path. The signed-in CLI account still bears provider usage. Bound calls and uploads to prevent runaway loops and storage growth. Keep one subscription call in flight per run as in C2, with no new configuration. |
| 4 | What if history recording fails or the laptop stops? | Require connectivity to start. Retry the same event after a lost acknowledgment. Preserve accepted history, stop before the next model call on persistent failure, and mark abandoned runs interrupted. No automatic model replay or offline queue. A completed but unacknowledged response might be missing from history. |

## Proposed flow

```mermaid
flowchart LR
    Run[forge run] --> Core[Local PipelineRunner]
    Core <--> CLI[Claude or Codex CLI]
    Core -->|Run events via client| API[ForgeAPI]
    API -->|Existing ingress bus| Host[Conversations]
    Host --> Viewer[Run viewer]
```

The [future hosted inference seam](../design/architecture.md#hosted-inference-for-locally-executed-missions)
remains `IChatClient`. No new provider registry, execution switch, project permission or cloud
inference implementation. Existing hosted missions are the separate case in decision 2.

## Rehearsal and review findings

These are proposed work areas. Split them into independently verifiable commits after decisions.
The [workflow](../design/supervisor-workflow.md#decision-review) requires another review before edits.

| Row | Existing owner and reuse | Change and proof needed |
|---|---|---|
| A | forge-mcl Core README §Owns, `DurableMissionPackageValidator`, `DurableMissionInputPolicy.ReachableSteps` | Validate the entire reachable graph including nested and conditional steps. Prove a missing alias never enables paid execution. Bound rule evaluation and total model calls across loops. |
| B | forge-conversations Contracts README §Owns, `ConversationIngressBodies` | Propose authenticated local start with conversation and command IDs and text or named strings, and append with conversation, run, command ID, expected sequence and a closed step or terminal payload. Reply with accepted IDs, sequence and status. Reuse source-generated JSON and existing body staging. Exclude workspace, binary, usage and worker commands. |
| C | Conversation Host README §Owns, `ConversationGrain` | Reuse pinned launch, member checks, receipts, ordering, storage and SSE. Skip the dispatch obligation created in `PlanRunStart`. Reject wrong mode, member, sequence and conflicting duplicates. Check identical receipts even after terminal state. Persist final answer and completion atomically. First terminal transition wins. Cancel locally and expire abandoned attempts across restarts after the 30-minute call deadline plus delivery grace. |
| D | forge-platform API README §Owns, `ConversationEndpoints.MapBodyCommand` | Authenticate using the existing platform key, stage bounded bodies and use ingress/reply. Limit aggregate intake per run and member including rejected writes. Prove no hosted credit bypass. |
| E | forge-client Application/Missions README §Owns, `MissionConversationService`, `ProjectConversation`, `SubscriptionCli`. forge-mcl CLI owns `RunInputs` | Classify local files before create or upload. Preserve local-only skill binding. Only the original launch may invoke the CLI. Compose Core's `PipelineRunner` and `DirectExpertRunner` with the chosen alias and initial chat history. Preserve judge schema, ordinary JSON text and named outputs. Serialize CLI calls and event writes across parallel branches, correlate by step key and attempt, cancel pending calls on failure. Keep subprocess limits and strict final-answer parsing. |
| F | Client, Host, Runner and Core own the old `ClientInference` path. forge-infra owns image rollout. | Remove the inference pause, claim and settlement path together. Preserve real Hands. Block stale starts, drain in-flight work and pending dispatches, verify mixed-version rejection before any settlement. Use published packages and GitOps. Roll back the matched versions together without rewriting history. |
| G | forge-rooms README and `RunTimelineState`, forge-mcl CLI and the [default path](../design/default-path-acceptance.md) | The existing inspector gets prompts from Hands arguments. Show the rendered prompt as a step detail, keep the original step label and root reply, and identify client-reported results. Follow the [UI design system](../design/ui-design-system.md). Verify live and reloaded views, failures, cancellation, lost acknowledgments and zero local dispatch and settlement. |

**Security and ownership.** Decisions 2 and 3 change the [command-bus execution rule](../design/command-bus-architecture.md)
and service contract. Lock those Type 1 changes and update the subscription acceptance criteria
before implementation. The edge derives member identity. Only Conversations writes its private
Table and Blob stores. Reuse existing queue identities and permissions. Billing owns the ledger.
Client facts cannot authorize tools, hosted dispatch or usage. Never upload account secrets or
raw process logs. Test cross-member denials, rejected bodies, expiry and cancellation races.

**Engineering checks.** Apply `csharp-expert`, `microsoft-docs`, `code-testing` and the
[skill table](../design/supervisor-skill-selection.md). Use `dotnet-webapi` for B–D,
`dotnet-aot-compat` for B/E/G and `security-and-hardening` across execution and network boundaries.
Recheck target ownership, removal of duplicate paths and regression coverage in each row.
References for [IChatClient](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.ai.ichatclient)
and [source generation](https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/source-generation).

**Done when** the installed Native AOT CLI on merged main runs both saved C2 profiles from the
existing dotnet-deslop project through the default API, each step runs once, the live viewer and
replay agree with the terminal, the ledger and dispatch logs agree with decision 3, and the
hosted control follows decision 2. Also verify signed-out, cancellation and interrupted runs.
No live run was performed during planning.

**History mapping.** The Host records the supplied input and running status at admission.
Keep `ParticipantStarted` with its mission and expert label. Associate the rendered prompt with
that step and attempt as a bounded body, displayed in step details. Record a step response as
`ParticipantMessage` with an attempt, the final answer without an attempt, and failures as
`Error` with terminal status. Retain the existing SSE reader and reconnect cursor. A lost
acknowledgment retries only the identical append. Token deltas remain transient. The laptop
never supplies a trusted role, sequence, price or dispatch instruction.

## Evidence before implementation

- The two saved C2 trials under `2026-12-22-195500-968-forge-cli` match byte for byte on mission,
  four experts, skills and 470,039-byte evidence. [Previous results](deslop-economics.md#forge-subscription-replay)
  are the comparison baseline. The checkout contains 23 OpenAI examples and one Anthropic example beside `mission.mcl`.
- Earlier baseline only. Four warning-free builds, 751 MCL and 182 Client tests locally.
  Docker Desktop exited before the service suites. Matching trees passed
  [Host CI, 386 tests](https://github.com/katasec/forge-conversations/actions/runs/51076205627)
  and [Platform CI, 156 tests](https://github.com/katasec/forge-platform/actions/runs/50753306397).
  Repeat preflight for the final scope. Product acceptance is pending.

### Trial record

The [model table](../design/supervisor-model-selection.md) supplied the requested settings.
Exact effective settings, assignment durations and token counts were unavailable. No implementation
or correction rounds took place. These verdicts cover the preliminary rehearsal.

| Assignment | Requested | Findings |
|---|---|---|
| Discovery, runtime | Sol medium | C# expert, Microsoft docs, AOT and test gap analysis identified parallel execution and JSON parity risks. |
| Discovery, history | Sol medium | C# expert, Microsoft docs, web API, AOT and code testing identified dispatch and terminal receipt ordering. |
| Ownership | Astra medium | E failed on binary upload ownership. A–D passed for placement, F–G conditional on rollout and scope. |
| Security | Astra high | D passed for ingress. A–C and E–G need the limits, authorization, expiry, cutover and negative tests above. |
| Simplicity and style | Sol high | D passed for reuse. A–C and E–G need parity, prompt mapping, serialized writes, distinct failure handling and release proof. |
