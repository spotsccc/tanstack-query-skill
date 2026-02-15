---
name: tanstack-query
description: Best practices, patterns, and anti-patterns for TanStack Query (React Query) v5. Use when writing or reviewing code with useQuery, useMutation, useQueryClient, QueryClient, query keys, cache invalidation, or data fetching hooks in React.
---

# TanStack Query v5 — Best Practices

## Query Keys

### Structure: from general to specific

```ts
['todos', 'list', { filters: 'all' }]
['todos', 'list', { filters: 'done' }]
['todos', 'detail', 1]
['todos', 'detail', 2]
```

This enables fuzzy invalidation: `invalidateQueries({ queryKey: ['todos'] })` hits everything, `['todos', 'list']` — only lists.

### Query Key Factories

One factory per feature. Co-locate with queries, not in a global file.

```ts
export const todoKeys = {
  all: ['todos'] as const,
  lists: () => [...todoKeys.all, 'list'] as const,
  list: (filters: string) => [...todoKeys.lists(), { filters }] as const,
  details: () => [...todoKeys.all, 'detail'] as const,
  detail: (id: number) => [...todoKeys.details(), id] as const,
};
```

### Key = dependency array

Every variable used in `queryFn` **must** be in `queryKey`. Changing the key triggers a refetch automatically — no manual `refetch()` needed.

```ts
const [filters, setFilters] = useState()
useQuery({
  queryKey: ['todos', filters],    // filters in the key
  queryFn: () => fetchTodos(filters), // and in the fn
})
// To "refetch with new params" — just setFilters(newValue)
```

## Custom Hooks

**Always** wrap `useQuery`/`useMutation` in custom hooks:

```ts
export function useTodos(filters: Filters) {
  return useQuery({
    queryKey: todoKeys.list(filters),
    queryFn: () => fetchTodos(filters),
  });
}
```

Benefits: single source for key + fn, easy to add `select`/`staleTime`/transforms later, keeps fetch logic out of components.

## Mutations

### Invalidation (preferred)

```ts
export function useUpdateTodo() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: updateTodo,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: todoKeys.lists() });
    },
  });
}
```

### Direct cache update

Use when mutation response contains all needed data. Combine with invalidation for safety:

```ts
onSuccess: (newTodo) => {
  queryClient.setQueryData(todoKeys.detail(newTodo.id), newTodo);
  queryClient.invalidateQueries({ queryKey: todoKeys.lists() });
},
```

### mutate vs mutateAsync

Prefer `mutate`. It handles errors internally. Use `mutateAsync` only when you need `Promise` (parallel mutations, dependent chains).

### Callback separation

- `useMutation({ onSuccess })` — logic (invalidation). Always fires.
- `mutation.mutate(data, { onSuccess })` — UI (redirect, toast). Skipped if component unmounts.

### Await invalidation

Return the promise to keep mutation in `loading` state until refetch completes:

```ts
onSuccess: () => {
  return queryClient.invalidateQueries({ queryKey: todoKeys.lists() });
},
```

### Single argument

`mutationFn` takes one argument. Use an object for multiple values:

```ts
mutationFn: ({ title, body }: { title: string; body: string }) => updateTodo(title, body),
```

## Error Handling

### fetch API does NOT reject on 4xx/5xx

Always check `response.ok`:

```ts
queryFn: async () => {
  const response = await fetch('/todos');
  if (!response.ok) throw new Error('Network response was not ok');
  return response.json();
},
```

### Three strategies

1. **`error` property** — local handling in component
2. **Error Boundaries** — via `throwOnError: true` (or a function for granular control)
3. **Global QueryCache callback** — for toasts/monitoring, fires once per query

```ts
const queryClient = new QueryClient({
  queryCache: new QueryCache({
    onError: (error, query) => {
      if (query.state.data !== undefined) {
        toast.error(`Background update failed: ${error.message}`);
      }
    },
  }),
});
```

### Re-throw after logging

```ts
// BAD — swallows error, query stays "successful"
catch (error) { console.error(error); }

// GOOD
catch (error) { console.error(error); throw error; }
```

## staleTime vs gcTime

| Setting | Default | Purpose |
|---------|---------|---------|
| `staleTime` | 0 | How long data is "fresh" (no background refetch) |
| `gcTime` | 5 min | How long inactive cache entries live |

Adjust `staleTime` to reduce unnecessary refetches. Rarely touch `gcTime`.

## Performance

### Avoid request waterfalls

**Nested components**: if parent and child both have queries, and child only renders after parent data loads — waterfall. Hoist child's query up or use prefetching.

**Suspense**: multiple `useSuspenseQuery` in one component execute serially. Use `useSuspenseQueries` instead:

```ts
const [users, teams] = useSuspenseQueries({
  queries: [
    { queryKey: ['users'], queryFn: fetchUsers },
    { queryKey: ['teams'], queryFn: fetchTeams },
  ],
});
```

### select for derived data

Prevents re-renders when only a subset of data changes:

```ts
export function useTodoCount() {
  return useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
    select: (data) => data.length, // re-renders only when length changes
  });
}
```

Extract `select` to a stable reference to avoid re-running on every render:

```ts
const selectCount = (data: Todo[]) => data.length;
// ...
select: selectCount,
```

### Tracked properties

React Query uses Proxy to track which properties you access. **Do not** use rest destructuring — it disables this optimization:

```ts
// BAD — disables tracked properties
const { data, ...rest } = useQuery(...)

// GOOD
const { data, isPending, isError } = useQuery(...)
```

## Anti-Patterns

### Copying server state to local state

```ts
// BAD — loses background updates
const { data } = useQuery({ queryKey: ['user'], queryFn: fetchUser });
const [user, setUser] = useState(data); // stale copy

// GOOD — use data directly from useQuery
```

Exception: form initial values. Set `staleTime: Infinity` for that query.

### Using queryCache as local state

`setQueryData` is for optimistic updates and mutation responses only. Background refetches can overwrite it. Use `useState`/zustand/redux for client state.

### Unstable QueryClient

```ts
// BAD — new client on every render
function App() {
  const queryClient = new QueryClient();
  ...
}

// GOOD — stable reference
function App() {
  const [queryClient] = useState(() => new QueryClient());
  ...
}

// GOOD — outside component
const queryClient = new QueryClient();
function App() { ... }
```

### Passing parameters to refetch()

`refetch()` replays the same query. To fetch with different params — update state that feeds into queryKey.

### initialData vs placeholderData

- `initialData` — written to cache, considered "real" data, affected by `staleTime`. Use for real synchronous data.
- `placeholderData` — never cached, always triggers background fetch. Use for fallbacks (empty arrays, skeleton data).

```ts
// BAD — empty array cached as "fresh" data, no refetch for staleTime duration
useQuery({ queryKey: ['todos'], queryFn: fetchTodos, initialData: [], staleTime: 5000 })

// GOOD — placeholder shown, refetch happens immediately
useQuery({ queryKey: ['todos'], queryFn: fetchTodos, placeholderData: [] })
```

### Smooth transitions with keepPreviousData

```ts
import { keepPreviousData } from '@tanstack/react-query';

useQuery({
  queryKey: ['todos', page],
  queryFn: () => fetchTodos(page),
  placeholderData: keepPreviousData,
});
```

`isPlaceholderData` flag tells you when showing stale data.

## useQueryClient over import

Always use `useQueryClient()` hook, not direct import of the client instance. Reasons: testability, SSR safety, decoupling from specific client instance.

## Additional Resources

- For detailed examples and patterns, see [examples.md](examples.md)
