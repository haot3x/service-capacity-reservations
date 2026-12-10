# ASF and Service Capacity Reservations

Author: Ted (@haot3x)
Date: 2026-11-17

The local capacity prototype now has an optional ASF-guarded market. It uses the actual pinned ASF specification and binding registries to gate new commitments and result submission. Existing refund and settlement rights remain governed by the original order. This is a consumer integration experiment, not a new ERC or a claim that ASF has reached Final status.

## Version boundary

This snapshot pins revision 14, the ERC-8468 assets at ethereum/ERCs commit `c0e864e588fcd398543f54f07e967702ea4fd813`. The compiled binding-registry interface ID is `0xcff7f826`, checked against the actual registry in the integration suite. No Sepolia deployment is claimed here.

Gary confirmed the separation of provider safety controls and pre-existing buyer escrow rights in [the discussion](https://ethereum-magicians.org/t/erc-8468-agent-safety-framework-asf/30073/15).

The local profile remains `x:finch:capacity-safety@2`, with new canonical specification and parameter commitments. Any standing stop by the named guardian closes our optional delivery continuation, including an essential-only stop. `StoppedByIntervener` is never an accepted continuation reason. Revision 8 returns the union of named standing stops and suspended-chain restrictions even when the first reason is `Suspended`. The consumer still queries `stopOf` independently: an essential-only guardian stop has the same bit set as a permitted self-suspension, but our profile intentionally refuses the former. A stop-query failure denies continuation. No policy hashes or permissions change in this dependency upgrade.

Revision 9 permits an intervener to widen an already-suspended record in one transaction. The capacity tests cover a provider's essential-only self-suspension followed by the guardian's full stop, without a temporary resume. They also check that escalation preserves buyer acceptance, cancellation and deadline refunds, and that another intervener's earlier suspension cannot prevent the named guardian from recording its own stop. Our profile still requires the named guardian to hold both suspend and resume rights; this is a consumer test of atomic escalation, not the upstream suspend-only configuration.

Revision 10 also permits a standing stop through a terminated record, without changing the terminal record. A response document belongs to the account in `suspendedBy`: takeover clears the provider's document when the guardian supplies none, and another intervener can write only its own stop's document. Three new capacity cases check delivery/refund behavior through a terminated sibling, continuation only after the named guardian explicitly lifts its stop, and refusal while the record still has an uninterpreted response document. The profile and its committed policy hashes remain unchanged. The upstream findings and fix are credited to it44 and Gary.

Revisions 11 to 14 change who may resume a record after an intervener's stop is lifted, and what set a record carries; the interface ID stays `0xcff7f826` and the profile and its committed policy hashes are unchanged. All 91 earlier tests pass unchanged against revision 14. Gary noted that none of them reached the changed paths, so three cases now do, each of which fails against revision 10: after the named guardian lifts its stop the record stays Suspended and delivery stays closed until the provider itself resumes it (revision 11; revision 10 reverts with `NotAuthorized`); a record released by one intervener and taken over by the guardian carries only the guardian's set, so once the guardian lifts its stop the essential-only continuation opens (revision 12); and while the guardian holds a record, the provider's resume withdraws only the provider's own share and leaves the guardian's full stop in force (revision 14). The rules are Gary's, from reviews by Zealynx.

Revision 15 (ethereum/ERCs#2343, merge `ed4af2a2af68`) changes only the text of section 8.5, so the pinned contracts stand. It states that the guardian's two ways of ending a stop do not end alike, and two cases check this consumer against it: with the provider's own de-risk suspension under the guardian's full stop, `liftStop` leaves the record Suspended with the provider's share and delivery closed, while a guardian `resume` reopens the record outright and delivery proceeds.

## What is connected

`ASFCapacityMarket` extends the direct booking adapter. A guarded pool must name this contract as its **only** adapter; the provider permanently selects one safety binding before any hold can be created. This prevents an unguarded adapter or a replacement binding from bypassing a stop on that pool. Other pools and off-chain work remain outside the guarantee.

The consumer fixes specification version 1, its canonical document hash, the required profile, parameter hash, and guardian. Every ancestor must retain the same provider, pool scope, specification, parameters and authority reference. The guardian must hold suspend/resume rights on every record, and no other account may hold a resume right. Additional stop rights do not grant permission to resume.

The authority reference is checked against the actual pool provider, chain, registry and pool ID. It is not accepted as a self-authenticating claim. The scope also includes the market address. Only the trusted, pinned reference registries are supported by this experiment; the consumer does not authenticate arbitrary registry implementations merely because they expose the same interface.

Source: https://github.com/ethereum/ERCs/tree/c0e864e588fcd398543f54f07e967702ea4fd813/assets/erc-8468

Discussion: https://ethereum-magicians.org/t/30073

## Action policy

These are the semantics of local profile `x:finch:capacity-safety@2`, not universal meanings assigned to every ASF consumer. All original actor, order-state and deadline checks still apply.

| Action | Satisfied binding | Suspended: union is exactly 4 or 5 | Other suspension, expiry, termination or unknown |
|---|---|---|---|
| Create a hold | Allowed | Denied | Denied |
| Confirm and fund a hold | Allowed | Denied | Denied |
| Admit work and consume quota | Allowed | Denied | Denied |
| Submit a result for already-admitted work | Allowed | Allowed only with no standing guardian stop and all suspended `responseRef` values zero | Denied |
| Cancel or release unused reservation | Original order/ledger rules | Original order/ledger rules | Original order/ledger rules |
| Expire and recover eligible escrow | Original deadlines and buyer recipient | Same | Same |
| Accept or reject an already-submitted result | Original buyer authority and deadline | Same | Same |

`4` is `ESSENTIAL_ONLY`; `5` adds `NO_NEW_RISK`. All other suspension sets close submission, including `DERISK_ONLY`, `SHRINK` and any set containing `FULL_STOP`. This narrow profile treats every suspended state as closed to new commitments. An essential-only permission cannot create an admission or submit an unadmitted order.

Restrictions are taken from the registry's evaluated result, including ancestor unions, rather than from the leaf's local flags. An unknown/reverting/malformed check cannot authorize an operation. Expiry and termination do not become continuation merely because another record still has essential-only flags. A nonzero response document might impose additional requirements: because this prototype does not interpret it, continuation is denied.

The provider's safety binding covers new commitments and result submission. It does not grant the guardian custody of buyer funds or authority to accept a result. Buyer cancellation, third-party cleanup, deadline refunds and buyer evaluation are **explicitly separate, pre-existing order rights**. Full stop therefore blocks covered provider operations without silently rewriting these rights. A different application that also wants to suspend asset settlement would need separately agreed scope and recovery rules.

Refunds after admission never reopen consumed capacity. Resume does not extend booking, admission or settlement deadlines.

## Implementation details that matter

1. `CapacityReservations.adapterCount` exposes the immutable adapter count, allowing guarded setup to reject mixed entry points.
2. `MarketEscrow` adds default-empty policy hooks for holds, confirmation, admission and submission. The original direct and signed adapters retain their behavior.
3. Confirmation checks safety both before and after the payment-token transfer. A token callback can otherwise change an external safety registry after the first check. If the second check fails, payment, order changes and callback changes all revert atomically.
4. The pinned leaf cannot be swapped for a newly adopted binding, including after termination. Recovery uses the original order paths; a new service pool is a different scope, not a resumption of old commitments. A standing stop is keyed without scope and can still block another pool using the same adopter, subject, specification and guardian. Merely choosing a new pool does not clear it.
5. ASF's clause evaluates the selected leaf; the local consumer separately verifies ancestor resume holders. A valid leaf clause alone does not establish our stronger whole-chain guardian policy. The regression test demonstrates this **consumer-policy boundary**, not a claimed defect in ASF's documented clause semantics.

## Documents and reproduction

The specification, profile descriptor and fixed parameter document are in [examples/asf](./examples/asf). Readable and canonical byte representations are committed. They use only ASCII strings and safe integers; the offline verifier supports that restricted JCS-compatible subset, not arbitrary JCS documents. Solidity tests compare compiled specification and parameter commitments with their exact canonical bytes.

```sh
bash scripts/check.sh
bash scripts/demo-asf.sh
uv run --with jsonschema==4.26.0 python scripts/validate-asf-documents.py
```

The first command needs Python 3, Node/npm and native Foundry 1.7.1. `FORGE_BIN` can select the Forge executable. The last command additionally uses `uv` to run the pinned JSON Schema validator; all schema references resolve to the vendored local schemas. Dependency provenance and integrity checks are described in [vendor/asf/README.md](./vendor/asf/README.md).

The 36 ASF integration tests include two 256-run fuzz tests over adopter suspension masks and standing guardian stop masks; fresh bindings after termination; a suspended leaf masking a terminated sibling's standing stop; named-lifter recovery; unavailable stop queries; parent/leaf unions; exact expiry; termination; unsupported profiles; authority mismatches; immutable binding selection; parent resume-holder closure; unknown/reverting/malformed checks; response-document refusal; callback-triggered suspension; cancellation; third-party recovery; and buyer-only settlement. The real ASF registries execute the normal lifecycle. Explicit mocks are used to inject unavailable or malformed registry responses; the payment asset is a local test token.

Historical revision-8 negative controls separate the upstream fix from our stricter policy: restoring the revision-7 evaluator fails the terminated-sibling union assertion, while removing our independent stop check fails the essential-only guardian-stop case. Both were restored before that run. A further case checks the ancestor/stop union and an empty continuation set after ancestor termination. Historical revision-4 mutation checks were not rerun.

For revision 9, restoring only the revision-8 lifecycle makes all three new integration cases fail with `InvalidState()`. Restoring the pinned revision-9 file passes all 88 tests. The earlier evaluator and strict-policy mutations were not rerun. See [the negative control](./evidence/asf-v9-old-lifecycle-negative-control.txt) and [the recorded 15 November run](./evidence/2026-11-15-asf-v9-check.txt).

The current revision-10 suite passes 91 tests. Restoring only the revision-9 lifecycle makes all three new cases fail (two document-ownership assertions and the terminated-record transition). The dependency was restored before the full check. See [the negative control](./evidence/asf-v10-old-lifecycle-negative-control.txt) and [the current run](./evidence/2026-11-17-asf-v10-check.txt). This is local execution evidence; Gary's Sepolia deployment is a separate record that we did not replay.

The current suite passes 96 tests against the revision-14 contracts, which revision 15 left unchanged. With only the revision-10 vendor files restored, the three new cases fail (two with `NotAuthorized()`, one with the record still owned by the first intervener). See [the negative control](./evidence/asf-v14-old-lifecycle-negative-control.txt) the [9 December run](./evidence/2026-12-09-asf-v14-check.txt) and [the current run](./evidence/2026-12-10-asf-v15-check.txt).

## What this proves, and what remains

This is evidence that a concrete service-capacity consumer can distinguish stopped admission, narrowly permitted continuation and independent escrow recovery. It does not prove physical capacity, work quality, off-chain dispatch deduplication or consensus on this profile.

There is no deployment, real payment, external audit, independently implemented order adapter, or execution of ASF's full upstream suite. The existing stateful inventory/escrow invariant uses the original adapters; ASF coverage consists of the separate integration and flags-fuzz tests. Recorded results and build sizes are in [RESULTS.md](./RESULTS.md).

The code is published at https://github.com/haot3x/service-capacity-reservations. The revision-9 fixture adds atomic escalation while retaining the confirmed buyer-rights boundary. The upstream union now carries the full-stop restriction in one check; our independent query remains an explicit policy choice for narrower guardian stops. See [Gary's revision-8 update](https://ethereum-magicians.org/t/erc-8468-agent-safety-framework-asf/30073/22).
