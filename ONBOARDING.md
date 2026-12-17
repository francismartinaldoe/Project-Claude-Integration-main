# CPI Maestro — Onboarding Guide

This guide gets you from a fresh clone to a working set of SAP CPI agents in Claude Code.

---

## Step 1 — Prerequisites

| Requirement | How to check | Where to get it |
|-------------|-------------|----------------|
| **Git** | `git --version` | [git-scm.com](https://git-scm.com) |
| **VS Code** | Open VS Code | [code.visualstudio.com](https://code.visualstudio.com) |
| **Claude Code extension** | Search "Claude Code" in VS Code Extensions | VS Code Marketplace |
| **Node.js 18+** (20.6+ for `--env-file`) | `node --version` | [nodejs.org](https://nodejs.org) |
| **Python 3.10+** (optional, for scripts) | `python --version` | [python.org](https://python.org) |
| **SAP BTP access** | You can open the BTP Cockpit | Your BTP administrator |

---

## Step 2 — Clone and build

```bash
git clone https://github.com/francismartinaldoe/Project-Claude-Integration-main.git
cd Project-Claude-Integration-main
npm install
npm run build
```

This builds the CPI MCP server to `dist/mcp/CPI_MCP/index.js`.

Optional Python dependencies for the Excel and certificate scripts:

```bash
pip install -r scripts/requirements.txt
```

---

## Step 3 — Configure CPI credentials

```bash
mkdir -p mcp
cp mcp-credentials.example mcp/.env.dev    # required
cp mcp-credentials.example mcp/.env.test   # optional
cp mcp-credentials.example mcp/.env.prod   # optional
```

Fill each file from **SAP BTP Cockpit → Service Instances → Process Integration Runtime →
Service Keys → View Key**:

| Service Key field | Env var |
|-------------------|---------|
| `url` | `CPI_TENANT_URL` |
| `tokenurl` | `CPI_TOKEN_URL` |
| `clientid` | `CPI_CLIENT_ID` |
| `clientsecret` | `CPI_CLIENT_SECRET` |

The `mcp/.env.*` files are gitignored. Never commit them.

---

## Step 4 — Register the CPI MCP servers

Register one server per tenant in your **user** settings. Replace `<PATH-TO-REPO>` with the
absolute path of your clone, using forward slashes:

```bash
claude mcp add --scope user CPI-DEV  -- node --env-file=<PATH-TO-REPO>/mcp/.env.dev  <PATH-TO-REPO>/dist/mcp/CPI_MCP/index.js
claude mcp add --scope user CPI-TEST -- node --env-file=<PATH-TO-REPO>/mcp/.env.test <PATH-TO-REPO>/dist/mcp/CPI_MCP/index.js
claude mcp add --scope user CPI-PROD -- node --env-file=<PATH-TO-REPO>/mcp/.env.prod <PATH-TO-REPO>/dist/mcp/CPI_MCP/index.js
```

If you use Claude Desktop instead, copy the blocks from
[claude-config-example.json](claude-config-example.json) into
`%APPDATA%\Claude\claude_desktop_config.json`.

Then reload VS Code: `Ctrl+Shift+P` → **Developer: Reload Window**.

---

## Step 5 — JIRA MCP (optional)

JIRA is only used by the FlowLens JIRA Explorer mode. To enable it, register your JIRA MCP
server and authenticate:

```bash
claude mcp add --transport http --scope user jira https://<your-jira-mcp-host>/mcp
```

Then run `/mcp` in Claude Code, select `jira` and complete the login.

---

## Step 6 — Verify

In Claude chat:

```
/cpi-setup-mcp
@cpi-detective list packages in DEV
/cpi-status
```

If packages are listed, you're connected.

---

## What you now have

### Start here

```
@cpi-maestro <describe what you need>
```

Maestro routes your request to the right specialist.

### CPI agents

| Agent | Role | Try |
|-------|------|-----|
| `@cpi-maestro` | Single entry point | `@cpi-maestro is IF_CPQ ready to promote to TEST?` |
| `@cpi-flowlens` | Explain iFlows, Groovy/XSLT studio, mappings | `@cpi-flowlens explain IF_CPQ_QuoteCreate` |
| `@cpi-detective` | Monitoring, failures, trace, security | `@cpi-detective list failed messages in DEV today` |
| `@cpi-gatekeeper` | Drift comparison, health spot-checks | `@cpi-gatekeeper compare IF_CPQ between DEV and TEST` |
| `@cpi-archflow` | Design and generate iFlows | `@cpi-archflow design an integration from S/4HANA to CPQ via REST` |

### Slash commands

| Command | What it does |
|---------|-------------|
| `/cpi-agents` | Show the agent fleet |
| `/cpi-status` | Tenant health snapshot |
| `/cpi-packages` | List packages or iFlows in a package |
| `/cpi-search-iflows` | Search deployed iFlows |
| `/cpi-check-iflow-status` | Deployment status and recent runs of an iFlow |
| `/cpi-spotcheck` | GUARDIAN 8-check health spot-check |
| `/cpi-guardian-batch` / `/cpi-guardian-today` | Spot-check the watchlist / today's deployments |
| `/cpi-mirror-compare` | Compare an iFlow across tenants |
| `/cpi-mirror-batch-compare` / `/cpi-mirror-drift-report` | Watchlist comparison and drift report |
| `/cpi-rca-investigation` | Cross-tenant root-cause analysis of failures |
| `/cpi-debug-failed-message` / `/cpi-read-trace-data` / `/cpi-set-trace-level` | Debugging and tracing |
| `/cpi-cert-expiry-check` / `/cpi-weekly-cert-check` | Certificate expiry checks |
| `/cpi-describe-integration` / `/cpi-analyze-design-doc` | Architecture design from a description or document |
| `/cpi-create-excel` | Excel reports (mirror, cert) |
| `/cpi-agent-audit` | Agent audit logs |
| `/cpi-setup-mcp` | Diagnose MCP setup |

The batch commands read the watchlist in `config/iflow-watchlist.json`. Replace the example
entries with your own iFlows.

---

## Certificate expiry monitor (optional)

```bash
cp scripts/cert_monitor_config.example.json scripts/cert_monitor_config.json
# Edit scripts/cert_monitor_config.json: recipients and tenant credentials
python scripts/cert_expiry_monitor.py
```

To run it weekly on Windows, create a Task Scheduler task that starts
`scripts\run_cert_monitor.bat`. The script sends email through a logged-in Outlook session.

---

## Troubleshooting

### CPI MCP not connecting

1. **`dist/` missing**: run `npm install && npm run build`, then reload VS Code.
2. **`mcp/.env.dev` missing or empty**: copy `mcp-credentials.example` and fill in the four values.
3. **Servers not registered**: run the `claude mcp add` commands from Step 4.
4. **Project `.claude/settings.json` has an `mcpServers` block**: remove it, because it shadows your user entries.
5. **Still failing**: run `/cpi-setup-mcp` to diagnose.

### `get_artifact` / `get_iflow_content` returns 501 or 403

Your service key is missing roles. Add `AuthGroup.IntegrationDeveloper` (design-time reads)
and monitoring roles to the BTP service instance and recreate the key.

---

## Credential security rules

| Rule | Detail |
|------|--------|
| `mcp/.env.*` stays on your machine | Gitignored, never commit |
| `scripts/cert_monitor_config.json` stays on your machine | Gitignored, never commit |
| Never paste credentials in Claude chat | Claude never needs them in chat |
| Rotate if exposed | Ask your BTP administrator to rotate the service key |
