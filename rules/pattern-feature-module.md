---
title: Full Feature Module Pattern
impact: HIGH
tags: patterns, architecture, feature-module
---

## Full Feature Module Pattern

Co-locate key factory, fetch functions, and custom hooks in one file per feature. Keep fetch functions private, export only hooks.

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
