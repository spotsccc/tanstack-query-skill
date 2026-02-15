---
title: Separate Logic and UI Callbacks
impact: MEDIUM
tags: mutations, callbacks, onSuccess
---

## Separate Logic and UI Callbacks

Place logic callbacks (invalidation) on `useMutation` — they always fire. Place UI callbacks (redirect, toast) on `mutate()` call — they are skipped if the component unmounts.

**Incorrect (all logic in mutate call):**

```ts
const mutation = useMutation({ mutationFn: updateTodo });

mutation.mutate(data, {
  onSuccess: () => {
    // If user navigates away, invalidation never happens
    queryClient.invalidateQueries({ queryKey: todoKeys.lists() });
    toast.success('Updated!');
  },
});
```

**Correct (separated by concern):**

```ts
// Logic — always fires
const mutation = useMutation({
  mutationFn: updateTodo,
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: todoKeys.lists() });
  },
});

// UI — skipped if component unmounts
mutation.mutate(data, {
  onSuccess: () => {
    toast.success('Updated!');
    navigate('/todos');
  },
});
```

Reference: [Mastering Mutations](https://tkdodo.eu/blog/mastering-mutations-in-react-query)
