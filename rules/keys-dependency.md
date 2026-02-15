---
title: Query Key as Dependency Array
impact: HIGH
tags: query-keys, dependency, refetch
---

## Query Key as Dependency Array

Every variable used in `queryFn` **must** be in `queryKey`. Changing the key triggers a refetch automatically — no manual `refetch()` needed.

**Incorrect (param not in key, requires manual refetch):**

```ts
const [filters, setFilters] = useState('all')
const { data, refetch } = useQuery({
  queryKey: ['todos'],
  queryFn: () => fetchTodos(filters),
})

// Manually triggering refetch on filter change — wrong
useEffect(() => { refetch() }, [filters])
```

**Correct (param in key, automatic refetch):**

```ts
const [filters, setFilters] = useState('all')
useQuery({
  queryKey: ['todos', filters],    // filters in the key
  queryFn: () => fetchTodos(filters), // and in the fn
})
// To "refetch with new params" — just setFilters(newValue)
```

Reference: [React Query as a State Manager](https://tkdodo.eu/blog/react-query-as-a-state-manager)
