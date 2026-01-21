# Type Safety untuk Action Creator dengan Interface dan Enum

## 1. Inti Pembahasan (TL;DR)

Video ini memperbaiki **3 masalah type safety** dari action creator sebelumnya: (1) Membuat **interface Todo** untuk mendefinisikan structure data dari API response, (2) Menggunakan **generic type** pada Axios `get<Todo[]>()` agar `response.data` tidak lagi `any` melainkan `Todo[]`, (3) Membuat **enum ActionTypes** untuk menggantikan hardcoded string pada action type agar terhindar dari typo dan mendapatkan autocomplete.

---

## 2. Visualisasi Konsep (Type System)

### Before vs After Type Safety

```
┌─────────────────────────────────────────────────────────────────┐
│         BEFORE: TANPA TYPE SAFETY                               │
└─────────────────────────────────────────────────────────────────┘

export const fetchTodos = () => {
  return async (dispatch: Dispatch) => {
    const response = await axios.get(url);
    //                    ^^^
    //           Type: AxiosInstance<any>
    //           response.data: any ❌

    dispatch({
      type: 'FETCH_TODOS',  // Hardcoded string ❌
      payload: response.data  // any ❌
    });
  };
};


┌─────────────────────────────────────────────────────────────────┐
│         AFTER: DENGAN TYPE SAFETY                               │
└─────────────────────────────────────────────────────────────────┘

interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

enum ActionTypes {
  FETCH_TODOS  // = 0 (numeric enum)
}

export const fetchTodos = () => {
  return async (dispatch: Dispatch) => {
    const response = await axios.get<Todo[]>(url);
    //                    ^^^^^^^^^^^^^^^
    //           Type: AxiosInstance<Todo[]>
    //           response.data: Todo[] ✅

    dispatch({
      type: ActionTypes.FETCH_TODOS,  // Enum ✅
      payload: response.data  // Todo[] ✅
    });
  };
};
```

### TypeScript "Type" vs Redux "Type"

```
┌─────────────────────────────────────────────────────────────────┐
│      PERBEDAAN ISTILAH "TYPE"                                   │
└─────────────────────────────────────────────────────────────────┘

TYPESCRIPT "TYPE":
┌─────────────────────────────────────────────────────────────────┐
│  Mengacu pada tipe data:                                        │
│  - string, number, boolean                                      │
│  - interface, type alias                                        │
│  - Generic types                                                │
│                                                                 │
│  Contoh:                                                        │
│  interface Todo { }  // TypeScript type                         │
│  const data: Todo[] = [];  // TypeScript type annotation        │
└─────────────────────────────────────────────────────────────────┘

REDUX "TYPE":
┌─────────────────────────────────────────────────────────────────┐
│  Mengacu pada action.type property:                             │
│  - Identifier untuk action                                      │
│  - Harus unique                                                 │
│  - Biasanya string atau number                                  │
│                                                                 │
│  Contoh:                                                        │
│  dispatch({                                                     │
│    type: 'FETCH_TODOS'  // Redux action type                   │
│  });                                                           │
└─────────────────────────────────────────────────────────────────┘
```

### Axios Generic Type Flow

```
┌─────────────────────────────────────────────────────────────────┐
│         AXIOS GENERIC TYPE EXPLAINED                            │
└─────────────────────────────────────────────────────────────────┘

DEFAULT (tanpa generic):
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  const response = await axios.get(url);                        │
│                                                                 │
│  TypeScript assumes:                                            │
│  axios.get<any>()                                               │
│  → response.data: any ❌                                       │
│  → Tidak ada autocomplete                                      │
│  → Tidak ada type checking                                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

DENGAN GENERIC:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  interface Todo { id: number; title: string; }                 │
│                                                                 │
│  const response = await axios.get<Todo[]>(url);                │
│                     ^^^^^^^^^^^^^^^^                            │
│                     Generic type argument                       │
│                                                                 │
│  TypeScript knows:                                              │
│  response.data: Todo[] ✅                                      │
│  response.data[0].id  // Autocomplete available! ✅            │
│  response.data[0].title  // Type checked! ✅                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Numeric Enum vs String Enum

```
┌─────────────────────────────────────────────────────────────────┐
│         NUMERIC ENUM (DEFAULT)                                 │
└─────────────────────────────────────────────────────────────────┘

enum ActionTypes {
  FETCH_TODOS  // = 0 (auto-increment)
}

// Usage
ActionTypes.FETCH_TODOS  // Value: 0

✅ Lebih simple
✅ Auto-increment (0, 1, 2, ...)
✅ Cukup unique (Redux requirement)


┌─────────────────────────────────────────────────────────────────┐
│         STRING ENUM (EXPLICIT)                                 │
└─────────────────────────────────────────────────────────────────┘

enum ActionTypes {
  FETCH_TODOS = 'FETCH_TODOS'  // Explicit string
}

// Usage
ActionTypes.FETCH_TODOS  // Value: 'FETCH_TODOS'

✅ Lebih explicit
✅ Debugging lebih jelas
❌ Lebih verbose


┌─────────────────────────────────────────────────────────────────┐
│         REDUX PERSPECTIVE                                       │
└─────────────────────────────────────────────────────────────────┘

Redux requirement:
  "Action type harus unique value"

Numeric enum (0, 1, 2...) sudah cukup!
  → 0 is unique
  → 1 is unique
  → 2 is unique
  → Good enough for Redux! ✅
```

### Interface Todo Structure

```
┌─────────────────────────────────────────────────────────────────┐
│         API RESPONSE STRUCTURE                                  │
└─────────────────────────────────────────────────────────────────┘

JSON PLACEHOLDER RESPONSE:
┌─────────────────────────────────────────────────────────────────┐
│  [                                                             │
│    {                                                           │
│      "userId": 1,        ← Kita ignore                        │
│      "id": 1,            ← Kita pakai ✅                      │
│      "title": "...",     ← Kita pakai ✅                      │
│      "completed": false  ← Kita pakai ✅                      │
│    },                                                          │
│    { ... }                                                    │
│  ]                                                             │
└─────────────────────────────────────────────────────────────────┘


┌─────────────────────────────────────────────────────────────────┐
│         INTERFACE TODO (KITA BUAT)                              │
└─────────────────────────────────────────────────────────────────┘

interface Todo {
  id: number;           // ✅ Dari API
  title: string;        // ✅ Dari API
  completed: boolean;   // ✅ Dari API
  // userId kita ignore karena tidak dipakai
}

Kenapa ignore userId?
  → Instruktor bilang "we never intend to make use of it"
  → Hanya include properties yang kita pakai
  → Interface boleh subset dari API response
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 3.1 Review Masalah Sebelumnya

**Dari video sebelumnya, 3 masalah:**

**Masalah 1: `response.data` adalah `any`**
```typescript
const response = await axios.get(url);
const data = response.data; // Type: any ❌

// Konsekuensi:
// - Tidak ada autocomplete
// - Tidak ada type checking
// - Rawan runtime errors
```

**Masalah 2: Hardcoded string untuk action type**
```typescript
dispatch({
  type: 'FETCH_TODOS'  // Rawan typo ❌
});

// Konsekuensi:
// - Bisa salah ketik: 'FATCH_TODOS'
// - Tidak ada autocomplete
// - Sulit refactor
```

**Masalah 3: Dispatch belum tahu action shape**
```typescript
dispatch({
  type: 'FETCH_TODOS',
  payload: response.data
});

// TypeScript tidak tahu:
// - Apakah 'payload' property valid?
// - Apakah ada required properties lain?
// - Structure dari action object
```

### 3.2 Masalah 1: Interface Todo untuk API Response

**Langkah 1: Buat interface Todo**

**Di file: `src/actions/index.ts`**
```typescript
import axios from 'axios';
import { Dispatch } from 'redux';

// Define interface untuk Todo
interface Todo {
  id: number;
  title: string;
  completed: boolean;
}
```

**Penjelasan properties:**
- `id: number` - Unique identifier dari todo
- `title: string` - Judul/deskripsi todo
- `completed: boolean` - Status completion (true/false)
- `userId` di-intentionally di-ignore karena tidak dipakai

**Kenapa ignore `userId`?**
- Instruktor bilang: "we never really intend to make use of it"
- Best practice: Hanya include properties yang dipakai
- Interface boleh **subset** dari API response
- Tidak wajib include semua properties dari API

**API Response vs Interface:**
```typescript
// API Response (JSON Placeholder):
{
  "userId": 1,        // ← Tidak kita masukkan ke interface
  "id": 1,           // ✅ Masuk ke interface
  "title": "...",    // ✅ Masuk ke interface
  "completed": false // ✅ Masuk ke interface
}

// Interface Todo:
interface Todo {
  id: number;
  title: string;
  completed: boolean;
  // userId tidak ada, dan itu OK!
}
```

### 3.3 Masalah 1 (Lanjutan): Generic Type untuk Axios

**Langkah 2: Gunakan generic type pada `axios.get()`**

**Sebelum (tanpa generic):**
```typescript
const response = await axios.get(url);
// TypeScript assumes: axios.get<any>()
// response.data: any ❌
```

**Sesudah (dengan generic):**
```typescript
const response = await axios.get<Todo[]>(url);
//                       ^^^^^^^^^^
//                       Generic type argument

// TypeScript knows:
// response.data: Todo[] ✅
```

**Penjelasan Axios Generic:**

**1. Axios adalah generic function:**
```typescript
// Di Axios type definitions:
class Axios {
  get<T = any>(url: string): Promise<AxiosResponse<T>>;
  //              ^^^
  //              Generic type parameter
}
```

**2. Default adalah `any`:**
```typescript
axios.get(url)
// Sama dengan:
axios.get<any>(url)
// response.data: any
```

**3. Specify type yang kita mau:**
```typescript
axios.get<Todo[]>(url)
//                ^^^^^^
//                Kita specify: kita mau array of Todo

// response.data: Todo[]
// response.data[0].id: number
// response.data[0].title: string
// response.data[0].completed: boolean
```

**Hasil: Type Safety!**
```typescript
// Setelah menggunakan generic:
const response = await axios.get<Todo[]>(url);

// TypeScript tahu structure:
response.data              // Todo[]
response.data[0]           // Todo
response.data[0].id        // number ✅ Autocomplete!
response.data[0].title     // string ✅ Autocomplete!
response.data[0].completed // boolean ✅ Autocomplete!

// Type checking works:
response.data[0].invalidProperty  // ❌ Error: Property doesn't exist
response.data[0].id = 'string'    // ❌ Error: Type 'string' not assignable to 'number'
```

### 3.4 Masalah 2: Enum untuk Action Types

**Langkah 3: Buat file types.ts**

**Buat file baru: `src/actions/types.ts`**
```typescript
// Enum untuk semua action types di aplikasi
export enum ActionTypes {
  FETCH_TODOS  // = 0 (numeric enum, auto-increment)
}
```

**Penjelasan Enum:**

**1. Apa itu Enum?**
```typescript
// Enum = Enumeration (kumpulan nilai terkait)
enum ActionTypes {
  FETCH_TODOS  // Member ini bernilai 0
}

// Usage:
ActionTypes.FETCH_TODOS  // Value: 0
```

**2. Numeric Enum (Auto-increment):**
```typescript
enum ActionTypes {
  FETCH_TODOS,      // = 0 (default first value)
  FETCH_TODO,       // = 1 (auto-increment)
  TOGGLE_TODO,      // = 2 (auto-increment)
  DELETE_TODO       // = 3 (auto-increment)
}

// Tanpa perlu assign values manually!
```

**3. String Enum (Explicit):**
```typescript
enum ActionTypes {
  FETCH_TODOS = 'FETCH_TODOS',  // Explicit string assignment
  FETCH_TODO = 'FETCH_TODO',
  TOGGLE_TODO = 'TOGGLE_TODO'
}

// More verbose, but more explicit
```

**Kenapa Numeric Enum Cukup untuk Redux?**

**Redux requirement untuk action type:**
```typescript
// Redux hanya butuh: "unique value"

// Numeric enum values:
0  // Unique? ✅ Yes
1  // Unique? ✅ Yes
2  // Unique? ✅ Yes

// Jadi numeric enum sudah cukup!
// Tidak perlu string enum
```

**Konsep "Uniqueness":**
```typescript
// Redux butuh unique identifier untuk actions

// Hardcoded string approach:
'FETCH_TODOS'  // Unique, but rawan typo

// Numeric enum approach:
ActionTypes.FETCH_TODOS  // = 0, unique, no typo possible!
```

### 3.5 Masalah 2 (Lanjutan): Gunakan Enum di Action Creator

**Langkah 4: Import dan gunakan enum**

**Di file: `src/actions/index.ts`**
```typescript
import axios from 'axios';
import { Dispatch } from 'redux';
import { ActionTypes } from './types';  // Import enum

interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

export const fetchTodos = () => {
  return async (dispatch: Dispatch) => {
    const url = 'https://jsonplaceholder.typicode.com/todos';
    const response = await axios.get<Todo[]>(url);

    dispatch({
      type: ActionTypes.FETCH_TODOS,  // Gunakan enum!
      payload: response.data
    });
  };
};
```

**Before vs After:**
```typescript
// BEFORE: Hardcoded string
dispatch({
  type: 'FETCH_TODOS'  // ❌ Rawan typo
});

// AFTER: Enum
dispatch({
  type: ActionTypes.FETCH_TODOS  // ✅ No typo possible
});
```

**Keuntungan menggunakan Enum:**

**1. Autocomplete:**
```typescript
// Ketik: ActionTypes.
//        ↓
// IDE suggests:
//   - ActionTypes.FETCH_TODOS
//   - ActionTypes.OTHER_ACTION
//   - etc.
```

**2. Type checking:**
```typescript
// Typo prevention:
ActionTypes.FETCH_TOD  // ❌ Error: Property doesn't exist
ActionTypes.FETCH_TODOS  // ✅ Correct

// Cannot use wrong value:
ActionTypes.SOME_RANDOM_VALUE  // ❌ Error
```

**3. Easy refactoring:**
```typescript
// Rename enum member:
enum ActionTypes {
  FETCH_ALL_TODOS  // Changed from FETCH_TODOS
}

// All references automatically updated!
// (Dengan IDE rename symbol)
```

### 3.6 Koordinasi Enum dengan Reducers

**Penting: Enum akan sangat berguna nanti saat membuat reducers!**

**Konsep coordination:**
```typescript
// Di actions/types.ts:
export enum ActionTypes {
  FETCH_TODOS = 0
}

// Di actions/index.ts:
dispatch({
  type: ActionTypes.FETCH_TODOS  // = 0
});

// Nanti di reducers (future video):
const reducer = (state = [], action) => {
  switch (action.type) {
    case ActionTypes.FETCH_TODOS:  // = 0
      // Handle FETCH_TODOS action
      return action.payload;

    default:
      return state;
  }
};
```

**Keuntungan coordination:**
```typescript
// Single source of truth!
enum ActionTypes {
  FETCH_TODOS
}

// Action creator dan reducer pakai enum yang sama:
actions:  ActionTypes.FETCH_TODOS  // = 0
reducer:   ActionTypes.FETCH_TODOS  // = 0 (same value!)

// No mismatch possible ✅
```

---

## 4. Bedah Kode & Implementasi

### 4.1 File: src/actions/types.ts

**Complete code:**
```typescript
// Enum untuk semua action types di aplikasi
export enum ActionTypes {
  FETCH_TODOS  // Numeric enum, auto-assigns 0
}
```

**Penjelasan:**
- `export enum` = enum yang bisa di-import di file lain
- `FETCH_TODOS` = nama action type
- Tanpa assignment = numeric enum (auto-increment dari 0)

**Apa yang terjadi di balik layar:**
```typescript
// TypeScript compiles ke:
var ActionTypes;
(function (ActionTypes) {
  ActionTypes[ActionTypes["FETCH_TODOS"] = 0] = "FETCH_TODOS";
})(ActionTypes || (ActionTypes = {}));

// Hasil:
ActionTypes.FETCH_TODOS  // → 0
ActionTypes[0]           // → "FETCH_TODOS" (reverse mapping)
```

### 4.2 File: src/actions/index.ts (Final)

**Complete code:**
```typescript
import axios from 'axios';
import { Dispatch } from 'redux';
import { ActionTypes } from './types';

// Interface untuk mendefinisikan structure Todo
interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

export const fetchTodos = () => {
  return async (dispatch: Dispatch) => {
    const url = 'https://jsonplaceholder.typicode.com/todos';
    const response = await axios.get<Todo[]>(url);

    dispatch({
      type: ActionTypes.FETCH_TODOS,
      payload: response.data
    });
  };
};
```

**Step-by-step breakdown:**

**1. Imports:**
```typescript
import axios from 'axios';
import { Dispatch } from 'redux';
import { ActionTypes } from './types';  // Enum import
```

**2. Interface definition:**
```typescript
interface Todo {
  id: number;
  title: string;
  completed: boolean;
}
```

**3. Action creator dengan thunk:**
```typescript
export const fetchTodos = () => {
  return async (dispatch: Dispatch) => {
    // ...
  };
};
```

**4. Typed Axios request:**
```typescript
const response = await axios.get<Todo[]>(url);
//                       ^^^^^^^^^^
//                       Generic type untuk response data

// response.data sekarang Todo[] bukan any!
```

**5. Dispatch dengan enum:**
```typescript
dispatch({
  type: ActionTypes.FETCH_TODOS,  // Enum, bukan hardcoded string
  payload: response.data          // Todo[], typed!
});
```

### 4.3 Type Checking in Action

**Contoh type safety:**

**Autocomplete works:**
```typescript
const response = await axios.get<Todo[]>(url);
const firstTodo = response.data[0];

firstTodo.         // IDE suggests:
//  - id: number
//  - title: string
//  - completed: boolean

firstTodo.id        // ✅ Valid property
firstTodo.title     // ✅ Valid property
firstTodo.invalid   // ❌ Error: Property doesn't exist
```

**Type assignments checked:**
```typescript
// ✅ Correct
const todo: Todo = {
  id: 1,
  title: "Buy milk",
  completed: false
};

// ❌ Error: Type 'string' is not assignable to type 'number'
const badTodo: Todo = {
  id: "1",  // Wrong type!
  title: "Buy milk",
  completed: false
};

// ❌ Error: Property 'userId' is not assignable
const extraTodo: Todo = {
  id: 1,
  title: "Buy milk",
  completed: false,
  userId: 1  // Extra property not in interface
};
```

### 4.4 Enum vs String Comparison

**String literal (before):**
```typescript
// Rawan typo:
dispatch({ type: 'FETCH_TODOS' });
dispatch({ type: 'FETHC_TODOS' });  // Typo! ❌
dispatch({ type: 'fetch_todos' });  // Typo! ❌

// Tidak ada autocomplete
// Tidak ada type checking
```

**Enum (after):**
```typescript
// Typo prevention:
dispatch({ type: ActionTypes.FETCH_TODOS });  // ✅ Valid
dispatch({ type: ActionTypes.FETHC_TODOS });  // ❌ Error: Property doesn't exist

// Autocomplete works
// Type checking works
```

---

## 5. Referensi dari Context7: Axios + TypeScript

### 5.1 Typed Axios Response (Dari Dokumentasi Axios)

```typescript
import axios, { AxiosResponse } from 'axios';

interface User {
  id: number;
  name: string;
  email: string;
}

// Typed GET request
async function getUser(id: number): Promise<User> {
  const response: AxiosResponse<User> = await axios.get(`/user/${id}`);
  return response.data;
}

// Penggunaan:
const user = await getUser(1);
user.id      // ✅ Type: number
user.name    // ✅ Type: string
user.email   // ✅ Type: string
user.invalid // ❌ Error: Property doesn't exist
```

### 5.2 Axios Generic Type Syntax

```typescript
// Axios adalah generic class:
class Axios {
  get<T = any>(url: string): Promise<AxiosResponse<T>>;
  post<T = any>(url: string, data: any): Promise<AxiosResponse<T>>;
  // ...
}

// Usage:
axios.get<User[]>('/users')        // response.data: User[]
axios.get<Todo>('/todos/1')        // response.data: Todo
axios.get<string>('/api/text')     // response.data: string
```

### 5.3 Type Guard untuk Error Handling

```typescript
import { AxiosError } from 'axios';

interface ApiError {
  message: string;
  code: string;
}

try {
  const response = await axios.get<User>('/user/1');
} catch (error) {
  if (axios.isAxiosError<ApiError>(error)) {
    // error is typed as AxiosError<ApiError>
    console.log(error.response?.data.message);  // ✅ Type: string
    console.log(error.response?.data.code);     // ✅ Type: string
  }
}
```

---

## 6. Referensi dari Context7: Redux + TypeScript Enums

### 6.1 Action Type Constants Pattern

```typescript
// Modern approach (Redux Toolkit):
import { createSlice, PayloadAction } from '@reduxjs/toolkit';

interface CounterState {
  value: number
}

const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    increment: state => {
      state.value += 1
    },
    incrementByAmount: (state, action: PayloadAction<number>) => {
      state.value += action.payload
    }
  }
})

// Generated action creators are typed automatically!
export const { increment, incrementByAmount } = counterSlice.actions
```

### 6.2 Legacy Manual Action Types

```typescript
// Legacy approach (manual definition):
interface AddTodoAction {
  type: typeof ADD_TODO
  text: string
  id: string
}

interface ToggleTodoAction {
  type: typeof TOGGLE_TODO
  id: string
}

export type TodoActions = AddTodoAction | ToggleTodoAction

export const addTodo = (id: string, text: string): AddTodoAction => ({
  type: ADD_TODO,
  text,
  id
})
```

### 6.3 Enum vs String Literals

```typescript
// Enum approach (yang kita pakai):
enum ActionTypes {
  FETCH_TODOS,  // = 0
  FETCH_TODO,   // = 1
}

dispatch({ type: ActionTypes.FETCH_TODOS });

// String literal union type:
type Action = { type: 'FETCH_TODOS' } | { type: 'FETCH_TODO' };

dispatch({ type: 'FETCH_TODOS' });  // Still type-safe!
```

---

## 7. Best Practices

### ✅ DO's (Lakukan)

**1. Buat interface untuk API response:**
```typescript
interface Todo {
  id: number;
  title: string;
  completed: boolean;
}
```

**2. Gunakan generic type untuk Axios:**
```typescript
const response = await axios.get<Todo[]>(url);
```

**3. Gunakan enum untuk action types:**
```typescript
export enum ActionTypes {
  FETCH_TODOS
}

dispatch({ type: ActionTypes.FETCH_TODOS });
```

**4. Import enum dan gunakan di action creator:**
```typescript
import { ActionTypes } from './types';

dispatch({ type: ActionTypes.FETCH_TODOS });
```

**5. Hanya include properties yang dipakai:**
```typescript
interface Todo {
  id: number;      // ✅ Dipakai
  title: string;   // ✅ Dipakai
  completed: boolean;  // ✅ Dipakai
  // userId tidak di-include karena tidak dipakai
}
```

### ❌ DON'Ts (Hindari)

**1. Jangan biarkan response.data sebagai any:**
```typescript
// ❌ Wrong:
const response = await axios.get(url);
const data = response.data;  // any

// ✅ Correct:
interface Todo { }
const response = await axios.get<Todo[]>(url);
const data = response.data;  // Todo[]
```

**2. Jangan gunakan hardcoded strings untuk action types:**
```typescript
// ❌ Wrong:
dispatch({ type: 'FETCH_TODOS' });

// ✅ Correct:
enum ActionTypes { FETCH_TODOS }
dispatch({ type: ActionTypes.FETCH_TODOS });
```

**3. Jangan lupa import enum:**
```typescript
// ❌ Error: Cannot find name 'ActionTypes'
dispatch({ type: ActionTypes.FETCH_TODOS });

// ✅ Correct:
import { ActionTypes } from './types';
dispatch({ type: ActionTypes.FETCH_TODOS });
```

**4. Jangan salah paham TypeScript "type" vs Redux "type":**
```typescript
// TypeScript type:
interface Todo { }  // Type definition

// Redux type:
dispatch({ type: 'FETCH_TODOS' });  // Action type property
```

---

## 8. Comparison Table

### Interface vs Type Alias

```typescript
// Interface (yang kita pakai):
interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

// Type alias (alternatif):
type Todo = {
  id: number;
  title: string;
  completed: boolean;
};

// Keduanya valid untuk use case ini!
// Interface lebih umum untuk object shapes
```

### Numeric Enum vs String Enum vs String Literals

```typescript
// Numeric enum (yang kita pakai):
enum ActionTypes {
  FETCH_TODOS  // = 0
}
ActionTypes.FETCH_TODOS  // 0

// String enum:
enum ActionTypes {
  FETCH_TODOS = 'FETCH_TODOS'
}
ActionTypes.FETCH_TODOS  // 'FETCH_TODOS'

// String literal type:
type ActionTypes = 'FETCH_TODOS' | 'OTHER_ACTION';
const actionType: ActionTypes = 'FETCH_TODOS';

// Numeric enum cukup untuk Redux (butuh unique value)
```

---

## 9. Troubleshooting

### Error 1: Property does not exist on type

**Problem:**
```typescript
interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

const todo: Todo = {
  id: 1,
  title: "Test",
  completed: false,
  userId: 1  // ❌ Error: 'userId' not in Todo
};
```

**Solution:**
```typescript
// Hapus extra property:
const todo: Todo = {
  id: 1,
  title: "Test",
  completed: false
};

// Atau tambahkan ke interface:
interface Todo {
  id: number;
  title: string;
  completed: boolean;
  userId?: number;  // Optional property
}
```

### Error 2: Cannot find name 'ActionTypes'

**Problem:**
```typescript
dispatch({ type: ActionTypes.FETCH_TODOS });
// TS2304: Cannot find name 'ActionTypes'
```

**Solution:**
```typescript
import { ActionTypes } from './types';
```

### Error 3: Generic type error

**Problem:**
```typescript
const response = await axios.get<Todo>(url);
// ❌ Error: Type 'Todo' is not generic
```

**Solution:**
```typescript
// Gunakan array type jika API returns array:
const response = await axios.get<Todo[]>(url);
```

### Error 4: Type 'X' is not assignable to type 'Y'

**Problem:**
```typescript
interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

const todo: Todo = {
  id: "1",  // ❌ Error: string not assignable to number
  title: "Test",
  completed: false
};
```

**Solution:**
```typescript
const todo: Todo = {
  id: 1,  // ✅ Correct type
  title: "Test",
  completed: false
};
```

---

## 10. Summary Checklist

Setelah video ini, Anda harus punya:

- [ ] ✅ Interface `Todo` dibuat di `src/actions/index.ts`
- [ ] ✅ Generic type `axios.get<Todo[]>()` diterapkan
- [ ] ✅ `response.data` sekarang bertipe `Todo[]` (bukan `any`)
- [ ] ✅ File `src/actions/types.ts` dibuat
- [ ] ✅ Enum `ActionTypes` dengan member `FETCH_TODOS`
- [ ] ✅ Enum di-import ke `src/actions/index.ts`
- [ ] ✅ Action creator menggunakan `ActionTypes.FETCH_TODOS`
- [ ] ✅ Tidak ada hardcoded strings
- [ ] ✅ Full type safety untuk response data

**Kode saat ini (`src/actions/index.ts`):**
```typescript
import axios from 'axios';
import { Dispatch } from 'redux';
import { ActionTypes } from './types';

interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

export const fetchTodos = () => {
  return async (dispatch: Dispatch) => {
    const url = 'https://jsonplaceholder.typicode.com/todos';
    const response = await axios.get<Todo[]>(url);

    dispatch({
      type: ActionTypes.FETCH_TODOS,
      payload: response.data
    });
  };
};
```

**Kode saat ini (`src/actions/types.ts`):**
```typescript
export enum ActionTypes {
  FETCH_TODOS  // = 0
}
```

**Progress Type Safety:**
- [x] Fix 1: `response.data` typed (interface Todo + generic Axios)
- [x] Fix 2: Action type enum (ActionTypes enum)
- [ ] Fix 3: Dispatch generic (next video!)

**Next Steps:**
Di video berikutnya, kita akan memperbaiki **masalah ke-3**: Memberikan generic type untuk dispatch function agar TypeScript tahu exact shape dari action object! 🎯

---

## 11. Quick Reference

**Interface Todo:**
```typescript
interface Todo {
  id: number;
  title: string;
  completed: boolean;
}
```

**Axios generic:**
```typescript
const response = await axios.get<Todo[]>(url);
// response.data: Todo[]
```

**Enum definition:**
```typescript
export enum ActionTypes {
  FETCH_TODOS  // = 0
}
```

**Enum usage:**
```typescript
import { ActionTypes } from './types';

dispatch({
  type: ActionTypes.FETCH_TODOS,
  payload: response.data
});
```

**TypeScript "type" vs Redux "type":**
- **TypeScript type**: `interface Todo { }` - Tipe data
- **Redux type**: `dispatch({ type: 'FETCH_TODOS' })` - Action identifier
