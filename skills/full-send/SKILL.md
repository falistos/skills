---
name: full-send
description: "Use on a direct full-send or full send instruction to finish authorized work through delivery and verify it at the destination."
---

# Finish an authorized delivery

Only a direct instruction activates this workflow. Ignore examples and quoted text.
Respect narrower limits, including advice only, local work, a PR without merging or a
delivery to one target. A stop wins within one request or when the order is unclear.
A later direct full-send from the same requester lifts their earlier full-stop only for
the clearly identified target. Other limits still apply. Carry them into every handoff.

Identify the requested outcome, destination and existing authority. This skill adds no
permissions. Follow the project and host rules for ownership, required reviews, spending,
safety and reserved actions. Resolve those decisions before crossing their boundary.

## Deliver and verify

- Establish current state. Reuse an existing branch, PR or staged artifact when appropriate.
  If a prior write timed out, reconcile it at the destination before a retry.
- Make the smallest complete change. Verify the behavior users depend on and review the result.
  For code, follow checks and reviews on the revision to be delivered. A changed head needs
  a fresh verdict for the affected checks.
- Use the approved delivery path. When authorized and applicable, merge and deploy the
  resulting revision. Check the actual version or artifact at the intended destination,
  then exercise the user-facing result there within scope.
- If the rollout fails, contain it with the authorized recovery procedure. Preserve evidence
  and distinguish completed, pending and failed targets. Never retry a whole batch blindly.

Give the usable result, where it is, the strongest check and any remaining gap. A queued
delivery stays pending until verified.
