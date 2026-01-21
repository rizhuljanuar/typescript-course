# 22. Wiring Up Delete Todo Action - Menghubungkan Action ke UI

## 1. Inti Pembahasan (TL;DR)

Video ini adalah **lanjutan praktis** dari materi Type Guard di Reducer. Instruktur menjelaskan langkah-langkah untuk menghubungkan fungsi `deleteTodo` yang sudah dibuat sebelumnya ke dalam komponen React (`App.tsx`). Prosesnya meliputi: menambah import, update interface props, membuat handler method (`onTodoClick`), menambahkan event listener di JSX, dan menghubungkan action creator melalui `connect()` dari React-Redux. Di akhir, muncul **TypeScript error** yang akan dibahas di video berikutnya tentang Type Definition Files.

---

## 2. Visualisasi Konsep (Type System)

### 2.1. Alur Data dari User Click ke Redux Store

```
┌─────────────────────────────────────────────────────────────────────┐
│  ALUR DELETE TODO DARI UI KE REDUX STORE                            │
└─────────────────────────────────────────────────────────────────────┘

USER INTERACTION
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  1. User klik pada todo di layar                                    │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
COMPONENT EVENT HANDLER
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  <div onClick={() => this.onTodoClick(todo.id)}>                   │
│                                                                     │
│  2. Event onClick memanggil onTodoClick(todo.id)                   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
CLASS METHOD (onTodoClick)
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  onTodoClick = (id: number): void => {                              │
│    this.props.deleteTodo(id);  ← Memanggil action creator          │
│  };                                                                 │
│                                                                     │
│  3. Method menerima id dan memanggil props.deleteTodo              │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
REACT-REDUX CONNECT (mapDispatchToProps)
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  export const App = connect(                                        │
│    mapStateToProps,                                                 │
│    { fetchTodos, deleteTodo }  ← mapDispatchToProps object         │
│  )(_App);                                                           │
│                                                                     │
│  4. connect() menghubungkan deleteTodo ke dispatch                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
ACTION CREATOR
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  export const deleteTodo = (id: number): DeleteTodoAction => {      │
│    return {                                                         │
│      type: ActionTypes.DELETE_TODO,                                │
│      payload: id                                                    │
│    };                                                               │
│  };                                                                 │
│                                                                     │
│  5. Action creator mengembalikan action object                     │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
REDUX STORE & REDUCER
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  case ActionTypes.DELETE_TODO:                                      │
│    return state.filter(todo => todo.id !== action.payload);         │
│                                                                     │
│  6. Reducer menghapus todo dan return state baru                    │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
COMPONENT RE-RENDER
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  7. State berubah → Component re-render dengan todo yang sudah      │
│     dihapus                                                          │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.2. Perbandingan mapDispatchToProps Pattern

| Pattern | Syntax | TypeScript Support | Kapan Digunakan |
|---------|--------|-------------------|-----------------|
| **Object Shorthand** | `{ deleteTodo }` | ✅ Best for `typeof deleteTodo` | Tidak butuh props dependency |
| **Function Form** | `(dispatch) => ({ deleteTodo: (id) => dispatch(deleteTodo(id)) })` | ✅ Manual typing | Butuh props dependency |
| **bindActionCreators** | `bindActionCreators({ deleteTodo }, dispatch)` | ✅ Explicit binding | Advanced use cases |

### 2.3. Struktur Props dengan TypeScript

```
┌─────────────────────────────────────────────────────────────────────┐
│  APP PROPS INTERFACE                                               │
└─────────────────────────────────────────────────────────────────────┘

interface AppProps {
  // State dari mapStateToProps
  todos: Todo[];

  // Action creators dari mapDispatchToProps
  fetchTodos: typeof fetchTodos;     ← Type inference!
  deleteTodo: typeof deleteTodo;     ← Type inference!
}
```

**Mengapa `typeof` digunakan?**
```typescript
// Action creator dengan tipe eksplisit:
export const deleteTodo = (id: number): DeleteTodoAction => {
  return { type: ActionTypes.DELETE_TODO, payload: id };
};

// typeof deleteTodo = (id: number) => DeleteTodoAction
// Jadi props.deleteTodo akan memiliki tipe yang sama persis!
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 3.1. Langkah 1: Menambah Import

**File: `App.tsx`**

```typescript
// Sebelum:
import { Todo, fetchTodos } from '../actions';

// Sesudah:
import { Todo, fetchTodos, deleteTodo } from '../actions';
```

**Penjelasan:**
- Import `deleteTodo` action creator yang sudah dibuat di file actions
- TypeScript akan memvalidasi bahwa `deleteTodo` memang ada di file actions

### 3.2. Langkah 2: Update Interface AppProps

```typescript
// Sebelum:
interface AppProps {
  todos: Todo[];
  fetchTodos: () => Promise<void>;  // Tipe manual
}

// Sesudah:
interface AppProps {
  todos: Todo[];
  fetchTodos: typeof fetchTodos;    // Type inference dari action creator
  deleteTodo: typeof deleteTodo;    // Type inference dari action creator
}
```

**Kenapa menggunakan `typeof`?**

✅ **Keuntungan Type Inference:**
1. **Single Source of Truth:** Tipe diambil langsung dari implementasi action creator
2. **Otomatis Update:** Jika signature `deleteTodo` berubah, props otomatis ikut berubah
3. **Less Code:** Tidak perlu menulis ulang tipe manually
4. **Type Safety:** Mencegah mismatch antara action creator dan props

❌ **Tanpa `typeof` (Manual Typing):**
```typescript
// Rawan error jika signature berubah!
interface AppProps {
  deleteTodo: (id: number) => DeleteTodoAction;
}
```

### 3.3. Langkah 3: Membuat Handler Method `onTodoClick`

```typescript
// Ditempatkan setelah onButtonClick method
onTodoClick = (id: number): void => {
  this.props.deleteTodo(id);
};
```

**Penjelasan:**
- **Arrow function class property:** Tidak perlu manual binding di constructor
- **Parameter `id: number`:** ID todo yang akan dihapus
- **Return type `void`:** Method ini tidak mengembalikan nilai
- **Memanggil `this.props.deleteTodo(id)`:** Dispatch action ke Redux store

**Alur:**
```
onClick event → onTodoClick(id) → this.props.deleteTodo(id) → dispatch → reducer → state update
```

### 3.4. Langkah 4: Menambahkan onClick Handler di JSX

**Sebelum:**
```typescript
renderList(): JSX.Element[] {
  return this.props.todos.map((todo: Todo) => {
    return <div key={todo.id}>{todo.title}</div>;
  });
}
```

**Sesudah:**
```typescript
renderList(): JSX.Element[] {
  return this.props.todos.map((todo: Todo) => {
    return (
      <div onClick={() => this.onTodoClick(todo.id)} key={todo.id}>
        {todo.title}
      </div>
    );
  });
}
```

**Perubahan Penting:**
1. **Arrow function di onClick:**
   ```typescript
   onClick={() => this.onTodoClick(todo.id)}
   ```
   - Menggunakan arrow function untuk passing parameter
   - `todo.id` dilewatkan sebagai argument ke `onTodoClick`

2. **Kapan event dipanggil:**
   - Saat user klik div todo
   - `this.onTodoClick(todo.id)` dieksekusi
   - ID todo dikirim ke Redux store

**Alternatif yang lebih optimal (dengan `.bind`):**
```typescript
<div onClick={this.onTodoClick.bind(this, todo.id)} key={todo.id}>
```

### 3.5. Langkah 5: Menghubungkan ke React-Redux Connect

**File: `App.tsx` (bagian bawah)**

```typescript
// mapStateToProps (tetap sama)
const mapStateToProps = (state: { todos: Todo[] }) => {
  return { todos: state.todos };
};

// mapDispatchToProps dengan Object Shorthand
export const App = connect(
  mapStateToProps,
  { fetchTodos, deleteTodo }  // ← Object shorthand!
)(_App);
```

**Penjelasan `mapDispatchToProps` Object Shorthand:**

✅ **Cara Kerja:**
1. React-Redux menerima object berisi action creators
2. Secara otomatis membungkusnya dengan `bindActionCreators`
3. Setiap action creator terhubung ke `dispatch` function
4. Component menerima action creators sebagai props yang sudah "di-dispatch"

**Setara dengan:**
```typescript
// Versi function manual (lebih verbose)
const mapDispatchToProps = (dispatch: any) => ({
  fetchTodos: () => dispatch(fetchTodos()),
  deleteTodo: (id: number) => dispatch(deleteTodo(id))
});

export const App = connect(mapStateToProps, mapDispatchToProps)(_App);
```

---

## 4. Bedah Kode & Error

### 4.1. Kode Lengkap App.tsx Setelah Perubahan

```typescript
import React, { Component } from 'react';
import { connect } from 'react-redux';
import { Todo, fetchTodos, deleteTodo } from '../actions';

// 1. Interface Props dengan type inference
interface AppProps {
  todos: Todo[];
  fetchTodos: typeof fetchTodos;
  deleteTodo: typeof deleteTodo;
}

class _App extends Component<AppProps> {
  // 2. Handler untuk button click (fetch todos)
  onButtonClick = (): void => {
    this.props.fetchTodos();
  };

  // 3. Handler untuk todo click (delete todo)
  onTodoClick = (id: number): void => {
    this.props.deleteTodo(id);
  };

  // 4. Render list dengan onClick handler
  renderList(): JSX.Element[] {
    return this.props.todos.map((todo: Todo) => {
      return (
        <div onClick={() => this.onTodoClick(todo.id)} key={todo.id}>
          {todo.title}
        </div>
      );
    });
  }

  render() {
    return (
      <div>
        <button onClick={this.onButtonClick}>Fetch</button>
        {this.renderList()}
      </div>
    );
  }
}

// 5. Connect ke Redux store
const mapStateToProps = (state: { todos: Todo[] }) => {
  return { todos: state.todos };
};

export const App = connect(
  mapStateToProps,
  { fetchTodos, deleteTodo }
)(_App);
```

### 4.2. TypeScript Error yang Muncul

**Error Message:**
```typescript
Argument of type 'typeof _App' is not assignable to parameter of type
'ComponentType<Matching<{ todos: Todo[]; } & {
  fetchTodos: () => Promise<void>;
  deleteTodo: (id: number) => DeleteTodoAction;
}, ClassAttributes<_App> & AppProps>>'.
```

**Apa artinya?**

🔍 **Analisis Error:**
1. **Type mismatch antara expectation dan actual:**
   - React-Redux mengharapkan tipe tertentu untuk component
   - Tipe yang kita berikan (`typeof _App`) tidak cocok

2. **Root cause:**
   - Masalah pada definisi tipe dari `connect()`
   - Hubungan antara `mapStateToProps` dan `mapDispatchToProps` dengan `AppProps`
   - Perlu definisi tipe yang lebih presisi (dibahas di video berikutnya)

3. **Solusi (di video berikutnya):**
   - Type Definition Files
   - Membuat tipe yang lebih eksplisit untuk `connect()`
   - Memperbaiki inferred types dari React-Redux

**Di mana error terlihat:**
```typescript
// Error muncul di baris ini:
export const App = connect(
  mapStateToProps,
  { fetchTodos, deleteTodo }
)(_App);  // ← TypeScript complaint di sini!
```

### 4.3. Verifikasi Tipe deleteTodo

**Action Creator Definition:**
```typescript
// actions/todos.ts
export const deleteTodo = (id: number): DeleteTodoAction => {
  return {
    type: ActionTypes.DELETE_TODO,
    payload: id
  };
};
```

**Type Inference Result:**
```typescript
typeof deleteTodo
// = (id: number) => DeleteTodoAction
```

**Interface Props:**
```typescript
interface AppProps {
  deleteTodo: typeof deleteTodo;
  // deleteTodo: (id: number) => DeleteTodoAction  ← Expanded form
}
```

**Penggunaan di Component:**
```typescript
this.props.deleteTodo(123);  // ✅ OK - 123 adalah number
this.props.deleteTodo("123"); // ❌ Error - "123" adalah string, bukan number
```

---

## 5. Konsep Kunci dari Context7 (React-Redux Official Docs)

### 5.1. mapDispatchToProps Patterns

**Pattern 1: Object Shorthand (Yang Kita Gunakan)**
```typescript
const mapDispatchToProps = {
  addTodo,
  deleteTodo,
  toggleTodo
};

export default connect(null, mapDispatchToProps)(TodoApp);
```
✅ **Keuntungan:**
- Clean syntax
- React-Redux otomatis memanggil `bindActionCreators`
- Tidak perlu manual dispatch

**Pattern 2: Function Form**
```typescript
const mapDispatchToProps = (dispatch) => ({
  addTodo: (text) => dispatch(addTodo(text)),
  deleteTodo: (id) => dispatch(deleteTodo(id))
});
```
✅ **Keuntungan:**
- Kontrol penuh
- Bisa menambahkan logic sebelum dispatch
- Bisa menggunakan `ownProps`

**Pattern 3: bindActionCreators**
```typescript
import { bindActionCreators } from 'redux';

function mapDispatchToProps(dispatch) {
  return bindActionCreators({ increment, decrement, reset }, dispatch);
}
```
✅ **Keuntungan:**
- Explicit binding
- Berguna untuk advanced scenarios

### 5.2. Type Safety dengan React-Redux

**Inferred Props from connect():**
```typescript
// connect() otomatis meng-infer tipe props
type PropsFromRedux = ReturnType<typeof mapStateToProps> &
  ReturnType<typeof mapDispatchToProps>;

interface OwnProps {
  // Props dari parent
}

type AppProps = PropsFromRedux & OwnProps;
```

**Type Guards dengan Action Creators:**
```typescript
// Dengan typeof, kita dapat type inference yang akurat
const mapDispatchToProps = {
  deleteTodo: deleteTodo  // Tipe: (id: number) => DeleteTodoAction
};

// Props akan memiliki tipe yang persis sama
props.deleteTodo(123);  // ✅ Type-safe!
```

---

## 6. Ringkasan Perubahan Kode

### Checklist Implementasi

✅ **Import:**
- [x] Tambah `deleteTodo` ke import statement

✅ **Interface:**
- [x] Tambah `deleteTodo: typeof deleteTodo` ke `AppProps`

✅ **Methods:**
- [x] Buat `onTodoClick` handler method
- [x] Return type: `void`

✅ **JSX:**
- [x] Tambah `onClick={() => this.onTodoClick(todo.id)}`
- [x] Jangan lupa `key={todo.id}` untuk React

✅ **Connect:**
- [x] Tambah `deleteTodo` ke object `mapDispatchToProps`
- [x] Pastikan object shorthand digunakan

⚠️ **Error yang Dihadapi:**
- TypeScript error pada `connect()`
- Akan dibahas di video berikutnya: **Type Definition Files**

---

## 7. Apa Selanjutnya?

Menurut instruktur, video berikutnya akan membahas:
1. **Mengapa error muncul** pada connect function
2. **Type Definition Files** untuk memperbaiki tipe
3. **Cara membuat tipe yang lebih presisi** untuk React-Redux connect
4. **Solusi praktis** untuk menghilangkan error TypeScript

**Saat ini, fokus pada:**
- Memahami alur data dari UI ke Redux store
- Pattern `mapDispatchToProps` dengan object shorthand
- Type inference dengan `typeof` untuk action creators

---

**Referensi:**
- React-Redux Documentation: connect() API
- Redux Documentation: bindActionCreators
- Transkrip Kursus React + Redux + TypeScript
- Context7: /reduxjs/react-redux
- Context7: /reduxjs/redux
