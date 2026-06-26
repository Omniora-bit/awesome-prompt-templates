# 👀 Code Review Prompts

## 1. Security Auditor

**Use when:** You want to catch security issues before deploying.

```
Review this [language] code for security vulnerabilities.

Code:
```
[Paste your code here]
```

Context:
- It handles: [e.g., user input, file uploads, database queries, auth tokens]
- Exposure: [e.g., public API, internal tool, CLI]
- Framework: [e.g., Flask, Express, Django]

Check for:
- Injection vulnerabilities (SQL, command, XSS, SSTI)
- Insecure data handling
- Missing validation/ sanitization
- Hardcoded secrets or credentials
- Permission issues

For each finding:
1. Severity (Critical / High / Medium / Low)
2. Location in code
3. How to exploit it
4. How to fix it
```

**Pro tip:** Be honest about what the code touches. "This is a public API endpoint" vs "This runs on my local machine only" changes the threat model completely.

---

## 2. Best Practices Check

**Use when:** You want a thorough code quality review.

```
Review this code for best practices and code quality.

Code:
```
[Paste your code here]
```

Language: [language]
Style guide: [e.g., PEP 8, Google style, Airbnb]

Check for:
- Naming conventions
- Code organization and structure
- Error handling patterns
- Documentation and comments
- Duplicate code
- Single Responsibility violations
- Magic numbers / strings
- Proper use of language features

Rate each finding: Must Fix / Should Fix / Nice to Have.
Include the line numbers.
```

**Pro tip:** Mention your specific style guide. "PEP 8" gives different results than "Google Python style guide."
