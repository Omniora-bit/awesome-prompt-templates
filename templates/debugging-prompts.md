# 🔍 Debugging Prompts

## 1. Root Cause Analysis

**Use when:** You have a bug but don't know what's causing it.

```
I'm getting [describe the bug/error] in my [language/framework] application.

Code:
```
[Paste your code here]
```

Error / Unexpected output:
```
[Paste the error message or wrong output]
```

What I expected:
```
[Describe what should happen]
```

Walk through the code step by step and identify the root cause.
For each potential issue, explain:
1. Why it causes the problem
2. How to confirm it's the actual cause
3. The fix

Start with the most likely cause.
```

**Pro tip:** Include the full stack trace — the last line is rarely the actual problem. Also include any input data that triggers the bug.

---

## 2. Error Message Decoder

**Use when:** You have a cryptic error message.

```
I'm getting this error in [language/framework]:

[Paste error message here]

Context:
- Language version: [e.g., Python 3.11]
- Framework: [e.g., Django 5.0]
- OS: [e.g., Windows 11]

Relevant code:
```
[Paste relevant code]
```

What does this error mean in plain English?
What are the top 3 causes?
How do I fix each one?
```

**Pro tip:** Search the error message first — if it's a common one, the prompt can give you a deeper explanation than Stack Overflow.

---

## 3. Logic Error Hunter

**Use when:** Code runs without errors but gives wrong results.

```
This code runs without errors but produces incorrect results.
I expect [expected output] but get [actual output].

Code:
```
[Paste your code here]
```

Sample input:
```
[Paste input that produces wrong output]
```

Current output:
```
[Paste current wrong output]
```

Expected output:
```
[Paste expected correct output]
```

Don't just fix it — explain WHY the logic is wrong and walk through
the correct execution trace step by step.
```

**Pro tip:** Include the smallest possible input that reproduces the bug. Fewer lines = better analysis.
