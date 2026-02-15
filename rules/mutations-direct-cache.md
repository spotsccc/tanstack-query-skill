---
title: Direct Cache Update with Invalidation
impact: MEDIUM
tags: mutations, cache, setQueryData
---

## Direct Cache Update with Invalidation

Use `setQueryData` when the mutation response contains all needed data. Always combine with invalidation for safety — the background refetch ensures consistency.

**Incorrect (only setQueryData, no safety net):**

```ts
onSuccess: (newTodo) => {
  queryClient.setQueryData(todoKeys.detail(newTodo.id), newTodo);
  // If server applied extra transformations, cache is now stale
},
```

**Correct (setQueryData + invalidation):**

```ts
onSuccess: (newTodo) => {
  queryClient.setQueryData(todoKeys.detail(newTodo.id), newTodo);
  queryClient.invalidateQueries({ queryKey: todoKeys.lists() });
},
```
