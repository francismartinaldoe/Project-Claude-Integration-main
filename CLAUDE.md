# CPI Maestro — Claude Code Workspace

A Claude Code workspace with AI agents that connect to SAP Cloud Integration (CPI)
tenants and, optionally, JIRA through MCP servers. Everything is driven from Claude
chat in VS Code; no UI or server is needed.

**Start with `@cpi-maestro` for everything.** It routes to the right specialist
automatically.

---

## Before you start: configuration

The CPI agents need credentials for at least one tenant. See [ONBOARDING.md](ONBOARDING.md)
for the full steps. In short:

```bash
npm install && npm run build
mkdir -p mcp
cp mcp-credentials.example mcp/.env.dev    # required
cp mcp-credentials.example mcp/.env.test   # optional
cp mcp-credentials.example mcp/.env.prod   # optional
```

Fill each file from **SAP BTP Cockpit → Service Instances → Process Integration Runtime →
Service Keys → View Key**:

| BTP Service Key field | Env var |
|----------------------|---------|
| `url` | `CPI_TENANT_URL` |
| `tokenurl` | `CPI_TOKEN_URL` |
| `clientid` | `CPI_CLIENT_ID` |
| `clientsecret` | `CPI_CLIENT_SECRET` |

Then register the MCP servers in your **user** settings (see `/cpi-setup-mcp`).

| Missing | Agents that stop working |
|---------|------------------------|
| `mcp/.env.dev` | All CPI agents |
| `mcp/.env.test` | `@cpi-detective` (TEST), `@cpi-gatekeeper` (DEV↔TEST comparison) |
| `mcp/.env.prod` | `@cpi-detective` (PROD), `@cpi-gatekeeper` (PROD comparisons) |
| JIRA MCP | JIRA Explorer mode in `@cpi-flowlens` |

---

## CRITICAL: Team learnings — always apply

`.claude/memory/team-learnings.md` contains lessons learned from real usage.
**Read and apply every rule in that file in every session.** These rules take
precedence over default behaviour.

---

## CRITICAL: Agent invocation rules

**CPI agents must be invoked directly in-session, never as background subprocesses.**

- ✅ Invoke `@cpi-flowlens`, `@cpi-detective`, `@cpi-gatekeeper`, `@cpi-archflow` directly in the conversation
- ❌ Never use the Agent tool to spawn them as background subprocesses

**Why:** the CPI MCP servers (`CPI-DEV`, `CPI-TEST`, `CPI-PROD`) are already connected in
the session. A background agent starts a new subprocess without the MCP connection, which
causes long delays and failures.

---

## The agents

| Agent | Invoke with | What it does |
|-------|------------|--------------|
| **Maestro** | `@cpi-maestro` | Single entry point. Breaks your request into tasks, runs the right agents in parallel, in sequence or conditionally, and returns one answer. |
| **Gatekeeper Goofy** | `@cpi-gatekeeper` | Cross-tenant drift comparison (MIRROR), GUARDIAN health spot-checks, promotion readiness |
| **FlowLens AI** | `@cpi-flowlens` | iFlow design analysis, adapter/script explanation, Groovy/XSLT generate/modify/simulate, field mapping tables, HTML reports, optional JIRA Explorer |
| **Integration Detective** | `@cpi-detective` | Message monitoring, failed messages, trace/debug, security, runtime status |
| **ArchFlow** | `@cpi-archflow` | Design integration architecture and generate iFlows in DEV |

### Which agent to use

| Request | Agent |
|---------|-------|
| **Anything** | `@cpi-maestro` (recommended) |
| Compare DEV vs TEST / drift / MIRROR | `@cpi-gatekeeper` |
| Health check / spot-check an iFlow | `@cpi-gatekeeper` |
| Explain how an iFlow is built | `@cpi-flowlens` |
| Generate or modify a Groovy / XSLT script | `@cpi-flowlens` |
| Design a new integration / generate an iFlow | `@cpi-archflow` |
| Failed messages / trace / debug | `@cpi-detective` or `/cpi-rca-investigation` |
| Certificates / keystores / security audit | `@cpi-detective` or `/cpi-cert-expiry-check` |
| JMS queues / data stores / variables | `@cpi-detective` |
| List packages / artifacts / runtime status | `@cpi-detective` |

### Quick examples

```
@cpi-maestro why did IF_CPQ_QuoteCreate fail today?
@cpi-maestro is IF_CPQ ready to promote to TEST?
@cpi-gatekeeper compare UpdateOpportunity from DEV to TEST
@cpi-flowlens explain the ExampleQuoteUpdate iFlow
@cpi-flowlens generate a Groovy script that reads a JSON body and builds an OData filter
@cpi-detective list all failed messages in DEV today
@cpi-archflow design an integration from S/4HANA to Salesforce via REST
```

Type `/cpi-agents` to see the fleet in chat.

---

## MCP servers

| MCP server | Purpose |
|------------|---------|
| `CPI-DEV` | SAP CPI development tenant (required) |
| `CPI-TEST` | SAP CPI test tenant (optional) |
| `CPI-PROD` | SAP CPI production tenant (optional, read-only use) |
| `jira` | JIRA (optional, used by FlowLens JIRA Explorer) |

The CPI servers run the built-in MCP server in this repo (`dist/mcp/CPI_MCP/index.js`),
one process per tenant, each with its own `--env-file`. See
[claude-config-example.json](claude-config-example.json).

**Credentials live only in `mcp/.env.*` on your machine.** They are gitignored and must
never be committed. The project `.claude/settings.json` must never contain an
`mcpServers` block, because it would shadow each user's own entries.

### Adding a tenant

Register another server pointing to its own env file, for example:

```bash
claude mcp add --scope user CPI-UAT -- node --env-file=<PATH-TO-REPO>/mcp/.env.uat <PATH-TO-REPO>/dist/mcp/CPI_MCP/index.js
```

No code changes are needed; the agents work with any configured server name.

---

## Project layout

```
.claude/
  agents/            ← Agent definitions (cpi-maestro, cpi-flowlens, cpi-detective, cpi-gatekeeper, cpi-archflow)
  commands/          ← Slash commands (/cpi-status, /cpi-spotcheck, /cpi-mirror-compare, ...)
  hooks/             ← Logging, credential check and safety hooks
  assets/            ← iFlow BPMN template, CPI OData entity definitions
  memory/            ← team-learnings.md
config/              ← Runtime config (agent-rules.json, iflow-watchlist.json)
scripts/             ← Python helpers (Excel export, certificate expiry monitor)
src/
  agents/            ← Agent classes used by the CLI orchestrator
  mcp/CPI_MCP/       ← Built-in SAP CPI MCP server
  mcp/JIRA_MCP/      ← Built-in JIRA MCP server
  orchestrator/      ← Intent routing, context, Maestro engine
  services/          ← Credential and JIRA services
  tools/             ← Tool definitions grouped by category
  transport/         ← MCP and HTTP clients
agents/
  gatekeeper-goofy/  ← Standalone GUARDIAN/MIRROR MCP server + CLI
  flowlens-ai/       ← FlowLens documentation
```
