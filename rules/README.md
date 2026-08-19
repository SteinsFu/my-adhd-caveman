# `rules/`

Copy-paste templates for always-on. This folder is not a client skill path. Installing the repo does not turn the style on.

| File           | What it is                                                                                |
| -------------- | ----------------------------------------------------------------------------------------- |
| `always-on.md` | Portable snippet. Paste it into a client's instructions.                                  |
| `cursor.mdc`   | Cursor rule (`alwaysApply: true`). Copy to `~/.cursor/rules/` or `<repo>/.cursor/rules/`. |

## Always-on paths

The folder name `rules/` is not a standard Agent Skills location. Claude Code, Codex, Gemini, Hermes, and Copilot do not load these files from this repo.

`cursor.mdc` uses Cursor's `.mdc` frontmatter (`alwaysApply`). That format is Cursor-specific.

Always-on for other clients uses the same policy in a different file:

| Client         | Where to paste `always-on.md`                                                             |
| -------------- | ----------------------------------------------------------------------------------------- |
| Cursor         | `~/.cursor/rules/my-adhd-caveman.mdc` (use `cursor.mdc`) or Settings → Rules → User Rules |
| Claude Code    | `CLAUDE.md` or `~/.claude/CLAUDE.md`                                                      |
| Codex          | `~/.codex/AGENTS.md`                                                                      |
| Gemini CLI     | `~/.gemini/GEMINI.md` (or install the extension; that path is always-on)                  |
| Hermes         | workdir `AGENTS.md` or persona `SOUL.md`                                                  |
| GitHub Copilot | `.github/copilot-instructions.md`                                                         |
| OpenCode       | `~/.config/opencode/AGENTS.md`                                                            |
| Windsurf       | `.windsurf/rules/`                                                                        |
| Cline          | `.clinerules/`                                                                            |

Full commands: [INSTALL.md](../INSTALL.md#always-on-optional).
