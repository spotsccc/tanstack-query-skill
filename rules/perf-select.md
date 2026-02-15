---
title: Use select for Derived Data
impact: MEDIUM
tags: performance, select, re-renders
---

## Use select for Derived Data

The `select` option prevents re-renders when only a subset of data changes. Extract the selector to a stable reference to avoid re-running on every render.

**Incorrect (component re-renders on any todo change):**

```ts
function TodoCount() {
  const { data } = useQuery({ queryKey: ['todos'], queryFn: fetchTodos });
  return <span>{data?.length ?? 0}</span>;
  // Re-renders even if only a todo's title changed
}
```

**Correct (re-renders only when count changes):**

```ts
const selectCount = (data: Todo[]) => data.length;

export function useTodoCount() {
  return useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
    select: selectCount, // stable reference — no extra re-runs
  });
}
```
