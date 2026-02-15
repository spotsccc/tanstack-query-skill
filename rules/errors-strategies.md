---
title: Three Error Handling Strategies
impact: HIGH
tags: errors, error-boundary, toast, error-handling
---

## Three Error Handling Strategies

Choose based on scope: local per-query, Error Boundary for critical failures, global callback for toasts/monitoring.

### 1. `error` property — local handling in component

```ts
const { data, error } = useQuery({ queryKey: ['todos'], queryFn: fetchTodos });
if (error) return <div>Error: {error.message}</div>;
```

### 2. Error Boundaries — via `throwOnError`

```ts
useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodos,
  throwOnError: true, // or a function for granular control
});
```

### 3. Global QueryCache callback — for toasts/monitoring

Fires once per query. Best for background update errors.

```ts
const queryClient = new QueryClient({
  queryCache: new QueryCache({
    onError: (error, query) => {
      if (query.state.data !== undefined) {
        toast.error(`Background update failed: ${error.message}`);
      }
    },
  }),
});
```

Reference: [React Query Error Handling](https://tkdodo.eu/blog/react-query-error-handling)
