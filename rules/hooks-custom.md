---
title: Wrap Queries in Custom Hooks
impact: HIGH
tags: hooks, custom-hooks, organization
---

## Wrap Queries in Custom Hooks

**Always** wrap `useQuery`/`useMutation` in custom hooks. Benefits: single source for key + fn, easy to add `select`/`staleTime`/transforms later, keeps fetch logic out of components.

**Incorrect (query logic in component):**

```ts
function TodoList({ filters }: { filters: Filters }) {
  const { data } = useQuery({
    queryKey: ['todos', 'list', filters],
    queryFn: () => fetchTodos(filters),
  });
  // ...
}
```

**Correct (extracted to custom hook):**

```ts
export function useTodos(filters: Filters) {
  return useQuery({
    queryKey: todoKeys.list(filters),
    queryFn: () => fetchTodos(filters),
  });
}

// Component only uses the hook
function TodoList({ filters }: { filters: Filters }) {
  const { data } = useTodos(filters);
  // ...
}
```

Reference: [React Query FAQs](https://tkdodo.eu/blog/react-query-fa-qs)
