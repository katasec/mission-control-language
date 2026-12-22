# Local CLI execution

**Next** — verify the clean merged baseline, then map the hosted continuation and client execution boundaries for the CLI integration. The machine profile is agreed. The released CLI still performs hosted inference.

## Dependency repair verified on 2026-12-22

Preflight stopped on NU1903 in three consumers. The [CLI patch](https://github.com/katasec/forge-mcl/pull/136) changed source, while previously published Core packages still required YamlDotNet 18.0.0. The [private release](https://github.com/katasec/forge-mcl/actions/runs/50989615770) published Core 0.5.2 from `080f089`. Its downloaded manifest and all three normal restores resolved YamlDotNet 18.1.2. This repair covers package consumption only. No service deployment.

| Row | Merged change | Verification with zero warnings | Independent review |
|---|---|---|---|
| 1 | [Core 428f698](https://github.com/katasec/forge-mcl/pull/137) | 714 tests, four native targets, Core and ChatClients package checks | PASS |
| 2 | [Client 148bb46](https://github.com/katasec/forge-client/pull/35) | 147 tests and both Client and Hands package checks | PASS |
| 3 | [Host d874bff](https://github.com/katasec/forge-conversations/pull/40) | 381 tests with Docker and Azurite | PASS |
| 4 | [Runner 805bf4a](https://github.com/katasec/forge-runner/pull/48) | 140 tests and package CI | PASS |

Discovery used `csharp-expert`, `microsoft-docs` and `msbuild`. Packaging work used the .NET upgrade guidance, `dotnet-aot-compat`, `authoring-github-workflows` and `code-testing` where applicable. Each row passed `code-simplification`, `code-review-and-quality` and `security-and-hardening`. Default-path acceptance for the plan edits is N/A.

## Scope

Use the existing `forge run` command and expert prompts with a signed-in Claude Code or Codex CLI. Start with the tool-free, supplied-evidence workflow from the [subscription benchmark](deslop-economics.md#subscription-cli-benchmark). Default to CLI inference and retain explicit hosted inference. Keep subscription credentials in the original client. Stop on missing subscription authentication, failure or exhaustion without falling back to a provider API key.

## Execution boundary

The operator selected hosted orchestration and run history. Keep the existing ForgeAPI, Conversation Host, Runner and billing path. Forge sees mission inputs and outputs. Bill normal hosted compute. Only model inference moves to the signed-in CLI on the user's machine. The provider still receives prompts. No second interpreter or offline mission mode.

## Machine-wide selection

The user's `~/.forge/config.json` chooses inference for every mission, including downloaded missions. At first use, write the Claude Opus 5.5 profile if `localCli` is absent. Preserve unrelated settings and any explicit selection. Reject malformed settings. A mission cannot choose a local executable, supply flags or override this preference.

| Selection | JSON in the machine configuration |
|---|---|
| Default Claude Code | `{"localCli":{"provider":"claude","model":"claude-opus-5-5"}}` |
| Codex example | `{"localCli":{"provider":"codex","model":"gpt-6.3-astra"}}` |
| Hosted models from the mission's `forge.toml` | `{"localCli":{"provider":"hosted"}}` |

Use JSON alone for now. The one-time [forge configure command](../backlog.md) is deferred.

## Design checks

- Apply [security architecture](../design/security-architecture.md) and [engineering philosophy](../design/engineering-philosophy.md) to the selected path before handoff. Ownership of data, admission, cancellation and billing are Type 1 decisions. An installed CLI runs on the user's computer and still sends prompts to the provider.
- Keep the existing [Hands policy](../design/how-conversations-work.md). A model invocation must not become a generic Bash command. The existing Hands relevance judge itself calls hosted Luna. Any design requiring that call must account for the charge. Verify native tools, hooks, plugins and automatic context cannot bypass Hands.
- Reuse the existing interpreter and provider selection. Preserve one model per run. Reject unknown execution settings before dispatch. Keep local inference out of hosted token billing. Verify provider integration conditions before distribution.

## Done when

From the existing dotnet-deslop project, use the installed CLI on the [default path](../design/default-path-acceptance.md). Verify first-run profile creation and Claude inference, switch to Codex in JSON and repeat with the same pinned C2 inputs. Check subscription authentication, no paid fallback, tool isolation, cancellation, output, history and billing. Verify explicit hosted selection still honors the mission profile. Record tests, independent reviews, published versions and live observations. Score the reports separately against the 21 manual groups.
