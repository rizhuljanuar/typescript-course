# Dispatch Generic dan Action Interfaces untuk Type Safety

## 1. Inti Pembahasan (TL;DR)

Video ini menyelesaikan **masalah ke-3 type safety**: Memberikan **generic type** untuk fungsi `dispatch` agar TypeScript memvalidasi exact shape dari action object. Dibuat **interface `FetchTodosAction`** yang mendefinisikan struktur action dengan `type` dan `payload`, lalu digunakan sebagai generic parameter: `dispatch<FetchTodosAction>()`. Ini membuat TypeScript mengecek bahwa action object yang di-dispatch memiliki properties yang benar dengan tipe yang tepat. Instruktor menekankan bahwa ini **opsional** tapi **sangat direkomendasikan** karena akan digunakan juga di reducers nanti.

---

## 2. Visualisasi Konsep (Type System)

### Dispatch Generic Type Explained

```
┌─────────────────────────────────────────────────────────────────┐
│         DISPATCH SEBAGAI GENERIC FUNCTION                       │
└─────────────────────────────────────────────────────────────────┘

DEFAULT DISPATCH (tanpa generic):
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  dispatch(action)                                               │
│                                                                 │
│  TypeScript assumes:                                            │
│  dispatch<AnyAction>(action)                                    │
│  → Menerima action apapun                                       │
│  → Tidak ada validasi structure                                 │
│  → Tidak ada type checking untuk payload                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

DENGAN GENERIC (type-safe dispatch):
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  dispatch<FetchTodosAction>(action)                             │
│          ^^^^^^^^^^^^^^^^^^                                     │
│          Generic type parameter                                 │
│                                                                 │
│  TypeScript validates:                                          │
│  → Action harus sesuai interface FetchTodosAction               │
│  → type harus ActionTypes.FETCH_TODOS                          │
│  → payload harus Todo[]                                         │
│  → Error jika structure salah! ✅                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Action Interface untuk Type Safety

```
┌─────────────────────────────────────────────────────────────────┐
│         ACTION OBJECT STRUCTURE                                 │
└─────────────────────────────────────────────────────────────────┘

REDUX ACTION OBJECT:
┌─────────────────────────────────────────────────────────────────┐
│  {                                                             │
│    type: ActionTypes.FETCH_TODOS,  // Identifier (number 0)    │
│    payload: Todo[]                 // Data yang dibawa          │
│  }                                                             │
└─────────────────────────────────────────────────────────────────┘


INTERFACE UNTUK VALIDASI:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  interface FetchTodosAction {                                  │
│    type: ActionTypes.FETCH_TODOS;  // Harus nilai ini!         │
│    payload: Todo[];                 // Harus array of Todo!     │
│  }                                                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


VALIDASI DENGAN GENERIC:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  dispatch<FetchTodosAction>({                                   │
│    type: ActionTypes.FETCH_TODOS,  // ✅ Sesuai interface       │
│    payload: response.data          // ✅ Sesuai interface       │
│  });                                                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Error Detection dengan Generic Dispatch

```
┌─────────────────────────────────────────────────────────────────┐
│         TYPE CATCHES ERRORS!                                    │
└─────────────────────────────────────────────────────────────────┘

ERROR 1: Wrong payload type
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  dispatch<FetchTodosAction>({                                   │
│    type: ActionTypes.FETCH_TODOS,                              │
│    payload: "random string"  // ❌ Error!                      │
│  });                                                           │
│                                                                 │
│  TypeScript:                                                    │
│  "Type 'string' is not assignable to type 'Todo[]'"            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

ERROR 2: Wrong action type
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  enum ActionTypes {                                            │
│    FETCH_TODOS,        // = 0                                  │
│    PROMOTE_TODOS       // = 1                                  │
│  }                                                             │
│                                                                 │
│  dispatch<FetchTodosAction>({                                   │
│    type: ActionTypes.PROMOTE_TODOS,  // ❌ Error!             │
│    payload: response.data                                       
│  });                                                           │
│                                                                 │
│  TypeScript:                                                    │
│  "Type 'ActionTypes.PROMOTE_TODOS' is not assignable           │
│   to type 'ActionTypes.FETCH_TODOS'"                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

ERROR 3: Missing property
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  dispatch<FetchTodosAction>({                                   │
│    type: ActionTypes.FETCH_TODOS  // ❌ Error!                 │
│    // payload missing!                                         
│  });                                                           │
│                                                                 │
│  TypeScript:                                                    │
│  "Property 'payload' is missing"                                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Kenapa Ini Opsi tapi Direkomendasikan?

```
┌─────────────────────────────────────────────────────────────────┐
│         OPSIONAL TAPI DIREKOMENDASIKAN                          │
└─────────────────────────────────────────────────────────────────┘

KENAPA OPSIONAL?
┌─────────────────────────────────────────────────────────────────┐
│  • Kode tetap jalan tanpa ini                                   │
│  • Redux runtime tidak butuh ini                                │
│  • Untuk action creator sederhana mungkin overkill             │
└─────────────────────────────────────────────────────────────────┘

KENAPA DIREKOMENDASIKAN?
┌─────────────────────────────────────────────────────────────────┐
│  1. CATCH BUGS DI COMPILE-TIME                                  │
│     → Typo pada action type                                     │
│     → Wrong payload type                                        │
│     → Missing properties                                        │
│                                                                 │
│  2. DOCUMENTATION                                               │
│     → Interface menjelaskan action structure                   │
│     → Self-documenting code                                     │
│                                                                 │
│  3. REFACTORING HELP                                            │
│     → Safe renames                                              │
│     → Find usages easily                                        │
│                                                                 │
│  4. DIGUNAKAN DI REDUCERS (nanti!)                             │
│     → Sama-sama pakai FetchTodosAction interface               │
│     → Single source of truth untuk action shape                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Koneksi Action Creator ↔ Reducer

```
┌─────────────────────────────────────────────────────────────────┐
│      ACTION CREATOR & REDUCER COORDINATION                      │
└─────────────────────────────────────────────────────────────────┘

ACTION CREATOR:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  interface FetchTodosAction {                                  │
│    type: ActionTypes.FETCH_TODOS;                              │
│    payload: Todo[];                                             │
│  }                                                             │
│                                                                 │
│  dispatch<FetchTodosAction>({                                   │
│    type: ActionTypes.FETCH_TODOS,                              │
│    payload: response.data  // Todo[]                            │
│  });                                                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
                           ↓
                      REDUX STORE
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│      REDUCER (nanti akan dibuat):                              │
└─────────────────────────────────────────────────────────────────┘

│                                                                 │
│  interface FetchTodosAction {  // SAMA interface! ✅           │
│    type: ActionTypes.FETCH_TODOS;                              │
│    payload: Todo[];                                             │
│  }                                                             │
│                                                                 │
│  const todosReducer = (                                     │
│    state: Todo[] = [],                                          │
│    action: FetchTodosAction  // Pakai interface!               │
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

SINGLE INTERFACE, DIGUNAKAN DI 2 TEMPAT! 🔗
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 3.1 Review: Masalah ke-3 Type Safety

**Masalah sebelumnya (belum diperbaiki):**
```typescript
dispatch({
  type: ActionTypes.FETCH_TODOS,
  payload: response.data
});

// TypeScript tidak tahu:
// 1. Apakah payload property harus ada?
// 2. Apakah tipe payload harus Todo[]?
// 3. Apakah action type harus FETCH_TODOS?
// 4. Apakah ada properties lain yang required?

// Bisa salah tanpa error:
dispatch({
  type: ActionTypes.FETCH_TODOS,
  payload: "wrong type",  // ❌ No error!
  randomProp: "value"     // ❌ No error!
});
```

**Yang diinginkan:**
```typescript
// TypeScript harus:
// 1. Validasi structure action object
// 2. Cek tipe setiap property
// 3. Beri error jika salah
```

### 3.2 Membuat Interface untuk Action Object

**Langkah 1: Buat interface `FetchTodosAction`**

**Di file: `src/actions/index.ts`**
```typescript
import axios from 'axios';
import { Dispatch } from 'redux';
import { ActionTypes } from './types';

interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

// Interface untuk action object
interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;  // Harus FETCH_TODOS
  payload: Todo[];                 // Harus array of Todo
}
```

**Penjelasan interface:**

**1. `type` property:**
```typescript
type: ActionTypes.FETCH_TODOS;
```
- Menentukan bahwa `type` harus bernilai `ActionTypes.FETCH_TODOS` (= 0)
- Bukan nilai lain!

**2. `payload` property:**
```typescript
payload: Todo[];
```
- Menentukan bahwa `payload` harus `Todo[]`
- Bukan tipe lain!

**3. Kenapa perlu interface?**
```typescript
// Tanpa interface:
dispatch({
  type: ActionTypes.FETCH_TODOS,
  payload: response.data
  // TypeScript tidak tahu apakah ini valid
});

// Dengan interface:
dispatch<FetchTodosAction>({
  type: ActionTypes.FETCH_TODOS,
  payload: response.data
  // TypeScript validasi melawan interface!
});
```

### 3.3 Menggunakan Generic Type untuk Dispatch

**Langkah 2: Tambahkan generic ke dispatch**

**Sebelum (tanpa generic):**
```typescript
export const fetchTodos = () => {
  return async (dispatch: Dispatch) => {
    const response = await axios.get<Todo[]>(url);

    dispatch({
      type: ActionTypes.FETCH_TODOS,
      payload: response.data
    });
  };
};
```

**Sesudah (dengan generic):**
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
```

**Perubahan:**
```typescript
// Before:
dispatch({ ... })

// After:
dispatch<FetchTodosAction>({ ... })
//       ^^^^^^^^^^^^^^^^^^
//       Generic type parameter
```

**Apa yang dilakukan generic ini?**

**1. TypeScript memvalidasi argument:**
```typescript
dispatch<FetchTodosAction>(action)
//                           ^^^^^^
//                           Argument ini dicek:

// Apakah action sesuai interface FetchTodosAction?
// - type: ActionTypes.FETCH_TODOS? ✅
// - payload: Todo[]? ✅
// - properties lengkap? ✅
```

**2. Memberikan error jika tidak sesuai:**
```typescript
// Error jika payload salah:
dispatch<FetchTodosAction>({
  type: ActionTypes.FETCH_TODOS,
  payload: "string"  // ❌ Error!
});
// Error: Type 'string' is not assignable to type 'Todo[]'

// Error jika type salah:
dispatch<FetchTodosAction>({
  type: ActionTypes.OTHER_ACTION,  // ❌ Error!
  payload: response.data
});
// Error: Type 'ActionTypes.OTHER_ACTION' is not assignable
//        to type 'ActionTypes.FETCH_TODOS'
```

### 3.4 Error Detection Examples

**Contoh 1: Typo pada action type**

**Kode dengan error:**
```typescript
// Enum dengan typo (sengaja dibuat error)
enum ActionTypes {
  FETCH_TODOS,  // = 0
  FETHC_TODOS   // = 1 (typo!)
}

// Action creator menggunakan interface:
interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;  // Expecting 0
  payload: Todo[];
}

dispatch<FetchTodosAction>({
  type: ActionTypes.FETHC_TODOS,  // = 1 (typo!)
  payload: response.data
});

// ❌ TypeScript Error:
// "Type 'ActionTypes.FETHC_TODOS' is not assignable to
//  type 'ActionTypes.FETCH_TODOS'"
```

**Hasil:**
- TypeScript menangkap typo!
- Error terlihat di compile-time
- Tidak akan terjadi di production

**Contoh 2: Wrong payload type**

**Kode dengan error:**
```typescript
dispatch<FetchTodosAction>({
  type: ActionTypes.FETCH_TODOS,
  payload: "random string"  // String, bukan Todo[]
});

// ❌ TypeScript Error:
// "Type 'string' is not assignable to type 'Todo[]'"
```

**Hasil:**
- TypeScript menolak tipe yang salah
- Mencegah bugs sebelum terjadi
- Clear error message

**Contoh 3: Missing property**

**Kode dengan error:**
```typescript
dispatch<FetchTodosAction>({
  type: ActionTypes.FETCH_TODOS
  // payload missing!
});

// ❌ TypeScript Error:
// "Property 'payload' is missing in type..."
```

**Hasil:**
- TypeScript memastikan semua properties ada
- Tidak bisa lupa required properties

### 3.5 Kenapa Ini Opsi tapi Penting?

**Opsi = Tidak Wajib:**
```typescript
// TANPA generic (masih jalan):
dispatch({
  type: ActionTypes.FETCH_TODOS,
  payload: response.data
});

// DENGAN generic (lebih safe):
dispatch<FetchTodosAction>({
  type: ActionTypes.FETCH_TODOS,
  payload: response.data
});
```

**Kapan wajib dipakai?**
- ✅ Instruktor bilang: "please add in the code we're about to add in"
- ✅ Akan digunakan di reducers (nanti)
- ✅ Best practice untuk production apps

**Kapan bisa skip?**
- Action creator sangat sederhana
- Prototype/quick test
- Belajar konsep dasar

**Kenapa instruktur merekomendasikan?**

**1. Lebih banyak type safety:**
```typescript
// Tanpa generic:
dispatch(action);  // Apapun boleh

// Dengan generic:
dispatch<SpecificAction>(action);  // Harus sesuai interface
```

**2. Lebih mudah refactor:**
```typescript
// Kalau mau ubah interface:
interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];
  metadata: RequestMeta;  // Property baru
}

// TypeScript akan kasih error di semua tempat
// yang dispatch<FetchTodosAction>()
// Jadi tidak akan lupa update!
```

**3. Better documentation:**
```typescript
// Dengan interface, jelas action ini seperti apa:
interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];
}

// Self-documenting code!
```

### 3.6 Reuse Interface di Reducers (Preview)

**Konsep penting: Interface akan digunakan lagi!**

**Di action creator (sekarang):**
```typescript
// src/actions/index.ts

interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];
}

export const fetchTodos = () => {
  return async (dispatch: Dispatch) => {
    const response = await axios.get<Todo[]>(url);

    dispatch<FetchTodosAction>({  // Pakai interface
      type: ActionTypes.FETCH_TODOS,
      payload: response.data
    });
  };
};
```

**Di reducer (nanti - future video):**
```typescript
// src/reducers/todosReducer.ts

import { FetchTodosAction } from '../actions';  // Import interface!

interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];
}

const todosReducer = (
  state: Todo[] = [],
  action: FetchTodosAction  // PAKAI INTERFACE YANG SAMA!
) => {
  switch (action.type) {
    case ActionTypes.FETCH_TODOS:
      return action.payload;  // Todo[] ✅ Type-safe!
    default:
      return state;
  }
};
```

**Keuntungan:**
- Single interface untuk action creator dan reducer
- Konsistent type di kedua tempat
- Single source of truth!

---

## 4. Bedah Kode & Implementasi

### 4.1 File: src/actions/index.ts (Final dengan Dispatch Generic)

**Complete code:**
```typescript
import axios from 'axios';
import { Dispatch } from 'redux';
import { ActionTypes } from './types';

// Interface untuk Todo
interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

// Interface untuk action object
interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];
}

export const fetchTodos = () => {
  return async (dispatch: Dispatch) => {
    const url = 'https://jsonplaceholder.typicode.com/todos';
    const response = await axios.get<Todo[]>(url);

    // Dispatch dengan generic type
    dispatch<FetchTodosAction>({
      type: ActionTypes.FETCH_TODOS,
      payload: response.data
    });
  };
};
```

**Breakdown:**

**1. Interface definitions:**
```typescript
interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];
}
```

**2. Thunk action creator:**
```typescript
export const fetchTodos = () => {
  return async (dispatch: Dispatch) => {
    // ...
  };
};
```

**3. Typed Axios request:**
```typescript
const response = await axios.get<Todo[]>(url);
// response.data: Todo[]
```

**4. Type-safe dispatch:**
```typescript
dispatch<FetchTodosAction>({
  type: ActionTypes.FETCH_TODOS,
  payload: response.data
});
//         ^^^^^^^^^^^^^^^^^^
//         Generic untuk validasi
```

### 4.2 Type Inference dengan Generic Dispatch

**Tanpa generic:**
```typescript
dispatch({
  type: ActionTypes.FETCH_TODOS,
  payload: response.data
});

// TypeScript infers:
// { type: ActionTypes.FETCH_TODOS; payload: Todo[]; }

// Tapi tidak memvalidasi:
// - Apakah ini valid action?
// - Apakah properties lengkap?
// - Apakah tipe benar?
```

**Dengan generic:**
```typescript
dispatch<FetchTodosAction>({
  type: ActionTypes.FETCH_TODOS,
  payload: response.data
});

// TypeScript checks:
// ✅ type === ActionTypes.FETCH_TODOS
// ✅ payload === Todo[]
// ✅ All properties present

// Error jika:
// ❌ type !== ActionTypes.FETCH_TODOS
// ❌ payload !== Todo[]
// ❌ Missing properties
```

### 4.3 Complex Action Creator Example

**Kenapa penting untuk action creator kompleks?**

**Contoh action creator yang kompleks:**
```typescript
export const complexAction = () => {
  return async (dispatch: Dispatch) => {
    // 1. Request pertama
    const userResponse = await axios.get<User>('/user');

    // 2. Conditional logic
    if (userResponse.data.isAdmin) {
      // 3. Request kedua
      const todosResponse = await axios.get<Todo[]>('/todos');

      // 4. Multiple dispatches
      dispatch<FetchUserAction>({
        type: ActionTypes.FETCH_USER,
        payload: userResponse.data
      });

      dispatch<FetchTodosAction>({
        type: ActionTypes.FETCH_TODOS,
        payload: todosResponse.data
      });
    } else {
      // 5. Different action
      dispatch<UnauthorizedAction>({
        type: ActionTypes.UNAUTHORIZED
      });
    }
  };
};
```

**Dengan generic dispatch:**
- ✅ Setiap dispatch divalidasi
- ✅ Tidak salah dispatch action
- ✅ Payload types terjaga
- ✅ Mudah dibaca

**Tanpa generic dispatch:**
- ❌ Bisa salah action type
- ❌ Bisa salah payload type
- ❌ Sulit track apa yang di-dispatch

### 4.4 Export Interface untuk Reuse

**Interface akan di-export untuk dipakai di reducers:**

**Di action creators:**
```typescript
// src/actions/index.ts

export interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];
}

export const fetchTodos = () => {
  return async (dispatch: Dispatch) => {
    const response = await axios.get<Todo[]>(url);

    dispatch<FetchTodosAction>({
      type: ActionTypes.FETCH_TODOS,
      payload: response.data
    });
  };
};
```

**Di reducers (future):**
```typescript
// src/reducers/todosReducer.ts

import { FetchTodosAction } from '../actions';

const todosReducer = (
  state: Todo[] = [],
  action: FetchTodosAction  // Import dari actions!
) => {
  switch (action.type) {
    case ActionTypes.FETCH_TODOS:
      return action.payload;  // Todo[]
    default:
      return state;
  }
};
```

---

## 5. Referensi dari Context7: Redux Toolkit Type Safety

### 5.1 PayloadAction untuk Typed Reducers

```typescript
import { createSlice, PayloadAction } from '@reduxjs/toolkit'

interface Todo {
  id: string;
  text: string;
  completed: boolean;
}

// Define state type
export type TodosState = Todo[];

const todosSlice = createSlice({
  name: 'todos',
  initialState: [] as TodosState,
  reducers: {
    // PayloadAction<type> untuk typed payload
    todoAdded(state, action: PayloadAction<{ id: string; text: string }>) {
      state.push({
        id: action.payload.id,
        text: action.payload.text,
        completed: false
      });
    },
    todoToggled(state, action: PayloadAction<string>) {
      const todo = state.find(t => t.id === action.payload);
      if (todo) {
        todo.completed = !todo.completed;
      }
    }
  }
});

// Action creators typed automatically!
export const { todoAdded, todoToggled } = todosSlice.actions;
```

**Perbandingan:**
- **Manual approach** (yang kita pakai): Interface untuk action + dispatch generic
- **Redux Toolkit**: `PayloadAction<T>` otomatis generates typed actions

### 5.2 Typed State dan Actions

```typescript
import { createSlice, PayloadAction } from '@reduxjs/toolkit'

// State interface
export interface CounterState {
  value: number;
}

const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 } as CounterState,
  reducers: {
    increment: state => {
      state.value += 1;
    },
    incrementByAmount: (
      state,
      action: PayloadAction<number>  // Typed payload
    ) => {
      state.value += action.payload;
    }
  }
});
```

---

## 6. Best Practices

### ✅ DO's (Lakukan)

**1. Buat interface untuk setiap action type:**
```typescript
interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];
}

interface AddTodoAction {
  type: ActionTypes.ADD_TODO;
  payload: Todo;
}
```

**2. Gunakan generic dispatch:**
```typescript
dispatch<FetchTodosAction>({
  type: ActionTypes.FETCH_TODOS,
  payload: response.data
});
```

**3. Export interface untuk reuse:**
```typescript
export interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];
}
```

**4. Konsisten nama interface:**
```typescript
// Pattern: [Verb][Noun]Action
interface FetchTodosAction { }
interface AddTodoAction { }
interface DeleteTodoAction { }
```

**5. Import dan reuse di reducers:**
```typescript
import { FetchTodosAction } from '../actions';

const reducer = (state, action: FetchTodosAction) => {
  // ...
};
```

### ❌ DON'Ts (Hindari)

**1. Jangan skip generic dispatch untuk complex actions:**
```typescript
// ❌ Untuk action creator kompleks:
export const complexAction = () => {
  return async (dispatch: Dispatch) => {
    // ... banyak kode ...
    dispatch(someAction);  // Rawan salah!
  };
};

// ✅ Gunakan generic:
dispatch<SpecificAction>({ ... });
```

**2. Jangan salah gunakan interface:**
```typescript
// ❌ Interface terlalu generik:
interface Action {
  type: any;
  payload: any;
}

// ✅ Specific untuk setiap action:
interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];
}
```

**3. Jangan lupa export interface:**
```typescript
// ❌ Tidak di-export:
interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];
}

// ✅ Di-export:
export interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];
}
```

---

## 7. Comparison: With vs Without Generic Dispatch

### Tanpa Generic Dispatch

```typescript
export const fetchTodos = () => {
  return async (dispatch: Dispatch) => {
    const response = await axios.get<Todo[]>(url);

    dispatch({
      type: ActionTypes.FETCH_TODOS,
      payload: response.data
    });

    // Bisa salah tanpa error:
    dispatch({
      type: ActionTypes.FETCH_TODOS,
      payload: "wrong"  // ❌ No error!
    });
  };
};
```

### Dengan Generic Dispatch

```typescript
export const fetchTodos = () => {
  return async (dispatch: Dispatch) => {
    const response = await axios.get<Todo[]>(url);

    dispatch<FetchTodosAction>({
      type: ActionTypes.FETCH_TODOS,
      payload: response.data
    });

    // TypeScript catch error:
    dispatch<FetchTodosAction>({
      type: ActionTypes.FETCH_TODOS,
      payload: "wrong"  // ❌ Compile-time error!
    });
  };
};
```

**Perbedaan:**
- Tanpa generic: Tidak ada validasi, rawan runtime error
- Dengan generic: Validasi di compile-time, lebih safe

---

## 8. Troubleshooting

### Error 1: Type is not assignable

**Problem:**
```typescript
dispatch<FetchTodosAction>({
  type: ActionTypes.FETCH_TODOS,
  payload: "wrong type"
});

// Error: Type 'string' is not assignable to type 'Todo[]'
```

**Solution:**
```typescript
// Pastikan payload tipe benar:
dispatch<FetchTodosAction>({
  type: ActionTypes.FETCH_TODOS,
  payload: response.data  // Todo[]
});
```

### Error 2: Property missing

**Problem:**
```typescript
dispatch<FetchTodosAction>({
  type: ActionTypes.FETCH_TODOS
  // payload missing
});

// Error: Property 'payload' is missing
```

**Solution:**
```typescript
// Tambahkan semua required properties:
dispatch<FetchTodosAction>({
  type: ActionTypes.FETCH_TODOS,
  payload: response.data
});
```

### Error 3: Action type mismatch

**Problem:**
```typescript
dispatch<FetchTodosAction>({
  type: ActionTypes.OTHER_ACTION,
  payload: response.data
});

// Error: Type 'ActionTypes.OTHER_ACTION' is not assignable
```

**Solution:**
```typescript
// Gunakan action type yang sesuai:
dispatch<FetchTodosAction>({
  type: ActionTypes.FETCH_TODOS,  // Sesuai interface
  payload: response.data
});
```

### Error 4: Cannot find name

**Problem:**
```typescript
dispatch<FetchTodosAction>({ ... });
// Error: Cannot find name 'FetchTodosAction'
```

**Solution:**
```typescript
// Pastikan interface didefinisikan:
interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];
}
```

---

## 9. Summary Checklist

Setelah video ini, Anda harus punya:

- [ ] ✅ Interface `FetchTodosAction` dibuat
- [ ] ✅ Interface mendefinisikan `type` dan `payload`
- [ ] ✅ `type` harus `ActionTypes.FETCH_TODOS`
- [ ] ✅ `payload` harus `Todo[]`
- [ ] ✅ Dispatch menggunakan generic: `dispatch<FetchTodosAction>()`
- [ ] ✅ TypeScript memvalidasi action object
- [ ] ✅ Error jika structure salah
- [ ] ✅ Interface di-export untuk reuse di reducers (nanti)
- [ ] ✅ Semua 3 masalah type safety TERPECAHKAN!

**Progress Type Safety:**
- [x] Fix 1: `response.data` typed (interface Todo + generic Axios) ✅
- [x] Fix 2: Action type enum (ActionTypes enum) ✅
- [x] Fix 3: Dispatch generic (FetchTodosAction interface) ✅

**Kode final (`src/actions/index.ts`):**
```typescript
import axios from 'axios';
import { Dispatch } from 'redux';
import { ActionTypes } from './types';

// Interface untuk Todo
interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

// Interface untuk action object (BARU!)
export interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];
}

// Action creator dengan FULL type safety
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

**Level Type Safety Achieved:**
```
🎯 100% TYPE SAFETY!

✅ response.data: Todo[] (bukan any)
✅ action.type: ActionTypes.FETCH_TODOS (bukan hardcoded string)
✅ action.payload: Todo[] (validated dengan interface)
✅ dispatch<FetchTodosAction>() (generic untuk validasi)
```

**Next Steps:**
Di video berikutnya, kita akan membuat **reducers** yang menggunakan interface `FetchTodosAction` yang sama untuk melengkapi koneksi antara action creators dan reducers! 🎯

---

## 10. Quick Reference

**Interface action:**
```typescript
export interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];
}
```

**Generic dispatch:**
```typescript
dispatch<FetchTodosAction>({
  type: ActionTypes.FETCH_TODOS,
  payload: response.data
});
```

**Pattern untuk multiple actions:**
```typescript
// Action 1
interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];
}

// Action 2
interface AddTodoAction {
  type: ActionTypes.ADD_TODO;
  payload: Todo;
}

// Action 3
interface DeleteTodoAction {
  type: ActionTypes.DELETE_TODO;
  payload: number; // id
}

// Usage
dispatch<FetchTodosAction>({ ... });
dispatch<AddTodoAction>({ ... });
dispatch<DeleteTodoAction>({ ... });
```

**Reusing interface in reducers (future):**
```typescript
import { FetchTodosAction } from '../actions';

const reducer = (state: Todo[], action: FetchTodosAction) => {
  switch (action.type) {
    case ActionTypes.FETCH_TODOS:
      return action.payload;
    default:
      return state;
  }
};
```
