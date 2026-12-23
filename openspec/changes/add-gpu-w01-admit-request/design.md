## Context

Joint gateway and [UAR](https://github.com/Prometheus-AGS/universal-agent-runtime) contract. Preserve the stable OpenAI-compatible endpoint. UAR owns placement, scoped grants, atomic budget holds and the durable lease journal. Pass request identity, generation, readiness, cancellation and usage through the gateway. Keep the remote option disabled by default.

Bind grant scope to workspace, model and engine digests, data class, provider project, location, expiry and total exposure. Recheck before create, activation and dispatch. On revocation stop further disclosure, cancel as required and reconcile existing effects. Honor [UAR #388](https://github.com/Prometheus-AGS/universal-agent-runtime/issues/388) and reuse [UAR #573](https://github.com/Prometheus-AGS/universal-agent-runtime/issues/573) for durable intent and recovery. No second resolver or ledger.

## Decisions

Correlated gateway events, grant decisions, independent fake-provider call counts, UAR journal versions and balance snapshots from the offline packet.

## Risks and rollback

Local capacity pressure must not cause a silent cloud transfer or duplicate spend. Keep the proposed change isolated. Withdraw candidate admission on failure. Preserve the previous binary, configuration and evidence. A route with an unresolved external effect stays under reconciliation and cannot be marked closed. Restore no worker by replaying an unconfirmed create.

## Verification

Local success, denial and two-request collision are reproducible from fixtures. Evidence belongs to the phase packet. Each host, provider, profile and route needs its own observations. A witness can be reused only within the identical scope, candidate, run and attempt.
