# Combine Reducers dengan Store State Interface

## 1. Inti Pembahasan (TL;DR)

Video ini menambahkan `todosReducer` ke `combineReducers` dan membuat **interface `StoreState`** yang mendefinisikan seluruh structure Redux state. Interface ini digunakan sebagai **generic argument** untuk `combineReducers<StoreState>()` untuk memvalidasi bahwa setiap reducer mengembalikan tipe yang benar. Ini adalah fitur "killer" TypeScript + Redux: jika reducer mengembalikan tipe yang salah (misalnya `number` instead of `Todo[]`), TypeScript akan menampilkan error. Interface `StoreState` juga berfungsi sebagai **living documentation** untuk seluruh Redux store structure.

---

## 2. Visualisasi Konsep (Type System)

### Redux State Structure dengan combineReducers

```
┌─────────────────────────────────────────────────────────────────┐
│         REDUX STATE STRUCTURE                                   │
└─────────────────────────────────────────────────────────────────┘

BEFORE COMBINE REDUCERS:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  Hanya punya todos reducer terpisah:                            │
│  todosReducer(state, action)                                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


AFTER COMBINE REDUCERS:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  export const reducers = combineReducers({                      │
│    todos: todosReducer                                          │
│  });                                                           │
│                                                                 │
│  Redux state sekarang:                                          │
│  {                                                             │
│    todos: Todo[]  ← Hasil dari todosReducer                    │
│  }                                                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

STATE TREE VISUALIZATION:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  store.getState()                                               │
│  ↓                                                             │
│  {                                                             │
│    ┌─────────────────────────────────────┐                    │
│    │  todos: Todo[]                      │                    │
│    │  ├─ { id: 1, title: "...", ... }   │                    │
│    │  ├─ { id: 2, title: "...", ... }   │                    │
│    │  └─ { id: 3, title: "...", ... }   │                    │
│    └─────────────────────────────────────┘                    │
│  }                                                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Generic combineReducers untuk Type Validation

```
┌─────────────────────────────────────────────────────────────────┐
│      COMBINEREDUCERS GENERIC TYPE VALIDATION                    │
└─────────────────────────────────────────────────────────────────┘

WITHOUT GENERIC (no validation):
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  combineReducers({                                             │
│    todos: todosReducer  // ← Tidak dicek return type           │
│  });                                                           │
│                                                                 │
│  Problem:                                                       │
│  - Jika todosReducer return number, TIDAK terdeteksi           │
│  - Tidak ada validasi                                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


WITH GENERIC (with validation):
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  interface StoreState {                                        │
│    todos: Todo[];                                              │
│  }                                                             │
│                                                                 │
│  combineReducers<StoreState>({  ← Generic type                  │
│    todos: todosReducer                                          │
│  });                                                           │
│                                                                 │
│  TypeScript validates:                                          │
│  ✅ todosReducer harus return Todo[]                            │
│  ❌ Jika return number, ERROR!                                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### StoreState Interface sebagai Blueprint

```
┌─────────────────────────────────────────────────────────────────┐
│      STORESTATE INTERFACE BLUEPRINT                             │
└─────────────────────────────────────────────────────────────────┘

INTERFACE DEFINITION:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  interface StoreState {                                        │
│    todos: Todo[];                                              │
│  }                                                             │
│                                                                 │
│  Artinya:                                                      │
│  "Redux state harus punya property 'todos'                     │
│   yang isinya array of Todo"                                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


REDUCER YANG HARUS SESUAI:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  const todosReducer = (                                       │
│    state: Todo[] = [],                                          │
│    action: FetchTodosAction                                    │
│  ): Todo[] => {  ← Return type harus Todo[]!                   │
│    // ...                                                      │
│  };                                                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


VALIDATION OTOMATIS:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  combineReducers<StoreState>({                                 │
│    todos: todosReducer                                          │
│  });                                                           │
│                                                                 │
│  TypeScript check:                                             │
│  1. StoreState.todos = Todo[]                                  │
│  2. todosReducer return = Todo[] ✅ MATCH!                      │
│                                                                 │
│  Jika reducer return number:                                    │
│  1. StoreState.todos = Todo[]                                  │
│  2. todosReducer return = number ❌ MISMATCH!                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Error Detection: Reducer Return Wrong Type

```
┌─────────────────────────────────────────────────────────────────┐
│      TYPESCRIPT CATCH REDUCER ERRORS!                           │
└─────────────────────────────────────────────────────────────────┘

CORRECT REDUCER:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  const todosReducer = (                                       │
│    state: Todo[] = [],                                          │
│    action: FetchTodosAction                                    │
│  ): Todo[] => {  ← Return Todo[]                                │
│    return action.payload;  // Todo[] ✅                         │
│  };                                                            │
│                                                                 │
│  combineReducers<StoreState>({                                 │
│    todos: todosReducer  // ✅ No error                          │
│  });                                                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


WRONG REDUCER (returns number):
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  const todosReducer = (                                       │
│    state: Todo[] = [],                                          │
│    action: FetchTodosAction                                    │
│  ): number => {  ← Return number (WRONG!)                       │
│    return 5;  // number ❌                                      │
│  };                                                            │
│                                                                 │
│  combineReducers<StoreState>({                                 │
│    todos: todosReducer                                          │
│  });                                                           │
│                                                                 │
│  ❌ TypeScript Error:                                          │
│  "Type '(state: Todo[], action: FetchTodosAction) => number'   │
│   is not assignable to type 'Reducer<Todo[], AnyAction>'       │
│   ...                                                          │
│   Type 'number' is not assignable to type 'Todo[]'"            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Living Documentation Concept

```
┌─────────────────────────────────────────────────────────────────┐
│      STORESTATE SEBAGAI LIVING DOCUMENTATION                    │
└─────────────────────────────────────────────────────────────────┘

UNTUK ENGINEER BARU:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  Engineer baru join project:                                    │
│  "Apa saja yang ada di Redux store?"                           │
│                                                                 │
│  Cukup lihat interface StoreState:                              │
│                                                                 │
│  interface StoreState {                                        │
│    todos: Todo[];          ← Ada todos, array of Todo          │
│    users: User[];          ← Ada users, array of User          │
│    posts: Post[];          ← Ada posts, array of Post          │
│  }                                                             │
│                                                                 │
│  "Oh, store saya punya todos, users, dan posts!"               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


SELALU UP-TO-DATE:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  Tambah reducer baru:                                           │
│                                                                 │
│  1. Tambah property ke interface:                               │
│     interface StoreState {                                      │
│       todos: Todo[];                                            │
│       products: Product[];  ← BARU!                            │
│     }                                                           │
│                                                                 │
│  2. Tambah reducer ke combineReducers:                          │
│     combineReducers<StoreState>({                              │
│       todos: todosReducer,                                      │
│       products: productsReducer  ← BARU!                       │
│     });                                                         │
│                                                                 │
│  Documentation otomatis ter-update! ✅                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Similarity dengan Dispatch Generic

```
┌─────────────────────────────────────────────────────────────────┐
│      DISPATCH GENERIC vs COMBINEREDUCERS GENERIC                 │
└─────────────────────────────────────────────────────────────────┘

DISPATCH GENERIC (video lalu):
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  dispatch<FetchTodosAction>({                                   │
│    type: ActionTypes.FETCH_TODOS,                              │
│    payload: response.data                                       │
│  });                                                           │
│                                                                 │
│  Validasi action object:                                        │
│  ✅ type harus ActionTypes.FETCH_TODOS                         │
│  ✅ payload harus Todo[]                                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


COMBINEREDUCERS GENERIC (video ini):
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  combineReducers<StoreState>({                                 │
│    todos: todosReducer                                          │
│  });                                                           │
│                                                                 │
│  Validasi reducer return types:                                 │
│  ✅ todosReducer harus return Todo[]                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

PATTERN YANG SAMA!
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  Generic function + Interface = Type validation                 │
│                                                                 │
│  dispatch<ActionInterface>() → Validasi action                  │
│  combineReducers<StateInterface>() → Validasi state             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 3.1 Import dan Tambah Reducer ke combineReducers

**Langkah 1: Import todosReducer**

**Di file: `src/reducers/index.ts`**
```typescript
import { combineReducers } from 'redux';
import { todosReducer } from './todosReducer';

export const reducers = combineReducers({
  todos: todosReducer
});
```

**Penjelasan:**
- Import `todosReducer` dari file terpisah
- Tambah ke `combineReducers` dengan key `todos`
- Key ini akan menjadi property di Redux state

**Hasil state structure:**
```typescript
{
  todos: Todo[]  // Hasil dari todosReducer
}
```

### 3.2 Membuat Interface StoreState

**Langkah 2: Definisikan interface untuk seluruh state**

**Di file: `src/reducers/index.ts`**
```typescript
import { combineReducers } from 'redux';
import { todosReducer } from './todosReducer';
import { Todo } from '../actions';  // Import Todo interface

// Interface untuk seluruh Redux state
interface StoreState {
  todos: Todo[];
}
```

**Penjelasan interface:**
- `StoreState` = Nama interface untuk entire Redux state
- `todos: Todo[]` = Property `todos` dengan tipe array of Todo
- Ini adalah blueprint untuk seluruh Redux store structure

**Kenapa perlu interface ini?**
1. **Type validation** - Validate reducer return types
2. **Documentation** - Living document untuk state structure
3. **Type safety** - Catch bugs di compile-time

### 3.3 Import Todo Interface

**Masalah yang mungkin muncul:**
```typescript
interface StoreState {
  todos: Todo[];  // ❌ Error: Cannot find name 'Todo'
}
```

**Solusi:**
```typescript
import { Todo } from '../actions';
//              ^^^^^
//              Pastikan export di actions/index.ts!

// Di actions/index.ts:
export interface Todo {
  id: number;
  title: string;
  completed: boolean;
}
```

### 3.4 Gunakan Interface sebagai Generic untuk combineReducers

**Langkah 3: Tambahkan generic type**

**Before (tanpa generic):**
```typescript
export const reducers = combineReducers({
  todos: todosReducer
});
// Tidak ada validasi
```

**After (dengan generic):**
```typescript
export const reducers = combineReducers<StoreState>({
  todos: todosReducer
});
//                               ^^^^^^^^^^^
//                               Generic type untuk validasi
```

**Penjelasan generic:**
- `combineReducers<StoreState>()` memberikan interface ke combineReducers
- TypeScript sekarang tahu expected state structure
- TypeScript validate bahwa reducer return types sesuai interface

### 3.5 Bagaimana Validation Bekerja?

**Yang dilakukan TypeScript:**

**1. Baca interface StoreState:**
```typescript
interface StoreState {
  todos: Todo[];  // Expected: todos harus Todo[]
}
```

**2. Cek todosReducer:**
```typescript
const todosReducer = (
  state: Todo[] = [],
  action: FetchTodosAction
): Todo[] => {  // Return type: Todo[]
  // ...
};
```

**3. Bandingkan:**
```typescript
StoreState.todos  →  Expect: Todo[]
todosReducer()    →  Actual: Todo[]
                    ✅ MATCH!
```

**4. Jika tidak match:**
```typescript
const todosReducer = (): number => {
  return 5;  // Return number
};

combineReducers<StoreState>({
  todos: todosReducer
});

// TypeScript Error:
// "Type 'number' is not assignable to type 'Todo[]'"
```

### 3.6 Error Detection Example

**Simulasi error di reducer:**

**Di file: `src/reducers/todosReducer.ts`**
```typescript
// INTENTIONALLY WRONG - untuk demo
export const todosReducer = (
  state: Todo[] = [],
  action: FetchTodosAction
): number => {  // ← Return number (salah!)
  // Comment out switch, return number
  // switch (action.type) {
  //   case ActionTypes.FETCH_TODOS:
  //     return action.payload;
  //   default:
  //     return state;
  // }

  return 5;  // ❌ Return number instead of Todo[]
};
```

**Hasil di `src/reducers/index.ts`:**
```typescript
combineReducers<StoreState>({
  todos: todosReducer
});

// ❌ TypeScript Error:
// Type '(state: Todo[], action: FetchTodosAction) => number'
// is not assignable to type 'Reducer<Todo[], AnyAction>'.
//
// Type 'number' is not assignable to type 'Todo[]'.
```

**Artinya:**
- TypeScript menangkap bug!
- Reducer mengembalikan tipe yang salah
- Error terlihat di compile-time, bukan runtime

### 3.7 Living Documentation Benefits

**Scenario: Engineer baru join project**

**Tanpa interface:**
```typescript
// Engineer baru harus baca:
// 1. Semua reducer files
// 2. reducers/index.ts
// 3. Menebak struktur state

// "Apa saja yang ada di Redux store?"
// "Apa tipe dari todos?"
// "Ada property lain?"
```

**Dengan interface:**
```typescript
interface StoreState {
  todos: Todo[];
  users: User[];
  posts: Post[];
}

// Engineer baru langsung paham:
// "Oh, store saya punya:
//  - todos (array of Todo)
//  - users (array of User)
//  - posts (array of Post)"
```

**Benefits:**
1. **Quick onboarding** - Engineer baru cepat paham
2. **Self-documenting** - Code menjelaskan dirinya sendiri
3. **Always up-to-date** - Interface harus sinkron dengan combineReducers
4. **Type checking** - Engineer dapat autocomplete di IDE

### 3.8 Update StoreState untuk Multiple Reducers

**Contoh dengan multiple reducers:**

```typescript
import { combineReducers } from 'redux';
import { todosReducer } from './todosReducer';
import { usersReducer } from './usersReducer';
import { postsReducer } from './postsReducer';
import { Todo, User, Post } from '../actions';

// Interface untuk SELURUH state
interface StoreState {
  todos: Todo[];
  users: User[];
  posts: Post[];
}

// Semua reducer divalidasi!
export const reducers = combineReducers<StoreState>({
  todos: todosReducer,   // ✅ Harus return Todo[]
  users: usersReducer,   // ✅ Harus return User[]
  posts: postsReducer    // ✅ Harus return Post[]
});
```

**Jika salah satu reducer salah:**
```typescript
const usersReducer = (): string => {
  return "wrong type";  // ❌ String instead of User[]
};

combineReducers<StoreState>({
  todos: todosReducer,
  users: usersReducer,  // ❌ Error di sini!
  posts: postsReducer
});
```

---

## 4. Bedah Kode & Implementasi

### 4.1 Complete File: src/reducers/index.ts (Final)

```typescript
import { combineReducers } from 'redux';
import { todosReducer } from './todosReducer';
import { Todo } from '../actions';

// Interface untuk entire Redux state
interface StoreState {
  todos: Todo[];
}

// Combine reducers dengan type validation
export const reducers = combineReducers<StoreState>({
  todos: todosReducer
});
```

**Breakdown:**

**1. Imports:**
```typescript
import { combineReducers } from 'redux';
import { todosReducer } from './todosReducer';
import { Todo } from '../actions';
```

**2. StoreState interface:**
```typescript
interface StoreState {
  todos: Todo[];
}
```
- Mendefinisikan structure Redux state
- `todos` property akan berisi array of Todo

**3. combineReducers dengan generic:**
```typescript
export const reducers = combineReducers<StoreState>({
  todos: todosReducer
});
```
- Generic `<StoreState>` memberikan type validation
- TypeScript cek bahwa `todosReducer` return `Todo[]`

### 4.2 Redux State Hasil combineReducers

**State structure yang dihasilkan:**

```typescript
// Setelah combineReducers:
store.getState();
// {
//   todos: Todo[]
// }

// Setelah fetchTodos action:
store.getState();
// {
//   todos: [
//     { id: 1, title: "...", completed: false },
//     { id: 2, title: "...", completed: false },
//     ...
//   ]
// }
```

**Access state di component:**
```typescript
// Di component (nanti):
const state = store.getState();
const todos = state.todos;  // Todo[]
```

### 4.3 Type Validation Flow

**Step-by-step validation:**

**1. Define expected state:**
```typescript
interface StoreState {
  todos: Todo[];  // Expect: array of Todo
}
```

**2. Provide actual reducer:**
```typescript
const todosReducer = (
  state: Todo[] = [],
  action: FetchTodosAction
): Todo[] => {  // Actual: returns Todo[]
  return action.payload;
};
```

**3. TypeScript compares:**
```typescript
combineReducers<StoreState>({
  todos: todosReducer
});

// TypeScript check:
// Expect: todos: Todo[]
// Actual: todosReducer returns Todo[]
// Result: ✅ MATCH!
```

**4. If mismatch:**
```typescript
const todosReducer = (): number => {
  return 5;
};

combineReducers<StoreState>({
  todos: todosReducer
});

// TypeScript check:
// Expect: todos: Todo[]
// Actual: todosReducer returns number
// Result: ❌ MISMATCH! Error shown
```

### 4.4 Menggunakan StoreState di Components (Preview)

**Contoh penggunaan nanti:**

```typescript
// Di component (future):
import { StoreState } from '../reducers';

interface AppProps {
  state: StoreState;
}

const App = (props: AppProps) => {
  const todos = props.state.todos;  // Todo[] ✅

  return (
    <div>
      {todos.map(todo => (
        <div key={todo.id}>{todo.title}</div>
      ))}
    </div>
  );
};
```

**Benefits:**
- Type safety untuk state access
- Autocomplete untuk state properties
- Documentation untuk component props

---

## 5. Referensi dari Context7: Redux State Typing

### 5.1 RootState dengan Redux Toolkit

```typescript
import { configureStore } from '@reduxjs/toolkit'

export const store = configureStore({
  reducer: {
    posts: postsReducer,
    comments: commentsReducer,
    users: usersReducer
  }
})

// Infer RootState dari store
export type AppStore = typeof store
export type RootState = ReturnType<AppStore['getState']>
// Inferred: {posts: PostsState, comments: CommentsState, users: UsersState}
```

**Perbandingan:**
- **Manual approach** (kita): Define `StoreState` interface secara manual
- **Redux Toolkit**: Infer `RootState` dari store otomatis
- Keduanya valid, manual lebih explicit

### 5.2 CombineReducers dengan RootState

```typescript
import { combineReducers, configureStore } from '@reduxjs/toolkit'
import userReducer from '../features/users/userSlice'

// Combine reducers
const rootReducer = combineReducers({
  user: userReducer
})

// Infer RootState
type RootState = ReturnType<typeof rootReducer>

export const setupStore = (preloadedState?: Partial<RootState>) => {
  return configureStore({
    reducer: rootReducer,
    preloadedState
  })
}
```

### 5.3 Type Inference untuk Store dan Dispatch

```typescript
export const store = configureStore({
  reducer: {
    counter: counterReducer
  }
})

// Infer types
export type AppStore = typeof store
export type RootState = ReturnType<AppStore['getState']>
export type AppDispatch = AppStore['dispatch']
```

**Catatan:**
- Redux Toolkit menggunakan `typeof` untuk infer types
- Kita menggunakan manual interface untuk lebih control

---

## 6. Best Practices

### ✅ DO's (Lakukan)

**1. Buat interface untuk entire state:**
```typescript
interface StoreState {
  todos: Todo[];
  users: User[];
  posts: Post[];
}
```

**2. Gunakan generic untuk combineReducers:**
```typescript
combineReducers<StoreState>({ ... })
```

**3. Import semua tipe yang diperlukan:**
```typescript
import { Todo } from '../actions';
```

**4. Export StoreState untuk reuse:**
```typescript
export interface StoreState {
  todos: Todo[];
}
```

**5. Sinkronkan interface dengan combineReducers:**
```typescript
interface StoreState {
  todos: Todo[];
  users: User[];  // ← Tambah ini
}

export const reducers = combineReducers<StoreState>({
  todos: todosReducer,
  users: usersReducer  // ← Dan ini
});
```

### ❌ DON'Ts (Hindari)

**1. Jangan lupa export interface:**
```typescript
// ❌ Wrong:
interface StoreState {
  todos: Todo[];
}

// ✅ Correct:
export interface StoreState {
  todos: Todo[];
}
```

**2. Jangan lupa import:**
```typescript
// ❌ Wrong:
interface StoreState {
  todos: Todo[];  // Cannot find name 'Todo'
}

// ✅ Correct:
import { Todo } from '../actions';
interface StoreState {
  todos: Todo[];
}
```

**3. Jangan sinkronisasi salah:**
```typescript
// ❌ Wrong:
interface StoreState {
  todos: Todo[];
  users: User[];
}

export const reducers = combineReducers<StoreState>({
  todos: todosReducer,
  // users lupa!
});

// ✅ Correct:
interface StoreState {
  todos: Todo[];
  users: User[];
}

export const reducers = combineReducers<StoreState>({
  todos: todosReducer,
  users: usersReducer
});
```

---

## 7. Comparison: With vs Without Generic

### Tanpa Generic combineReducers

```typescript
// No type validation
export const reducers = combineReducers({
  todos: todosReducer
});

// Problem:
const todosReducer = (): number => {
  return 5;  // ❌ No error! Runtime bug
};

combineReducers({
  todos: todosReducer  // Silently accepts wrong type
});
```

### Dengan Generic combineReducers

```typescript
// With type validation
interface StoreState {
  todos: Todo[];
}

export const reducers = combineReducers<StoreState>({
  todos: todosReducer
});

// TypeScript catches error:
const todosReducer = (): number => {
  return 5;
};

combineReducers<StoreState>({
  todos: todosReducer
  // ❌ Error: Type 'number' is not assignable to type 'Todo[]'
});
```

---

## 8. Troubleshooting

### Error 1: Cannot find name 'Todo'

**Problem:**
```typescript
interface StoreState {
  todos: Todo[];  // Error: Cannot find name 'Todo'
}
```

**Solution:**
```typescript
// Import Todo interface
import { Todo } from '../actions';

// Pastikan export di actions/index.ts:
export interface Todo {
  id: number;
  title: string;
  completed: boolean;
}
```

### Error 2: Type is not assignable

**Problem:**
```typescript
combineReducers<StoreState>({
  todos: todosReducer
});

// Error: Type 'number' is not assignable to type 'Todo[]'
```

**Solution:**
```typescript
// Pastikan reducer return type sesuai:
const todosReducer = (
  state: Todo[] = [],
  action: FetchTodosAction
): Todo[] => {  // ← Harus Todo[]
  return action.payload;  // ← Harus Todo[]
};
```

### Error 3: Property does not exist

**Problem:**
```typescript
interface StoreState {
  todos: Todo[];
}

combineReducers<StoreState>({
  todos: todosReducer,
  users: usersReducer  // Error: Property 'users' does not exist
});
```

**Solution:**
```typescript
// Tambah property ke interface:
interface StoreState {
  todos: Todo[];
  users: User[];  // ← Tambah ini
}
```

---

## 9. Summary Checklist

Setelah video ini, Anda harus punya:

- [ ] ✅ `todosReducer` di-import ke `reducers/index.ts`
- [ ] ✅ `todosReducer` ditambahkan ke `combineReducers`
- [ ] ✅ Interface `StoreState` dibuat
- [ ] ✅ `StoreState` mendefinisikan `todos: Todo[]`
- [ ] ✅ `Todo` interface di-import
- [ ] ✅ `combineReducers<StoreState>()` menggunakan generic
- [ ] ✅ TypeScript memvalidasi reducer return types
- [ ] ✅ `StoreState` berfungsi sebagai living documentation
- [ ] ✅ Error detection jika reducer return wrong type

**Kode final (`src/reducers/index.ts`):**
```typescript
import { combineReducers } from 'redux';
import { todosReducer } from './todosReducer';
import { Todo } from '../actions';

// Interface untuk entire Redux state
interface StoreState {
  todos: Todo[];
}

// Combine reducers dengan type validation
export const reducers = combineReducers<StoreState>({
  todos: todosReducer
});
```

**Progress:**
- [x] Action creator dengan full type safety ✅
- [x] Reducer dengan type annotations ✅
- [x] Combine reducers dengan StoreState interface ✅
- [ ] Connect reducer ke App component (next video)
- [ ] Fetch dan display todos di UI (future videos)

**Next Steps:**
Di video berikutnya, kita akan menghubungkan Redux store ke App component dan menampilkan data todos di UI! 🎯

---

## 10. Quick Reference

**CombineReducers dengan generic:**
```typescript
interface StoreState {
  todos: Todo[];
}

export const reducers = combineReducers<StoreState>({
  todos: todosReducer
});
```

**Multiple reducers:**
```typescript
interface StoreState {
  todos: Todo[];
  users: User[];
  posts: Post[];
}

export const reducers = combineReducers<StoreState>({
  todos: todosReducer,
  users: usersReducer,
  posts: postsReducer
});
```

**Redux state structure:**
```typescript
store.getState();
// {
//   todos: Todo[],
//   users: User[],
//   posts: Post[]
// }
```

**Import pattern:**
```typescript
import { combineReducers } from 'redux';
import { todosReducer } from './todosReducer';
import { Todo } from '../actions';
```
