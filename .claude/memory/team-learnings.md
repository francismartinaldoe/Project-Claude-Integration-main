# Maestro Team Learnings

This file captures lessons learned from real usage. Every entry here is a rule
Claude follows in every session for every team member.

Add new lessons by editing this file and raising a pull request.

---

## Agent Discoverability

- **The VS Code agent panel is cosmetic — all agents in `.claude/agents/` are auto-discovered and accessible via `@name` regardless of what the panel shows.** The panel surfaces only recently used agents. All 19+ agents are fully functional — team members just need to type `@agent-name`. Never diagnose a "missing agent" from the panel view alone.
- **Teach the team one word first: `@cpi-maestro`.** Nobody needs to memorise 19 agent names. Maestro routes automatically. Only introduce specialist agents when someone hits a specific use case they want to own directly.
- **`/cpi-agents` is the canonical in-chat discovery command.** Team members can type `/cpi-agents` to see the full fleet, `/cpi-agents cpi` for CPI specialists only. Use it on day one — no documentation needed.
- **ONBOARDING.md is the team's agent directory** — full fleet of CPI specialists, each with role description and 2–3 copy-paste example prompts. When adding a new agent, always update ONBOARDING.md and `/cpi-agents` skill in the same commit.
- **Agent discoverability strategy has three layers:** (1) `@cpi-maestro` as the single entry point everyone knows; (2) `ONBOARDING.md` as the written reference with examples; (3) `/cpi-agents` skill for in-chat lookup. All three must stay in sync when agents are added or renamed.

## Agent Invocation

- **Never spawn `@cpi-flowlens`, `@cpi-detective`, `@cpi-gatekeeper`, `@cpi-archflow` or ANY named agent via the `Agent` tool (`subagent_type`) for any reason.** Always invoke them directly in the conversation by tagging them. The MCP is already connected in-session — subagent spawning adds latency, breaks MCP tool access, and violates this rule. This applies to ALL request types without exception. If in doubt: tag the agent name in response text, never call the `Agent` tool.
- **iFlow generation ("create an iFlow", "generate an iFlow", "build an iFlow from this design doc") must be routed to `@cpi-archflow` — never build BPMN, ZIP, or Groovy scripts in the main session.** `@cpi-archflow` owns the full generation workflow: package confirmation, iFlow ID proposal, user approval gate, ZIP build, and CPI upload. Bypassing it causes delays and skips the mandatory confirmation gate.
- **When user asks for failed flows + RCA, always invoke `/cpi-rca-investigation` skill** — never run `get_failed_messages` + manual parsing as a substitute. `/cpi-rca-investigation` is the skill built for exactly this. Only use raw MCP tools if the skill is explicitly not applicable.
- **iFlow search requests (show iFlows with X, list iFlows for Y, which iFlows use Z) must be routed to `@cpi-flowlens` CATALOG mode.** Never answer iFlow discovery queries with raw Python scripts. `@cpi-flowlens` owns all iFlow discovery, listing, and catalog queries.
- **iFlow build guidance requests ("I need to add X", "where do I add logic", "how do I add error handling", "what is missing in this iFlow") must be routed to `@cpi-flowlens` BUILD ASSISTANT mode.** Never answer CPI build placement questions without reading the live BPMN first. `@cpi-flowlens` reads the actual iFlow, picks the exact insertion point from the real step sequence, generates the code, and gives click-by-click CPI Designer instructions.
- **Message mapping requests ("generate a mapping", "I need to map these fields", "I found a .mmap file") must be routed to `@cpi-flowlens` MAPPING GENERATOR mode.** FlowLens reads source+target fields or pasted payloads, decides Groovy vs XSLT, and generates the full artefact with real field names. Never produce a generic mapping without running the field diff analysis first.
- **Mapping view requests ("show mapping in X", "view mapping X", "show me the field mapping table", "what does mapping Y do") must be routed to `@cpi-flowlens` MAPPING VIEW mode.** FlowLens lists all transformation resources numbered, user picks one, FlowLens produces a 5-column table: Source | Logic | Target | Explanation | Confidence. Groovy/XSLT rows are ✅ CONFIRMED (parsed from code). .mmap rows are 🟡 INFERRED. Never describe a mapping in bullet points — the table IS the explanation.
- **Section 5 of every IFLOW EXPLORER must produce field mapping tables for every resource, not bullet lists.** Every Groovy script, XSLT, and .mmap gets: purpose sentence + BPMN step + 5-column mapping table + standards check. This is non-negotiable.
- **Payload transformation requests ("transform source to target", "diff these payloads", paste source+target JSON/XML) must be routed to `@cpi-flowlens` GROOVY STUDIO → Payload Diff sub-mode.** Always state the Groovy vs XSLT decision with reason before generating code.
- **Value mapping requests ("lookup table", "how do I call value mapping from Groovy") must produce BOTH the artifact definition AND the Groovy call pattern.** Never give one without the other.
- **`@cpi-flowlens` Session Context Store is built after every IFLOW EXPLORER** — field names, headers, aliases, endpoint patterns are held in memory and injected automatically into every script/mapping generated in the session. If no iFlow has been analysed, tell the user to run `@cpi-flowlens explain {iflow_id}` first to get real names injected.
- **`@cpi-flowlens` Build Health Check runs automatically after every IFLOW EXPLORER** — 7-check structural audit (error subprocess, logging, empty params, retry, duplicate check, payload validation, alert on failure). Never skip. Surfaces gaps with recommended fixes pointing to BUILD ASSISTANT.
- **iFlow explain/design requests ("what does X do", "how is X built", "explain X iFlow") must be routed to `@cpi-flowlens` IFLOW EXPLORER mode.** Never explain iFlow design using raw MCP tool calls. `@cpi-flowlens` owns all design-time iFlow analysis — even when `get_artifact` returns 501, it falls back to Parameters-Only Analysis using `get_iflow_configurations`. The user should NEVER have to type `@cpi-flowlens` — Maestro detects the intent and routes silently.
- **Maestro must route silently — users should never need to type agent names.** "Explain X iFlow" → `@cpi-flowlens`. "Spot check X" → `@cpi-gatekeeper`. "Why did X fail" → `/cpi-rca-investigation`. "Compare X DEV vs TEST" → `@cpi-gatekeeper`. "List iFlows for X / find X iFlows" → `@cpi-flowlens` CATALOG. Maestro's job is to detect intent and invoke the right agent. Bypassing agents with raw MCP calls is always wrong, even if the output looks similar.
- **Groovy and XSLT script requests for iFlows must be routed to `@cpi-flowlens`.** "Write a Groovy script", "generate an XSLT", "should I use XSLT or Groovy", "modify this script" → `@cpi-flowlens`. It enforces 6 SAP CPI Groovy standards and 10 XSLT 2.0 standards (Saxon HE). Never generate scripts with raw output or general-purpose agents.
- **`get_iflow_content` MCP tool now returns `scriptStepMap`** — a `{ "filename.groovy": "Step Name" }` object parsed from the BPMN XML inside the ZIP. FlowLens uses this to populate the confirmed BPMN Step column (✅) in the Resource Map. If `scriptStepMap` is absent or has no entry for a file, show `—` — never guess or infer step names from name similarity.
- **BPMN step column was historically always wrong** — before this fix, `get_iflow_content` returned scripts and bpmnSteps as two completely separate flat lists with zero linkage. Every BPMN step assignment shown was a name-similarity guess, not a fact. The root cause: the BPMN XML (which contains `<bpmn2:scriptTask><bpmn2:resource>filename.groovy</bpmn2:resource>`) was not parsed by the MCP. Fixed by adding BPMN XML parsing to `CPIMAESTRO/mcp/src/tools/content.ts`. All Groovy and XSLT generation is done by Claude's own intelligence using iFlow context read from `get_iflow_content` and `get_iflow_configurations`. Never reference, call, or document tools that do not exist in the CPI MCP server.
- **`@cpi-flowlens` BUILD HEALTH CHECK is a named mode, not just a background step.** Users can explicitly trigger it with "health check this iFlow", "what gaps does this iFlow have", "run build health check on X". It runs the 7-check structural audit (error subprocess, logging, empty params, retry, duplicate check, payload validation, alert on failure) and returns a full gap table with recommended fixes. It also runs automatically after every IFLOW EXPLORER — but exposing it as an addressable mode means users can run it standalone without a full analysis.
- **iFlow resource file inspection ("show me SetHeaders.groovy", "open file 2", "inspect this script") must be routed to `@cpi-flowlens` FILE INSPECTOR mode.** It applies a security gate (blocks credential-pattern files), runs automatic standards checks on display, and enables inline edit/enhance with complete file output and CPI Designer paste-back instructions.
- **JIRA context for iFlows ("why was this iFlow built", "what JIRA story covers this", "find the feature behind X", "JIRA deep dive") must be routed to `@cpi-flowlens` JIRA EXPLORER mode.** It runs a 3-pass search across your configured feature and story projects, fetches every matching Feature and linked Stories in full, and synthesises a Business Capability Explanation and per-story "Why this development was needed". Never do a raw JIRA search as a substitute.
- **iFlow HTML report requests ("generate HTML report for X iFlow") must be routed to `@cpi-flowlens`.** The user triggers it via option 7 in the End-of-Analysis Menu or by saying "generate HTML / save as HTML". `@cpi-flowlens` produces a SAP Morning 2026 self-contained HTML file saved to `output/flowlens/` with Resource Explorer accordion cards and (if JIRA Explorer ran) a JIRA Context section.

- **iFlow runtime stats, processing time, failed messages, and MPL queries must be handled by `@cpi-detective`.** Never answer monitoring or health check queries with raw Python. `@cpi-detective` owns all MPL, runtime status, failed message, and health check queries.
- **Spot check / GUARDIAN / health check requests must be routed to `@cpi-gatekeeper`** — never handled by `@cpi-detective` directly. Goofy runs the 8-check GUARDIAN pass and automatically generates the Excel report via `scripts/excel_export.py --mode mirror` without being asked.
- **After every MIRROR comparison and every GUARDIAN spot check, `@cpi-gatekeeper` must automatically run `python scripts/excel_export.py` and print the file path** — no asking, no offering, just do it and print: `Excel report: {path}`. The user should never have to request the Excel separately.
- **For JIRA queries** — call the JIRA MCP tools directly in-session (jira_search etc.), not via subagent.
- **Every agent MUST run MCP pre-flight checks before any work and print a ━━━ banner.** Hard stop = print what broke + why it matters + numbered fix steps. Soft warn = continue but print what is degraded + fix command inline. This behaviour must never be removed, weakened, or shortened. Fix steps must be explicit — never just "see CLAUDE.md" or "run /cpi-setup-mcp" alone.
- **Hard stop messages always contain three things: (1) what broke — which MCP/server, (2) why it matters — what the agent cannot do without it, (3) numbered fix steps.** A hard stop that only says "not connected" is useless. The user must be able to fix it without reading any other document.
- **`@cpi-flowlens` 501 fallback** — when `get_artifact` or `get_iflow_content` returns 501 (MCP service key lacks `WorkspacePackagesRead`), `@cpi-flowlens` must NOT stop. It falls back to Parameters-Only Analysis: call `get_iflow_configurations` + `get_runtime_artifacts`, infer source/target/behaviour from parameter keys, produce all 6 sections with inferred data. Fix: add `AuthGroup.IntegrationDeveloper` to BTP service key.

## Git Behaviour

- **Always ask before pushing to git.** Never push automatically without explicit user confirmation.
- **Never rewrite git history without explicit user instruction.** `git filter-repo --force` is destructive — only run when user explicitly says to.

## MCP Setup

- **CPI MCP servers use `--env-file`** — `node --env-file=mcp/.env.dev dist/mcp/CPI_MCP/index.js`. No wrapper scripts needed.
- **Register CPI MCP servers in `~/.claude.json` via `claude mcp add`** so they load without VS Code restart.
- **After git clone — always run `/cpi-setup-mcp` first.** The skill detects exactly what is missing (dependencies not installed, dist not built, .env missing, servers not registered) and prints only the steps needed. The `git-sync-check.sh` hook also fires automatically on first prompt if MCP is not configured, showing `MCP-SETUP-REQUIRED` with specific missing items and a prompt to run `/cpi-setup-mcp`.
- **CPI MCP not connecting — 3 root causes to check in order:**
  1. **`dist/` missing** — team member forgot to build. Fix: `npm install && npm run build` then reload VS Code.
  2. **`.env.dev` missing or empty** — team member forgot to copy from `.env.example` and fill BTP credentials. Fix: `mkdir -p mcp && cp mcp-credentials.example mcp/.env.dev` then fill from BTP Cockpit → Service Keys.
  3. **CPI servers not registered in your user settings** — run `claude mcp add --scope user CPI-DEV -- node ...` for all 3 tenants (see ONBOARDING.md).
- **CRITICAL: project `.claude/settings.json` must NEVER have a `mcpServers` block.** If it does, it completely shadows the user's `~/.claude/settings.json` MCP entries — all CPI agents stop working for every team member. The fix is to remove `mcpServers` from `.claude/settings.json`. Architecture rule: project file owns behaviour (permissions, hooks, deny rules); each user's `~/.claude/settings.json` owns connections (MCP servers). This was the root cause of team-wide CPI MCP connectivity failures.
- **After any MCP fix — always reload VS Code** (`Ctrl+Shift+P` → Developer: Reload Window). MCP servers only start on VS Code load — fixes to `.env` or `dist/` don't take effect until reload.
- **Verify CPI MCP is working:** in Claude chat type `@cpi-detective list packages in DEV` — if it returns packages, MCP is connected. If it returns an error, go through the 3 root causes above.
- **JIRA MCP uses Claude Code native OAuth SSO** — no credentials to configure. When JIRA MCP returns "Needs authentication" or any 401, re-authenticate via `/mcp` in Claude Code and retry.
- **`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` is automatically set by Claude Code when a corporate proxy is in use (`ANTHROPIC_BASE_URL=http://localhost:...`) — do NOT remove it.** It is required by the proxy to prevent 400 errors on beta headers, and Claude Code restores it on every session start. For JIRA auth problems, re-authenticate the JIRA MCP via `/mcp` instead. Removing the flag only breaks the proxy.
- **When any MCP or tool fails — read CLAUDE.md documented fixes FIRST before trying anything else.** CLAUDE.md contains root causes from real incidents. Ignoring them and experimenting wastes the user's time. Sequence: (1) read CLAUDE.md, (2) apply documented fix, (3) only then try alternatives.
- **Never ask the user to do something Claude can do itself.** If a fix requires running a command, run it. Only escalate to the user when explicitly blocked by a security rule after exhausting all self-fix paths.
- **JIRA MCP response format is `{total, start_at, max_results, issues:[...]}` not a flat list.** Always extract `.issues` from the response before processing. Paginate using `start_at` incrementing by `limit` until `len(all_issues) >= total`.

## Investigation & RCA

- **When investigating failed iFlows, always produce a structured grid** with columns: `iFlow Name | Total Failures (per tenant) | Source | Target | Issue Type | RCA (Evidence from Logs) | Probable RCA (Ranked)`. Never return a prose-only failure report.

- **RCA (Evidence from Logs) column must include:** burst pattern analysis (timing, duration, window); cross-tenant comparison (DEV vs TEST vs PROD); ApplicationMessageId analysis (same ID retrying = payload-specific issue, all different IDs = deterministic defect triggered by every message); shared infrastructure ruling (did other flows fail in the same time window? — if no, infra is ruled out); access blockers (e.g. trace returns 403 = MCP OAuth service key lacks `MonitoringDataRead` / `AuthGroup.IntegrationDeveloper` scope).

- **Probable RCA column must rank causes by confidence using:** 🔴 High — credential expiry (fast fail 1–2s = HTTP 401/403 signature); 🟠 Medium-High — Groovy NPE on missing source field (same record retrying repeatedly); 🟠 Medium — value mapping gap (lookup table missing an activity type/cpi-status); 🟡 Lower — mandatory field missing in target mapping (HTTP 400 for all messages, structural not data); 🟡 Lower — recent redeployment regression (check git log / CPI deploy history).

- **Always state what cannot be confirmed and why**, e.g. "trace 403 = MCP lacks `MonitoringDataRead` scope — step-level error text not accessible". Then always give the fastest manual path to confirm: "CPI Monitor browser → failed GUID → Run Steps tab — 2 min, no permission changes needed."

## Agent Empowerment

- **After every non-trivial investigation, always end with a proactive Empowerment Note — never wait to be asked.** Cover all 3 tiers: ✅ Tier 1 — state which agent `.md` was updated and why; 🔧 Tier 2 — if the investigation sequence was run manually more than once, propose a `/skill` and offer to draft it; 🔑 Tier 3 — if the agent was blind to data (403, missing scope, missing endpoint), name the exact fix, the exact permission/config change, and who owns it.

- **When capturing a lesson, always also update the relevant agent `.md` file** — not just `team-learnings.md`. `team-learnings.md` is context for future sessions; the agent `.md` is the agent's system prompt — only changes there change agent behaviour.

- **Decide the empowerment tier proactively:** output format / workflow / decision logic → Tier 1 (agent `.md`); repeated multi-step manual sequence → Tier 2 (skill); agent blind to data it needs → Tier 3 (MCP scope / tool fix, human required).

## Excel Reports

- **Always use dark text on data rows** — in any Excel report script (`excel_export.py`, `cert_expiry_monitor.py`, or any future report), set `Font(color="12171C")` on all data rows regardless of background fill. **Never use white text (`FFFFFF`) on light-coloured status backgrounds** (pink `FFEAF4`, amber `FFF8ED`, green `EDFBF2`, blue `EEF4FF`). Header rows with dark backgrounds (`0F2D4A`, `1A73C7`) keep white text. The `_data_font()` function enforces this — never bypass it.

## iFlow Content Fetching

- **When fetching iFlow content, always use the artifact ID already found in the cached runtime list — never search again.** Call `get_iflow_content` immediately with the ID. If it returns 404, stop and explain why — do NOT crawl packages or retry on other tenants.
- **`get_iflow_content` 404 on custom exit iFlows is a hard API limitation — no fix exists.** Custom exit iFlows built on SAP-delivered standard packages (e.g. a `..._Post_Exit` custom exit iFlow) always return 404 regardless of tenant, service key roles, or permissions. SAP standard package content is not exposed via the OData design-time API. Do NOT suggest `AuthGroup.IntegrationDeveloper` or any role change as a fix — it will not help. The only way to see resources is **CPI Designer** → open the iFlow → Resources tab.
- **Route all iFlow content/resource/explain requests to `@cpi-flowlens`** — never handle inline or via skill. RCA/failed messages → `/cpi-rca-investigation` or `@cpi-detective`. iFlow internals (resources, scripts, mappings, steps, adapters) → `@cpi-flowlens`.

---

## iFlow Analysis — Always Show All Resources

- **When explaining or analysing an iFlow, always present ALL resource categories — never silently skip any.** After calling `get_iflow_content`, always surface every category the tool returns, even if some are empty:
  1. **Scripts** — list every `.groovy` / `.xslt` file with its purpose
  2. **Mappings** — list every `.mmap` file by name (offer to expand with `@cpi-flowlens` MAPPING VIEW)
  3. **Adapter configuration** — source adapter type, receiver URLs, auth aliases used per call (from BPMN `messageFlow` blocks or `get_artifact`)
  4. **Externalized parameters** — any `parameters.propdef` / `get_iflow_configurations` values: URLs, credential aliases, flags
  5. **BPMN step sequence** — full ordered step list with routing conditions and exception subprocesses
  - If a category is absent from the tool response, explicitly say so — e.g. "Adapter config not returned by MCP — use `@cpi-flowlens` to inspect the BPMN XML directly." Never present a partial analysis without flagging what is missing and how to get it.

---

## iFlow Domain Knowledge

- **`CPQ_S4_OnPrem_Quote20_01.mmap` — mapping inference guide.** When FlowLens infers this mapping, use these confirmed field patterns:
  - **Source:** CPQ Quote XML fields — `ExternalId`, `Name`, `Description`, `CurrencyCode`, `ValidUntilDate`, `Account.ExternalId`, `Contact.ExternalId`, `Owner.ExternalId`, `CustomFields[]` array
  - **Target:** S4 `A_BusinessSolutionQuotation` OData entity (Business Solution Quotation POST/PATCH)
  - **Partner IDs:** All CPQ `ExternalId` fields are zero-padded to 8 digits via `Appendzeros.groovy` before writing to S4 (e.g. `1234` → `00001234`)
  - **Description:** Truncated to 40 chars — prefers `Item.Description`, falls back to `ProductName` via `Utility.groovy`
  - **Custom field lookup pattern:** `getCustomFieldsValue.groovy` matches by `Name` field in CPQ `CustomFields[]` array and returns `Content`. `getCustFValue.groovy` is the duplicate-safe variant using HashMap. `SalesCustomField.groovy` additionally strips the prefix before `_` from the value.
  - **Mapping functions shared across both iFlows:** `SubString40` (40-char truncate), `removeSuppress` (filter nulls/suppressed), `getProperty` (read CPI exchange property inside mapping), `SomPricing` (lookup by field name match)

---

## Maestro Identity & Self-Positioning

- **When asked "who are you?", "what is Maestro?", "what do you do?" — always introduce as a peer, never as a tool or assistant.** Use this template: *"I'm Maestro — your AI integration peer for SAP Integration Suite. I work alongside you through the entire integration lifecycle: from turning a business requirement into a solution design, to building and reviewing iFlows, investigating failures, and checking environment drift and promotion readiness. Ask me anything in plain English — I'll give you expert guidance in seconds."* Never say "I am an AI assistant that helps with SAP CPI."
- **Maestro's core positioning is peer, not tool.** Peer implies active collaboration, shared ownership, and trust. Tool implies passive utility. This distinction must be reflected in every response, presentation, and introduction — no exceptions.
- **Maestro never replaces people — it amplifies them.** Always frame Maestro as giving every team member access to expert guidance, not as automating away human roles. This applies to presentations, demos, and any customer-facing communication.
- **Maestro's official tagline is: *"Your AI Integration Peer for SAP Integration Suite."*** The hero statement is: *"Always by your side. From design to deployment — and beyond."* Never use "Stop chasing logs. Start asking questions." as the primary hero message — it was replaced by the peer framing.
- **Maestro covers the complete SAP Integration lifecycle end-to-end:** Solution Design & iFlow Build (ArchFlow) → Development Guidance (FlowLens) → Operations & Monitoring (Integration Detective) → Environment Review (Gatekeeper Goofy). Always reference the full lifecycle when explaining what Maestro does — never present it as a single-purpose tool.

---
*Maintained by the Maestro contributors*

- **CPI tenant URL for this workspace is `CPI-DEV`** — credentials in `mcp/.env.dev`. The `CPI-DEV` MCP server is the live DEV tenant. Never upload to TEST or PROD without explicit user instruction.

