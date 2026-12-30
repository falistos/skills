---
name: blast-radius
description: "Assess what a proposed change could break beyond the diff. Use for blast radius, ça casse quoi ailleurs or downstream compatibility before release."
---

# Check downstream impact

Start with the behavior that changes and the contract a consumer relies on. For a question
alone, keep the assessment read-only. Use isolated tests within existing permissions.
For an observed failure, reproduce it first with the project's diagnostic procedure.

## Follow the dependency

Trace a real input through the changed boundary to an observable result. Look beyond direct
callers where relevant. Check persisted data, generated artifacts, configuration defaults,
older clients, asynchronous jobs and consumers in other repositories. Match deployed versions.

Identify who would notice a failure, how it would appear and what has to be true for the
change to be safe. Prioritize a credible high-impact path over a directory of possible callers.

## Challenge the assumption

Use the smallest check that could disprove it. Exercise the real consumer with the old and
new inputs or versions under the same conditions. Include a nearby unaffected case. For
a staged rollout, check the mixed versions and whether the previous reader can still open
what the new writer saves. Never run a live migration to settle an impact question.

Report the affected consumer, trigger, consequence and evidence. Separate reproduced failures,
verified compatibility and unresolved exposure. Give a release recommendation and the
smallest missing check. An inaccessible consumer remains unknown. Say when the search found
no credible path and where the search stopped.
