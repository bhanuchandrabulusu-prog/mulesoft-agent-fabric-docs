# MuleSoft Agent Fabric Documentation Corpus

A complete, LLM-ready knowledge base of MuleSoft Agent Fabric documentation — 22 doc sets, ~770K words, covering all five pillars: Discover, Orchestrate, Govern, Observe, and Enterprise Actionability.

## What's in here

| Category | Files | Coverage |
|----------|-------|----------|
| **Core Platform** | `core-anypoint-code-builder.txt`, `core-exchange.txt`, `core-omni-gateway.txt`, `core-agent-visualizer.txt`, `core-monitoring.txt`, `core-api-manager.txt`, `core-general-home.txt` | Agent networks, YAML spec, Exchange registry, Flex Gateway policies, Agent Visualizer, agentic metrics/traces |
| **Protocol Connectors** | `conn-a2a.txt`, `conn-mcp.txt`, `conn-agentforce.txt` | A2A protocol, MCP server/client, Agentforce integration |
| **AI Connectors** | `ai-chain.txt`, `ai-inference.txt`, `ai-vectors.txt`, `ai-amazon-bedrock.txt`, `ai-einstein.txt`, `ai-openai.txt`, `ai-google-gemini.txt` | LLM and vector DB integrations |
| **Enterprise Actionability** | `ent-idp.txt`, `ent-rpa.txt`, `ent-partner-manager.txt` | Document processing, RPA, B2B partner integration |
| **Dev Tooling** | `dev-mulesoft-mcp-server.txt`, `dev-connector-builder.txt` | MCP server tools for IDEs, custom connector building |

## How to use

### NotebookLM
Upload all `.txt` files as sources to a new notebook for interactive Q&A and audio overviews.

### Claude Project
Upload the smaller topic-specific files as Project Knowledge. The large platform docs (`core-anypoint-code-builder.txt`, `core-omni-gateway.txt`) may exceed project limits — upload those to Google Drive for on-demand access instead.

### Direct reference
Ask Claude to fetch any file from this repo by URL when you need it in a conversation.

## Refreshing the corpus

Run the included download script to pull the latest docs from `docs.mulesoft.com`:

```bash
chmod +x download-all-docs.sh
./download-all-docs.sh
```

The script uses MuleSoft's `llms-full.txt` system — machine-readable, full-text documentation files published at `https://docs.mulesoft.com/{product}/llms-full.txt`. All URLs are verified against the master index at `https://docs.mulesoft.com/llms.txt`.

## Source

All content is sourced from [docs.mulesoft.com](https://docs.mulesoft.com) and is subject to Salesforce/MuleSoft documentation terms. The `SKILL.md` file contains a reusable skill definition for automating this process for other MuleSoft topics.
