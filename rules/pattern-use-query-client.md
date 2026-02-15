---
title: useQueryClient over Direct Import
impact: MEDIUM
tags: patterns, useQueryClient, testing, SSR
---

## useQueryClient over Direct Import

Always use the `useQueryClient()` hook instead of importing a client instance directly. Reasons: testability (inject mock client), SSR safety (no shared state between requests), decoupling from a specific client instance.

**Incorrect (direct import):**

```ts
import { queryClient } from '@/lib/query-client';

function useTodoMutation() {
  return useMutation({
    mutationFn: updateTodo,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['todos'] });
    },
  });
}
```

**Correct (hook):**

```ts
function useTodoMutation() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: updateTodo,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['todos'] });
    },
  });
}
```
