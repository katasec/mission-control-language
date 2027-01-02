# Local history without a mission graph

The user confirmed that the Host records history and Core owns mission semantics. This replaces the direct-edge check in the local history design. No open operator decisions.

| Row | Change and evidence required |
|---|---|
| H | In forge-conversations delete graph admission and traversal at step start. Keep version, identity, input, size, location syntax, flat expert metadata for model pairing and exec-only artifacts, provider and workspace safety. No provider inference from expert kind. Accept nested paths with empty or unrelated v1 Missions. Verify old create retries and pins, invalid inputs, ordering, leases and artifacts. |
| D | In forge-infra roll only the verified Host image through the normal PR plan and apply. Confirm healthy traffic and an old CLI run before shipping the new client. |
| K | In forge-mcl use the steps already visited in DurableMissionPackageValidator.TryValidateContent for the distinct reachable expert names on the validated result. Keep per-step provider selection and all runtime validation. Verify repeated, nested and unused declarations. Publish Core 0.14.0. |
| C | In forge-client remove ReachableMissions and derive sorted labels from the validated result. Send the required v1 Missions field as an empty array. Preserve canonical equality and the original metadata budget. Test unused declarations stay local. Publish Client 0.35.0. |
| L | In forge-mcl consume Client 0.35.0. Verify local Release, native artifact and installed release. |

Contracts 0.22.0, API, UI, command sizes, storage and identities stay unchanged. Legacy populated arrays remain in the canonical definition for replay and conflicts. Preserve the existing [source-generated JSON](https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/source-generation) path. No new access, tier, endpoint or data store. Only the client executes. Keep existing cancellation, failure and lease handling. Roll back the client first, keeping the tolerant reader for saved runs.

Done when installed forge runs deslop-summary from folder and OCI 0.2.0 in dotnet-deslop on dotnet-bad-app 1aacebf through the normal API and Host. Inspect stored definitions, facts, reports and replay.

Supervisor applies designer, security and engineering rules. Discovery uses Sol medium. Independent combined security, ownership, simplicity and style checks use Astra high. H, K and C use Astra high for the cross-service contract. D and L use Sol high. Apply csharp-expert, microsoft-docs, csharp-refactoring, code-testing and dotnet-aot-compat where applicable, and the three repository Check skills. Supervisor runs all gates.
