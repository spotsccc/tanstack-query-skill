---
title: Structure Keys from General to Specific
impact: HIGH
tags: query-keys, structure, invalidation
---

## Structure Keys from General to Specific

Arrange query key arrays from broad entity to narrow filter. This enables fuzzy invalidation — `invalidateQueries({ queryKey: ['todos'] })` hits everything, `['todos', 'list']` hits only lists.

**Incorrect (flat, unstructured keys):**

```ts
useQuery({ queryKey: ['todoList', 'all'], ... })
useQuery({ queryKey: ['todoItem', 1], ... })

// Can't invalidate all todo-related queries at once
```

**Correct (hierarchical, general → specific):**

```ts
['todos', 'list', { filters: 'all' }]
['todos', 'list', { filters: 'done' }]
['todos', 'detail', 1]
['todos', 'detail', 2]

// invalidateQueries({ queryKey: ['todos'] }) — hits everything
// invalidateQueries({ queryKey: ['todos', 'list'] }) — only lists
```

Reference: [Effective React Query Keys](https://tkdodo.eu/blog/effective-react-query-keys)
