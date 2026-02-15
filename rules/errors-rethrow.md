---
title: Re-throw Errors After Logging
impact: HIGH
tags: errors, catch, error-handling
---

## Re-throw Errors After Logging

Catching and not re-throwing in `queryFn` swallows the error. The query stays "successful" with no data.

**Incorrect (swallows error, query stays successful):**

```ts
queryFn: async () => {
  try {
    return await fetchTodos();
  } catch (error) {
    console.error(error);
    // Query thinks this succeeded with `undefined` data
  }
},
```

**Correct (re-throw after logging):**

```ts
queryFn: async () => {
  try {
    return await fetchTodos();
  } catch (error) {
    console.error(error);
    throw error; // Query correctly enters error state
  }
},
```
