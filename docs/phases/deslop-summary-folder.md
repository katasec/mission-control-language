# Mission folders

## Local execution and run history

The executable package stays with the client. The client records one bounded description of the
validated mission. The Host checks that reported history is consistent with that description.
The package hash identifies what the client reports. The Host cannot independently attest to
execution on a user's computer. No new authority, stores, queues or public endpoints are introduced.

```mermaid
flowchart LR
  Package[Local folder or extracted OCI] --> Client[Client and Core]
  Client -->|Definition once, inputs, events, artifacts| API
  API -->|Authenticated commands| Host
  Host -->|IDs| Directory
  Host -->|Definition, receipts and events| History
  Host -->|Snapshots and events| RunViewer
```

### Plan and ownership

| Row | Owner and reuse | Remove | Proof |
|---|---|---|---|
| 1 | forge-conversations Host README, project directory and local receipts. Use existing member/project partition and run keys, snapshot validation and sorting by current update time. Retain receipt IDs, goal and named input references, and the same immutable conversation identity. | Full directory summary and launch in accepted and active start commands. | Mixed directory rows, large launch, restart, retry, changed goal, stale cleanup, cancellation and receipt budget. |
| 2 | forge-mcl Core README, DurableMissionInputPolicy. Expose the same input checks on required and admitted names, delegate from the existing package validator. | Dependence on executable content for input safety. | Reserved names, required parameters, optional inputs, duplicates and undeclared inputs. |
| 2c | forge-mcl Core. Expose ProviderProfile.ValidCliModel and one DurableMissionInputPolicy.IsValidInputName for declaration checks. | Repeated reserved-name predicate and a second implementation of model rules. | Public name and model checks match existing admissibility tests. |
| 3 | forge-conversations Contracts README and Host README. LocalRunHistoryDefinition.cs owns new writes. LocalRunAdmission.cs checks the definition once. Use strict generated JSON, existing state, immutable create equality and event validation. | Package admission and comparison on new writes, repeated parsing, launch in create reply and list response. | Reject malformed, oversized or conflicting creates. Preserve nested step linkage, model order, exec-only outputs and legacy viewing. |
| 4 | forge-client Application README. MissionConversationService.CreateHistoryDefinition projects the validated package once. LocalMission verifies the stored definition on its existing snapshot read. | Launch conversion and byte comparison. | Large assets and expert bodies leave history size unchanged. Profile authority stays local. |
| 4b | forge-client MissionConversationService.CreateHistoryDefinition. Rely on Core's prior validation after excluding child missions. | Redundant expert lookup. | Grammar separates step and parameter names. Confirm nested projections and package hash. |
| 5 | forge-platform API README. Keep typed forwarding, member authentication and credit checks. Use the shared create bound before enqueue. | Executable create body. | Valid round trip, malformed and oversized requests rejected before dispatch. |
| 6 | forge-rooms README and UI Design System. Move RunMissionDefinition, RunLoopTrace, RunTimelineState and ViewerLabels together to RunViewer. Keep existing pages and rendering. | New runs no longer require YAML. | Saved and new histories show equivalent names, step details, root references, loops and timeline. |
| 7 | forge-mcl CLI README. Consume released Client and Contracts together. | Old test expectation of a hosted package. | CLI tests, Native AOT, folder and OCI runs. |
| 8 | forge-infra delivery playbook. Roll out verified Host, then API and UI tags through Terraform. | No infrastructure changes outside image pins. | Review plan and apply, then default path. |

### Decisions

1. One client write shape. Keep saved history readable at the snapshot boundary. Drain active
   runs before coordinated cutover. Retain a reader capable of reading new records on rollback.
   No second execution route, runtime switch, or automatic data migration.
2. The definition contains identity, one MCL source, root and admitted inputs, provider/model
   labels, workspace profile, declared mission relationships, and expert names, kinds, input,
   output and root reference metadata. No asset bytes, expert bodies, credentials or effort.
   Use existing Core input rules, generated serializers and existing strict JSON options.
   Bound serialized create to 192 KiB for the Standard queue, leaving room for headers.
3. Host checks membership, project, identity, bounds, declaration consistency, leases, event
   sequence and artifact ownership. Existing billing remains at the API. Model requests, results,
   inputs and outputs keep their existing history path. No authority comes from reported metadata.
4. Type signatures constrain writes. Keep one producer and one admission owner. Use existing
   libraries and tests instead of new frameworks or a custom analyzer. Preserve already recorded
   project names and receipts. Old embedded receipts remain readable.

### Contract

```mermaid
flowchart LR
  Create[Project ID, command ID, project name and history definition] --> State
  State --> Snapshot[One history definition or historical pinned launch]
  State --> List[ID, project, root name, status, last sequence, update time]
  State --> Receipt[Command, conversation, run, turn and input references]
```

- Create replaces Launch with History. Reply returns conversation ID and accepted sequence.
  The list replaces Launch with RootMissionName. Snapshot uses History for new local runs
  and PinnedLaunch only for saved records. New definition goes to a distinct state field,
  retaining existing state numbers. Directory runs are keyed only by member/project and ID.
  Existing and new index keys have identical syntax. Read the key alone.
- LocalRunHistoryDefinition v1 carries MissionVersionId, VersionNumber, PackageHash,
  MissionSource, RootMissionName, Profile, RequiredInputs (root parameter order),
  AdmittedInputs (Core's sorted reachable declaration), mission names with direct step names,
  experts (name, kind, input, output, references-root-input), and named provider/model selections.
  Client sorts unordered collections and pins the complete projection. No generic metadata bag.
- The trusted execution validator remains Core in the client. The Host treats the declaration
  as untrusted data, validates bounds, required subsets, distinct names, known kinds, relationships
  and profile constraints. Only declared inputs are admissible, including required names and
  excluding reserved keys. Reuse Core name checks. No reconstruction of an executable package
  or separate parsing of MCL at the Host. Check each reported path against direct relationships.
  UI parses source for display as before. Read legacy launch only for historical presentation.
- Core 0.13.0, Conversations.Contracts 0.22.0 and Client 0.34.0 are the proposed package pins.
  The edge reads and writes the new request using StrictLocalRun. Reject malformed requests
  with 400 invalidRequest and over-budget requests with 413 messageTooLarge before dispatch.
  Use the same bound at the Host. Keep the 4,096 UTF-16 unit source bound. Compare the whole canonical definition on repeated creates
  and both Client snapshot checks. Reject new starts on legacy-only histories. Adapt ProjectRuns
  and RunDetail as well as viewer helpers. Test mismatched pins, required fields, older rows,
  legacy format 1/2 rendering, step relationships and oversized messages.
- Drain existing runs before changing hosted contracts. Deploy the Host before the new edge,
  then the viewer and edge, checking revision traffic and queue health before publishing the
  CLI. Until then no new-format requests can be issued by released clients. A short admission
  interruption is possible during cutover. Roll back the set before new writes if needed.
  After new writes keep compatible readers deployed and roll forward fixes.

### Local checks

Preflight on original heads passed with zero warnings and 1,592 tests (346 Conversations,
222 Client, 803 MCL, 169 Platform, 52 Rooms). Local Colima forge-validation hosted Azurite
and Postgres. Supplied 15-lens review is conditional on the new RunViewer grouping, explicit
history boundary, serialization invariants, replay and default-path evidence.

| Assignment | Requested and observed | Evidence |
|---|---|---|
| Discovery | Sol medium | Core name policy, typed source-generated JSON, strict reads, named-input and retry coverage. |
| Design review | Astra high, combined security, ownership, simplicity and style | PASS for rows 1–8 after clarification of DTOs, admission, UI consumers and drain. |
| AI ergonomics | Astra high, Advise on Capability Refactor | One producer, one admission owner, RunViewer grouping. |
| Directory and receipts | Astra high, cross-service identity and retry semantics | `83e1481` passed 347 tests including mixed directory records and receipt replay. |
| Core input and model checks | Sol high | `a737684` and `d334352` passed 810 tests, package checks and macOS Native AOT validation of deslop-summary. |
| Directory and Core checks | Astra high, combined security, ownership, simplicity and style | PASS after Core policy reuse. Advisor approved the shared predicates. |
| History admission | Astra high, cross-service contracts and trust boundary | 324 tests passed. The advisor approved the shared canonical comparison after review. |
| History admission check | Astra high, combined review | PASS after simplifying traversal. [Host PR 46](https://github.com/katasec/forge-conversations/pull/46) and image 0.23.0 in ACR. |
| Client projection and check | Astra high, cross-service contract and combined review | `ab3931d` passed 226 tests. Both selectors produced the same hash, 2,546-byte request and 136-byte wrapped reply. Host admission accepted both. |
| API and check | Astra high, public input boundary and combined review | `063174d` passed 178 tests including chunked, exact and expanded size limits. |
| Client simplification | Astra high, cross-service projection | `e1ffb59` removed the redundant lookup. All 226 tests passed with released dependencies. |
| Viewer | Sol high | `63eda58` passed 62 tests after reproducing and correcting four display parser failures. |
| CLI | Sol high | `6caccc0` passed 810 tests with published dependencies and 37 script checks. Native macOS validation passed on the isolated rerun. |
| Infrastructure | Sol high | `57f557b` and `90c9417` passed fmt and validate. Plans changed only the intended image tags. |
| Client, viewer, CLI and infrastructure checks | Astra high, combined review including security | PASS after viewer correction. The advisor reviewed all 15 lenses and approved the final changes. |

The first exploratory pass used inherited models before the explicit selection request. The
selected discovery and review agents repeated it. Selected skills include csharp-expert,
microsoft-docs, csharp-refactoring, dotnet-aot-compat, dotnet-webapi, test-gap-analysis,
code-testing and the local simplification, quality, security and live skills as applicable.

### Verification

Use local feeds before publishing. Exercise CLI defaults without overrides in the existing
dotnet-deslop project against dotnet-bad-app at 1aacebf. Compare folder and OCI 0.2.0 with saved
0.1.1 evidence, all seven steps, scores and offline HTML. Confirm live viewer and old history.
The original OCI create request and wrapped reply measured 93,651 and 96,942 UTF-8 bytes locally.

The mission folder owns its files. Publish already archives it and OCI pull verifies and extracts it.
Both selectors use Forge Client's existing preparation, validation and staging. For `mission.mcl`
without an asset list, Client uses .NET's [recursive file enumeration](https://learn.microsoft.com/en-us/dotnet/api/system.io.directory.enumeratefiles)
with hidden entries and reparse points excluded. Explicit lists, including an empty list, and other local entrypoint
names retain their current selection. Core owns the fixed package paths shared by discovery and
validation. Project metadata and the opt-in `forge.skills.json` descriptor are excluded
from implicit selection. The `inputs` and `outputs` reservation stays enforced by Core.

| Row | Owner and change | Evidence |
|---|---|---|
| Core | Preserve whether the TOML list exists and share the existing fixed-path set. | [Merged](https://github.com/katasec/forge-mcl/pull/158) and [Core 0.12.0 published](https://github.com/katasec/forge-mcl/actions/runs/53285016351). |
| Client | Feed recursive file names into the existing asset reader. Reuse the existing regular-file check. | [Merged](https://github.com/katasec/forge-client/pull/45) and [Client 0.33.0 published](https://github.com/katasec/forge-client/actions/runs/53285196613). |
| Deslop | Run the collector directly. Read the four references in the collector and the report instructions and template in the existing skill loader. Remove the archives and build script. | [Mission and CLI pin merged](https://github.com/katasec/forge-mcl/pull/159). All 12 mission tests passed. |

The executable package stays local. An implicit package includes
visible ordinary files in the selected mission folder, including untracked files. The selected checkout is
a separate single input. Existing format, service tiers, identity, project permissions, and provider
selection apply. Core rejects invalid paths, size overruns, and collisions before admission. The
same staging failure handling remains in Client. There is no deployment or identity exception.

**Local verification passed.** Release builds and the macOS ARM64 Native AOT publish had zero
warnings. The native CLI validated the mission. Offline suites passed 803 Forge, 222 Client and
12 Python tests. The Forge tar round trip produced the same package hash for both selectors and
staged 11 files byte for byte. The prior collector and loader produced the same review evidence,
skills and report inputs on the same fixture. Independent review passed all three rows. The Core
0.12.0 and Client 0.33.0 packages were built and verified in a local scratch feed.

**Report comparison passed locally.** On `dotnet-bad-app` `1aacebf`, the staged pipeline with real
Codex finished all seven steps. The saved OCI `0.1.1` and new reports scored 65/90, recovered the
same three actions and passed offline browser, score and evidence-link checks. Evidence lives in
the dotnet-deslop project's `deslop-summary/verification/folder-local-pipeline-20270102-142114-474`.

**OCI 0.2.0 published.** `ghcr.io/katasec/forge-mission-deslop-summary:0.2.0` was published from
forge-mcl `3852cd4` at `sha256:01a4eb8a95db7530813493cefee06cee4e7a6b1dae3a10ff5efadd6dc8b61b7a`.
A fresh Forge pull matched all 25 source files byte for byte and produced the same package hash
as the local folder with Client 0.33.0.

**Default-path acceptance** is open. [Host 0.23.0](https://github.com/katasec/forge-infra/actions/runs/53297449100)
and [API and UI 0.17.0](https://github.com/katasec/forge-infra/actions/runs/53297793066) deployed.
Revisions 34, 27 and 39 were healthy at 100% traffic and the public health check returned 200.
Use the release from [CLI PR 161](https://github.com/katasec/forge-mcl/pull/161) with Client 0.34.0
to compare the local mission and OCI 0.2.0 with the saved 0.1.1 report and inspect live history.
