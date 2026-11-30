---
name: oh-my-opencode-slim
description: Install, configure, and use the oh-my-opencode-slim multi-agent plugin for OpenCode (Orchestrator, Explorer, Oracle, Council, Librarian, Designer, Fixer, Observer). Use whenever the user mentions oh-my-opencode-slim, omo-slim, OpenCode multi-agent setup, agent presets, /preset, council, background agents, delegating to @explorer/@oracle/@fixer, multiplexer panes (tmux/zellij/herdr/cmux/kitty/wezTerm), or wants to tune models per agent, even if they don't name the plugin.
---

# oh-my-opencode-slim

Agent orchestration plugin for OpenCode. One Orchestrator plans work and dispatches specialist agents as background tasks, then reconciles the results. Each job goes to the agent best suited for it, balancing quality, speed and cost. Models can be mixed across any providers.

Repo: https://github.com/alvinunreal/oh-my-opencode-slim (MIT) · Site: https://ohmyopencodeslim.com

## 1. Install

```bash
bunx oh-my-opencode-slim@latest install      # or: npx oh-my-opencode-slim@latest install
```

Useful flags:
- `--preset=opencode-go` makes the OpenCode Go preset active (default is `openai`)
- `--companion=yes` enables the floating desktop status window

Run from master (for latest code or contributing):

```bash
git clone https://github.com/alvinunreal/oh-my-opencode-slim.git ~/repos/oh-my-opencode-slim
cd ~/repos/oh-my-opencode-slim && bun install && bun run build
bun dist/cli/index.js install
# update later: git pull && bun install && bun run build
```

The installer adds the plugin to the `plugin` array in `~/.config/opencode/opencode.json` and generates `~/.config/opencode/oh-my-opencode-slim.json`.

## 2. After install

1. `opencode auth login` (log in to the providers you want)
2. `opencode models --refresh` (list models OpenCode can see)
3. Edit `~/.config/opencode/oh-my-opencode-slim.json` and set a model per agent
4. Start `opencode` and run `ping all agents` to verify every agent responds. If one fails, check provider auth and config.

## 3. The agents

| Agent | Role | Model guidance |
|---|---|---|
| orchestrator | Plans, schedules background specialists, reconciles, verifies | Strongest planning/judgment model |
| explorer | Codebase reconnaissance | Fast, cheap |
| oracle | Architecture advice, hard debugging, code review | Strongest high-reasoning model |
| council | Runs several models in parallel, synthesizes one verdict | Strong synthesizer + diverse councillors across providers |
| librarian | External docs and knowledge lookup | Fast, cheap |
| designer | UI/UX implementation and polish | Strong at frontend and visual judgment |
| fixer | Scoped implementation from a concrete plan | Reliable coding model |
| observer (optional) | Read-only analysis of images, screenshots, PDFs | Vision-capable model |

Delegate manually with `@agentName <task>`.

**Council is deliberately not auto-called** (highest cost). Ask for it explicitly, e.g. `run a council on these two architectures`, or mention `council` / `@council` / `consensus`. The procedure is injected once per session at the first trigger. Disable with `disabled_hooks: ["council-inject"]`.

**Observer is disabled by default.** Enable it with `"disabled_agents": []` plus an `observer` model when the Orchestrator model isn't multimodal. The `opencode-go` preset does this automatically. `image_routing`: omit or `"auto"` (capability-aware; non-vision chains save images to `.opencode/images/<session>/` and route to Observer) or `"direct"` (always inline). Saved images are not auto-deleted. On OpenCode v2, subagents dispatching `@observer` need `"experimental": { "subagent_depth": 2 }` in the opencode config.

## 4. Config

File: `~/.config/opencode/oh-my-opencode-slim.json` (JSONC supported). Project overrides: `.opencode/oh-my-opencode-slim.json[c]`, inherited from ancestor directories (v2 walks to filesystem root; v1 stops at the Git worktree boundary). Closer settings win. `OPENCODE_DISABLE_PROJECT_CONFIG` disables the project walk.

Default shape:

```jsonc
{
  "$schema": "https://unpkg.com/oh-my-opencode-slim@latest/oh-my-opencode-slim.schema.json",
  "preset": "openai",
  "presets": {
    "openai": {
      "orchestrator": { "model": "openai/gpt-6-sol", "variant": "high", "skills": ["*"], "mcps": ["*", "!context7"] },
      "oracle":       { "model": "openai/gpt-6-astra", "variant": "high", "skills": ["simplify"], "mcps": [] },
      "librarian":    { "model": "openai/gpt-6-luna", "variant": "low", "skills": [], "mcps": ["context7", "gh_grep"] },
      "explorer":     { "model": "openai/gpt-6-luna", "variant": "low", "skills": [], "mcps": [] },
      "designer":     { "model": "openai/gpt-6-luna", "variant": "medium", "skills": [], "mcps": [] },
      "fixer":        { "model": "openai/gpt-6-luna", "variant": "high", "skills": [], "mcps": [] }
    }
  }
}
```

Notes:
- Skill and MCP assignments are **permission grants**. An agent only gets what it is given: an explicit list, `"*"` for all, `"!name"` to deny.
- Presets can inherit with `extends` (single parent). Example: a `design` preset extends `base` and overrides only the designer model.
- Switch the whole team's models at runtime with `/preset`. On v2 hosts, new child dispatches pick up the new inference fields; on v1 reload OpenCode. A malformed config keeps the last-known-good state.
- Global disable switches exist for tools, MCPs, agents, skills, hooks and slash commands (e.g. `disabled_agents`, `disabled_hooks`).
- Treat bundled presets as guidelines; they go stale. Verify model IDs with `opencode models --refresh`.
- Other presets: OpenAI, OpenCode Go, Author's, and a ~$30/month mixed-provider preset (Codex Plus + Copilot Pro). See `docs/*-preset.md` in the repo.

## 5. Bundled skills

Registered in-process at load (updates apply on restart, nothing copied to disk). A same-named directory under `~/.config/opencode/skills/` overrides the bundled version.

| Skill | Purpose | Invoke |
|---|---|---|
| `codemap` | Hierarchical repo maps so agents don't re-read everything | `run codemap` |
| `deepwork` | Structured workflow for large, risky, multi-phase sessions with review gates | `/deepwork <task>` |
| `verification-planning` | Plans a project-specific evidence path before non-trivial changes | automatic |
| `simplify` | Behavior-preserving simplification | ask, or during review (oracle) |
| `worktrees` | Git worktrees (`.slim/worktrees/`) as isolated lanes for risky/parallel work | `work in a worktree` |
| `clonedeps` | Clone dependency source locally to inspect library internals | `clone dependencies` |
| `reflect` | Turn repeated workflow friction into reusable skills/agents/config | `/reflect` |
| `oh-my-opencode-slim` | Configure and safely improve the plugin setup itself | ask to tune your setup |

## 6. Other features

- **Multiplexer integration** (strongly recommended, since background agents are the default workflow): auto-opens each agent in its own Tmux, Zellij, Herdr, cmux, kitty or WezTerm pane. On OpenCode v2 it works with the shared background service or an explicit `--server`; `--standalone` hosts cannot host panes.
- **Companion**: optional floating desktop window showing active agents.
- **Custom agents**: custom prompts, models, MCP access and delegation rules (`docs/configuration.md#custom-agents`); project-local variants in `docs/project-local-customization.md`.
- **ACP agents**: connect external ACP-compatible agents (Claude Code ACP, Gemini ACP) as delegatable subagents. Choose the inner model per call: `acp_run(agent: "claude-code", model: "<advertised selector>", prompt: "...")`, or in task text `Inner ACP selector: <selector>` after `@claude-code`. The selector is ACP-advertised, not `provider/model`; errors never silently fall back.
- **Interview**: browser-based Q&A that turns a rough idea into a markdown spec, then `/implement`.
- **Marketplace**: install and manage community agent packages; changes apply after reloading OpenCode.
- **Code intelligence**: LSP tools, AST-aware search across 25 languages, and built-in MCPs `context7` (docs) and `gh_grep` (GitHub code search).

## 7. How to help the user

- **Installing**: run the install command, then walk through section 2. Don't assume provider auth is done.
- **Choosing models**: follow the guidance table. Put strength in orchestrator and oracle, speed and low cost in explorer and librarian. Check model IDs against `opencode models --refresh` rather than trusting the README's names.
- **Editing config**: back up the JSON first, keep the `$schema` line, and change one preset at a time. Remind the user that prompt/tool/policy/skill/MCP changes may need a full OpenCode reload.
- **Troubleshooting**: failing agent → check auth and the model ID; panes not opening → check multiplexer config and v2 host mode; skill not available to an agent → check that agent's `skills` array.
- **Details not covered here** (full option reference, marketplace, v2 compatibility, background orchestration scheduler rules): read the repo's `docs/` folder (`configuration.md`, `skills.md`, `council.md`, `multiplexer-integration.md`, `opencode-v2-compatibility.md`, `background-orchestration.md`) or the orchestrator prompt in `src/agents/orchestrator.ts`. The README warns that presets and model names change often, so verify against the current repo.
