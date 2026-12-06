# Phase 78.1 — Project names

> **Status:** Named projects shipped in CLI `v0.52.0` and passed the hosted default-path
> acceptance on 2026-12-06.

## Decisions

| Area | Decision |
|---|---|
| Local manifest | `forge.project.json` accepts an optional `name` alongside `projectId` and `folders`. Offline `forge project create [folder] [--name <name>]` writes it for a new file. Use the folder's leaf name by default and `Project` when the leaf has no valid name. An existing file is reused as-is. |
| First hosted name | `CreateMissionConversationRequest` adds a nullable init property `ProjectName`. The Conversation Host validates and trims it before admission. After the existing run-directory upsert, add the project name only if the metadata row is absent. A missing name leaves the row alone. Adding a name to a legacy manifest and running again labels every run in that project. |
| Rename | `forge project rename <name> [--project <file>]` defaults to the current manifest and uses its GUID. It explicitly changes the hosted display name of an existing project with a run. The manifest remains the initial name for a member who has never run the project. The CLI prints the resulting hosted name. Client.Contracts exposes `RenameProjectRequest(string ProjectFile, string Name)`, `RenamedProject(Guid ProjectId, string Name)`, and `RenameProjectResponse(RenamedProject? Renamed, ProjectOperationError? Error)`. The client uses the existing project error boundary, `InvalidManifest` for malformed manifests and `InvalidName` for invalid command input, then maps a typed hosted rejection to `ProjectRenameFailed` while preserving its message. |
| Contract | `RenameMissionProjectRequest(Guid ProjectId, Guid CommandId, string Name)` goes via `POST /api/RenameMissionProject` and the existing Conversation Host command bus. Return `MissionProjectSummary(Guid ProjectId, string? Name)` with 200, 400 for invalid values, 404 for an absent member/project, and 409 for a reused command ID with a different name. Generate one command ID per explicit rename. Centralize the rule in the shared Contracts package: trim, 1–120 UTF-16 code units, no control characters. Duplicate names are allowed. |
| Persistence | The Conversation Host owns the metadata in the existing Azure Table `forgeconversationevents`. Use the existing member/project partition, row `1-project` with string property `Name`. Run summaries keep their `0-` rows. Rename commits the name and a `2-rename-{commandId:N}` receipt containing `Name` in one table transaction. Replaying a receipt returns its original accepted name without replacing a newer name. Concurrent distinct renames are ordered by successful commit. Seed uses insert-only, so an older checkout cannot undo a rename. |
| Reads and rollout | Keep legacy `GET /mission-projects` compatible. Add `GET /mission-project-summaries` returning `MissionProjectSummary[]` for the member's projects with runs, and `GET /mission-projects/{projectId}/name` returning `MissionProjectSummary` with a null name when there is no metadata in the calling member's partition. Exclude non-run rows from run reads. Deploy Host first, then ForgeAPI and ForgeUI, then release the CLI with the updated client packages. |
| ForgeUI | Keep the approved list and breadcrumb layout and the [UI design system](../design/ui-design-system.md). Display the name and secondary short ID in the picker. Use the name in the project title and breadcrumbs. Legacy projects show `Project <short-id>` in the picker and the short ID in breadcrumbs. GUID links, list ordering, and run ownership checks stay in place. |

Metadata and receipt entities carry `SummaryJson` as literal JSON `null` so the previous Host
version can still read the partition during a rollback. The updated Host filters runs by row key.

The optional project name read on a run page falls back to the short ID if the endpoint is
unavailable, times out, or returns an invalid payload. Log the failed read. Request cancellation
and authorization failures still go through the existing viewer boundary.

## Boundaries and verification

ForgeAPI resolves the member from platform-key auth and sends both commands through the existing
ingress/reply queues. ForgeUI's viewer identity reads the existing internal Host API using its
server-resolved member. The Host is the single owner of the Table data and keys each operation
by the trusted member and project ID. No new credentials, public Host ingress, or datastore
grants. A name is plain text; the CLI uses no directory path as a name, and Razor encodes it.

Invalid names surface the validation error before creation or rename. The Host retries a failed
metadata write through the existing command consumer. A run sends its turn after the Host's create
reply. An unavailable rename returns the normal API failure; the operator can retry with the
intended name. A duplicate delivery cannot repeat the rename after a later rename committed.
Test owner isolation, legacy runs, conflicting replays, and seeded names surviving alternate
checkout launches. No table migration is needed.

## Delivery

Preflight passed before implementation. All five Release builds had zero warnings. Tests excluding
`Category=Integration` passed in forge-conversations (357), forge-platform (140), forge-client
(107), forge-mcl (676), and forge-rooms (4).

| Order | Repo | Done when |
|---|---|---|
| 1 | forge-conversations | A member-scoped name is persisted once, can be renamed explicitly, and is read alongside existing projects. Publish Contracts 0.17.0. |
| 2 | forge-platform | The platform-key edge forwards the optional name and explicit rename with the resolved member. |
| 3 | forge-client | Local manifest creation and the default hosted run carry the name; an explicit rename reaches ForgeAPI. Publish Client 0.21.0 and dependency-free Client.Contracts 0.8.0. |
| 4 | forge-mcl | The published CLI accepts the create option and exposes rename. |
| 5 | forge-rooms | The signed-in picker, project title and run breadcrumb render names with the existing identity and fallback. |
| 6 | forge-infra | The approved product builds pass GitOps rollout. |

Default-path acceptance uses the published CLI with its default API, normal platform key, a
fresh directory and a real mission. Create a named project, verify the manifest and a CLI run,
and inspect the live signed-in Projects page and run breadcrumb. Rename it, launch again with
the original manifest, and verify the new name and unchanged links in the live browser. Check a
legacy project still renders by ID. Record exact versions and observations here.

## Evidence

| Component | Observation |
|---|---|
| Conversation Host | [forge-conversations#35](https://github.com/katasec/forge-conversations/pull/35) passed 361 local tests and [package CI](https://github.com/katasec/forge-conversations/actions/runs/46418607394). [Published Contracts 0.17.0](https://github.com/katasec/forge-conversations/actions/runs/46419403704). [Host rollout](https://github.com/katasec/forge-infra/pull/74) [applied](https://github.com/katasec/forge-infra/actions/runs/46419937479); `0.14.0` reached `ca-forge-conversation-host-dev--0000023`. |
| ForgeAPI | [forge-platform#25](https://github.com/katasec/forge-platform/pull/25) passed 145 local tests with official Contracts 0.17.0. [Image CI](https://github.com/katasec/forge-platform/actions/runs/46420447671) published `0.11.0`. |
| Shared client | [forge-client#27](https://github.com/katasec/forge-client/pull/27) passed 119 local tests with official Contracts 0.17.0 and [CI](https://github.com/katasec/forge-client/actions/runs/46420379946). The corrected dependency-free Client.Contracts package passed a normal pack and audit in [forge-client#28](https://github.com/katasec/forge-client/pull/28). |
| Local CLI | [forge-mcl#118](https://github.com/katasec/forge-mcl/pull/118) built cleanly and passed 682 tests with audited staging packages. The running CLI created both an explicit and a folder-default name, retained the same GUID, and preserved existing manifest bytes on repeat create. The macOS ARM64 Native AOT build printed its source SHA and both project commands’ help. |
| Local viewer | [forge-rooms#8](https://github.com/katasec/forge-rooms/pull/8) passed four tests. A signed-in browser using development identity, disposable Postgres, and a scripted Host verified the named project and short ID, the legacy card, the project title and run breadcrumb, and a completed timeline and answer when the name endpoint returned 503. |
| Hosted rollout | [forge-infra#75](https://github.com/katasec/forge-infra/pull/75) [applied](https://github.com/katasec/forge-infra/actions/runs/46422983407). ForgeAPI `0.11.0` reached `ca-forge-api-dev--0000021` and ForgeUI `0.10.0` reached `ca-forge-ui-dev--0000031`. [ForgeUI image CI](https://github.com/katasec/forge-rooms/actions/runs/46422243245) could not read the private Contracts feed. The release Dockerfile built exact merged source `3e3378c` via the ACR operator path. Registry digest `sha256:029d44d0a30c247fd83b0c63335dac3044b9acaef749bf55eb0fc2a4076d7ab0`. |
| Hosted check with a local native build | macOS ARM64 CLI `0.0.0-dev+229d6240ab7dad22a84bc383ef8ec1754cb4b980` used the normal ForgeAPI and platform key. The first `forge run` wrote `hello is awesome` and Safari showed its final answer and `Project Naming Check`. `forge project rename` returned `Project Naming Verified` and the manifest hash stayed unchanged. A second run from that manifest wrote `hello again is awesome`, and Safari showed both completed runs (`d2ef7695`, `fdee8e6b`) under the same project and the new name on the original run URL. The picker showed the short ID `559472cb` with the name and an older unnamed project by ID. The local CLI build used audited staging packages. |
| Package publication | [Client.Contracts 0.8.0](https://github.com/katasec/forge-client/actions/runs/47615298146) and [Client 0.21.0](https://github.com/katasec/forge-client/actions/runs/47615385679) published successfully after the earlier billing rejection. Verified both versions in the private registry. |
| ForgeUI package access | The private Conversations.Contracts package was missing `forge-rooms` under Manage Actions access. The maintainer approved a Read grant for that repository. GitHub showed the Read role and a [restore with the ForgeUI Actions token](https://github.com/katasec/forge-rooms/actions/runs/47615694271) passed. |
| CLI merge | [forge-mcl #118](https://github.com/katasec/forge-mcl/pull/118) passed the managed tests and all four native builds against the official feed, then merged as `cc6a814`. GitHub rejected its [post-merge startup](https://github.com/katasec/forge-mcl/actions/runs/47615794220) before any jobs because the public-repository policy blocks `pull_request_target`. |
| Trigger repair | [forge-mcl #119](https://github.com/katasec/forge-mcl/pull/119) merged as `0083ec6` with release triggered by verified pushes to `main`. Local managed build passed with zero warnings, 682 tests passed, and all 37 release-script checks passed. The four native PR builds passed. The hosted test passed on rerun after the first job hit a listener port collision. |
| Published CLI | [Release CLI](https://github.com/katasec/forge-mcl/actions/runs/47616733006) reserved `v0.52.0` at `0083ec6743895a74ce3c6185b96f95421d897294` and published all four Native AOT archives with their checksums. The downloaded macOS archive's checksum matched and its binary reported `0.52.0+0083ec6743895a74ce3c6185b96f95421d897294`. [Published release](https://github.com/katasec/forge-mcl/releases/tag/v0.52.0) |
| Published default path | PASS on 2026-12-06. The downloaded macOS CLI used its default ForgeAPI and existing platform key. It created `Named Projects Release Check` in a fresh directory and completed the [first run](https://forge.katasec.com/runs/2af763db-f2c1-4327-87d5-ccecce47e391/8fd2ddcc-65de-5a78-bbbb-d1bff2eeecef). Signed-in Safari showed that name in the first run's breadcrumb. `forge project rename` returned `Named Projects Release Verified` and left the manifest bytes intact. A [second run](https://forge.katasec.com/runs/2af763db-f2c1-4327-87d5-ccecce47e391/1202afca-0e6a-52d7-92ff-3006f5eaf06d) from the same manifest completed. The original URL showed the new name, both runs appeared under the same renamed project, and a legacy project still showed its short ID in the [picker](https://forge.katasec.com/runs). |
