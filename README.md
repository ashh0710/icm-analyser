# ICM Incident Resolution Agent

This project provides an AI-powered agent to assist on-call engineers with troubleshooting ICM incidents. The agent leverages GitHub Copilot Agent mode with Model Context Protocol (MCP) servers to analyze incidents and provide diagnostic insights.

## Getting Started

### Prerequisites
- Visual Studio Code with GitHub Copilot extension installed
- Access to ICM MCP Server
- Git installed on your development machine

### Setup Instructions

#### 1. Clone the Repository
Clone the repository to your local development box:

```bash
git clone <YOUR_REPO_URL>
cd "Agent Prompt"
```

Open the project in Visual Studio Code:
```bash
code .
```

#### 2. Open GitHub Copilot Agent Chat
1. Open the GitHub Copilot chat window in VS Code (you can press `Ctrl+Alt+I` or click the Copilot icon in the sidebar)
2. Switch to **Agent Mode** by selecting the agent option in the chat interface

#### 3. Start the MCP Servers
1. Locate and open the `.vscode/mcp.json` file in your workspace
2. Start the MCP (Model Context Protocol) servers as configured
   - The MCP servers provide the agent with access to ICM diagnostic tools and data sources
   - Ensure all required servers are running before proceeding
3. When using GitHub Copilot Agent, ensure the ICM MCP tool is selected. Click on the tools icon in the bottom right of the GHCP chat window and look for the "MCP Server: icm-mcp-prod" entry.

#### 4. Investigate an Incident
Once the MCP servers are running, you can kick off an agent investigation by typing a prompt in the Copilot chat window:

```
Using the Agent Prompts/Orchestrator.md file, investigate ICM 12344567
```

Replace `12344567` with your actual ICM incident number. The agent will use the orchestrator to coordinate between specialized experts to analyze the incident.

## Project Structure

```
Agent Prompt/
├── .vscode/
│   └── mcp.json                           # MCP server configuration for GitHub Copilot Agent mode
├── Agent Prompts/
│   ├── Orchestrator.md                    # Main orchestrator that coordinates investigations
│   ├── Incident_Resolution_Expert.md      # Full resolution with TSG integration
│   ├── Incident_Troubleshooting_Expert.md # Rapid troubleshooting based on similar incidents
│   ├── Incident_Analysis_Expert.md        # Basic analysis with single best resolution
│   └── TSG_Finder_Expert.md               # TSG documentation search expert
├── README.md                              # This file
└── (legacy files)                         # Original prompt files (can be removed)
```

### Folder Descriptions

- **.vscode/** - VS Code workspace settings
  - `mcp.json` - MCP server configuration for GitHub Copilot Agent mode

- **Agent Prompts/** - Incident analysis agent prompts
  - `Orchestrator.md` - Main orchestrator agent that coordinates investigations
  - `Incident_Resolution_Expert.md` - Complete incident resolution with TSG integration and ready-to-execute commands
  - `Incident_Troubleshooting_Expert.md` - Rapid troubleshooting focusing on similar incidents
  - `Incident_Analysis_Expert.md` - Basic analysis providing single most confident resolution
  - `TSG_Finder_Expert.md` - TSG documentation search and retrieval

## Investigation Flow

The following diagram shows how a typical investigation flows through the orchestrator and various experts:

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

### Investigation Steps

1. **User initiates investigation** - Engineer provides ICM incident number
2. **Orchestrator queries ICM** - Fetches incident details, context, and similar incidents
3. **Incident analysis** - Extracts symptoms, errors, affected services
4. **Expert delegation** - Hands off to the appropriate specialist expert
5. **TSG search** - Finds relevant troubleshooting guides via ESChat
6. **Resolution synthesis** - Cross-references TSGs with similar incident patterns
7. **Output generation** - Produces formatted resolution report with commands

## Available Experts

The Incident Resolution Agent uses specialized experts for different types of investigations. Each expert follows a structured workflow with visual investigation flow diagrams.

| Expert | File | Use When |
|--------|------|----------|
| **Incident Resolution Expert** | `Incident_Resolution_Expert.md` | Complete incident analysis with TSG integration and ready-to-execute commands |
| **Incident Troubleshooting Expert** | `Incident_Troubleshooting_Expert.md` | Rapid troubleshooting based on similar incident patterns |
| **TSG Finder Expert** | `TSG_Finder_Expert.md` | Find relevant TSG documentation without full resolution workflow |
| **Incident Analysis Expert** | `Incident_Analysis_Expert.md` | Basic analysis providing single most confident resolution |

### Expert Features Comparison

| Feature | Resolution Expert | Troubleshooting Expert | TSG Finder | Analysis Expert |
|---------|-------------------|------------------------|------------|-----------------|
| Full ICM Integration | ✅ | ✅ | ✅ | ✅ |
| TSG Search | ✅ | ❌ | ✅ | ✅ |
| Ready-to-Execute Commands | ✅ | ❌ | ❌ | ✅ |
| Environment Variable Setup | ✅ | ❌ | ❌ | ❌ |
| Team Ownership Recommendation | ✅ | ✅ | ❌ | ❌ |
| Similar Incident Analysis | ✅ | ✅ | ✅ | ✅ |
| Customer Impact Analysis | ✅ | ✅ | ❌ | ❌ |

## MCP Configuration

This project includes MCP (Model Context Protocol) server configuration:

| File | Tool | Description |
|------|------|-------------|
| `.vscode/mcp.json` | **VS Code GitHub Copilot** | Configuration for GitHub Copilot Agent mode in VS Code |

### ICM MCP Server Tools

| Tool | Purpose |
|------|---------|
| `get_incident_details_by_id` | Core incident data (title, severity, service, etc.) |
| `get_incident_context` | AI summary, discussion entries, symptoms |
| `get_similar_incidents` | Historical similar incidents |
| `get_mitigation_hints` | AI-recommended mitigations |
| `get_ai_summary` | AI-generated incident summary |
| `get_incident_customer_impact` | Business impact analysis |
| `get_support_requests_critsit` | Support tickets and SevA |
| `get_impacted_s500_customers` | S500 customer exposure |
| `get_impacted_ace_customers` | ACE customer exposure |
| `get_impacted_services_regions_clouds` | Scope analysis |

## Experimentation and Development

We encourage you to experiment with prompt files to improve the agent's capabilities:

### Creating Your Own Branch
```bash
git checkout -b your-feature-branch-name
```

### Testing Changes
1. Modify prompt files (`.md` files in `Agent Prompts/`) to refine agent behavior
2. Test your changes by running investigations with the agent
3. Iterate and refine based on results

### Committing Changes
When you're satisfied with your changes:

```bash
git add .
git commit -m "Descriptive message about your changes"
git push origin your-feature-branch-name
```

## Best Practices

### 💾 Save and Commit Often
**Tip**: When using GitHub Copilot Agent for modifying prompt files, save and commit your changes frequently to your branch. This allows you to:
- Easily rollback unexpected or unwanted changes
- Track the evolution of your prompts
- Collaborate more effectively with the team
- Recover quickly from errors

Recommended workflow:
```bash
# After making changes
git add .
git commit -m "Incremental change: <what you changed>"

# If something goes wrong
git log --oneline  # Find the commit before the issue
git reset --hard <commit-hash>  # Rollback to that commit
```

### 📝 Investigation Best Practices
- Start with the **Orchestrator** for guided investigation
- Use **Incident Resolution Expert** for complete, actionable resolutions
- Use **Incident Troubleshooting Expert** for quick pattern analysis
- Use **TSG Finder Expert** when you just need documentation links
- Use **Incident Analysis Expert** for simple, single-resolution output

## Troubleshooting

- **MCP servers not starting**: Check that the ICM MCP server URL in `.vscode/mcp.json` is correct and accessible
- **Agent not responding**: Verify that you're in Agent Mode in the GitHub Copilot chat
- **No TSG results**: Try broader search keywords or check ESChat connectivity
- **Commands not working**: Ensure all environment variables are populated with actual values from the incident

---

**Version:** 1.0  
**Created:** February 4, 2026
