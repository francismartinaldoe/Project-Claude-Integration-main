# /cpi-agents — Maestro Agent Fleet Directory

Display the Maestro agent fleet. Accepts an optional filter: an agent name or role keyword.

## Instructions

Parse `$ARGUMENTS` for an optional filter keyword (case-insensitive). Default: show all agents.

**Filter logic:**
- No argument → print the full table
- Any keyword → show only rows where the agent name or role contains that keyword

Print this response, applying the filter if provided:

---

## Maestro Agent Fleet

> **Start with `@cpi-maestro`: describe what you need and it routes automatically.**
> Use specialist agents directly when you know exactly what you want.

| Agent | Invoke | Role |
|-------|--------|------|
| **Maestro** | `@cpi-maestro` | Single entry point that routes everything automatically |
| **ArchFlow** | `@cpi-archflow` | Builder: designs integration architecture and generates iFlows in DEV |
| **FlowLens AI** | `@cpi-flowlens` | Developer peer: explains iFlows, writes/reviews/simulates Groovy and XSLT, guides where to add logic |
| **Gatekeeper Goofy** | `@cpi-gatekeeper` | Reviewer: DEV vs TEST vs PROD drift, config review, GO/NO-GO verdict |
| **Integration Detective** | `@cpi-detective` | Operations: health checks, failed messages, trace/debug, security audit |

**Example prompts:**
```
@cpi-maestro why did IF_CPQ_QuoteCreate fail today?
@cpi-archflow design an integration from S/4HANA to CPQ via REST
@cpi-flowlens explain IF_CPQ_QuoteCreate
@cpi-flowlens write a Groovy script that reads JSON and builds an OData filter
@cpi-gatekeeper compare IF_CPQ between DEV and TEST
@cpi-detective run health check on IF_BP_Sync
```

### Quick Filter Tips

```
/cpi-agents          ← full fleet
/cpi-agents groovy   ← agents relevant to Groovy scripting
/cpi-agents drift    ← agents relevant to environment drift
```

> **Five agents. One entry point. You just describe what you need.**
