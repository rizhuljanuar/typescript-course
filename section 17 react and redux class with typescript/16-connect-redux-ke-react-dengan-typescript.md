# Connect Redux ke React dengan TypeScript dan connect()

## 1. Inti Pembahasan (TL;DR)

Video ini menghubungkan Redux store ke React component menggunakan `connect()` HOC dari react-redux. Dibuat **interface `AppProps`** yang mendefinisikan props yang diterima component (`todos: Todo[]` dan `fetchTodos: function`). Kemudian dibuat **`mapStateToProps`** function yang menerima `state: StoreState` dan mengembalikan object dengan `todos`. Terakhir, component di-wrap dengan `connect(mapStateToProps, { fetchTodos })(AppComponent)` untuk menggabungkan state dan action creators ke props. Instruktur menggunakan **class component** dengan generic `React.Component<AppProps>` untuk type safety pada `this.props`.

---

## 2. Visualisasi Konsep (Type System)

### Connect Function Flow

```
┌─────────────────────────────────────────────────────────────────┐
│         CONNECT() FUNCTION FLOW                                 │
└─────────────────────────────────────────────────────────────────┘

BEFORE CONNECT (disconnected component):
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  class App extends React.Component {                           │
│    render() {                                                  │
│      // ❌ Tidak ada access ke Redux state                    │
│      // ❌ Tidak ada access ke action creators                │
│    }                                                           │
│  }                                                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


AFTER CONNECT (connected component):
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  1. mapStateToProps(state: StoreState)                         │
│     → Extract todos dari state                                 │
│     → Return { todos: state.todos }                            │
│                                                                 │
│  2. mapDispatchToProps: { fetchTodos }                          │
│     → Bind action creator ke dispatch                          │
│     → Jadi function yang bisa di-call                          │
│                                                                 │
│  3. connect(mapState, mapDispatch)(App)                        │
│     → Combine state + actions ke props                          │
│                                                                 │
│  4. class App extends React.Component<AppProps>                │
│     → props sekarang punya todos + fetchTodos                   │
│     → this.props.todos ✅                                       │
│     → this.props.fetchTodos() ✅                                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Props Structure dengan Connect

```
┌─────────────────────────────────────────────────────────────────┐
│         PROPS STRUCTURE AFTER CONNECT                           │
└─────────────────────────────────────────────────────────────────┘

COMPONENT RECEIVES PROPS:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  class App extends React.Component<AppProps> {                 │
│    render() {                                                  │
│      console.log(this.props);                                   │
│      // {                                                      │
│      //   todos: Todo[],           ← From mapStateToProps      │
│      //   fetchTodos: () => void  ← From mapDispatchToProps   │
│      // }                                                      │
│    }                                                           │
│  }                                                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


PROPS COMPOSITION:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  interface AppProps {                                          │
│    todos: Todo[];           ← State props (from Redux state)   │
│    fetchTodos: () => any;   ← Dispatch props (action creators) │
│  }                                                             │
│                                                                 │
│  TypeScript tahu:                                               │
│  ✅ this.props.todos adalah Todo[]                              │
│  ✅ this.props.fetchTodos adalah function                       │
│  ✅ Autocomplete untuk props                                    │
│  ✅ Type checking untuk props access                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### mapStateToProps dengan TypeScript

```
┌─────────────────────────────────────────────────────────────────┐
│      MAPSTATETOPROPS TYPE ANNOTATION                            │
└─────────────────────────────────────────────────────────────────┘

FUNCTION SIGNATURE:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  const mapStateToProps = (state: StoreState) => {              │
│    return {                                                    │
│      todos: state.todos                                        │
│    };                                                          │
│  };                                                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


TYPE INFERENCE:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  Input: state: StoreState                                      │
│  → State object dari Redux store                               │
│  → Didefinisikan di reducers/index.ts                          │
│                                                                 │
│  Output: { todos: Todo[] }                                     │
│  → Object yang akan di-merge ke props                          │
│  → todos property akan berisi Todo[]                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


DESTRUCTURING SYNTAX:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  // Destructuring dari state parameter:                         │
│  const mapStateToProps = ({ todos }: StoreState) => {          │
│    return { todos };                                           │
│  };                                                            │
│                                                                 │
│  // Sama saja, lebih concise!                                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### mapDispatchToProps Object Shorthand

```
┌─────────────────────────────────────────────────────────────────┐
│      MAPDISPATCHTOPROPS OBJECT SYNTAX                           │
└─────────────────────────────────────────────────────────────────┘

OBJECT SHORTHAND:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  connect(                                                      │
│    mapStateToProps,                                            │
│    { fetchTodos }  ← Object dengan action creators              │
│  )(App);                                                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


APA YANG TERJADI DI BALIK LAYAR?
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  React-Redux otomatis:                                          │
│  1. Wrap setiap action creator dengan dispatch                 │
│  2. fetchTodos menjadi: () => dispatch(fetchTodos())           │
│  3. Pass ke component sebagai prop                              │
│                                                                 │
│  Jadi di component:                                             │
│  this.props.fetchTodos()  // Otomatis dispatch!                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


MANUAL FUNCTION SYNTAX (alternatif):
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  const mapDispatchToProps = (dispatch) => ({                    │
│    fetchTodos: () => dispatch(fetchTodos())                     │
│  });                                                           │
│                                                                 │
│  // Object shorthand lebih simple!                              │
│  { fetchTodos }  // Otomatis di-wrap                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Class Component dengan Generic Props

```
┌─────────────────────────────────────────────────────────────────┐
│      CLASS COMPONENT WITH PROPS GENERIC                         │
└─────────────────────────────────────────────────────────────────┘

GENERIC SYNTAX:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  class App extends React.Component<AppProps> {                 │
                            ^^^^^^^^                             │
│                            Props generic                        │
│                                                                 │
│    render() {                                                  │
│      this.props.todos    // ✅ Type: Todo[]                    │
│      this.props.fetchTodos()  // ✅ Type: function             │
│    }                                                           │
│  }                                                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


BENEFITS:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  1. TYPE SAFETY:                                                │
│     this.props.invalidProp  // ❌ Error                         │
│                                                                 │
│  2. AUTOCOMPLETE:                                               │
│     this.props.  // IDE suggests: todos, fetchTodos            │
│                                                                 │
│  3. DOCUMENTATION:                                              │
│     Jelas apa saja props yang component terima                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 3.1 Import Dependencies

**Langkah 1: Import yang diperlukan**

**Di file: `src/components/App.tsx`**
```typescript
import React from 'react';
import { connect } from 'react-redux';
import { Todo, fetchTodos } from '../actions';
import { StoreState } from '../reducers';
```

**Penjelasan imports:**
- `connect` - HOC untuk menghubungkan component ke Redux
- `Todo` interface - Untuk type props.todos
- `fetchTodos` - Action creator yang akan dipanggil
- `StoreState` interface - Untuk type mapStateToProps parameter

### 3.2 Membuat Interface AppProps

**Langkah 2: Definisikan props component**

```typescript
interface AppProps {
  todos: Todo[];              // State dari Redux
  fetchTodos: () => any;      // Action creator
}
```

**Penjelasan interface:**

**1. `todos: Todo[]`**
- Data dari Redux state
- Akan di-supply oleh mapStateToProps
- Berisi array of Todo

**2. `fetchTodos: () => any`**
- Action creator untuk fetch todos
- Akan di-supply oleh mapDispatchToProps
- Return type `any` untuk sekarang (akan di-perbaiki nanti)
- Seharusnya return `ThunkAction` atau `void`

**Kenapa perlu interface?**
- TypeScript perlu tahu shape dari props
- Untuk generic `React.Component<AppProps>`
- Type safety untuk `this.props` access

### 3.3 Update Component Signature dengan Generic

**Langkah 3: Tambahkan generic ke component**

**Before (tanpa generic):**
```typescript
export class App extends React.Component {
  render() {
    // this.props tidak ter-type
  }
}
```

**After (dengan generic):**
```typescript
class _App extends React.Component<AppProps> {
  render() {
    this.props.todos;      // ✅ Type: Todo[]
    this.props.fetchTodos(); // ✅ Type: () => any
  }
}
```

**Kenapa `_App`?**
- Untuk menghindari name collision
- Connected component akan bernama `App`
- Original component bernama `_App` atau `AppComponent`

### 3.4 Membuat mapStateToProps

**Langkah 4: Create mapStateToProps function**

```typescript
const mapStateToProps = (state: StoreState): { todos: Todo[] } => {
  return {
    todos: state.todos
  };
};
```

**Breakdown:**

**1. State parameter:**
```typescript
state: StoreState
```
- Type annotation untuk state
- Menggunakan interface `StoreState` dari reducers
- Memastikan state structure sesuai

**2. Return type:**
```typescript
: { todos: Todo[] }
```
- Object yang akan di-merge ke props
- Punya property `todos` dengan tipe `Todo[]`

**3. Return statement:**
```typescript
return { todos: state.todos };
```
- Extract `todos` dari state
- Return dalam object structure

**Destructuring version:**
```typescript
const mapStateToProps = ({ todos }: StoreState): { todos: Todo[] } => {
  return { todos };
};
```
- Lebih concise
- Destructure `todos` langsung dari parameter

### 3.5 Connect Component dengan Redux

**Langkah 5: Gunakan connect HOC**

```typescript
export const App = connect(
  mapStateToProps,
  { fetchTodos }
)(_App);
```

**Penjelasan connect signature:**

**1. First argument - mapStateToProps:**
```typescript
connect(
  mapStateToProps,  // Map state ke props
  ...
)
```

**2. Second argument - mapDispatchToProps:**
```typescript
connect(
  mapStateToProps,
  { fetchTodos }  // Object dengan action creators
)
```
- Object shorthand
- React-Redux otomatis wrap dengan dispatch
- `fetchTodos` jadi `() => dispatch(fetchTodos())`

**3. Second function call - Component:**
```typescript
connect(mapStateToProps, { fetchTodos})
(_App);  // ← Component yang akan di-wrap
```
- HOF (Higher-Order Function)
- Returns connected component

**4. Export connected component:**
```typescript
export const App = connect(mapStateToProps, { fetchTodos })(_App);
```
- `App` sekarang adalah connected component
- `_App` adalah original unconnected component

### 3.6 Nama Component untuk Menghindari Collision

**Masalah name collision:**

```typescript
// ❌ Problem:
export class App extends React.Component<AppProps> { }

export const App = connect(...)(App);
//                ^^^
//                Error: Duplicate identifier 'App'
```

**Solution 1: Rename original:**
```typescript
// ✅ Correct:
class _App extends React.Component<AppProps> { }

export const App = connect(...)(_App);
```

**Solution 2: Descriptive name:**
```typescript
// ✅ Also correct:
class AppComponent extends React.Component<AppProps> { }

export const App = connect(...)(AppComponent);
```

**Instruktur's choice:**
```typescript
class _App extends React.Component<AppProps> { }

export const App = connect(mapStateToProps, { fetchTodos })(_App);
```

### 3.7 Props Flow Complete

**Complete flow dari Redux ke Component:**

**1. Redux State:**
```typescript
store.getState();
// { todos: Todo[] }
```

**2. mapStateToProps extracts:**
```typescript
const mapStateToProps = (state: StoreState) => {
  return { todos: state.todos };
};
// Returns: { todos: Todo[] }
```

**3. mapDispatchToProps wraps:**
```typescript
{ fetchTodos }
// Becomes: { fetchTodos: () => dispatch(fetchTodos()) }
```

**4. Connect merges:**
```typescript
AppProps = {
  todos: Todo[],           // From mapStateToProps
  fetchTodos: () => void   // From mapDispatchToProps
}
```

**5. Component receives:**
```typescript
class _App extends React.Component<AppProps> {
  render() {
    this.props.todos;        // Todo[]
    this.props.fetchTodos(); // Function
  }
}
```

---

## 4. Bedah Kode & Implementasi

### 4.1 Complete File: src/components/App.tsx

```typescript
import React from 'react';
import { connect } from 'react-redux';
import { Todo, fetchTodos } from '../actions';
import { StoreState } from '../reducers';

// Interface untuk component props
interface AppProps {
  todos: Todo[];
  fetchTodos: () => any;
}

// mapStateToProps
const mapStateToProps = (state: StoreState): { todos: Todo[] } => {
  return {
    todos: state.todos
  };
};

// Unconnected component
class _App extends React.Component<AppProps> {
  render() {
    return (
      <div>
        {/* this.props ter-type! */}
        <div>Count: {this.props.todos.length}</div>
      </div>
    );
  }
}

// Connected component
export const App = connect(
  mapStateToProps,
  { fetchTodos }
)(_App);
```

**Breakdown:**

**1. Imports:**
```typescript
import { connect } from 'react-redux';
import { Todo, fetchTodos } from '../actions';
import { StoreState } from '../reducers';
```

**2. AppProps interface:**
```typescript
interface AppProps {
  todos: Todo[];
  fetchTodos: () => any;
}
```

**3. mapStateToProps:**
```typescript
const mapStateToProps = (state: StoreState): { todos: Todo[] } => {
  return { todos: state.todos };
};
```

**4. Component class:**
```typescript
class _App extends React.Component<AppProps> {
  render() {
    // Access props with type safety
    return <div>Count: {this.props.todos.length}</div>;
  }
}
```

**5. Connect:**
```typescript
export const App = connect(
  mapStateToProps,
  { fetchTodos }
)(_App);
```

### 4.2 Destructured mapStateToProps

**Concise version:**
```typescript
const mapStateToProps = ({ todos }: StoreState): { todos: Todo[] } => {
  return { todos };
};
```

**Penjelasan:**
- Destructure `todos` dari `state` parameter
- Return object shorthand `{ todos }`
- Sama artinya dengan `{ todos: todos }`

### 4.3 Type Inference untuk mapStateToProps

**Alternative: Infer return type**
```typescript
const mapStateToProps = (state: StoreState) => ({
  todos: state.todos
});

type ReturnProps = ReturnType<typeof mapStateToProps>;
// ReturnProps = { todos: Todo[] }
```

**Tapi instruktur gunakan explicit return type:**
```typescript
: { todos: Todo[] }
```
- Lebih explicit dan clear
- Dokumentasi yang lebih baik

### 4.4 mapDispatchToProps Object vs Function

**Object shorthand (yang dipakai):**
```typescript
connect(mapStateToProps, { fetchTodos })(_App);

// ✅ Clean syntax
// ✅ React-Redux otomatis wrap dengan dispatch
```

**Function syntax (alternatif):**
```typescript
const mapDispatchToProps = (dispatch: any) => ({
  fetchTodos: () => dispatch(fetchTodos())
});

connect(mapStateToProps, mapDispatchToProps)(_App);

// ❌ More verbose
// ✅ More explicit
// ✅ Bisa custom logic
```

**Instruktur's choice:** Object shorthand untuk simplicity.

---

## 5. Referensi dari Context7: React-Redux TypeScript

### 5.1 Manual Typing dengan connect

```tsx
import { connect } from 'react-redux'

interface StateProps {
  isOn: boolean
}

interface DispatchProps {
  toggleOn: () => void
}

interface OwnProps {
  backgroundColor: string
}

type Props = StateProps & DispatchProps & OwnProps

const mapState = (state: RootState) => ({
  isOn: state.isOn,
})

const mapDispatch = {
  toggleOn: () => ({ type: 'TOGGLE_IS_ON' }),
}

const MyComponent = (props: Props) => (
  <div style={{ backgroundColor: props.backgroundColor }}>
    <button onClick={props.toggleOn}>
      Toggle is {props.isOn ? 'ON' : 'OFF'}
    </button>
  </div>
)

export default connect<StateProps, DispatchProps, OwnProps>(
  mapState,
  mapDispatch,
)(MyComponent)
```

**Perbandingan:**
- **Context7**: Separates StateProps, DispatchProps, OwnProps
- **Video**: Single AppProps interface (simpler)

### 5.2 Type Inference Approach

```ts
const mapState = (state: RootState) => ({
  isOn: state.isOn,
})

const mapDispatch = {
  toggleOn: () => ({ type: 'TOGGLE_IS_ON' }),
}

type StateProps = ReturnType<typeof mapState>
type DispatchProps = typeof mapDispatch

type Props = StateProps & DispatchProps & OwnProps
```

**Catatan:**
- Gunakan `ReturnType<typeof mapState>` untuk infer props dari mapStateToProps
- Gunakan `typeof mapDispatch` untuk infer props dari mapDispatchToProps object

### 5.3 mapDispatchToProps Object Shorthand

```javascript
import { addTodo, deleteTodo, toggleTodo } from './actionCreators'

const mapDispatchToProps = {
  addTodo,
  deleteTodo,
  toggleTodo,
}

export default connect(null, mapDispatchToProps)(TodoApp)
```

**Explanation:**
- Object dengan action creators
- React-Redux otomatis bind dengan dispatch
- Internally menggunakan `bindActionCreators`

---

## 6. Best Practices

### ✅ DO's (Lakukan)

**1. Buat interface untuk props:**
```typescript
interface AppProps {
  todos: Todo[];
  fetchTodos: () => void;
}
```

**2. Gunakan generic untuk class component:**
```typescript
class _App extends React.Component<AppProps> { }
```

**3. Type mapStateToProps:**
```typescript
const mapStateToProps = (state: StoreState): { todos: Todo[] } => {
  return { todos: state.todos };
};
```

**4. Gunakan object shorthand untuk mapDispatchToProps:**
```typescript
connect(mapStateToProps, { fetchTodos })(_App);
```

**5. Export connected component:**
```typescript
export const App = connect(...)(_App);
```

**6. Hindari name collision:**
```typescript
class _App extends React.Component<AppProps> { }
export const App = connect(...)(_App);
```

### ❌ DON'Ts (Hindari)

**1. Jangan lupa generic:**
```typescript
// ❌ Wrong:
class App extends React.Component {
  this.props.todos;  // any
}

// ✅ Correct:
class App extends React.Component<AppProps> {
  this.props.todos;  // Todo[]
}
```

**2. Jangan lupa type annotations:**
```typescript
// ❌ Wrong:
const mapStateToProps = (state) => {
  return { todos: state.todos };
};

// ✅ Correct:
const mapStateToProps = (state: StoreState): { todos: Todo[] } => {
  return { todos: state.todos };
};
```

**3. Jangan export unconnected component:**
```typescript
// ❌ Wrong:
export class App extends React.Component<AppProps> { }

// ✅ Correct:
class _App extends React.Component<AppProps> { }
export const App = connect(...)(_App);
```

---

## 7. Comparison: Connected vs Unconnected

### Unconnected Component

```typescript
class App extends React.Component {
  render() {
    // ❌ No Redux state
    // ❌ No action creators
    // ❌ No type safety
    return <div>No data</div>;
  }
}
```

### Connected Component

```typescript
class _App extends React.Component<AppProps> {
  render() {
    // ✅ Has Redux state: this.props.todos
    // ✅ Has action creators: this.props.fetchTodos()
    // ✅ Type safe props
    return <div>{this.props.todos.length} todos</div>;
  }
}

export const App = connect(
  mapStateToProps,
  { fetchTodos }
)(_App);
```

---

## 8. Troubleshooting

### Error 1: Property does not exist

**Problem:**
```typescript
this.props.todos;
// Error: Property 'todos' does not exist on type 'Readonly<{}> & {}'
```

**Solution:**
```typescript
// Tambahkan generic:
class _App extends React.Component<AppProps> {
  this.props.todos;  // ✅ Works!
}
```

### Error 2: Cannot find name 'StoreState'

**Problem:**
```typescript
const mapStateToProps = (state: StoreState) => {
  // Error: Cannot find name 'StoreState'
};
```

**Solution:**
```typescript
// Import StoreState:
import { StoreState } from '../reducers';
```

### Error 3: Duplicate identifier

**Problem:**
```typescript
export class App extends React.Component<AppProps> { }

export const App = connect(...)(App);
// Error: Duplicate identifier 'App'
```

**Solution:**
```typescript
class _App extends React.Component<AppProps> { }

export const App = connect(...)(_App);
```

---

## 9. Summary Checklist

Setelah video ini, Anda harus punya:

- [ ] ✅ `connect` di-import dari react-redux
- [ ] ✅ `Todo`, `fetchTodos` di-import dari actions
- [ ] ✅ `StoreState` di-import dari reducers
- [ ] ✅ Interface `AppProps` dibuat
- [ ] ✅ `AppProps` mendefinisikan `todos` dan `fetchTodos`
- [ ] ✅ `mapStateToProps` dibuat dengan type annotations
- [ ] ✅ `mapStateToProps` mengembalikan `{ todos: state.todos }`
- [ ] ✅ Component menggunakan generic `React.Component<AppProps>`
- [ ] ✅ Component di-export sebagai connected `App`
- [ ] ✅ Original component bernama `_App`

**Kode saat ini (`src/components/App.tsx`):**
```typescript
import React from 'react';
import { connect } from 'react-redux';
import { Todo, fetchTodos } from '../actions';
import { StoreState } from '../reducers';

interface AppProps {
  todos: Todo[];
  fetchTodos: () => any;
}

const mapStateToProps = (state: StoreState): { todos: Todo[] } => {
  return {
    todos: state.todos
  };
};

class _App extends React.Component<AppProps> {
  render() {
    return (
      <div>
        <div>Count: {this.props.todos.length}</div>
      </div>
    );
  }
}

export const App = connect(
  mapStateToProps,
  { fetchTodos }
)(_App);
```

**Progress:**
- [x] Action creator ✅
- [x] Reducer ✅
- [x] Combine reducers ✅
- [x] Connect ke component ✅
- [ ] Panggil fetchTodos di lifecycle method (next video)
- [ ] Render todos di UI (future videos)

**Next Steps:**
Di video berikutnya, kita akan memanggil `fetchTodos()` di lifecycle method (componentDidMount) untuk mengambil data dari API dan menampilkannya di UI! 🎯

---

## 10. Quick Reference

**Connect pattern:**
```typescript
export const App = connect(
  mapStateToProps,
  { actionCreator1, actionCreator2 }
)(_App);
```

**mapStateToProps:**
```typescript
const mapStateToProps = (state: StoreState): { todos: Todo[] } => {
  return { todos: state.todos };
};
```

**Props interface:**
```typescript
interface AppProps {
  todos: Todo[];
  fetchTodos: () => void;
}
```

**Class component:**
```typescript
class _App extends React.Component<AppProps> {
  render() {
    this.props.todos;      // Todo[]
    this.props.fetchTodos(); // Function
  }
}
```
