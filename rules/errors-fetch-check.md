---
title: Check response.ok with Fetch API
impact: HIGH
tags: errors, fetch, error-handling
---

## Check response.ok with Fetch API

The `fetch` API does **not** reject on 4xx/5xx responses. Without an explicit check, failed requests are treated as successful queries.

**Incorrect (4xx/5xx silently succeeds):**

```ts
queryFn: async () => {
  const response = await fetch('/todos');
  return response.json(); // Even 500 returns "data"
},
```

**Correct (throw on non-OK status):**

```ts
queryFn: async () => {
  const response = await fetch('/todos');
  if (!response.ok) throw new Error('Network response was not ok');
  return response.json();
},
```
