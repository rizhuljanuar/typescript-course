# Setup Redux Store dan TypeScript

## 1. Inti Pembahasan (TL;DR)

Section ini memulai pembangunan aplikasi nyata dengan mengintegrasikan **Redux** ke dalam React + TypeScript. **PENTING:** Anda akan melihat `createStore` dengan **strikethrough/garis coret** di code editor - ini **bukan deprecation sebenarnya** dan **bisa diabaikan**. Strikethrough hanya untuk mendorong penggunaan Redux Toolkit, tapi course ini sengaja menggunakan **plain Redux** tanpa abstraksi untuk memahami fundamental. Kita akan membuat store, mendefinisikan actions dan reducers dengan TypeScript types.

---

## 2. Visualisasi Konsep

### Redux Architecture dengan TypeScript

```
┌─────────────────────────────────────────────────────────────────┐
│                    REDUX ARCHITECTURE                           │
└─────────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│  1. TYPES & INTERFACES (TypeScript Layer)                      │
│                                                                 │
│  ├── Interface untuk State                                      │
│  ├── Interface untuk Actions                                    │
│  └── Type Definitions untuk semua data                         │
└─────────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│  2. ACTION CREATORS (Typed Functions)                          │
│                                                                 │
│  export const fetchTodosRequest = (): FetchTodosAction => ({   │
│    type: FETCH_TODOS_REQUEST                                   │
│  });                                                           │
│                                                                 │
│  export const fetchTodosSuccess = (todos: Todo[]):             │
│    FetchTodosSuccessAction => ({                               │
│      type: FETCH_TODOS_SUCCESS,                                │
│      payload: todos                                             │
│    });                                                         │
└─────────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│  3. REDUCERS (Typed State Management)                          │
│                                                                 │
│  const reducer = (                                               │
│    state: State = initialState,                                │
│    action: Action                                               │
│  ): State => {                                                 │
│    switch (action.type) {                                      │
│      case FETCH_TODOS_SUCCESS:                                 │
│        return { ...state, data: action.payload };              │
│    }                                                           │
│  };                                                            │
└─────────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│  4. STORE CONFIGURATION                                        │
│                                                                 │
│  const store = createStore<State, Action>(                     │
│    reducer,                                                     │
│    initialState                                                │
│  );                                                            │
└─────────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│  5. REACT INTEGRATION                                           │
│                                                                 │
│  <Provider store={store}>                                      │
│    <App />                                                     │
│  </Provider>                                                   │
└─────────────────────────────────────────────────────────────────┘
```

### TypeScript Type Flow dalam Redux

```
┌─────────────────────────────────────────────────────────────┐
│         TYPE DEFINITIONS (The Foundation)                   │
│                                                             │
│  // Todo Interface                                          │
│  interface Todo {                                           │
│    id: number;                                              │
│    title: string;                                           │
│    completed: boolean;                                      │
│  }                                                          │
│                                                             │
│  // State Interface                                         │
│  interface AppState {                                        │
│    todos: Todo[];                                           │
│    isLoading: boolean;                                      │
│  }                                                          │
└─────────────────────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────────────────────┐
│         ACTIONS (Typed Action Objects)                      │
│                                                             │
│  // Action Interfaces                                       │
│  interface FetchTodosSuccessAction {                        │
│    type: 'FETCH_TODOS_SUCCESS';                            │
│    payload: Todo[];  ← Todo[] dari interface di atas       │
│  }                                                          │
│                                                             │
│  // Union Type                                             │
│  type AppAction =                                           │
│    | FetchTodosSuccessAction                               │
│    | DeleteTodoAction;                                     │
└─────────────────────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────────────────────┐
│         REDUCER (State Update Logic)                        │
│                                                             │
│  const reducer = (                                           │
│    state: AppState = initialState,  ← State type            │
│    action: AppAction              ← Action type             │
│  ): AppState => {                                            │
│    switch (action.type) {                                  │
│      case 'FETCH_TODOS_SUCCESS':                           │
│        // TypeScript tahu action.payload adalah Todo[]     │
│        return { ...state, todos: action.payload };          │
│    }                                                       │
│  }                                                         │
└─────────────────────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────────────────────┐
│         STORE (Type-safe Container)                         │
│                                                             │
│  const store = createStore<AppState, AppAction>(           │
│    reducer,                                                 │
│    initialState                                            │
│  );                                                        │
│              ↑           ↑                                  │
│           State      Action                               │
└─────────────────────────────────────────────────────────────┘
```

### Peringatan createStore Strikethrough

```
┌─────────────────────────────────────────────────────────────┐
│   PERINGATAN: createStore dengan Strikethrough              │
└─────────────────────────────────────────────────────────────┘

import { createStore } from 'redux';

const store = createStore̶(reducer, initialState);
                        ^^^^
                    Strikethrough muncul di sini

APA ARTINYA?
─────────────────────────────────────────────────────────────┐
❌ BUKAN: Function deprecated / akan dihapus
✅ ADALAH: Encouragement untuk pakai Redux Toolkit

MENGAPA STRIKETHROUGH?
─────────────────────────────────────────────────────────────┐
• Redux team mendorong Redux Toolkit
• Redux Toolkit punya configureStore() yang lebih modern
• Tapi createStore MASIH WORKS 100%
• Tidak ada effect pada functionality

APA YANG HARUS DILAKUKAN?
─────────────────────────────────────────────────────────────┐
✅ IGNORE strikethrough - lanjut pakai createStore
✅ Course ini sengaja pakai plain Redux
✅ Untuk belajar fundamental tanpa abstraksi

INFO PENTING:
─────────────────────────────────────────────────────────────┐
• Ini bukan real deprecation
• Tidak akan break code Anda
• Hanya visual encouragement dari Redux team
• Fokus pada belajar TypeScript + Redux integration
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 3.1 Project Structure untuk Redux + TypeScript

```
src/
├── redux/
│   ├── store.ts          # Store configuration
│   ├── reducers.ts       # Root reducer
│   ├── actions.ts        # Action creators
│   └── actionTypes.ts    # Action type constants
├── types/
│   └── index.ts          # TypeScript interfaces
├── components/
│   └── App.tsx           # React components
└── index.tsx             # Entry point
```

### 3.2 Kenapa Plain Redux Bukan Redux Toolkit?

**Keputusan Instruktur:**
- Course ini sengaja menggunakan **plain Redux**
- Tujuan: memahami **fundamental** tanpa abstraksi
- Redux Toolkit adalah abstraction layer
- Dengan memahami plain Redux, Anda bisa:
  - Memahami apa yang terjadi di bawah hood
  - Lebih mudah transisi ke Redux Toolkit nanti
  - Memahami TypeScript integration lebih dalam

### 3.3 createStore dengan TypeScript

**Basic Syntax:**
```typescript
import { createStore } from 'redux';
import { reducer, initialState } from './reducers';

// createStore dengan generics
const store = createStore<State, Action>(
  reducer,
  initialState
);
```

**Generic Parameters:**
- **Pertama (`State`)**: Tipe data state di store
- **Kedua (`Action`)**: Tipe data actions yang bisa di-dispatch

**Tanpa TypeScript:**
```typescript
// JavaScript - tanpa type safety
const store = createStore(reducer, initialState);
```

**Dengan TypeScript:**
```typescript
// TypeScript - full type safety
interface AppState {
  todos: Todo[];
  isLoading: boolean;
}

interface AppAction {
  type: string;
  payload?: any;
}

const store = createStore<AppState, AppAction>(
  reducer,
  initialState
);
```

### 3.4 Type Definitions: Interfaces

**Step 1: Define Data Interface**
```typescript
// types/index.ts

// Todo item
export interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

// Application State
export interface AppState {
  data: Todo[];
  isLoading: boolean;
  error: string | null;
}
```

**Step 2: Define Action Interfaces**
```typescript
// redux/actions.ts

import { Todo } from '../types';

// Action interfaces
export interface FetchTodosRequestAction {
  type: 'FETCH_TODOS_REQUEST';
}

export interface FetchTodosSuccessAction {
  type: 'FETCH_TODOS_SUCCESS';
  payload: Todo[];
}

export interface DeleteTodoAction {
  type: 'DELETE_TODO';
  payload: number; // todo ID
}

// Union type untuk semua actions
export type AppAction =
  | FetchTodosRequestAction
  | FetchTodosSuccessAction
  | DeleteTodoAction;
```

**Step 3: Action Creators**
```typescript
// redux/actions.ts (continued)

export const fetchTodosRequest = (): FetchTodosRequestAction => ({
  type: 'FETCH_TODOS_REQUEST'
});

export const fetchTodosSuccess = (todos: Todo[]): FetchTodosSuccessAction => ({
  type: 'FETCH_TODOS_SUCCESS',
  payload: todos
});

export const deleteTodo = (id: number): DeleteTodoAction => ({
  type: 'DELETE_TODO',
  payload: id
});
```

### 3.5 Reducer dengan TypeScript

**Complete Reducer:**
```typescript
// redux/reducers.ts

import { AppState, Todo } from '../types';
import { AppAction, FetchTodosSuccessAction, DeleteTodoAction } from './actions';

// Initial state
const initialState: AppState = {
  data: [],
  isLoading: false,
  error: null
};

// Reducer function
export const reducer = (
  state: AppState = initialState,
  action: AppAction
): AppState => {
  switch (action.type) {
    case 'FETCH_TODOS_REQUEST':
      return {
        ...state,
        isLoading: true
      };

    case 'FETCH_TODOS_SUCCESS':
      // TypeScript tahu action adalah FetchTodosSuccessAction
      // dan action.payload adalah Todo[]
      return {
        ...state,
        isLoading: false,
        data: action.payload,
        error: null
      };

    case 'DELETE_TODO':
      // TypeScript tahu action adalah DeleteTodoAction
      // dan action.payload adalah number (ID)
      return {
        ...state,
        data: state.data.filter((todo: Todo) => todo.id !== action.payload)
      };

    default:
      return state;
  }
};
```

### 3.6 Store Configuration

**Final Store Setup:**
```typescript
// redux/store.ts

import { createStore } from 'redux';
import { reducer, initialState } from './reducers';
import { AppState, AppAction } from './types';

// ✅ Strikethrough bisa diabaikan!
const store = createStore<AppState, AppAction>(
  reducer,
  initialState
);

export default store;
```

---

## 4. Bedah Kode Lengkap

### 4.1 Complete Setup Example

**File: types/index.ts**
```typescript
// Data interface untuk Todo
export interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

// Application state interface
export interface AppState {
  data: Todo[];
  isLoading: boolean;
  error: string | null;
}
```

**File: redux/actionTypes.ts**
```typescript
// Action type constants
export const FETCH_TODOS_REQUEST = 'FETCH_TODOS_REQUEST';
export const FETCH_TODOS_SUCCESS = 'FETCH_TODOS_SUCCESS';
export const DELETE_TODO = 'DELETE_TODO';
```

**File: redux/actions.ts**
```typescript
import { Todo } from '../types';
import {
  FETCH_TODOS_REQUEST,
  FETCH_TODOS_SUCCESS,
  DELETE_TODO
} from './actionTypes';

// Action interfaces
export interface FetchTodosRequestAction {
  type: typeof FETCH_TODOS_REQUEST;
}

export interface FetchTodosSuccessAction {
  type: typeof FETCH_TODOS_SUCCESS;
  payload: Todo[];
}

export interface DeleteTodoAction {
  type: typeof DELETE_TODO;
  payload: number;
}

// Union type
export type AppAction =
  | FetchTodosRequestAction
  | FetchTodosSuccessAction
  | DeleteTodoAction;

// Action creators
export const fetchTodosRequest = (): FetchTodosRequestAction => ({
  type: FETCH_TODOS_REQUEST
});

export const fetchTodosSuccess = (todos: Todo[]): FetchTodosSuccessAction => ({
  type: FETCH_TODOS_SUCCESS,
  payload: todos
});

export const deleteTodo = (id: number): DeleteTodoAction => ({
  type: DELETE_TODO,
  payload: id
});
```

**File: redux/reducers.ts**
```typescript
import { AppState, Todo } from '../types';
import { AppAction } from './actions';
import {
  FETCH_TODOS_REQUEST,
  FETCH_TODOS_SUCCESS,
  DELETE_TODO
} from './actionTypes';

const initialState: AppState = {
  data: [],
  isLoading: false,
  error: null
};

export const reducer = (
  state: AppState = initialState,
  action: AppAction
): AppState => {
  switch (action.type) {
    case FETCH_TODOS_REQUEST:
      return {
        ...state,
        isLoading: true,
        error: null
      };

    case FETCH_TODOS_SUCCESS:
      return {
        ...state,
        isLoading: false,
        data: action.payload,
        error: null
      };

    case DELETE_TODO:
      return {
        ...state,
        data: state.data.filter((todo: Todo) => todo.id !== action.payload)
      };

    default:
      return state;
  }
};
```

**File: redux/store.ts**
```typescript
import { createStore } from 'redux';
import { reducer } from './reducers';
import { AppState } from '../types';
import { AppAction } from './actions';

// ⚠️ Strikethrough akan muncul - BISA DIABAIKAN!
const store = createStore<AppState, AppAction>(
  reducer
);

export default store;
```

**File: index.tsx**
```typescript
import React from 'react';
import ReactDOM from 'react-dom';
import { Provider } from 'react-redux';
import store from './redux/store';
import App from './components/App';

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById('root')
);
```

---

## 5. TypeScript Type Safety dalam Redux

### 5.1 Type Inference di Reducer

```typescript
// TypeScript tahu action type berdasarkan case
export const reducer = (
  state: AppState = initialState,
  action: AppAction
): AppState => {
  switch (action.type) {
    case 'FETCH_TODOS_SUCCESS':
      // ✅ TypeScript infer: action adalah FetchTodosSuccessAction
      // ✅ action.payload adalah Todo[]
      return {
        ...state,
        data: action.payload  // Type-safe!
      };

    case 'DELETE_TODO':
      // ✅ TypeScript infer: action adalah DeleteTodoAction
      // ✅ action.payload adalah number
      return {
        ...state,
        data: state.data.filter(todo => todo.id !== action.payload)
      };

    default:
      return state;
  }
}
```

### 5.2 Action Creators dengan Return Types

```typescript
// ✅ Explicit return types untuk maximum type safety
export const fetchTodosSuccess = (
  todos: Todo[]
): FetchTodosSuccessAction => ({
  type: FETCH_TODOS_SUCCESS,
  payload: todos  // ✅ Type check: todos harus Todo[]
});

// ❌ Jika salah type:
export const fetchTodosSuccess = (
  todos: string[]  // ❌ Error!
): FetchTodosSuccessAction => ({
  type: FETCH_TODOS_SUCCESS,
  payload: todos  // Error: Type 'string[]' is not assignable to type 'Todo[]'
});
```

### 5.3 Dispatch Actions di Component

```typescript
import { useDispatch } from 'react-redux';
import { AppAction } from '../redux/actions';

const App = () => {
  const dispatch = useDispatch();

  const handleFetch = () => {
    // ✅ TypeScript tahu ini valid action
    dispatch(fetchTodosSuccess([
      { id: 1, title: 'Todo 1', completed: false }
    ]));

    // ❌ TypeScript akan error jika salah
    dispatch({
      type: 'INVALID_ACTION',
      payload: 'wrong'  // Error: Action tidak terdefinisi
    });
  };

  return <button onClick={handleFetch}>Fetch</button>;
};
```

---

## 6. Best Practices

### ✅ DO's (Lakukan)

1. **Selalu define interfaces untuk State dan Actions**
   ```typescript
   interface AppState { }
   interface FetchTodosAction { }
   ```

2. **Gunakan union types untuk semua actions**
   ```typescript
   type AppAction = FetchTodosAction | DeleteTodoAction | ...;
   ```

3. **Berikan explicit type annotations di reducer**
   ```typescript
   const reducer = (state: State, action: Action): State => { }
   ```

4. **Gunakan type constants untuk action types**
   ```typescript
   export const FETCH_TODOS = 'FETCH_TODOS';
   ```

5. **Ignore strikethrough pada createStore**
   ```typescript
   // ✅ It's okay, keep using createStore
   const store = createStore<State, Action>(reducer);
   ```

### ❌ DON'Ts (Hindari)

1. **Jangan gunakan `any` untuk action types**
   ```typescript
   // ❌ Bad
   const reducer = (state: State, action: any): State => { }

   // ✅ Good
   const reducer = (state: State, action: AppAction): State => { }
   ```

2. **Jangan lupa type annotations di action creators**
   ```typescript
   // ❌ Bad
   export const fetchTodos = (todos: Todo[]) => ({
     type: 'FETCH_TODOS',
     payload: todos
   });

   // ✅ Good
   export const fetchTodos = (todos: Todo[]): FetchTodosAction => ({
     type: 'FETCH_TODOS',
     payload: todos
   });
   ```

3. **Jangan khawatir tentang strikethrough**
   - Bukan deprecation sebenarnya
   - Tidak akan break code
   - Course ini sengaja pakai plain Redux

---

## 7. Troubleshooting

### Issue 1: createStore Strikethrough

**Appearance:**
```typescript
const store = createStore̶(reducer);
```

**Explanation:**
- ✅ Normal - ini visual encouragement saja
- ✅ Bukan deprecation
- ✅ Code akan tetap works
- ✅ Bisa diabaikan untuk course ini

### Issue 2: Type Errors di Reducer

**Problem:**
```typescript
case 'FETCH_TODOS_SUCCESS':
  return {
    ...state,
    data: action.payload  // Error: property 'payload' does not exist
  };
```

**Solution:**
- Pastikan action type sudah terdefinisi di union type
- Pastikan payload ada di interface action

### Issue 3: Generic Type Mismatch

**Problem:**
```typescript
const store = createStore<State, Action>(
  reducer,
  initialState  // Error: Type mismatch
);
```

**Solution:**
```typescript
// Pastikan initialState sesuai dengan State interface
const initialState: State = {
  data: [],
  isLoading: false
};
```

---

## 8. Comparison: JavaScript vs TypeScript Redux

### JavaScript Redux (No Type Safety)
```javascript
// actions.js
export const fetchTodosSuccess = (todos) => ({
  type: 'FETCH_TODOS_SUCCESS',
  payload: todos
});

// reducer.js
const reducer = (state = initialState, action) => {
  switch (action.type) {
    case 'FETCH_TODOS_SUCCESS':
      return {
        ...state,
        data: action.payload  // No type checking!
      };
  }
};
```

### TypeScript Redux (Full Type Safety)
```typescript
// actions.ts
export const fetchTodosSuccess = (todos: Todo[]): FetchTodosSuccessAction => ({
  type: 'FETCH_TODOS_SUCCESS',
  payload: todos  // ✅ Type checked!
});

// reducer.ts
const reducer = (state: State, action: Action): State => {
  switch (action.type) {
    case 'FETCH_TODOS_SUCCESS':
      return {
        ...state,
        data: action.payload  // ✅ TypeScript knows this is Todo[]
      };
  }
};
```

---

## 9. Key Takeaways

### Poin-Poin Penting:

1. **createStore Strikethrough = Bisa Diabaikan**
   - Bukan deprecation sebenarnya
   - Hanya visual encouragement untuk Redux Toolkit
   - Course ini sengaja pakai plain Redux

2. **TypeScript Layers dalam Redux:**
   - State interface
   - Action interfaces
   - Union types untuk actions
   - Generic parameters di createStore

3. **Type Safety Benefits:**
   - Action payloads ter-type-check
   - Reducer logic type-safe
   - Dispatch actions ter-verify
   - Refactoring menjadi mudah

4. **Pattern Utama:**
   ```typescript
   // 1. Define interfaces
   interface State { }
   interface Action { }

   // 2. Create reducer dengan types
   const reducer = (state: State, action: Action): State => { }

   // 3. Create store dengan generics
   const store = createStore<State, Action>(reducer);
   ```

---

## 10. Summary Checklist

Setelah setup ini, Anda harus punya:

- [ ] ✅ Interface untuk State (`AppState`)
- [ ] ✅ Interface untuk semua Actions
- [ ] ✅ Union type untuk semua actions (`AppAction`)
- [ ] ✅ Action creators dengan return types
- [ ] ✅ Reducer dengan type annotations
- [ ] ✅ Store dengan generics `<State, Action>`
- [ ] ✅ Mengerti bahwa strikethrough createStore bisa diabaikan
- [ ] ✅ Provider dari react-redux untuk wrap App

**Project Structure:**
```
src/
├── redux/
│   ├── store.ts          ✅
│   ├── reducers.ts       ✅
│   ├── actions.ts        ✅
│   └── actionTypes.ts    ✅
├── types/
│   └── index.ts          ✅
└── index.tsx             ✅ (Provider setup)
```

**Next Steps:**
Kita akan mulai mengimplementasikan actions dan reducers untuk aplikasi Todo Fetcher! 🚀
