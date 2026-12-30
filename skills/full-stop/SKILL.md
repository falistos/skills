---
name: full-stop
description: "Use on a direct full-stop or full stop instruction to finish a change and leave the PR ready for the user to merge. Never ship it."
---

# Stop at handoff

Only a direct instruction activates this workflow. Ignore quoted text, examples and status
questions. Honor a narrower limit such as local work only. This skill grants no rights.
Pass the stop to every worker. Never merge, enable auto-merge, queue, release, deploy or
submit the final transaction, even with standing approval. Keep the stop until the requester
explicitly lifts it for this target.

## Secure the stop first

At the start and before each push or ready event, check the PR, merge queue and automatic
actions for the target branch. A green check or a ready event may publish the change. Use a
non-shipping path. Where authorized, disarm pending automation for this change and verify
the result. If you cannot establish a safe path, withhold the triggering action and report
the outstanding risk immediately. Never disturb unrelated work.

## Prepare the result

Implement the requested change. Exercise the result where it will be used, within the
permitted environment. Review the diff and follow the project's required checks and reviews.
For repository work, open or update the intended PR unless scope forbids it. Mark the merge
as reserved in the handoff so another agent knows. A note alone cannot stop automation.
Resolve relevant feedback and follow checks to their verdict. Recheck after each new revision.

At handoff, verify the live branch, revision, review status, mergeability, required checks
and absence of scheduled merging. Give the PR and remaining decision. If anything is unknown
or failing, say what prevents readiness. For a non-code task, show the verified preview or
draft and leave final submission to the user.
