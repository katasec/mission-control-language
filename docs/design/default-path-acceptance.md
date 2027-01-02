# Default-Path Acceptance

> **Status: mandatory start-of-task reading; governing design, handoff, and completion gate.** It
> applies to every task that changes user-visible, runtime, integration, or deployment behaviour.
> Documentation-only work records N/A explicitly.

## The rule

The configuration a person receives by launching the published product normally is a product fact.
It is the acceptance path. A passing unit test, a stubbed service, an alternate URL, an injected
environment value, or a manually swapped dependency may prove a narrower layer; none proves that
the normal product works.

Every applicable plan records the default facts before implementation. Every completion record
then names the same facts, the actual action performed, and its observed outcome. If the default
path fails, the task fails: repair the default route or its real dependency before marking the work
complete. Do not replace it with a custom configuration and describe that result as parity.

## Evidence layers

| Layer | Purpose | Can close the task? |
|---|---|---|
| Unit / contract | Proves deterministic rules and public message shapes. | No, unless the task itself has no runtime or user path. |
| Controlled component | Isolates one client/service boundary with a fake or test double. | No. State the replacement explicitly. |
| Browser / visual | The supervisor personally exercises the changed UI at the normal live URL after deployment and checks it against the agreed design. | Required for web UI changes, alongside the other applicable checks. |
| Default path | Runs the published artifact with normal configuration and normal dependencies through the task's real action. | Yes, together with the task's other required checks. |

This is additive to—not a replacement for—automated, contract, security, visual, or deployment
verification.

## Current default facts

### The `forge` CLI

| Part | Default | Override (not default-path evidence) | Source |
|---|---|---|---|
| Artifact | `forge` from `make install` on forge-mcl `main`, or the complete platform ZIP from forge-mcl's published GitHub Release built at merged main. Make invokes shared PowerShell scripts locally and in CI. Extract all native sidecars. macOS keeps the existing Homebrew OpenSSL/Brotli prerequisites. | A `dotnet run` or a branch build proves a lower layer only. | forge-mcl `Makefile` / [CLI release README](https://github.com/katasec/forge-mcl#cli-releases) |
| Build identity | Default local install derives `X.Y.Z-dev.N+<full-sha>` from the nearest CLI tag and commit distance, including `dev.0` on an exact tag. A release prints `X.Y.Z+<full-sha>` at its exact immutable tag. Merged PRs release automatically: minor by default, `release:patch` for a bug fix; major requires a separate explicit operator request/approval. | `RELEASE_TAG`, `RID`, `CLI_OUTPUT`; these must be absent for normal laptop acceptance. A dirty local tree adds `.dirty`. | Phase 75, forge-mcl [version/build/release scripts](https://github.com/katasec/forge-mcl/tree/main/scripts) |
| Endpoint | ForgeAPI `https://api.forge.katasec.com` (`api.endpoint` in `~/.forge/config.json`, written with defaults on first use), platform key from `forge login` as `Bearer`. | A changed `api.endpoint`. | [Local run history contract](local-run-history.md) |
| Project | Current-directory `forge.project.json` with a stable `projectId` and relative `folders` (a new project lists `"."`). No ancestor search. | `--project <file>` opens that exact file. | forge-client `ProjectService.cs` |

Publication runs from a non-forced push to `main`. The release script checks the exact push SHA,
checkout and main ancestry, and requires a matching merged PR into `main` before reserving a
new tag. PR checks use read permissions. Tag reservation and publication use write permissions
only on the trusted main run. See the [CLI release scripts](https://github.com/katasec/forge-mcl/tree/main/scripts).

### `forge run`

| Part | Default fact |
|---|---|
| Invocation | `forge run <mission.mcl\|oci-ref> <prompt>` in a folder with `forge.project.json`. |
| No project | `forge run` exits 1 with `No forge.project.json found in the current directory. Run \`forge project create\` to create one.` |
| Execution | Forge Client runs Core’s existing `PipelineRunner` locally. Each launch opens one conversation under the selected project. The Conversation Host admits the turn and keeps the complete run history for live viewing and replay. |
| Workspace authority | With a reachable LLM agent and declared project folders, the CLI pins `ProjectWorkspace`. Only agents can read files or list directories through Hands. Otherwise the CLI pins `NoHands`. Local `exec` experts run with the initiating user’s authority using staged package assets, named inputs and previously accepted outputs. |
| Model | Each reachable LLM step selects a subscription profile in `forge.toml` by its `using` name, or selects `default` when `using` is omitted. Every reachable profile uses `provider = "cli"` and a signed-in `cli = "claude"` or `cli = "codex"`. Forge checks the required CLI installations and sign-ins before starting the run. Missions without reachable LLM steps require no model selection. |
| Cloud services | ForgeAPI authenticates and applies the existing start credit check. Conversation Host owns history and ForgeUI displays it. Terraform rolls out their image tags. A local run sends zero Runner dispatch or compute settlement. |
| Action / result | The CLI prints the final answer to stdout and the conversation ID to stderr. Compare inputs, rendered model messages, raw replies, expert results, artifacts and terminal status in the signed-in viewer. Verify file bytes and later-step reuse for an artifact mission. |

#### Local run verification

| Check | Observation |
|---|---|
| Scoped local Hands | [Forge 0.77.0](https://github.com/katasec/forge-mcl/releases/tag/v0.77.0) on macOS ARM64 with Core 0.11.0, Hands 0.7.0, Client 0.32.0 and [Host 0.22.0](https://github.com/katasec/forge-infra/actions/runs/53267136014) revision 0000033. Using the default ForgeAPI and existing dotnet-deslop project, [Codex](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/abb8e691-d429-547d-a2f5-1cab8cc9e52b) and [Claude](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/f96cc9eb-b902-5374-83d9-10c980fb7dc6) each returned line 89 of `Record.cs` exactly, including indentation. Both logged `Hands Read OK` then `Hands Read DENIED` for the undeclared sibling and exited 0. |
| Before Runner retirement | The native macOS ARM64 CLI ran `VanillaChat → Responder` with the existing project, default ForgeAPI, and signed-in Codex. ForgeUI showed Running and replayed all eight events, including the rendered messages, raw reply, expert result, final answer and Completed. Monitor found zero Runner or Billing log records correlated with the attempt while Runner was deployed. [One-expert demo](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/a99e0ad6-7849-5ddd-9408-bb56e7f80673) |
| Subscription and workspace parity | [Claude](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/6364cc8a-3c13-5a6a-85db-5bac83b31333) replayed its full trail. A [binary run](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/c10e79e4-fb74-593b-b2ab-836b4aff5987) verified three exact bytes through named input, stored artifact and later-step reuse. The [rule failure](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/160b8770-cf30-5980-924a-32061808689c), [Ctrl+C](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/2007c065-e105-57a1-aa1e-b2c9765a38cf), and [lease expiry](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/b1659800-5280-5f2e-9964-e573953cbd08) kept their outcomes. |
| Cutover | Hosted admission returned 404. The final drain read found 1,081 terminal hosted conversations with turns, zero active or owed dispatch, and no queued settlements. The [Runner retirement apply](https://github.com/katasec/forge-infra/actions/runs/51385832725) passed. Runner and its three private queues were absent. Host `0000031` and Billing `0000009` were ready without retired settings. |
| After Runner retirement | The installed CLI exited 0 on [the same demo](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/5c2ddd6a-1387-5abd-948c-8a67bedfa7d5). The live view and reload retained all eight events. The [original hosted run](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/3910fa01-a807-59b6-a0fb-c5bbb45b845b) retained all nine events and hydrated the model request and response. |
| Final installed artifact | `make install` on merged `c3212ce` installed native macOS ARM64 `0.69.0-dev.3+c3212ce65646795f43d32d8abd100de1324d2d51` with Client 0.29.0 and Core 0.8.0. The CLI exited 0 with the normal project and endpoint. The [final demo](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/d9b844b9-b64a-5770-a883-5460d30e7135) retained all eight events after reload, with rendered messages and raw model and expert replies. Linux x64, Linux ARM64 and Windows ARM64 CI passed. The macOS ARM64 packaging and smoke test passed locally while the GitHub job was queued. [CLI PR](https://github.com/katasec/forge-mcl/pull/145) · [Client package](https://github.com/katasec/forge-client/actions/runs/51387169512) · [Core package](https://github.com/katasec/forge-mcl/actions/runs/51388921592) |
| Subscription effort | The checksum-verified macOS ARM64 bundle from [v0.71.0](https://github.com/katasec/forge-mcl/releases/tag/v0.71.0) installed `0.71.0+e8ae741dad6a04ba83b8c750bd07bd7c975d0bb5`. Both `effort = "low"` runs exited 0 through the existing Forge CLI LLM Sample project and default ForgeAPI. [Codex](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/438ebba4-5db7-595c-be7b-5aa69a2a0d9e) · [Claude Code](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/d516880c-ffdd-53e8-a900-71ed9b03da97) · [Release workflow](https://github.com/katasec/forge-mcl/actions/runs/51906396348) |
| Multiple subscription profiles | The checksum-verified macOS ARM64 bundle from [v0.72.0](https://github.com/katasec/forge-mcl/releases/tag/v0.72.0) installed `0.72.0+2ee1bf307013fc607258322d4d3a0ce31bb77cf2`. From the existing Forge CLI LLM Sample project, `forge run` used the default ForgeAPI and exited 0 with one conversation and `FORGE_MIXED_REVIEW_2467`. The two inference processes used Codex `gpt-6.3-astra` and Claude Code `claude-opus-5-5` in order, each with `effort = "low"`. The signed-in viewer showed the two authored steps, both request and result pairs, and `Completed` in its 12-event replay after reload. The earlier format-1 run also replayed. [Mixed run](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/9c375558-e77e-5b9d-9ebb-da64f591d44b) · [Format 1 run](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/438ebba4-5db7-595c-be7b-5aa69a2a0d9e) · [Release workflow](https://github.com/katasec/forge-mcl/actions/runs/51964654454/attempts/3) |
| Codex resource discovery | The dotnet-deslop agent verified both discovery calls on the candidate in [run 7](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/023813e1-75d1-51f3-9baa-1b618ed4fdb9). All three reviewer replies reached consolidation unchanged and the backlog covered all four manual actions. With the checksum-verified macOS ARM64 [CLI v0.72.1](https://github.com/katasec/forge-mcl/releases/tag/v0.72.1) and Client 0.31.1 installed, [signed-in `forge run`](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/9dbcd03f-de02-506e-9013-d45fbe51ab01) used the existing Forge CLI LLM Sample project and default ForgeAPI, exited 0 and returned `FORGE_DISCOVERY_OK_6482`. [Regression and review evidence](https://github.com/katasec/mission-control-language/blob/526b2ea071a84dbb88c0911adf1d4f4588b08c6c/docs/phases/codex-discovery-reply.md) |

The [cutover record](https://github.com/katasec/mission-control-language/blob/35547fb349ae203e9933fc88e0963ac67301355c/docs/phases/local-pipeline-execution.md) has the implementation and rollout evidence.

On 2026-12-26, GitHub's `latest` release alias resolved to `v0.12.0`. The release workflow requires
the new tag to descend from the current alias before promoting it. The installation verified
the explicitly published `v0.71.0` tag and its merged source commit.

### `forge project create [folder]`

| Part | Default fact |
|---|---|
| Folder | Current directory when omitted; an explicit folder must already exist. |
| Result | Writes one `forge.project.json` with a stable GUID and `folders: ["."]`; nothing hosted is created. |

## Changing a default

Before a task changes a supported path—or introduces a new one—the active spoke must add or revise
its default facts: artifact, configuration that must be absent/present, dependency route and
provenance, safe starting state, action, and expected observable result. A missing row is a
build-readiness failure. Do not infer a default from a developer shell or an agent's temporary
environment.

If a default changes intentionally, the task owns migration and acceptance for the new default; it
does not keep accepting the old one accidentally.

## Exceptions

An exceptional test configuration may be used only to investigate a component or unblock a
non-acceptance check. The active spoke must state its exact scope, why the normal path cannot be
used at that point, its reversal path, and removal condition. It is a Type-2 operational exception
and cannot supply the task's default-path PASS. A normal-path failure remains open until a later
default-path observation passes.

## Required completion record

Use this compact record in the task completion evidence:

| Fact | Observation |
|---|---|
| Artifact | Exact published artifact/build exercised. |
| Defaults | Relevant overrides confirmed absent and normal configuration named. |
| Dependency | Normal route plus deployed/local dependency provenance. |
| Starting state | Dedicated safe Project/account/data state. |
| Action | The actual user action exercised end to end. |
| Outcome | Named durable, process, or user-visible result; PASS or FAIL. |
| Live browser confirmation | For a web UI change, record the live URL, the path taken including normal sign-in when required, and what the supervisor saw. Keep the task open until this passes. |
| Controlled tests | Any stub/override used elsewhere, labelled non-acceptance. |
