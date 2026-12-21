# OpenAI cache accounting

| Decision | Evidence or constraint |
|---|---|
| Scope | Use the existing [cache accounting](anthropic-prompt-cache.md) for the three hosted OpenAI Responses models. Preserve request settings, automatic caching, prompts, model selection, history, tools and non-OpenAI providers. No new configuration. |
| Counts | [OpenAI usage](https://developers.openai.com/api/docs/guides/prompt-caching) includes reads and writes in total input. Count each once. Ordinary input equals total less cached and cache-write tokens. Missing details are zero. Invalid splits must never produce negative charges. Preserve output and total. Apply to standard and streaming responses. |
| Pricing | Use the existing short-context rate table, in USD per million tokens. [Luna](https://developers.openai.com/api/docs/models/gpt-6-luna) uses $0.01 for reads and $0.125 for default writes. [GPT-4o](https://developers.openai.com/api/docs/models/gpt-4o) and [GPT-4o mini](https://developers.openai.com/api/docs/models/gpt-4o-mini) read at $1.25 and $0.075. They have no write premium. Keep existing ordinary, output, compute and fallback prices. Round once per settlement. |
| Ownership and security | ChatClients owns provider translation. Reuse Core counters, Runner.Contracts 0.5.0, the private settlement queue, Billing's rate table and ledger idempotency. No new service boundary, database access, identity, storage, logs of user content or retries. Deploy Billing first so all cache counts have prices. |
| Done when | Verify ordinary and streaming usage, zero and mixed cache data, unchanged Anthropic handling and a single debit after redelivery. Check package and Native AOT builds. Run a small repeated input through the installed CLI, existing project and default ForgeAPI. Verify reported cache counts and a correctly priced debit. No deslop replay. |

Preflight passed with SDK 10.0.403 Release, warnings as errors and 701 MCL, 153 Platform and 140 Runner non-integration tests. Terraform formatting and validation passed.

| Row | Owner | Verification |
|---|---|---|
| 1 | forge-platform · price the existing counters | Pending |
| 2 | forge-mcl · normalize OpenAI usage | Pending |
| 3 | forge-runner · consume the published adapter | Pending |
| 4 | forge-infra · deploy Billing then Runner | Pending |
