# Module 02: Optimization — Context

> **Core principle:** Scope context intentionally.

## Key Concepts

### 1. Leverage Skills and MCP Tool Discovery
GitHub Copilot can use **skills** (built-in capabilities) and **MCP (Model Context Protocol) tools** to fetch context on demand — instead of you pasting it manually.

- Use `@workspace` to let Copilot index your codebase
- Use MCP tools (e.g., database schema, API specs) so Copilot pulls structured context automatically
- Example: `/explain the customers db schema` — Copilot fetches the schema via MCP rather than requiring you to paste it

### 2. Caching
Repeated context (system prompts, large file contents) can be cached to avoid re-sending tokens on every turn.

- Keep stable instructions at the top of your prompt / instruction file — they are more likely to hit the cache
- Avoid shuffling context order between turns
- Large, frequently-referenced files benefit most from caching

### 3. Scope Context Intentionally
More context is not always better. Irrelevant context confuses the model and wastes tokens.

**Ask yourself before adding context:**
- Is this file/snippet directly relevant to the task?
- Would Copilot be worse off without it?
- Can I reference it by name instead of pasting it?

## Exercises

### Exercise 1 — MCP Tool Discovery
If you have an MCP server configured (e.g., a database schema server):

1. Open Copilot Chat
2. Type: `/explain the customers db schema`
3. Observe: Copilot fetches the schema via the tool rather than asking you to provide it

*No MCP server? Simulate by comparing these two prompts and noting which produces better results:*
- Prompt A: "Write a query to get all active users"
- Prompt B (with schema pasted): "Given this schema: [paste schema] — write a query to get all active users"

### Exercise 2 — Intentional Context Scoping
Open a large project in VS Code. For each prompt below, identify the **minimum** context needed:

1. "Fix the bug in the `parseDate` function"
2. "Add error handling to the entire API layer"
3. "Explain what this project does"

<details>
<summary>Discussion notes</summary>

1. Only the file containing `parseDate` — use `#file`
2. All files in `src/api/` — use `@workspace` with a folder reference
3. README + entry point file — broad context is justified here
</details>

### Exercise 3 — Instruction File for Caching
Restructure a prompt instruction file so that:
- The most stable, reusable instructions appear first
- Task-specific instructions appear last

This ordering maximizes cache hits.

## Tips

| Tip | Why it helps |
|-----|-------------|
| Use `#file:path` to reference files | Avoids pasting content |
| Use `@workspace` for project-wide questions | Copilot indexes efficiently |
| Place stable instructions at top of prompt file | Maximizes prompt caching |
| Avoid attaching unrelated files | Reduces noise |

---

[← Prompting](../01-prompting/README.md) | [Next: Models →](../03-models/README.md)
