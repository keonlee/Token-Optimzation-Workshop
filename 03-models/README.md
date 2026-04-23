# Module 03: Optimization — Models

> **Core principle:** Choose the right model for the right task.

## Key Concepts

### 1. Use Lower-Effort Models for Simpler Tasks
Not every task needs the most powerful model. Matching model capability to task complexity saves tokens and latency.

| Task Type | Recommended Model Tier |
|-----------|------------------------|
| Code completion, simple edits | Fast / lightweight model |
| Reasoning, architecture, debugging | Standard model |
| Complex multi-step planning, refactoring | Premium / advanced model |

### 2. Use Auto When Unsure
**Auto mode** lets GitHub Copilot select the best model based on your prompt automatically.

- Good default for most workflows
- Copilot analyzes prompt complexity and routes accordingly
- Reduces decision fatigue without sacrificing quality

### 3. When to Override Auto
Sometimes you know better than the automatic selection:

- **Force a lighter model** when you're doing rapid iteration and don't need deep reasoning
- **Force a heavier model** when you need the best possible output for a critical task (e.g., security review, complex algorithm)

## Exercises

### Exercise 1 — Model Matching
For each task below, decide which model tier is appropriate:

| Task | Your choice |
|------|-------------|
| Rename a variable across a file | |
| Design a new microservice architecture | |
| Write a regex to validate email | |
| Identify a race condition in async code | |
| Generate boilerplate CRUD endpoints | |

<details>
<summary>Suggested answers</summary>

| Task | Tier |
|------|------|
| Rename a variable across a file | Fast |
| Design a new microservice architecture | Premium |
| Write a regex to validate email | Fast |
| Identify a race condition in async code | Standard/Premium |
| Generate boilerplate CRUD endpoints | Fast/Standard |
</details>

### Exercise 2 — Auto vs Manual Selection
1. Send the same complex prompt twice — once with Auto, once with the fastest model
2. Compare quality of output
3. Note when Auto routes to a heavier model vs a lighter one

### Exercise 3 — Build a Model Selection Heuristic
Write a short decision checklist (3–5 questions) your team can use before every Copilot session to pick the right model.

<details>
<summary>Example heuristic</summary>

1. Is this a single-file, mechanical change? → Fast model
2. Does this require understanding multiple files? → Standard model
3. Does this involve security, performance, or architecture? → Premium model
4. Am I unsure? → Auto
</details>

## Summary: Token Optimization Cheat Sheet

| Pillar | Key Action |
|--------|-----------|
| **Prompting** | Be declarative and concise; reuse instructions |
| **Context** | Scope intentionally; use tools/MCP; leverage caching |
| **Models** | Match model to task complexity; use Auto as default |

---

[← Context](../02-context/README.md) | [↑ Back to Workshop](../README.md)
