---
title: initialData vs placeholderData
impact: MEDIUM
tags: anti-pattern, initialData, placeholderData, cache
---

## initialData vs placeholderData

- **`initialData`** — written to cache, considered "real" data, affected by `staleTime`. Use for real synchronous data (e.g., from SSR, router loader).
- **`placeholderData`** — never cached, always triggers background fetch. Use for fallbacks (empty arrays, skeleton shapes).

**Incorrect (empty array cached as "fresh" data):**

```ts
useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodos,
  initialData: [],       // Cached as real data
  staleTime: 5000,       // Won't refetch for 5 seconds — showing empty list!
});
```

**Correct (placeholder shown, refetch happens immediately):**

```ts
useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodos,
  placeholderData: [],   // Not cached, refetch starts immediately
});
```
