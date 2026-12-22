# Local CLI execution

**Preflight stopped.** The CLI source passed. The separately published Core package still blocks the client, Conversation Host and Runner. See the [dependency repair](../backlog.md) before implementing the feature.

The YamlDotNet 18.1.2 fix passed independent review in [forge-mcl #136](https://github.com/katasec/forge-mcl/pull/136). Merged main `0bfa3a6` passed the warning-as-error build and 714 non-integration tests. [CI](https://github.com/katasec/forge-mcl/actions/runs/50985014013) passed all four native targets. The checksum-verified [v0.65.1](https://github.com/katasec/forge-mcl/releases/tag/v0.65.1) macOS ARM64 CLI validated `missions/text-quality-demo`.

## Scope

Use the existing `forge run` command and expert prompts with a signed-in Claude Code or Codex CLI. Start with the tool-free, supplied-evidence workflow from the [subscription benchmark](deslop-economics.md#subscription-cli-benchmark). Preserve the hosted default. Keep subscription credentials in the original client. Stop on missing subscription authentication, failure or exhaustion without falling back to a provider API key.

## Execution boundary

The operator selected hosted orchestration and run history. Keep the existing ForgeAPI, Conversation Host, Runner and billing path. Forge sees mission inputs and outputs. Bill normal hosted compute. Only model inference moves to the signed-in CLI on the user's machine. The provider still receives prompts. No second interpreter or offline mission mode.

## Decision required before implementation

| Boundary | Open question |
|---|---|
| Authority | What user-controlled setting or confirmation authorizes the selected CLI? Mission content, including a downloaded package, cannot itself grant access to subscription usage. |

## Design checks

- Apply [security architecture](../design/security-architecture.md) and [engineering philosophy](../design/engineering-philosophy.md) to the selected path before handoff. Ownership of data, admission, cancellation and billing are Type 1 decisions. An installed CLI runs on the user's computer and still sends prompts to the provider.
- Keep the existing [Hands policy](../design/how-conversations-work.md). A model invocation must not become a generic Bash command. The existing Hands relevance judge itself calls hosted Luna. Any design requiring that call must account for the charge. Verify native tools, hooks, plugins and automatic context cannot bypass Hands.
- Reuse the existing interpreter and provider selection. Preserve one model per run. Reject unknown execution settings before dispatch. Keep local inference out of hosted token billing. Verify provider integration conditions before distribution.

## Done when

The installed CLI on the [default path](../design/default-path-acceptance.md) still passes hosted acceptance. From the existing dotnet-deslop project, demonstrate both explicit local selections using the pinned C2 inputs, verify subscription authentication, no paid fallback, tool isolation, cancellation, output and the agreed history and billing behavior. Record the tests, independent reviews, published versions and live observations. Score the reports separately against the 21 manual groups.
