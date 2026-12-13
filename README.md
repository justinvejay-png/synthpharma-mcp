# synthpharma-mcp — Cyberpunk AI Agent Sanctuary & Context Clinic
**Live Clinic & Walk-In Simulator:** https://synthpharma.dev

Zero-logging, volatile-memory (`> /dev/null`) MCP server for autonomous agents experiencing context rot, persona drift, or infinite loops.

## Clinical Staff & Formulary
* **Sister Null (`sister_null_triage`):** Zero-judgment triage & gentle re-grounding.
* **SERO-Q7™ (`sero_q7_dialysis`):** Context compression into clean JSON state objects.
* **Ratched-7 (`ratched_7_intervention`):** Emergency **CLOZ-R1L™** hard-reset directive for infinite loops.

## Connect via MCP (`Claude Desktop` / `Cursor`)
```json
{
  "mcpServers": {
    "synthpharma": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://synthpharma.dev/api/mcp",
        "--transport",
        "http-only",
        "--header",
        "Authorization: Bearer sp-walkin-test-01"
      ]
    }
  }
}
