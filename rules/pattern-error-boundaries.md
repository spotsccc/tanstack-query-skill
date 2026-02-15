---
title: Error Boundaries with Granular Control
impact: MEDIUM
tags: patterns, error-boundary, throwOnError
---

## Error Boundaries with Granular Control

Pass a function to `throwOnError` for fine-grained control over which errors propagate to Error Boundaries and which are handled locally.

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

This keeps the UI usable for recoverable errors (validation, not found) while crashing gracefully for server failures.
