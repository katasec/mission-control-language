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

The starting Azure revisions reported ready through `az containerapp show`: ForgeAPI 0.12.0
(`0000022`), Conversation Host 0.18.0 (`0000028`), ForgeUI 0.14.0 (`0000036`), and Runner
0.31.0 (`0000063`).

Preflight on clean source matching remote main passed with zero build warnings and
`Category!=Integration`: Conversations `fc09812` 386, Platform `21b4e35` 156,
Client `bcbc865` 182, MCL `7cdfcd4` 751, and ForgeUI `11ed23a` 45.

| Order | Implementation slice |
|---|---|
| 1 | Contracts wire shapes, stable fact IDs and inert history fields verified in forge-conversations `fa079a8`: zero warnings, 420 tests, independent ownership, simplicity and style PASS. Implementer Sol high. Keep ingress registration with its Host handlers. |
| 2 | Atomic fact receipts verified in forge-conversations `918bc3c`: zero warnings, 423 tests, independent ownership, simplicity and style PASS. Implementer Sol high. |
| 3a | Local admission and lease verified in forge-conversations `6858604`: zero warnings, 432 tests, independent ownership, simplicity and style PASS. Implementer Sol high. |
| 3b | Local fact staging, commit, replay, and cleanup verified in forge-conversations `e46edbd`: zero warnings, 437 tests using Azurite, independent ownership, simplicity and style PASS. The proof includes hydrated model history, receipt replay after completion, and cleanup without deleting adopted artifacts. |
| 3c | Guarded ingress and raw chunk transport verified with zero warnings, 447 Azurite-backed tests, independent ownership and simplicity/style PASS. [Conversations PR #42](https://github.com/katasec/forge-conversations/pull/42) merged as `f765f3d`. [Contracts 0.20.0 published](https://github.com/katasec/forge-conversations/actions/runs/51362498300). Host 0.19.0 is in ACR at manifest digest `sha256:8a3cd5d65793cfdba0ed0fc453e0320bd06d96336e7c5c5713dfff316b7b51c9`. Deployment is pending. |
| 4 | [ForgeAPI PR #30](https://github.com/katasec/forge-platform/pull/30) merged as `56f3bfb` after a zero-warning build, 197 tests and independent ownership and simplicity/style PASS. Only local start adds a credit check. The output header preserves canonical filenames with UTF-8 segment encoding. [Image 0.13.0 published](https://github.com/katasec/forge-platform/actions/runs/51365895013) and verified in ACR. |
| 5 | [Core PR #143](https://github.com/katasec/forge-mcl/pull/143) merged as `5bd632a` after a zero-warning build, 765 tests, independent ownership and simplicity/style PASS, and four native CI builds. Implementer Astra high. [Core 0.7.0 published](https://github.com/katasec/forge-mcl/actions/runs/51366872326). [Client PR #39](https://github.com/katasec/forge-client/pull/39) merged as `930e3d4` after a zero-warning build, 195 tests, independent ownership and simplicity/style PASS, and CI. [Client 0.28.0 published](https://github.com/katasec/forge-client/actions/runs/51371271441). CLI composition is underway. |
| 5b | [ForgeUI PR #13](https://github.com/katasec/forge-rooms/pull/13) merged as `5ddbb20` after an audited zero-warning build, 51 tests and independent ownership and simplicity/style PASS. Uses the [UI design system](../design/ui-design-system.md) and existing run inspector. YamlDotNet moved to the [patched 18.1.2](https://github.com/advisories/GHSA-r5w3-c3gf-w53h) to pass restore auditing. [Image 0.15.0 published](https://github.com/katasec/forge-rooms/actions/runs/51367405417). |
| 5c | [CLI PR #144](https://github.com/katasec/forge-mcl/pull/144) uses Client 0.28.0 through the normal `forge run` command and prints recorded model text in the existing verbose transcript. Commit `1cf3996` passed a zero-warning build, 761 tests and independent ownership and simplicity/style review. Native CI is pending. |
| 6 | [Proof rollout PR #94](https://github.com/katasec/forge-infra/pull/94) merged at `43b8346` after a plan with three image-only changes. [Terraform apply](https://github.com/katasec/forge-infra/actions/runs/51368481307) passed. Azure reported ForgeAPI 0.13.0 (`0000023`), Host 0.19.0 (`0000029`), and ForgeUI 0.15.0 (`0000037`) ready. Default ForgeAPI returned 200 for health, 401 for unauthenticated local start and 404 for the internal chunk command path. Runner 0.31.0 (`0000063`) was ready. |
| 7 | The [original hosted demo](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/3910fa01-a807-59b6-a0fb-c5bbb45b845b) replayed on the new signed-in ForgeUI with its input, rendered model messages, raw reply, expert response, final answer and Completed status. New installed CLI proof and broader parity remain ahead of Runner retirement. |

**Done when** the installed Native AOT `forge`, normal project file, signed-in subscription CLI,
and default ForgeAPI run a mission locally and the full trail is visible live and on replay. Use both
supported CLIs and cover failures, cancellation, named and binary inputs, and artifact reuse.
Confirm that a local run triggers zero Runner dispatch or settlement, then repeat the normal run
after Runner retirement.
