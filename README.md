# ICM Incident Resolution Agent

> **What is this?** An AI assistant that helps on-call engineers troubleshoot ICM incidents using GitHub Copilot Agent mode.

---

## 🚀 Getting Started

### What You Need
- VS Code with GitHub Copilot extension
- Access to ICM MCP Server
- Git

### Quick Setup

**Step 1: Clone & Open**
```bash
git clone <YOUR_REPO_URL>
cd "Agent Prompt"
code .
```

**Step 2: Enable MCP Server**
1. Open `.vscode/mcp.json` in VS Code
2. Start the MCP servers
3. In Copilot chat, click the **tools icon** (bottom right) → enable **"MCP Server: icm-mcp-prod"**

**Step 3: Start Investigating**
```
Using the Agent Prompts/Orchestrator.md file, investigate ICM 12344567
```
> Replace `12344567` with your incident number

---

## 📁 Project Structure

```
Agent Prompt/
├── .vscode/
│   └── mcp.json                    # MCP server config
├── Agent Prompts/
│   ├── Orchestrator.md             # 🎯 Main entry point
│   ├── Incident_Resolution_Expert.md
│   ├── Incident_Troubleshooting_Expert.md
│   ├── Incident_Analysis_Expert.md
│   └── TSG_Finder_Expert.md
└── README.md
```

### What Each File Does

| File | Purpose |
|------|---------|
| **Orchestrator.md** | Coordinates the investigation - start here |
| **Incident_Resolution_Expert.md** | Full analysis + TSG docs + ready-to-run commands |
| **Incident_Troubleshooting_Expert.md** | Quick troubleshooting from similar incidents |
| **Incident_Analysis_Expert.md** | Simple analysis with one best resolution |
| **TSG_Finder_Expert.md** | Search for troubleshooting guides only |

---

## 🔄 How It Works

```
         You enter: "investigate ICM 12345678"
                          │
                          ▼
                  ┌──────────────┐
                  │ Orchestrator │ ← Fetches incident details
                  └──────┬───────┘
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
    ┌──────────┐  ┌──────────┐  ┌──────────┐
    │Resolution│  │Troublesh.│  │ Analysis │  ... picks the right expert
    │  Expert  │  │  Expert  │  │  Expert  │
    └────┬─────┘  └────┬─────┘  └────┬─────┘
         └─────────────┼─────────────┘
                       ▼
               ┌──────────────┐
               │  TSG Search  │ ← Finds relevant docs
               └──────┬───────┘
                      ▼
               ┌──────────────┐
               │  Resolution  │ ← Summary + Commands + Next Steps
               └──────────────┘
```

### Step by Step
1. **You provide** the ICM incident number
2. **Orchestrator queries** ICM for incident details and similar incidents
3. **Analyzes** symptoms, errors, and affected services
4. **Delegates** to the appropriate expert
5. **Searches** for relevant TSG documentation
6. **Generates** a resolution report with actionable commands

---

## 👥 Available Experts

| Expert | Best For |
|--------|----------|
| **Resolution Expert** | Complete analysis with TSG + executable commands |
| **Troubleshooting Expert** | Fast pattern matching from similar incidents |
| **Analysis Expert** | Quick, single best resolution |
| **TSG Finder Expert** | Just need the documentation links |

### Feature Comparison

| Feature | Resolution | Troubleshooting | Analysis | TSG Finder |
|---------|:----------:|:---------------:|:--------:|:----------:|
| ICM Integration | ✅ | ✅ | ✅ | ✅ |
| TSG Search | ✅ | ❌ | ✅ | ✅ |
| Ready-to-Run Commands | ✅ | ❌ | ✅ | ❌ |
| Environment Variables | ✅ | ❌ | ❌ | ❌ |
| Team Ownership | ✅ | ✅ | ❌ | ❌ |
| Similar Incidents | ✅ | ✅ | ✅ | ✅ |
| Customer Impact | ✅ | ✅ | ❌ | ❌ |

---

## 🔧 MCP Server Tools

The ICM MCP Server provides these capabilities:

| Tool | What It Does |
|------|--------------|
| `get_incident_details_by_id` | Get incident title, severity, service |
| `get_incident_context` | AI summary, discussion, symptoms |
| `get_similar_incidents` | Find historical similar incidents |
| `get_mitigation_hints` | AI-recommended fixes |
| `get_ai_summary` | AI-generated summary |
| `get_incident_customer_impact` | Business impact info |
| `get_impacted_services_regions_clouds` | Affected scope |

---

## 🧪 Experimenting & Contributing

### Create a Branch
```bash
git checkout -b my-feature
```

### Test Your Changes
1. Edit files in `Agent Prompts/`
2. Run an investigation
3. Iterate based on results

### Commit & Push
```bash
git add .
git commit -m "Your changes"
git push origin my-feature
```

### 💡 Tips
- **Commit often** - Easy to rollback if something breaks
- **Start with Orchestrator** - It picks the right expert for you
- **Use Resolution Expert** for complete solutions with commands

---

## ❓ Troubleshooting

| Problem | Solution |
|---------|----------|
| MCP server not starting | Check URL in `.vscode/mcp.json` |
| Agent not responding | Ensure you're in **Agent Mode** in Copilot chat |
| No TSG results | Try broader keywords |
| Commands not working | Replace environment variables with actual values |

---

**Version:** 1.0 | **Created:** February 4, 2026
