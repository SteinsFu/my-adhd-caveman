# `rules/` is opt-in copy-paste, not auto-loaded

This folder is **not** a client skill path. Installing the repo does not turn the style on.

| File | What it is | Who reads it automatically |
|---|---|---|
| `always-on.md` | Portable snippet | Nobody. You paste it. |
| `cursor.mdc` | Cursor rule (`alwaysApply: true`) | Cursor, **only after you copy it** to `~/.cursor/rules/` or `<repo>/.cursor/rules/` |

## Is `rules/` Cursor-only?

The **folder name** `rules/` is not a standard Agent Skills location. No Claude Code / Codex / Gemini / Hermes / Copilot scan of this repo will load these files.

The **file** `cursor.mdc` uses Cursor's `.mdc` frontmatter (`alwaysApply`). That format is Cursor-specific.

Other clients need their own always-on slot. Same policy, different file:

| Client | Where to paste `always-on.md` |
|---|---|
| Cursor | `~/.cursor/rules/my-adhd-caveman.mdc` (use `cursor.mdc`) or Settings → Rules → User Rules |
| Claude Code | `CLAUDE.md` or `~/.claude/CLAUDE.md` |
| Codex | `~/.codex/AGENTS.md` |
| Gemini CLI | `~/.gemini/GEMINI.md` (or install the extension; that path is always-on) |
| Hermes | workdir `AGENTS.md` or persona `SOUL.md` |
| GitHub Copilot | `.github/copilot-instructions.md` |
| OpenCode | `~/.config/opencode/AGENTS.md` |
| Windsurf | `.windsurf/rules/` |
| Cline | `.clinerules/` |

Full commands: [INSTALL.md](../INSTALL.md#always-on-optional).
