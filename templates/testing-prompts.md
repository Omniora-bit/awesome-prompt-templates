# 🧪 Testing Prompts

## 1. Test Case Generator

**Use when:** You need comprehensive tests for a function or class.

```
Generate thorough unit tests for this [language] code.

Code under test:
```
[Paste your code here]
```

Framework: [e.g., pytest, Jest, unittest]
Coverage goals:
- ✅ Happy path
- ✅ Edge cases
- ✅ Error conditions
- ✅ Boundary values

For each test case, explain:
1. What scenario it covers
2. Why it matters
3. The expected result

Include setup/teardown if needed.
```

**Pro tip:** If your function has complex state, mention it upfront. "This function depends on a database connection" changes the test approach significantly.

---

## 2. Edge Case Explorer

**Use when:** You want to find bugs before they happen.

```
I need to identify all possible edge cases for this code.

Code:
```
[Paste your code here]
```

Input types:
- [e.g., strings, integers, files, API responses]

Find me:
1. All edge cases I need to handle (list at least 10)
2. For each: what input triggers it, what could go wrong, how to handle it
3. Priority ranking (will-it-break-in-production scale)

Don't just list generic edge cases like "null input" —
focus on cases specific to this code's logic.
```

**Pro tip:** Run this prompt BEFORE you encounter bugs. Finding edge cases during development is 10x cheaper than fixing them in production.
