# Anthropic prompt caching

| Decision | Contract |
|---|---|
| Target | Reduce repeated input cost in agent turns. [Deslop replay](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/ddb71b6e-9680-56e5-b921-878d1376b659) used 12,362,787 Opus input tokens and 21,863 output tokens. Savings are estimates until measured. |
| Provider | Use [Anthropic automatic caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) on Messages requests with tool declarations. Set top-level `cache_control` to `{"type":"ephemeral"}` for the default five minutes. Preserve tool-free requests, prompts, call order, full history, model selection, output limits and every other provider. No local cache or settings. |
| Ownership | Katasec.Anthropic.Models owns the optional wire field. ChatClients controls when to request caching. Core totals separate usage counts once per segment. The internal Runner sends two additive default-zero counts in RunUsage. Billing alone prices and debits each segment once. |
| Meter | Ordinary input excludes cache reads and writes. Keep existing token fields and add `CacheCreationInputTokens` and `CacheReadInputTokens`. Use reported counts only. [Rates per million](https://platform.claude.com/docs/en/about-claude/pricing) for five-minute writes and reads are $5 and $0.20 for Opus 5.5, $1.25 and $0.10 for Haiku 4.5. Round once on the total. Preserve older settlements, compute charges and non-Anthropic rates. Log counts without content. |
| Boundaries | Existing private settlement queue, identities, credential ownership and ledger. No new endpoint, database access, storage or schema. Provider-side temporary reuse of already transmitted content only. No second request on a miss or failure. Keep normal provider errors and settlement idempotency. Roll out Billing before Runner. |
| Evidence required | Test request JSON, usage in ordinary and streaming responses, old and new settlement JSON and pricing. Validate Native AOT, build and non-integration tests. Use normal installed CLI, existing project, default ForgeAPI, real Anthropic tool call and continuation. Observe nonzero cache creation and read counts and matching debit. No full deslop retry as a smoke test. |
| Separate work | Empty expert output and output limits are outside this change. Failed-run recovery remains next. |

## Delivery

Preflight with SDK 10.0.403, Release and warnings as errors passed 37 wire library, 701 MCL, 139 Runner and 149 Platform tests. Terraform formatting and validation passed.

| Row | Owner | Verification |
|---|---|---|
| 1 | oai-server-dotnet · optional request field and source-generated serialization | Pending |
| 2 | forge-runner · additive settlement contract | Pending |
| 3 | forge-mcl · enable automatic caching and total provider counts | Pending |
| 4 | forge-platform · price cache usage using the published contract | Pending |
| 5 | forge-runner · consume published packages and settle cache usage | Pending |
| 6 | forge-infra · deliver Billing then Runner through Terraform | Pending |
