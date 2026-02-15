---
title: Avoid Request Waterfalls
impact: HIGH
impactDescription: 2-5× improvement
tags: performance, waterfalls, suspense, prefetching
---

## Avoid Request Waterfalls

Nested components where parent and child both have queries cause serial requests when the child only renders after parent data loads. Fix by hoisting queries, prefetching, or using `useSuspenseQueries`.

**Incorrect (serial with Suspense):**

```ts
// Two useSuspenseQuery in one component execute serially
const { data: users } = useSuspenseQuery({ queryKey: ['users'], queryFn: fetchUsers });
const { data: teams } = useSuspenseQuery({ queryKey: ['teams'], queryFn: fetchTeams });
```

**Correct (parallel with useSuspenseQueries):**

```ts
const [users, teams] = useSuspenseQueries({
  queries: [
    { queryKey: ['users'], queryFn: fetchUsers },
    { queryKey: ['teams'], queryFn: fetchTeams },
  ],
});
```
