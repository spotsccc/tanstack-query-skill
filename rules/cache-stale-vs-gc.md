---
title: staleTime vs gcTime
impact: MEDIUM
tags: cache, staleTime, gcTime, configuration
---

## staleTime vs gcTime

| Setting | Default | Purpose |
|---------|---------|---------|
| `staleTime` | 0 | How long data is "fresh" (no background refetch) |
| `gcTime` | 5 min | How long inactive cache entries live |

**Incorrect (default staleTime causes refetch on every mount):**

```ts
// staleTime: 0 (default) — refetches on every window focus, mount, etc.
useQuery({ queryKey: ['config'], queryFn: fetchConfig });
```

**Correct (adjust staleTime for rarely-changing data):**

```ts
// Config rarely changes — fresh for 5 minutes
useQuery({
  queryKey: ['config'],
  queryFn: fetchConfig,
  staleTime: 5 * 60 * 1000,
});
```

Adjust `staleTime` to reduce unnecessary refetches. Rarely touch `gcTime`.

Reference: [Practical React Query](https://tkdodo.eu/blog/practical-react-query)
