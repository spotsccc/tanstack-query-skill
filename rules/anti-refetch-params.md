---
title: Don't Pass Parameters to refetch()
impact: MEDIUM
tags: anti-pattern, refetch, query-keys
---

## Don't Pass Parameters to refetch()

`refetch()` replays the same query with the current key — it doesn't accept new parameters. To fetch with different params, update state that feeds into the queryKey.

**Incorrect (trying to pass params to refetch):**

```ts
const { refetch } = useQuery({
  queryKey: ['todos', filters],
  queryFn: () => fetchTodos(filters),
});

// This doesn't work — refetch() takes no arguments
function handleFilterChange(newFilters: Filters) {
  refetch(newFilters); // ❌ wrong
}
```

**Correct (update state, key changes, auto refetch):**

```ts
const [filters, setFilters] = useState<Filters>(defaultFilters);

useQuery({
  queryKey: ['todos', filters],
  queryFn: () => fetchTodos(filters),
});

function handleFilterChange(newFilters: Filters) {
  setFilters(newFilters); // ✓ key changes → automatic refetch
}
```
