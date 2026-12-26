# Subscription effort

`provider = "cli"` profiles for Codex and Claude Code accept optional `effort` in `forge.toml`. When set, it is a nonblank, single-line quoted string in the existing manifest syntax without control characters. The selected CLI receives the exact value and owns supported levels and defaults.

```mermaid
flowchart LR
    Manifest[forge.toml] --> Core[Core profile and local selection]
    Core --> Client[Forge Client subscription launcher]
    Client --> Codex[Codex]
    Client --> Claude[Claude Code]
```

| Concern | Decision |
|---|---|
| Manifest and selection | [Mission Core](https://github.com/katasec/forge-mcl/tree/main/src/ForgeMission.Core) carries the optional string from `ProviderProfile` to local `DurableModelSelection` through the same rules in both manifest readers. The package hash and serialized launch retain the provider and model. |
| Provider command | [Forge Client Missions](https://github.com/katasec/forge-client/tree/main/src/ForgeMission.Application/Missions) adds `-c model_reasoning_effort="<value>"` to Codex or `--effort=<value>` to Claude Code when effort is set. The Codex value is one TOML basic string. Claude Code receives one argument with the value attached. [ProcessStartInfo.ArgumentList](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.processstartinfo.argumentlist) · [Codex config](https://learn.chatgpt.com/docs/config-file/config-reference#model_reasoning_effort) · [Claude Code CLI](https://code.claude.com/docs/en/cli-reference) |
| Failure boundary | Core rejects malformed or blank inputs. Each CLI handles unknown levels. A nonzero exit follows the existing inference failure path. |
| Security architecture | Local configuration and process arguments are the only changed boundary. The existing subscription identity, ForgeAPI ingress, Conversation Host ownership, and datastore permissions apply as before. No hosted contract or data change is required. Test CLI-looking values and TOML quoting at the subprocess boundary. |
| Release | Publish Core `0.9.0`, then Client `0.30.0`, then merge the CLI package pin on `main`. Pull each merged repo in its existing checkout. Install the final GitHub release's complete verified native bundle and exercise both signed-in profiles. |

| Row | Work | Evidence |
|---|---|---|
| 1 | Accept and carry optional effort in Core. Use `ForgeTomlReader`, `ForgeManifest`, and `DurableMissionPackageValidator`. | Local commit `9b9a1c2` passed all 775 non-integration tests. |
| 2 | Forward optional effort in Forge Client `SubscriptionCli`. | Local commit `64cb5d0` passed all 133 non-integration tests and a zero-warning build. `Codex_receives_configured_effort_as_one_TOML_string_argument` verifies the child arguments. |
| 3 | Build the CLI against the local packages and exercise signed-in Codex. | The native candidate completed the `low` run and the unknown value reached Codex, which exited unsuccessfully. Evidence below. |
| 4 | Use the shared manifest and selection validation for Claude Code and forward `--effort=<value>`. | Local commits `5ca9bfe` and `a974377` passed 777 Core and 134 Client tests. `Claude_receives_configured_effort_as_one_attached_argument` verifies the child argument. The native candidate completed the signed-in Claude Code run below. |

Default-path acceptance uses the native CLI from merged main, `https://api.forge.katasec.com`, the existing sample project's declaration, and the selected CLI's signed-in subscription. Confirm that the terminal answer and conversation history are available. The operator asked for local verification before PRs, so the branch artifact provides pre-release evidence and the merged-artifact gate stays open.

## Verification

Core and Client built with zero warnings. The baseline non-integration suites passed 755 and 132 tests, respectively. No operator decision is required for the local scope.

Astra at high effort passed the design and both implementation diffs for ownership, simplicity, and the process boundary. The reviews used `csharp-expert`, `microsoft-docs`, `security-and-hardening`, `code-simplification`, and `code-review-and-quality`. Sol at high effort implemented the Core and Client rows.

A temporary NuGet source and MSBuild targets select the unpublished Core and Client packages for the candidate build only. Local packages let the normal CLI entry point exercise the new code before publication. The installed CLI stays in place. Remove the temporary overrides when the packages are published and referenced by the normal build.

The native macOS ARM64 candidate `0.70.0-dev.0+c3212ce65646795f43d32d8abd100de1324d2d51.dirty` built without warnings using Core `0.9.0-effort.local` and Client `0.30.0-effort.local`. It ran a temporary mission copy from the existing Forge CLI LLM Sample project against the normal ForgeAPI endpoint with signed-in Codex 0.174.0 and `gpt-6.3-astra`.

| Effort | `forge validate` | `forge run` |
|---|---|---|
| `low` | Exit 0 | Exit 0 and `FORGE_EFFORT_OK`. [Completed conversation](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9f92-d064fccf7da8/01c1bd93-2df8-51cb-8dc9-20179cca6aeb) |
| `forge-local-unknown-effort` | Exit 0 | Codex exited unsuccessfully and Forge exited 1 with its existing generic subprocess error. [Failed conversation](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9f92-d064fccf7da8/8196d405-7a47-5981-b27c-2f31f76cebd6) |

The Claude macOS ARM64 candidate `0.70.0-dev.1+9b9a1c2b33495c1ec4e98f7cf976fdffb66eb75d.dirty` built without warnings using Core `0.9.0-effort.claude` and Client `0.30.0-effort.claude`. From the existing sample project, `forge validate` accepted `provider = "cli"`, `cli = "claude"`, `model = "claude-opus-5-5"`, and `effort = "low"`. `forge run` used the signed-in Claude Code 2.1.337 subscription and normal ForgeAPI endpoint. It exited 0 and printed `FORGE_CLAUDE_EFFORT_OK`. [Completed conversation](https://forge.katasec.com/runs/d1c00330-73e8-4beb-9f92-d064fccf7da8/610a53bc-be27-5bf6-8ed5-ff3eb621a180)

## Release sequence

| Step | Done when |
|---|---|
| Core | `0.9.0` published from `d9d2939`. [PR](https://github.com/katasec/forge-mcl/pull/147) · [Publish workflow](https://github.com/katasec/forge-mcl/actions/runs/51904608403) |
| Client | `0.30.0` published from `1aa2335` with published Core `0.9.0`. [PR](https://github.com/katasec/forge-client/pull/41) · [Publish workflow](https://github.com/katasec/forge-client/actions/runs/51904899704) |
| CLI | The verified CLI PR pins published Client `0.30.0` and the standard release workflow publishes the merged revision. |
| Install | The published macOS ARM64 ZIP and checksum match. The complete bundle replaces the current install. `forge --version` matches the release, and both signed-in profiles complete through the default endpoint and existing sample project. |

The intermediate Core merge skips the push-triggered CLI release after the Core PR passes its normal checks. The package workflow still publishes Core from the merged revision. This one-merge exception keeps the old Client from shipping with a parser that accepts effort before the launcher forwards it. The final CLI merge runs the standard push-triggered release. Existing workflow permissions and hosted service boundaries apply throughout.
