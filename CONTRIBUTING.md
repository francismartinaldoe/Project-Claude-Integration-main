# Contributing to CPI Maestro

Thanks for helping improve Maestro. This guide explains how to propose changes.

---

## What you can contribute

| Contribution | Where |
|-------------|-------|
| Lessons learned | `.claude/memory/team-learnings.md` |
| New or improved slash commands | `.claude/commands/` |
| Agent improvements | `.claude/agents/` |
| Scripts | `scripts/` |
| MCP server and orchestrator code | `src/` |
| Documentation | `README.md`, `ONBOARDING.md`, `CONTRIBUTING.md` |

---

## Contribution flow

1. **Create a branch**
   ```bash
   git checkout -b feature/my-improvement
   ```
2. **Make your changes.** Keep agent definitions and `team-learnings.md` in sync: a lesson
   only changes agent behaviour once it is also reflected in the relevant agent file.
3. **Build and check**
   ```bash
   npm run build
   ```
4. **Commit**
   ```bash
   git add <files>
   git commit -m "feat: <what you changed and why>"
   ```
5. **Push and open a pull request** against `main`. Describe the impact, especially for
   changes to agents, hooks or scripts.

---

## Adding a lesson learned

Add one bullet to the matching section of `.claude/memory/team-learnings.md`, written as a
rule ("Always…", "Never…"), with a short reason. If it changes how an agent behaves, update
that agent's file in `.claude/agents/` in the same pull request.

---

## Adding an agent or command

- Agents live in `.claude/agents/<name>.md` with a `name` and `description` front matter.
  Use the `cpi-` prefix.
- Commands live in `.claude/commands/<name>.md`. Use the `cpi-` prefix.
- When you add or rename one, also update `ONBOARDING.md`, `CLAUDE.md` and `/cpi-agents`.

---

## Never commit

- `mcp/.env.*`, `.env`, or any file with real credentials
- `scripts/cert_monitor_config.json`
- Tenant URLs, customer system hostnames, employee IDs or other internal identifiers
- Generated reports, logs and `dist/` output

The `.gitignore` covers the common cases. Check `git status` before every commit.
