---
name: tanstack-query
description: Best practices, patterns, and anti-patterns for TanStack Query (React Query) v5. Use when writing or reviewing code with useQuery, useMutation, useQueryClient, QueryClient, query keys, cache invalidation, or data fetching hooks in React.
license: MIT
metadata:
  author: spotsccc
  version: "1.0.0"
---

# TanStack Query v5 — Best Practices

Comprehensive guide for TanStack Query (React Query) v5. Contains 27 rules across 7 categories, prioritized by impact to guide code generation and review.

## When to Apply

Reference these guidelines when:
- Writing new queries or mutations with TanStack Query
- Structuring query keys and key factories
- Implementing cache invalidation or optimistic updates
- Reviewing code for common anti-patterns
- Optimizing re-renders related to data fetching

## Rule Categories by Priority

| Priority | Category | Impact | Prefix |
|----------|----------|--------|--------|
| 1 | Query Keys | HIGH | `keys-` |
| 2 | Custom Hooks | HIGH | `hooks-` |
| 3 | Mutations | HIGH | `mutations-` |
| 4 | Error Handling | HIGH | `errors-` |
| 5 | Performance | MEDIUM-HIGH | `perf-` |
| 6 | Anti-Patterns | HIGH | `anti-` |
| 7 | Patterns | MEDIUM | `pattern-` |

## Quick Reference

### 1. Query Keys (HIGH)

- `keys-structure` — Structure keys from general to specific
- `keys-factory` — Use Query Key Factories
- `keys-dependency` — Query Key as dependency array

### 2. Custom Hooks (HIGH)

- `hooks-custom` — Wrap queries in custom hooks

### 3. Mutations (HIGH)

- `mutations-invalidation` — Invalidate queries on mutation success
- `mutations-direct-cache` — Direct cache update with invalidation
- `mutations-mutate-vs-async` — Prefer mutate over mutateAsync
- `mutations-callback-separation` — Separate logic and UI callbacks
- `mutations-await-invalidation` — Await invalidation to keep loading state
- `mutations-single-argument` — Single argument for mutationFn

### 4. Error Handling (HIGH)

- `errors-fetch-check` — Check response.ok with fetch API
- `errors-strategies` — Three error handling strategies
- `errors-rethrow` — Re-throw errors after logging

### 5. Performance (MEDIUM-HIGH)

- `perf-avoid-waterfalls` — Avoid request waterfalls
- `perf-select` — Use select for derived data
- `perf-tracked-properties` — Don't destructure with rest spread
- `cache-stale-vs-gc` — staleTime vs gcTime

### 6. Anti-Patterns (HIGH)

- `anti-copy-to-state` — Don't copy server state to local state
- `anti-cache-as-state` — Don't use queryCache as local state
- `anti-unstable-client` — Avoid unstable QueryClient
- `anti-refetch-params` — Don't pass parameters to refetch()
- `anti-initial-vs-placeholder` — initialData vs placeholderData

### 7. Patterns (MEDIUM)

- `pattern-feature-module` — Full feature module pattern
- `pattern-keep-previous` — Smooth transitions with keepPreviousData
- `pattern-use-query-client` — useQueryClient over direct import
- `pattern-optimistic-updates` — Optimistic updates
- `pattern-dependent-queries` — Dependent queries with enabled
- `pattern-error-boundaries` — Error Boundaries with granular control
- `pattern-prefill-cache` — Prefill cache from related queries
- `pattern-global-error-toast` — Global error toasts
- `pattern-testing` — Testing setup

## How to Use

Read individual rule files for detailed explanations and code examples:

```
rules/keys-factory.md
rules/mutations-invalidation.md
rules/anti-copy-to-state.md
```

Each rule file contains:
- Brief explanation of why it matters
- Incorrect code example with explanation
- Correct code example with explanation
- Optional references to documentation
