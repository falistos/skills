# UI sources

A catalogue of places to take real, working UI from, used by `design-pipeline` phase 4. Paths below are relative to this directory.

## Routing

| Need | Load |
|---|---|
| Find a component, any component; browse registries | `discovery.md` |
| Chat UI, tool calls, reasoning, approvals, voice, agent canvas | `ai-interfaces.md` |
| Shaders, gradients, grain, motion, easing, tokens, type, colour | `craft.md` |
| Study how a real design system is built; token architecture | `design-systems.md` |
| Project is not React — Django, Rails, Laravel, Astro, plain HTML, Vue, Svelte | `non-react.md` |


## Ground rules

- **Install components, don't rewrite them from memory**: use the CLI or fetch canonical markdown (`discovery.md`). Galleries render code through JS, so fetched HTML is not a reliable source.
- **Check the stack first.** This ecosystem is mostly React + Tailwind + Motion; otherwise go to `non-react.md`.

## The base layer

The base is **shadcn/ui** unless a reason says otherwise: nearly every source distributes through its registry protocol.

```bash
pnpm dlx shadcn@latest init                 # once per project
pnpm dlx shadcn@latest add button           # official registry, no config
pnpm dlx shadcn@latest add @magicui/globe   # third-party, needs a namespace
```

Declare third-party namespaces in `components.json`:

```json
{ "registries": { "@magicui": "https://magicui.design/r/{name}.json" } }
```

Suggest the official MCP server (`npx shadcn@latest mcp init --client claude`, works with any shadcn-compatible registry) when the user will pull components repeatedly in one project.
