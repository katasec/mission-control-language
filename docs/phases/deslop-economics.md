# Deslop economics

**Quality remains open.** The [Forge subscription replay](#forge-subscription-replay) recovered 16/21 with Claude and 17/21 with Codex. Both recovered all three high-priority groups. The best hosted project trial recovered 7/21 for $0.064774. Hosted Terra remains pending.

Compare against the [manual Phase 1 backlog](../playbooks/runs/dotnet-deslop/cs-anything-src/2026-11-28-145026/phase-1-backlog.md) on cs-anything `223761a`. Its table contains 30 work rows in 21 numbered groups, including 6a–f, 7a–d and 10a–b. Exclude deferred items. The [Opus C# result](deslop-replay.md#reviewer-output) cost $2.61 for one reviewer. Keep that separate from full-mission costs.

## Experiments

| ID | Work | Status |
|---|---|---|
| A | Original mission with GPT-6 Luna. Only the provider and model changed in a temporary copy. | [run f3ac2bc3](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/f3ac2bc3-8eb2-523a-8a53-8acec0963dd8) read 43/43 files, then event 385 requested Bash and never reached in-flight. Interrupted after 15m01s. No backlog. $0.097452. |
| A2 | One unchanged retry. | [run abd562d9](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/abd562d9-792f-5829-8874-0ef327715006) cost $0.236159. Each reviewer read 43/43 files. C# returned seven rows and ownership four, both including `Go.Agent`. The CLI exited at 30m04s with `ResponseEnded` during style. Cancelled the stranded turn, confirmed interrupted at event 1037. |
| A recovery | Reuse the two saved tables, rerun the original style expert alone, then feed the three tables to the original consolidation prompt with named inputs. | Style [run c766c093](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/c766c093-91e1-5e3e-910e-59bee948f589) read all 43 files for $0.100955. Merge [run 36b8afae](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/36b8afae-651f-5231-a8e7-6d79e915ba11) cost $0.002655. The recovered report has 34 rows and matched 4/21 groups, including 2/3 high. A2 plus recovery cost $0.339769. This was a manual recovery across three runs. |
| B | Repeat A with GPT-6.1 Terra. | Pending hosted selection. No direct API calls. |
| C | Supply a local evidence file to all three Luna reviewers. | [run eb43bc98](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/eb43bc98-a2d5-54bd-91a7-2d5f716f9191) completed in 92s, $0.058151, 28 rows. Matched 5/21 groups and 2/3 high. |
| C2 | Move the caller map next to the assignment, explicitly trace peer callers, check every file and preserve distinct findings in consolidation. | [run a75e29bc](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/a75e29bc-6b00-563c-889c-f29864881275) completed in 145s, $0.064774, 36 rows. Matched 7/21 groups and 2/3 high. |
| D | Same evidence and reviewer assignments as C, offline Qwen3.5 2B via MLX on M2 Pro with 16 GB. | All three reviewers hit the local test limit of 4,096 tokens in 772s total. The first echoed skill instructions. The others repeated claims 56 and 120 times. No consolidation or provider charge. |
| D2 | Local caller and layout questions on the index alone. | In 48s the model claimed self-calls absent from the map and repeated layout text. No usable review. This test covers only this model and setup. |
| Diff | Two-file slice of `ce5739c..223761a`, Diff.cs and Go.cs, 19 added lines and 7 removed. Supply the full snapshot for caller context. | [run cab0eb3a](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/cab0eb3a-75cb-56db-ada1-d3cf5527c09f) completed in 51s, $0.053745. Identified the shared build wrapper (#9). The other recommendation changes agent output handling and needs separate review. |

## Subscription CLI benchmark

On 2026-12-22 each CLI ran the three C2 reviewers sequentially with matching prompt hashes, then consolidated its own tables. The reference answers stayed out of the prompts. Both used fresh sessions with no observed tool calls. Model defaults differed. One trial per CLI measures coverage of known issues only. Wall times include consolidation and are not comparable with the parallel hosted run.

| Client | Groups | High priority | Time | Billing evidence |
|---|---|---|---|---|
| Claude Code 2.1.337, Opus 5.5 | 17/21 | 2/3 | 14m 25s | Max login. All four calls reported no API key or overage. |
| Codex 0.174.0, GPT-6.3 Astra | 17/21 | 3/3 | 19m 32s | ChatGPT login enforced. CLI credit balance unchanged. |

Both matched 15 groups in common. Codex also matched the AppMode split and the full dead-code and visibility group. Opus also distinguished the two Escape helpers and the private field conventions. Neither report met the 19-group target alone. See the line-by-line comparison in `~/forge-projects/dotnet-deslop/findings/dotnet-deslop/cs-anything/2026-12-22-103838-326-cli/comparison.md`.

## Forge subscription replay

Both installed CLI profiles completed the C2 mission on 2026-12-22. [Delivery and verification](local-cli-execution.md) cover the shared client, Host and Runner.

| Result | Manual groups | High priority | Elapsed | Forge compute |
|---|---:|---:|---:|---:|
| [Claude Code, Opus 5.5](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/fa64eb10-c10e-5642-91a0-924afa1f92ae) | 16/21 | 3/3 | 11m 18s | $0.000023 |
| [Codex, GPT-6.3 Astra](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/d11dc7b0-651f-593d-8401-058d128fd4b8) | 17/21 | 3/3 | 24m 21s | $0.000040 |

All three system prompts matched the standalone reviewer inputs exactly for each CLI. Forge also passed the original 780-character user message. Each model consolidated its own tables. Each final report matched the stored answer plus a newline. Both found the shared agent launcher, AppMode workflow split and Converter split. Neither recovered all the command-line defaults, unused members and visibility changes, or documentation inconsistencies. Partial matches are excluded. The two completed reports together cover 18/21.

The initial subscription trials ran concurrently. The completed Codex trial ran alone after the stream fixes. Each used one local CLI at a time. These timings include different levels of concurrency. The five Forge settlements per successful run exclude provider subscriptions and any overages. Two interrupted Codex attempts cost another $0.000042 in compute. Their completed reviewer calls needed repeating.

See `~/forge-projects/dotnet-deslop/findings/dotnet-deslop/cs-anything/2026-12-22-195500-968-forge-cli/comparison.md` for the line-by-line scores. The next quality check is the three shared gaps, with the original 19/21 threshold.

## Interpretation

| Manual group | A recovery rows | C report rows | C2 report rows |
|---|---|---|---|
| 1, split utility owners | 5–9 | 20–24 | 4–8 |
| 2, separate Driver and Batch | 1, Batch only | 18–19 | 9–10 |
| 3, separate Values | 10 | 17 | 12 |
| 5, shared agent process | 3 | Miss | 1, all three cross-file calls cited |
| 6, separate AppMode workflows | Miss | 12–16 | Miss. Moving two helpers leaves the combined workflows in place. |
| 7, split Converter responsibilities | 11–12, 23–25 | 5–11 | 13–18 |
| 9, shared project build | Miss | Miss | 2 |
| 10, command builders and status logic | 29, builders only | 28, builders only | 21, builders only |
| 18, unused imports | Miss | Miss | 36 |

All three reports missed groups 4, 8, 11–17 and 19–21. Group 10 is partial and excluded, as is group 2 for A recovery. The targets measure problem identification. They do not assess severity agreement, correctness of every new suggestion or completeness of every proposed extraction. C2 assigns medium severity to the agent-process issue. Differences between single trials cannot establish causality.

## Spend and artifacts

The Forge ledger recorded $0.613891 across all seven hosted attempts from 03:00:55 to 04:11:14 UTC. This includes the interrupted attempts. The first attempt lost $0.097452 and produced no table. A2 saved two tables but required repeating style work. No benchmark request remained queued at the final check. Local compute, engineering time and provider invoices are outside this total.

The local results live under `~/forge-projects/dotnet-deslop/findings/dotnet-deslop/cs-anything/` with the date prefix `2026-12-22-`. C, C2 and Diff each have a validated `replay/` mission and snapshot. The original project and mission are unchanged.

| Trial | Time suffix and result |
|---|---|
| A and A2 | `083056-526/A-forge.log`, `085651-280/CSharpIdiom.md`, `085651-280/OwnershipReview.md` |
| Recovery | `092822-802/CodeStyleReview.md`, `094049-589/Combine-report.md` |
| C | `084609-548/C-report.md`, `map.txt`, `diagnostics.txt`, `candidates.txt` |
| C2 | `084913-550/C2-report.md` |
| Diff | `084808-479/Diff-report.md` |
| D and D2 | `083646-228/D-local.log`, `083646-228/D2.log` |

## Method

- On 2026-12-22 the installed CLI 0.60.0 used the existing dotnet-deslop project, ordinary login and default ForgeAPI. The fixture used forge-mcl `e72aa58`, cs-anything `223761a`, the original project request, original skills and the same Hands review. Charges are timed Forge ledger debits including compute, not provider invoices.
- Build a temporary Git archive of the pinned project with SDK 10.0.403 and generated sources. The Release build passed with zero warnings. Roslyn resolved 71 type declarations and 660 cross-file invocations to 129 targets across 29 C# files. The index excludes dynamic and test calls. It cannot establish dead code alone.
- Number the 43 scoped files, four test files, project metadata, supporting documents and four review references. C passes the 470,038-byte snapshot and index with `--input evidence=@file` to the three assignments, then consolidates. Reviewers use supplied evidence instead of repeating reads. C, C2 and Diff each completed with zero Hands requests. The reference backlog was excluded.
- A separate offline check found 11 IDE1006 naming diagnostics, 14 CS8019 unused imports and three static methods without observed callers. These are candidates to verify. No extra credit was assigned to C or C2 for this check.
- For D, reuse the common evidence prefix in memory, start each reviewer from an independent copy and disable tools. MLX peaked at 11.45 GB. The test used the existing cached model `unsloth/Qwen3.5-2B` at `fffbc0d8` with thinking disabled.

## Model selection

The [hosted contract](https://github.com/katasec/forge-conversations/blob/main/src/ForgeMission.Conversations.Contracts/MissionHandsContracts.cs) lists individual models. Host and Runner both check that list. [Runner](https://github.com/katasec/forge-runner/blob/16f79d7/src/ForgeMission.Runner/Conversations/AzureServiceBusMissionCommandConsumer.cs) already takes the requested model from the package and the credentials and endpoint from the configured provider. [Billing](https://github.com/katasec/forge-platform/blob/main/src/ForgeMission.Billing/CostMeter.cs) separately hardcodes model rates and uses a fallback for unknown names.

For B, the proposed design keeps the model choice in `forge.toml`. For existing compatible providers, use server-owned configuration for pricing and eligibility. Validate before spending and keep credentials, endpoint and settlement server-side. No change to those contracts in this benchmark.

## Acceptance

| Measure | Target |
|---|---|
| Full Phase 1 | Under $1 including Hands and consolidation. |
| Routine diff | Under $0.10. Report separately from project scope. |
| High severity | Recover all three high-severity groups, shared agent launch (#5), AppMode responsibilities (#6) and Converter responsibilities (#7). |
| Overall | Recover at least 19 of 21 numbered groups in the final report. Count the underlying problem once when the same defect and code are identified. Record partial matches separately. Do not give extra credit for duplicates. |
| Failed runs | Near-zero lost spend. Track failed attempts separately. |

Run hosted tests serially with the installed CLI, normal login and default ForgeAPI from the existing dotnet-deslop project. Keep the pinned checkout, original request, Hands authorization and skills. Save reports and logs under `findings/dotnet-deslop/cs-anything/<timestamp>/`. Measure actual charges, elapsed time, coverage and final findings. Keep the reference backlog out of model inputs.

The initial benchmark used existing interfaces. The subsequent subscription integration is recorded separately. Direct CLI tests and runs through Forge have separate results.
