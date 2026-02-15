---
title: Dependent Queries with enabled
impact: MEDIUM
tags: patterns, dependent-queries, enabled, waterfalls
---

## Dependent Queries with enabled

When one query needs data from another, use `enabled` to prevent execution until the dependency is available.

```ts
function useUserProjects(email: string) {
  const user = useQuery({
    queryKey: ['user', email],
    queryFn: () => fetchUserByEmail(email),
  });

  const projects = useQuery({
    queryKey: ['projects', user.data?.id],
    queryFn: () => fetchProjectsByUser(user.data!.id),
    enabled: !!user.data?.id, // only runs after user loads
  });

  return { user, projects };
}
```

**Better approach when possible:** restructure the API to avoid the waterfall entirely (e.g., `fetchProjectsByEmail`).

Reference: [Dependent Queries](https://tanstack.com/query/latest/docs/framework/react/guides/dependent-queries)
