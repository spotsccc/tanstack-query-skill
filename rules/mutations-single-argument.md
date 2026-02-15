---
title: Single Argument for mutationFn
impact: LOW
tags: mutations, typescript, arguments
---

## Single Argument for mutationFn

`mutationFn` accepts exactly one argument. Use an object for multiple values.

**Incorrect (multiple arguments):**

```ts
// TypeScript error — mutationFn takes exactly one argument
useMutation({
  mutationFn: (title: string, body: string) => updateTodo(title, body),
});
```

**Correct (object argument):**

```ts
useMutation({
  mutationFn: ({ title, body }: { title: string; body: string }) =>
    updateTodo(title, body),
});
```
