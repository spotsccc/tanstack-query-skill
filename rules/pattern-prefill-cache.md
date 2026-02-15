---
title: Prefill Cache from Related Queries
impact: LOW
tags: patterns, cache, initialData, prefilling
---

## Prefill Cache from Related Queries

When switching between filtered views, use `initialData` from a broader cached query to show content instantly while refetching.

```ts
export function useTodos(state: 'all' | 'open' | 'done') {
  const queryClient = useQueryClient();

  return useQuery({
    queryKey: todoKeys.list(state),
    queryFn: () => fetchTodos(state),
    initialData: () => {
      const allTodos = queryClient.getQueryData<Todo[]>(todoKeys.list('all'));
      const filtered = allTodos?.filter(
        (t) => state === 'all' || t.state === state
      ) ?? [];
      return filtered.length > 0 ? filtered : undefined;
    },
  });
}
```

The data appears instantly from cache, and a background refetch ensures freshness.
