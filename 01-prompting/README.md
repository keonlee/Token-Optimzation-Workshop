# Module 01: Optimization — Prompting

> **Core principle:** Prioritize quality, not quantity.

## Key Concepts

### 1. Use Guardrails and Declarative Instructions
Tell Copilot *what* you want, not just *how* to do it.  
Declarative instructions reduce back-and-forth and keep prompts lean.

**❌ Avoid:**
```
Write a function that loops through the list and checks each item and then returns true if any item matches and false otherwise.
```

**✅ Better:**
```
Write a function that returns true if any item in the list matches the given predicate.
```

### 2. Keep Instructions Concise
Every extra token dilutes the signal. Remove filler words and redundant context.

- Remove pleasantries ("Could you please kindly…")
- Avoid restating what Copilot already knows from the file
- One instruction per prompt when possible

### 3. Structure for Reuse Where Possible
Use prompt files (`.github/copilot-instructions.md`) or reusable snippets for patterns you use repeatedly.

```markdown
# .github/copilot-instructions.md
- Always add JSDoc comments to exported functions
- Use async/await instead of .then() chains
- Prefer named exports over default exports
```

## Exercises

### Exercise 1 — Rewrite a noisy prompt
Take the following prompt and make it concise:

> "I need you to help me write a Python function that will take a list of numbers and go through them one by one and add them all up and then return the total sum at the end."

<details>
<summary>Suggested answer</summary>

```
Write a Python function that sums a list of numbers and returns the total.
```
</details>

### Exercise 2 — Write a declarative instruction
You want Copilot to generate unit tests. Write a declarative instruction that specifies:
- Framework: pytest
- Coverage: edge cases and happy path
- Style: one `assert` per test

<details>
<summary>Suggested answer</summary>

```
Generate pytest unit tests covering happy path and edge cases. One assert per test function.
```
</details>

### Exercise 3 — Create a prompt instruction file
Create a `.github/copilot-instructions.md` for a Node.js/TypeScript project with at least 3 coding conventions.

## Tips

| Tip | Why it helps |
|-----|-------------|
| Use imperative verbs ("Write", "Refactor", "Explain") | Sets clear intent |
| Specify output format when needed ("as a JSON array") | Avoids reformatting |
| Reference specific functions/files by name | Narrows scope |
| Use `#file` or `@workspace` references instead of pasting code | Saves tokens |

---

[← Back to Workshop](../README.md) | [Next: Context →](../02-context/README.md)
