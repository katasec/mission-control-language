# Local pipeline execution

**Status: implementing the one-expert proof.** The [local run history contract](local-run-history-contract.md) passed
independent source review. This phase replaces
`cli-simplification.md`.

## Agreed scope

- Run `forge run` missions locally through Core's existing `PipelineRunner` and expert runners.
  Preserve subscription run behavior and MCL capabilities, including named and binary inputs,
  package assets, and produced artifacts. Subscription runs already use `NoHands`.
- Use one run flow for subscription CLI and future cloud inference. Both use the same local
  `PipelineRunner`, expert runners, and conversation recording. The selected provider supplies the
  `IChatClient` consumed by `DirectExpertRunner`. The first release reuses the signed-in Claude and
  Codex CLI invocation. A future cloud provider plugs into that same seam. MCP is out of scope.
- Keep the complete durable conversation trail in Forge Conversations and available in the current
  live viewer and replay. No old-client compatibility is required. Existing hosted records can
  remain if their readers still work. Deleting those records is optional.
- Retire Forge Runner, its dispatch and progress handoff, and its compute settlement. The cutover
  does not introduce a replacement settlement path.

## Work and evidence

| Work | Existing behavior and required change |
|---|---|
| Run the pipeline in the client | `ForgeDurableRun` prepares the run and delegates to forge-client. `GenericDurableMissionExecutor` currently calls `PipelineRunner` in Runner. Move that invocation into the existing Client run flow. Core still owns expert dispatch. Reuse the workspace staging and output collection that live in Runner's `RunWorkspace` and `MissionCommandProcessor.PublishTraceAsync`. Local `exec` inherits the initiating user's authority under the existing trusted-code rule. |
| Connect the existing CLI invocation | `SubscriptionCli` already owns sign-in, subprocess limits, and response handling. Adapt it to the `IChatClient` that `DirectExpertRunner` consumes. Preserve the current rendered judge instructions and ordinary JSON as text. The existing `ClientInference` branch preserves ordinary replies as text, while `DirectExpertRunner` can parse them as step envelopes. For missions that need a model, a reachable subscription CLI profile is the first release's model source. Hosted profiles and the current implicit hosted default depend on Runner. Surface a clear configuration error when the local path lacks a usable model. |
| Admit and record local runs | The Host's `PlanRunStart` records the start and creates `DispatchOwed` together. Local admission must record the run without dispatch. Reuse ForgeAPI authentication, the existing ingress bus, and Host validation, body storage, ordering, and replay. Define how Client reports step results and terminal outcomes and uploads produced files. Today's public upload handles inputs. Core step traces lack the rendered prompt and raw reply, which the viewer currently gets from `ClientInference` request and result events. Preserve that content and correlation through the new recording path. |
| Cut over and retire Runner | Verify the local run and its history, then drain accepted hosted work and settlement messages before removing the old path. Remove `ClientInference` and the Runner-specific command, progress, and settlement wiring. Host startup requires Runner queue settings and `RunnerPrincipalId`. Billing startup requires settlement queue settings. Remove those dependencies before removing their Terraform resources and grants. Keep platform authentication and the ledger. Update the execution rule in the command bus design when the owning design is locked. |

## History and admission

ForgeAPI authenticates the caller and the Conversation Host owns admission, sequence, status, and
storage. Preserve the inputs, expert steps, model prompts and replies, artifacts, errors,
cancellation and final outcome the subscription path records today. Preserve committed history
through retries and interruption. Retrying a history write must not rerun inference. A run with
missing required history must not be reported as complete. The protocol can choose how to deliver
and confirm writes within these constraints.

ForgeAPI's `CreditGatedCommands` currently checks credit on `SubmitMissionTurn` independently of
Runner's compute settlement. Keep the existing admission check for this phase. Dropping the check
would change who can start a run and is a separate policy change.

## Implementation gate

Use the [local run history contract](local-run-history-contract.md) for admission, progress,
produced artifacts, completion, and recovery. It reuses authenticated ingress and Host events.
The CLI adapter and workspace reuse are engineering work within the agreed scope.

The [supervisor workflow](../design/supervisor-workflow.md#decision-review) requires independent
review before product edits. There is no outstanding operator decision under the scope above.

### First live proof

Use the existing Forge CLI LLM Sample project at `~/forge-projects/forge-cli-llm-sample`.
Run `VanillaChat → Responder` through the installed CLI and default ForgeAPI. Compare the live
and reloaded trail with the [existing sample run](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/3910fa01-a807-59b6-a0fb-c5bbb45b845b).
Check the input, rendered model messages, raw reply, expert response and final status. Check the
new run ID for zero Runner dispatch and settlement while Runner is still deployed.

The existing run used “In one short sentence, say hello and name the provider you are using.”
Its replay exposes the system and user messages, the raw model reply, the expert response and
the final answer with `Completed`. Compare the retained content. The old queue and Hands entries
describe the inference handoff being removed.

Preflight on clean source matching remote main passed with zero build warnings and
`Category!=Integration`: Conversations `fc09812` 386, Platform `21b4e35` 156,
Client `bcbc865` 182, MCL `7cdfcd4` 751, and ForgeUI `11ed23a` 45.

| Order | Implementation slice |
|---|---|
| 1 | Contracts wire shapes, stable fact IDs and inert history fields verified in forge-conversations `fa079a8`: zero warnings, 420 tests, independent ownership, simplicity and style PASS. Implementer Sol high. Keep ingress registration with its Host handlers. |
| 2 | Atomic fact receipts verified in forge-conversations `918bc3c`: zero warnings, 423 tests, independent ownership, simplicity and style PASS. Implementer Sol high. |
| 3 | Conversation Host admits and renews local runs without dispatch, then stages and commits local facts. Before registration, guard Runner progress and blob routes against local conversations at their storage boundary. Verify start retry, cancellation, artifact adoption, and expiry. |
| 4 | ForgeAPI exposes local history commands on the existing authenticated ingress. Preserve the credit check, named inputs and live event reads. Map a missing append fact discriminator to 400 at the local decode boundary, since the abstract JSON type throws before ingress. |
| 5 | MCL Core and forge-client wire the shared model call and local pipeline lifecycle. ForgeUI and the CLI project the correlated facts in their existing run displays. Use the [UI design system](../design/ui-design-system.md) for the viewer change. |
| 6 | Publish dependencies before consumers and deploy Host, API and viewer before the new CLI's live proof. Verify the demo and broader parity before Runner retirement. |

**Done when** the installed Native AOT `forge`, normal project file, signed-in subscription CLI,
and default ForgeAPI run a mission locally and the full trail is visible live and on replay. Use both
supported CLIs and cover failures, cancellation, named and binary inputs, and artifact reuse.
Confirm that a local run triggers zero Runner dispatch or settlement, then repeat the normal run
after Runner retirement.
