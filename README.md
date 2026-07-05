# Lab 2.2 – MCP Servers & Built-in Claude Code Tools

Learn how to build and use **MCP (Model Context Protocol) servers** with Claude Code and combine them with Claude Code's built-in tools (`Glob`, `Grep`, `Read`, and `Edit`) to solve real development tasks.

---

## Learning Objectives

- Understand the purpose of MCP servers.
- Configure multiple MCP servers using `.mcp.json`.
- Build MCP servers using the Python MCP SDK.
- Connect Claude Code to local MCP servers.
- Use multiple MCP servers in a single conversation.
- Use Claude Code's built-in tools efficiently.
- Perform targeted code migrations using Glob, Grep, Read, and Edit.
- Understand why strong tool interfaces improve tool selection.

---

## Project Structure

```
lab-2.2-mcp-and-tools/
│
├── .mcp.json                  # MCP server configuration
├── requirements.txt           # Python dependencies
│
├── data/
│   ├── docs/
│   │   ├── faq.md
│   │   ├── returns-policy.md
│   │   ├── shipping-policy.md
│   │   └── warranty.md
│   │
│   └── orders/
│       └── orders.json
│
├── mcp_servers/
│   ├── orders_server.py
│   └── docs_server.py
│
└── sample_codebase/
    ├── src/
    └── tests/
```
---

# Installation

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it:

### Windows

```bash
.venv\Scripts\activate
```

### macOS/Linux

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
```

---

# Running the Lab

1. Open the project in Claude Code.
2. Ensure `.mcp.json` is present.
3. Claude Code launches both MCP servers.
4. Verify the servers appear as connected.
5. Ask questions that require one or both MCP servers.
6. Practice using Glob, Grep, Read, and Edit on the sample codebase.

---

# Summary

This lab demonstrates two essential Claude Code capabilities:

- **Extending Claude Code with MCP servers** to access external data and functionality.
- **Using built-in code tools** to efficiently search, understand, and modify codebases.

Together, they enable Claude Code to retrieve accurate information, choose the right tools, and make precise, minimal code changes.