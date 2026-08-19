# Agent guide

Map for agents installing or changing [my-adhd-caveman](https://github.com/SteinsFu/my-adhd-caveman). Canonical behavior lives in `skills/my-adhd-caveman/SKILL.md`. This file does not replace it.

## Start here

1. `README.md` — purpose, skill install vs always-on.
2. `INSTALL.md` — per-client install and always-on paths.
3. `skills/my-adhd-caveman/SKILL.md` — the skill.
4. `rules/README.md` — why `rules/` is not auto-loaded.

Do not read secrets, home-directory config, or unrelated caches. Run only commands the user asked for.

## Repository map

| Area | Location | Purpose |
|---|---|---|
| Canonical skill | `skills/my-adhd-caveman/SKILL.md` | Source of truth |
| Gemini opt-in command | `skills/my-adhd-caveman/agents/gemini.toml` | Copy to `~/.gemini/commands/` |
| Skill mirrors | `.cursor/skills/`, `.agents/skills/` | Symlinks to the canonical skill |
| Claude / Codex | `.claude-plugin/`, `.codex-plugin/`, `.agents/plugins/` | Plugin + marketplace manifests |
| Other runtimes | `plugin.json`, `gemini-extension.json`, `kimi.plugin.json`, `qwen-extension.json`, `GEMINI.md`, `package.json` | Antigravity, Gemini extension, Kimi, Qwen, Pi |
| Always-on templates | `rules/` | Opt-in copy-paste. **Not auto-loaded.** |

## Source-of-truth rules

- Change `skills/my-adhd-caveman/SKILL.md` first. Mirrors are symlinks; do not duplicate the body.
- Keep versions aligned across `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, `package.json`, and the other manifests.
- `disable-model-invocation: true` is intentional: install ≠ always-on.
- Do not add `alwaysApply` under `.cursor/rules/` in this repo. Always-on is a user copy from `rules/`.

## Install for the user

Follow `INSTALL.md` for the client they named. Default if they did not name one:

```bash
npx skills add SteinsFu/my-adhd-caveman -g
```

Do **not** copy `rules/` unless they asked for always-on.

## Credits (do not load at runtime)

- https://github.com/ayghri/i-have-adhd
- https://github.com/JuliusBrussee/caveman
