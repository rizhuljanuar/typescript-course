# Membuat Action Creator dengan Redux Thunk dan TypeScript

## 1. Inti Pembahasan (TL;DR)

Video ini membuat **action creator** untuk mengambil data todos dari JSON Placeholder API menggunakan Axios dan Redux Thunk. Instruktor menunjukkan tantangan terbesar dalam React Redux + TypeScript: **memberikan type annotation yang benar** untuk fungsi `dispatch` dan data response. Masalah yang muncul: `response.data` bertipe `any`, action type menggunakan hardcoded string (rawan typo), dan dispatch adalah generic function yang perlu type yang tepat.

---

## 2. Visualisasi Konsep (Type System)

### Flow Async Action Creator dengan Redux Thunk

```
┌─────────────────────────────────────────────────────────────────┐
│              ALUR ASYNC ACTION CREATOR                          │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ 1. COMPONENT DISPATCH THUNK ACTION                              │
│                                                                 │
│    component dispatch → fetchTodos()                            │
│         ↓                                                       │
│    fetchTodos() mengembalikan FUNCTION (bukan object!)         │
└─────────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│ 2. REDUX THUNK MIDDLEWARE INTERCEPT                            │
│                                                                 │
│    Thunk melihat: "Oh ini function, bukan action object!"      │
│    Thunk execute function dengan (dispatch, getState) args     │
└─────────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│ 3. ASYNC OPERATION DILAKUKAN                                    │
│                                                                 │
│    Axios.get(API_URL) → fetch data from JSON Placeholder       │
└─────────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│ 4. DISPATCH ACTION OBJECT SETELAH SELESAI                      │
│                                                                 │
│    dispatch({                                                   │
│      type: 'FETCH_TODOS',                                      │
│      payload: response.data                                    │
│    })                                                           │
└─────────────────────────────────────────────────────────────────┘
```

### Type Annotation Challenges

```
┌─────────────────────────────────────────────────────────────────┐
│         MASALAH TYPE ANNOTATION DI THUNK                       │
└─────────────────────────────────────────────────────────────────┘

CHALLENGE 1: Dispatch Parameter Type
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  const fetchTodos = () => {                                    │
│    return (dispatch: ???) => {  // Type apa untuk dispatch?   │
│      // ...                                                    │
│    };                                                          │
│  };                                                            │
│                                                                 │
│  ❌ Manual annotation sulit:                                  │
│     dispatch adalah function complex dari Redux                │
│                                                                 │
│  ✅ Solusi: Import type dari Redux:                           │
│     import { Dispatch } from 'redux';                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

CHALLENGE 2: Response Data Type
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  const response = await axios.get(url);                        │
│  const data = response.data;  // Type: any ❌                  │
│                                                                 │
│  ❌ Masalah:                                                   │
│     - Tidak tahu structure data                                │
│     - Tidak ada autocomplete                                  │
│     - Rawan runtime errors                                     │
│                                                                 │
│  ✅ Solusi (next video):                                      │
│     - Buat interface untuk Todo                                │
│     - Generic type untuk Axios.get<Todo[]>()                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

CHALLENGE 3: Action Type String
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  dispatch({                                                     │
│    type: 'FETCH_TODOS'  // Hardcoded string ❌                │
│  });                                                           │
│                                                                 │
│  ❌ Masalah:                                                   │
│     - Rawan typo ('FATCH_TODOS', 'fetch_todos', etc.)         │
│     - Tidak ada autocomplete                                   │
│     - Sulit refactor                                            │
│                                                                 │
│  ✅ Solusi (next video):                                      │
│     - Gunakan Enum untuk action types                          │
│     export enum ActionTypes {                                  │
│       FETCH_TODOS = 'FETCH_TODOS'                              │
│     }                                                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

CHALLENGE 4: Dispatch Generic Type
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  dispatch<ActionType>({                                        │
│    type: 'FETCH_TODOS',                                        │
│    payload: data                                               │
│  });                                                           │
│                                                                 │
│  ❌ Masalah:                                                   │
│     Dispatch adalah generic function                           │
│     Perlu specify action object type                           │
│                                                                 │
│  ✅ Solusi (next video):                                      │
│     - Buat interface untuk Action                              │
│     - dispatch<FetchTodosAction>({ ... })                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Redux Dispatch Type dari Type Definitions

```
DARI REDUX TYPE DEFINITIONS:

┌─────────────────────────────────────────────────────────────────┐
│  interface Dispatch<A extends Action = AnyAction> {             │
│    <T extends A>(action: T): T;                                │
│  }                                                             │
│                                                                 │
│  Penjelasan:                                                   │
│  - Dispatch adalah GENERIC interface                           │
│  - Generic <A> = Action type yang bisa di-dispatch            │
│  - Default = AnyAction                                        │
│  - Bisa spesifik: Dispatch<FetchTodosAction>                   │
└─────────────────────────────────────────────────────────────────┘

CONTOH PENGGUNAAN:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  // Tanpa generic (default AnyAction)                          │
│  const fetchTodos = (dispatch: Dispatch) => { ... }            │
│                                                                 │
│  // Dengan generic (specific action type)                      │
│  const fetchTodos = (dispatch: Dispatch<FetchTodosAction>) => { │
│    // TypeScript tahu exact action shape                       │
│  }                                                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### JavaScript vs TypeScript Thunk Action

```
┌─────────────────────────────────────────────────────────────────┐
│         JAVASCRIPT THUNK (NO TYPES)                            │
└─────────────────────────────────────────────────────────────────┘

export const fetchTodos = () => {
  return async (dispatch) => {
    const response = await axios.get(url);  // response type unknown
    dispatch({
      type: 'FETCH_TODOS',  // rawan typo
      payload: response.data  // data structure unknown
    });
  };
};

❌ Tidak ada type safety
❌ Autocomplete tidak membantu
❌ Rawan runtime errors


┌─────────────────────────────────────────────────────────────────┐
│         TYPESCRIPT THUNK (WITH TYPES - GOAL)                   │
└─────────────────────────────────────────────────────────────────┘

export const fetchTodos = (): ThunkAction<void, State, {}, AnyAction> => {
  return async (dispatch: Dispatch) => {
    const response = await axios.get<Todo[]>(url);  // typed!
    dispatch<FetchTodosAction>({
      type: ActionTypes.FETCH_TODOS,  // enum, no typo
      payload: response.data  // typed array!
    });
  };
};

✅ Full type safety
✅ Autocomplete membantu
✅ Compile-time error checking
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 3.1 Review JSON Placeholder API

**URL yang digunakan:**
```
https://jsonplaceholder.typicode.com/todos
```

**Response Structure:**
```json
[
  {
    "userId": 1,
    "id": 1,
    "title": "delectus aut autem",
    "completed": false
  },
  {
    "userId": 1,
    "id": 2,
    "title": "quis ut nam facilis et officia qui",
    "completed": false
  }
]
```

**Setiap Todo object memiliki:**
- `userId`: number - ID user yang memiliki todo
- `id`: number - Unique ID untuk todo
- `title`: string - Judul/deskripsi todo
- `completed`: boolean - Status completion

**Cara explore API:**
1. Buka browser
2. Navigate ke: https://jsonplaceholder.typicode.com/
3. Scroll ke "Resources" section
4. Click pada "/todos"
5. Lihat endpoint documentation

### 3.2 Membuat Folder Actions

**Step 1: Buat folder actions**
```bash
mkdir src/actions
```

**Step 2: Buat file index.ts**
```bash
touch src/actions/index.ts
```

**Project structure:**
```
src/
├── actions/
│   └── index.ts        ← Action creators
├── components/
│   └── App.tsx
├── reducers/
│   └── index.ts
└── index.tsx
```

### 3.3 Membuat Action Creator Dasar

**Kode awal (JavaScript-like):**
```typescript
// src/actions/index.ts

import axios from 'axios';

export const fetchTodos = () => {
  // Mengembalikan function (thunk action)
  return async (dispatch) => {
    const response = await axios.get(url);
    dispatch({
      type: 'FETCH_TODOS',
      payload: response.data
    });
  };
};
```

**Penjelasan:**
1. `fetchTodos` adalah **action creator**
2. Mengembalikan **function** (bukan object) → ini ciri thunk
3. Function menerima `dispatch` parameter
4. Function adalah **async** untuk bisa pakai `await`
5. `axios.get()` melakukan HTTP request
6. Setelah dapat response, `dispatch()` action object

**Redux Thunk Pattern:**
```
Regular Action Creator:
  → Action creator returns OBJECT
  → Object langsung di-dispatch ke reducers

Thunk Action Creator:
  → Action creator returns FUNCTION
  → Redux Thunk executes function
  → Function dispatch objects saat waktu yang tepat
```

### 3.4 Type Annotation untuk Dispatch - MASALAH UTAMA

**Masalah yang muncul:**
```typescript
export const fetchTodos = () => {
  return async (dispatch) => {  // ❌ Error: Parameter 'dispatch' implicitly has 'any' type
    // ...
  };
};
```

**Kenapa ini sulit?**
- `dispatch` adalah function complex dari Redux
- Tidak mudah membuat manual type annotation
- Perlu lihat type definition files Redux

**Solusi: Import Dispatch type dari Redux**

**Step 1: Import Redux**
```typescript
import axios from 'axios';
import { Dispatch } from 'redux';  // Import Dispatch interface
```

**Step 2: Command+Click untuk explore type definitions**

**Yang ada di Redux type definitions:**
```typescript
// Di node_modules/redux/index.d.ts

interface Dispatch<A extends Action = AnyAction> {
  <T extends A>(action: T, ...extraArgs: any[]): T;
}
```

**Penjelasan Dispatch interface:**
- `Dispatch` adalah **generic interface**
- Generic `<A>` = tipe action yang bisa di-dispatch
- Default = `AnyAction`
- Method menerima action dan mengembalikan action yang sama

**Step 3: Gunakan Dispatch sebagai annotation**
```typescript
export const fetchTodos = () => {
  return async (dispatch: Dispatch) => {
    // Sekarang dispatch sudah ter-typed!
    const response = await axios.get(url);
    dispatch({
      type: 'FETCH_TODOS',
      payload: response.data
    });
  };
};
```

### 3.5 Implementasi Axios Request

**URL variable:**
```typescript
const url = 'https://jsonplaceholder.typicode.com/todos';
```

**Complete request:**
```typescript
export const fetchTodos = () => {
  return async (dispatch: Dispatch) => {
    const url = 'https://jsonplaceholder.typicode.com/todos';
    const response = await axios.get(url);

    dispatch({
      type: 'FETCH_TODOS',
      payload: response.data
    });
  };
};
```

**Penjelasan Axios:**
- `axios.get(url)` membuat GET request
- Mengembalikan Promise
- `await` menunggu response
- `response.data` berisi data dari API

### 3.6 MASALAH: Tidak Ada Type Safety (Current State)

**Kode lengkap saat ini:**
```typescript
import axios from 'axios';
import { Dispatch } from 'redux';

export const fetchTodos = () => {
  return async (dispatch: Dispatch) => {
    const url = 'https://jsonplaceholder.typicode.com/todos';
    const response = await axios.get(url);

    dispatch({
      type: 'FETCH_TODOS',
      payload: response.data
    });
  };
};
```

**3 Masalah Type Safety:**

**Masalah 1: `response.data` bertipe `any`**
```typescript
const response = await axios.get(url);
const data = response.data; // Type: any ❌

// Tidak tahu structure data
// Tidak ada autocomplete
// Rawan errors
```

**Masalah 2: Hardcoded string untuk action type**
```typescript
dispatch({
  type: 'FETCH_TODOS'  // String literal, rawan typo ❌
});

// Bisa salah ketik: 'FATCH_TODOS', 'fetch_todos', etc.
// Tidak ada autocomplete
// Sulit refactor
```

**Masalah 3: Dispatch tidak tahu action shape**
```typescript
dispatch({
  type: 'FETCH_TODOS',
  payload: response.data
});
// TypeScript tidak tahu:
// - Apakah 'payload' property ada?
// - Apakah type harus string tertentu saja?
// - Apakah ada required properties lain?
```

### 3.7 Apa yang Akan Diperbaiki di Video Berikutnya?

**Fix 1: Type untuk Response Data**
```typescript
// Buat interface Todo
interface Todo {
  userId: number;
  id: number;
  title: string;
  completed: boolean;
}

// Gunakan generic di Axios
const response = await axios.get<Todo[]>(url);
// response.data sekarang Todo[] ✅
```

**Fix 2: Enum untuk Action Types**
```typescript
// Buat enum
export enum ActionTypes {
  FETCH_TODOS = 'FETCH_TODOS'
}

// Gunakan enum
dispatch({
  type: ActionTypes.FETCH_TODOS  // Autocomplete ✅
});
```

**Fix 3: Type-safe Dispatch**
```typescript
// Buat interface untuk Action
interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];
}

// Dispatch dengan generic
dispatch<FetchTodosAction>({
  type: ActionTypes.FETCH_TODOS,
  payload: response.data
});
// TypeScript validasi shape! ✅
```

---

## 4. Bedah Kode & Error

### 4.1 Current Implementation (Tanpa Type Safety)

```typescript
// src/actions/index.ts

import axios from 'axios';
import { Dispatch } from 'redux';

export const fetchTodos = () => {
  return async (dispatch: Dispatch) => {
    const url = 'https://jsonplaceholder.typicode.com/todos';
    const response = await axios.get(url);

    dispatch({
      type: 'FETCH_TODOS',
      payload: response.data
    });
  };
};
```

**Status saat ini:**
- ✅ Kode berjalan (runtime OK)
- ❌ Tidak ada type safety
- ❌ `response.data` = `any`
- ❌ Action type = hardcoded string
- ❌ Dispatch tidak tahu action shape

### 4.2 Error: Parameter Implicitly Has 'Any' Type

**Before adding Dispatch type:**
```typescript
export const fetchTodos = () => {
  return async (dispatch) => {  // ❌ ERROR
    // TS7006: Parameter 'dispatch' implicitly has an 'any' type
  };
};
```

**Error message:**
```
TS7006: Parameter 'dispatch' implicitly has an 'any' type,
but a better type is available for variables of type 'Dispatch'.
```

**Fix:**
```typescript
import { Dispatch } from 'redux';

export const fetchTodos = () => {
  return async (dispatch: Dispatch) => {  // ✅ Fixed
    // ...
  };
};
```

### 4.3 Type Annotation dari Redux Type Definitions

**Cara menemukan Dispatch type:**

**Step 1: Import Redux**
```typescript
import { something } from 'redux';
```

**Step 2: Command+Click (Mac) / Ctrl+Click (Windows) pada 'redux'**

**Step 3: Akan membuka file type definitions:**
```typescript
// File: node_modules/redux/index.d.ts

export interface Dispatch<A extends Action = AnyAction> {
  <T extends A>(action: T, ...extraArgs: any[]): T;
}

export interface Action {
  type: string | symbol;
}

export interface AnyAction extends Action {
  // Extra generic properties allowed
  [extraProps: string]: any;
}
```

**Penjelasan:**
1. `Dispatch` adalah generic interface
2. `<A extends Action>` = type parameter untuk action types
3. `= AnyAction` = default value jika tidak specified
4. Method signature: menerima action, returns action

**Usage examples:**
```typescript
// Default (AnyAction)
let d1: Dispatch;

// Specific action type
let d2: Dispatch<MyCustomAction>;

// Multiple action types (union)
let d3: Dispatch<Action1 | Action2 | Action3>;
```

### 4.4 Menjelajahi Redux Type Definitions

**Cara explore:**

**1. Search untuk 'dispatch' di file:**
```
Cari: "interface Dispatch"
```

**2. Baca documentation comment:**
```typescript
/**
 * A dispatch function can be used to dispatch actions.
 * The function takes an action and returns the same action.
 */
export interface Dispatch<A extends Action = AnyAction> {
  <T extends A>(action: T): T;
}
```

**3. Lihat Action interface:**
```typescript
export interface Action {
  type: string | symbol;
}
```

**4. Lihat AnyAction:**
```typescript
export interface AnyAction extends Action {
  [extraProps: string]: any;
}
```

**Key insight:**
- **Action** minimal punya `type: string | symbol`
- **AnyAction** memungkinkan additional properties
- **Dispatch** generic memungkinkan spesifik action types

### 4.5 Dispatch Generic Function

**Dispatch adalah generic function:**

```typescript
interface Dispatch<A extends Action = AnyAction> {
  <T extends A>(action: T): T;
}
```

**Praktis:**
```typescript
// Dispatch menerima action object
dispatch(myAction);

// Tapi bisa juga specify generic type
dispatch<MySpecificAction>({
  type: 'MY_ACTION',
  payload: data
});
```

**Contoh konkret:**
```typescript
// Tanpa generic (default AnyAction)
dispatch({
  type: 'FETCH_TODOS',
  payload: data,
  randomProp: 'anything'  // Allowed karena AnyAction
});

// Dengan generic (strict)
interface FetchTodosAction {
  type: 'FETCH_TODOS';
  payload: Todo[];
}

dispatch<FetchTodosAction>({
  type: 'FETCH_TODOS',
  payload: data
  // randomProp: 'anything'  // ❌ Error! Property not in FetchTodosAction
});
```

---

## 5. Referensi dari Context7: Redux Thunk + TypeScript

### 5.1 ThunkAction Type (Dari Dokumentasi Redux)

```typescript
import { ThunkAction } from 'redux-thunk';
import { UnknownAction } from 'redux';
import { RootState } from './store';

// ThunkAction signature:
export type ThunkAction<
  R,      // Return type dari thunk function
  S,      // State type (dari getState)
  E,      // Extra argument type
  A       // Action types yang bisa di-dispatch
> = (
  dispatch: ThunkDispatch<S, E, A>,
  getState: () => S,
  extraArgument: E
) => R;
```

**Contoh penggunaan:**
```typescript
// Thunk untuk fetch todos
export const fetchTodos = (): ThunkAction<
  Promise<void>,  // Return type
  RootState,      // State type
  unknown,        // No extra args
  UnknownAction   // Action types
> => async (dispatch) => {
  const response = await axios.get<Todo[]>('/api/todos');
  dispatch({ type: 'FETCH_TODOS', payload: response.data });
};
```

### 5.2 AppThunk Type Alias

**Untuk mengurangi boilerplate:**
```typescript
export type AppThunk<ReturnType = void> = ThunkAction<
  ReturnType,
  RootState,
  unknown,
  UnknownAction
>;
```

**Penggunaan:**
```typescript
// Lebih simple!
export const fetchTodos = (): AppThunk<Promise<void>> => async (dispatch) => {
  const response = await axios.get<Todo[]>('/api/todos');
  dispatch({ type: 'FETCH_TODOS', payload: response.data });
};
```

### 5.3 Typed Thunk dengan createAsyncThunk (Redux Toolkit)

```typescript
import { createAsyncThunk } from '@reduxjs/toolkit';

// TypeScript integration
export const fetchTodos = createAsyncThunk(
  'todos/fetch',
  async (userId: number, thunkApi) => {
    const response = await axios.get<Todo[]>(`/todos?userId=${userId}`);
    return response.data;
  }
);
```

---

## 6. Comparison: Regular Action vs Thunk Action

### Regular Action (Sync)

```typescript
// Action creator returns OBJECT
export const increment = () => {
  return {
    type: 'INCREMENT'
  };
};

// Usage
dispatch(increment());
// → Langsung masuk ke reducers
```

### Thunk Action (Async)

```typescript
// Action creator returns FUNCTION
export const fetchTodos = () => {
  return async (dispatch: Dispatch) => {
    // 1. Lakukan async operation
    const response = await axios.get(url);

    // 2. Dispatch action saat selesai
    dispatch({
      type: 'FETCH_TODOS',
      payload: response.data
    });
  };
};

// Usage
dispatch(fetchTodos());
// → Redux Thunk intercepts
// → Executes function
// → Function dispatches actions
```

### Perbedaan Utama

| Aspect | Regular Action | Thunk Action |
|--------|---------------|--------------|
| Returns | Object | Function |
| Use case | Sync state updates | Async operations |
| Middleware needed | None | redux-thunk |
| Can do side effects | No | Yes (API calls, delays, etc.) |
| Multiple dispatches | No | Yes |

---

## 7. Common Patterns Redux Thunk

### Pattern 1: Simple Fetch

```typescript
export const fetchTodos = (): AppThunk => async (dispatch) => {
  const response = await axios.get('/api/todos');
  dispatch({
    type: 'FETCH_TODOS',
    payload: response.data
  });
};
```

### Pattern 2: Request/Success/Error

```typescript
export const fetchTodos = (): AppThunk => async (dispatch) => {
  // 1. Request started
  dispatch({ type: 'FETCH_TODOS_REQUEST' });

  try {
    const response = await axios.get('/api/todos');

    // 2. Success
    dispatch({
      type: 'FETCH_TODOS_SUCCESS',
      payload: response.data
    });
  } catch (error) {
    // 3. Error
    dispatch({
      type: 'FETCH_TODOS_ERROR',
      payload: error.message
    });
  }
};
```

### Pattern 3: Conditional Dispatch

```typescript
export const fetchTodosIfNeeded = (): AppThunk => async (dispatch, getState) => {
  const state = getState();
  const todos = state.todos;

  // Hanya fetch jika belum ada data
  if (todos.length === 0) {
    dispatch(fetchTodos());
  }
};
```

### Pattern 4: With Arguments

```typescript
export const fetchTodoById = (id: number): AppThunk => async (dispatch) => {
  const response = await axios.get(`/api/todos/${id}`);
  dispatch({
    type: 'FETCH_TODO',
    payload: response.data
  });
};
```

---

## 8. Best Practices untuk Type Safety

### ✅ DO's (Lakukan)

**1. Import Dispatch dari Redux**
```typescript
import { Dispatch } from 'redux';
```

**2. Selalu berikan type annotation untuk dispatch**
```typescript
return async (dispatch: Dispatch) => {
  // ...
};
```

**3. Gunakan async/await untuk readability**
```typescript
return async (dispatch: Dispatch) => {
  const response = await axios.get(url);
  dispatch({ type: 'FETCH_TODOS', payload: response.data });
};
```

**4. Extract URL ke variable**
```typescript
const url = 'https://jsonplaceholder.typicode.com/todos';
const response = await axios.get(url);
```

### ❌ DON'Ts (Hindari)

**1. Jangan lupa type annotation untuk dispatch**
```typescript
// ❌ Error: implicitly has 'any' type
return async (dispatch) => { };

// ✅ Correct
import { Dispatch } from 'redux';
return async (dispatch: Dispatch) => { };
```

**2. Jangan biarkan response.data sebagai any**
```typescript
// ❌ response.data is any
const response = await axios.get(url);
dispatch({ type: 'FETCH_TODOS', payload: response.data });

// ✅ Will be (next video)
interface Todo { }
const response = await axios.get<Todo[]>(url);
dispatch({ type: 'FETCH_TODOS', payload: response.data });
```

**3. Jangan gunakan hardcoded strings untuk action types**
```typescript
// ❌ Rawan typo
dispatch({ type: 'FETCH_TODOS' });

// ✅ Will be (next video)
enum ActionTypes { FETCH_TODOS = 'FETCH_TODOS' }
dispatch({ type: ActionTypes.FETCH_TODOS });
```

---

## 9. Troubleshooting

### Error 1: Parameter 'dispatch' implicitly has 'any' type

**Problem:**
```typescript
TS7006: Parameter 'dispatch' implicitly has an 'any' type.
```

**Solution:**
```typescript
import { Dispatch } from 'redux';

return async (dispatch: Dispatch) => {
  // ...
};
```

### Error 2: Cannot find name 'Dispatch'

**Problem:**
```typescript
TS2304: Cannot find name 'Dispatch'.
```

**Solution:**
```typescript
import { Dispatch } from 'redux';
```

### Error 3: Property 'data' does not exist on type 'any'

**Problem:**
```typescript
const data = response.data; // No autocomplete
```

**Solution (next video):**
```typescript
interface Todo { }
const response = await axios.get<Todo[]>(url);
```

### Error 4: Argument of type is not assignable to parameter

**Problem:**
```typescript
dispatch({
  type: 'FETCH_TODOS',
  payload: data,
  extraProp: 'something'  // Error jika strict typing
});
```

**Solution (next video):**
```typescript
interface FetchTodosAction {
  type: 'FETCH_TODOS';
  payload: Todo[];
}

dispatch<FetchTodosAction>({
  type: 'FETCH_TODOS',
  payload: data
});
```

---

## 10. Summary Checklist

Setelah video ini, Anda harus punya:

- [ ] ✅ Folder `src/actions/` dibuat
- [ ] ✅ File `src/actions/index.ts` dibuat
- [ ] ✅ Action creator `fetchTodos` dibuat
- [ ] ✅ Mengembalikan thunk function (bukan object)
- [ ] ✅ `dispatch` parameter ter-typed dengan `Dispatch` dari Redux
- [ ] ✅ Axios request ke JSON Placeholder API
- [ ] ✅ Dispatch action object dengan response data
- [ ] ⚠️ Tapi masih ada 3 masalah type safety (akan di-fix next video):
  - [ ] `response.data` masih `any`
  - [ ] Action type masih hardcoded string
  - [ ] Dispatch belum generic typed

**Kode saat ini (`src/actions/index.ts`):**
```typescript
import axios from 'axios';
import { Dispatch } from 'redux';

export const fetchTodos = () => {
  return async (dispatch: Dispatch) => {
    const url = 'https://jsonplaceholder.typicode.com/todos';
    const response = await axios.get(url);

    dispatch({
      type: 'FETCH_TODOS',
      payload: response.data
    });
  };
};
```

**Next Steps:**
Di video berikutnya, kita akan:
1. Membuat `interface Todo` untuk response data
2. Membuat `enum ActionTypes` untuk action types
3. Membuat `interface FetchTodosAction` untuk action shape
4. Menggunakan generic types untuk Axios dan Dispatch
5. Full type safety! 🎯

---

## 11. Quick Reference

**Import Dispatch:**
```typescript
import { Dispatch } from 'redux';
```

**Thunk action signature:**
```typescript
export const actionName = () => {
  return async (dispatch: Dispatch) => {
    // Async operation
    const response = await axios.get(url);

    // Dispatch result
    dispatch({
      type: 'ACTION_TYPE',
      payload: response.data
    });
  };
};
```

**JSON Placeholder Todos API:**
```
URL: https://jsonplaceholder.typicode.com/todos
Method: GET
Response: Array of Todo objects
```

**Todo structure:**
```typescript
{
  userId: number;
  id: number;
  title: string;
  completed: boolean;
}
```
