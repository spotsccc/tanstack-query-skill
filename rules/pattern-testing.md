---
title: Testing Setup
impact: LOW
tags: patterns, testing, QueryClient, test-utils
---

## Testing Setup

Create a helper that provides a fresh `QueryClient` with retries disabled per test. This prevents flaky tests from retry logic.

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

Reference: [Testing React Query](https://tkdodo.eu/blog/testing-react-query)
