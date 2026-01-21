# Membuat Reducer dengan TypeScript dan Action Interfaces

## 1. Inti Pembahasan (TL;DR)

Video ini membuat **reducer untuk todos** yang akan menangani action `FetchTodosAction` dan menyimpan array of todos ke state. Reducer diberi type annotation untuk **state** (`Todo[]`) dan **action** (`FetchTodosAction`). Interface `FetchTodosAction` di-import dari actions untuk menjadi single source of truth. Instruktor menunjukkan bahwa annotation `action: FetchTodosAction` "sedikit berbohong" karena Redux juga mengirim internal actions (seperti `@@INIT`) yang tidak sesuai interface ini, tapi bisa di-handle dengan switch statement. Masalah ini akan di-perbaiki di video berikutnya dengan union types.

---

## 2. Visualisasi Konsep (Type System)

### Reducer Function Signature dengan TypeScript

```
┌─────────────────────────────────────────────────────────────────┐
│         REDUCER FUNCTION SIGNATURE                              │
└─────────────────────────────────────────────────────────────────┘

JAVASCRIPT REDUCER (tanpa types):
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  const todosReducer = (state = [], action) => {                │
│    switch (action.type) {                                       │
│      case 'FETCH_TODOS':                                       │
│        return action.payload;                                   │
│      default:                                                  │
│        return state;                                            │
│    }                                                           │
│  };                                                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

TYPESCRIPT REDUCER (dengan types):
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  const todosReducer = (                                      │
│    state: Todo[] = [],         ← State type annotation         │
│    action: FetchTodosAction    ← Action type annotation        │
│  ): Todo[] => {                ← Return type annotation         │
│    switch (action.type) {                                       │
│      case ActionTypes.FETCH_TODOS:                            │
│        return action.payload;  // Todo[] ✅                    │
│      default:                                                  │
│        return state;                                            │
│    }                                                           │
│  };                                                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### State Type Annotation Pattern

```
┌─────────────────────────────────────────────────────────────────┐
│         STATE TYPE ANNOTATION                                   │
└─────────────────────────────────────────────────────────────────┘

PATTERN:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  const reducer = (                                             │
│    state: StateType = defaultValue,                             │
│    action: ActionType                                          │
│  ): StateType => {                                             │
│    // ...                                                      │
│  };                                                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

CONTOH UNTUK TODOS:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  const todosReducer = (                                      │
│    state: Todo[] = [],         ← Type: Todo[]                  │
│                            ↑                                    │
│                            Default value: empty array           │
│    action: FetchTodosAction,                                   │
│  ): Todo[] => {              ← Return type: Todo[]             │
│    // ...                                                      │
│  };                                                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

KENAPA DEFAULT VALUE?
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  Redux calls reducer PERTAMA KALI dengan:                      │
│  state = undefined                                              │
│                                                                 │
│  Makanya kita butuh default value:                              │
│  state: Todo[] = []  ← Jika state undefined, pakai []         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Action Type Reuse dari Action Creator

```
┌─────────────────────────────────────────────────────────────────┐
│      SINGLE INTERFACE, DIGUNAKAN DI 2 TEMPAT                   │
└─────────────────────────────────────────────────────────────────┘

ACTION CREATOR (src/actions/index.ts):
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  export interface FetchTodosAction {                           │
│    type: ActionTypes.FETCH_TODOS;                              │
│    payload: Todo[];                                             │
│  }                                                             │
│                                                                 │
│  export const fetchTodos = () => {                             │
│    return async (dispatch: Dispatch) => {                       │
│      const response = await axios.get<Todo[]>(url);             │
│                                                                 │
│      dispatch<FetchTodosAction>({  ← Gunakan interface         │
│        type: ActionTypes.FETCH_TODOS,                          │
│        payload: response.data                                   │
│      });                                                       │
│    };                                                          │
│  };                                                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
                           ↓
                      Interface exported
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│      REDUCER (src/reducers/todosReducer.ts)                    │
└─────────────────────────────────────────────────────────────────┘

│                                                                 │
│  import { FetchTodosAction } from '../actions';                │
│                         ↑                                        │
│                  Import interface yang SAMA!                   │
│                                                                 │
│  const todosReducer = (                                      │
│    state: Todo[] = [],                                          │
│    action: FetchTodosAction  ← Pakai interface yang SAMA!      │
│  ) => {                                                         │
│    switch (action.type) {                                      │
│      case ActionTypes.FETCH_TODOS:                            │
│        return action.payload;  // Todo[] ✅                    │
│      default:                                                  │
│        return state;                                            │
│    }                                                           │
│  };                                                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

SINGLE SOURCE OF TRUTH! 🔗
Action creator dan reducer pakai interface yang SAMA
```

### "Type Lying" Issue dengan Redux Internal Actions

```
┌─────────────────────────────────────────────────────────────────┐
│      MASALAH: ANNOTATION "BERBOHONG"                            │
└─────────────────────────────────────────────────────────────────┘

APA YANG KITA KATAKAN KE TYPESCRIPT:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  const todosReducer = (                                      │
│    state: Todo[] = [],                                          │
│    action: FetchTodosAction  ← Action SELALU FetchTodosAction? │
│  ) => { ... };                                                  │
│                                                                 │
│  Kita bilang: "Action argument SELALU FetchTodosAction"        │
└─────────────────────────────────────────────────────────────────┘

APA YANG SEBENARNYA TERJADI (REALITY):
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  Redux mengirim MULTIPLE action types:                         │
│                                                                 │
│  1. @@INIT                    ← Internal Redux action          │
│  2. @@redux/INIT...           ← Internal Redux action          │
│  3. FETCH_TODOS (our action) ← Action kita                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

THE PROBLEM:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  TypeScript thinks:                                             │
│  action: FetchTodosAction  → HARUS punya type & payload        │
│                                                                 │
│  Tapi Redux juga mengirim:                                      │
│  { type: '@@INIT' }  ← Tidak punya payload!                    │
│                                                                 │
│  Ini contradiction!                                             │
│  Kita bilang action SELALU FetchTodosAction                    │
│  Tapi kenyataannya TIDAK!                                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

KENAPA TIDAK ERROR?
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  1. Switch statement handle non-matching actions:              │
│     default: return state;  ← @@INIT masuk sini                │
│                                                                 │
│  2. TypeScript tidak check runtime:                            │
│     TypeScript hanya check types, bukan runtime values         │
│                                                                 │
│  Tapi ini "lying" karena annotation tidak 100% akurat!         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

SOLUTION (next video):
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  Gunakan UNION TYPES:                                           │
│  action: FetchTodosAction | OtherAction | AnotherAction        │
│                                                                 │
│  Sekarang TypeScript tahu:                                      │
│  "Action bisa salah satu dari beberapa types"                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Redux Initialization Actions

```
┌─────────────────────────────────────────────────────────────────┐
│      APA ITU REDUX INIT ACTIONS?                                │
└─────────────────────────────────────────────────────────────────┘

KETIKA REDUX STORE DIBUAT:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  const store = createStore(reducers);                          │
│         ↑                                                        │
│         Saat create, Redux dispatch init actions!               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

INIT ACTIONS YANG DI-DISPATCH:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  1. { type: '@@INIT' }                                         │
│     → Action pertama yang di-dispatch                          │
│     → Setiap reducer mendapat ini                               │
│     → Return initial state (default value)                      │
│                                                                 │
│  2. { type: '@@redux/INIT' }                                   │
│     → Additional init action                                   │
│     → Juga untuk setup initial state                            │
│                                                                 │
│  3. { type: 'UNKNOWN' } (sometimes)                            │
│     → Test action untuk memastikan reducer tidak error         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

KENAPA REDUX LAKUKAN INI?
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  1. GET INITIAL STATE:                                          │
│     Redux butuh tahu initial state setiap reducer               │
│     Caranya: dispatch dummy action, reducer return default      │
│                                                                 │
│  2. TEST REDUCERS:                                              │
│     Pastikan reducer tidak throw error pada unknown actions     │
│                                                                 │
│  3. SETUP STORE:                                                 │
│     Inisialisasi state tree                                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

CONTOH FLOW:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  1. Store created                                                │
│     ↓                                                           │
│  2. Redux dispatch: { type: '@@INIT' }                          │
│     ↓                                                           │
│  3. todosReducer menerima:                                      │
│     todosReducer(undefined, { type: '@@INIT' })                 │
│     ↓                                                           │
│  4. Reducer return default state:                               │
│     state = [] (default value)                                  │
│     ↓                                                           │
│  5. Store initial state = { todos: [] }                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 3.1 Membuat File Reducer

**Langkah 1: Buat file `todosReducer.ts`**

**Di folder: `src/reducers/`**
```bash
touch src/reducers/todosReducer.ts
```

**Project structure:**
```
src/
├── actions/
│   ├── index.ts
│   └── types.ts
├── reducers/
│   ├── index.ts         ← Root reducer (combineReducers)
│   └── todosReducer.ts  ← BARU! Todos reducer
├── components/
│   └── App.tsx
└── index.tsx
```

### 3.2 Import Todo Interface dan FetchTodosAction

**Langkah 2: Import interfaces dari actions**

**Di file: `src/reducers/todosReducer.ts`**
```typescript
import { Todo, FetchTodosAction } from '../actions';

// Atau dengan relative path:
import { Todo, FetchTodosAction } from '../actions/index';
```

**Masalah yang mungkin muncul:**
```typescript
// Error: Cannot find module '../actions'

// Solusi: Pastikan export di actions/index.ts
export interface Todo { }
export interface FetchTodosAction { }

// Pastikan export statement ada!
```

**Penjelasan imports:**
- `Todo` interface - Untuk type state (`Todo[]`)
- `FetchTodosAction` interface - Untuk type action parameter

### 3.3 Mendefinisikan Reducer Function Signature

**Langkah 3: Tulis reducer function dengan types**

```typescript
import { Todo, FetchTodosAction } from '../actions';

const todosReducer = (
  state: Todo[] = [],         // State annotation + default value
  action: FetchTodosAction    // Action annotation
): Todo[] => {                // Return type annotation
  // ...
};
```

**Breakdown signature:**

**1. State parameter:**
```typescript
state: Todo[] = []
```
- `state: Todo[]` - Type annotation
- `= []` - Default value
- Artinya: "state adalah array of Todo, jika undefined, gunakan empty array"

**2. Action parameter:**
```typescript
action: FetchTodosAction
```
- `action: FetchTodosAction` - Type annotation
- Artinya: "action adalah object sesuai interface FetchTodosAction"
- Catatan: Ini "sedikit berbohong" (akan dijelaskan nanti)

**3. Return type:**
```typescript
): Todo[] => {
```
- `: Todo[]` - Return type annotation
- Artinya: "function ini mengembalikan array of Todo"

### 3.4 Switch Statement untuk Handle Action

**Langkah 4: Implement switch statement**

```typescript
import { Todo, FetchTodosAction } from '../actions';
import { ActionTypes } from '../actions/types';

const todosReducer = (
  state: Todo[] = [],
  action: FetchTodosAction
): Todo[] => {
  switch (action.type) {
    case ActionTypes.FETCH_TODOS:
      return action.payload;  // Todo[]

    default:
      return state;
  }
};
```

**Penjelasan switch:**

**1. Import ActionTypes enum:**
```typescript
import { ActionTypes } from '../actions/types';
```

**2. Switch pada action.type:**
```typescript
switch (action.type) {
```
- Mengecek nilai `action.type`
- Karena `action: FetchTodosAction`, `action.type` adalah `ActionTypes.FETCH_TODOS`

**3. Case untuk FETCH_TODOS:**
```typescript
case ActionTypes.FETCH_TODOS:
  return action.payload;
```
- Ketika type == FETCH_TODOS
- Return `action.payload` yang adalah `Todo[]`

**4. Default case:**
```typescript
default:
  return state;
```
- Ketika type tidak match
- Return state yang ada (tidak berubah)
- Ini menangani Redux init actions!

### 3.5 Export Reducer

**Langkah 5: Export reducer**

```typescript
import { Todo, FetchTodosAction } from '../actions';
import { ActionTypes } from '../actions/types';

export const todosReducer = (  // ← Export!
  state: Todo[] = [],
  action: FetchTodosAction
): Todo[] => {
  switch (action.type) {
    case ActionTypes.FETCH_TODOS:
      return action.payload;

    default:
      return state;
  }
};
```

**Kenapa export?**
- Agar bisa di-import di `reducers/index.ts`
- Untuk digunakan di `combineReducers`

### 3.6 Memahami "Type Lying" Issue

**Masalah dengan annotation saat ini:**

```typescript
const todosReducer = (
  state: Todo[] = [],
  action: FetchTodosAction  ← "Lying!"
): Todo[] => {
  // ...
};
```

**Apa yang kita katakan:**
- "Action SELALU FetchTodosAction"
- Artinya action SELALU punya `type` dan `payload`

**Apa yang sebenarnya terjadi:**
```typescript
// Redux juga mengirim actions seperti:
{ type: '@@INIT' }                    // ← Tidak punya payload!
{ type: '@@redux/INIT' }              // ← Tidak punya payload!
{ type: 'UNKNOWN' }                   // ← Unknown structure!

// Tapi kita bilang action SELALU FetchTodosAction:
interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];  // ← @@INIT tidak punya ini!
}
```

**Kenapa tidak error?**

**1. TypeScript check types, bukan runtime:**
```typescript
// TypeScript hanya check:
// - Apakah action punya property type?
// - Apakah action punya property payload?

// Tapi TIDAK check:
// - Apakah runtime value sesuai?
// - Apakah Redux mengirim action lain?

// Jadi tidak terlihat error di TypeScript!
```

**2. Switch statement handle non-matching:**
```typescript
switch (action.type) {
  case ActionTypes.FETCH_TODOS:  // Hanya match FETCH_TODOS
    return action.payload;

  default:                       // @@INIT masuk sini!
    return state;
}
```

**3. Default value protects undefined:**
```typescript
state: Todo[] = []
//            ^^^^
//            Jika state undefined, pakai []

// @@INIT case:
todosReducer(undefined, { type: '@@INIT' })
//                   ^^^^^^^^^
//                   state = undefined
//                   → Gunakan default = []
//                   → Return []
```

**Kenapa masalah ini perlu diperbaiki?**

**Current approach:**
```typescript
action: FetchTodosAction

// Kita bilang: Action SELALU FetchTodosAction
// Tapi reality: Tidak SELALU!

// Ini bisa menyebabkan:
// 1. Confusing code
// 2. Potential bugs jika kita access action.payload di default case
// 3. Tidak akurat
```

**Solution (next video - Union Types):**
```typescript
action: FetchTodosAction | OtherAction | AnotherAction

// Sekarang TypeScript tahu:
// "Action bisa salah satu dari beberapa types"

// Lebih akurat! ✅
```

### 3.7 Export Todo Interface di Actions

**Penting: Pastikan interface di-export!**

**Di file: `src/actions/index.ts`**
```typescript
import axios from 'axios';
import { Dispatch } from 'redux';
import { ActionTypes } from './types';

// HARUS export interface!
export interface Todo {  // ← Export!
  id: number;
  title: string;
  completed: boolean;
}

export interface FetchTodosAction {  // ← Export!
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];
}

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
```

**Kalau lupa export:**
```typescript
// ❌ Error di reducer:
import { Todo, FetchTodosAction } from '../actions';
//       ^^^^ ^^^^^^^^^^^^^^^^
//       Cannot find name 'Todo' / 'FetchTodosAction'

// ✅ Solution: Export di actions/index.ts
export interface Todo { }
export interface FetchTodosAction { }
```

---

## 4. Bedah Kode & Implementasi

### 4.1 Complete File: src/reducers/todosReducer.ts

```typescript
import { Todo, FetchTodosAction } from '../actions';
import { ActionTypes } from '../actions/types';

export const todosReducer = (
  state: Todo[] = [],
  action: FetchTodosAction
): Todo[] => {
  switch (action.type) {
    case ActionTypes.FETCH_TODOS:
      return action.payload;

    default:
      return state;
  }
};
```

**Penjelasan lengkap:**

**1. Imports:**
```typescript
import { Todo, FetchTodosAction } from '../actions';
import { ActionTypes } from '../actions/types';
```
- Import `Todo` untuk state type
- Import `FetchTodosAction` untuk action type
- Import `ActionTypes` untuk switch statement

**2. Reducer function:**
```typescript
export const todosReducer = (
  state: Todo[] = [],         // State array of Todo, default empty
  action: FetchTodosAction    // Action sesuai interface
): Todo[] => {                // Return array of Todo
  // ...
};
```

**3. Switch statement:**
```typescript
switch (action.type) {
  case ActionTypes.FETCH_TODOS:
    return action.payload;  // Return Todo[] dari action

  default:
    return state;  // Return state yang ada (untuk init actions)
}
```

### 4.2 Type Inference di Reducer

**State type inference:**
```typescript
state: Todo[] = []
```
- TypeScript tahu state adalah `Todo[]`
- Ketika return state, TypeScript tahu return type `Todo[]`

**Action type checking:**
```typescript
action: FetchTodosAction
```
- TypeScript tahu action punya `type` dan `payload`
- `action.type` adalah `ActionTypes.FETCH_TODOS`
- `action.payload` adalah `Todo[]`

**Payload type safety:**
```typescript
case ActionTypes.FETCH_TODOS:
  return action.payload;  // Todo[] ✅

  // TypeScript tahu ini Todo[]
  // Jika coba:
  return action.payload.toUpperCase();  // ❌ Error!
  // Property 'toUpperCase' does not exist on type 'Todo[]'
```

### 4.3 Redux Init Flow

**Step-by-step saat Redux store dibuat:**

**1. Create store:**
```typescript
// src/index.tsx
const store = createStore(reducers);
```

**2. Redux dispatch init action:**
```typescript
// Internal Redux behavior:
store.dispatch({ type: '@@INIT' });
```

**3. Setiap reducer menerima init action:**
```typescript
// todosReducer dipanggil:
todosReducer(
  undefined,              // state = undefined (initial)
  { type: '@@INIT' }     // init action
)
```

**4. Reducer return initial state:**
```typescript
const todosReducer = (
  state: Todo[] = [],     // state = [] (default)
  action: FetchTodosAction
): Todo[] => {
  switch (action.type) {
    case ActionTypes.FETCH_TODOS:  // '@@INIT' tidak match
      return action.payload;

    default:                   // '@@INIT' masuk sini!
      return state;            // return []
  }
};
```

**5. Store gets initial state:**
```typescript
store.getState();
// { todos: [] }
```

### 4.4 Fetch Todos Flow

**Setelah action creator dipanggil:**

**1. Component dispatches action:**
```typescript
dispatch(fetchTodos());
```

**2. Thunk executes:**
```typescript
fetchTodos() returns (dispatch) => {
  // Make request
  const response = await axios.get<Todo[]>(url);

  // Dispatch action
  dispatch<FetchTodosAction>({
    type: ActionTypes.FETCH_TODOS,
    payload: response.data  // Todo[]
  });
};
```

**3. Reducer receives action:**
```typescript
todosReducer(
  [],  // current state
  {
    type: ActionTypes.FETCH_TODOS,
    payload: [ /* Todo array */ ]
  }
)
```

**4. Reducer processes:**
```typescript
switch (action.type) {
  case ActionTypes.FETCH_TODOS:  // Match!
    return action.payload;  // Return Todo[]
}
```

**5. New state:**
```typescript
store.getState();
// { todos: [ /* Todo array */ ] }
```

---

## 5. Referensi dari Context7: Redux Reducer Patterns

### 5.1 Standalone Reducer dengan TypeScript

```typescript
import { UnknownAction } from 'redux'

interface CounterState {
  value: number
}

const initialState: CounterState = {
  value: 0
}

export default function counterReducer(
  state = initialState,
  action: UnknownAction  // Generic action type
) {
  switch (action.type) {
    // logic here
    default:
      return state
  }
}
```

**Perbandingan:**
- **Manual approach** (yang kita pakai): `action: FetchTodosAction`
- **Generic approach**: `action: UnknownAction`
- Kita pakai manual untuk type safety yang lebih spesifik

### 5.2 Legacy Reducer dengan Union Actions

```typescript
interface Todo {
  id: string
  text: string
  completed: boolean
}

export type TodosState = Todo[]

const initialState: TodosState = []

export default function todosReducer(
  state = initialState,
  action: TodoActions  // Union type dari multiple actions
) {
  switch (action.type) {
    case ADD_TODO:
      return [...state, action.todo]
    case TOGGLE_TODO:
      return state.map(todo =>
        todo.id === action.id
          ? { ...todo, completed: !todo.completed }
          : todo
      )
    default:
      return state
  }
}
```

**Catatan:**
- `TodoActions` adalah union type dari semua action types
- Ini lebih akurat dari `FetchTodosAction` saja
- Akan dijelaskan di video berikutnya

### 5.3 Redux Toolkit Slice Pattern

```typescript
import { createSlice, PayloadAction } from '@reduxjs/toolkit'

interface CounterState {
  value: number
}

const initialState: CounterState = {
  value: 0
}

export const counterSlice = createSlice({
  name: 'counter',
  initialState,
  reducers: {
    increment: state => {
      state.value += 1
    },
    incrementByAmount: (
      state,
      action: PayloadAction<number>
    ) => {
      state.value += action.payload
    }
  }
})

export default counterSlice.reducer
```

**Perbandingan:**
- **Redux Toolkit**: Otomatis generates actions dan types
- **Manual approach**: Lebih explicit, lebih banyak kontrol

---

## 6. Best Practices

### ✅ DO's (Lakukan)

**1. Type state parameter:**
```typescript
state: Todo[] = []
```

**2. Provide default value:**
```typescript
state: Todo[] = []  // ← Default value
```

**3. Type action parameter:**
```typescript
action: FetchTodosAction
```

**4. Return type annotation:**
```typescript
): Todo[] => {
```

**5. Export interfaces untuk reuse:**
```typescript
export interface Todo { }
export interface FetchTodosAction { }
```

**6. Import interfaces di reducer:**
```typescript
import { Todo, FetchTodosAction } from '../actions';
```

**7. Use switch statement:**
```typescript
switch (action.type) {
  case ActionTypes.FETCH_TODOS:
    return action.payload;
  default:
    return state;
}
```

### ❌ DON'Ts (Hindari)

**1. Jangan lupa default value:**
```typescript
// ❌ Wrong:
state: Todo[]

// ✅ Correct:
state: Todo[] = []
```

**2. Jangan lupa export interfaces:**
```typescript
// ❌ Wrong:
interface Todo { }

// ✅ Correct:
export interface Todo { }
```

**3. Jangan lupa import:**
```typescript
// ❌ Wrong:
const todosReducer = (state, action) => { }

// ✅ Correct:
import { Todo, FetchTodosAction } from '../actions';
const todosReducer = (
  state: Todo[] = [],
  action: FetchTodosAction
) => { }
```

**4. Jangan lupa return di default case:**
```typescript
// ❌ Wrong:
default:
  // Missing return!

// ✅ Correct:
default:
  return state;
```

---

## 7. Comparison: JavaScript vs TypeScript Reducer

### JavaScript Reducer

```javascript
// Tanpa type safety
const todosReducer = (state = [], action) => {
  switch (action.type) {
    case 'FETCH_TODOS':
      return action.payload;
    default:
      return state;
  }
};

// Tidak tahu:
// - Apa tipe state?
// - Apa tipe action?
// - Apa structure action.payload?
// - Apa return type?
```

### TypeScript Reducer

```typescript
// Dengan type safety
const todosReducer = (
  state: Todo[] = [],
  action: FetchTodosAction
): Todo[] => {
  switch (action.type) {
    case ActionTypes.FETCH_TODOS:
      return action.payload;  // Todo[]
    default:
      return state;
  }
};

// TypeScript tahu:
// ✅ State adalah Todo[]
// ✅ Action punya type dan payload
// ✅ Payload adalah Todo[]
// ✅ Return type adalah Todo[]
```

---

## 8. Troubleshooting

### Error 1: Cannot find module

**Problem:**
```typescript
import { Todo, FetchTodosAction } from '../actions';
// TS2307: Cannot find module '../actions'
```

**Solution:**
```typescript
// Pastikan export di actions/index.ts:
export interface Todo { }
export interface FetchTodosAction { }
```

### Error 2: Property does not exist

**Problem:**
```typescript
return action.payload;
// Error: Property 'payload' does not exist on type 'FetchTodosAction'
```

**Solution:**
```typescript
// Pastikan interface benar:
interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];  // ← Pastikan ada
}
```

### Error 3: Type is not assignable

**Problem:**
```typescript
return action.payload;
// Error: Type 'Todo[]' is not assignable to type 'number[]'
```

**Solution:**
```typescript
// Pastikan state type sesuai:
state: Todo[] = []  // ← Bukan number[] atau lainnya
```

### Error 4: Initial state undefined

**Problem:**
```typescript
state: Todo[]
// Error: Parameter 'state' implicitly has 'any' type
```

**Solution:**
```typescript
state: Todo[] = []  // ← Tambahkan default value
```

---

## 9. Summary Checklist

Setelah video ini, Anda harus punya:

- [ ] ✅ File `src/reducers/todosReducer.ts` dibuat
- [ ] ✅ Interface `Todo` dan `FetchTodosAction` di-export dari actions
- [ ] ✅ Interfaces di-import ke reducer
- [ ] ✅ Reducer function dengan proper types:
  - [ ] `state: Todo[] = []` (state type + default)
  - [ ] `action: FetchTodosAction` (action type)
  - [ ] `: Todo[] =>` (return type)
- [ ] ✅ Switch statement dengan `ActionTypes.FETCH_TODOS` case
- [ ] ✅ Default case yang return state
- [ ] ✅ Reducer di-export
- [ ] ⚠️ Paham "type lying" issue (akan di-fix next video)

**Kode saat ini (`src/reducers/todosReducer.ts`):**
```typescript
import { Todo, FetchTodosAction } from '../actions';
import { ActionTypes } from '../actions/types';

export const todosReducer = (
  state: Todo[] = [],
  action: FetchTodosAction
): Todo[] => {
  switch (action.type) {
    case ActionTypes.FETCH_TODOS:
      return action.payload;

    default:
      return state;
  }
};
```

**Progress:**
- [x] Action creator dengan full type safety ✅
- [x] Reducer dengan type annotations ✅
- [ ] Combine reducers di root reducer (next video)
- [ ] Connect reducer ke component (next videos)
- [ ] Fix "type lying" dengan union types (future video)

**Next Steps:**
Di video berikutnya, kita akan:
1. Menambahkan `todosReducer` ke `combineReducers`
2. Menghubungkan reducer ke App component
3. Menampilkan data todos di UI! 🎯

---

## 10. Quick Reference

**Reducer signature:**
```typescript
const reducer = (
  state: StateType = defaultValue,
  action: ActionType
): StateType => {
  // ...
};
```

**Todos reducer:**
```typescript
const todosReducer = (
  state: Todo[] = [],
  action: FetchTodosAction
): Todo[] => {
  switch (action.type) {
    case ActionTypes.FETCH_TODOS:
      return action.payload;
    default:
      return state;
  }
};
```

**Import pattern:**
```typescript
// Di reducer:
import { Todo, FetchTodosAction } from '../actions';
import { ActionTypes } from '../actions/types';

// Di actions (harus export):
export interface Todo { }
export interface FetchTodosAction { }
```

**Redux init actions:**
```typescript
// Actions yang Redux dispatch saat startup:
{ type: '@@INIT' }
{ type: '@@redux/INIT' }

// Ditangani oleh default case:
default:
  return state;
```
