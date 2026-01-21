# Union Types dan Action Type Alias untuk Reducer

## 1. Inti Pembahasan (TL;DR)

Video ini menyelesaikan masalah **"type lying"** dari video sebelumnya dengan menggunakan **union types** untuk action parameter di reducer. Sebelumnya `action: FetchTodosAction` (salah karena action bisa juga DeleteTodoAction), sekarang `action: FetchTodosAction | DeleteTodoAction` (benar!). Tapi instruktur menunjukkan pendekatan yang lebih elegant: buat **type alias `Action`** di `types.ts` yang menggabungkan semua action types: `type Action = FetchTodosAction | DeleteTodoAction;`. Dengan pendekatan ini, reducer cukup menggunakan `action: Action` dan saat menambah action baru, cukup update type alias di satu tempat saja.

---

## 2. Visualisasi Konsep (Type System)

### Union Types untuk Action Parameter

```
┌─────────────────────────────────────────────────────────────────┐
│      UNION TYPES UNTUK MULTIPLE ACTIONS                          │
└─────────────────────────────────────────────────────────────────┘

PROBLEM: Action hanya bisa satu type
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  const todosReducer = (                                       │
│    state: Todo[] = [],                                          │
│    action: FetchTodosAction  ← Hanya ini!                      │
│  ): Todo[] => {                                                 │
│    switch (action.type) {                                      │
│      case ActionTypes.FETCH_TODOS:  // ✅ OK                   │
│        return action.payload;                                   │
│      case ActionTypes.DELETE_TODO:  // ❌ Error!               │
│        // Type 'ActionTypes.DELETE_TODO' not assignable...     │
│    }                                                           │
│  };                                                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


SOLUTION 1: Inline Union Type
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  const todosReducer = (                                       │
│    state: Todo[] = [],                                          │
│    action: FetchTodosAction | DeleteTodoAction  ← Union!       │
│  ): Todo[] => {                                                 │
│    switch (action.type) {                                      │
│      case ActionTypes.FETCH_TODOS:  // ✅ OK                   │
│        return action.payload;                                   │
│      case ActionTypes.DELETE_TODO:  // ✅ OK                   │
│        return state.filter(t => t.id !== action.payload);        │
│    }                                                           │
│  };                                                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Type Alias untuk Better Scalability

```
┌─────────────────────────────────────────────────────────────────┐
│      TYPE ALIAS PATTERN                                         │
└─────────────────────────────────────────────────────────────────┘

PROBLEM DENGAN INLINE UNION:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  action: FetchTodosAction | DeleteTodoAction | EditTodoAction | │
│         CreateTodoAction | ToggleTodoAction | ...              │
│                                                                 │
│  → Line terlalu panjang                                         │
│  → Sulit maintain                                              │
│  → Harus update di setiap reducer                                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


SOLUTION: TYPE ALIAS
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  // Di types.ts:                                                │
│  type Action =                                                 │
│    | FetchTodosAction                                          │
│    | DeleteTodoAction;                                         │
│                                                                 │
│  // Di reducer:                                                 │
│  const todosReducer = (                                       │
│    state: Todo[] = [],                                          │
│    action: Action  ← Type alias!                               │
│  ): Todo[] => { ... };                                          │
│                                                                 │
│  ✅ Short & clean                                              │
│  ✅ Single source of truth                                      │
│  ✅ Easy to extend                                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Type Alias Location & Benefits

```
┌─────────────────────────────────────────────────────────────────┐
│      TYPE ALIAS DI TYPES.TS                                     │
└─────────────────────────────────────────────────────────────────┘

CENTRAL DEFINITION:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  // types.ts                                                    │
│  import { FetchTodosAction, DeleteTodoAction } from './todos'; │
│                                                                 │
│  export enum ActionTypes { ... }                               │
│                                                                 │
│  // Type alias untuk semua actions                             │
│  export type Action =                                          │
│    | FetchTodosAction                                          │
│    | DeleteTodoAction;                                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


USAGE DI REDUCER:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  // reducers/todosReducer.ts                                   │
│  import { Action } from '../actions/types';                    │
│                                                                 │
│  const todosReducer = (                                       │
│    state: Todo[] = [],                                          │
│    action: Action  // Single type alias!                       │
│  ): Todo[] => {                                                 │
│    // ...                                                      │
│  };                                                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


ADD NEW ACTION:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  // types.ts                                                    │
│  export type Action =                                          │
│    | FetchTodosAction                                          │
│    | DeleteTodoAction                                          │
│    | EditTodoAction;    ← Tambah di sini!                     │
│                                                                 │
│  // Semua reducer otomatis update!                             │
│  // Tidak perlu ubah setiap reducer                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### TypeScript Type Narrowing di Switch

```
┌─────────────────────────────────────────────────────────────────┐
│      TYPE NARROWING DENGAN SWITCH                                │
└─────────────────────────────────────────────────────────────────┘

CONCEPT:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  TypeScript gunakan switch case untuk:                           │
│  1. Determine actual type dari union                            │
│  2. Provide type narrowing di setiap case                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


CONCRETE EXAMPLE:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  const todosReducer = (                                       │
│    state: Todo[] = [],                                          │
│    action: Action  // Union type                                │
│  ): Todo[] => {                                                 │
│    switch (action.type) {                                      │
│      case ActionTypes.FETCH_TODOS:                            │
│        // TypeScript tahu:                                     │
│        // action adalah FetchTodosAction                        │
│        return action.payload;  // Todo[] ✅                     │
│                                                                 │
│      case ActionTypes.DELETE_TODO:                            │
│        // TypeScript tahu:                                     │
│        // action adalah DeleteTodoAction                        │
│        return state.filter(t => t.id !== action.payload);       │
│        //           ^^^^^^^^^^^^^                               │
│        //           number ✅                                    │
│    }                                                           │
│  };                                                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 3.1 Masalah: Single Action Type di Reducer

**Sebelum (belum diperbaiki):**
```typescript
import { FetchTodosAction } from '../actions';

const todosReducer = (
  state: Todo[] = [],
  action: FetchTodosAction  // Hanya satu type!
): Todo[] => {
  switch (action.type) {
    case ActionTypes.FETCH_TODOS:
      return action.payload;

    case ActionTypes.DELETE_TODO:
      // ❌ Error: TypeScript tidak tahu action ini ada!
      return state.filter(t => t.id !== action.payload);
  }
};
```

**Masalah:**
- TypeScript hanya tahu `FetchTodosAction`
- Case `DELETE_TODO` menyebabkan error
- "Type lying" yang dibahas di video sebelumnya

### 3.2 Solusi 1: Inline Union Type

**Tambahkan union type:**
```typescript
import { FetchTodosAction, DeleteTodoAction } from '../actions';

const todosReducer = (
  state: Todo[] = [],
  action: FetchTodosAction | DeleteTodoAction  // Union!
): Todo[] => {
  switch (action.type) {
    case ActionTypes.FETCH_TODOS:
      return action.payload;

    case ActionTypes.DELETE_TODO:
      // ✅ Sekarang TypeScript tahu!
      return state.filter(t => t.id !== action.payload);
  }
};
```

**Penjelasan union type:**
```typescript
action: FetchTodosAction | DeleteTodoAction
//        ^^^^^^^^^^^^^^^^^ ^^^^^^^^^^^^^^^^
//        Bisa salah satu dari kedua type ini
```

**Type narrowing:**
```typescript
switch (action.type) {
  case ActionTypes.FETCH_TODOS:
    // TypeScript narrow ke: FetchTodosAction
    action.payload  // Todo[]

  case ActionTypes.DELETE_TODO:
    // TypeScript narrow ke: DeleteTodoAction
    action.payload  // number
}
```

### 3.3 Masalah dengan Inline Union

**Scalability issue:**
```typescript
// Dengan banyak actions:
action: FetchTodosAction | DeleteTodoAction | EditTodoAction | CreateTodoAction | ToggleTodoAction | ...
//        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
//        LINE TERLALU PANJANG!
```

**Problems:**
1. Line terlalu panjang → hard to read
2. Harus update di setiap reducer
3. Code duplication

### 3.4 Solusi 2: Type Alias

**Buat type alias di `types.ts`:**

**Di file: `src/actions/types.ts`**
```typescript
import { FetchTodosAction, DeleteTodoAction } from './todos';

export enum ActionTypes {
  FETCH_TODOS,
  DELETE_TODO
}

// Type alias untuk semua actions
export type Action =
  | FetchTodosAction
  | DeleteTodoAction;
```

**Penjelasan:**
- `type Action` = Type alias
- Union dari semua action types
- Single source of truth

**Update reducer:**
```typescript
import { Action } from '../actions/types';

const todosReducer = (
  state: Todo[] = [],
  action: Action  // Type alias!
): Todo[] => {
  switch (action.type) {
    case ActionTypes.FETCH_TODOS:
      return action.payload;

    case ActionTypes.DELETE_TODO:
      return state.filter(t => t.id !== action.payload);
  }
};
```

### 3.5 Menambah Action Baru

**Contoh: Tambah `EditTodoAction`:**

**1. Buat interface:**
```typescript
// actions/todos.ts
export interface EditTodoAction {
  type: ActionTypes.EDIT_TODO;
  payload: { id: number; title: string };
}
```

**2. Update type alias:**
```typescript
// actions/types.ts
import { FetchTodosAction, DeleteTodoAction, EditTodoAction } from './todos';

export type Action =
  | FetchTodosAction
  | DeleteTodoAction
  | EditTodoAction;  // Tambah di sini!
```

**3. Update reducer:**
```typescript
// reducers/todosReducer.ts
const todosReducer = (
  state: Todo[] = [],
  action: Action  // Otomatis updated!
): Todo[] => {
  switch (action.type) {
    case ActionTypes.FETCH_TODOS:
      return action.payload;

    case ActionTypes.DELETE_TODO:
      return state.filter(t => t.id !== action.payload);

    case ActionTypes.EDIT_TODO:  // Bisa langsung pakai!
      return state.map(t =>
        t.id === action.payload.id
          ? { ...t, title: action.payload.title }
          : t
      );
  }
};
```

**Benefits:**
- Tambah action di satu tempat (types.ts)
- Semua reducer otomatis aware
- Tidak perlu update setiap reducer

---

## 4. Bedah Kode & Implementasi

### 4.1 Update File: src/actions/types.ts

```typescript
import { FetchTodosAction, DeleteTodoAction } from './todos';

export enum ActionTypes {
  FETCH_TODOS,
  DELETE_TODO
}

// Type alias untuk semua actions
export type Action =
  | FetchTodosAction
  | DeleteTodoAction;
```

### 4.2 Update File: src/reducers/todosReducer.ts

```typescript
import { Todo } from '../actions/todos';
import { Action, ActionTypes } from '../actions/types';

const todosReducer = (
  state: Todo[] = [],
  action: Action
): Todo[] => {
  switch (action.type) {
    case ActionTypes.FETCH_TODOS:
      return action.payload;

    case ActionTypes.DELETE_TODO:
      return state.filter(t => t.id !== action.payload);

    default:
      return state;
  }
};
```

**Penjelasan type narrowing:**

**Case FETCH_TODOS:**
```typescript
case ActionTypes.FETCH_TODOS:
  return action.payload;  // Todo[]
```
- TypeScript tahu action adalah `FetchTodosAction`
- `action.payload` adalah `Todo[]`

**Case DELETE_TODO:**
```typescript
case ActionTypes.DELETE_TODO:
  return state.filter(t => t.id !== action.payload);
  //                        ^^^^^^^^^^^^^
  //                        number (ID)
```
- TypeScript tahu action adalah `DeleteTodoAction`
- `action.payload` adalah `number`

### 4.3 Complete Flow: Type Narrowing

**Step-by-step:**

**1. Action dikirim:**
```typescript
dispatch(deleteTodo(1));
// → { type: 1 (DELETE_TODO), payload: 1 }
```

**2. Reducer menerima:**
```typescript
const todosReducer = (
  state: Todo[] = [],
  action: Action  // Union type
): Todo[] => {
```

**3. Switch check:**
```typescript
switch (action.type) {
  case ActionTypes.FETCH_TODOS:  // 0
    // Tidak match
  case ActionTypes.DELETE_TODO: // 1 ✓ MATCH!
```

**4. Type narrowing:**
```typescript
case ActionTypes.DELETE_TODO:
  // TypeScript sekarang tahu:
  // action: DeleteTodoAction (bukan lagi Action union)
  // action.payload: number

  return state.filter(t => t.id !== action.payload);
  //                                  ^^^^^^^^^^^
  //                                  number ✅
```

---

## 5. Best Practices

### ✅ DO's (Lakukan)

**1. Gunakan type alias untuk action unions:**
```typescript
export type Action =
  | FetchTodosAction
  | DeleteTodoAction;
```

**2. Definisikan di types.ts:**
```typescript
// types.ts
export type Action = ...
```

**3. Import di reducers:**
```typescript
import { Action } from '../actions/types';
```

**4. Gunakan di reducer parameter:**
```typescript
action: Action
```

**5. Tambah action baru ke type alias:**
```typescript
export type Action =
  | FetchTodosAction
  | DeleteTodoAction
  | EditTodoAction;  // Tambah di sini
```

### ❌ DON'Ts (Hindari)

**1. Jangan gunakan inline union (terlalu panjang):**
```typescript
// ❌ Wrong:
action: FetchTodosAction | DeleteTodoAction | EditTodoAction | CreateTodoAction | ...

// ✅ Correct:
action: Action
```

**2. Jangan lupa import action interfaces:**
```typescript
// ❌ Wrong:
// types.ts tanpa import

// ✅ Correct:
import { FetchTodosAction, DeleteTodoAction } from './todos';
```

**3. Jangan lupa export type alias:**
```typescript
// ❌ Wrong:
type Action = ...

// ✅ Correct:
export type Action = ...
```

---

## 6. Comparison: Inline Union vs Type Alias

### Inline Union Type

```typescript
const todosReducer = (
  state: Todo[] = [],
  action: FetchTodosAction | DeleteTodoAction | EditTodoAction | CreateTodoAction
): Todo[] => { };
```

**Cons:**
- Line terlalu panjang
- Duplication di setiap reducer
- Sulit maintain

### Type Alias

```typescript
// types.ts
export type Action =
  | FetchTodosAction
  | DeleteTodoAction
  | EditTodoAction
  | CreateTodoAction;

// reducer
const todosReducer = (
  state: Todo[] = [],
  action: Action
): Todo[] => { };
```

**Pros:**
- Short & clean
- Single source of truth
- Easy to extend

---

## 7. Troubleshooting

### Error 1: Property does not exist

**Problem:**
```typescript
case ActionTypes.DELETE_TODO:
  return state.filter(t => t.id !== action.payload);
  // Error: Property 'payload' does not exist on type 'FetchTodosAction'
```

**Solution:**
```typescript
// Pastikan union type sudah termasuk DeleteTodoAction:
export type Action =
  | FetchTodosAction
  | DeleteTodoAction;  // ← Pastikan ini ada
```

### Error 2: Cannot find name 'Action'

**Problem:**
```typescript
action: Action
// Error: Cannot find name 'Action'
```

**Solution:**
```typescript
// Import Action dari types:
import { Action } from '../actions/types';
```

### Error 3: Type is not assignable

**Problem:**
```typescript
export type Action =
  | FetchTodosAction
  | DeleteTodoAction;

const reducer = (state, action: FetchTodosAction) => { };
// Error: Type 'FetchTodosAction' is not assignable to type 'Action'
```

**Solution:**
```typescript
// Gunakan Action, bukan specific type:
const reducer = (state, action: Action) => { };
```

---

## 8. Summary Checklist

Setelah video ini, Anda harus punya:

- [ ] ✅ `FetchTodosAction` dan `DeleteTodoAction` di-import ke types.ts
- [ ] ✅ Type alias `Action` dibuat
- [ ] ✅ Union dari semua action types
- [ ] ✅ Type alias di-export
- [ ] ✅ `Action` di-import ke reducer
- [ ] ✅ Reducer parameter menggunakan `action: Action`
- [ ] ✅ Type narrowing bekerja dengan switch
- [ ] ✅ Bisa tambah action baru dengan update type alias saja

**Kode saat ini (`src/actions/types.ts`):**
```typescript
import { FetchTodosAction, DeleteTodoAction } from './todos';

export enum ActionTypes {
  FETCH_TODOS,
  DELETE_TODO
}

export type Action =
  | FetchTodosAction
  | DeleteTodoAction;
```

**Kode saat ini (`src/reducers/todosReducer.ts`):**
```typescript
import { Todo } from '../actions/todos';
import { Action, ActionTypes } from '../actions/types';

const todosReducer = (
  state: Todo[] = [],
  action: Action
): Todo[] => {
  switch (action.type) {
    case ActionTypes.FETCH_TODOS:
      return action.payload;

    case ActionTypes.DELETE_TODO:
      return state.filter(t => t.id !== action.payload);

    default:
      return state;
  }
};
```

**Progress:**
- [x] Type alias Action ✅
- [x] Reducer dengan union type ✅
- [x] Type narrowing dengan switch ✅
- [ ] Implement DELETE_TODO logic (next video)
- [ ] Connect deleteTodo ke component (future)

**Next Steps:**
Di video berikutnya, kita akan mengimplementasikan logic untuk DELETE_TODO case di reducer! 🎯

---

## 9. Quick Reference

**Type alias pattern:**
```typescript
// types.ts
export type Action =
  | FetchTodosAction
  | DeleteTodoAction;
```

**Usage di reducer:**
```typescript
import { Action } from '../actions/types';

const reducer = (state, action: Action) => {
  switch (action.type) {
    case ActionTypes.FETCH_TODOS:
      // action: FetchTodosAction
    case ActionTypes.DELETE_TODO:
      // action: DeleteTodoAction
  }
};
```

**Add new action:**
```typescript
export type Action =
  | FetchTodosAction
  | DeleteTodoAction
  | EditTodoAction;  // Tambah di sini saja!
```
