---
title: Use Query Key Factories
impact: HIGH
tags: query-keys, factory, organization
---

## Use Query Key Factories

One factory per feature. Co-locate with queries, not in a global file. This keeps keys consistent and makes refactoring safe.

**Incorrect (string keys scattered across components):**

```ts
// In ComponentA
useQuery({ queryKey: ['todos', 'list', filters], ... })

// In ComponentB — easy to get wrong
useQuery({ queryKey: ['todos', 'lists', filters], ... }) // typo!
```

**Correct (centralized factory per feature):**

```ts
export const todoKeys = {
  all: ['todos'] as const,
  lists: () => [...todoKeys.all, 'list'] as const,
  list: (filters: string) => [...todoKeys.lists(), { filters }] as const,
  details: () => [...todoKeys.all, 'detail'] as const,
  detail: (id: number) => [...todoKeys.details(), id] as const,
};

// Usage
useQuery({ queryKey: todoKeys.list(filters), ... })
queryClient.invalidateQueries({ queryKey: todoKeys.lists() })
```

Reference: [Effective React Query Keys](https://tkdodo.eu/blog/effective-react-query-keys)
