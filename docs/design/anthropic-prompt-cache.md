# Anthropic prompt caching

| Decision | Contract |
|---|---|
| Target | Reduce repeated input cost in agent turns while preserving full tool history. Measure cache reads, writes and ordinary input separately. |
| Provider | Use [Anthropic automatic caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) on Messages requests with tool declarations. Set top-level `cache_control` to `{"type":"ephemeral"}` for the default five minutes. Preserve tool-free requests, prompts, call order, full history, model selection, output limits and every other provider. No local cache or settings. |
| Ownership | Katasec.Anthropic.Models owns the optional wire field. ChatClients controls when to request caching. Core totals separate usage counts once per segment. The internal Runner sends two additive default-zero counts in RunUsage. Billing alone prices and debits each segment once. |
| Meter | Ordinary input excludes cache reads and writes. Keep existing token fields and add `CacheCreationInputTokens` and `CacheReadInputTokens`. Use reported counts only. [Rates per million](https://platform.claude.com/docs/en/about-claude/pricing) for five-minute writes and reads are $5 and $0.20 for Opus 5.5, $1.25 and $0.10 for Haiku 4.5. Round once on the total. Preserve older settlements, compute charges and non-Anthropic rates. Log counts without content. |
| Boundaries | Existing private settlement queue, identities, credential ownership and ledger. No new endpoint, database access, storage or schema. Provider-side temporary reuse of already transmitted content only. No second request on a miss or failure. Keep normal provider errors and settlement idempotency. Roll out Billing before Runner. |
| Evidence required | Test request JSON, usage in ordinary and streaming responses, old and new settlement JSON and pricing. Validate Native AOT, build and non-integration tests. Use normal installed CLI, existing project, default ForgeAPI, real Anthropic tool call and continuation. Observe nonzero cache creation and read counts and matching debit. No full deslop retry as a smoke test. |
| Separate work | Empty expert output and output limits are outside this change. Failed-run recovery remains next. |

## Delivery

Preflight with SDK 10.0.403, Release and warnings as errors passed 37 wire library, 701 MCL, 139 Runner and 149 Platform tests. Terraform formatting and validation passed.

Discovery used csharp-expert, microsoft-docs and dotnet-aot-compat. The managed changes use csharp-refactoring and code-testing. Each check covers code-simplification, code-review-and-quality and security-and-hardening. Default-path acceptance uses run.

| Row | Owner | Verification |
|---|---|---|
| 1 | [Wire field](https://github.com/katasec/oai-server-dotnet/pull/3) · 4d92590 | PASS · zero warnings, 37 tests, [Models 0.2.1](https://github.com/katasec/oai-server-dotnet/actions/runs/50747040154) |
| 2 | [Settlement contract](https://github.com/katasec/forge-runner/pull/42) · d9703a8 | PASS · zero warnings, 140 tests including old JSON, [Contracts 0.5.0](https://github.com/katasec/forge-runner/actions/runs/50747468093) |
| 3 | [Anthropic request and counters](https://github.com/katasec/forge-mcl/pull/131) · b4e9d64 | PASS · zero warnings, 701 tests, [Core 0.5.0](https://github.com/katasec/forge-mcl/actions/runs/50748166629), [ChatClients 0.4.0](https://github.com/katasec/forge-mcl/actions/runs/50748348718) and [four native builds](https://github.com/katasec/forge-mcl/actions/runs/50748155962) |
| 4 | [Meter](https://github.com/katasec/forge-platform/pull/28) · dde5e17 | PASS · zero warnings, 153 tests including Postgres redelivery, [Billing 0.4.0 image](https://github.com/katasec/forge-platform/actions/runs/50748372982) |
| 5 | [Segment counts](https://github.com/katasec/forge-runner/pull/43) · 0bd79b7 | PASS · zero warnings and 140 tests with candidate packages and again with published packages. [Runner 0.29.0 image](https://github.com/katasec/forge-runner/actions/runs/50748884849) |
| 6a | [Billing rollout](https://github.com/katasec/forge-infra/pull/86) · 7f86151 | PASS · single-image plan and [apply](https://github.com/katasec/forge-infra/actions/runs/50749024912). Healthy revision 0000006, 100% traffic |
| 6b | [Runner rollout](https://github.com/katasec/forge-infra/pull/87) · f27895a | PASS · single-image plan and [apply](https://github.com/katasec/forge-infra/actions/runs/50750173816). Healthy revision 0000058, 100% traffic |

## Stable tool result replay

| Decision | Scope |
|---|---|
| Failure | The [11:23 UTC replay](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/9f5e37b8-24e2-5c75-b744-0ff6771bd20a) stopped after 26 Opus segments and 25 Luna reviews. Reads stayed at 9,822 tokens for ten continuations and dropped to zero for the next fifteen. Event 131 confirmed operator cancellation. The balance held at $23.96. |
| Owner | Core restores string-valued tool results to their original CLR strings when reading a validated checkpoint. Both Anthropic and OpenAI replay tests cover the second pause. Other JSON values, function arguments, protected reasoning, checkpoint format, tool order and errors stay intact. |
| Boundaries | No new serialization layer, caching policy, user settings, data store, tier, identity, credential, permissions, logs or billing changes. Keep existing Hands review and server credentials. |
| Done when | Reproduce the mismatch offline and verify stable message bytes after successive checkpoints. Use the published CLI, default ForgeAPI, existing dotnet-deslop project and a separate read-only Opus mission with sequential tool calls. Require a later cache read larger than the initial prompt and covering earlier tool content before a single Phase 1 replay at 223761a. |

Preflight passed with SDK 10.0.403, Release, warnings as errors, 708 MCL and 140 Runner non-integration tests. Terraform formatting and validation passed.

| Row | Scope | Verification |
|---|---|---|
| 1 | [Shared checkpoint fix](https://github.com/katasec/forge-mcl/pull/133) · 5ada152 | PASS · three regression tests failed before and passed after. Zero warnings, 709 tests, [four native builds](https://github.com/katasec/forge-mcl/actions/runs/50857172641) and [Core 0.5.1 published](https://github.com/katasec/forge-mcl/actions/runs/50857994111). |
| 2 | [Runner](https://github.com/katasec/forge-runner/pull/45) · bed0029 | PASS · zero warnings, 140 tests with candidate and published packages. [Runner 0.30.1](https://github.com/katasec/forge-runner/actions/runs/50858789257) passed startup checks on both architectures. |
| 3 | [Runner rollout](https://github.com/katasec/forge-infra/pull/90) · 976741d | PASS · one image changed. [Apply](https://github.com/katasec/forge-infra/actions/runs/50860353870) succeeded. Revision 0000060 healthy, 100% traffic. |

## Live verification

Installed CLI 0.60.0 ran two isolated read-only checks in the existing dotnet-deslop project
on 2026-12-21 with default ForgeAPI, Opus 5.5 and the existing Luna Hands reviewer.
The cache check passed. Each continuation read the previous segment's cache reads
plus writes, including the growing file history.

| Request | Opus reads | New writes | Opus debit in micro-USD |
|---|---:|---:|---:|
| [Second check](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/b61552de-83bd-5521-86d1-afe274a33bd3) · initial | 0 | 3,298 | 18,412 |
| After Util.cs | 3,298 | 6,038 | 32,761 |
| After Record.cs | 9,336 | 5,753 | 32,567 |
| After the denied Languages.cs read | 15,089 | 120 | 9,576 |

The [first check](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/0bb4a2d7-d1e1-562d-80b0-f836ac9d8224)
read 3,168 then 9,215 cached tokens. Hands denied Record.cs in the first check and
Languages.cs in the second. Both stopped before the file count. The approved reads
matched the local first lines. Combined Forge debits were $0.152447 including the reviews.

The [Phase 1 replay](../phases/deslop-replay.md) then reused 17,217,671 of 17,742,134
Opus input tokens. Ordinary input (368 tokens), writes (524,095) and reads cost
$6.065481 at Forge rates, 91.45% below the $70.968536 ordinary input baseline.
This comparison excludes output and compute. The mission ended before consolidation.
