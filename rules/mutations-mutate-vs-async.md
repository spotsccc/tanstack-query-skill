---
title: Prefer mutate over mutateAsync
impact: MEDIUM
tags: mutations, mutate, mutateAsync, error-handling
---

## Prefer mutate over mutateAsync

`mutate` handles errors internally via callbacks. Use `mutateAsync` only when you need a `Promise` — parallel mutations, dependent chains, or awaiting in event handlers.

**Incorrect (mutateAsync without error handling):**

```ts
// Unhandled promise rejection if mutation fails
await mutation.mutateAsync(data);
toast.success('Saved!');
```

**Correct (mutate with callbacks):**

```ts
mutation.mutate(data, {
  onSuccess: () => toast.success('Saved!'),
  onError: (error) => toast.error(error.message),
});
```

**Exception (parallel mutations need mutateAsync):**

```ts
const results = await Promise.all([
  mutation.mutateAsync(item1),
  mutation.mutateAsync(item2),
]);
```
