# Local pipeline execution

**Status: Runner is retired and the installed CLI passed its proof with Runner absent.**
The remaining work removes the unreachable hosted bridge from the Client and Core packages. The
[local run history contract](local-run-history-contract.md) passed independent source review. This phase replaces `cli-simplification.md`.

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

| Work | Status |
|---|---|
| Run the existing pipeline and subscription adapter in Forge Client | Verified with the installed default CLI using Codex and Claude. |
| Keep durable history and artifacts in Forge Conversations | Verified in live view and after reload, with binary artifact reuse, cancellation and expired lease coverage. |
| Close hosted admission and drain Runner | Verified in the active API revision, durable state and queue counters. |
| Retire Runner | Terraform removed Runner and its private queues. The installed one-expert proof passed with Runner absent. See the rollout and replay below. |
| Remove the old inference bridge | Finish verification and publication of the Client and Core source cleanup. |

## History and admission

ForgeAPI authenticates the caller and the Conversation Host owns admission, sequence, status, and
storage. Preserve the inputs, expert steps, model prompts and replies, artifacts, errors,
cancellation and final outcome the subscription path records today. Preserve committed history
through retries and interruption. Retrying a history write must not rerun inference. A run with
missing required history must not be reported as complete. The protocol can choose how to deliver
and confirm writes within these constraints.

ForgeAPI applies the same positive-credit check to `StartLocalMissionTurn` that it applied
to the old hosted start. The gate remains independent of compute settlement.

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

| Default-path fact | Observation |
|---|---|
| Artifact and configuration | `make install` on merged forge-mcl `3ab5408` installed the native arm64 binary `0.68.0-dev.2+3ab5408946fd423d82c85095c6d20e5d3b73edf0`, with Client 0.28.0 and Core 0.7.0. `RELEASE_TAG`, `RID` and `CLI_OUTPUT` were absent. The existing project, platform sign-in, Codex subscription and default ForgeAPI were used. |
| One-expert action and result | The installed `forge run mission.mcl "In one short sentence, say hello and name the provider you are using." --verbose` ran `VanillaChat → Responder` and exited 0. The signed-in project list showed Running. The selected step showed exact system and user messages and “Hello, I’m powered by OpenAI.” The reloaded eight-event trail included the expert response, same final answer and Completed. [Local demo](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/a99e0ad6-7849-5ddd-9408-bb56e7f80673) |
| Dispatch and settlement | Log Analytics returned zero Runner or Billing records matching attempt `4e96af05-22a1-5ee9-85c4-0615bc79f071` or start command `65a17496-63a0-43f5-8b83-bcb001bf5436`. There were 432 Billing log rows in the checked window. The three Runner queues had zero active, scheduled and dead-letter messages. Runner remained ready at revision `0000063`. |
| Subscription and output parity | The [Claude run](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/6364cc8a-3c13-5a6a-85db-5bac83b31333) exited 0 and replayed model request, model result, expert response and Completed. The [artifact run](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/c10e79e4-fb74-593b-b2ab-836b4aff5987) used a named binary input, accepted `✓%.txt` with the same three-byte digest, and passed a byte comparison in the next expert. |
| Failure and cancellation | The [rule failure](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/160b8770-cf30-5980-924a-32061808689c) exited 1 and replayed the expert and run errors. [Ctrl+C](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/2007c065-e105-57a1-aa1e-b2c9765a38cf) exited 130 and recorded Interrupted with “Cancelled by operator.” The [unrenewed lease check](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/b1659800-5280-5f2e-9964-e573953cbd08) was admitted at 16:03:47 UTC. With its test process suspended, the live viewer received Interrupted at 16:08:47 with “Local run lease expired.” The resumed test process exited 1. |

| Order | Implementation slice |
|---|---|
| 1 | Contracts wire shapes, stable fact IDs and inert history fields verified in forge-conversations `fa079a8`: zero warnings, 420 tests, independent ownership, simplicity and style PASS. Implementer Sol high. Keep ingress registration with its Host handlers. |
| 2 | Atomic fact receipts verified in forge-conversations `918bc3c`: zero warnings, 423 tests, independent ownership, simplicity and style PASS. Implementer Sol high. |
| 3a | Local admission and lease verified in forge-conversations `6858604`: zero warnings, 432 tests, independent ownership, simplicity and style PASS. Implementer Sol high. |
| 3b | Local fact staging, commit, replay, and cleanup verified in forge-conversations `e46edbd`: zero warnings, 437 tests using Azurite, independent ownership, simplicity and style PASS. The proof includes hydrated model history, receipt replay after completion, and cleanup without deleting adopted artifacts. |
| 3c | Guarded ingress and raw chunk transport verified with zero warnings, 447 Azurite-backed tests, independent ownership and simplicity/style PASS. [Conversations PR #42](https://github.com/katasec/forge-conversations/pull/42) merged as `f765f3d`. [Contracts 0.20.0 published](https://github.com/katasec/forge-conversations/actions/runs/51362498300). |
| 4 | [ForgeAPI PR #30](https://github.com/katasec/forge-platform/pull/30) merged as `56f3bfb` after a zero-warning build, 197 tests and independent ownership and simplicity/style PASS. Only local start adds a credit check. The output header preserves canonical filenames with UTF-8 segment encoding. [Image 0.13.0 published](https://github.com/katasec/forge-platform/actions/runs/51365895013) and verified in ACR. |
| 5 | [Core PR #143](https://github.com/katasec/forge-mcl/pull/143) merged as `5bd632a` after a zero-warning build, 765 tests, independent ownership and simplicity/style PASS, and four native CI builds. Implementer Astra high. [Core 0.7.0 published](https://github.com/katasec/forge-mcl/actions/runs/51366872326). [Client PR #39](https://github.com/katasec/forge-client/pull/39) merged as `930e3d4` after a zero-warning build, 195 tests, independent ownership and simplicity/style PASS, and CI. [Client 0.28.0 published](https://github.com/katasec/forge-client/actions/runs/51371271441). |
| 5b | [ForgeUI PR #13](https://github.com/katasec/forge-rooms/pull/13) merged as `5ddbb20` after an audited zero-warning build, 51 tests and independent ownership and simplicity/style PASS. Uses the [UI design system](../design/ui-design-system.md) and existing run inspector. YamlDotNet moved to the [patched 18.1.2](https://github.com/advisories/GHSA-r5w3-c3gf-w53h) to pass restore auditing. [Image 0.15.0 published](https://github.com/katasec/forge-rooms/actions/runs/51367405417). |
| 5c | [CLI PR #144](https://github.com/katasec/forge-mcl/pull/144) merged as `3ab5408` after a zero-warning build, 761 tests, independent ownership and simplicity/style PASS and [four native CI builds](https://github.com/katasec/forge-mcl/actions/runs/51373680842). |
| 6 | [Proof rollout PR #94](https://github.com/katasec/forge-infra/pull/94) merged at `43b8346` after a plan with three image-only changes. [Terraform apply](https://github.com/katasec/forge-infra/actions/runs/51368481307) passed. Azure reported ForgeAPI 0.13.0 (`0000023`), Host 0.19.0 (`0000029`), and ForgeUI 0.15.0 (`0000037`) ready. Default ForgeAPI returned 200 for health, 401 for unauthenticated local start and 404 for the internal chunk command path. Runner 0.31.0 (`0000063`) was ready. |
| 7 | The [original hosted demo](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/3910fa01-a807-59b6-a0fb-c5bbb45b845b) still replays in the new viewer. The first installed local demo and parity results passed. |
| 8 | [ForgeAPI PR #31](https://github.com/katasec/forge-platform/pull/31) closed public hosted admission as `0c71d0d` after 197 passing tests and independent review. [Cutoff rollout PR #95](https://github.com/katasec/forge-infra/pull/95) and [apply](https://github.com/katasec/forge-infra/actions/runs/51379297903) succeeded. Revision `0000024` (0.14.0) is the only active revision. Default health returned 200, hosted start 404 and unauthenticated local start 401. |
| 9 | Post-cutoff checkpoint scan at 16:19:58 UTC decoded 1,118 rows across all pages. All 1,081 hosted conversations with turns were terminal, with no active start, Hands claim in flight, owed dispatch or outbox reminder. Azure queue counters for ingress, command, progress and settlement were all zero, including scheduled, transfer and dead-letter. The last logged Runner command and Billing settlement were both at 07:29:37 UTC. Monitor found zero settlement send errors in the checked 24-hour window. |
| 10 | [Conversation Host PR #43](https://github.com/katasec/forge-conversations/pull/43) merged as `294e7e8` after 334 passing tests and [CI](https://github.com/katasec/forge-conversations/actions/runs/51382581878). The isolated Azurite startup probe returned HTTP 200 without Runner queue and principal settings. Host image 0.20.0 is in ACR at `sha256:02d16efb2f0f6d1be19230e57871c12d2bcd2567e1bb681ac5c50af0991e1535`. |
| 11 | [Platform PR #32](https://github.com/katasec/forge-platform/pull/32) merged as `e3e7e94` after 171 passing tests and both package checks. The Billing production entry point returned health 200 and the correct zero balance against isolated Postgres without Settlement settings. Retired API routes return 404, and historical Hands SSE relays unchanged. [API image build](https://github.com/katasec/forge-platform/actions/runs/51384558757) · [Billing image build](https://github.com/katasec/forge-platform/actions/runs/51384559910) |
| 12 | [Queue-independent images rollout PR #96](https://github.com/katasec/forge-infra/pull/96) merged as `5c2c166`. [Apply](https://github.com/katasec/forge-infra/actions/runs/51384953420) succeeded. API 0.15.0 (`0000025`), Host 0.20.0 (`0000030`), and Billing 0.6.0 (`0000008`) reported ready. The installed CLI exited 0 and the [repeat on those revisions](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/c30f9dc0-bc1d-511c-bb4a-1439c675a03d) showed all eight durable events in the signed-in viewer while Runner was still running. At 16:46:27 UTC another full checkpoint scan found zero active hosted turns or owed dispatch, and ingress plus the three private queues still had all counters at zero. |
| 13 | [Runner retirement PR #97](https://github.com/katasec/forge-infra/pull/97) merged as `9677d55` after a plan with two settings changes and 17 Runner-exclusive deletions. [Terraform apply](https://github.com/katasec/forge-infra/actions/runs/51385832725) passed. Azure listed neither the Runner app nor its managed identity, and the private queue namespaces had no queues. Edge `conversation-ingress` and `conversation-reply` remain. Host `0000031` and Billing `0000009` were ready without retired settings. ForgeAPI health returned 200. |
| 14 | The default installed CLI exited 0 in the [post-retirement one-expert demo](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/5c2ddd6a-1387-5abd-948c-8a67bedfa7d5). ForgeUI showed Running. After completion and reload the eight events retained the prompt, rendered system and user messages, raw model reply, expert result, final answer and Completed. The [original hosted demo](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/3910fa01-a807-59b6-a0fb-c5bbb45b845b) still showed all nine events, including the hydrated model messages and raw reply, expert result and terminal state. |

**Done when** the installed Native AOT `forge`, normal project file, signed-in subscription CLI,
and default ForgeAPI run a mission locally and the full trail is visible live and on replay. Use both
supported CLIs and cover failures, cancellation, named and binary inputs, and artifact reuse.
Confirm that a local run triggers zero Runner dispatch or settlement, then repeat the normal run
after Runner retirement.
