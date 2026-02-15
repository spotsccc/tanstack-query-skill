---
title: Don't Destructure with Rest Spread
impact: MEDIUM
tags: performance, tracked-properties, re-renders
---

## Don't Destructure with Rest Spread

React Query uses a Proxy to track which properties you access and only re-renders when those change. Rest destructuring (`...rest`) accesses all properties, disabling the optimization.

**Incorrect (disables tracked properties):**

```ts
const { data, ...rest } = useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodos,
});
// Re-renders on any internal state change (isFetching, etc.)
```

**Correct (explicit destructuring):**

```ts
const { data, isPending, isError } = useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodos,
});
// Only re-renders when data, isPending, or isError change
```
