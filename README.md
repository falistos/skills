# skills

My agent stack: the [Agent Skills](https://agentskills.io) I write, plus the third-party skills I follow.
They work with Claude Code, Codex, Grok and any agent that reads `~/.agents/skills`.

Skills marked "invoked by hand" are for explicit requests. Claude Code uses `disable-model-invocation`
and Codex uses `policy.allow_implicit_invocation` in `agents/openai.yaml`. Other clients may still list them.
Some clients, including recent Codex CLI versions, list only names and paths by default.
Choose a name that identifies the job on its own. References and scripts load on demand.

## Install

```sh
git clone https://github.com/falistos/skills.git
cd skills
./install.sh --link              # link every skill to this checkout and add external.txt
./install.sh research            # copy only the named skills
./install.sh --link --update     # same as --link, then update the external skills (for a cron)
```

`--link` makes the checkout the live source: a `git pull` or an edit here reaches every agent at once.
`external.txt` is the complete list of npx skills: applied when it changes, it uninstalls any other npx skill,
so every machine has the same set;
`./install.sh --update` keeps them current. The `skills` CLI version is pinned in `install.sh` (`CLI`).

## My skills

| Skill | What it does |
|---|---|
| [blast-radius](skills/blast-radius) | Verify what a change could break for downstream consumers |
| [catch-up](skills/catch-up) | Summarize changes in a thread or recover verified project status across threads |
| [clean-copy](skills/clean-copy) | Write or tighten user-facing strings |
| [correct](skills/correct) | Audit repeated work and handoffs, prevent a recurring mistake, or find and reuse a proven procedure |
| [council](skills/council) | Put one question to three models from different providers, then check their answers |
| [diagnosing-bugs](skills/diagnosing-bugs) | Triage live incidents and uncertain retries, or reproduce and fix code defects |
| [full-send](skills/full-send) | Finish an explicitly requested, authorized delivery and verify its effect |
| [full-stop](skills/full-stop) | Prepare a checked PR or draft and leave the final action to the requester |
| [grilling](skills/grilling) | Stress-test a plan, decision or idea in rounds of questions |
| [optimize](skills/optimize) | Reduce time, cost or resource use while checking completion and quality |
| [overhaul](skills/overhaul) | Review a whole project on six axes, then apply an approved plan in proven lots (invoked by hand) |
| [research](skills/research) | Compare how serious projects solve a problem, or check API and version facts at the source |
| [writing-for-agents](skills/writing-for-agents) | Write skills, `AGENTS.md` and other documents agents read |

`full-stop` and `full-send` are discoverable so plain-language requests work.
Their bodies require a direct instruction. They confer no authority. Keep any local
override of standing merge approval beside that approval so it holds even if discovery fails.

## Third-party skills

[`external.txt`](external.txt) lists them, one source per line; none today. An update installs
whatever its source publishes, unread, so list only sources you control. Keep global entries useful across projects.
Install specialized UI or Rust skills in the repository that needs them to keep discovery focused.

## Adding a skill

1. Create `skills/<name>/SKILL.md` with `name` (the folder's name) and a `description` that says when to load it.
2. Put references, templates or scripts beside it.
3. Add a row to the table above.
4. `./install.sh --link <name>` to try it.

A third-party skill is one line in `external.txt`, then `./install.sh`.

## License

[MIT](LICENSE) © Mediavee. [diagnosing-bugs](skills/diagnosing-bugs/NOTICE), [grilling](skills/grilling/NOTICE) and [writing-for-agents](skills/writing-for-agents/NOTICE) credit the work they adapt.
