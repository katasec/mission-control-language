# Phase 80 — Hands request review

Shipped and verified in [Forge CLI v0.53.0](https://github.com/katasec/forge-mcl/releases/tag/v0.53.0) with [Client 0.22.0](https://github.com/katasec/forge-client/pull/29). See [Hands review behavior](../design/how-conversations-work.md#5-hands) and [released acceptance evidence](../design/default-path-acceptance.md#forge-run).

## Keep Hands denial reasons in run history

| Decision | Rule |
|---|---|
| Ownership | The CLI and its client library adjudicate the local request. The Conversation Host owns the durable status and reason. The runner resumes the expert through its existing provider tool acknowledgement, keyed to the original call. ForgeUI continues to render the event. |
| Contract | Reuse `MissionHandsOutcome` and the event's `Reason`. For the existing denied outcomes, keep the reason in the event and send the continuation without tool content. Preserve absent content through the runner so Core generates its standard error acknowledgement. Existing success and non-denial failure handling still use their current content. |
| Pipeline | The next expert receives the current expert's completed reply. The denial reason travels through run history. The demo mission and expert instructions stay as supplied. |
| Security | The client stops the denied operation before execution. The Host commits the denial and one continuation together using the existing attachment/call checks and idempotency keys. The runner can continue without the diagnostic. The authenticated viewer retains the reason. The same tiers, identities, data owners, entry points, and transport contracts apply. |
| Scope | Use the same result route, event type, and provider continuation. No new schema, result formatter, endpoint, configuration, or viewer behavior is needed. |

| Work | Owner and evidence |
|---|---|
| Keep denial reason out of continuation content | [Conversation Host draft](https://github.com/katasec/forge-conversations/pull/36), `ConversationGrain.DecideMissionHandsResultAsync`. The denial records its exact reason and outcome and queues one error acknowledgement with the original call ID and absent content. |
| Preserve absent content until the existing acknowledgement | [Runner draft](https://github.com/katasec/forge-runner/pull/38), `MissionCommandProcessor` and `GenericDurableMissionExecutor`. A fake provider verified the acknowledgement resumes the requested call and a second expert receives only the resumed expert's output. |
| Done when | With the published CLI, default ForgeAPI, existing sign-in, and the existing named demo project, a real denied read leaves the sample file unread, records the denial and reason in the run history, and lets the expert complete normally. The provider acknowledgement and exact pipeline input are established by offline tests. The hosted reviewer currently creates an unnamed project for each review, so the normal live check requires a reviewer path that complies with the owner's project creation rule. |

| Verification | Evidence |
|---|---|
| Offline | Host 366 tests and runner 133 tests passed, with zero build warnings. The Host tests reproduced the leak for all three denial outcomes before the change and verified one event and one correlated continuation on replay after it. The runner tests reproduced an empty acknowledgement before the change and verified the standard acknowledgement and exact next-expert input after it. |
| Existing complexity | The Host result transition predates this change and already exceeds the style guide's target. This row adds one content decision and keeps the attachment, replay, and outbox checks together. Revisit the exception when that transition's validation is next consolidated. |
