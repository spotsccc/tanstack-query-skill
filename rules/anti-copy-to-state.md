---
title: Don't Copy Server State to Local State
impact: HIGH
tags: anti-pattern, state, server-state
---

## Don't Copy Server State to Local State

Copying query data into `useState` creates a stale snapshot that never receives background updates.

**Incorrect (loses background updates):**

```ts
const { data } = useQuery({ queryKey: ['user'], queryFn: fetchUser });
const [user, setUser] = useState(data); // stale copy forever
```

**Correct (use data directly from useQuery):**

```ts
const { data: user } = useQuery({ queryKey: ['user'], queryFn: fetchUser });
// Use `user` directly — always fresh
```

**Exception:** form initial values. Set `staleTime: Infinity` for that query to prevent background refetches overwriting user input.
