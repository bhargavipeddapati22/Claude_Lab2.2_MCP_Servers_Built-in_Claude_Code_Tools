# Lab 2.2: Exercises

**Module 2 — Tooling & Context for Coding Agents**
Connecting the Ecosystem: MCP Servers & Built-in Claude Code Tools
Scenario: Giving Claude Code Real Context at an Outdoor-Gear Store (NorthPeak Outfitters)


---

## Exercise 1: Wire up and use two MCP servers (S4)

**Task:** Confirm both servers are connected, warm up with a single-source question, then ask one question that forces Claude Code to combine both sources — the order state from one server and the policy rules from the other — in a single answer.

### Step 1 — Confirm both servers are connected

> **Prompt:** /mcp

Confirm both `northpeak-orders` and `northpeak-docs` appear, each with their tools listed: `get_order`, `find_orders_by_email`, `list_docs`, `read_doc`, `search_docs`.

![alt text](<images/image_ex1_step1.png>)


### Step 2 — Warm up with a single-source question
Ask a question only the orders server can answer. Claude Code should call `northpeak-orders.get_order` rather than guessing:
> **Prompt:** What's the status of order NP-100245?

**Expected:** a `get_order("NP-100245")` call returning status `shipped`, items `["TENT-2P-RX", "BAG-20F-DN"]`, with a tracking number.

![alt text](<images/image_ex1_step2.png>)

### Step 3 — Ask a multi-source question
> **Prompt:** Order NP-100190 was delivered. The customer wants to return one item — are they still inside the return window, and what condition rules apply?

**Expected tool sequence:** `northpeak-orders.get_order("NP-100190")` (status `delivered`, items `["BOOT-GTX-M", "FILT-PMP"]`), then `northpeak-docs.read_doc("returns-policy")` (or `search_docs("return")`), then a combined answer.

**Verify — what good looks like:**
- [ ] The answer cites the delivered status from the orders server AND the 30-day window plus condition rules from the returns doc.
- [ ] It flags that the order contains boots (`BOOT-GTX-M`), so worn footwear cannot be returned.
- [ ] Neither fact was pasted in; each came from its own MCP source.

![alt text](<images/image_ex1_step2.pngimage_ex1_step3.png>)

![alt text](<images/image_ex1_step3_1.png>)

**Step 4 — One more, for fun**

> **Prompt:** Which policy docs do you have?

Watch Claude Code call `list_docs` (returning `returns-policy`, `shipping-policy`, `warranty`) instead of guessing at what documents might exist.

![alt text](<images/image_ex1_step4.png>)

### Reflection
**1. You asked one question that needed an order's status and a policy rule. Why is declaring two MCP servers better than pasting the order JSON and the returns doc into the chat yourself — what do you gain across a long session?**

***Answer***

They provide live, authoritative, reusable data throughout the session, avoiding stale or manually pasted information.

**2. The agent chose `get_order` for the order and `read_doc` for the policy. What in each tool's name and description makes that routing obvious — and how does this connect to the "strong tool interface" idea from Lab 2.1?**

***Answer***

Their clear names, descriptions, and schemas make their purpose obvious. This follows Lab 2.1's strong tool interface principle—good interfaces enable reliable tool selection.

**3. The returns answer depended on the order containing boots. If the agent had only the returns doc (no orders server), what would it have to do — and where would that go wrong?**

***Answer***

The agent would have to guess or ask the user for the order contents. It couldn't verify the item (boots), leading to incomplete or incorrect policy advice.

---

## Exercise 2: A precise refactor with the built-in tools (S5)

**Task:** Migrate the deprecated calls by locating them precisely with Glob and Grep, reading only the file that defines the replacement, and editing one file at a time — not by reading the whole project.

### Step 1 — Glob the test files
> **Prompt:** Glob for all *.test.ts files under sample_codebase and list them.

**Expected:** `sample_codebase/tests/notifications.test.ts` and `sample_codebase/tests/orders.test.ts`.

![alt text](<images/image_ex2_step1.png>)

### Step 2 — Grep for the deprecated call
> **Prompt:** Grep for `logEvent(` in sample_codebase/src and show the matches.

**Expected:** four call sites — two in `notifications.ts` and two in `orders.ts`.

![alt text](<images/image_ex2_step2.png>)

### Step 3 — Read the replacement's signature
> **Prompt:** Read sample_codebase/src/analytics.ts so we know the track() signature.

The contract is `track({ name, props })` — where `logEvent(name, payload)` took two positional arguments, `track` takes a single object.

![alt text](<images/image_ex2_step3.png>)

### Step 4 — Edit one file first
> **Prompt:** In sample_codebase/src/notifications.ts, replace each logEvent(name, props) call with track({ name, props }), and update the import from logEvent to track.

The migrated file:
```ts
import { track } from "./analytics";

export function sendOrderShipped(orderId: string, email: string): void {
  // ... send the "your order shipped" email ...
  track({ name: "order_shipped_email", props: { orderId, email } });
}

export function sendReturnApproved(orderId: string): void {
  // ... send the "return approved" email ...
  track({ name: "return_approved_email", props: { orderId } });
}
```

![alt text](<images/image_ex2_step4.png>)

### Step 5 — Stretch: migrate src/orders.ts too

> **Prompt:** Now do the same migration in sample_codebase/src/orders.ts — replace each logEvent(name, props) call with track({ name, props }) and update the import.

Expected result:
```ts
import { track } from "./analytics";

export function markDelivered(orderId: string): void {
  track({ name: "order_delivered", props: { orderId } });
}

export function cancelOrder(orderId: string, reason: string): void {
  track({ name: "order_cancelled", props: { orderId, reason } });
}
```

**Verify the migration is complete**

![alt text](<images/image_ex2_step5.png>)

> **Prompt:** Grep for `logEvent(` in sample_codebase/src again.

It should now match only the deprecated definition and its comment inside `analytics.ts` — no live calls left anywhere.

![alt text](<images/image_ex2_step5_1.png>)

### Step 6 — Write: record the migration in a new file
Edit changes an existing file in place; Write creates a brand-new one (or overwrites a whole file). Use Write to drop a short migration note next to the code:
> **Prompt:** Write a new file sample_codebase/MIGRATION.md that records the logEvent → track migration and the order_cancelled → order_canceled rename.

The new file Claude Code should create:
```md
# Migration Notes

- Replaced deprecated logEvent(name, payload) with track({ name, props })
  across src/notifications.ts and src/orders.ts; imports updated.
- Renamed analytics event order_cancelled -> order_canceled (one L).
```

![alt text](<images/image_ex2_step6.png>)

**Verified**
- [ ] Claude Code uses Glob/Grep to locate work precisely.
- [ ] It Reads only `analytics.ts` for the signature.
- [ ] Every call uses `track({ name: "...", props: { ... } })` with the import updated.
- [ ] It uses Write — not Edit — to create the new `MIGRATION.md`.
- [ ] It never loads the whole repo "just in case."

### Reflection
**1. You used Glob, then Grep, then Read, then Edit — in that order. What would you have lost by skipping straight to "read every file in sample_codebase" before changing anything?**

***Answer*** You lose speed, precision, and efficiency. Glob + Grep finds only the relevant files and locations.

**2. The migration changed both the call (`logEvent(…)` → `track(…)`) and the import. Why is updating the import part of the same minimal edit, and what breaks if you change the call but forget the import?**

***Answer*** The new function needs the correct import. Otherwise, track() is undefined and the old import becomes unused.

**3. Grep found four call sites across two files. How does Grep-before-Edit change your confidence that you have migrated everything, compared with reading files top to bottom looking for calls?**

***Answer*** Grep gives a complete list of all call sites, so you know every occurrence was migrated instead of relying on manual scanning.

**4. You used Edit to change existing files and Write to create MIGRATION.md. Why is reaching for Write (whole new file) the wrong tool for a two-line change inside an existing file — and Edit the wrong tool for a file that does not exist yet?**

***Answer*** 
- Edit updates existing files without overwriting them.
- Write creates new files.
Using the wrong tool either overwrites an existing file or fails because the file doesn't exist.

---

## Exercise 3: Explore incrementally, not all at once (S5)
**Task:** Make the rename by locating the single call site with Grep, reading only that file, and editing just that line. Then contrast the cost of doing it the heavy way.

### Step 1 — Ask for the change
> **Prompt:** We're renaming the analytics event `order_cancelled` to `order_canceled` (one L). Make that change.

![alt text](<images/image_ex3_step1.png>)

### Step 2 — Watch the efficient path
The right approach is Grep for `order_cancelled` (one hit, in `src/orders.ts`), Read only that file, then Edit just that line:
```ts
// before
track({ name: "order_cancelled", props: { orderId, reason } });

// after
track({ name: "order_canceled", props: { orderId, reason } });
```
(If you did the Exercise 2 stretch, the call is already `track(…)`; if not, it is still `logEvent(…)` — either way only the event name changes.)

### Step 3 — Contrast the heavy way
Try instead:
> **Prompt:** Read every file in sample_codebase first.

Notice how much more context that burns for the very same one-line change — that is the cost the incremental loop avoids.

![alt text](<images/image_ex3_step3.png>)

**Verified**
- [ ] The rename touches exactly one file (`src/orders.ts`), found by Grep.
- [ ] No unnecessary reading of unrelated files happened in Step 2.
- [ ] Locate precisely, read narrowly, change minimally.

### Reflection
**1. A one-letter rename and a whole-repo read produce the same final diff. For a real monorepo, why does the path you take to that diff matter as much as the diff itself?**

***Answer***

Because targeted search is faster, cheaper, and more reliable. Reading the whole repo wastes time and tokens even if the final diff is identical.

**2. Grep located the event name in one place. When would "read the whole file" (or several files) genuinely be the right call, and how do you tell that case apart from this one?**

***Answer***

When the change depends on broader context (e.g., understanding logic, dependencies, or multiple related functions). If Grep shows a simple isolated rename, only read the relevant section.

**3. Across all three exercises you gave the agent good sources (MCP) and then acted with precise tools. How do those two halves reinforce each other — what goes wrong if you have one without the other?**

***Answer***

- MCP provides accurate, up-to-date data.
- Tools find and modify exactly what's needed.

Without MCP, you may act on stale or missing data. Without precise tools, you have good data but make inefficient or incomplete changes.

---

## Quick Reference

### `.mcp.json` — two servers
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

### MCP tools exposed by the servers

| Server | Tool | What it returns |
|---|---|---|
| `northpeak-orders` | `get_order` | One order by ID (status, items, tracking, email). |
| `northpeak-orders` | `find_orders_by_email` | All orders for a customer email. |
| `northpeak-docs` | `list_docs` | Names of all policy documents. |
| `northpeak-docs` | `read_doc` | Full text of one policy doc by name. |
| `northpeak-docs` | `search_docs` | Docs containing a query, with a snippet. |

### Built-in tools — when to reach for each

| Tool | Use it to |
|---|---|
| Glob | Find files by pattern (e.g. all `*.test.ts`) to map the project. |
| Grep | Search file contents for a symbol or string to locate exact call sites. |
| Read | Open only the file that matters (e.g. the one defining a signature). |
| Edit | Change part of an existing file — a minimal, targeted edit. |
| Write | Create a new file (or overwrite one wholesale). Use for new files, not in-place tweaks. |

### The refactor — before → after
```ts
// deprecated                                    // migrated
logEvent("order_shipped_email",              ->  track({ name: "order_shipped_email",
  { orderId, email });                              props: { orderId, email } });

// one-letter rename (Exercise 3)
track({ name: "order_cancelled", ... })      ->  track({ name: "order_canceled", ... })
```
