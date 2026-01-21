# Membuat Delete Todo Action Creator dengan TypeScript

## 1. Inti Pembahasan (TL;DR)

Video ini memulai implementasi fitur **delete todo** dengan menambahkan (1) Action type baru `DELETE_TODO` ke enum `ActionTypes`, (2) Interface `DeleteTodoAction` yang mendefinisikan structure action dengan `type` dan `payload: number` (ID todo), dan (3) Action creator `deleteTodo(id: number)` yang **bukan async** (tidak pakai Redux Thunk) karena hanya mengembalikan action object biasa. Ini berbeda dengan `fetchTodos` yang async karena perlu API request. Instruktor menunjukkan pattern yang sama: define interface → create action creator → validate dengan interface → nanti akan di-update di reducer dan component.

---

## 2. Visualisasi Konsep (Type System)

### Sync vs Async Action Creators

```
┌─────────────────────────────────────────────────────────────────┐
│      ASYNC VS SYNC ACTION CREATORS                              │
└─────────────────────────────────────────────────────────────────┘

ASYNC ACTION CREATOR (fetchTodos):
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  export const fetchTodos = () => {                             │
│    return async (dispatch: Dispatch) => {                       │
│      const response = await axios.get<Todo[]>(url);             │
│      dispatch<FetchTodosAction>({                               │
│        type: ActionTypes.FETCH_TODOS,                          │
│        payload: response.data                                   │
│      });                                                       │
│    };                                                          │
│  };                                                            │
│                                                                 │
│  ✅ Menggunakan Redux Thunk                                     │
│  ✅ Return function (bukan object)                              │
│  ✅ Async/await untuk API request                               │
│  ✅ Dispatch action di dalam thunk                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


SYNC ACTION CREATOR (deleteTodo):
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  export const deleteTodo = (id: number): DeleteTodoAction => {  │
│    return {                                                     │
│      type: ActionTypes.DELETE_TODO,                            │
│      payload: id                                                │
│    };                                                          │
│  };                                                            │
│                                                                 │
│  ✅ TIDAK menggunakan Redux Thunk                               │
│  ✅ Return object (langsung)                                    │
│  ✅ Tidak ada async/await                                       │
│  ✅ Tidak perlu dispatch manual                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Action Interface Pattern

```
┌─────────────────────────────────────────────────────────────────┐
│      ACTION INTERFACE PATTERN                                   │
└─────────────────────────────────────────────────────────────────┘

PATTERN UNTUK SETIAP ACTION:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  1. Definisikan action type di enum                             │
│  2. Buat interface untuk action structure                       │
│  3. Buat action creator yang return object sesuai interface     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


CONTOH DELETE TODO:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  // 1. Enum action type                                         │
│  enum ActionTypes {                                            │
│    FETCH_TODOS,                                                 │
│    DELETE_TODO  // ← BARU!                                     │
│  }                                                             │
│                                                                 │
│  // 2. Interface action structure                              │
│  interface DeleteTodoAction {                                  │
│    type: ActionTypes.DELETE_TODO;                              │
│    payload: number;  // ID todo yang di-delete                  │
│  }                                                             │
│                                                                 │
│  // 3. Action creator                                           │
│  export const deleteTodo = (id: number): DeleteTodoAction => {  │
│    return {                                                     │
│      type: ActionTypes.DELETE_TODO,                            │
│      payload: id                                                │
│    };                                                          │
│  };                                                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Payload: Todo Object vs ID Only

```
┌─────────────────────────────────────────────────────────────────┐
│      PAYLOAD DESIGN: FULL OBJECT VS ID ONLY                      │
└─────────────────────────────────────────────────────────────────┘

OPTION 1: Payload berupa full Todo object
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  interface DeleteTodoAction {                                  │
│    type: ActionTypes.DELETE_TODO;                              │
│    payload: Todo;  // Full object                               │
│  }                                                             │
│                                                                 │
│  deleteTodo(todo: Todo): DeleteTodoAction {                    │
│    return {                                                     │
│      type: ActionTypes.DELETE_TODO,                            │
│      payload: todo  // Kirim full object                        │
│    };                                                          │
│  }                                                             │
│                                                                 │
│  ❌ Reducer harus extract ID dari todo                         │
│  ❌ Lebih banyak data di-transfer                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


OPTION 2: Payload berupa ID only (yang dipakai)
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  interface DeleteTodoAction {                                  │
│    type: ActionTypes.DELETE_TODO;                              │
│    payload: number;  // ID saja                                 │
│  }                                                             │
│                                                                 │
│  deleteTodo(id: number): DeleteTodoAction {                    │
│    return {                                                     │
│      type: ActionTypes.DELETE_TODO,                            │
│      payload: id  // Kirim ID saja                              │
│    };                                                          │
│  }                                                             │
│                                                                 │
│  ✅ Reducer langsung pakai ID                                  │
│  ✅ Less data di-transfer                                       │
│  ✅ Lebih efficient                                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Type Validation dengan Interface

```
┌─────────────────────────────────────────────────────────────────┐
│      TYPE VALIDATION FLOW                                       │
└─────────────────────────────────────────────────────────────────┘

ACTION CREATOR:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  export const deleteTodo = (id: number): DeleteTodoAction => {  │
│    return {                                                     │
│      type: ActionTypes.DELETE_TODO,                            │
│      payload: id                                                │
│    };                                                          │
│  };                                                            │
│                     ^^^^^^^^^^^^^^^^                            │
│                     Return type annotation                      │
│                     TypeScript validasi output!                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


TYPE CHECKING:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  TypeScript check:                                              │
│                                                                 │
│  1. type === ActionTypes.DELETE_TODO? ✅                        │
│  2. payload === number? ✅                                      │
│  3. Return value sesuai DeleteTodoAction? ✅                    │
│                                                                 │
│  Jika salah:                                                    │
│  ❌ Type 'ActionTypes.FETCH_TODOS' is not assignable...         │
│  ❌ Type 'string' is not assignable to type 'number'            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 3.1 Tambahkan Action Type ke Enum

**Langkah 1: Update ActionTypes enum**

**Di file: `src/actions/types.ts`**
```typescript
export enum ActionTypes {
  FETCH_TODOS,  // = 0
  DELETE_TODO   // = 1 (BARU!)
}
```

**Penjelasan:**
- Tambahkan `DELETE_TODO` ke enum
- Numeric enum auto-increment: 0, 1, 2, ...
- Unique identifier untuk delete action

**Use case di reducer (nanti):**
```typescript
switch (action.type) {
  case ActionTypes.FETCH_TODOS:
    // Handle fetch
  case ActionTypes.DELETE_TODO:  // BARU!
    // Handle delete
}
```

### 3.2 Buat Interface DeleteTodoAction

**Langkah 2: Define action interface**

**Di file: `src/actions/index.ts`**
```typescript
// Setelah FetchTodosAction interface
interface DeleteTodoAction {
  type: ActionTypes.DELETE_TODO;
  payload: number;  // ID todo
}
```

**Penjelasan interface:**

**1. `type` property:**
```typescript
type: ActionTypes.DELETE_TODO;
```
- Harus bernilai `ActionTypes.DELETE_TODO` (= 1)
- Bukan action type lain

**2. `payload` property:**
```typescript
payload: number;
```
- ID dari todo yang akan di-delete
- Tipe `number` (bukan full `Todo` object)
- Lebih efficient

**Kenapa number, bukan Todo?**
```typescript
// Hanya butuh ID untuk delete
// Reducer nanti: filter out todo dengan ID tersebut

// Kalau Todo object:
payload: Todo  // Lebih banyak data, tidak perlu
```

### 3.3 Membuat Action Creator deleteTodo

**Langkah 3: Create action creator**

**Di file: `src/actions/index.ts`**
```typescript
export const deleteTodo = (id: number): DeleteTodoAction => {
  return {
    type: ActionTypes.DELETE_TODO,
    payload: id
  };
};
```

**Penjelasan action creator:**

**1. Parameter:**
```typescript
(id: number)
```
- Menerima ID todo yang akan di-delete
- Type annotation: `number`

**2. Return type:**
```typescript
: DeleteTodoAction
```
- Mengembalikan object sesuai interface `DeleteTodoAction`
- TypeScript validasi output

**3. Return statement:**
```typescript
return {
  type: ActionTypes.DELETE_TODO,
  payload: id
};
```
- Action object dengan type dan payload
- Sync action (bukan thunk)

**4. Export:**
```typescript
export const deleteTodo
```
- Di-export agar bisa di-import di components

### 3.4 Sync vs Async Action Creators

**Perbedaan mendasar:**

**Async (fetchTodos):**
```typescript
export const fetchTodos = () => {
  return async (dispatch: Dispatch) => {  // Thunk
    const response = await axios.get<Todo[]>(url);
    dispatch<FetchTodosAction>({
      type: ActionTypes.FETCH_TODOS,
      payload: response.data
    });
  };
};
```

**Sync (deleteTodo):**
```typescript
export const deleteTodo = (id: number): DeleteTodoAction => {
  return {  // Direct object
    type: ActionTypes.DELETE_TODO,
    payload: id
  };
};
```

**Kenapa deleteTodo sync?**
- Tidak perlu API request
- Hanya mengirim signal ke reducer
- Reducer yang menangani deletion logic

**Redux Flow:**

```
ASYNC FLOW (fetchTodos):
Component → fetchTodos() → Thunk → API Request → dispatch() → Reducer

SYNC FLOW (deleteTodo):
Component → deleteTodo() → dispatch() → Reducer
                    ↑
                    Langsung return object, tidak ada thunk
```

### 3.5 Reuse Pattern dari fetchTodos

**Pattern yang sama:**

**1. Define action type:**
```typescript
// fetchTodos:
FETCH_TODOS

// deleteTodo:
DELETE_TODO
```

**2. Create interface:**
```typescript
// fetchTodos:
interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];
}

// deleteTodo:
interface DeleteTodoAction {
  type: ActionTypes.DELETE_TODO;
  payload: number;
}
```

**3. Create action creator:**
```typescript
// fetchTodos:
export const fetchTodos = (): AppThunk => { ... };

// deleteTodo:
export const deleteTodo = (id: number): DeleteTodoAction => { ... };
```

**Consistent pattern:**
- Setiap action punya type
- Setiap action punya interface
- Setiap action punya action creator
- Type safety di setiap step

---

## 4. Bedah Kode & Implementasi

### 4.1 Update File: src/actions/types.ts

```typescript
// Enum untuk semua action types
export enum ActionTypes {
  FETCH_TODOS,  // = 0
  DELETE_TODO   // = 1 (BARU!)
}
```

### 4.2 Update File: src/actions/index.ts (Partial)

```typescript
import axios from 'axios';
import { Dispatch } from 'redux';
import { ActionTypes } from './types';

// Interface Todo (sudah ada)
interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

// Interface FetchTodosAction (sudah ada)
export interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];
}

// Interface DeleteTodoAction (BARU!)
interface DeleteTodoAction {
  type: ActionTypes.DELETE_TODO;
  payload: number;
}

// Action creator fetchTodos (sudah ada)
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

// Action creator deleteTodo (BARU!)
export const deleteTodo = (id: number): DeleteTodoAction => {
  return {
    type: ActionTypes.DELETE_TODO,
    payload: id
  };
};
```

### 4.3 Type Validation Examples

**Correct usage:**
```typescript
deleteTodo(1);
// ✅ Returns: { type: 1, payload: 1 }
// ✅ Type: DeleteTodoAction
```

**Wrong type (caught by TypeScript):**
```typescript
deleteTodo("1");  // ❌ Error: string not assignable to number
```

**Mismatch return type:**
```typescript
export const deleteTodo = (id: number): DeleteTodoAction => {
  return {
    type: ActionTypes.FETCH_TODOS,  // ❌ Error!
    payload: id
  };
};
// Error: Type 'ActionTypes.FETCH_TODOS' is not assignable
//        to type 'ActionTypes.DELETE_TODO'
```

---

## 5. Referensi dari Context7: Redux Action Patterns

### 5.1 Action Type Constants

```typescript
// Modern approach (enum):
enum ActionTypes {
  FETCH_TODOS,
  DELETE_TODO
}

// Legacy approach (const):
const FETCH_TODOS = 'FETCH_TODOS';
const DELETE_TODO = 'DELETE_TODO';
```

### 5.2 Action Creators Pattern

```typescript
// Sync action creator:
const deleteTodo = (id: number) => ({
  type: 'DELETE_TODO',
  payload: id
});

// Async action creator (thunk):
const fetchTodos = () => {
  return async (dispatch) => {
    const response = await api.get('/todos');
    dispatch({
      type: 'FETCH_TODOS',
      payload: response.data
    });
  };
};
```

---

## 6. Best Practices

### ✅ DO's (Lakukan)

**1. Gunakan enum untuk action types:**
```typescript
enum ActionTypes {
  DELETE_TODO
}
```

**2. Buat interface untuk setiap action:**
```typescript
interface DeleteTodoAction {
  type: ActionTypes.DELETE_TODO;
  payload: number;
}
```

**3. Action creator return type annotation:**
```typescript
deleteTodo = (id: number): DeleteTodoAction => { }
```

**4. Sync actions untuk simple state updates:**
```typescript
return { type: ..., payload: ... };
```

**5. Payload minimal:**
```typescript
payload: id  // Hanya kirim yang perlu
```

### ❌ DON'Ts (Hindari)

**1. Jangan lupa export action creator:**
```typescript
// ❌ Wrong:
const deleteTodo = (id: number) => { }

// ✅ Correct:
export const deleteTodo = (id: number) => { }
```

**2. Jangan salah tipe payload:**
```typescript
// ❌ Wrong:
payload: string

// ✅ Correct:
payload: number
```

**3. Jangan lupa tambahkan ke enum:**
```typescript
// ❌ Lupa tambah DELETE_TODO ke enum
enum ActionTypes {
  FETCH_TODOS
}

// ✅ Correct:
enum ActionTypes {
  FETCH_TODOS,
  DELETE_TODO
}
```

---

## 7. Comparison: Sync vs Async Actions

### Sync Action Creator (deleteTodo)

```typescript
export const deleteTodo = (id: number): DeleteTodoAction => {
  return {
    type: ActionTypes.DELETE_TODO,
    payload: id
  };
};

// Usage:
dispatch(deleteTodo(1));
// → Langsung ke reducer
// → Tidak ada async operation
```

### Async Action Creator (fetchTodos)

```typescript
export const fetchTodos = () => {
  return async (dispatch: Dispatch) => {
    const response = await axios.get<Todo[]>(url);
    dispatch<FetchTodosAction>({
      type: ActionTypes.FETCH_TODOS,
      payload: response.data
    });
  };
};

// Usage:
dispatch(fetchTodos());
// → Masuk ke thunk middleware
// → Async operation (API call)
// → Dispatch action setelah selesai
```

---

## 8. Troubleshooting

### Error 1: Cannot find name 'ActionTypes'

**Problem:**
```typescript
type: ActionTypes.DELETE_TODO;
// Error: Cannot find name 'ActionTypes'
```

**Solution:**
```typescript
import { ActionTypes } from './types';
```

### Error 2: Type mismatch

**Problem:**
```typescript
return {
  type: ActionTypes.FETCH_TODOS,  // Wrong type!
  payload: id
};
// Error: Type 'ActionTypes.FETCH_TODOS' is not assignable
```

**Solution:**
```typescript
return {
  type: ActionTypes.DELETE_TODO,  // Correct type
  payload: id
};
```

### Error 3: Wrong payload type

**Problem:**
```typescript
deleteTodo("1");
// Error: string not assignable to number
```

**Solution:**
```typescript
deleteTodo(1);  // Pass number, not string
```

---

## 9. Summary Checklist

Setelah video ini, Anda harus punya:

- [ ] ✅ `DELETE_TODO` ditambahkan ke `ActionTypes` enum
- [ ] ✅ Interface `DeleteTodoAction` dibuat
- [ ] ✅ `type: ActionTypes.DELETE_TODO`
- [ ] ✅ `payload: number` (ID todo)
- [ ] ✅ Action creator `deleteTodo` dibuat
- [ ] ✅ Parameter: `id: number`
- [ ] ✅ Return type: `DeleteTodoAction`
- [ ] ✅ Return object dengan type dan payload
- [ ] ✅ Action creator di-export
- [ ] ⚠️ Perlu update reducer (next video)
- [ ] ⚠️ Perlu connect ke component (future video)

**Kode saat ini (`src/actions/types.ts`):**
```typescript
export enum ActionTypes {
  FETCH_TODOS,
  DELETE_TODO  // BARU!
}
```

**Kode saat ini (`src/actions/index.ts` - tambahan):**
```typescript
interface DeleteTodoAction {
  type: ActionTypes.DELETE_TODO;
  payload: number;
}

export const deleteTodo = (id: number): DeleteTodoAction => {
  return {
    type: ActionTypes.DELETE_TODO,
    payload: id
  };
};
```

**Progress:**
- [x] Action type: DELETE_TODO ✅
- [x] Action interface: DeleteTodoAction ✅
- [x] Action creator: deleteTodo ✅
- [ ] Reducer update (next video)
- [ ] Component connection (future)

**Next Steps:**
Di video berikutnya, kita akan mengupdate reducer untuk handle DELETE_TODO action dan filter out todo yang di-delete! 🎯

---

## 10. Quick Reference

**Action type enum:**
```typescript
enum ActionTypes {
  FETCH_TODOS,
  DELETE_TODO
}
```

**Action interface:**
```typescript
interface DeleteTodoAction {
  type: ActionTypes.DELETE_TODO;
  payload: number;
}
```

**Action creator sync:**
```typescript
export const deleteTodo = (id: number): DeleteTodoAction => {
  return {
    type: ActionTypes.DELETE_TODO,
    payload: id
  };
};
```

**Usage:**
```typescript
dispatch(deleteTodo(todoId));
```
