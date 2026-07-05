# Lab 2.2 – Initial Code Generation Phase

## Overview

Before starting the MCP exercises, use Claude Code to generate the entire lab project.The generated code will be used in the remaining exercises.

****Note:**** The lab-2.2-mcp-and-tools.zip project is not provided. Instead, you will generate the complete project using Claude Code by following the prompts in this guide.

---

## Step 1 – Create the Project

**Prompt**

```text
Create a new project named lab-2.2-mcp-and-tools. Generate the complete folder structure, empty files, requirements.txt, .mcp.json, data, mcp_servers, and sample_codebase directories needed for this lab.

Include:

- .mcp.json
- requirements.txt
- README.md
- data/
- data/docs/
- mcp_servers/
- sample_codebase/src/
- sample_codebase/tests/
```

---

## Step 2 – Generate the Orders MCP Server

**Prompt**

```text
In the lab-2.2-mcp-and-tools project, implement mcp_servers/orders_server.py as an MCP server using the Python MCP SDK. Expose get_order(order_id) and find_orders_by_email(email), loading data from data/orders.
```

---

## Step 3 – Generate the Docs MCP Server

**Prompt**

```text
In the lab-2.2-mcp-and-tools project, implement mcp_servers/docs_server.py as an MCP server using the Python MCP SDK. Expose list_docs(), read_doc(name), and search_docs(query), reading documents from data/docs/.
```

---

## Step 4 – Generate Sample Data

**Prompt**

```text
Generate data/orders.json with 8–10 realistic orders including NP-100245 and NP-100190. Create returns-policy.md, shipping-policy.md, and warranty.md.

Create realistic sample business data.

Generate data/orders.json containing 8–10 customer orders.

Each order should include:

- order id
- customer email
- status
- items
- tracking number
- delivery date

Include the following orders exactly:

- NP-100245
- NP-100190

Also create:

- returns-policy.md
- shipping-policy.md
- warranty.md

Populate each document with realistic policies.
```

---

## Step 5 – Generate the Sample TypeScript Project

**Prompt**

```text
Generate a small TypeScript project under sample_codebase using the deprecated logEvent(name, payload) API. Include analytics.ts, notifications.ts, orders.ts, and two test files.
```

---

## Step 6 – Generate the MCP Configuration

**Prompt**

```text
Generate .mcp.json to launch the northpeak-orders and northpeak-docs MCP servers using the project's Python environment to launch both servers. Ensure the configuration follows MCP best practices.
```

---

## Step 7 – Verify the Project

**Prompt**

```text
Verify the generated project. Ensure all required files exist, the MCP configuration is valid, both servers can start successfully, and report any issues found.
```

---

## Outcome

After completing these prompts, your project should contain:

- Working Orders MCP Server
- Working Docs MCP Server
- Sample order data
- Policy documents
- `.mcp.json`
- Sample TypeScript project
- Test files
