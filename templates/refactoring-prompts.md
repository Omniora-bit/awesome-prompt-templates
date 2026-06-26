# 🛠️ Refactoring Prompts

## 1. Code Simplifier

**Use when:** A function or method has become too complex.

```
Refactor this [language] code to be simpler and more maintainable.

Code:
```
[Paste your code here]
```

Current issues (be honest):
- [e.g., too many nested ifs]
- [e.g., function does too many things]
- [e.g., unclear variable names]

Goals:
- Reduce cognitive complexity
- Improve readability
- Maintain exact same behavior

Provide:
1. The refactored code
2. A summary of what changed and why
3. Any trade-offs I should know about
```

**Pro tip:** Be specific about the issues you see. "Too many conditionals" gets better results than "make it better."

---

## 2. Performance Optimizer

**Use when:** Code works but is too slow.

```
Optimize this [language] code for better performance.

Code:
```
[Paste your code here]
```

Context:
- It processes [describe data: size, structure]
- Current execution time: [e.g., ~5 seconds for 10K records]
- Target: [e.g., under 1 second]
- Constraints: [e.g., must stay in memory, no external services]

Suggest optimizations in this order:
1. Quick wins (change 1-2 lines)
2. Moderate changes (restructure a function)
3. Architectural changes (redesign approach)

For each, estimate the expected improvement and any trade-offs.
```

**Pro tip:** Include the approximate data size and current runtime. Without benchmarks, the AI guesses blindly.
