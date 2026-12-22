# Local CLI execution

Verified on 2026-12-22. The [mission profile](../design/how-conversations-work.md#selecting-a-model) in `forge.toml` replaces the JSON override proposed in closed [draft #138](https://github.com/katasec/forge-mcl/pull/138). Use `forge provider scaffold cli` for the Claude profile. See the [comparison](deslop-economics.md#forge-subscription-replay) for results and remaining quality gaps.

## Delivery evidence

All code changes passed independent simplicity, code style and ownership/security review. Preflight on clean main passed 1,382 non-integration tests across MCL, Client, Host and Runner. The release checks included Native AOT, package contents and provenance, plus actionlint for the client workflow.

| Owner | Change | Evidence |
|---|---|---|
| Core | TOML selection `b87e79f`, checkpoint and resume `5ace9c0`, shared child process `2bbdb65` | [PR #139](https://github.com/katasec/forge-mcl/pull/139), 750 tests, four native targets, package checks, independent reviews passed. [Core 0.6.0](https://github.com/katasec/forge-mcl/actions/runs/51075067322) restored from the feed at `6f503a7`. |
| Host | Bind client inference to the approved launch `6cfa7ef` | [PR #41](https://github.com/katasec/forge-conversations/pull/41), 386 tests including Azurite, review passed. Host 0.18.0 in ACR at `sha256:c3c61a480035`. |
| Runner | Skip hosted inference and settle only compute `3f5d9fd` | [PR #49](https://github.com/katasec/forge-runner/pull/49), 149 tests, review passed. [Image build](https://github.com/katasec/forge-runner/actions/runs/51077631626). |
| Client | Bounded invocation `f3b7bac`, original launch and claim checks `a9335d6` | [PR #36](https://github.com/katasec/forge-client/pull/36), 176 tests, both package checks, actionlint and independent reviews passed. Regression test caught a symlinked project parent before the fix. [Client 0.27.0](https://github.com/katasec/forge-client/actions/runs/51081241987). |
| Infra | [PR #93](https://github.com/katasec/forge-infra/pull/93) changed two image tags only | Formatting, independent review and plan passed. [Terraform apply](https://github.com/katasec/forge-infra/actions/runs/51079978551) passed. Azure reported latest and ready revisions matching for Host 0.18.0 (`0000028`) and Runner 0.31.0 (`0000063`), both running. |
| CLI | Consume Client 0.27.0 and scaffold the profile [PR #140](https://github.com/katasec/forge-mcl/pull/140) | 751 tests, four native builds and review passed. Installed `0.66.0-dev.2+d0e74da` from main. |
| Premature close | [Client #37](https://github.com/katasec/forge-client/pull/37) and [MCL #141](https://github.com/katasec/forge-mcl/pull/141) | Client 0.27.1 passed 180 tests. MCL passed 751. Regression test for `ResponseEnded` confirmed one invocation, claim and result across reconnection. |
| Silent stream | [Client #38](https://github.com/katasec/forge-client/pull/38) and [MCL #142](https://github.com/katasec/forge-mcl/pull/142) | [Client 0.27.2](https://github.com/katasec/forge-client/actions/runs/51102250682) passed 182 tests. MCL passed 751 tests and four native builds. Installed `0.67.1-dev.2+7cdfcd4` from merged main. |

## Default-path acceptance

Used `make install` on macOS arm64, `~/.local/bin/forge`, normal login, the default ForgeAPI endpoint and the existing dotnet-deslop project. The ten C2 inputs and expert files were identical. The profile changed in separate copies of the replay. No hosted provider credentials were supplied to either CLI.

| Observation | Evidence |
|---|---|
| Claude | [Completed](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/fa64eb10-c10e-5642-91a0-924afa1f92ae) with `claude-cli`, `claude-opus-5-5`, four distinct claims and four successful results. |
| Codex | [Completed](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/d11dc7b0-651f-593d-8401-058d128fd4b8) with `codex-cli`, `gpt-6.3-astra`, four distinct claims and four successful results. Host logs showed subscriptions after cursors 5, 10 and 15. |
| Earlier failures | [Premature close](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/f5c68815-ea80-548d-abf3-b7b6cf6d2947) interrupted at event 17 after 242 seconds of silence. [Silent read](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/18256d0e-60cb-5300-bb38-1e3a29b2964b) interrupted at event 15 after the Host closed a stream and the local client waited more than six minutes. Neither attempt is queued. |
| Cancellation | [Interrupt probe](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/b3b4b99a-6dd9-5796-b72e-d54831a95772) stopped the live Codex child and exited 130. The Host recorded interrupted. |
| Isolation | [Claude](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/88ce9c5a-80ba-5573-b448-b637ef9b8ed0) and [Codex](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/9b2f967f-561c-534b-b237-a0d8e1da9b6c) returned `NO_TOOLS` for a random file marker in a neutral fixture. Neither returned the marker. The initial pitch writer gave inconsistent self-reports. These checks used the native PR build. |
| Sign-in | Clean-environment status checks confirmed Claude.ai Max and ChatGPT. With the executable absent, the installed CLI stopped before conversation creation. Fixtures rejected API authentication, unauthorized launches and altered claims. |
| Hosted profiles | Existing regression tests and native validation covered explicit hosted selection. The [original C2 record](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/a75e29bc-6b00-563c-889c-f29864881275) pins OpenAI Luna. No additional paid hosted inference trial. |
| Scope | Tool-free, supplied-evidence local missions. No end-to-end OCI, Windows or Linux subscription replay. Account overages and local administrator policy remain with the installed CLIs. |

The design uses the existing admission, claim, result and settlement boundaries. No new public ingress, service identity, cross-context datastore access or wire contract. Core and Runner tests cover failed replies, cancellation and zero hosted model tokens. The actual compute amounts come from Billing settlement logs.

The earlier private [Core 0.5.2 release](https://github.com/katasec/forge-mcl/actions/runs/50989615770) fixed the YamlDotNet dependency for [Client](https://github.com/katasec/forge-client/pull/35), [Host](https://github.com/katasec/forge-conversations/pull/40) and [Runner](https://github.com/katasec/forge-runner/pull/48). Core 0.6.0 retains YamlDotNet 18.1.2.
