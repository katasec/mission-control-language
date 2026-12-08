# Phase 80 — Hands request review prototype

Validate where Forge can review a Hands request against the user's original prompt before a local file operation.

| Task | Status |
|---|---|
| Exercise a fixed reviewer at the existing forge-client Hands boundary | Passed at [forge-client `180d0d6`](https://github.com/katasec/forge-client/commit/180d0d6c50f3280fe25e1971f2943ff22f14ae9b) with .NET SDK `10.0.403`, zero build warnings, and 131 non-integration tests. `RunTurn_CancelledReviewCannotDispatchWhileHostCancellationWaits` verifies that a late approval causes neither a write nor a result while the Host cancellation acknowledgement is pending. |
| Couple the gate with a live tool-free Forge reviewer | A controlled Host fixture with real temporary files and Forge CLI `0.52.0` verified matching bytes after `relevant` (`2910fc61-3fe1-5ac7-a841-635ab5558673`) and a policy-denial submission with no file after `irrelevant` (`72613f7a-2784-5ee7-b0c8-315a159a6260`). |
| Install and verify the local native CLI | `~/.local/bin/forge` matched signed `0.52.0-dev.2+d98971d27eba47b11943e916653839dc70fd3132` with local client `52c3a70` and the configured ForgeAPI. `forge run` produced exact bytes for an approved write (`e9b149ae-3a04-5af2-a48f-56bec39c7617`) and denied mismatched target and content with no file created (`c36a1767-685a-5eb6-92cf-1397cd12bb54`, `c7249796-b6de-5e54-a7a5-78bdcc4ebe7d`). The CLI and client suites passed 682 and 133 tests, respectively. |

## Decisions

- The prototype lives in `forge-client`. Syntax, reviewer selection, and rollout of a published default are open. The prototype uses an injected reviewer on a trusted client composition; a mission cannot supply or bypass it. No change to public endpoints, wire contracts, hosted tiers, credentials, or data ownership is required.
- The review input is the exact locally submitted root prompt and the tool name and arguments from the claim-verified Host work item. The client binds the prompt to the admitted run, then correlates each followed Hands event with the exact claimed request and runner command. The request field named `TurnAttemptId` carries the runner command ID, which can change during the run. Named inputs use the launch's root text input. The reviewer receives no tool results, file bytes, or permission grant.
- Review runs after validating the claim and tool shape and before Bob executes. The reviewed composition claims from the followed turn's durable event. The attach-time probe has no submitted prompt and could race with the first turn, so the prototype skips that probe for reviewed conversations. Only a relevant verdict reaches Bob. Missing context, a mismatched turn, irrelevant or uncertain verdicts, and reviewer failure produce a durable `DeniedByPolicy` result using the existing submit-result route. Caller cancellation stops review and pre-dispatch work while the normal Host cancellation runs. An operation already dispatched to Bob follows the existing Host-first cancellation order. Bob still enforces workspace boundaries.
- The application owns turn correlation and the pre-execution review. ClientRuntime retains capability and workspace enforcement. The Conversation Host retains claim and result state. Reuse the existing result submission path. The prototype introduces neither a user setting nor a second filesystem execution path.

## Done when

A controlled ForgeAPI fixture and an injected fixed reviewer exercise the existing client path with a real temporary workspace. A matching write is allowed only after review and its bytes match. An unrelated target, missing or mismatched context, an uncertain verdict, or a reviewer failure leaves files untouched and submits a policy denial. A reviewer approval still cannot write outside the workspace. The tests confirm the reviewer received the submitted prompt and the exact claimed arguments.

## Next

The local CLI builds from `adeen/hands-review-local-cli` and an isolated prerelease NuGet feed under `~/.local/share/forge-prototypes/hands-review`. It uses a fixed, tool-free `ReviewHandsRequest` expert in a temporary project with zero workspace folders. After 30 seconds the review requests cancellation and a late verdict cannot authorize Hands. Host cancellation and detach may extend the wait. The existing CLI payload backup is in `backup/before-846f3f1` under the same directory.

Published default review remains open. Carry the verified request correlation into the product branch, decide how the published client selects its reviewer, and verify the published CLI through the normal ForgeAPI route before rollout.
