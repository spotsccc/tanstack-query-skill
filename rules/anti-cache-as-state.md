---
title: Don't Use queryCache as Local State
impact: HIGH
tags: anti-pattern, cache, setQueryData, client-state
---

## Don't Use queryCache as Local State

`setQueryData` is for optimistic updates and mutation responses only. Background refetches can overwrite manually set data at any time. Use `useState`/zustand/redux for client state.

**Incorrect (client state in query cache):**

```ts
// Setting UI preferences in the query cache
queryClient.setQueryData(['theme'], 'dark');

// A background refetch from an API could overwrite this
```

**Correct (separate client and server state):**

```ts
// Client state — useState, zustand, or redux
const [theme, setTheme] = useState('dark');

// Server state — React Query
const { data } = useQuery({ queryKey: ['user'], queryFn: fetchUser });
```
