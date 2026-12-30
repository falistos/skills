---
name: research
description: "Compare approaches, verify API or version facts and investigate public claims at the source. Use for renseigne-toi, fais des recherches or compare ces outils."
---

# Research a decision

For a single fact such as a flag or a version, check the primary source for the relevant
version. Answer inline with the citation and any caveat, including conflicting evidence.
Stop there unless the requester asked for a file or a different format.

For a broader decision, identify what the answer will change and where the notes belong. For an audit
of past sessions or repeated work, use the workflow audit in `correct` when available.

Set the comparison criteria before inspecting candidates. Check the same constraints for each
one, including the current approach. Look for an observation that would change the recommendation.

Use primary documentation, source, release notes, specifications or first-party APIs. Follow a
public claim to its evidence. State when access is partial. Study external repositories in a
`mktemp -d` clone and pin conclusions to a version, tag or commit. Remove the clone afterward.

Delegate on request or for independent investigations that justify a separate context, within
the host's rules and budget. A research worker handles its assigned question directly.
Check important claims yourself before relying on them.

## Deliver the result

Write one Markdown file in the project's reporting location, otherwise in session scratch outside
the repository. Use `research-<topic>.md` unless the requester specified another format or destination.
Lead with the answer. Distinguish source claims, checks you ran, contradictions and open questions.
Cite each factual claim with a URL and section or `repo@sha:path:line`. Label assumptions.

Return the path and the decision the evidence supports, including what could overturn it.
