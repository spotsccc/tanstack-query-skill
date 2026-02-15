---
title: Await Invalidation to Keep Loading State
impact: MEDIUM
tags: mutations, invalidation, loading
---

## Await Invalidation to Keep Loading State

Return the invalidation promise from `onSuccess` to keep the mutation in `loading` state until the refetch completes. This prevents a flash of stale data.

**Incorrect (loading ends before refetch):**

```ts
onSuccess: () => {
  queryClient.invalidateQueries({ queryKey: todoKeys.lists() });
  // Mutation is "done" but list still shows stale data while refetching
},
```

**Correct (loading includes refetch):**

```ts
onSuccess: () => {
  return queryClient.invalidateQueries({ queryKey: todoKeys.lists() });
},
```
