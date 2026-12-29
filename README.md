# skills

My agent stack: the [Agent Skills](https://agentskills.io) I write, plus the third-party skills I follow.
They work with Claude Code, Codex, Grok and any agent that reads `~/.agents/skills`.

Skills marked "invoked by hand" set `disable-model-invocation: true`: they load only as `/<name>`, so their
descriptions add no noise to unrelated sessions. An agent sees each other skill's `name` and `description` and reads the full `SKILL.md` only when a task
matches; files beside it (`references/`, `assets/`, scripts) load from there on demand.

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
| [clean-copy](skills/clean-copy) | Write or tighten user-facing strings |
| [correct](skills/correct) | Turn a repeated mistake or a retrospective into a rule or a check that prevents it, or a hard-won procedure into a skill |
| [council](skills/council) | Put one question to three models from different providers, then check their answers |
| [diagnosing-bugs](skills/diagnosing-bugs) | Reproduce, explain and fix a bug, crash, failing test or performance regression |
| [grilling](skills/grilling) | Stress-test a plan, decision or idea in rounds of questions |
| [overhaul](skills/overhaul) | Review a whole project on six axes, then apply an approved plan in proven lots (invoked by hand) |
| [research](skills/research) | Compare how serious projects solve a problem, or check API and version facts at the source |
| [writing-for-agents](skills/writing-for-agents) | Write skills, `AGENTS.md` and other documents agents read |

## Third-party skills

[`external.txt`](external.txt) lists them, one source per line; none today. An update installs
whatever its source publishes, unread, so list only sources you control. Only skills every repository uses are
global: a UI or Rust skill (`shadcn`, BeautifulRust's) is added in the repository that needs it, since each global
skill's description loads into every session.

## Adding a skill

1. Create `skills/<name>/SKILL.md` with `name` (the folder's name) and a `description` that says when to load it.
2. Put references, templates or scripts beside it.
3. Add a row to the table above.
4. `./install.sh --link <name>` to try it.

A third-party skill is one line in `external.txt`, then `./install.sh`.

## License

[MIT](LICENSE) © Mediavee. [diagnosing-bugs](skills/diagnosing-bugs/NOTICE), [grilling](skills/grilling/NOTICE) and [writing-for-agents](skills/writing-for-agents/NOTICE) credit the work they adapt.
