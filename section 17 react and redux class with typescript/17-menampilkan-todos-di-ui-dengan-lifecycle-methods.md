# Menampilkan Todos di UI dengan Lifecycle Methods dan Event Handlers

## 1. Inti Pembahasan (TL;DR)

Video ini menyelesaikan fungsionalitas aplikasi dengan (1) Memanggil `fetchTodos()` di `componentDidMount()` untuk testing, (2) Membuat button dengan onClick handler untuk memanggil `fetchTodos()`, (3) Membuat helper method `renderList()` yang mengembalikan `JSX.Element[]` untuk render todos, dan (4) Menggunakan `this.props.todos.map()` untuk iterate dan render setiap todo. Semua methods diberikan type annotation yang proper: lifecycle method `void`, event handler `() => void`, dan helper method `(): JSX.Element[]`. Aplikasi sekarang bisa fetch todos dari API dan menampilkannya di layar!

---

## 2. Visualisasi Konsep (Type System)

### Lifecycle Method untuk Data Fetching

```
┌─────────────────────────────────────────────────────────────────┐
│      COMPONENT LIFECYCLE & DATA FETCHING                         │
└─────────────────────────────────────────────────────────────────┘

COMPONENT MOUNTING FLOW:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  1. Constructor                                                 │
│     → Initialize state                                          │
│                                                                 │
│  2. render()                                                    │
│     → Initial render dengan props/state saat ini                │
│                                                                 │
│  3. componentDidMount() ← Kita gunakan ini!                      │
│     → Component sudah di-DOM                                    │
│     → Safe untuk fetch data                                     │
│     → Panggil this.props.fetchTodos()                           │
│                                                                 │
│  4. Action creator fetch data                                   │
│     → Axios request ke API                                      │
│     → Dispatch action dengan data                               │
│                                                                 │
│  5. Reducer update state                                        │
│     → Redux store berubah                                       │
│                                                                 │
│  6. Component re-render                                          │
│     → Props berubah (todos ter-update)                          │
│     → render() dipanggil lagi                                   │
│     → UI menampilkan data baru                                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Event Handler dengan Arrow Function

```
┌─────────────────────────────────────────────────────────────────┐
│      EVENT HANDLER BINDING PATTERN                              │
└─────────────────────────────────────────────────────────────────┘

CLASS METHOD BINDING:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  class _App extends React.Component<AppProps> {                │
│                                                                 │
│    // Arrow function = auto-bound!                              │
│    onButtonClick = () => {                                     │
│      this.props.fetchTodos();  // ✅ 'this' terikat dengan benar│
│    };                                                          │
│                                                                 │
│    render() {                                                  │
│      return (                                                  │
│        <button onClick={this.onButtonClick}>                   │
│          Fetch                                                 │
│        </button>                                               │
│      );                                                        │
│    }                                                           │
│  }                                                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


KENAPA ARROW FUNCTION?
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  ❌ REGULAR FUNCTION (tidak auto-bound):                        │
│  onButtonClick() { }                                           │
│                                                                 │
│  <button onClick={this.onButtonClick}>  ← 'this' undefined!    │
│                                                                 │
│  Perlu manual bind:                                             │
│  this.onButtonClick = this.onButtonClick.bind(this);            │
│                                                                 │
│  ✅ ARROW FUNCTION (auto-bound):                                │
│  onButtonClick = () => { }                                     │
│                                                                 │
│  <button onClick={this.onButtonClick}>  ← 'this' terikat!       │
│                                                                 │
│  Tidak perlu manual bind!                                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Helper Method untuk Rendering List

```
┌─────────────────────────────────────────────────────────────────┐
│      RENDER LIST HELPER METHOD                                   │
└─────────────────────────────────────────────────────────────────┘

METHOD SIGNATURE:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  renderList = (): JSX.Element[] => {                           │
│    return this.props.todos.map(todo => (                       │
│      <div key={todo.id}>{todo.title}</div>                     │
│    ));                                                         │
│  };                                                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


BREAKDOWN:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  1. Return type: JSX.Element[]                                  │
│     → Method mengembalikan array of JSX elements                │
│     → Setiap element adalah <div> dengan todo                   │
│                                                                 │
│  2. this.props.todos.map()                                     │
│     → Iterate over array of Todo                                │
│     → Transform setiap Todo ke JSX element                      │
│                                                                 │
│  3. <div key={todo.id}>                                        │
│     → Render div untuk setiap todo                              │
│     → Key untuk React reconciliation                            │
│     → todo.title untuk display                                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Type Annotations untuk Methods

```
┌─────────────────────────────────────────────────────────────────┐
│      TYPE ANNOTATIONS BERBEDA UNTUK SETIAP METHOD               │
└─────────────────────────────────────────────────────────────────┘

LIFECYCLE METHOD:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  componentDidMount = (): void => {                              │
│    this.props.fetchTodos();                                     │
│  };                                                            │
│                     ^^^^                                        │
│                     Return void (tidak return apa-apa)          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


EVENT HANDLER:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  onButtonClick = (): void => {                                 │
│    this.props.fetchTodos();                                     │
│  };                                                            │
│               ^^^^                                              │
│               Return void (event handler tidak return value)    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘


HELPER METHOD (returns JSX):
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  renderList = (): JSX.Element[] => {                           │
│    return this.props.todos.map(...);                            │
│  };                                                            │
│                   ^^^^^^^^^^^^^^                                │
│                   Return array of JSX elements                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 3.1 Testing dengan componentDidMount

**Langkah 1: Tambahkan lifecycle method untuk testing**

**Di file: `src/components/App.tsx`**
```typescript
class _App extends React.Component<AppProps> {
  componentDidMount = (): void => {
    this.props.fetchTodos();
  };

  render() {
    return (
      <div>
        <div>Count: {this.props.todos.length}</div>
      </div>
    );
  }
}
```

**Penjelasan:**
- `componentDidMount()` dipanggil setelah component di-render ke DOM
- Safe place untuk fetch data
- Panggil `this.props.fetchTodos()` untuk fetch todos

**Verifikasi:**
1. Buka browser DevTools → Network tab
2. Lihat request ke `https://jsonplaceholder.typicode.com/todos`
3. Response berisi 200 todos

**Verifikasi Redux store:**
```typescript
render() {
  console.log(this.props.todos);  // Cek di DevTools console

  return (
    <div>
      <div>Count: {this.props.todos.length}</div>
    </div>
  );
}
```
- Setelah fetch, `this.props.todos` berisi array of Todo
- Console log menunjukkan data berhasil di-store

### 3.2 Membersihkan Testing Code

**Sebelum lanjut:**
```typescript
// Remove componentDidMount:
// componentDidMount = (): void => {
//   this.props.fetchTodos();
// };

// Remove console.log from render:
// render() {
//   console.log(this.props.todos);
//   ...
// }
```

**Kenapa?**
- Testing selesai, sekarang kita mau fetch via button click
- Kode jadi cleaner

### 3.3 Membuat Button untuk Fetch Todos

**Langkah 2: Ganti text dengan button**

```typescript
render() {
  return (
    <div>
      <button onClick={this.onButtonClick}>
        Fetch
      </button>
    </div>
  );
}
```

**Penjelasan:**
- Button dengan text "Fetch"
- onClick handler: `this.onButtonClick`
- Handler akan memanggil `fetchTodos()`

### 3.4 Membuat Event Handler Method

**Langkah 3: Define onButtonClick handler**

```typescript
class _App extends React.Component<AppProps> {
  onButtonClick = (): void => {
    this.props.fetchTodos();
  };

  render() {
    return (
      <div>
        <button onClick={this.onButtonClick}>
          Fetch
        </button>
      </div>
    );
  }
}
```

**Penjelasan event handler:**

**1. Arrow function:**
```typescript
onButtonClick = () => { }
```
- Arrow function = auto-bound ke class instance
- `'this'` selalu merujuk ke component

**2. Type annotation:**
```typescript
: void
```
- Return type `void` (tidak return value)
- Event handler umumnya void

**3. Call action creator:**
```typescript
this.props.fetchTodos();
```
- Panggil action creator yang di-supply via connect
- Action creator dispatch thunk untuk fetch data

### 3.5 Membuat Helper Method renderList

**Langkah 4: Create renderList method**

```typescript
renderList = (): JSX.Element[] => {
  return this.props.todos.map((todo: Todo) => {
    return (
      <div key={todo.id}>
        {todo.title}
      </div>
    );
  });
};
```

**Penjelasan method:**

**1. Return type:**
```typescript
: JSX.Element[]
```
- Mengembalikan array of JSX elements
- Setiap element adalah `<div>` dengan todo

**2. Map over todos:**
```typescript
this.props.todos.map((todo: Todo) => { })
```
- Iterate over array of Todo
- Transform setiap Todo ke JSX element

**3. Return JSX element:**
```typescript
return (
  <div key={todo.id}>
    {todo.title}
  </div>
);
```
- Render div dengan todo.title
- `key={todo.id}` untuk React reconciliation
- `todo.title` menampilkan judul todo

### 3.6 Memanggil renderList di render()

**Langkah 5: Use renderList in render method**

```typescript
render() {
  return (
    <div>
      <button onClick={this.onButtonClick}>
        Fetch
      </button>
      {this.renderList()}
    </div>
  );
}
```

**Penjelasan:**
- `{this.renderList()}` - Call helper method
- Hasil: Array of div elements dengan todos
- React render array sebagai sibling elements

**Output di browser:**
```
[Fetch]

delectus aut autem
quis ut nam facilis et officia qui
fugiat veniam minus
et porro tempora
... (200 todos total)
```

### 3.7 TypeScript Annotations untuk Methods

**Complete type annotations:**

```typescript
class _App extends React.Component<AppProps> {
  // Lifecycle method - void
  componentDidMount = (): void => {
    // Testing code
  };

  // Event handler - void
  onButtonClick = (): void => {
    this.props.fetchTodos();
  };

  // Helper method - returns JSX.Element[]
  renderList = (): JSX.Element[] => {
    return this.props.todos.map((todo: Todo) => {
      return (
        <div key={todo.id}>
          {todo.title}
        </div>
      );
    });
  };

  // Render method - JSX.Element
  render(): JSX.Element {
    return (
      <div>
        <button onClick={this.onButtonClick}>
          Fetch
        </button>
        {this.renderList()}
      </div>
    );
  }
}
```

**Breakdown:**
- `componentDidMount = (): void => {}` - Lifecycle, no return
- `onButtonClick = (): void => {}` - Event handler, no return
- `renderList = (): JSX.Element[] => {}` - Helper, returns JSX array
- `render(): JSX.Element {}` - Render, returns single JSX element

---

## 4. Bedah Kode & Implementasi

### 4.1 Complete File: src/components/App.tsx (Final)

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
  // Event handler
  onButtonClick = (): void => {
    this.props.fetchTodos();
  };

  // Helper method untuk render list
  renderList = (): JSX.Element[] => {
    return this.props.todos.map((todo: Todo) => {
      return (
        <div key={todo.id}>
          {todo.title}
        </div>
      );
    });
  };

  // Render method
  render(): JSX.Element {
    return (
      <div>
        <button onClick={this.onButtonClick}>
          Fetch
        </button>
        {this.renderList()}
      </div>
    );
  }
}

export const App = connect(
  mapStateToProps,
  { fetchTodos }
)(_App);
```

### 4.2 Event Handler Flow

**Step-by-step flow:**

**1. User clicks button:**
```typescript
<button onClick={this.onButtonClick}>
```

**2. Handler dipanggil:**
```typescript
onButtonClick = (): void => {
  this.props.fetchTodos();
};
```

**3. Action creator dipanggil:**
```typescript
// Di actions/index.ts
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

**4. Thunk executes:**
- Axios request ke API
- Dispatch action dengan payload

**5. Reducer updates:**
```typescript
// Di reducers/todosReducer.ts
case ActionTypes.FETCH_TODOS:
  return action.payload;  // Todo[]
```

**6. Component re-renders:**
- Props berubah (todos ter-update)
- `render()` dipanggil lagi
- `renderList()` menampilkan todos baru

### 4.3 Render List dengan TypeScript

**Type-safe map:**

```typescript
renderList = (): JSX.Element[] => {
  return this.props.todos.map((todo: Todo) => {
    // todo ✅ Type: Todo
    // todo.id ✅ Type: number
    // todo.title ✅ Type: string
    // todo.completed ✅ Type: boolean

    return (
      <div key={todo.id}>
        {todo.title}
      </div>
    );
  });
};
```

**Benefits:**
- Autocomplete untuk `todo.` properties
- Type checking untuk access properties
- Error jika typo property name

### 4.4 Key Property untuk Lists

**Kenapa perlu key?**

```typescript
// ❌ Without key (warning):
this.props.todos.map((todo: Todo) => {
  return <div>{todo.title}</div>;
});
// Warning: Each child in a list should have a unique "key" prop

// ✅ With key (correct):
this.props.todos.map((todo: Todo) => {
  return <div key={todo.id}>{todo.title}</div>;
});
```

**Purpose of key:**
- React butuh identifier unik untuk setiap element di list
- Untuk efficient reconciliation (update DOM)
- `todo.id` adalah unique identifier

---

## 5. Referensi dari Context7: React Lifecycle & Events

### 5.1 Lifecycle Methods - componentDidMount

```javascript
componentDidMount() {
  // Fetch data, set up subscriptions, etc.
}
```

**Description:**
- Called after component mounts (added to DOM)
- Use for side effects like data fetching
- Safe untuk API calls

### 5.2 Class Component dengan State dan Events

```javascript
import { Component } from 'react';

export default class Counter extends Component {
  state = {
    name: 'Taylor',
    age: 42,
  };

  handleNameChange = (e) => {
    this.setState({
      name: e.target.value
    });
  }

  handleAgeChange = () => {
    this.setState({
      age: this.state.age + 1
    });
  };

  render() {
    return (
      <>
        <input
          value={this.state.name}
          onChange={this.handleNameChange}
        />
        <button onClick={this.handleAgeChange}>
          Increment age
        </button>
        <p>Hello, {this.state.name}. You are {this.state.age}.</p>
      </>
    );
  }
}
```

**Pattern:**
- Arrow function untuk auto-bind
- Event handlers update state
- Re-render pada state change

### 5.3 Event Handler dengan TypeScript

```typescript
import { useState } from 'react';

export default function Form() {
  const [value, setValue] = useState("Change me");

  function handleChange(event: React.ChangeEvent<HTMLInputElement>) {
    setValue(event.currentTarget.value);
  }

  return (
    <>
      <input value={value} onChange={handleChange} />
      <p>Value: {value}</p>
    </>
  );
}
```

**Type annotation:**
- `React.ChangeEvent<HTMLInputElement>` untuk input events
- Generic type sesuai element type

---

## 6. Best Practices

### ✅ DO's (Lakukan)

**1. Gunakan arrow function untuk methods:**
```typescript
onButtonClick = () => { }
```

**2. Type annotation untuk methods:**
```typescript
onButtonClick = (): void => { }
renderList = (): JSX.Element[] => { }
```

**3. Gunakan key untuk list rendering:**
```typescript
{this.props.todos.map((todo: Todo) => (
  <div key={todo.id}>{todo.title}</div>
))}
```

**4. Helper methods untuk complex rendering:**
```typescript
renderList = (): JSX.Element[] => {
  return this.props.todos.map(...);
};
```

**5. Event handlers dipanggil tanpa parentheses:**
```typescript
<button onClick={this.onButtonClick}>  // ✅ Correct
<button onClick={this.onButtonClick()}>  // ❌ Wrong (immediate call)
```

### ❌ DON'Ts (Hindari)

**1. Jangan gunakan regular function untuk handlers:**
```typescript
// ❌ Wrong:
onButtonClick() { }

// ✅ Correct:
onButtonClick = () => { }
```

**2. Jangan lupa type annotations:**
```typescript
// ❌ Wrong:
renderList() { }

// ✅ Correct:
renderList = (): JSX.Element[] => { }
```

**3. Jangan lupa key untuk lists:**
```typescript
// ❌ Wrong:
this.props.todos.map(todo => <div>{todo.title}</div>)

// ✅ Correct:
this.props.todos.map(todo => <div key={todo.id}>{todo.title}</div>)
```

**4. Jangan call handler di render:**
```typescript
// ❌ Wrong:
<button onClick={this.onButtonClick()}>  // Immediate call!

// ✅ Correct:
<button onClick={this.onButtonClick}>  // Function reference
```

---

## 7. Comparison: Method Types

### Lifecycle Method
```typescript
componentDidMount = (): void => {
  // Side effects: fetch data, subscriptions
};
```
- Dipanggil otomatis oleh React
- Tidak return value

### Event Handler
```typescript
onButtonClick = (): void => {
  // Handle user interaction
};
```
- Dipanggil saat event occur
- Tidak return value

### Helper Method
```typescript
renderList = (): JSX.Element[] => {
  // Return JSX elements
};
```
- Dipanggil secara manual
- Return JSX elements

---

## 8. Troubleshooting

### Error 1: 'this' is undefined

**Problem:**
```typescript
onButtonClick() {
  this.props.fetchTodos();
  // Error: 'this' is undefined
}
```

**Solution:**
```typescript
// Gunakan arrow function:
onButtonClick = () => {
  this.props.fetchTodos();
};
```

### Error 2: Key warning

**Problem:**
```
Warning: Each child in a list should have a unique "key" prop
```

**Solution:**
```typescript
// Tambahkan key:
this.props.todos.map((todo: Todo) => (
  <div key={todo.id}>{todo.title}</div>
));
```

### Error 3: Type annotations missing

**Problem:**
```typescript
renderList() {
  // Implicit 'any' type
}
```

**Solution:**
```typescript
renderList = (): JSX.Element[] => {
  // Explicit type
};
```

---

## 9. Summary Checklist

Setelah video ini, Anda harus punya:

- [ ] ✅ `componentDidMount()` untuk testing (lalu dihapus)
- [ ] ✅ Button dengan "Fetch" text
- [ ] ✅ `onButtonClick` event handler dengan arrow function
- [ ] ✅ Handler memanggil `this.props.fetchTodos()`
- [ ] ✅ `renderList()` helper method
- [ ] ✅ `renderList()` return type `JSX.Element[]`
- [ ] ✅ `this.props.todos.map()` untuk iterate
- [ ] ✅ `<div key={todo.id}>` untuk setiap todo
- [ ] ✅ `{this.renderList()}` di render method
- [ ] ✅ Aplikasi fetch dan display 200 todos!

**Kode final (`src/components/App.tsx`):**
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
  onButtonClick = (): void => {
    this.props.fetchTodos();
  };

  renderList = (): JSX.Element[] => {
    return this.props.todos.map((todo: Todo) => {
      return (
        <div key={todo.id}>
          {todo.title}
        </div>
      );
    });
  };

  render(): JSX.Element {
    return (
      <div>
        <button onClick={this.onButtonClick}>
          Fetch
        </button>
        {this.renderList()}
      </div>
    );
  }
}

export const App = connect(
  mapStateToProps,
  { fetchTodos }
)(_App);
```

**🎉 MILESTONE:** Aplikasi berfungsi penuh!
- Fetch todos dari API ✅
- Display todos di UI ✅
- Full type safety ✅

**Progress:**
- [x] Action creator ✅
- [x] Reducer ✅
- [x] Connect ✅
- [x] Fetch & display ✅
- [ ] Delete todo feature (next video)

**Next:** Menambahkan fitur delete todo! 🚀

---

## 10. Quick Reference

**Event handler pattern:**
```typescript
onButtonClick = (): void => {
  this.props.fetchTodos();
};

<button onClick={this.onButtonClick}>Fetch</button>
```

**Render list helper:**
```typescript
renderList = (): JSX.Element[] => {
  return this.props.todos.map((todo: Todo) => (
    <div key={todo.id}>{todo.title}</div>
  ));
};
```

**Method type annotations:**
```typescript
lifecycleMethod = (): void => { }
eventHandler = (): void => { }
helperMethod = (): JSX.Element[] => { }
render = (): JSX.Element => { }
```
