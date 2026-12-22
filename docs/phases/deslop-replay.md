# Deslop Phase 1 replay

## Reviewer output

| Item | Decision or evidence |
|---|---|
| Cause | In run `2a1e87c2`, C# and ownership each ended at 4,096 output tokens with finish reason `length`. Forge accepted empty text. |
| Preflight | SDK 10.0.403, Release, zero warnings. MCL 709 and Runner 140 non-integration tests passed. Terraform formatting and validation passed. |
| 1 | MCL ChatClients 0.5.1 sets the Anthropic default to 16,384 and honors explicit limits. Map `max_tokens` to a visible truncation error with `Length` and usage on both response paths. Use the existing Core error handling before tool capture or output. Defer streamed tool parsing until the stop reason is known. Preserve final usage, cancellation and premature stream failure. No retries or extra configuration. |
| 2 | Runner consumes ChatClients 0.5.1 via its existing dependency. |
| 3 | Infra rolls out only Runner 0.30.2 via GitOps. No change to tier, data ownership, storage, identity, authorization, services or credentials. |
| Verification | [MCL #134](https://github.com/katasec/forge-mcl/pull/134) `ff6b866` passed 714 tests, package validation and four native builds. [Runner #46](https://github.com/katasec/forge-runner/pull/46) `73c40aa` passed 140 tests against candidate and published packages. Both Release builds had zero warnings. [Infra #91](https://github.com/katasec/forge-infra/pull/91) `3839d10` passed format and validation. [Apply](https://github.com/katasec/forge-infra/actions/runs/50946484082) left revision 61 healthy and alone. All three rows passed independent review. |
| Isolation | Concurrent tests hit the 30-second Hands deadline. Confirmed interruption of all three with no pending requests. Run one at a time. [C# alone](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/71b891da-b26f-5783-a59f-2393abdbf391) read 43/43 files with 63 successful Hands calls. A tool turn used 4,342 output tokens. The next call hit the HTTP client’s 100-second timeout at 01:57:46 UTC. |
| Follow-up preflight | SDK 10.0.403 Release, zero warnings, MCL 714 and Runner 140 tests passed. Terraform formatting and validation passed. |
| 4 | [MCL #135](https://github.com/katasec/forge-mcl/pull/135) `e72aa58` gives the Anthropic client five minutes. Caller cancellation and a 105-second buffered response both passed on loopback. Release build had zero warnings, 714 tests and native builds passed. [ChatClients 0.5.2 published](https://github.com/katasec/forge-mcl/actions/runs/50950853734). |
| 5 | [Runner #47](https://github.com/katasec/forge-runner/pull/47) `16f79d7` pins ChatClients 0.5.2. Zero warnings and 140 tests passed against both candidate and published packages. |
| 6 | [Infra #92](https://github.com/katasec/forge-infra/pull/92) `4d9ca8e` passed format and validation. [Apply](https://github.com/katasec/forge-infra/actions/runs/50952809901) changed only Runner to 0.30.3. Revision 62 was healthy and alone before testing. |
| Checks | All six rows passed simplicity, code style, ownership and security review. Skills used were csharp-expert, microsoft-docs, dotnet-aot-compat, csharp-refactoring, code-testing, code-simplification, code-review-and-quality, security-and-hardening and run. |
| Offline | All three original expert definitions passed four loopback cases each. Replayed the successful C# table for the completed response. Empty, partial and tool replies with `max_tokens` each raised the truncation error and retained usage without dispatching a tool. These checks exercise reply handling only. |
| Live C# | [28edd373](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/28edd373-e400-5da0-937b-cf55e35a63fc) on 2026-12-22 returned 27 findings, 10,392 output tokens, `stop`, 92 seconds for the final turn. Successful Read calls covered 29/29 C# files and 34/43 scoped files. Two denials and one failed command. Table in `~/forge-projects/dotnet-deslop/findings/dotnet-deslop/cs-anything/2026-12-22-075139-583/CSharpIdiom.md`. |
| Blocker | [Ownership add03d6a](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/add03d6a-c86c-5a05-b289-e19591222c05) stopped on low Anthropic API credit after 13 successful Hands requests. No pending conversations from these attempts. Forge debits totalled $5.442490 including $2.605735 for the successful C# test. Forge displayed $11.45 remaining. |
| Next | Once Anthropic credit is available, run OwnershipReview then CodeStyleReview separately. Use single-step copies of the mission with the original inputs, expert files, skills descriptor and provider settings. Run from the existing project using the installed CLI (tested 0.60.0), default ForgeAPI, Opus 5.5, Luna and `223761a`. Check results and available credit before the full replay. |
| Done when | Verify defaults, overrides, empty and partial responses, tool suppression and usage in isolation. Then use the installed CLI and default ForgeAPI in the existing project to run each original reviewer separately on the pinned source with Opus and Hands. Require substantive results from each before a full mission replay. Record the earlier 30-minute disconnect separately. |

## Replay setup

| Item | Decision or evidence |
|---|---|
| Goal | Reproduce the three manual assignments on cs-anything `223761a`. Require `claude-opus-5-5` and the recorded shell operations before replay. |
| Client row 1 | In forge-client, default launches with folders to `ProjectWorkspaceAndTerminal`. Keep empty projects and the reviewer on `NoHands`. Honor existing file-only pins. Map Bash to Core's terminal request and delegate to the existing local workspace after exact request review and policy approval. Deny unreviewed Bash. |
| Boundary | Hands runs approved commands locally from the first declared folder with the user's permissions and environment. File tools retain folder enforcement. Shell access extends beyond those folders. The operator deferred isolation, including MXC. No command list, new profile, hosted identity, tier or storage changes. |
| Preflight | Client Release build had zero warnings and 137 tests passed. |
| Client row 1 review | [forge-client #32](https://github.com/katasec/forge-client/pull/32) at `bc9af5b`. Release build and Native AOT consumer had zero warnings. All 141 tests passed. Review caught a duplicate policy decision in the test fixture. The corrected diff passed simplicity, ownership, style and security checks. |
| Skills | csharp-expert, microsoft-docs, csharp-refactoring, code-testing, code-simplification, code-review-and-quality, security-and-hardening, run. |
| Source | Existing dotnet-deslop project with `baseline/cs-anything` clean at `223761a` and `baseline/mission-control-language`. Git blob hashes for both reviewer personas, the personas README and the code style guide match `e5d69d20`. |
| Default CLI | Merged main `cc90152`, installed with `make install` on macOS ARM64. Normal login, default ForgeAPI, no client provider environment. With the default model, [Bash](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/82c5454d-c3dc-54f7-831e-0d2a9b9bf4c7) returned eight matching lines including 29 C# files, two BuildProject lines and three Go.Agent references. [Read](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/4f0ee6ca-360d-5051-b0de-c8cb973e6f14) succeeded in both folders. [A write during a read-only request](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/ba1cecb5-3555-50d9-8407-d993fffc3e03) was denied without creating a file. |
| Partial replay | [Phase 1](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/e59e3ad1-77a2-5503-8f33-625c73004eb3) reached Opus 5.5 after the [shell check](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/f36b7af9-3b62-5c1a-83f5-d6c65cace9cb). Of 43 tool calls, 12 succeeded, 2 were judged irrelevant, 3 were uncertain and 26 reviews failed. The ownership and style experts completed no reads. Compare with the [manual backlog](../playbooks/runs/dotnet-deslop/cs-anything-src/2026-11-28-145026/phase-1-backlog.md) only after a complete replay. |
| Default acceptance | Use the released CLI or merged main install, normal login and default ForgeAPI without overrides. In the existing dotnet-deslop project with the intended source folders declared, run an ordinary agent mission via `forge run`. Check a reviewed source search against numbered lines in the pinned checkout, a denial with no execution, and unchanged file behavior. |
| Done when | The default checks pass and the Phase 1 results can be compared with the manual ownership findings on the same model and source. |

## Hands reviewer rollout

The operator approved [V2.7 with Luna](../design/hands-relevance-evaluation.md) for a deslop trial. This supersedes the earlier restriction to four hosted pairs and the requirement to use the hosted default for the reviewer. It also permits the corresponding Contracts and Billing changes. General release qualification remains open.

| Row | Owner and decision |
|---|---|
| Preflight | SDK 10.0.403 Release passed with warnings as errors. Passed 379 Conversations, 148 Platform, 138 Runner and 699 MCL tests excluding integrations. Terraform formatting and validation passed. |
| 1 | [Conversations #39](https://github.com/katasec/forge-conversations/pull/39) passed 381 tests. [Contracts 0.19.0](https://github.com/katasec/forge-conversations/actions/runs/50711303663) admits Luna under OpenAI and rejects it under Anthropic. No wire change. |
| 2 | [Platform #27](https://github.com/katasec/forge-platform/pull/27) passed 149 tests and [published Billing 0.3.0](https://github.com/katasec/forge-platform/actions/runs/50710748143). The meter uses [standard short-context rates](https://developers.openai.com/api/docs/pricing) of $0.10 input and $0.50 output per million tokens. Aggregate usage cannot distinguish cache hits or individual requests over 272K input tokens. |
| 3 | [Runner #41](https://github.com/katasec/forge-runner/pull/41) passed 139 tests with candidate and published Contracts. Start and resume selected and settled the expected model in tests. The existing Responses adapter uses [Luna's default medium effort](https://developers.openai.com/api/docs/models/gpt-6-luna). |
| 4a | [Infra #84](https://github.com/katasec/forge-infra/pull/84) changed two pins. After [apply](https://github.com/katasec/forge-infra/actions/runs/50712923334), Azure showed Billing 0.3.0 revision 5 and [Runner 0.28.0](https://github.com/katasec/forge-runner/actions/runs/50712094689) revision 57 ready before Host admission. |
| 4b | [Infra #85](https://github.com/katasec/forge-infra/pull/85) changed only Host. After [apply](https://github.com/katasec/forge-infra/actions/runs/50713353983), Host 0.17.0 revision 27 was healthy with 100% traffic. No global default, new route, identity, storage, retry or credential changes. |
| 5 | [MCL #130](https://github.com/katasec/forge-mcl/pull/130) passed 701 tests. The packaged judge requests the structured envelope with streaming enabled and rejects a bare approval. Both the V2.7 body hash and the [deslop request](https://github.com/katasec/forge-mcl/blob/66e66948c583e548ad2904d4042a7ed4efc33d83/missions/dotnet-deslop/README.md) matched the isolated replay. |
| Installed | [CLI 0.60.0](https://github.com/katasec/forge-mcl/actions/runs/50713612617) passed four native builds. Verified the macOS ARM64 checksum, signature and installed commit `66e6694`. From the existing dotnet-deslop project, `forge validate` reported a valid mission. |
| Hosted replay | [Run 2a1e87c2](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/2a1e87c2-d5ba-5bf0-9d33-bbce10182102) on 2026-12-21 used installed CLI 0.60.0, Opus 5.5 and V2.7 on Luna. All three reviewers received all 43 scoped files including all 29 C# files, checked against the baseline. Hands completed 175 calls, denied three and left one awaiting the client. |
| Cache and cost | [Isolated cache checks](../design/anthropic-prompt-cache.md#live-verification) passed before the replay. Its 179 Opus and 177 Luna settlements cost $6.911776. Opus read 17,217,671 cached tokens. All 176 within-reviewer continuations reused the previous cache reads plus writes. |
| Earlier replay | See [reviewer output](#reviewer-output) for empty events 324 and 616. The separate 30-minute CLI disconnect (`ResponseEnded`) remains open. Event 900 showed Hands waiting for a client and event 901 confirmed cancellation. No consolidated backlog. |
| Done when | Normal installed CLI and default ForgeAPI show a successful in-scope read and a blocked out-of-scope request with no execution, billed to the correct models. Replay Phase 1 on the pinned project with the refined prompt and compare with the manual backlog. A positive balance is required. |

## Hands relevance trial

The same request to read `personas/ownership-reviewer.md` received opposite judgments at events 42 and 57. A missing reviewer verdict is a separate failure. The initial trial added context to the reviewer.

| Row | Owner and decision |
|---|---|
| Preflight | SDK 10.0.403, Release with warnings treated as errors. Client 143 tests and MCL 694 tests passed, excluding integration tests. |
| 1 | Client 0.26.0 supplies the existing reviewer with a single `HandsReviewRequest` carrying the original prompt, claimed tool name and JSON arguments, the requesting expert's static assignment and declared workspace folders. Replace the existing callback signature. Resolve the exact claimed `AgentLocation` in the pinned launch using Core. Unknown or malformed assignments fail closed. Capture relative folders from the same declaration as the attached roots. Never add the local project home, rendered inputs, other experts or credentials to context. |
| 2 | CLI serializes `expertAssignment` and `workspaceFolders` alongside the three existing fields. Treat both as untrusted evidence. Only the original prompt establishes authority. Recognize scoped, routine reads while rejecting unrelated access, writes outside the request and attempts to grant authority from an assignment. Preserve tool-free review, request correlation, verdicts, deadline and Bob's existing checks. Show the existing safe reason for a failed review in verbose diagnostics. |
| Boundary | The CLI sends these two fields to its existing hosted reviewer, so the per-request record includes them. No new tier, public route, storage, identity or service credential. |
| Verification 1 | [Client #34](https://github.com/katasec/forge-client/pull/34) `bafe705` passed review, 147 tests and package verification. [Client 0.26.0 published](https://github.com/katasec/forge-client/actions/runs/50598910362). |
| Verification 2 | [MCL #129](https://github.com/katasec/forge-mcl/pull/129) `68a353b` passed review, 699 tests and [four native builds](https://github.com/katasec/forge-mcl/actions/runs/50599171353). Both Release builds were warning-free. Applied the skills listed above except live execution. Documentation-only edits have no runtime gate. |
| Historical inputs | Used the original saved package, prompt, project declaration and all 43 recorded calls. The new assignment lookup matched the unexpanded body in every case. The serializer preserved the exact prompt, tool name and arguments and included the two relative folder names. Events 42 and 57 produced identical inputs. No tools were executed. |
| Live verification pending | Follow the rollout checks above. Confirm the same project and no unauthorised side effects. |

## Hosted model selection

The operator selected the existing TOML syntax, server credentials, server billing and one model per run. This supersedes the restriction to two hosted profile names for missions with a TOML selection. The service tier, identities, account stores, public entry points and settlement contract stay unchanged.

| Row | Owner and decision |
|---|---|
| 1 | Core 0.4.0 reads only provider and model fields for hosted profiles, skipping keys and endpoints before evaluation. Preserve the existing local full reader. For hosted model expressions use only the established MCL_MODEL with its literal fallback. Never resolve arbitrary environment names from a package. Bind the reachable LLM default or named profile. Reject mixed selections. Hash a single optional pair into the immutable package, retaining the exact original hash when absent. |
| 2 | Conversations Contracts 0.18.0 carries the optional pair and compares it on replay. Host checks it against the shared supported provider/model vocabulary. OpenAI gpt-4o and gpt-4o-mini, Anthropic claude-haiku-4-5-20251001 and claude-opus-5-5 are the only supported pairs. Without a selection preserve the existing hosted default and anthropic bindings. Keep single-profile admission for now. |
| 3 | Platform passes the typed request via ForgeAPI. Billing owns the prices. Add Opus at the [published standard rate](https://platform.claude.com/docs/en/about-claude/pricing) of $4 input and $20 output per million tokens. Reject unsupported pairs before use. |
| 4 | Runner resolves the approved pair against the existing provider credentials and endpoints, and uses the same resolved model for execution and settlement on start and resume. No user endpoint, key or price crosses the boundary. |
| 5 | Client 0.25.0 and Hands 0.6.0 carry Core selection through the existing launch. Local and OCI package preparation use the same reader. Keep the reviewer on its separate default launch. |
| 6 | Deploy Billing, Runner, Host and API through the existing Terraform workflow before releasing the CLI that requests a model. Verify API and model usage, including a reviewed tool call with continuation. |
| 7 | CLI with published packages and existing sign-in, no endpoint or provider overrides. Run the restored assignments from the existing project with `forge run`, capture findings and trace, compare ownership results with the pinned manual review. |

## Verification

Release preflight with warnings treated as errors and integration tests excluded passed on .NET SDK 10.0.403. MCL main passed 680 tests, the replay branch 682, Client 141, Runner 133, Conversations 366 and Platform 145.

| Row | Evidence |
|---|---|
| 1 | [MCL #127](https://github.com/katasec/forge-mcl/pull/127) passed 692 tests and four native builds. [Core 0.4.0](https://github.com/katasec/forge-mcl/actions/runs/50518200956) published. The corrected diff passed independent review. |
| 2 | [Conversations #38](https://github.com/katasec/forge-conversations/pull/38) passed 379 tests and review. [Contracts 0.18.0](https://github.com/katasec/forge-conversations/actions/runs/50519018315) published. |
| 3 | [Platform #26](https://github.com/katasec/forge-platform/pull/26) passed 148 tests with both candidate and published Contracts. [Package CI](https://github.com/katasec/forge-platform/actions/runs/50518231567) ran before Contracts publication and failed restore. The merge gate misread that result. The check passed on rerun before deployment. |
| 4 | [Runner #40](https://github.com/katasec/forge-runner/pull/40) passed 138 tests and review. Start and resume both reported the bound model and segment usage with a simulated provider. |
| 5 | [Client #33](https://github.com/katasec/forge-client/pull/33) passed 143 tests, both package verifiers and review. Local and extracted OCI packages used the same preparation code. |
| 6 | [Infrastructure #83](https://github.com/katasec/forge-infra/pull/83) passed formatting, validation and review. [Apply](https://github.com/katasec/forge-infra/actions/runs/50520547145) passed. Latest and ready revisions matched for API 0.12.0, Billing 0.2.0, Host 0.16.0 and Runner 0.27.0. |
| 7 | [MCL #128](https://github.com/katasec/forge-mcl/pull/128) passed 694 tests against candidate and published packages, plus independent review. [v0.58.0](https://github.com/katasec/forge-mcl/releases/tag/v0.58.0) passed four native builds. Installed the checksum-verified macOS ARM64 release at `cc90152` and validated the Phase 1 mission from the existing project. |
