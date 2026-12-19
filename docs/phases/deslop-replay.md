# Deslop Phase 1 replay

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
| Blocked | [Opus shell check](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/b33fbcf8-3842-585d-b56c-39e30d1b5f54) reached Anthropic and failed with “Your credit balance is too low to access the Anthropic API.” Billing recorded `claude-opus-5-5`, zero tokens and 1.12 seconds. After the hosted account is funded, confirm an Opus tool call and continuation, then run Phase 1 and compare `Go.Agent` and `Diff.BuildProject` ownership with the [manual backlog](../playbooks/runs/dotnet-deslop/cs-anything-src/2026-11-28-145026/phase-1-backlog.md). No substitute model. |
| Default acceptance | Use the released CLI or merged main install, normal login and default ForgeAPI without overrides. In the existing dotnet-deslop project with the intended source folders declared, run an ordinary agent mission via `forge run`. Check a reviewed source search against numbered lines in the pinned checkout, a denial with no execution, and unchanged file behavior. |
| Done when | The default checks pass and the Phase 1 results can be compared with the manual ownership findings on the same model and source. |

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
