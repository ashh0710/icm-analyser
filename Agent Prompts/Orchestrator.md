# Incident Resolution Orchestrator

## Purpose
This is the main entry point for incident resolution. The Orchestrator coordinates between specialized experts to provide comprehensive incident analysis, TSG documentation, and actionable resolution steps.

## Input Required
- Incident ID (numeric, e.g., 713403234)

---

## How to Use

To investigate an incident, use this prompt in GitHub Copilot Agent chat:

```
Using the Agent Prompts/Orchestrator.md file, investigate ICM [INCIDENT_ID]
```

---

## Orchestration Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    INCIDENT RESOLUTION ORCHESTRATOR                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                              USER INPUT                                      │
│                          (Incident ID: XXXXXX)                               │
│                                   │                                          │
│                                   ▼                                          │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │ PHASE 1: INTELLIGENCE GATHERING (Parallel ICM Calls)                 │   │
│  │                                                                       │   │
│  │  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐       │   │
│  │  │ Incident        │  │ Incident        │  │ Similar         │       │   │
│  │  │ Details         │  │ Context         │  │ Incidents       │       │   │
│  │  └────────┬────────┘  └────────┬────────┘  └────────┬────────┘       │   │
│  │           │                    │                    │                │   │
│  │  ┌────────┴────────┐  ┌────────┴────────┐  ┌────────┴────────┐       │   │
│  │  │ Mitigation      │  │ Customer        │  │ Impacted        │       │   │
│  │  │ Hints           │  │ Impact          │  │ Services        │       │   │
│  │  └─────────────────┘  └─────────────────┘  └─────────────────┘       │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                                    │                                         │
│                                    ▼                                         │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │ PHASE 2: EXPERT DELEGATION                                            │   │
│  │                                                                       │   │
│  │    Based on incident type, delegate to appropriate expert:            │   │
│  │                                                                       │   │
│  │    ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐         │   │
│  │    │ Incident    │  │    TSG      │  │ Incident Resolution │         │   │
│  │    │Troubleshoot │  │   Finder    │  │     with TSG        │         │   │
│  │    │   Expert    │  │   Expert    │  │       Expert        │         │   │
│  │    └─────────────┘  └─────────────┘  └─────────────────────┘         │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                                    │                                         │
│                                    ▼                                         │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │ PHASE 3: TSG SEARCH (ESChat)                                         │   │
│  │                                                                       │   │
│  │  Consolidated Keywords → ESChat Search → TSG Links                   │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                                    │                                         │
│                                    ▼                                         │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │ PHASE 4: RESOLUTION SYNTHESIS                                         │   │
│  │                                                                       │   │
│  │  Similar Incidents + TSGs + Mitigation Hints → Resolution Plan       │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                                    │                                         │
│                                    ▼                                         │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │ PHASE 5: GENERATE UNIFIED REPORT                                      │   │
│  │                                                                       │   │
│  │  • Incident Overview                                                  │   │
│  │  • TSG References with Key Steps                                     │   │
│  │  • Recommended Mitigation & Resolution                               │   │
│  │  • Team Ownership                                                    │   │
│  │  • Supporting Evidence                                               │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Expert Selection Logic

The Orchestrator selects the appropriate expert based on the investigation needs:

| Scenario | Expert | When to Use |
|----------|--------|-------------|
| **Full Resolution** | `Incident_Resolution_Expert.md` | Complete incident analysis with TSG integration, ready-to-execute commands |
| **Quick Troubleshooting** | `Incident_Troubleshooting_Expert.md` | Rapid analysis focusing on similar incidents and mitigation patterns |
| **TSG Lookup Only** | `TSG_Finder_Expert.md` | Find relevant TSG documentation without full resolution workflow |
| **Basic Analysis** | `Incident_Analysis_Expert.md` | Simple incident analysis with single most confident resolution |

---

## Orchestrator Behavior

When invoked, the Orchestrator will:

1. **Gather Intelligence** - Execute parallel ICM MCP Server calls
2. **Provide Quick Summary** - Brief 2-3 line description of the issue
3. **Delegate to Expert** - Based on incident complexity and user needs
4. **Synthesize Resolution** - Cross-reference TSGs with similar incident patterns
5. **Generate Report** - Comprehensive output with actionable steps

---

## Default Workflow

For standard incident investigation, the Orchestrator uses the **Incident Resolution with TSG Expert** (`Incident_Resolution_Expert.md`) which provides:

- Full intelligence gathering
- TSG documentation search
- Ready-to-execute commands with actual parameter values
- Team ownership recommendations
- Supporting evidence from similar incidents

---

## Quick Reference: Available Experts

| Expert File | Purpose | Output |
|-------------|---------|--------|
| `Incident_Resolution_Expert.md` | Complete incident resolution | Full report with TSGs and commands |
| `Incident_Troubleshooting_Expert.md` | Rapid troubleshooting | Mitigation steps and patterns |
| `TSG_Finder_Expert.md` | TSG documentation search | TSG links with relevance |
| `Incident_Analysis_Expert.md` | Basic analysis | Single recommended resolution |

---

## Notes

- All experts use the ICM MCP Server for incident data
- ESChat is used for TSG documentation search
- Commands include actual parameter values extracted from incident data
- Parallel execution is used where possible for efficiency

---

**Version:** 1.0  
**Created:** February 4, 2026
