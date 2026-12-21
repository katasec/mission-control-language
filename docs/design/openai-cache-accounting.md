# OpenAI cache accounting

| Decision | Evidence or constraint |
|---|---|
| Scope | Use the existing [cache accounting](../phases/anthropic-prompt-cache.md) for the three hosted OpenAI Responses models. Preserve request settings, automatic caching, prompts, model selection, history, tools and non-OpenAI providers. No new configuration. |
| Counts | [OpenAI usage](https://developers.openai.com/api/docs/guides/prompt-caching) includes reads and writes in total input. ChatClients subtracts both once from the input count on ordinary and streaming responses. Missing details count as zero. If either count is negative or their sum exceeds the input count, bill only the nonnegative ordinary input total. Preserve output and total. |
| Pricing | Use the existing short-context rate table, in USD per million tokens. [Luna](https://developers.openai.com/api/docs/models/gpt-6-luna) uses $0.01 for reads and $0.125 for default writes. [GPT-4o](https://developers.openai.com/api/docs/models/gpt-4o) and [GPT-4o mini](https://developers.openai.com/api/docs/models/gpt-4o-mini) read at $1.25 and $0.075. They have no write premium. Keep existing ordinary, output, compute and fallback prices. Round once per settlement. |
| Ownership and security | ChatClients owns provider translation. Reuse Core counters, Runner.Contracts 0.5.0, the private settlement queue, Billing's rate table and ledger idempotency. No new service boundary, database access, identity, storage, logs of user content or retries. Deploy Billing first so all cache counts have prices. |

## Verification

Preflight passed with SDK 10.0.403 Release, warnings as errors and 701 MCL, 153 Platform and 140 Runner non-integration tests. Terraform formatting and validation passed.

Discovery used csharp-expert, microsoft-docs and dotnet-aot-compat. Managed code changes used csharp-refactoring and code-testing. Each review covers code-simplification, code-review-and-quality and security-and-hardening.

| Row | Owner | Verification |
|---|---|---|
| 1 | [Billing rates](https://github.com/katasec/forge-platform/pull/29) · 21b4e35 | PASS · zero warnings, 156 tests. PostgreSQL redelivery debited 465 micro-USD once. [Billing 0.5.0 image](https://github.com/katasec/forge-platform/actions/runs/50753593649). |
| 2 | [OpenAI usage](https://github.com/katasec/forge-mcl/pull/132) · 877408b | PASS · zero warnings, 708 tests, [four native builds](https://github.com/katasec/forge-mcl/actions/runs/50753825499) and [ChatClients 0.5.0](https://github.com/katasec/forge-mcl/actions/runs/50754284806). |
| 3 | [Runner](https://github.com/katasec/forge-runner/pull/44) · 72d5d75 | PASS · zero warnings and 140 tests each with candidate and published packages. [Runner 0.30.0 image](https://github.com/katasec/forge-runner/actions/runs/50754796634). |
| 4a | [Billing rollout](https://github.com/katasec/forge-infra/pull/88) · c0d4fe9 | PASS · single-image plan and [apply](https://github.com/katasec/forge-infra/actions/runs/50754525191). Healthy revision 0000007, 100% traffic. |
| 4b | [Runner rollout](https://github.com/katasec/forge-infra/pull/89) · 2599a4d | PASS · single-image plan and [apply](https://github.com/katasec/forge-infra/actions/runs/50756076654). Healthy revision 0000059, 100% traffic. |

## Live verification

On 2026-12-21, installed CLI 0.60.0 ran the same tool-free `ReviewRequest` twice through
the default ForgeAPI in the existing `dotnet-deslop` project. Both Luna calls returned
`relevant`. No file read or full deslop mission ran. The project manifest hash stayed unchanged.

Billing revision 0000007 logged one debit per settlement from Runner revision 0000059.
Amounts below are micro-USD. Compute costs 15 per second. Billing rounds up once after
adding input, output and compute.

| Run (UTC) | Ordinary | Written | Read | Output | Seconds | Input cost | Debit |
|---|---:|---:|---:|---:|---:|---:|---:|
| [08:03:25](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/34136b50-ba5f-5e69-b71d-db89e5567c13) | 3 | 1,168 | 0 | 108 | 4.65 | 146.30 | 271 |
| [08:03:36](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/73230738-956c-503f-990e-eda4337f999e) | 3 | 0 | 1,168 | 118 | 5.39 | 11.98 | 152 |

At the ordinary rate, 1,171 input tokens cost 117.10 micro-USD per request.
The repeat saved 89.8% on input. Including the initial write premium, the two inputs
cost 158.28 instead of 234.20 micro-USD, a 32.4% saving. Output and compute differed
between calls and are excluded from those percentages.
