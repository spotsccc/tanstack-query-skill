---
title: Global Error Toasts
impact: LOW
tags: patterns, errors, toast, QueryCache, MutationCache
---

## Global Error Toasts

Configure global error handlers on `QueryCache` and `MutationCache` for centralized toast notifications. Only toast query errors when data already exists in cache (background update failures).

```ts
const queryClient = new QueryClient({
  queryCache: new QueryCache({
    onError: (error, query) => {
      // Only toast for failed background updates (data already in cache)
      if (query.state.data !== undefined) {
        toast.error(`Update failed: ${error.message}`);
      }
    },
  }),
  mutationCache: new MutationCache({
    onError: (error) => {
      toast.error(`Operation failed: ${error.message}`);
    },
  }),
});
```
