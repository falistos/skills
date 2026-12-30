---
name: writing-for-agents
description: "Write or revise skills, AGENTS.md, CLAUDE.md and reference material that agents use to make decisions."
---

# Write for agents

Start from a real request and the decision a capable agent would otherwise get wrong. What
should change in the result? If the agent already succeeds without the instruction, check
whether the text protects a rare failure or can be removed.

For a skill, read [discovery and evaluation](SKILL-MECHANICS.md). For an existing document,
keep its working conventions and change the smallest part that owns the decision.

## Choose a home

| Knowledge | Home |
|---|---|
| A constraint that must hold for every task | The shortest applicable project or team instruction |
| A decision that can be checked deterministically | The tool, type, test or guard that can enforce it |
| A recurring task that needs judgment | A skill or a branch of the one that already handles it |
| Detail used by one branch | A reference linked beside the decision that needs it |
| A preference, current state or site-specific fact | The authorized local scope |

Keep one authoritative version. Link to it using the condition that makes it relevant.
Leave versions, flags and paths to the source or tool that reports them unless lookup is costly
or a specific version changes the procedure.

## Write the decision

- Lead with the outcome, the affected surface and the condition for taking this path.
- State the constraints that survive a change of model or tool. Give the reason where an
  otherwise reasonable shortcut fails.
- Leave method and presentation open when several approaches work. Specify order for
  dependencies, fragile operations and permission boundaries. State when to stop.
- Use the user's vocabulary for triggers and the project's vocabulary for implementation.
  Keep examples for ambiguous decisions or non-obvious interfaces. An example conveys no authority.
- Make completion observable at the user's boundary. Identify the result that would disprove
  success and how to report incomplete coverage.

## Check the edit

Follow the path from the request as a fresh reader. Verify referenced files, commands and
assumptions on the supported versions. Test the original failure and a nearby case where the
instruction should stay out of the way. Remove superseded advice and stale links together.

After a model or tool upgrade, replay the original case without the extra guidance. Retain
invariants and rare safety checks. Retire a workaround only when the replacement covers its
failure. Report the behavior verified and what remains untested.
