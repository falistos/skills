# Recover an incident

Name the affected operation, role, environment and time window. Identify the running version
and last known success. Apply the service runbook and authorization rules first. For immediate
harm, use the authorized containment path and preserve the evidence still available.

## Trace one failed operation

Start read-only. Compare a failure with a recent success for the same operation. Follow the
caller, queue, worker and destination until the first missing or incorrect result. A healthy
process can still fail to deliver a user's request.

## Decide whether to retry a write

Check the destination by operation ID, scope and expected effect. A matching title, an expired
link or a missing receipt is inconclusive.

| Observed state | Next action |
|---|---|
| Complete | Recover the receipt and verify the result without submitting again. |
| In progress | Follow the existing operation. |
| Partial | Account for the completed effects and isolate the missing ones. |
| Unknown | Hold the write. Use a documented replay guarantee only within its key, payload, scope and retention limits. |
| Confirmed absent | Recheck the intended input and authority before retrying. |

On a shared resource, check its current owner, queue, lease and surviving processes before
taking a slot. Preserve work whose ownership is unclear.

## Confirm recovery

Try the smallest authorized, reversible change that tests the explanation. If a code defect
emerges, [reproduce it in isolation](../SKILL.md#reproduce-the-symptom). Verify the affected
role and surface plus an unaffected case. For writes, inspect the final state and number of
effects. Report impact, version, recovery evidence, open questions and the next safe check.
Keep identifiers, credentials and raw payloads out of shared reports.
