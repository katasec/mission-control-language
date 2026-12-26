# Codex discovery replies

One local fix for the signed-in Codex subscription adapter. Return the final answer after built-in resource discovery. A progress message before discovery cannot become the answer.

```mermaid
flowchart LR
  A[Codex exec JSONL] --> B[Client validates turn and discovery pairs]
  B --> C[Last completed agent message after discovery]
  B --> D[Invalid response failure]
```

| Behaviour | Owner and decision |
|---|---|
| Interpret provider stdout | [Client Missions](https://github.com/katasec/forge-client/blob/main/src/ForgeMission.Application/README.md#owns) owns the signed-in adapter. The cross-repo search found one Codex JSONL parser. Reuse `SubscriptionMessages.CodexReply`, its [JsonElement DOM](https://learn.microsoft.com/en-us/dotnet/api/system.text.json.jsonelement.getproperty?view=net-10.0), and `FinalText`. The OpenAI SDK parses a different protocol. |
| #1 Fix and regression test | Accept `item.started` / `item.completed` for `mcp_tool_call`, server `codex`, tools `list_mcp_resources` and `list_mcp_resource_templates`, with empty argument objects. Require matching item ID and tool, in-progress then completed successfully. Track pending IDs per turn so interleaving works. Clear prior text on discovery. Require a later completed agent message and turn completion. Ignore discovery result content. |
| Failure boundary | Reject unknown tools, external servers, targeted calls, failed or unpaired events and stale replies with the existing invalid response failure. Keep the process, cancellation, exit, size, terminal and trailing-data checks. The caller may start a fresh run after a failure. The parser never retries inference. |
| Authority | Local stdout interpretation only. The existing restricted CLI and NoHands boundary enforce authority. No hosted tier, ingress, identity, store, transport or credential change. Reversible by reverting this client patch. A blanket skip would hide execution and unexpected tools. No second parser, library or option is needed. |
| Local verification | Compare the 9 event/item pairs in the saved dotnet-bad-app run4 consolidation diagnostic with a fresh signed-in Codex capture. Replay identical JSONL before and after, run focused xUnit regressions and full gates, then exercise the real subscription adapter. |
| Default path after publication | From the existing Forge CLI LLM Sample project run the released Native AOT CLI with signed-in Codex and normal ForgeAPI. Exercise both discovery calls, observe exit 0, the final answer and completed history. |
| Decision review | The operator designated the dotnet-deslop agent's integrated verification as the acceptance gate before merging. Use the existing checkouts and branches. |
| #2 Client patch | After the local gate, update 0.31.0 to 0.31.1 in forge-client's Application csproj, both version READMEs, verify-client-package.sh and publish-client-package.yml. The package owns the fix. Verify actionlint, the solution gates and the packaged metadata. Merge after the mission agent confirms success and CI passes. Publish the exact merge by tag, verify immutable source identity. |
| #3 CLI dependency | After Client publication, pin Katasec.Forge.Client 0.31.1 in forge-mcl Directory.Packages.props. Verify stable restore, managed tests and native package. Merge with release:patch after CI. Verify the published artifact, signed-in replay and retained history. Failed publication retries the same workflow. Revert the pin in a new patch if necessary. |

## Evidence

| Stage | Result |
|---|---|
| Preflight | Client `e0fbca8`, Release warning-as-error build clean, 140 non-integration tests passed. Local Codex 0.174.0 emitted the same 9 events as the saved trace. Replaying its JSONL threw JsonException at the original parser line 89. |
| Discovery | Sol medium, C# and regression lens. Used csharp-expert, microsoft-docs and code-testing. Identified the stale progress message case. |
| Pre-implementation | Astra high combined independent PASS on ownership, simplicity, style and security. Apply code-simplification, code-review-and-quality and security-and-hardening. Require null error, null start result and an object result on completion for each pair. Clear prior text at both edges. Cover interleaving, targeted and failed calls, mismatches and stale progress. |
| Implementation | Sol high, csharp-expert, microsoft-docs, code-testing and security-and-hardening. The delegation settings here and above are the requested model and effort. Runtime overrides were unobservable. |
| Regression | Both sequential and interleaved cases failed before the patch at line 89. Release build passed with zero warnings. All 46 subscription tests and all 158 non-integration tests passed with the patch, including stale progress, incomplete or mismatched calls, forbidden tools and errors. |
| Local replay | The saved run4 trace records event kinds only. The original consolidation prompt produced a plain answer on retry. Asking Codex 0.174.0 to perform both discovery calls first reproduced all nine event kinds in order. A controlled executable supplied that captured stdout to the local subscription adapter with the saved prompt. The baseline failed with an invalid response. Managed and macOS ARM64 Native AOT harnesses returned all 2,926 characters of the final message exactly. A separate invocation through the signed-in adapter returned `DISCOVERY_COMPLETE_6482`. |
| Check and commit | Astra high PASS on simplicity, code style, ownership and security using the same three review skills. The reviewer counted McCabe 13 for each parser method. Row #1 committed in forge-client as `78b47aa`. |
| Mission verification | The dotnet-deslop agent confirmed [run 7](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/023813e1-75d1-51f3-9baa-1b618ed4fdb9) passed with the local candidate. Sol at medium effort completed both discovery calls in reverse order. All three reviewer reply hashes matched consolidation input and the 4,281-byte Markdown backlog included the four manual cleanup actions. |
| #2 Client metadata | Sol high applied authoring-github-workflows. Astra high passed the plan and diff with the review skills above. Actionlint, package checks and all 158 tests passed. Commit `65accbf` merged in [Client #43](https://github.com/katasec/forge-client/pull/43). |
| #3 CLI dependency | Sol high changed the central package version in `8e532e7`. Astra high passed plan and diff review. Verified [Client 0.31.1](https://github.com/katasec/forge-client/actions/runs/51984216557) from merge `628cc79`. The Release build passed with zero warnings, all 789 non-integration tests passed and the macOS ARM64 Native AOT package verified locally. [CLI #151](https://github.com/katasec/forge-mcl/pull/151) |
