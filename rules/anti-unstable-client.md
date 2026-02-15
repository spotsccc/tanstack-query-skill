---
title: Avoid Unstable QueryClient
impact: HIGH
tags: anti-pattern, QueryClient, setup
---

## Avoid Unstable QueryClient

Creating `QueryClient` inside a component body without memoization creates a new client (and cache) on every render.

**Incorrect (new client on every render):**

```ts
function App() {
  const queryClient = new QueryClient(); // re-created each render
  return (
    <QueryClientProvider client={queryClient}>
      <MyApp />
    </QueryClientProvider>
  );
}
```

**Correct (stable reference via useState):**

```ts
function App() {
  const [queryClient] = useState(() => new QueryClient());
  return (
    <QueryClientProvider client={queryClient}>
      <MyApp />
    </QueryClientProvider>
  );
}
```

**Also correct (outside component):**

```ts
const queryClient = new QueryClient();

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <MyApp />
    </QueryClientProvider>
  );
}
```
