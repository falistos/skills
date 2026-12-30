# Skill discovery and evaluation

## Name the task

Use `skills/<name>/SKILL.md` with a matching lowercase, hyphenated name. Start from the
requester's words before the answer was known. Some clients list only names and paths.
A name that requires its description to explain the task is easy to miss.

Use one physical line for `description`. Put the operation and distinguishing trigger in
the first 180 UTF-8 bytes for clients that truncate the catalogue. Quote YAML scalars containing
a colon followed by a space. Verify the text the model actually receives, including escapes.
Keep the body and references portable across the clients that load them.

## Choose the entry point

Use normal discovery when the agent should find the task unaided. Two branches with the
same trigger usually belong together. Give a branch its own entry only if an independent
request needs to find it by name. A reference is cheaper when the parent already knows
when to read it.

For explicit use, Claude Code supports `disable-model-invocation: true`. Codex reads
`policy.allow_implicit_invocation: false` in `agents/openai.yaml`. Preserve the intended
invocation mode. Put explicit conditions in the body too, since clients can ignore metadata.
Discovery never grants permission to run a command or publish a result.

## Test what changed

Use a realistic request, a nearby request for another skill, and a case that needs none.
Keep the expected behavior independent of the wording being tested.

1. Inspect the installed catalogue. Check the names alone, then the displayed descriptions.
2. In a fresh session, observe which skill and references the agent opens without prompting.
3. For an important decision, compare outcomes with and without the change on the same inputs.
   Keep the model, tools and permissions fixed. Include a second context before sharing a local
   method. For an unsafe operation use a disposable substitute and check that the real action
   never occurs.

A selection from a supplied list tests recognizability. It cannot establish spontaneous use.
A successful invocation still needs an outcome check. Save the smallest reproducible case
in the project's existing test or evaluation format, with the version and known limitations.
