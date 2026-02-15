# TanStack Query Skill

A [Cursor Skill](https://docs.cursor.com/context/skills) with best practices, patterns, and anti-patterns for **TanStack Query (React Query) v5**.

## Structure

- `rules/` — Individual rule files (one per rule)
  - `_template.md` — Template for creating new rules
  - `prefix-description.md` — Individual rule files
- `metadata.json` — Document metadata (version, author, references)
- `SKILL.md` — Main skill index with categories and quick reference

## Categories

| Priority | Category | Prefix | Rules |
|----------|----------|--------|-------|
| 1 | Query Keys | `keys-` | 3 |
| 2 | Custom Hooks | `hooks-` | 1 |
| 3 | Mutations | `mutations-` | 6 |
| 4 | Error Handling | `errors-` | 3 |
| 5 | Performance | `perf-`, `cache-` | 4 |
| 6 | Anti-Patterns | `anti-` | 5 |
| 7 | Patterns | `pattern-` | 9 |

## Installation

Clone into your Cursor skills directory:

```bash
git clone https://github.com/spotsccc/tanstack-query-skill.git ~/.cursor/skills/tanstack-query
```

Cursor will automatically pick up `SKILL.md` and use it when working with TanStack Query code.

## Creating a New Rule

1. Copy `rules/_template.md` to `rules/prefix-description.md`
2. Choose the appropriate prefix for your category
3. Fill in the frontmatter and content
4. Update the Quick Reference section in `SKILL.md`

## Rule File Structure

Each rule file should follow this structure:

```markdown
---
title: Rule Title Here
impact: MEDIUM
tags: tag1, tag2
---

## Rule Title Here

Brief explanation of the rule and why it matters.

**Incorrect (description of what's wrong):**

\`\`\`ts
// Bad code example
\`\`\`

**Correct (description of what's right):**

\`\`\`ts
// Good code example
\`\`\`

Reference: [Link](https://example.com)
```

## License

MIT
