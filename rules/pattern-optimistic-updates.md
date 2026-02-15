---
title: Optimistic Updates
impact: MEDIUM
impactDescription: instant UI feedback
tags: patterns, optimistic, mutations, UX
---

## Optimistic Updates

Use for instant UI feedback (toggles, likes). Cancel in-flight queries, save previous value for rollback, and always invalidate in `onSettled` for consistency.

```ts
export function useToggleTodo() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: ({ id, done }: { id: string; done: boolean }) =>
      fetch(`/api/todos/${id}`, {
        method: 'PATCH',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ done }),
      }).then((r) => {
        if (!r.ok) throw new Error('Failed');
        return r.json();
      }),

    // 1. Cancel in-flight queries
    onMutate: async ({ id, done }) => {
      await queryClient.cancelQueries({ queryKey: todoKeys.detail(id) });

      // 2. Save previous value
      const previous = queryClient.getQueryData<Todo>(todoKeys.detail(id));

      // 3. Optimistically update
      queryClient.setQueryData<Todo>(todoKeys.detail(id), (old) =>
        old ? { ...old, done } : old
      );

      return { previous };
    },

    // 4. Rollback on error
    onError: (_err, { id }, context) => {
      if (context?.previous) {
        queryClient.setQueryData(todoKeys.detail(id), context.previous);
      }
    },

    // 5. Always refetch for consistency
    onSettled: (_data, _error, { id }) => {
      queryClient.invalidateQueries({ queryKey: todoKeys.detail(id) });
    },
  });
}
```

Keep optimistic logic simple — complex transformations often aren't worth it.

Reference: [Optimistic Updates](https://tanstack.com/query/latest/docs/framework/react/guides/optimistic-updates)
