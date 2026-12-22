# Local CLI execution

**Next** — resolve [account credit policy](#open-before-dispatch-implementation) before enabling inference. Continue [forge-mcl #138](https://github.com/katasec/forge-mcl/pull/138) on `adeen/subscription-cli`. The released CLI still performs hosted inference.

Preflight on clean merged main passed with zero warnings and 1,382 non-integration tests across forge-mcl `080f089` (714), forge-client `f5b0b0e` (147), forge-conversations `153a830` (381) and forge-runner `83244d3` (140).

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

## Implementation on `adeen/subscription-cli`

| Row | Branch evidence | Remaining |
|---|---|---|
| 1. First-use settings | [7d465b8](https://github.com/katasec/forge-mcl/commit/7d465b8e0694f2a3bd9a1b47e4485a82c096dbe0) used `csharp-refactoring` and `code-testing`. All 718 tests passed, including 19 config cases. Build and Native AOT publish had zero warnings. Simplicity, quality and security reviews passed. Native macOS ARM64 `forge --help` in a clean test home wrote Claude Opus 5.5 and preserved Codex and hosted selections byte for byte. | Branch evidence only. Keep in draft until the run path consumes the setting. Verify on the installed product. |

The CLI owns the existing atomic settings writer. Its error names an unwritable file and exits before dispatch. The user can restore write access and retry. Preserve existing profiles even if incomplete. Validate them at run selection. Never accept a mission, appsettings or environment override.

## Integration design review

| Boundary | Owner and verification |
|---|---|
| Identity and routing | The existing platform key authenticates to ForgeAPI (tier 1). Conversation Host (tier 2) owns the conversation, launch, claim, cancellation and history. Its private Service Bus commands and body store (tier 3) retain their current identities and access. No public ingress, role, store or cross-context data access changes. |
| Model execution | Runner (tier 2) renders the prompt from the validated package. The client invokes only the provider and model authorized by its machine settings for the matching run. The provider CLI owns sign-in and sends the text to its provider. No subscription secrets in Forge, mission files, child arguments or events. |
| Settlement | Runner reports only its own elapsed compute for CLI segments with zero model and cache tokens. Billing retains its existing ledger and rates. Verify zero hosted provider calls and compare the settled amount with elapsed compute, excluding client wait time. |
| Trust | These are Type 1 boundaries. Never accept an agent tool name, a mission profile or a reattached launch alone as authority to invoke a local model. Verify replay rejection, cancellation, forged arguments, downloaded packages and a project with no workspace folders. |

### Dependencies identified during discovery

| Owner | Required change and observation |
|---|---|
| Core | Reuse `DurableMissionPackageValidator.ResolveSelection` and its existing hash. Pin a single machine selection for LLM missions and preserve code-only runs. Reuse `DirectExpertRunner` message rendering and result parsing. Serialize pausable parallel branches. `PipelineRunner.AdvanceReplay` must handle the non-agent consolidation step. Expect four real outputs, one start and completion each, no empty completions or repeated inference. |
| Contracts and Host | Distinguish a client inference request from every model-selected tool. Validate the pin and the work type together at admission and resume. Keep the correlated request, durable claim and result protocol. Arguments, reply and continuation each have a 4 MiB body budget. A limit error must end the run visibly. |
| Runner | Bind the client selection before constructing any provider client. Use the existing outbox, checkpoint and resumed step log. Never treat a failed inference as text passed to the next step. |
| Client | Bind the locally selected package before attaching. Require the matching launch, request, turn and winning claim. Keep all workspace operations under the existing relevance check and capability policy. Reuse Core's bounded `ChildProcess.ExchangeAsync` outside Bob with a clean environment, trusted executable, fixed arguments, isolated directory, stdin only and kill-on-cancellation. |
| CLI | Validate the profile from the machine file alone. Prove JSON selection, first-run behavior and errors in the real process. Explicit hosted selection keeps the mission's provider settings. |

### Open before dispatch implementation

**Billing decision pending** — Forge can exclude API keys and stop when the CLI reports a limit. Claude and Codex can spend separate subscription credits automatically before reporting a limit. Should Forge respect the CLI account’s own credit settings? The alternative requires blocking execution whenever included usage cannot be verified. See [Claude usage credits](https://support.claude.com/en/articles/12429409-manage-usage-credits-for-paid-claude-plans) and [Codex credits](https://help.openai.com/en/articles/12642688-chatgpt-rate-card-for-plus-pro-and-business). Neither choice authorizes Forge to fall back to API keys or hosted models.

**Isolation check** — Claude Code 2.1.337 `--safe-mode` retains administrator-managed hooks. Codex 0.174.0 `--ignore-user-config` skips user TOML only. Verify confinement before invocation. The benchmark observed no tool calls and cannot prove enforcement.

## Design checks

- Apply [security architecture](../design/security-architecture.md) and [engineering philosophy](../design/engineering-philosophy.md) to the selected path before handoff. Ownership of data, admission, cancellation and billing are Type 1 decisions. An installed CLI runs on the user's computer and still sends prompts to the provider.
- Keep the existing [Hands policy](../design/how-conversations-work.md). A model invocation must not become a generic Bash command. The existing Hands relevance judge itself calls hosted Luna. Any design requiring that call must account for the charge. Verify native tools, hooks, plugins and automatic context cannot bypass Hands.
- Reuse the existing interpreter and provider selection. Preserve one model per run. Reject unknown execution settings before dispatch. Keep local inference out of hosted token billing. Verify provider integration conditions before distribution.

## Done when

From the existing dotnet-deslop project, use the installed CLI on the [default path](../design/default-path-acceptance.md). Verify first-run profile creation and Claude inference, switch to Codex in JSON and repeat with the same pinned C2 inputs. Check subscription authentication, no paid fallback, tool isolation, cancellation, output, history and billing. Verify explicit hosted selection still honors the mission profile. Record tests, independent reviews, published versions and live observations. Score the reports separately against the 21 manual groups.
