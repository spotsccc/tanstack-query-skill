---
title: Invalidate Queries on Mutation Success
impact: HIGH
tags: mutations, invalidation, cache
---

## Invalidate Queries on Mutation Success

After a successful mutation, invalidate related queries so they refetch fresh data from the server. This is the preferred approach for keeping the cache in sync.

**Incorrect (no cache sync after mutation):**

```ts
const mutation = useMutation({ mutationFn: updateTodo });
// After mutation succeeds, list still shows stale data
```

**Correct (invalidate related queries):**

```ts
export function useUpdateTodo() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: updateTodo,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: todoKeys.lists() });
    },
  });
}
```

Reference: [Mutations](https://tanstack.com/query/latest/docs/framework/react/guides/mutations)
