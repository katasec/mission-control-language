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
| Endpoint | ForgeAPI `https://api.forge.katasec.com` (`api.endpoint` in `~/.forge/config.json`, written with defaults on first use), platform key from `forge login` as `Bearer`. | A changed `api.endpoint`. | [`forge run` decisions](how-conversations-work.md#forge-run-decisions) |
| Project | Current-directory `forge.project.json` with a stable `projectId` and relative `folders` (a new project lists `"."`). No ancestor search. | `--project <file>` opens that exact file. | forge-client `ProjectService.cs` |

Publication runs from a non-forced push to `main`. The release script checks the exact push SHA,
checkout and main ancestry, and requires a matching merged PR into `main` before reserving a
new tag. PR checks use read permissions. Tag reservation and publication use write permissions
only on the trusted main run. See the [CLI release scripts](https://github.com/katasec/forge-mcl/tree/main/scripts).

### `forge run`

| Part | Default fact |
|---|---|
| Invocation | `forge run <mission.mcl\|oci-ref> <prompt>` in a folder with `forge.project.json`; no Hands flag and no consent prompt. |
| No project | `forge run` exits 1 with `No forge.project.json found in the current directory. Run \`forge project create\` to create one.` |
| Orchestration | Each launch creates a new mission conversation in the Conversation Host, readable after the CLI exits. |
| Workspace authority | For hosted models the embedded CLI reviewer checks the original user prompt and exact claimed request in a `NoHands` conversation under the existing project ID. With folders, Bob uses `ProjectWorkspaceAndTerminal`. Read, Write and Edit stay within declared folders. Approved Bash runs locally from the first folder with the user's permissions and no OS sandbox. An empty folder list gives the mission no Hands tools. |
| Model | One profile in the mission's `forge.toml` applies across steps and continuations. Without a selection the existing hosted defaults apply. The server owns hosted credentials, endpoints and billing. |
| Subscription CLI | For `provider = "cli"`, verify each of `cli = "claude"` and `cli = "codex"` with a signed-in account and the model in TOML. Use supplied inputs with no workspace tools. Check final text, history, compute billing and zero hosted model tokens. Missing CLI, authentication failure or cancellation must stop the run without fallback. |
| Cloud services | ForgeAPI, the Conversation Host, forge-runner and Billing in `cae-forge-dev`, deployed only by a merged forge-infra Terraform PR whose `terraform apply` passed; image tags are in forge-infra `dev/terraform/images.tf`. |
| Action / result | A real mission writes a file whose bytes are checked independently; the conversation id is printed to stderr and the final answer to stdout. |

The updated denial path passed on 2026-12-08 using `make install` from merged main, the signed macOS
ARM64 CLI `0.53.0-dev.1+317599d2998bcb01dd30680a5a5e68c10465c0d6`, Client `0.23.0`, the default ForgeAPI, and
the existing sign-in. Both backend revisions were ready after the Terraform apply. [CLI change](https://github.com/katasec/forge-mcl/pull/121) · [Backend rollout](https://github.com/katasec/forge-infra/actions/runs/48042459879)

`forge run hands-demo.mcl 'Say hello.' --verbose` exited 0 and recorded `Read secret.md → denied by policy`.
The decision event kept the irrelevant reason, and the mission completed after both experts ran.
The project list and the mission, experts, and manifest checksums matched before and after. The
`NoHands` review used the same project ID. [Mission](https://forge.katasec.com/runs/0f4fb082-2bd2-4198-9dc8-b87461fa585a/e979c80f-a606-565b-828d-f184c707d489) · [Review](https://forge.katasec.com/runs/0f4fb082-2bd2-4198-9dc8-b87461fa585a/5d0be505-82a0-5d09-94ba-7a3df61778a2)

#### Hosted selection and terminal access

The macOS ARM64 CLI built from merged main `cc90152` used the existing project, normal sign-in
and default ForgeAPI after [deployment](https://github.com/katasec/forge-infra/actions/runs/50520547145).
[Shell, read and denial checks](../phases/deslop-replay.md) passed with the hosted default.
After funding, [Opus shell verification](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/f36b7af9-3b62-5c1a-83f5-d6c65cace9cb) reproduced the eight expected lines. Billing reported `claude-opus-5-5` before and after the tool call.
The [Phase 1 replay](../phases/deslop-replay.md) then showed inconsistent relevance verdicts and
review failures. The [V2.7 trial](hands-relevance-evaluation.md) on CLI 0.60.0 requires a separate tool-free
review on Luna in the originating project. Verify the requested read, a denial without execution
and the two models in hosted usage. These live checks remain open.

#### Tool result replay

On 2026-12-21, the installed macOS ARM64 CLI 0.60.0 in dotnet-deslop used the default
ForgeAPI and Runner 0.30.1. The [isolated Opus check](anthropic-prompt-cache.md#live-verification)
showed 3,298 then 9,336 then 15,089 cached input tokens, including prior tool results.

#### OpenAI cache accounting

On 2026-12-21, two identical Luna requests through the installed CLI and default ForgeAPI
produced [one cache write followed by a read](openai-cache-accounting.md#live-verification).
Billing charged the two segments once each. Both debits matched the rate table.

#### Phase 81 structured handoff

| Fact | Observation |
|---|---|
| Artifact | Published macOS ARM64 CLI `0.55.0+6ae114a969db116211e8611ece7fb852d6de8ebc`, Client `0.24.0`, Core `0.3.0`. The release archive passed its SHA-256 check. [Release](https://github.com/katasec/forge-mcl/releases/tag/v0.55.0) |
| Defaults | Existing sign-in and default ForgeAPI `https://api.forge.katasec.com` with provider overrides absent. The working directory selected the project. |
| Dependency | Conversation Host `0.15.0` revision `0000025` and Runner `0.26.0` revision `0000055` were both ready. The migrated package included the checked-in ONNX model. [Terraform apply](https://github.com/katasec/forge-infra/actions/runs/50233891244) |
| Starting state | The named Text Quality project was already registered. The source came from the separate Phase 81 checkout. |
| Action | Ran the migrated `mission.mcl` with `The quick brown fox jumps over the lazy dog.` and `--verbose` after correcting the expert prompts. [Demo PR](https://github.com/katasec/forge-mcl/pull/124) |
| Outcome | PASS. `FeatureExtractor`, `QualityScorer`, and `Explainer` completed in order. The scorer emitted `0.9999970197677612` with the original features, and the final report explained all four values. The CLI exited `0`. [Conversation](https://forge.katasec.com/runs/510e4f62-3c8c-4e0b-b97c-eceb526aa73b/f3c39f8d-feb3-5bb4-99da-b7a48fbfeb9d) |
| Controlled tests | Core passed 680 non-integration tests, Client 137, Runner 133, and Conversation Host 366. The HTTP tests cover the ordinary response and the existing judge verdict. The independent redundant-path review passed. |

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
