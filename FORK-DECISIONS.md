# Fork decisions

How this fork diverges from upstream, and what a sync must preserve.

## Standing policy: upstream-owned paths stay pristine

Upstream owns `plugins/**`, `.claude-plugin/**`, and `README.md`. This fork keeps them byte-identical to upstream — take upstream verbatim on every conflict; a local edit there is a bug. All fork identity lives in fork-only paths: `pi/**` (the pi skills mirror below), `package.json` (the pi package manifest for that mirror; upstream ships none), `.github/**`, `.agents/**`, `AGENTS.md`, `FORK-DECISIONS.md`, `docs/agents/issue-tracker.md` (the tracker doc `AGENTS.md` points at; upstream ships none), `scripts/check-sync-invariants.ts`.

Former plugins deltas (the fold of build-iterated-agentic-loop into design-control-loop, `disable-model-invocation` flags, pi-frontmatter on rpi agents, `@v5` action bumps) were reverted on 2026-11-19; their surviving value moved into `pi/**`. History: cbd2577 (fold), 2dff993 (bumps), 9aa7158 (rpi agents).

## The pi skills mirror (`pi/skills/`, fork-only)

`pi/skills/<name>/` is the pi-facing mirror of plugin skills. Pi loads it as a local package: the root `package.json` declares `pi.skills: ["./pi/skills"]`, and `~/.pi/agent/settings.json` lists `../../pets/humanlayer-skills` with a `+pi/skills/<name>/SKILL.md` allowlist — no `~/.pi/agent/skills/*` symlinks. Never merge into these copies: on sync, re-derive from upstream and re-apply the delta.

- `show-me` — adapted: every HTML artifact must ship a dark/light theme toggle; drop-in wiring in `references/theme-toggle.html` (meta `color-scheme` state, `:root:has()` mapping, `light-dark()` palette, FOUC guard).
- `design-control-loop`, `build-iterated-agentic-loop` — adapted: pi runner template in `agent-runner-templates.md` (`pi --print` writes the final reply to stdout; `--tools` is the permission scope), `$SKILLBASE` line, `.agents/skills/` preferred for actuator skills, `disable-model-invocation: true`, and `setup-node`/`upload-artifact` at `@v5` in `references/workflow-template.yml` (upstream ships deprecated `@v4`). Kept as two separate skills, as upstream ships them.
- `rpi` — the pi port (moved from `pi/rpi`): pi tool names in bundled agents under `references/subagents/` — all five `~/.pi/agent/agents` symlinks (codebase-analyzer, codebase-locator, codebase-pattern-finder, outline-implementer-agent, researcher) point there — every agent lists `codemode` (additive, never a replacement: a codemode-only child binds an empty sandbox); `codebase-analyzer` carries `model: zai/glm-5.3-flash` with `thinking: low`; workflow documents are written in Russian (machine-facing text stays English). Upstream's `web-search-researcher` is replaced by the local `researcher.md`: it searches through codemode (`mcp__brave_search__brave_web_search`, served by the user-level `~/.pi/agent/mcp.json`) and carries its own `model: deepseek/deepseek-flash` with `thinking: high`.
- `visual-pr` — upstream verbatim plus `disable-model-invocation: true` (the flag no longer exists in `plugins/`).
- `narrow-react-prop-types` — upstream verbatim.
- `improve-claude-md` — intentionally not mirrored.

`scripts/check-sync-invariants.ts` guards plugin shape (conflict markers, frontmatter); the mirror is re-derived per this list.
