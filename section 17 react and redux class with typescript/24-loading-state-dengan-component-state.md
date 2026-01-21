# 24. Loading State dengan Component Level State

## 1. Inti Pembahasan (TL;DR)

Video ini menambahkan **fitur loading state** ke aplikasi Todo untuk memberikan feedback visual saat data sedang di-fetch. Instruktur menjelaskan dua pendekatan: (1) **Cara "Right"** dengan Redux state (manage loading status di Redux store), dan (2) **Cara yang dipilih** dengan component-level state untuk tujuan pembelajaran. Implementasi meliputi: membuat interface `AppState`, inisialisasi state di constructor, set `fetching: true` saat tombol diklik, dan menggunakan `componentDidUpdate()` untuk mendeteksi ketika todos berhasil di-fetch lalu set `fetching: false`. Hasilnya: teks "Loading..." muncul sebentar saat fetch berlangsung.

---

## 2. Visualisasi Konsep (Type System)

### 2.1. Perbandingan Redux State vs Component State

```
┌─────────────────────────────────────────────────────────────────────┐
│  MANAJEMEN LOADING STATE - DUA PENDekatan                           │
└─────────────────────────────────────────────────────────────────────┘

APPROACH 1: REDUX STATE (The "Right" Way)
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Redux Store Structure:                                             │
│  {                                                                  │
│    todos: Todo[],                                                   │
│    loading: boolean  ← Loading status di sini                      │
│  }                                                                  │
│                                                                     │
│  Flow:                                                              │
│  1. Dispatch FETCH_TODOS_REQUEST    → loading: true                │
│  2. Fetch data dari API                                           │
│  3. Dispatch FETCH_TODOS_SUCCESS    → loading: false               │
│                                                                     │
│  Keuntungan:                                                       │
│  ✓ Single source of truth                                          │
│  ✓ Bisa diakses dari semua components                              │
│  ✓ Easy to debug dengan Redux DevTools                             │
│  ✓ Consistent dengan Redux pattern                                 │
│                                                                     │
│  Kerugian:                                                         │
│  ✗ More boilerplate (actions, reducers)                            │
│  ✗ Overkill untuk UI-only state                                    │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘

APPROACH 2: COMPONENT STATE (Pilihan Instruktur)
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Component State:                                                   │
│  {                                                                  │
│    fetching: boolean  ← Loading status di component                │
│  }                                                                  │
│                                                                     │
│  Flow:                                                              │
│  1. onClick → setState({ fetching: true })                         │
│  2. Fetch data dari API (via Redux thunk)                          │
│  3. componentDidUpdate → setState({ fetching: false })             │
│                                                                     │
│  Keuntungan:                                                       │
│  ✓ Simple & straightforward                                        │
│  ✓ Bagus untuk contoh pembelajaran                                 │
│  ✓ Tidak perlu actions/reducers tambahan                           │
│  ✓ Encapsulated dalam component                                     │
│                                                                     │
│  Kerugian:                                                         │
│  ✗ Hanya bisa diakses di component ini                             │
│  ✗ Tidak terlihat di Redux DevTools                                │
│  ✗ Bukan Redux best practice                                       │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.2. Alur Loading State Implementation

```
┌─────────────────────────────────────────────────────────────────────┐
│  ALUR LOADING STATE DARI CLICK SELESAI                             │
└─────────────────────────────────────────────────────────────────────┘

USER CLICK
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  [Fetch Button] ← User klik                                        │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
onButtonClick() METHOD
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  onButtonClick = (): void => {                                      │
│    this.setState({ fetching: true });  ← Set loading ON            │
│    this.props.fetchTodos();                                         │
│  };                                                                 │
│                                                                     │
│  State: { fetching: true }                                          │
│  UI: "Loading..."                                                   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
FETCHTODOS() THUNK ACTION
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  API call ke /api/todos...                                          │
│  [========--------] 50%                                             │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
REDUX STORE UPDATE
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Reducer menerima data                                             │
│  State: { todos: [...200 todos...] }                               │
│  Component menerima props baru                                     │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
componentDidUpdate() LIFECYCLE
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  componentDidUpdate(prevProps: AppProps) {                         │
│    if (!prevProps.todos.length && this.props.todos.length) {       │
│      this.setState({ fetching: false });  ← Set loading OFF        │
│    }                                                               │
│  }                                                                 │
│                                                                     │
│  Deteksi: Props berubah dari kosong → ada data                     │
│  State: { fetching: false }                                         │
│  UI: List todos muncul                                              │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.3. Lifecycle Methods Sequence

```
┌─────────────────────────────────────────────────────────────────────┐
│  LIFECYCLE METHODS & STATE CHANGES                                 │
└─────────────────────────────────────────────────────────────────────┘

Initial Mount
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  constructor()                                                     │
│  ↓                                                                  │
│  state = { fetching: false }  ← Initial state                      │
│  ↓                                                                  │
│  render()  ← Initial render                                         │
│  ↓                                                                  │
│  componentDidMount()                                                │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘

User Click → Fetch
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  onButtonClick()                                                   │
│  ↓                                                                  │
│  setState({ fetching: true })                                      │
│  ↓                                                                  │
│  render()  ← Re-render dengan "Loading..."                          │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘

Fetch Complete
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Redux store updates (todos filled)                                 │
│  ↓                                                                  │
│  Component receives new props                                       │
│  ↓                                                                  │
│  componentDidUpdate(prevProps)  ← Deteksi perubahan props           │
│  ↓                                                                  │
│  setState({ fetching: false })                                      │
│  ↓                                                                  │
│  render()  ← Final render dengan todos                              │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 3.1. Langkah 1: Membuat Interface untuk Component State

**File: `src/components/App.tsx`**

```typescript
// Di atas class definition
interface AppState {
  fetching: boolean;
}
```

**Penjelasan:**
- `AppState` mendefinisikan bentuk state internal component
- Property `fetching: boolean` untuk tracking loading status
- Terpisah dari `AppProps` (yang dari Redux)
- Hanya digunakan untuk internal component state

**Perbedaan Props vs State:**
```typescript
// Props → Data dari luar (Redux store, parent component)
interface AppProps {
  todos: Todo[];           // Dari mapStateToProps
  fetchTodos: Function;    // Dari mapDispatchToProps
}

// State → Data internal component
interface AppState {
  fetching: boolean;       // Internal loading status
}
```

### 3.2. Langkah 2: Update Generic Type di Class Component

**Sebelum:**
```typescript
class _App extends React.Component<AppProps> {
  // State tidak ter-typing dengan strict
}
```

**Sesudah:**
```typescript
class _App extends React.Component<AppProps, AppState> {
  //                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  //                  Props type, State type
}
```

**Dua Generic Arguments:**
1. **First generic (`AppProps`):** Tipe untuk props
2. **Second generic (`AppState`):** Tipe untuk state

**Konsekuensi:**
- State HARUS diinisialisasi di constructor
- Tidak bisa gunakan `state = { fetching: false }` langsung
- TypeScript akan enforce struktur state sesuai interface

### 3.3. Langkah 3: Inisialisasi State di Constructor

**Kode:**
```typescript
constructor(props: AppProps) {
  super(props);
  this.state = { fetching: false };
}
```

**Penjelasan:**
- **`constructor(props: AppProps)`**: Constructor menerima props dengan tipe `AppProps`
- **`super(props)`:** Wajib memanggil constructor parent class (React.Component)
- **`this.state = { fetching: false }`**: Inisialisasi state sesuai interface `AppState`

**Kenapa di Constructor?**
```
Karena kita mendefinisikan interface AppState sebagai generic kedua,
React mengharapkan state diinisialisasi di constructor, bukan sebagai
class property.

Dua cara untuk inisialisasi state:

CARA 1: Constructor (WAJIB jika pakai interface)
  constructor(props) {
    super(props);
    this.state = { fetching: false };
  }

CARA 2: Class Property (TANPA interface)
  state = { fetching: false };  // ← TypeScript override state property
```

### 3.4. Langkah 4: Set Loading ON saat Button Click

**Kode:**
```typescript
onButtonClick = (): void => {
  this.setState({ fetching: true });   // ← Set loading ON
  this.props.fetchTodos();
};
```

**Alur:**
1. User klik button "Fetch"
2. `onButtonClick()` dipanggil
3. `setState({ fetching: true })` → State berubah
4. React schedule re-render
5. UI menampilkan "Loading..."
6. `fetchTodos()` dipanggil (thunk action)

**Timing:**
```
Click → setState(true) → Re-render → Show "Loading..."
                                     ↓
                                  API call starts...
```

### 3.5. Langkah 5: Deteksi Fetch Complete dengan componentDidUpdate

**Kode:**
```typescript
componentDidUpdate = (prevProps: AppProps): void => {
  if (!prevProps.todos.length && this.props.todos.length) {
    this.setState({ fetching: false });
  }
};
```

**Penjelasan:**
- **`componentDidUpdate(prevProps: AppProps)`**: Lifecycle method setelah update
- **Parameter `prevProps`**: Props dari render SEBELUMnya
- **Logic**: "Jika sebelumnya kosong, sekarang ada data → fetch selesai!"

**Breakdown Kondisi:**
```typescript
if (!prevProps.todos.length && this.props.todos.length)
//   ^^^^^^^^^^^^^^^^^^^^^^^   ^^^^^^^^^^^^^^^^^^^^^^^^
//   Sebelumnya: kosong          Sekarang: ada data
//
// Artinya: Data baru saja di-fetch!
```

**Contoh Scenario:**
```
Render 1:
  prevProps (not available yet)
  this.props.todos = []
  State: { fetching: false }

↓ User klik button

Render 2 (saat fetching):
  prevProps.todos = []
  this.props.todos = []
  State: { fetching: true }  ← "Loading..." tampil

↓ API selesai, Redux update

Render 3 (fetch complete):
  prevProps.todos = []       ← Sebelumnya kosong
  this.props.todos = [200]   ← Sekarang ada data!
  componentDidUpdate terpanggil
  Kondisi: !0 && 200 = true
  setState({ fetching: false })  ← Loading selesai

Render 4 (final):
  State: { fetching: false }
  Todos ditampilkan
```

### 3.6. Langkah 6: Conditional Rendering di Render Method

**Kode:**
```typescript
render() {
  return (
    <div>
      {this.state.fetching ? 'Loading...' : null}
      <button onClick={this.onButtonClick}>Fetch</button>
      {this.renderList()}
    </div>
  );
}
```

**Penjelasan:**
- **`this.state.fetching`**: Cek state loading
- **`'Loading...'`**: Tampilkan teks jika true
- **`null`**: Tampilkan apa-apa jika false

**Alternatif dengan helper function:**
```typescript
renderLoading = (): JSX.Element | null => {
  if (this.state.fetching) {
    return <div>Loading...</div>;
  }
  return null;
};

render() {
  return (
    <div>
      {this.renderLoading()}
      <button onClick={this.onButtonClick}>Fetch</button>
      {this.renderList()}
    </div>
  );
}
```

---

## 4. Bedah Kode & Implementasi

### 4.1. Kode Lengkap dengan Loading State

**File: `src/components/App.tsx`**

```typescript
import React, { Component } from 'react';
import { connect } from 'react-redux';
import { Todo, fetchTodos, deleteTodo } from '../actions';

// Interface untuk props (dari Redux)
interface AppProps {
  todos: Todo[];
  fetchTodos: Function;  // Workaround dari video sebelumnya
  deleteTodo: typeof deleteTodo;
}

// Interface untuk state (internal component)
interface AppState {
  fetching: boolean;
}

class _App extends Component<AppProps, AppState> {
  // Constructor untuk inisialisasi state
  constructor(props: AppProps) {
    super(props);
    this.state = { fetching: false };
  }

  // Event handler untuk button click
  onButtonClick = (): void => {
    this.setState({ fetching: true });  // Set loading ON
    this.props.fetchTodos();
  };

  // Handler untuk todo click (delete)
  onTodoClick = (id: number): void => {
    this.props.deleteTodo(id);
  };

  // Lifecycle method untuk deteksi fetch complete
  componentDidUpdate = (prevProps: AppProps): void => {
    // Jika sebelumnya kosong, sekarang ada data
    if (!prevProps.todos.length && this.props.todos.length) {
      this.setState({ fetching: false });  // Set loading OFF
    }
  };

  // Helper method untuk render list
  renderList = (): JSX.Element[] => {
    return this.props.todos.map((todo: Todo) => {
      return (
        <div onClick={() => this.onTodoClick(todo.id)} key={todo.id}>
          {todo.title}
        </div>
      );
    });
  };

  // Main render method
  render() {
    return (
      <div>
        {/* Conditional loading text */}
        {this.state.fetching ? 'Loading...' : null}

        <button onClick={this.onButtonClick}>Fetch</button>

        {/* Render list of todos */}
        {this.renderList()}
      </div>
    );
  }
}

// Redux connection
const mapStateToProps = (state: { todos: Todo[] }) => {
  return { todos: state.todos };
};

export const App = connect(
  mapStateToProps,
  { fetchTodos, deleteTodo }
)(_App);
```

### 4.2. Type Annotations Breakdown

**Class Declaration:**
```typescript
class _App extends Component<AppProps, AppState>
//                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^
//                    Component<Props, State>
```

**Constructor:**
```typescript
constructor(props: AppProps)
//              ^^^^^^^^^^^^^
//              Tipe parameter props
{
  super(props);
  this.state = { fetching: false };
  //          ^^^^^^^^^^^^^^^^^^^^^^
  //          Type: AppState (ter-infer dari generic)
}
```

**componentDidUpdate:**
```typescript
componentDidUpdate = (prevProps: AppProps): void => {
//                       ^^^^^^^^^^^^^^^
//                       Tipe parameter (props dari render sebelumnya)
  if (!prevProps.todos.length && this.props.todos.length) {
    this.setState({ fetching: false });
  }
};
```

**setState Calls:**
```typescript
this.setState({ fetching: true });
//             ^^^^^^^^^^^^^^^^^^^^
//             Partial<AppState> (object dengan property fetching)

this.setState({ fetching: false });
//             ^^^^^^^^^^^^^^^^^^^
//             Partial<AppState>
```

### 4.3. Testing di Browser

**Expected Behavior:**
1. **Initial State:** Tidak ada loading text
2. **Click Fetch:**
   - Loading text muncul (sebentar, karena API cepat)
   - Setelah fraction of second, todos muncul
   - Loading text hilang
3. **Click Todo:**
   - Todo menghilang (delete functionality)
   - Tidak ada loading text (karena bukan fetch operation)

**Catatan dari Instruktur:**
```
"Fetching that list of todos is generally very fast.
So the loading text is probably going to only display for
like a fraction of a second."
```

---

## 5. Konsep Kunci dari Context7

### 5.1. React Lifecycle Methods - componentDidUpdate

**Dari dokumentasi React:**

```typescript
componentDidUpdate(prevProps, prevState, snapshot?) {
  // Dipanggil setelah update
  // Bisa compare prevProps dan this.props
  // Bisa compare prevState dan this.state
}
```

**Use Cases:**
- **React to props changes:** Ketika props berubah
- **React to state changes:** Ketika state berubah
- **Network requests:** Fetch data berdasarkan props baru
- **DOM updates:** Manual DOM manipulation setelah render

**Best Practices:**
```typescript
componentDidUpdate(prevProps: AppProps) {
  // ✅ GOOD: Cek kondisi sebelum update
  if (prevProps.todos.length !== this.props.todos.length) {
    // Do something...
  }

  // ❌ BAD: setState tanpa kondisi (infinite loop!)
  this.setState({ fetching: false });
}
```

### 5.2. Redux Pattern untuk Loading State

**Dari dokumentasi Redux Toolkit:**

```typescript
interface PostsState {
  posts: Post[];
  status: 'idle' | 'pending' | 'succeeded' | 'failed';
  error: string | null;
}

// Di extraReducers:
builder.addCase(fetchPosts.pending, (state) => {
  state.status = 'pending';
});
builder.addCase(fetchPosts.fulfilled, (state, action) => {
  state.status = 'succeeded';
  state.posts = action.payload;
});
builder.addCase(fetchPosts.rejected, (state, action) => {
  state.status = 'failed';
  state.error = action.error.message;
});
```

**Comparison dengan Component State:**

| Aspect | Redux State | Component State |
|--------|------------|-----------------|
| **Scope** | Global (bisa diakses semua components) | Local (hanya di component ini) |
| **Debugging** | Redux DevTools | React DevTools |
| **Boilerplate** | More (actions, reducers) | Less |
| **Use Case** | Shared application state | UI-only state |
| **Example** | `status: 'loading'` di store | `fetching: boolean` di component |

### 5.3. Display Loading States di React Component

**Pattern dengan Redux Toolkit:**

```typescript
export const PostsList = () => {
  const dispatch = useAppDispatch();
  const posts = useAppSelector(selectAllPosts);
  const postStatus = useAppSelector(selectPostsStatus);

  useEffect(() => {
    if (postStatus === 'idle') {
      dispatch(fetchPosts());
    }
  }, [postStatus, dispatch]);

  let content: ReactNode;

  if (postStatus === 'pending') {
    content = <Spinner text="Loading..." />;
  } else if (postStatus === 'succeeded') {
    content = posts.map(post => <PostExcerpt key={post.id} post={post} />);
  } else if (postStatus === 'rejected') {
    content = <div>{postsError}</div>;
  }

  return <section className="posts-list">{content}</section>;
};
```

**Pattern dengan Component State (Instruktur):**

```typescript
class _App extends Component<AppProps, AppState> {
  state = { fetching: false };

  onButtonClick = () => {
    this.setState({ fetching: true });
    this.props.fetchTodos();
  };

  componentDidUpdate = (prevProps: AppProps) => {
    if (!prevProps.todos.length && this.props.todos.length) {
      this.setState({ fetching: false });
    }
  };

  render() {
    return (
      <div>
        {this.state.fetching && <div>Loading...</div>}
        {/* ... */}
      </div>
    );
  }
}
```

---

## 6. Ringkasan

### Checklist Implementasi

✅ **Interface Definition:**
- [x] `interface AppState` dengan `fetching: boolean`
- [x] Generic type: `Component<AppProps, AppState>`

✅ **Constructor Initialization:**
- [x] `constructor(props: AppProps)`
- [x] `super(props)`
- [x] `this.state = { fetching: false }`

✅ **Loading State Management:**
- [x] Set `fetching: true` saat button click
- [x] Deteksi fetch complete di `componentDidUpdate`
- [x] Set `fetching: false` saat todos loaded

✅ **Conditional Rendering:**
- [x] Tampilkan "Loading..." jika `fetching: true`
- [x] Tampilkan `null` jika `fetching: false`

✅ **Testing:**
- [x] Loading text muncul sebentar saat fetch
- [x] Todos berhasil ditampilkan
- [x] Delete functionality masih berjalan

### Trade-off: Redux State vs Component State

| Aspect | Redux State (Best Practice) | Component State (Pilihan Instruktur) |
|--------|---------------------------|-------------------------------------|
| **Type Safety** | ✅ Full type coverage | ✅ Type-safe dengan interface |
| **Debugging** | ✅ Redux DevTools | ⚠️ React DevTools only |
| **Reusability** | ✅ Bisa di-share antar components | ❌ Local to this component |
| **Complexity** | ❌ More boilerplate | ✅ Simple & straightforward |
| **Learning Value** | ✅ Redux pattern | ✅ Component state fundamentals |
| **Appropriate Use** | Shared application state | UI-only, temporary state |

### Alasan Instruktur Memilih Component State:

> *"The only reason for that is that I just want you to have a reasonable example of how to use component level state."*

✅ **Tujuan Edukatif:**
- Menunjukkan cara menggunakan component state di class component
- Memberikan contoh yang sederhana dan mudah dipahami
- Tidak terlalu banyak boilerplate untuk materi pembelajaran

✅ **Context yang Tepat:**
- Loading state hanya digunakan di satu component
- Tidak perlu diakses dari component lain
- Bersifat sementara (hanya saat fetching)

---

## 7. Apa Selanjutnya?

Menurut instruktur, video berikutnya akan membahas:

1. **Overview Aplikasi:**
   - Review seluruh aplikasi yang sudah dibangun
   - Mengidentifikasi pola-pola penting
   - Summary big lessons dari course ini

2. **Big Lessons:**
   - Integrasi React + Redux + TypeScript
   - Type safety dengan Redux
   - Component lifecycle methods
   - State management patterns

**Pencapaian Saat Ini:**
- ✅ Fetch todos dari API
- ✅ Display todos di UI
- ✅ Delete todo functionality
- ✅ Loading state feedback
- ✅ Type-safe Redux integration

**Aplikasi Complete!** 🎉

---

**Referensi:**
- React Documentation: Lifecycle Methods
- Redux Toolkit Documentation: Async Logic & Loading States
- Transkrip Kursus React + Redux + TypeScript
- Context7: /facebook/react
- Context7: /reduxjs/redux
