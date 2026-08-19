# my-adhd-caveman

ADHD shape + caveman diction. Action first. Numbered terse steps. Fluff dies. Structure stays.

Does **not** need [i-have-adhd](https://github.com/ayghri/i-have-adhd) or [caveman](https://github.com/JuliusBrussee/caveman) installed. This file is the whole skill.

## What changes

**Before**

> Great question! Let me think about this. Your auth flow has a few moving pieces: the middleware, the token verification, and the cookie handling. Looking at `src/auth.ts`, the `verifyToken` function (around lines 42-58) seems to be using an older API. One approach would be to rewrite that function. After making the change, you'd want to run the auth tests. Hope this helps!

**After**

> Edit `src/auth.ts:42`. Change `<` to `<=` on expiry check.
>
> 1. Open `src/auth.ts`
> 2. In `verifyToken` (lines 42–58), use `<=`
> 3. Run `npm test -- auth.spec.ts`
>
> Next: run that test. Paste first failing line if any.

## Install the skill

Installing the skill **does not** turn it on for every chat. You invoke it with `/my-adhd-caveman` (Codex: `$my-adhd-caveman`).

**Any agent-skills client** (Cursor, Copilot, Windsurf, Cline, Amp, …):

```bash
npx skills add SteinsFu/my-adhd-caveman -g
```

`-g` = user-wide. Drop `-g` to install in the current project only. Add `-a cursor` (or another profile) to target one client.

**Claude Code**

```bash
claude plugin marketplace add SteinsFu/my-adhd-caveman
claude plugin install my-adhd-caveman@my-adhd-caveman
```

Then type `/my-adhd-caveman`.

**Codex**

```bash
codex plugin marketplace add SteinsFu/my-adhd-caveman --ref master
codex plugin add my-adhd-caveman@my-adhd-caveman
```

Then type `$my-adhd-caveman`.

**Gemini CLI** (opt-in command, not the extension)

```bash
mkdir -p ~/.gemini/commands
curl -fsSL https://raw.githubusercontent.com/SteinsFu/my-adhd-caveman/master/skills/my-adhd-caveman/agents/gemini.toml \
  -o ~/.gemini/commands/my-adhd-caveman.toml
```

Then type `/my-adhd-caveman`.

**Hermes**

```bash
hermes skills install SteinsFu/my-adhd-caveman/skills/my-adhd-caveman
```

Per-client install, update, and uninstall: [INSTALL.md](./INSTALL.md).

## Always-on (optional)

Skip this section if you only want the skill when you type `/my-adhd-caveman`.

Always-on is a **separate** step. Skills have no `alwaysApply`. You copy a short rule into the client's persistent instructions.

**Cursor**

```bash
mkdir -p ~/.cursor/rules
curl -fsSL https://raw.githubusercontent.com/SteinsFu/my-adhd-caveman/master/rules/cursor.mdc \
  -o ~/.cursor/rules/my-adhd-caveman.mdc
```

Or: Settings → Rules → User Rules, paste [rules/always-on.md](./rules/always-on.md).

**Everyone else:** paste [rules/always-on.md](./rules/always-on.md) into that client's instructions file (`CLAUDE.md`, `~/.codex/AGENTS.md`, `~/.gemini/GEMINI.md`, workdir `AGENTS.md`, `.github/copilot-instructions.md`, …). Table in [INSTALL.md](./INSTALL.md#always-on-optional).

**Gemini CLI exception:** `gemini extensions install https://github.com/SteinsFu/my-adhd-caveman` loads `GEMINI.md` and **is** always-on. Use the command-file install above if you want opt-in instead.

Off in a session: `stop adhd-caveman` or `normal mode`.

## `rules/` — do other clients need it?

**No.** `rules/` is copy-paste templates. No client auto-loads that folder.

- `cursor.mdc` is Cursor-only (`.mdc` + `alwaysApply`).
- Other clients never read `rules/`. They need their own instructions file. Same words, different path. Details: [rules/README.md](./rules/README.md).

## Commands

| Say | Effect |
|---|---|
| `/my-adhd-caveman` | On for this session |
| `/my-adhd-caveman lite\|full\|ultra\|wenyan-lite\|wenyan-full\|wenyan-ultra` | Diction only. Shape stays |
| `stop adhd-caveman` / `stop my-adhd-caveman` / `normal mode` | Off |

Default diction: **full**. Code, commits, PRs, docs stay normal prose.

## Credits

Combines two skills. Neither is required at runtime.

- Shape: [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) — action first, numbered steps, one next action.
- Diction: [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) — drop fluff, fragments, fewer tokens.

Conflict rule: **actionability outranks economy**. Numbered steps never get dropped to save tokens.

i-have-adhd is loosely based on *The Adult ADHD Tool Kit* by J. Russell Ramsay and Anthony L. Rostain.

## License

MIT.
