# Phase 78.1 — Project names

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
