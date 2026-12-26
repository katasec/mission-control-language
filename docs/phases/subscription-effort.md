# Codex effort

Add optional `effort` to `cli = "codex"` profiles in `forge.toml`. When set, it is a nonblank, single-line quoted string in the existing manifest syntax without control characters. Forge passes the exact value to Codex, which owns supported levels and defaults.

```mermaid
flowchart LR
    Manifest[forge.toml] --> Core[Core profile and local selection]
    Core --> Client[Forge Client subscription launcher]
    Client --> Codex[Codex]
```

| Concern | Decision |
|---|---|
| Manifest and selection | [Mission Core](https://github.com/katasec/forge-mcl/tree/main/src/ForgeMission.Core) adds the optional string to `ProviderProfile` and `DurableModelSelection`. Both manifest readers use the same Codex profile rules. The selection carries the value to the local runner without changing the constructor, package hash, or serialized launch. |
| Provider command | [Forge Client Missions](https://github.com/katasec/forge-client/tree/main/src/ForgeMission.Application/Missions) adds `-c model_reasoning_effort="<value>"` to Codex when effort is set. Encode the value as one TOML basic string and pass it as one process argument. [ProcessStartInfo.ArgumentList](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.processstartinfo.argumentlist) · [Codex config](https://learn.chatgpt.com/docs/config-file/config-reference#model_reasoning_effort) |
| Failure boundary | Core rejects malformed or blank inputs. Codex handles unknown levels. A nonzero exit follows the existing inference failure path. |
| Security architecture | Local configuration and process arguments are the only changed boundary. The existing subscription identity, ForgeAPI ingress, Conversation Host ownership, and datastore permissions apply as before. No hosted contract or data change is required. Test CLI-looking values and TOML quoting at the subprocess boundary. |
| Release | Verify using local Core and Client packages and a branch-built CLI. Work stays on local branches in the existing checkouts. Publish, push, PR, and merged-artifact acceptance are outside this local verification stage. |

| Row | Work | Evidence |
|---|---|---|
| 1 | Accept and carry optional effort in Core. Use `ForgeTomlReader`, `ForgeManifest`, and `DurableMissionPackageValidator`. | Local commit `9b9a1c2` passed all 775 non-integration tests. |
| 2 | Forward optional effort in Forge Client `SubscriptionCli`. | Local commit `64cb5d0` passed all 133 non-integration tests and a zero-warning build. `Codex_receives_configured_effort_as_one_TOML_string_argument` verifies the child arguments. |
| 3 | Build the CLI against the local packages and exercise signed-in Codex. | The native candidate completed the `low` run and the unknown value reached Codex, which exited unsuccessfully. Evidence below. |

Default-path acceptance uses the native CLI from merged main, `https://api.forge.katasec.com`, the existing sample project's declaration, and signed-in Codex. Confirm that the terminal answer and conversation history are available. The operator asked for local verification before PRs, so the branch artifact provides pre-release evidence and the merged-artifact gate stays open.

## Verification

Core and Client built with zero warnings. The baseline non-integration suites passed 755 and 132 tests, respectively. No operator decision is required for the local scope.

Astra at high effort passed the design and both implementation diffs for ownership, simplicity, and the process boundary. The reviews used `csharp-expert`, `microsoft-docs`, `security-and-hardening`, `code-simplification`, and `code-review-and-quality`. Sol at high effort implemented the Core and Client rows.

A temporary NuGet source and MSBuild targets select the unpublished Core and Client packages for the candidate build only. Local packages let the normal CLI entry point exercise the new code before publication. The installed CLI stays in place. Remove the temporary overrides when the packages are published and referenced by the normal build.

The native macOS ARM64 candidate `0.70.0-dev.0+c3212ce65646795f43d32d8abd100de1324d2d51.dirty` built without warnings using Core `0.9.0-effort.local` and Client `0.30.0-effort.local`. It ran a temporary mission copy from the existing Forge CLI LLM Sample project against the normal ForgeAPI endpoint with signed-in Codex 0.174.0 and `gpt-6.3-astra`.

| Effort | `forge validate` | `forge run` |
|---|---|---|
| `low` | Exit 0 | Exit 0 and `FORGE_EFFORT_OK`. [Completed conversation](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9f92-d064fccf7da8/01c1bd93-2df8-51cb-8dc9-20179cca6aeb) |
| `forge-local-unknown-effort` | Exit 0 | Codex exited unsuccessfully and Forge exited 1 with its existing generic subprocess error. [Failed conversation](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9f92-d064fccf7da8/8196d405-7a47-5981-b27c-2f31f76cebd6) |
