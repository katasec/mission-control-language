# Multiple subscription profiles

One `forge run` can use a different signed-in Claude Code or Codex profile for each LLM step. The existing `using` clause selects a name. Without `using`, the step selects `default`. Two profiles can use the same CLI with different models or effort values. Direct API providers are outside this design.

```mermaid
flowchart LR
    M[Mission steps and forge.toml] --> C[Core resolves reachable profile names]
    C --> L[Forge Client prepares one runner per name]
    L --> P[PipelineRunner selects by using or default]
    P --> S[Signed-in Claude Code or Codex]
    L --> E[ForgeAPI forwards the pinned launch]
    E --> H[Conversation Host validates and records]
    H --> V[ForgeUI displays the existing run layout]
```

## Contract

The logical map binds each reachable profile name to its requested provider and model. Format 2 carries the map as `providerSelections`, an array of named entries. Core uses `DurableProviderSelection(string ProfileName, DurableModelSelection Selection)` and the wire uses `MissionProviderSelection(string ProfileName, MissionModelSelection Selection)`. Each package adds a nullable `ProviderSelections` array. An array lets the validator reject duplicate names after ordinary typed JSON deserialization. The in-memory runner lookup uses the same ordinal keys as the existing pipeline.

```json
{
  "formatVersion": 2,
  "providerSelections": [
    { "profileName": "default", "selection": { "provider": "codex-cli", "model": "gpt-6.3-astra" } },
    { "profileName": "review", "selection": { "provider": "claude-cli", "model": "claude-opus-5-5" } }
  ]
}
```

| Rule | Decision |
|---|---|
| Format 1 | Continue writing the same shape for zero or one reachable LLM profile. Require `providerSelections` to be unset, including rejecting an empty array. Read legacy packages, including historical API selections, with their original hashes. Normalize a local singleton to one named runner in memory. |
| Format 2 | Require two or more entries and an unset singular `selection` for reads and writes. Require exactly the names reached by Core's existing traversal, including nested missions and potential conditional or parallel branches. Reject duplicate, missing, extra, null, or case-mismatched entries and invalid model identifiers or CLI selectors. |
| Immutable identity | Write the v2 entries in ordinal name order. After duplicate rejection, both the package hash and structural launch comparison use that order and include each profile name, provider, and model. The hash uses an explicit section tag and entry count. Equivalent reordered entries compare equal. Preserve v1 hashes and the current package and command size limits. The package format version is independent of the launch's mission version number. |
| Effort and credentials | Forge Client freezes optional free-text `effort` per profile for the local invocation. The provider validates it. The launch carries profile names, provider IDs, and model IDs. Subscription credentials and `effort` stay on the caller's machine. |
| Run history | Reuse the pinned mission source and profile map, plus the existing step locations and model request/reply events. The launch records requested model routing. The current viewer layout and event shapes cover this release. |

## Owners and build sequence

| Order | Owner and change | Verification |
|---|---|---|
| 1 | **Core** resolves the named selections in `DurableMissionPackageValidator`. Reuse `TryReadDistribution`, `DurableMissionInputPolicy.ReachableSteps`, and the existing selection and hash validation. | Default plus named, repeated expert with different `using`, nested and conditional steps, v1 hashes, v2 ordering and invalid bindings. [Core ownership](https://github.com/katasec/forge-mcl/tree/main/src/ForgeMission.Core) |
| 2 | **Conversation Contracts and Host** add v2 structural equality in `DurableMissionLaunchComparison`. `DurableMissionPackageAdmission` maps v2 to Core and applies the historical no-selection rules only to v1. After Core validation, `ConversationGrain.LocalRun` uses the resolved selections for its subscription and `NoHands` check. Create, start, pin checks, and step fact replay reuse the same admission path. | Old launches still read. New launches round-trip and replay. A mutated selection conflicts on duplicate create, even with a recomputed hash. Start and its retry use the pinned v2 launch and existing receipt. Missing bindings and changed authority fail admission. [Contracts ownership](https://github.com/katasec/forge-conversations/tree/main/src/ForgeMission.Conversations.Contracts) |
| 3 | **ForgeAPI and ForgeUI** adopt the published Contracts before CLI activation. Preserve the v2 field across the API's typed create/forward path. Admit package formats 1 and 2 in ForgeUI's `RunMissionDefinition.FromLaunch` so the existing diagram and step inspector render both. The [UI Design System](../design/ui-design-system.md) governs that compatibility change. | The API forwards and returns the same v2 launch. The viewer renders the same authored structure and history for both formats. Native AOT uses the existing source-generated JSON contexts. [ForgeAPI ownership](https://github.com/katasec/forge-platform/tree/main/src/ForgeMission.Api) · [System.Text.Json source generation](https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/source-generation) |
| 4 | **Forge Client** snapshots the selection array alongside the package's other arrays before validation and `Launch` mapping in `MissionConversationService`. `LocalMission.PrepareAsync` prepares each reachable profile before `CreateMissionConversationAsync`. Reuse `SubscriptionCli`, `SubscriptionChatClient`, `DirectExpertRunner`, and `PipelineRunner.ResolveRunner`. | Controlled executable tests verify both adapters' model and effort arguments, omission, and two distinct profiles for the same CLI. A missing installation or sign-in identifies the failing profile before any inference or conversation create. [Client ownership](https://github.com/katasec/forge-client/tree/main/src/ForgeMission.Application/Missions) |
| 5 | **Release** publishes Core and Contracts, then deploys the compatible Host, ForgeAPI, and ForgeUI through the normal `forge-infra` image-tag PR. Release the CLI with the updated Client only after the readers are live. | Exercise the normal installed build and endpoint through one mixed-profile conversation. [Deploy runbook](../design/deploy.md) |

```mermaid
flowchart LR
    R[Publish Core and Contracts] --> H[Deploy Host reader]
    H --> A[Deploy API forwarding and viewer compatibility]
    A --> C[Release CLI that writes format 2]
```

## Boundaries and evidence

| Boundary | Expected failure and observation |
|---|---|
| Local preparation | Missing or unsupported reachable profile, executable, or subscription fails before the Client creates a conversation. Show the profile name and the existing reason. The caller corrects the profile or signs in and reruns. Controlled tests show zero conversation creates and zero inference calls. |
| Inference | A failed model call ends the run as failed. Earlier accepted steps stay in history. A controlled second-provider failure proves that outcome. A rejected judge verdict can trigger the authored loop's existing retry policy and selects the same profile on each attempt. Startup and inference receive the existing cancellation token. The two subscriptions use their normal usage policies and ForgeAPI retains its existing admission credit check. |
| Hosted authority | ForgeAPI remains the platform-key-authenticated edge. ForgeUI uses its existing signed-in read path. Conversation Host owns admission and history, including its private stores and transport. v2 checks the named selections and `NoHands`. The Client uses its existing restricted processes under the caller's subscription. Host tests prove refusal of missing or mixed API selections and elevated workspace authority. |
| Start receipt budget | The retained start command includes the full launch. Exercise the existing 32 KiB serialized command cap with v2 entries. An oversized command has the existing size error and produces no running turn or inference, even if the conversation was already created. |
| Rollback | Once a v2 launch has been admitted, deployed readers must continue to support v2 for retained history and in-flight step facts. Stop distributing a faulty CLI and fix forward on compatible readers. Before any v2 admission, the usual service rollback remains available. |
| Default-path acceptance | From the existing Forge CLI LLM Sample project, use the published native CLI and normal `https://api.forge.katasec.com` with both CLIs signed in. Run `forge run <file> <prompt>` on a linear mission with two distinctly named experts, Codex first and Claude Code second. Record the CLI version and deployed image tags. Match the inference subprocess executable and model arguments to the pinned entries, excluding sign-in probes. Confirm exit 0 and one conversation. Open and reload it at `https://forge.katasec.com` through normal sign-in to verify the existing layout, both model requests and replies, and terminal status. Replay a known prior v1 run too. [Default-path acceptance](../design/default-path-acceptance.md) · [v1 run](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/438ebba4-5db7-595c-be7b-5aa69a2a0d9e) |

The cross-context package shape is the Type-1 decision. Keeping the multi-profile array under v1 would overload the existing version with an incompatible selection contract. A distinct v2 gives readers an explicit discriminator and keeps v1 history byte-compatible. Reusing one runner lookup and one admission path contains the change. A first-profile shortcut would lose the intended routing in replay. Adding a second execution route or new model event fields would expand the contract beyond this requirement.

## Review status

| Review | Result |
|---|---|
| Discovery | Two Sol medium lenses traced Core and Client, then hosted contracts, admission, and readers. Both traced the same named-runner design. |
| Simplicity | Sol high passed after separating duplicate-create conflict from pinned-start retry, and specifying the live evidence and wire entries. |
| Ownership and security | Astra high passed after tightening v1/v2 shape, ordering, and authored loop failure behavior. The reviews applied `code-simplification`, `code-review-and-quality`, `security-and-hardening`, `csharp-expert`, and `microsoft-docs`. |

## Implementation checkpoint

Local branch `adeen/multiple-subscription-profiles` in each owning checkout. The local result was reported before the operator authorized the PRs and hosted rollout.

| Gate | Status |
|---|---|
| Preflight | All five product solutions built with warnings as errors. Non-integration tests passed in MCL (777), Client (134), Host (334), Platform (171), and Rooms (51). The container-backed suites used a separate Colima instance after Docker Desktop failed to start. |
| Signed-in local run | One format-2 conversation `57a1749e-4a1f-5142-aa91-1d43e3f5a922` and turn `59e8bb2b-8e5c-57dc-b423-82fb1784c9b0` reached `Completed` using the existing Forge CLI LLM Sample declaration. Observed the real Codex executable run `gpt-6.3-astra` and the real Claude Code executable run `claude-opus-5-5`, both with `effort = "low"`. The Host returned each request and reply. The harness then failed an assertion that assumed consecutive step ordinals. The accepted ordinals were 1 and 5. |
| Local restart replay | Corrected the harness to match requests and replies to the start event ordinals. A controlled run using the captured replies passed. After restarting the Host, it found both pins and replayed the same terminal event `2956081e-a62d-4d53-81ba-7868fbb66b02` at sequence 12. The scratch adapter used real Host admission and authenticated loopback HTTP/SSE with Azurite persistence. |
| Native artifact | Branch CLI `0.71.0-dev.1+9af119f9137da5ee1fa0b87e342da61d491a5dba` built on macOS ARM64 with zero warnings and passed the release script's help and version checks. Local builds used prerelease Core, Contracts and Client packages staged outside the checkouts. |
| Default-path acceptance | Pending reader deployment and CLI publication. The local run used preview packages and a loopback route because the deployed Host still expects format 1. The scratch adapter remains outside the repos and can be removed after local evidence is handed off. Use the ordinary hosted route and the published CLI for the release gate above. |

| Row | Local commit and verification |
|---|---|
| Core package format and selection binding | `9af119f` in forge-mcl. Build 0 warnings, 789 tests passed. Sol high implementation and Astra high independent check. Skills used were `csharp-expert`, `microsoft-docs`, `dotnet-aot-compat`, `code-testing`, `code-simplification`, `code-review-and-quality`, and `security-and-hardening`. |
| Conversation Contracts and Host admission | `a1becc7` in forge-conversations. Build 0 warnings, 340 tests passed with local Core. Astra high implementation and independent check applied the same skills. Verified duplicate create, start receipt replay, and rejection at 32,769 bytes with no start events or lease. |
| ForgeAPI typed forwarding | `400c433` in forge-platform. Build 0 warnings, 169 tests passed with local Contracts. Sol medium test implementation and Astra high independent check. Authenticated create and snapshot both preserved the v2 entries. The preview Contracts enumeration omits three retired route cases from the older API test matrix. |
| ForgeUI run reader | `4e1546f` in forge-rooms. Build 0 warnings, 52 tests passed with local Contracts. Sol high implementation and Astra high independent check. Format 2 preserved authored order and each step's model request and reply. |
| Forge Client routing | `28c57e8` in forge-client. Build 0 warnings, 140 tests passed with local Core and Contracts. Sol high implementation and Astra high independent check applied the Core row skills. Controlled executables verified distinct model and effort arguments, preflight before create, terminal provider failure, and stable routing on an authored retry. The CLI solution also built and passed 789 tests with the staged Client. |

## Rollout checkpoint

| Gate | Status |
|---|---|
| Shared packages | Core 0.10.0, Contracts 0.21.0 and Client 0.31.0 published from their reviewed merges. Core CI passed after GitHub's macOS runner-capacity retry. The one-commit skip marker deferred the CLI release on the Core merge. [Core publish](https://github.com/katasec/forge-mcl/actions/runs/51957673865) · [Contracts publish](https://github.com/katasec/forge-conversations/actions/runs/51958320315) · [Client publish](https://github.com/katasec/forge-client/actions/runs/51959024367) |
| Hosted readers | Host 0.21.0 revision `0000032` reached 100% traffic first. ForgeAPI 0.16.0 revision `0000026` and ForgeUI 0.16.0 revision `0000038` followed. All three were healthy, ForgeAPI health returned HTTP 200, and the upgraded viewer replayed the [format-1 run](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9d4c-efa19d488a22/438ebba4-5db7-595c-be7b-5aa69a2a0d9e) after reload. [Host apply](https://github.com/katasec/forge-infra/actions/runs/51958937903) · [API and viewer apply](https://github.com/katasec/forge-infra/actions/runs/51959529761) |
| CLI release | [CLI PR](https://github.com/katasec/forge-mcl/pull/150) pins the published Client and Contracts. The stable local build passed with zero warnings and all 789 tests passed. The native checks are pending. |
