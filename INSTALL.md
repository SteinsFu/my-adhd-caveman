# Install

Two separate steps:

1. **Install the skill** — it is available. Nothing changes until you type `/my-adhd-caveman` (Codex: `$my-adhd-caveman`).
2. **Always-on** (optional) — copy a short rule into the client's persistent instructions. Skip this if you want opt-in only.

Canonical skill file: [`skills/my-adhd-caveman/SKILL.md`](./skills/my-adhd-caveman/SKILL.md).

---

## 1. Install the skill

### One command (most clients)

Works with Cursor, Copilot, Windsurf, Cline, Amp, and any harness the [skills CLI](https://github.com/vercel-labs/skills) supports:

```bash
npx skills add SteinsFu/my-adhd-caveman -g
```

| Flag | Meaning |
|---|---|
| `-g` | User-wide (`~/.cursor/skills`, etc.) |
| (no `-g`) | Current project only |
| `-a cursor` | One client profile |
| `-y` | No prompts |

Without `-g`, `npx skills add` writes to the folder you run it from. Cursor will not see a project-local install unless that project is the one you have open.

**Manual copy** (any client that reads Agent Skills):

```bash
git clone https://github.com/SteinsFu/my-adhd-caveman
mkdir -p ~/.cursor/skills
cp -R my-adhd-caveman/skills/my-adhd-caveman ~/.cursor/skills/
```

Swap `~/.cursor/skills` for your client's skills dir (`.agents/skills`, `~/.copilot/skills`, `~/.hermes/skills`, `~/.config/zed/skills`, …).

New chat, type `/my-adhd-caveman`.

---

### Claude Code

```bash
claude plugin marketplace add SteinsFu/my-adhd-caveman
claude plugin install my-adhd-caveman@my-adhd-caveman
```

Verify: `claude plugin list`. Invoke: `/my-adhd-caveman`.

Update: `claude plugin marketplace update my-adhd-caveman`

Uninstall:

```bash
claude plugin uninstall my-adhd-caveman
claude plugin marketplace remove my-adhd-caveman
```

---

### Cursor

```bash
npx skills add SteinsFu/my-adhd-caveman -a cursor -g -y
```

Or copy `skills/my-adhd-caveman/` to `~/.cursor/skills/my-adhd-caveman/`.

Verify: new Agent chat → type `/` → `my-adhd-caveman` listed.

Update: `npx skills update my-adhd-caveman -g`

Uninstall: `npx skills remove my-adhd-caveman -g`

---

### Codex

```bash
codex plugin marketplace add SteinsFu/my-adhd-caveman --ref master
codex plugin add my-adhd-caveman@my-adhd-caveman
```

Invoke: `$my-adhd-caveman`. Codex does not auto-activate.

Verify: `codex plugin list`

Uninstall:

```bash
codex plugin remove my-adhd-caveman
codex plugin marketplace remove my-adhd-caveman
```

---

### Gemini CLI

Two routes. **Command = opt-in. Extension = always-on.**

**Opt-in (command):**

```bash
mkdir -p ~/.gemini/commands
curl -fsSL https://raw.githubusercontent.com/SteinsFu/my-adhd-caveman/master/skills/my-adhd-caveman/agents/gemini.toml \
  -o ~/.gemini/commands/my-adhd-caveman.toml
```

Type `/my-adhd-caveman` in a new session.

**Always-on (extension):** skip this unless you want every Gemini CLI session shaped:

```bash
gemini extensions install https://github.com/SteinsFu/my-adhd-caveman
```

Uninstall command: `rm ~/.gemini/commands/my-adhd-caveman.toml`

Uninstall extension: `gemini extensions uninstall my-adhd-caveman`

---

### Hermes

```bash
hermes skills install SteinsFu/my-adhd-caveman/skills/my-adhd-caveman
```

Lands in `~/.hermes/skills/`. Type `/my-adhd-caveman` next session.

```bash
hermes skills list
hermes skills update my-adhd-caveman
hermes skills uninstall my-adhd-caveman
```

---

### GitHub Copilot

```bash
npx skills add SteinsFu/my-adhd-caveman -a github-copilot -g
```

Or copy to `~/.copilot/skills/my-adhd-caveman/`.

---

### OpenCode

OpenCode reads `skills/` natively.

```bash
npx skills add SteinsFu/my-adhd-caveman -a opencode -g -y
```

Or copy `skills/my-adhd-caveman/` into `.agents/skills/` (project) or your OpenCode skills dir.

---

### Qwen Code

```bash
qwen extensions install SteinsFu/my-adhd-caveman
```

Type `/my-adhd-caveman`. Installing the extension does not change output until you invoke the skill.

---

### Kimi Code CLI

In a Kimi session: `/plugins` → Custom → paste `https://github.com/SteinsFu/my-adhd-caveman` → Trust and install.

Invoke: `/skill:my-adhd-caveman`

---

### Antigravity

```bash
agy plugin install https://github.com/SteinsFu/my-adhd-caveman
```

---

### Pi

```bash
pi install https://github.com/SteinsFu/my-adhd-caveman
```

---

## 2. Always-on (optional)

Do this **only** if you want the style on every chat with no `/my-adhd-caveman`.

Skills never always-apply. Always-on = a **rule / instructions file**, not the skill folder.

Portable text: [`rules/always-on.md`](./rules/always-on.md). Cursor wrapper: [`rules/cursor.mdc`](./rules/cursor.mdc).

The `rules/` folder in this repo is **not auto-loaded**. Copy it yourself.

| Client | Copy to |
|---|---|
| Cursor | `~/.cursor/rules/my-adhd-caveman.mdc` (use `rules/cursor.mdc`) or Settings → Rules → User Rules |
| Claude Code | `~/.claude/CLAUDE.md` or project `CLAUDE.md` |
| Codex | `~/.codex/AGENTS.md` |
| Gemini CLI | Use the **extension** install above, or paste into `~/.gemini/GEMINI.md` |
| Hermes | Workdir `AGENTS.md` or persona `SOUL.md` |
| GitHub Copilot | `.github/copilot-instructions.md` |
| OpenCode | `~/.config/opencode/AGENTS.md` |
| Windsurf | `.windsurf/rules/my-adhd-caveman.md` |
| Cline | `.clinerules/my-adhd-caveman.md` |
| Zed | `~/.config/zed/AGENTS.md` |

**Cursor one-liner:**

```bash
mkdir -p ~/.cursor/rules
curl -fsSL https://raw.githubusercontent.com/SteinsFu/my-adhd-caveman/master/rules/cursor.mdc \
  -o ~/.cursor/rules/my-adhd-caveman.mdc
```

Open a **new** chat after copying. Mid-session rules often miss the file.

Off in a session: `stop adhd-caveman` / `stop my-adhd-caveman` / `normal mode`.

Remove always-on: delete the file you copied (Cursor: `rm ~/.cursor/rules/my-adhd-caveman.mdc`). The skill stays installed.

---

## Do other clients need `rules/`?

**No.** See [rules/README.md](./rules/README.md).

- `rules/cursor.mdc` is Cursor-specific (`.mdc` + `alwaysApply: true`).
- Claude Code, Codex, Gemini, Hermes, Copilot, OpenCode do **not** scan repo `rules/`.
- They need the snippet pasted into *their* instructions file.

---

## Verify

1. Skill installed: `/` autocomplete shows `my-adhd-caveman` (Codex: `$my-adhd-caveman`).
2. Invoke it. Ask: "Why does a React component re-render when I pass an inline object prop?"
3. First line should be the action or cause, not "Great question."
4. Multi-step answers should be numbered.

Always-on check: **new** chat, no slash command, same question. If you get a preamble, the rule file is in the wrong path or this session started before the copy.

---

## Troubleshooting

**Skill missing after `npx skills add`.** New chat. Confirm the folder landed where that client scans (`~/.cursor/skills/` for Cursor). Use `-g` for user-wide. Frontmatter `name` must match the folder name.

**`/my-adhd-caveman` not in autocomplete.** Restart the agent. Plugin index is read at startup.

**Always-on did nothing.** You installed the skill only. Copy `rules/` into the client's instructions path. New chat.

**Gemini already always-on.** You installed the extension. Use the command-file install instead, then `gemini extensions uninstall my-adhd-caveman`.

**Want the old skills too.** Fine. This skill is self-contained. If `caveman` or `i-have-adhd` are also always-on, they will fight. Turn those always-on rules off.
