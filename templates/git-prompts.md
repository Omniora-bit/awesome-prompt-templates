# 🌿 Git & Workflow Prompts

## 1. Git Conflict Resolver

**Use when:** You have merge conflicts and need help resolving them.

```
Help me resolve this git merge conflict.

Conflict context:
- Branch A: [describe what changed here]
- Branch B: [describe what changed here]
- File: [filename]

Conflict content:
```
<<<<<<< HEAD
[their changes]
=======
[your changes]
>>>>>>> branch-name
```

I want to keep:
- [e.g., both changes combined]
- [e.g., only Branch A's version with one adjustment]
- [e.g., a completely new solution]

Explain:
1. What each side is trying to do
2. The conflict resolution options
3. The safest approach
4. Potential side effects of each choice
```

**Pro tip:** Include the surrounding code context (20+ lines above and below the conflict). The AI needs to understand the full function to suggest a safe resolution.

---

## 2. Commit Message Writer

**Use when:** You need clear, conventional commit messages.

```
Generate a git commit message for these changes.

Files changed:
[list of files]

Changes summary:
[paste `git diff --stat` output or describe what changed]

Relevant context:
- [e.g., fixes issue #42]
- [e.g., part of feature X]
- [e.g., breaking change]

Style: Conventional Commits (type(scope): description)

Options:
- feat: new feature
- fix: bug fix
- refactor: code restructuring
- docs: documentation
- test: testing
- chore: maintenance

Generate 3 options: concise, detailed, and one-liner.
```

**Pro tip:** Run `git diff --stat` first and paste it. It gives the AI exactly what it needs without overwhelming it with the full diff.
