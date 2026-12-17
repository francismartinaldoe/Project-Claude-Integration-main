# CPI Maestro

**AI agents for SAP Cloud Integration (CPI), driven from Claude Code.**

CPI Maestro is a Claude Code workspace with specialist agents that connect to your SAP CPI
tenants (DEV / TEST / PROD) and, optionally, JIRA through MCP servers. One entry point,
`@cpi-maestro`, routes plain-English requests to the right specialist so you can:

- run iFlow health checks and compare configuration across tenants
- debug failed messages and read trace data
- explain existing iFlows, adapters, scripts and mappings
- write, review and simulate Groovy and XSLT scripts
- design new integrations and generate iFlows
- check certificate expiry and security artifacts

---

## Agents

| Agent | Role |
|-------|------|
| `@cpi-maestro` | Single entry point: decomposes the request and orchestrates the specialists |
| `@cpi-flowlens` | iFlow analysis, Groovy/XSLT studio, mapping tables, HTML reports, optional JIRA Explorer |
| `@cpi-detective` | Monitoring, failed messages, trace/debug, security, runtime status |
| `@cpi-gatekeeper` | GUARDIAN health spot-checks and MIRROR cross-tenant drift comparison |
| `@cpi-archflow` | Integration architecture design and iFlow generation in DEV |

Plus slash commands such as `/cpi-status`, `/cpi-spotcheck`, `/cpi-mirror-compare`,
`/cpi-rca-investigation` and `/cpi-cert-expiry-check`. See [ONBOARDING.md](ONBOARDING.md)
for the full list.

---

## Quick start

```bash
git clone https://github.com/francismartinaldoe/Project-Claude-Integration-main.git
cd Project-Claude-Integration-main
npm install && npm run build
mkdir -p mcp && cp mcp-credentials.example mcp/.env.dev   # fill in your BTP service key values
claude mcp add --scope user CPI-DEV -- node --env-file=<PATH-TO-REPO>/mcp/.env.dev <PATH-TO-REPO>/dist/mcp/CPI_MCP/index.js
```

Reload VS Code, then in Claude chat:

```
@cpi-maestro list packages in DEV
@cpi-maestro why did IF_CPQ_QuoteCreate fail today?
@cpi-maestro is IF_CPQ ready to promote to TEST?
```

Full setup, including TEST/PROD and JIRA: [ONBOARDING.md](ONBOARDING.md).

---

## Architecture

```
You (Claude chat in VS Code)
        │
        ▼
  @cpi-maestro ── routes ──► @cpi-flowlens · @cpi-detective · @cpi-gatekeeper · @cpi-archflow
        │
        ▼  MCP (stdio)
  CPI MCP server (src/mcp/CPI_MCP) ── one process per tenant ──► SAP CPI DEV · TEST · PROD
  JIRA MCP (optional)              ─────────────────────────────► JIRA
```

The repo also contains a standalone CLI orchestrator (`npm run dev`) that classifies intent
with the Anthropic API and dispatches to the Gatekeeper-Goofy MCP server and FlowLens. It
needs `ANTHROPIC_API_KEY` in `.env` (see [.env.example](.env.example)).

---

## Repository layout

```
.claude/agents/      Agent definitions
.claude/commands/    Slash commands
.claude/hooks/       Logging and safety hooks
.claude/memory/      team-learnings.md (rules applied every session)
config/              agent-rules.json, iflow-watchlist.json
scripts/             Excel export and certificate expiry monitor (Python)
src/mcp/CPI_MCP/     Built-in SAP CPI MCP server
src/mcp/JIRA_MCP/    Built-in JIRA MCP server
src/orchestrator/    CLI orchestrator (intent routing, context, synthesis)
agents/              Gatekeeper-Goofy standalone server, FlowLens docs
```

---

## Security

Credentials live only in local, gitignored files (`mcp/.env.*`, `.env`). Never commit
real tenant URLs, service keys or internal hostnames. See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).
