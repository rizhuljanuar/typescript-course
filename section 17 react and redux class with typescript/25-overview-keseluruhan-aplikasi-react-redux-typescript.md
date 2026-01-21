# 25. Overview Keseluruhan Aplikasi React + Redux + TypeScript

## 1. Inti Pembahasan (TL;DR)

Video ini adalah **review komprehensif** yang merangkum semua konsep penting yang sudah dipelajari dalam membangun aplikasi React + Redux + TypeScript. Instruktur menyoroti **4 big lessons**: (1) Props interface definition untuk setiap component, (2) Dua cara initialize state (constructor vs inline), (3) Action types organization dengan enum dan union type, dan (4) Type guard dengan switch statement untuk type narrowing di reducer. Review ini menghubungkan semua puzzle pieces dari awal course hingga aplikasi complete yang berfungsi.

---

## 2. Visualisasi Konsep (Big Picture)

### 2.1. Arsitektur Lengkap Aplikasi

```
┌─────────────────────────────────────────────────────────────────────┐
│  ARSITEKTUR REACT + REDUX + TYPESCRIPT                              │
└─────────────────────────────────────────────────────────────────────┘

LAYER 1: UI COMPONENT (React)
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  <App> (Class Component)                                            │
│  ├── Interface Props: AppProps                                      │
│  ├── Interface State: AppState                                      │
│  ├── Event Handlers: onButtonClick, onTodoClick                    │
│  └── Render: Button + Todo List                                     │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                          ↓ props & dispatch
LAYER 2: REACT-REDUX CONNECT
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  connect(mapStateToProps, mapDispatchToProps)                      │
│  ├── mapStateToProps: { todos: Todo[] }                            │
│  └── mapDispatchToProps: { fetchTodos, deleteTodo }                 │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                          ↓ dispatch actions
LAYER 3: ACTION CREATORS
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  actions/                                                           │
│  ├── types.ts                                                       │
│  │   ├── enum ActionTypes { FETCH_TODOS, DELETE_TODO }            │
│  │   └── type Action = FetchTodosAction | DeleteTodoAction        │
│  ├── todos.ts                                                       │
│  │   ├── fetchTodos(): AppThunk<Promise<void>>                    │
│  │   └── deleteTodo(id: number): DeleteTodoAction                 │
│  └── index.ts (barrel exports)                                     │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                          ↓ dispatch to store
LAYER 4: REDUX STORE
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Store                                                              │
│  ├── State: { todos: Todo[] }                                      │
│  ├── Reducers: combineReducers({ todos })                          │
│  └── Middleware: [ThunkMiddleware]                                 │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                          ↓ handle actions
LAYER 5: REDUCERS
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  reducers/todos.ts                                                  │
│  ├── Action type: Action (union type)                              │
│  ├── Switch statement (TYPE GUARD)                                 │
│  │   ├── case FETCH_TODOS → return action.payload                  │
│  │   └── case DELETE_TODO → return state.filter(...)               │
│  └── Type narrowing: action payload known in each case             │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.2. Type System Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│  TYPE SYSTEM FLOW - DARI DEFINISI KE PENGGUNAAN                    │
└─────────────────────────────────────────────────────────────────────┘

1. TYPE DEFINITION (actions/types.ts)
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  // Enum untuk action types                                        │
│  export enum ActionTypes {                                         │
│    FETCH_TODOS,                                                    │
│    DELETE_TODO                                                     │
│  }                                                                 │
│                                                                     │
│  // Interface untuk setiap action                                  │
│  export interface FetchTodosAction {                               │
│    type: ActionTypes.FETCH_TODOS;                                  │
│    payload: Todo[];                                                │
│  }                                                                 │
│                                                                     │
│  export interface DeleteTodoAction {                               │
│    type: ActionTypes.DELETE_TODO;                                  │
│    payload: number;  // ID                                         │
│  }                                                                 │
│                                                                     │
│  // Union type untuk semua actions                                 │
│  export type Action =                                              │
│    | FetchTodosAction                                              │
│    | DeleteTodoAction;                                             │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                          ↓
2. ACTION CREATOR (actions/todos.ts)
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  export const fetchTodos = (): AppThunk<Promise<void>> =>         │
│    async (dispatch) => {                                            │
│      const response = await axios.get<Todo[]>('/todos');            │
│      dispatch<FetchTodosAction>({                                   │
│        type: ActionTypes.FETCH_TODOS,  ← From enum                 │
│        payload: response.data                                       │
│      });                                                            │
│    }                                                                │
│  };                                                                 │
│                                                                     │
│  export const deleteTodo = (id: number): DeleteTodoAction => {     │
│    return {                                                         │
│      type: ActionTypes.DELETE_TODO,  ← From enum                   │
│      payload: id                                                    │
│    };                                                              │
│  };                                                                 │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                          ↓
3. REDUCER (reducers/todos.ts)
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  const todosReducer = (                                            │
│    state: Todo[] = [],                                              │
│    action: Action  ← Union type                                    │
│  ): Todo[] => {                                                     │
│    switch (action.type) {  ← TYPE GUARD                            │
│      case ActionTypes.FETCH_TODOS:                                 │
│        // TypeScript tahu action adalah FetchTodosAction           │
│        return action.payload;  ← Todo[]                            │
│                                                                     │
│      case ActionTypes.DELETE_TODO:                                 │
│        // TypeScript tahu action adalah DeleteTodoAction           │
│        return state.filter(t => t.id !== action.payload);  ← number │
│                                                                     │
│      default:                                                      │
│        return state;                                                │
│    }                                                               │
│  };                                                                 │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                          ↓
4. COMPONENT (components/App.tsx)
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  // Interface untuk props                                          │
│  interface AppProps {                                              │
│    todos: Todo[];          // Dari mapStateToProps                  │
│    fetchTodos: Function;    // Dari mapDispatchToProps (workaround) │
│    deleteTodo: typeof deleteTodo;                                  │
│  }                                                                 │
│                                                                     │
│  // Interface untuk state                                           │
│  interface AppState {                                              │
│    fetching: boolean;                                               │
│  }                                                                 │
│                                                                     │
│  class _App extends Component<AppProps, AppState> {                │
│    // Component menggunakan props dan state dengan type safety     │
│  }                                                                 │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Big Lessons)

### 3.1. Big Lesson #1: Component Props Interface

**Konsep:**
Setiap React component HARUS memiliki interface yang mendefinisikan props yang diterima.

**Implementasi:**
```typescript
// Di components/App.tsx
interface AppProps {
  // Data dari Redux store (mapStateToProps)
  todos: Todo[];

  // Action creators (mapDispatchToProps)
  fetchTodos: Function;  // Workaround untuk Redux Thunk
  deleteTodo: typeof deleteTodo;  // Type inference
}
```

**Poin Penting:**
- **Type Safety:** TypeScript memvalidasi setiap prop yang diterima
- **Autocomplete:** IDE memberikan suggestion saat menggunakan props
- **Documentation:** Interface berfungsi sebagai dokumentasi
- **Workaround:** `fetchTodos: Function` karena Redux Thunk type definitions issue

**Best Practice:**
```typescript
✅ GOOD: Explicit interface
interface AppProps {
  todos: Todo[];
  fetchTodos: Function;
}

❌ BAD: Implicit any
class App extends Component {
  // Props tidak ter-typing!
}
```

### 3.2. Big Lesson #2: Dua Cara Initialize State

**Konsep:**
Ada dua pendekatan untuk inisialisasi state di React class component.

**Pendekatan 1: Interface + Constructor**

```typescript
// 1. Define interface untuk state
interface AppState {
  fetching: boolean;
}

// 2. Pass interface sebagai generic kedua
class _App extends Component<AppProps, AppState> {
  //                  ^^^^^^^^^^^^^^^^^^^^^^^^
  //                  Props, State

  // 3. Initialize state di constructor
  constructor(props: AppProps) {
    super(props);
    this.state = { fetching: false };
  }
}
```

**Keuntungan Pendekatan 1:**
- ✅ Type safety yang ketat
- ✅ State structure terdokumentasi dengan jelas
- ✅ Enforced oleh TypeScript
- ✅ Lebih explicit dan readable

**Pendekatan 2: Inline State (Tanpa Interface)**

```typescript
// 1. Hanya props interface
class _App extends Component<AppProps> {
  // 2. Inline state initialization
  state = { fetching: boolean };

  // Tidak perlu constructor!
}
```

**Keuntungan Pendekatan 2:**
- ✅ Less boilerplate
- ✅ Tidak perlu constructor
- ✅ Simpler untuk component sederhana
- ✅ State ter-infer otomatis

**Comparison:**

| Aspect | Interface + Constructor | Inline State |
|--------|------------------------|--------------|
| **Type Safety** | ✅ Strict | ⚠️ Inferred |
| **Boilerplate** | ❌ More | ✅ Less |
| **Documentation** | ✅ Explicit | ⚠️ Implicit |
| **Best For** | Complex state | Simple state |

**Rekomendasi Instruktur:**
> *"Either way is 100% appropriate. Totally comes down to what you want to do."*

### 3.3. Big Lesson #3: Action Types Organization

**Konsep:**
Organisasi action types yang proper dengan enum dan union type untuk maintainability dan type safety.

**Struktur File:**
```
actions/
├── types.ts       ← ActionTypes enum + Union type
├── todos.ts       ← Todo action creators
└── index.ts       ← Barrel exports
```

**File: `actions/types.ts`**

```typescript
// 1. Enum untuk action types
export enum ActionTypes {
  FETCH_TODOS,
  DELETE_TODO
}

// 2. Interface untuk setiap action
export interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];
}

export interface DeleteTodoAction {
  type: ActionTypes.DELETE_TODO;
  payload: number;
}

// 3. Union type untuk semua actions
export type Action =
  | FetchTodosAction
  | DeleteTodoAction;
```

**Enum vs String Literal (Debat):**

**Redux Official Documentation Recommendation:**
```typescript
// Rekomendasi Redux docs: String literal types
const FETCH_TODOS = 'FETCH_TODOS';
const DELETE_TODO = 'DELETE_TODO';
```

**Instruktur's Opinion (Enum):**
```typescript
// Pendekatan instruktur: Enum
export enum ActionTypes {
  FETCH_TODOS,    // = 0
  DELETE_TODO     // = 1
}
```

**Mengapa Enum Lebih Baik (Menurut Instruktur):**

✅ **Enum itu fixed set:**
- Action types itu finite dan known
- Tidak akan bertambah secara dinamis
- Perfect use case untuk enum

✅ **Enum itu closely related:**
- Semua action types itu related
- Satu "family" dari values
- Grouped dengan logical

✅ **Enum itu self-documenting:**
- Autocomplete di IDE
- Refactoring friendly
- Tidak bisa typo

**Comparison:**

| Aspect | Enum | String Literal |
|--------|------|----------------|
| **Autocomplete** | ✅ Yes | ❌ No |
| **Refactoring** | ✅ Safe | ⚠️ Manual |
| **Typo Prevention** | ✅ Compile-time | ❌ Runtime |
| **Redux Docs** | ⚠️ Not recommended | ✅ Recommended |
| **Type Safety** | ✅ Strong | ⚠️ Weaker |

### 3.4. Big Lesson #4: Type Guard dengan Switch Statement

**Konsep:**
Switch statement pada `action.type` berfungsi sebagai **type guard** yang melakukan **type narrowing**.

**Bagaimana Cara Kerjanya:**

**Sebelum Switch (Union Type):**
```typescript
const reducer = (state: State, action: Action): State => {
  // Di sini, TypeScript hanya tahu:
  // action: FetchTodosAction | DeleteTodoAction
  // TypeScript tidak yakin yang mana!
}
```

**Setelah Masuk ke Case (Narrowing):**
```typescript
switch (action.type) {
  case ActionTypes.FETCH_TODOS:
    // TypeScript sekarang TAHU PASTI:
    // action: FetchTodosAction
    // action.payload: Todo[]

    return action.payload;  // ✅ Type-safe!

  case ActionTypes.DELETE_TODO:
    // TypeScript sekarang TAHU PASTI:
    // action: DeleteTodoAction
    // action.payload: number

    return state.filter(t => t.id !== action.payload);  // ✅ Type-safe!
}
```

**Visualisasi Type Narrowing:**

```
┌─────────────────────────────────────────────────────────────────────┐
│  TYPE NARROWING DENGIN SWITCH STATEMENT                             │
└─────────────────────────────────────────────────────────────────────┘

BEFORE SWITCH (Union Type)
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  action: Action                                                     │
│  = FetchTodosAction | DeleteTodoAction                             │
│                                                                     │
│  TypeScript bingung:                                                │
│  "Ini FetchTodosAction atau DeleteTodoAction?"                     │
│  "Payload-nya apa?"                                                 │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘

              ↓ SWITCH (action.type)

CASE FETCH_TODOS
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  action: FetchTodosAction  ← Type narrowed!                        │
│                                                                     │
│  TypeScript yakin:                                                  │
│  ✓ action.type === ActionTypes.FETCH_TODOS                         │
│  ✓ action.payload: Todo[]                                          │
│  ✓ Bisa akses payload dengan aman                                   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘

CASE DELETE_TODO
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  action: DeleteTodoAction  ← Type narrowed!                        │
│                                                                     │
│  TypeScript yakin:                                                  │
│  ✓ action.type === ActionTypes.DELETE_TODO                         │
│  ✓ action.payload: number                                          │
│  ✓ Bisa akses payload dengan aman                                   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Key Insight:**
> *"Because of this, inside of each of these different cases, we have 100% certainty about all the different properties of that action object."*

---

## 4. Bedah Kode & Architecture

### 4.1. Complete Application Structure

```
src/
├── components/
│   └── App.tsx                    ← React component dengan TypeScript
├── actions/
│   ├── types.ts                   ← ActionTypes enum + Union type
│   ├── todos.ts                   ← Todo action creators
│   └── index.ts                   ← Barrel exports
├── reducers/
│   ├── todos.ts                   ← Todos reducer dengan type guard
│   └── index.ts                   ← Combine reducers
└── store.ts                       ← Redux store setup
```

### 4.2. Type System End-to-End

```typescript
// 1. TYPE DEFINITION (actions/types.ts)
export enum ActionTypes {
  FETCH_TODOS,
  DELETE_TODO
}

export interface FetchTodosAction {
  type: ActionTypes.FETCH_TODOS;
  payload: Todo[];
}

export interface DeleteTodoAction {
  type: ActionTypes.DELETE_TODO;
  payload: number;
}

export type Action = FetchTodosAction | DeleteTodoAction;

// 2. ACTION CREATORS (actions/todos.ts)
export const fetchTodos = (): AppThunk<Promise<void>> => async (dispatch) => {
  const response = await axios.get<Todo[]>('/todos');
  dispatch<FetchTodosAction>({
    type: ActionTypes.FETCH_TODOS,
    payload: response.data
  });
};

export const deleteTodo = (id: number): DeleteTodoAction => ({
  type: ActionTypes.DELETE_TODO,
  payload: id
});

// 3. REDUCER (reducers/todos.ts)
const todosReducer = (
  state: Todo[] = [],
  action: Action
): Todo[] => {
  switch (action.type) {
    case ActionTypes.FETCH_TODOS:
      return action.payload;  // Type: Todo[]

    case ActionTypes.DELETE_TODO:
      return state.filter(t => t.id !== action.payload);  // Type: number

    default:
      return state;
  }
};

// 4. COMPONENT (components/App.tsx)
interface AppProps {
  todos: Todo[];
  fetchTodos: Function;
  deleteTodo: typeof deleteTodo;
}

interface AppState {
  fetching: boolean;
}

class _App extends Component<AppProps, AppState> {
  constructor(props: AppProps) {
    super(props);
    this.state = { fetching: false };
  }

  onButtonClick = (): void => {
    this.setState({ fetching: true });
    this.props.fetchTodos();
  };

  onTodoClick = (id: number): void => {
    this.props.deleteTodo(id);
  };

  componentDidUpdate = (prevProps: AppProps): void => {
    if (!prevProps.todos.length && this.props.todos.length) {
      this.setState({ fetching: false });
    }
  };

  render() {
    return (
      <div>
        {this.state.fetching && 'Loading...'}
        <button onClick={this.onButtonClick}>Fetch</button>
        {this.props.todos.map(todo => (
          <div key={todo.id} onClick={() => this.onTodoClick(todo.id)}>
            {todo.title}
          </div>
        ))}
      </div>
    );
  }
}

// 5. CONNECT (components/App.tsx)
const mapStateToProps = (state: { todos: Todo[] }) => ({
  todos: state.todos
});

export const App = connect(
  mapStateToProps,
  { fetchTodos, deleteTodo }
)(_App);
```

---

## 5. Konsep Kunci dari Context7

### 5.1. Redux Toolkit vs Legacy Redux

**Legacy Pattern (Yang Kita Pelajari):**

```typescript
// Manual type definitions
interface AddTodoAction {
  type: typeof ADD_TODO
  text: string
  id: string
}

// Manual union type
export type TodoActions = AddTodoAction | ToggleTodoAction

// Manual action creators
export const addTodo = (id: string, text: string): AddTodoAction => ({
  type: ADD_TODO,
  text,
  id
})
```

**Redux Toolkit Pattern (Modern):**

```typescript
import { createSlice, PayloadAction } from '@reduxjs/toolkit'

interface CounterState {
  value: number
}

const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 } as CounterState,
  reducers: {
    increment: (state) => {
      state.value += 1
    },
    incrementByAmount: (state, action: PayloadAction<number>) => {
      state.value += action.payload
    }
  }
})

// Semua types auto-generated!
export const { increment, incrementByAmount } = counterSlice.actions
export default counterSlice.reducer
```

**Perbandingan:**

| Aspect | Legacy Redux | Redux Toolkit |
|--------|-------------|---------------|
| **Boilerplate** | ❌ High | ✅ Low |
| **Type Safety** | ⚠️ Manual | ✅ Auto-inferred |
| **Action Creators** | Manual | Auto-generated |
| **Learning Curve** | Steep | Easier |
| **Best Practice** | ⚠️ Old | ✅ Recommended |

### 5.2. Best Practices dari Redux Documentation

**Action Types:**

```typescript
// Redux docs recommendation: String literal types
// src/redux/actionTypes.ts
export const ADD_TODO = 'ADD_TODO' as const;
export const TOGGLE_TODO = 'TOGGLE_TODO' as const;

// Type union untuk action types
export type TodoActionType = typeof ADD_TODO | typeof TOGGLE_TODO;
```

**State Shape with Status:**

```typescript
// Best practice untuk async state
interface PostsState {
  posts: Post[]
  status: 'idle' | 'pending' | 'succeeded' | 'failed'
  error: string | null
}

const initialState: PostsState = {
  posts: [],
  status: 'idle',
  error: null
}
```

### 5.3. Modern React dengan Hooks

**Functional Component dengan Hooks:**

```typescript
import { useEffect } from 'react';
import { useAppSelector, useAppDispatch } from '@/app/hooks';
import { fetchTodos, deleteTodo } from './todosSlice';

export const TodoList = () => {
  const dispatch = useAppDispatch();
  const todos = useAppSelector(state => state.todos);
  const status = useAppSelector(state => state.status);

  useEffect(() => {
    if (status === 'idle') {
      dispatch(fetchTodos());
    }
  }, [status, dispatch]);

  if (status === 'pending') {
    return <div>Loading...</div>;
  }

  return (
    <div>
      {todos.map(todo => (
        <div
          key={todo.id}
          onClick={() => dispatch(deleteTodo(todo.id))}
        >
          {todo.title}
        </div>
      ))}
    </div>
  );
};
```

**Comparison Class vs Hooks:**

| Aspect | Class Component | Functional + Hooks |
|--------|----------------|-------------------|
| **Lifecycle** | `componentDidMount`, `componentDidUpdate` | `useEffect` |
| **State** | `this.state`, `setState` | `useState` |
| **Redux** | `connect()` HOC | `useAppSelector`, `useAppDispatch` |
| **Boilerplate** | More | Less |
| **Type Safety** | ✅ Good | ✅ Excellent |
| **Modern** | ⚠️ Legacy | ✅ Current standard |

---

## 6. Ringkasan

### Checklist Pencapaian

✅ **Component Props:**
- [x] Interface `AppProps` untuk semua props
- [x] Type annotation untuk Redux props dan action creators
- [x] Workaround untuk Redux Thunk (`Function`)

✅ **Component State:**
- [x] Interface `AppState` untuk state structure
- [x] Constructor initialization
- [x] Loading state management

✅ **Action Types Organization:**
- [x] `ActionTypes` enum untuk semua action types
- [x] Interface untuk setiap action object
- [x] Union type `Action` untuk semua actions
- [x] Barrel exports untuk clean imports

✅ **Type Guard & Narrowing:**
- [x] Switch statement sebagai type guard
- [x] Type narrowing di setiap case
- [x] Safe payload access dengan confidence 100%

✅ **Redux Integration:**
- [x] Action creators dengan proper types
- [x] Reducer dengan union type parameter
- [x] React-Redux `connect()` dengan TypeScript
- [x] Thunk middleware untuk async actions

✅ **Application Features:**
- [x] Fetch todos dari API
- [x] Display todos di UI
- [x] Delete todo functionality
- [x] Loading state feedback

### Big Lessons Recap

1. **Props Interface:** Selalu definisikan interface untuk component props
2. **State Initialization:** Pilih constructor atau inline berdasarkan complexity
3. **Enum vs Strings:** Enum lebih safe untuk action types (meskipun Redux docs recommend strings)
4. **Type Guard:** Switch statement memberikan type narrowing otomatis

### Trade-offs & Realities

⚠️ **Type Definition Files:**
- Tidak selalu perfect
- Kadang perlu workaround (`fetchTodos: Function`)
- Reality ketika bekerja dengan library eksternal

⚠️ **Legacy vs Modern:**
- Course mengajarkan legacy Redux pattern
- Redux Toolkit adalah best practice modern
- Penting untuk belajar keduanya

✅ **Type Safety Benefits:**
- Compile-time error catching
- Better developer experience
- Self-documenting code
- Refactor-friendly

---

## 7. Apa Selanjutnya?

**Selamat! 🎉**

Anda telah menyelesaikan journey membangun aplikasi React + Redux + TypeScript dari nol!

**Pencapaian Anda:**
- ✅ Memahami integrasi React + Redux + TypeScript
- ✅ Membuat action creators dengan type safety
- ✅ Membangun reducers dengan type guards
- ✅ Menghubungkan Redux ke React components
- ✅ Menangani async operations dengan Redux Thunk
- ✅ Mengelola state di components
- ✅ Memahami realitas type definition files

**Next Steps untuk Continued Learning:**

1. **Redux Toolkit:**
   - Migrasi dari legacy Redux ke Redux Toolkit
   - `createSlice` untuk auto-generated types
   - `createAsyncThunk` untuk async logic

2. **Modern React:**
   - Functional components dengan hooks
   - `useSelector` dan `useDispatch`
   - `useEffect` untuk lifecycle

3. **Advanced TypeScript:**
   - Generic types yang lebih kompleks
   - Utility types (`Partial`, `Pick`, `Omit`)
   - Type guards dan type predicates

4. **Testing:**
   - Unit tests untuk reducers
   - Integration tests untuk components
   - Type-safe test mocking

---

**Referensi:**
- Redux Official Documentation: UsageWithTypescript.md
- Redux Toolkit Documentation: TypeScript Best Practices
- React Documentation: TypeScript & Component Types
- Transkrip Kursus React + Redux + TypeScript (Complete!)
- Context7: /reduxjs/redux
- Context7: /reduxjs/redux-toolkit
- Context7: /facebook/react

**Terima kasih telah menyelesaikan course ini! Semoga sukses dengan TypeScript journey Anda! 🚀**
