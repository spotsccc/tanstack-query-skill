---
title: Smooth Transitions with keepPreviousData
impact: MEDIUM
tags: patterns, pagination, keepPreviousData, UX
---

## Smooth Transitions with keepPreviousData

Use `keepPreviousData` as `placeholderData` to avoid layout jumps during pagination or filter changes. The `isPlaceholderData` flag tells you when showing stale data.

**Incorrect (content disappears between pages):**

```tsx
function TodoList() {
  const [page, setPage] = useState(1);
  const { data } = useQuery({
    queryKey: ['todos', page],
    queryFn: () => fetchTodos(page),
  });
  // Shows loading spinner on every page change
}
```

**Correct (previous data shown during transition):**

```tsx
import { keepPreviousData } from '@tanstack/react-query';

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
