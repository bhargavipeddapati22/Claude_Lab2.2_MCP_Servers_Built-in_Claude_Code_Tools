# Lab 2.2: Concepts

**Module 2 — Tooling & Context for Coding Agents**
Connecting the Ecosystem: MCP Servers & Built-in Claude Code Tools

---

## Exercise 1 — MCP Servers (S4)

An MCP server is an external source Claude Code can call. `.mcp.json` declares two servers: `northpeak-orders` (order lookups from `data/orders.json`) and `northpeak-docs` (policy documents from `data/docs/`). Declaring more than one gives the agent several independent sources in the same session — without you copy-pasting any data.

```json
{
  "mcpServers": {
    "northpeak-orders": {
      "command": "python3",
      "args": ["mcp_servers/orders_server.py"]
    },
    "northpeak-docs": {
      "command": "python3",
      "args": ["mcp_servers/docs_server.py"]
    }
  }
}
```

**Connecting back to Lab 2.1:** the reason Claude Code reliably picks `get_order` for an order and `read_doc` for a policy question is the same reason strong tools routed correctly in Lab 2.1 — a clear name and a description that says exactly when to use it. The same interface principles apply whether the tool is one you defined yourself or one exposed by an MCP server.

---

## Exercise 2 — Built-in Tools (S5)

Glob (find files by pattern), Grep (search file contents), Read, and Edit are precise, scriptable actions on a codebase — reach for the right one instead of asking the model to "look at everything." In `sample_codebase/`, `logEvent(name, payload)` in `src/analytics.ts` is deprecated; new code should call `track({ name, props })` instead.

| Tool | Use it to |
|---|---|
| **Glob** | Find files by pattern (e.g. all `*.test.ts`) to map the project. |
| **Grep** | Search file contents for a symbol or string to locate exact call sites. |
| **Read** | Open only the file that matters (e.g. the one defining a signature). |
| **Edit** | Change part of an existing file — a minimal, targeted edit. |
| **Write** | Create a new file (or overwrite one wholesale). Use for new files, not in-place tweaks. |

**Why this specific tool order — Glob, then Grep, then Read, then Edit?** 

***Answer*** You would lose speed, precision, and confidence. Glob first identifies the relevant files, Grep pinpoints the exact locations that need changes, and Read provides only the necessary context around those matches. Reading every file wastes tokens and time, increases the chance of overlooking a call site, and makes it harder to perform a targeted, minimal edit.

**Why is updating the import part of the same minimal edit?** 

***Answer*** The call site and its import are one logical change because the new function depends on a different symbol being imported. If you rename the call but leave the old import:

- track() is undefined (or not imported), causing a runtime or compile-time error.
- The old logEvent import becomes unused, creating linting or build errors.

A minimal edit includes all changes required to keep the code correct and buildable.

**Grep found four call sites across two files. How does Grep-before-Edit change your confidence that you have migrated everything, compared with reading files top to bottom looking for calls?** 

***Answer*** Grep provides a complete inventory of matching usages before any edits begin. You know exactly how many occurrences exist (four across two files), making it easy to verify that all have been updated. Reading files manually relies on human scanning, which is slower and more likely to miss a call site, especially in larger codebases.

**You used Edit to change existing files and Write to create MIGRATION.md. Why is reaching for Write (whole new file) the wrong tool for a two-line change inside an existing file — and Edit the wrong tool for a file that does not exist yet?**

***Answer*** Each tool has a distinct purpose:

Edit modifies an existing file while preserving all unchanged content. Using Write on an existing file risks overwriting the entire file for a tiny change.
Write creates a new file with its complete contents. Using Edit on a file that doesn't exist will fail because there is no content to modify.

The rule is simple:
 - Existing file → Edit
 - New file → Write

---

## Exercise 3 — Incremental Exploration (S5)

The **find → read-only-what-matters → change** loop is what keeps an agent fast, cheap, and accurate on a real codebase. Loading everything "just in case" is the anti-pattern. This exercise renames one analytics event — `order_cancelled` → `order_canceled` (one L) — and the efficient path touches exactly one file.

- **Efficient path:** Grep for `order_cancelled` (one hit, in `src/orders.ts`) → Read only that file → Edit just that line.
- **Anti-pattern:** reading the entire codebase "just in case" — produces the identical final diff, but burns far more context getting there.

For a one-line change, the gap between the two approaches is stark enough to actually feel — which is the point of deliberately doing it the expensive way once.

---

## How the Three Pieces Reinforce Each Other

- **MCP servers (Ex 1)** give the agent good sources instead of guesses.
- **Built-in tools (Ex 2)** give it precise ways to act.
- **Incremental exploration (Ex 3)** keeps the whole thing fast, cheap, and accurate.

Wiring up sources but then reading the whole repo anyway wastes the precision the tools give you. Using the tools well but starving the agent of real sources just makes it invent plausible-sounding answers. The three only work as a combination.

---

## Common Mistakes

| Mistake | Why it matters and what to do instead |
|---|---|
| Pasting data into the chat instead of using a server. | Copy-pasted order JSON or policy text goes stale and bloats context. Declare the source in `.mcp.json` and let the agent call `get_order` / `read_doc`. |
| Server shows as not connected after `/mcp`. | Almost always the interpreter: the `python3` in `.mcp.json` must have the `mcp` package. Point the command at your venv interpreter and re-run `/mcp`. |
| Asking the model to "look at everything." | Dumping the repo wastes context and hides the signal. Glob to find, Grep to locate, Read only what matters, Edit minimally. |
| Editing the call but not the import. | Changing `logEvent(…)` to `track(…)` without updating the import leaves the file broken. The minimal edit includes the import line. |
| Reading whole files to find a symbol. | Grep finds every call site deterministically and cheaply; eyeballing files misses some and costs more. Grep first, then read narrowly. |

---

## Final Self-Check Question and Answers

**1. Where do you declare the MCP servers Claude Code should launch, and how do you confirm inside Claude Code that they connected?**

***Answer*** You declare the MCP servers in the project's .mcp.json file. This file specifies which MCP servers Claude Code should start and how to launch them.

To confirm they connected:
- Start/open the project in Claude Code.
- Verify that the MCP servers show as connected/available in Claude Code's MCP tools list or status.
- Successfully invoking an MCP tool also confirms the connection.

**2. You need an order's status and a policy rule in one answer. How many MCP sources are involved, and why is that better than pasting the data yourself?**

***Answer*** Two MCP sources are involved:

- An Orders MCP server for the order status.
- A Policy MCP server for the policy rule.

This is better because:
- The data is fetched live from the authoritative source.
- It stays up to date.
- It avoids copy-paste errors and stale information.
- The model can combine information from multiple systems automatically.

**3. Name the four built-in tools used in this lab and the one-line job of each.**

***Answer***
-  ***Glob*** – Finds files matching a filename or path pattern.
-  ***Grep*** – Searches files for text or code patterns.
-  ***Read*** – Reads the contents of selected files to understand context.
-  ***Edit*** – Makes targeted changes to existing files.

**4. You must migrate a deprecated function across a codebase. In what order do you reach for Glob, Grep, Read, and Edit — and why that order?**

***Answer***

***Order:***

-  ***Glob*** – Find the relevant files.
-  ***Grep*** – Locate every usage of the deprecated function.
-  ***Read*** – Read only the matched sections for context.
-  ***Edit*** – Apply the minimal required changes.

This order minimizes unnecessary reading, ensures every occurrence is found, provides sufficient context before editing, and reduces the risk of missing call sites.

**5. For a one-line rename, what is the efficient loop, and what does "read everything first" cost you for the same result?**

***Answer***

***Efficient loop:***

- Grep to find all occurrences.
- Read only the matching locations if context is needed.
- Edit the occurrences.
- Optionally Grep again to verify no old references remain.

Reading the entire codebase first costs:
- Extra time.
- More context/tokens than necessary.
- Lower efficiency.
- A higher chance of overlooking occurrences compared to using a targeted search.

---
