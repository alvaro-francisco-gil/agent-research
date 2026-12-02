# CONTRIBUTING.md

Instructions for anyone — human or agent — working in this repo. **Agents: read this
whole file before changing anything.** It is not called `AGENTS.md`, so no tool loads it
on its own.

## What this repo is

`agent-research` packages conventions for agent-run research as skills, for Claude Code,
Codex, Cursor, Gemini, and anything else that can read a `SKILL.md`.

Skills here describe a method, not a tool. Each rule in them exists because a real run of agents went wrong
without it; when you change one, say in the commit what failure the change prevents.

## Single source of truth

`skills/` is the only copy of any skill. Every per-agent manifest
(`.claude-plugin/`, `.codex-plugin/`, `.cursor-plugin/`, `gemini-extension.json`) points at
it rather than holding its own copy. **Never duplicate a `SKILL.md`** — a second copy is
drift waiting to happen, which is the failure this packaging exists to prevent.

## Releasing

Claude Code pins an installed plugin to the `version` in `.claude-plugin/plugin.json` and
auto-updates when it changes. **A content change that does not bump that version never
reaches existing users.** Bump it in the same commit as the content, and keep the version
identical across every per-agent manifest.

Renames go in the `renames` map in `.claude-plugin/marketplace.json`, which is
**append-only** — old entries stay forever so migration chains keep resolving.

## Allowed file types

**Every tracked file is Markdown, text, JSON, YAML or a PNG/JPEG/GIF/WebP/ICO image**
(plus `LICENSE`, `.gitignore` and `.gitkeep`), **none starts with `#!`, and none is a
symlink.** The directory refused agent-record 1.4.0 for its two tracked skill links
(`LOCAL_CODE_NOT_READ`: "an install might not keep" a link). Anthropic's plugin directory unpacks the whole repo and refuses any other file
— scripts, programs, package-manager config — from an organization it has not verified,
which a personal account is not. Dev tooling counts. Never add a script, not even under
`scripts/` or for CI only: put a check in `.github/workflows/validate.yml` as a step of a
line or two. A long program inside the YAML is the same script by another name. CI enforces
this list.

## Writing style for skills

Skills here are read by agents, in context, competing for attention with everything else
loaded. So:

- The `description` is the trigger. It decides whether the skill loads at all. Spend it on
  when to use the skill, not on caveats.
- State the rule, then the anti-pattern. Agents follow "never do X" better than prose.
- No repo-specific assumptions. If a line only makes sense in the author's repos, it is a
  bug — this ships to strangers.

## Local agent discovery

This file is `CONTRIBUTING.md`, not `AGENTS.md`, on purpose. Anthropic's plugin directory
refuses a repo that tracks any `AGENTS.md`, `CLAUDE.md` or `CLAUDE.local.md` (any case) or a
`.claude/rules`, `.claude/skills`, `.claude/commands` or `.claude/agents` folder, so none of
them may be committed here, and CI fails if one is. Claude Code and Codex therefore don't load
these instructions by themselves: point your agent at this file before it starts.

Published skill sources stay in `skills/`. For local discovery while working in
this repo, `.agents/skills` points to that directory and `.claude/skills` points
to `.agents/skills`. Both links are **untracked and gitignored**, because the
plugin directory refuses a repo that tracks a symlink. A fresh clone has none;
create them once:

```bash
mkdir -p .agents .claude && ln -s ../skills .agents/skills && ln -s ../.agents/skills .claude/skills
```

Do not put copied skills in either discovery directory, and never commit the links.
