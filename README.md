# ICM Incident Resolution Agent

AI-powered agent for ICM incident troubleshooting using GitHub Copilot Agent mode.

## Usage

**Input:**
```
Using the Agent Prompts/Orchestrator.md file, investigate ICM <INCIDENT_ID>
```

**Output:**
- Incident summary with root cause analysis
- Relevant TSG documentation
- Ready-to-execute remediation commands
- Team ownership recommendations
- Supporting evidence from similar incidents

---

## Investigation Flow

```
                                    USER INPUT
                                   (Incident ID)
                                        │
                                        ▼
                        ┌───────────────────────────────┐
                        │     ORCHESTRATOR              │
                        │   (Orchestrator.md)           │
                        └───────────────────────────────┘
                                        │
                        ┌───────────────┴───────────────┐
                        ▼                               ▼
            ┌─────────────────────┐         ┌─────────────────────┐
            │  Query ICM Incident │         │  Query Similar      │
            │  (ICM MCP Server)   │         │  Incidents          │
            └─────────────────────┘         └─────────────────────┘
                        │                               │
                        └───────────────┬───────────────┘
                                        ▼
                        ┌───────────────────────────────┐
                        │  Analyze Incident Details     │
                        │  (Context, Symptoms, Errors)  │
                        └───────────────────────────────┘
                                        │
                                        ▼
                        ┌───────────────────────────────┐
                        │  Select Appropriate Expert    │
                        └───────────────────────────────┘
                                        │
            ┌───────────────┬───────────┴───────────┬───────────────┐
            ▼               ▼                       ▼               ▼
     ┌─────────────┐ ┌─────────────┐ ┌─────────────────┐ ┌─────────────┐
     │  Incident   │ │  Incident   │ │      TSG        │ │  Incident   │
     │ Resolution  │ │Troubleshoot │ │     Finder      │ │  Analysis   │
     │   Expert    │ │   Expert    │ │     Expert      │ │   Expert    │
     └──────┬──────┘ └──────┬──────┘ └────────┬────────┘ └──────┬──────┘
            │               │                 │                 │
            │    Full TSG   │  Quick Pattern  │   TSG Search    │  Single Best
            │   Integration │    Analysis     │      Only       │  Resolution
            │               │                 │                 │
            └───────────────┴────────┬────────┴─────────────────┘
                                     ▼
                        ┌───────────────────────────────┐
                        │   TSG Documentation Search    │
                        │   (ESChat - SRE CRT TSGs)     │
                        └───────────────────────────────┘
                                     │
                                     ▼
                        ┌───────────────────────────────┐
                        │     FORMULATE RESOLUTION      │
                        │   Cross-reference patterns    │
                        └───────────────────────────────┘
                                     │
                                     ▼
                        ┌───────────────────────────────┐
                        │      OUTPUT: Resolution       │
                        │  ┌─────────────────────────┐  │
                        │  │ • Incident Summary      │  │
                        │  │ • TSG Documentation     │  │
                        │  │ • Ready-to-Execute Cmds │  │
                        │  │ • Team Ownership        │  │
                        │  │ • Supporting Evidence   │  │
                        │  └─────────────────────────┘  │
                        └───────────────────────────────┘
```
