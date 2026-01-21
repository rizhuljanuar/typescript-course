# Reorganisasi File Actions untuk Better Scalability

## 1. Inti Pembahasan (TL;DR)

Video ini mereorganisasi struktur file actions untuk **better scalability** dengan memindahkan semua interfaces dan action creators terkait `todos` ke file terpisah: `actions/todos.ts`. File `actions/index.ts` sekarang menjadi **barrel export** yang mengekspor semua dari `todos.ts` dan `types.ts` dengan `export * from`. Pola ini membuat aplikasi lebih scalable: setiap resource (users, posts, etc.) punya file sendiri, dan `index.ts` menjadi central export point. Dengan pola ini, imports menjadi lebih clean: cukup `from '../actions'` untuk semua action-related things.

---

## 2. Visualisasi Konsep (Type System)

### File Structure: Before vs After

```
┌─────────────────────────────────────────────────────────────────┐
│         FILE STRUCTURE: BEFORE                                  │
└─────────────────────────────────────────────────────────────────┘

ACTIONS DIRECTORY:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  src/actions/                                                   │
│  ├── index.ts          ← BESAR! Semua action creators di sini  │
│  │   ├── Interface Todo                                         │
│  │   ├── Interface FetchTodosAction                             │
│  │   ├── Interface DeleteTodoAction                             │
│  │   ├── fetchTodos() action creator                           │
│  │   └── deleteTodo() action creator                           │
│  │                                                             │
│  └── types.ts          ← ActionTypes enum                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

PROBLEM:
- index.ts terlalu besar (interfaces + action creators)
- Sulit maintain untuk aplikasi besar
- Tidak scalable untuk multiple resources


┌─────────────────────────────────────────────────────────────────┐
│         FILE STRUCTURE: AFTER                                   │
└─────────────────────────────────────────────────────────────────┘

ACTIONS DIRECTORY:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  src/actions/                                                   │
│  ├── index.ts          ← Barrel export (central export point)   │
│  │   ├── export * from './todos'                               │
│  │   └── export * from './types'                               │
│  │                                                             │
│  ├── todos.ts          ← Todos-related (BARU!)                  │
│  │   ├── interface Todo                                          │
│  │   ├── interface FetchTodosAction                             │
│  │   ├── interface DeleteTodoAction                             │
│  │   ├── fetchTodos()                                           │
│  │   └── deleteTodo()                                           │
│  │                                                             │
│  └── types.ts          ← ActionTypes enum                       │
│      ├── enum ActionTypes                                       │
│      └── export ActionTypes                                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

BENEFITS:
- File lebih kecil dan focused
- Scalable untuk multiple resources
- Clean imports dari index.ts
```

### TypeScript vs JavaScript File Size

```
┌─────────────────────────────────────────────────────────────────┐
│      TYPESCRIPT VS JAVASCRIPT FILE SIZE                         │
└─────────────────────────────────────────────────────────────────┘

JAVASCRIPT ACTIONS (no types):
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  // actions/index.js                                            │
│                                                                 │
│  export const fetchTodos = () => {                             │
│    return async (dispatch) => {                                │
│      const response = await axios.get(url);                     │
│      dispatch({ type: 'FETCH_TODOS', payload: response.data });│
│    };                                                          │
│  };                                                            │
│                                                                 │
│  export const deleteTodo = (id) => {                           │
│    return { type: 'DELETE_TODO', payload: id };                │
│  };                                                            │
│                                                                 │
│  → Hanya action creators                                       │
│  → File size manageable                                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


TYPESCRIPT ACTIONS (dengan types):
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  // actions/index.ts                                            │
│                                                                 │
│  interface Todo { }                                             │
│  interface FetchTodosAction { }                                │
│  interface DeleteTodoAction { }                                │
│                                                                 │
│  export const fetchTodos = () => { ... };                      │
│  export const deleteTodo = (id: number) => { ... };            │
│                                                                 │
│  → Interfaces + action creators                                 │
│  → File size ~2x lebih besar!                                   │
│  → Susah maintain untuk large apps                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Barrel Export Pattern

```
┌─────────────────────────────────────────────────────────────────┐
│      BARREL EXPORT PATTERN                                      │
└─────────────────────────────────────────────────────────────────┘

CONCEPT:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  Gunakan index.ts sebagai "central export point"                │
│  Re-export semua dari module files                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


ACTIONS/INDEX.TS (barrel):
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  // Re-export semua dari todos.ts                              │
│  export * from './todos';                                       │
│                                                                 │
│  // Re-export semua dari types.ts                              │
│  export * from './types';                                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


USAGE DI OTHER FILES:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  // Sebelum (perlu 2 imports):                                 │
│  import { Todo, fetchTodos } from '../actions/index';           │
│  import { ActionTypes } from '../actions/types';               │
│                                                                 │
│  // Sesudah (cukup 1 import):                                  │
│  import { Todo, fetchTodos, ActionTypes } from '../actions';    │
│                                                                 │
│  Semua dari '../actions' karena index.ts re-export semua!       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Scalability untuk Multiple Resources

```
┌─────────────────────────────────────────────────────────────────┐
│      SCALABILITY FOR MULTIPLE RESOURCES                          │
└─────────────────────────────────────────────────────────────────┘

FUTURE STRUCTURE dengan multiple resources:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  src/actions/                                                   │
│  ├── index.ts          ← Barrel export                          │
│  │   ├── export * from './todos'                               │
│  │   ├── export * from './users'                               │
│  │   ├── export * from './posts'                               │
│  │   ├── export * from './images'                              │
│  │   └── export * from './types'                               │
│  │                                                             │
│  ├── todos.ts          ← Todos actions                         │
│  │   ├── interface Todo                                          │
│  │   ├── fetchTodos()                                           │
│  │   └── deleteTodo()                                           │
│  │                                                             │
│  ├── users.ts          ← Users actions                         │
│  │   ├── interface User                                          │
│  │   ├── fetchUsers()                                           │
│  │   └── deleteUser()                                           │
│  │                                                             │
│  ├── posts.ts          ← Posts actions                         │
│  │   ├── interface Post                                          │
│  │   ├── fetchPosts()                                           │
│  │   └── deletePost()                                           │
│  │                                                             │
│  └── types.ts          ← Shared types                          │
│      └── enum ActionTypes                                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

BENEFITS:
- Setiap resource punya file sendiri
- Mudah navigate dan maintain
- Barrel export memudahkan imports
- Scalable untuk large applications
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 3.1 Masalah: File Terlalu Besar

**Sebelum reorganisasi (`actions/index.ts`):**
```typescript
import axios from 'axios';
import { Dispatch } from 'redux';
import { ActionTypes } from './types';

// Interface Todo
interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

// Interface FetchTodosAction
export interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];
}

// Interface DeleteTodoAction
interface DeleteTodoAction {
  type: ActionTypes.DELETE_TODO;
  payload: number;
}

// Action creator fetchTodos
export const fetchTodos = () => {
  return async (dispatch: Dispatch) => {
    const url = 'https://jsonplaceholder.typicode.com/todos';
    const response = await axios.get<Todo[]>(url);

    dispatch<FetchTodosAction>({
      type: ActionTypes.FETCH_TODOS,
      payload: response.data
    });
  };
};

// Action creator deleteTodo
export const deleteTodo = (id: number): DeleteTodoAction => {
  return {
    type: ActionTypes.DELETE_TODO,
    payload: id
  };
};
```

**Masalah:**
- File terlalu besar (interfaces + action creators)
- Susah navigate untuk large apps
- Tidak scalable

### 3.2 Solusi: Pisahkan ke File Berdasarkan Resource

**Konsep:**
- Setiap resource punya file sendiri
- `todos.ts` untuk todos-related
- `users.ts` untuk users-related (future)
- `posts.ts` untuk posts-related (future)

**Langkah 1: Buat file `todos.ts`**

**Di file: `src/actions/todos.ts` (BARU!)**
```typescript
import axios from 'axios';
import { Dispatch } from 'redux';
import { ActionTypes } from './types';

// Interface Todo
export interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

// Interface FetchTodosAction
export interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];
}

// Interface DeleteTodoAction
export interface DeleteTodoAction {
  type: ActionTypes.DELETE_TODO;
  payload: number;
}

// Action creator fetchTodos
export const fetchTodos = () => {
  return async (dispatch: Dispatch) => {
    const url = 'https://jsonplaceholder.typicode.com/todos';
    const response = await axios.get<Todo[]>(url);

    dispatch<FetchTodosAction>({
      type: ActionTypes.FETCH_TODOS,
      payload: response.data
    });
  };
};

// Action creator deleteTodo
export const deleteTodo = (id: number): DeleteTodoAction => {
  return {
    type: ActionTypes.DELETE_TODO,
    payload: id
  };
};
```

**Langkah 2: Update `index.ts` menjadi barrel export**

**Di file: `src/actions/index.ts`**
```typescript
export * from './todos';
export * from './types';
```

**Penjelasan:**
- `export * from './todos'` - Re-export semua dari todos.ts
- `export * from './types'` - Re-export semua dari types.ts
- `index.ts` sekarang cuma barrel export, sangat kecil!

### 3.3 Barrel Export Pattern

**Apa itu barrel export?**
```typescript
// index.ts
export * from './todos';
export * from './types';
```

**Artinya:**
- Re-export semua exports dari file yang di-import
- Dari luar, seolah-olah semua exports berasal dari index.ts

**Benefits:**
1. Single import point
2. Cleaner imports
3. Better organization

**Example:**
```typescript
// Di reducer:
// Sebelum (2 imports):
import { Todo, FetchTodosAction } from '../actions/index';
import { ActionTypes } from '../actions/types';

// Sesudah (1 import):
import { Todo, FetchTodosAction, ActionTypes } from '../actions';
```

### 3.4 Update Imports di Other Files

**Di file: `src/reducers/todosReducer.ts`**

**Before:**
```typescript
import { Todo, FetchTodosAction } from '../actions';
import { ActionTypes } from '../actions/types';
```

**After:**
```typescript
import { Todo, FetchTodosAction, ActionTypes } from '../actions';
```

**Explanation:**
- Cukup satu import dari `../actions`
- `index.ts` re-export semua dari `todos.ts` dan `types.ts`
- Imports jadi lebih clean

### 3.5 Scalability Pattern

**Untuk multiple resources (future):**

**Structure:**
```
actions/
├── index.ts    (barrel export)
├── todos.ts    (todos actions)
├── users.ts    (users actions)
├── posts.ts    (posts actions)
└── types.ts    (shared types)
```

**Barrel export:**
```typescript
// actions/index.ts
export * from './todos';
export * from './users';
export * from './posts';
export * from './types';
```

**Usage:**
```typescript
// Semua dalam satu import!
import { Todo, User, Post, fetchTodos, fetchUsers, fetchPosts, ActionTypes } from '../actions';
```

---

## 4. Bedah Kode & Implementasi

### 4.1 Complete File: src/actions/todos.ts (BARU!)

```typescript
import axios from 'axios';
import { Dispatch } from 'redux';
import { ActionTypes } from './types';

// Interfaces
export interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

export interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];
}

export interface DeleteTodoAction {
  type: ActionTypes.DELETE_TODO;
  payload: number;
}

// Action creators
export const fetchTodos = () => {
  return async (dispatch: Dispatch) => {
    const url = 'https://jsonplaceholder.typicode.com/todos';
    const response = await axios.get<Todo[]>(url);

    dispatch<FetchTodosAction>({
      type: ActionTypes.FETCH_TODOS,
      payload: response.data
    });
  };
};

export const deleteTodo = (id: number): DeleteTodoAction => {
  return {
    type: ActionTypes.DELETE_TODO,
    payload: id
  };
};
```

### 4.2 Complete File: src/actions/index.ts (Update)

```typescript
export * from './todos';
export * from './types';
```

### 4.3 Complete File: src/actions/types.ts (Sama)

```typescript
export enum ActionTypes {
  FETCH_TODOS,
  DELETE_TODO
}
```

### 4.4 Updated Imports di reducers

**Di file: `src/reducers/todosReducer.ts`**

**Before:**
```typescript
import { Todo, FetchTodosAction } from '../actions';
import { ActionTypes } from '../actions/types';
```

**After:**
```typescript
import { Todo, FetchTodosAction, ActionTypes } from '../actions';
```

---

## 5. Best Practices

### ✅ DO's (Lakukan)

**1. Organize by resource:**
```typescript
//todos.ts → Todos-related
//users.ts → Users-related
//posts.ts → Posts-related
```

**2. Gunakan barrel exports:**
```typescript
export * from './todos';
export * from './types';
```

**3. Export interfaces:**
```typescript
export interface Todo { }
export interface FetchTodosAction { }
```

**4. Single import dari barrel:**
```typescript
import { Todo, fetchTodos, ActionTypes } from '../actions';
```

**5. Keep files focused:**
```typescript
// todos.ts hanya todos-related
// types.ts hanya shared types
```

### ❌ DON'Ts (Hindari)

**1. Jangan biarkan file terlalu besar:**
```typescript
// ❌ index.ts dengan semua action creators
// ✅ Pisah ke todos.ts, users.ts, etc.
```

**2. Jangan lupa export:**
```typescript
// ❌ Wrong:
interface Todo { }

// ✅ Correct:
export interface Todo { }
```

**3. Jangan lupa re-export:**
```typescript
// ❌ Wrong:
// index.ts kosong atau tidak re-export

// ✅ Correct:
export * from './todos';
export * from './types';
```

---

## 6. Comparison: File Organization

### Before (Single Large File)

```typescript
// actions/index.ts
interface Todo { }
interface FetchTodosAction { }
interface DeleteTodoAction { }

export const fetchTodos = () => { };
export const deleteTodo = (id) => { };
```

### After (Multiple Focused Files)

```typescript
// actions/todos.ts
export interface Todo { }
export interface FetchTodosAction { }
export interface DeleteTodoAction { }

export const fetchTodos = () => { };
export const deleteTodo = (id) => { };

// actions/index.ts
export * from './todos';
export * from './types';
```

---

## 7. Troubleshooting

### Error 1: Cannot find module

**Problem:**
```typescript
import { Todo } from '../actions';
// Error: Cannot find module '../actions/Todo'
```

**Solution:**
```typescript
// Pastikan export di todos.ts:
export interface Todo { }

// Pastikan re-export di index.ts:
export * from './todos';
```

### Error 2: Import is not exported

**Problem:**
```typescript
import { ActionTypes } from '../actions/todos';
// Error: 'ActionTypes' is not exported from '../actions/todos'
```

**Solution:**
```typescript
// Import dari barrel index.ts:
import { ActionTypes } from '../actions';

// Atau import dari types.ts:
import { ActionTypes } from '../actions/types';
```

---

## 8. Summary Checklist

Setelah video ini, Anda harus punya:

- [ ] ✅ File `actions/todos.ts` dibuat
- [ ] ✅ Semua todos-related code dipindah ke `todos.ts`
- [ ] ✅ Interfaces di-export dari `todos.ts`
- [ ] ✅ Action creators di-export dari `todos.ts`
- [ ] ✅ `actions/index.ts` menjadi barrel export
- [ ] ✅ `export * from './todos'`
- [ ] ✅ `export * from './types'`
- [ ] ✅ Imports di reducer di-update
- [ ] ✅ Single import dari `../actions`

**File structure saat ini:**
```
src/actions/
├── index.ts    ← Barrel export
├── todos.ts    ← Todos actions & interfaces
└── types.ts    ← ActionTypes enum
```

**Kode `actions/index.ts` (baru):**
```typescript
export * from './todos';
export * from './types';
```

**Kode `actions/todos.ts` (baru):**
```typescript
import axios from 'axios';
import { Dispatch } from 'redux';
import { ActionTypes } from './types';

export interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

export interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];
}

export interface DeleteTodoAction {
  type: ActionTypes.DELETE_TODO;
  payload: number;
}

export const fetchTodos = () => { };
export const deleteTodo = (id: number) => { };
```

**Progress:**
- [x] File organization ✅
- [x] Barrel exports ✅
- [ ] Update reducer untuk DELETE_TODO (next video)
- [ ] Connect deleteTodo ke component (future)

**Next Steps:**
Di video berikutnya, kita akan mengupdate reducer untuk handle DELETE_TODO action! 🎯

---

## 9. Quick Reference

**Barrel export pattern:**
```typescript
// actions/index.ts
export * from './todos';
export * from './types';
```

**Usage:**
```typescript
import { Todo, fetchTodos, ActionTypes } from '../actions';
```

**File organization:**
```
actions/
├── index.ts    (barrel)
├── todos.ts    (resource-specific)
└── types.ts    (shared types)
```

**Scalability:**
```
actions/
├── index.ts    (exports all)
├── todos.ts
├── users.ts    (future)
├── posts.ts    (future)
└── types.ts
```
