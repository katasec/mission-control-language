# Resume a failed mission

| Item | Scope |
|---|---|
| Evidence | [Deslop run 955017fc](https://forge.katasec.com/runs/569d0a9c-d995-4174-9f92-d064fccf7da8/955017fc-f97a-570f-af43-a2d2b38fd2e6) completed 50 Hands calls before Anthropic refused the next model request for insufficient credit. |
| Next | Design explicit recovery from a verified safe checkpoint after the provider issue is resolved. Preserve the failed attempt and link the new run to it, following the [durable run control policy](../backlog.md). |
| Done when | A provider failure after a successful Hands call can be recovered through the normal CLI. The expert receives the saved result without re-executing the call or paying for its review twice. If no safe checkpoint exists, explain why recovery is unavailable. |
