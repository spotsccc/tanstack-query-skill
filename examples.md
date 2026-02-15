# TanStack Query — Detailed Examples

## Full Feature Module Pattern

Complete example of a well-structured feature with queries, mutations, and key factory:

```ts
// src/modules/api/todos.ts
import {
  useQuery,
  useMutation,
  useQueryClient,
  keepPreviousData,
} from '@tanstack/react-query';

import { APIError } from './errors';
import type { Todo, TodoFilters, PaginatedResponse, CreateTodoInput } from './types';

// --- Key Factory ---
export const todoKeys = {
  all: ['todos'] as const,
  lists: () => [...todoKeys.all, 'list'] as const,
  list: (filters: TodoFilters) => [...todoKeys.lists(), filters] as const,
  details: () => [...todoKeys.all, 'detail'] as const,
  detail: (id: string) => [...todoKeys.details(), id] as const,
};

// --- Fetch Functions (private) ---
async function fetchTodos(filters: TodoFilters): Promise<PaginatedResponse<Todo>> {
  const params = new URLSearchParams();
  if (filters.status) params.set('status', filters.status);
  if (filters.page) params.set('page', String(filters.page));

  const response = await fetch(`/api/todos?${params}`);
  if (!response.ok) throw new APIError('Failed to fetch todos', response.status);
  return response.json();
}

async function fetchTodo(id: string): Promise<Todo> {
  const response = await fetch(`/api/todos/${id}`);
  if (!response.ok) throw new APIError('Failed to fetch todo', response.status);
  return response.json();
}

async function createTodo(input: CreateTodoInput): Promise<Todo> {
  const response = await fetch('/api/todos', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(input),
  });
  if (!response.ok) throw new APIError('Failed to create todo', response.status);
  return response.json();
}

// --- Custom Hooks (exported) ---
export function useTodos(filters: TodoFilters) {
  return useQuery({
    queryKey: todoKeys.list(filters),
    queryFn: () => fetchTodos(filters),
    placeholderData: keepPreviousData,
  });
}

export function useTodo(id: string | undefined) {
  return useQuery({
    queryKey: todoKeys.detail(id!),
    queryFn: () => fetchTodo(id!),
    enabled: !!id,
  });
}

export function useCreateTodo() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: createTodo,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: todoKeys.lists() });
    },
  });
}
```

## Optimistic Updates

Use for instant UI feedback (toggles, likes). Keep simple — complex optimistic logic often isn't worth it.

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

    onMutate: async ({ id, done }) => {
      await queryClient.cancelQueries({ queryKey: todoKeys.detail(id) });

      const previous = queryClient.getQueryData<Todo>(todoKeys.detail(id));

      queryClient.setQueryData<Todo>(todoKeys.detail(id), (old) =>
        old ? { ...old, done } : old
      );

      return { previous };
    },

    onError: (_err, { id }, context) => {
      if (context?.previous) {
        queryClient.setQueryData(todoKeys.detail(id), context.previous);
      }
    },

    onSettled: (_data, _error, { id }) => {
      queryClient.invalidateQueries({ queryKey: todoKeys.detail(id) });
    },
  });
}
```

## Dependent Queries

When one query needs data from another, use `enabled`:

```ts
function useUserProjects(email: string) {
  const user = useQuery({
    queryKey: ['user', email],
    queryFn: () => fetchUserByEmail(email),
  });

  const projects = useQuery({
    queryKey: ['projects', user.data?.id],
    queryFn: () => fetchProjectsByUser(user.data!.id),
    enabled: !!user.data?.id,
  });

  return { user, projects };
}
```

Better approach when possible: restructure API to avoid the waterfall (`fetchProjectsByEmail`).

## Pagination with keepPreviousData

```tsx
function TodoList() {
  const [page, setPage] = useState(1);

  const { data, isPlaceholderData } = useQuery({
    queryKey: ['todos', page],
    queryFn: () => fetchTodos(page),
    placeholderData: keepPreviousData,
  });

  return (
    <div style={{ opacity: isPlaceholderData ? 0.5 : 1 }}>
      {data?.items.map((todo) => <TodoItem key={todo.id} todo={todo} />)}
      <button
        onClick={() => setPage((p) => p + 1)}
        disabled={isPlaceholderData || !data?.hasNextPage}
      >
        Next
      </button>
    </div>
  );
}
```

## Error Boundaries with Granular Control

```tsx
useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodos,
  throwOnError: (error) => {
    // Only propagate server errors (5xx) to Error Boundary
    // Handle 4xx locally in the component
    return error instanceof APIError && error.status >= 500;
  },
});
```

## Prefilling Cache from Related Queries

When switching between filtered views, use `initialData` from broader cache:

```ts
export function useTodos(state: 'all' | 'open' | 'done') {
  const queryClient = useQueryClient();

  return useQuery({
    queryKey: todoKeys.list(state),
    queryFn: () => fetchTodos(state),
    initialData: () => {
      const allTodos = queryClient.getQueryData<Todo[]>(todoKeys.list('all'));
      const filtered = allTodos?.filter((t) => state === 'all' || t.state === state) ?? [];
      return filtered.length > 0 ? filtered : undefined;
    },
  });
}
```

## Global Error Toast (background errors only)

```ts
const queryClient = new QueryClient({
  queryCache: new QueryCache({
    onError: (error, query) => {
      // Only toast for failed background updates (data already in cache)
      if (query.state.data !== undefined) {
        toast.error(`Update failed: ${error.message}`);
      }
    },
  }),
  mutationCache: new MutationCache({
    onError: (error) => {
      toast.error(`Operation failed: ${error.message}`);
    },
  }),
});
```

## Testing: QueryClient Setup

```tsx
function createTestQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: { retry: false },
      mutations: { retry: false },
    },
  });
}

function renderWithQuery(ui: React.ReactElement) {
  const queryClient = createTestQueryClient();
  const container = document.createElement('div');
  document.body.appendChild(container);
  const root = createRoot(container);
  root.render(
    <QueryClientProvider client={queryClient}>
      {ui}
    </QueryClientProvider>
  );
  return { root, container, queryClient };
}
```
