# 23. Type Definition Files Error dan Solusi Workaround

## 1. Inti Pembahasan (TL;DR)

Video ini membahas **error TypeScript** yang muncul saat menghubungkan Redux Thunk action creator (`fetchTodos`) ke React component menggunakan `connect()` dari React-Redux. **Root cause:** Type definition files dari React-Redux tidak mengerti apa itu **Redux Thunk action creator** (function yang mengembalikan function, bukan object). React-Redux mengharapkan semua action creators mengembalikan **plain object** `{ type, payload }`, tapi `fetchTodos` adalah **thunk** yang mengembalikan `(dispatch) => Promise<void>`. **Solusi workaround:** Ubah tipe `fetchTodos` dari `typeof fetchTodos` menjadi `Function` untuk menenangkan TypeScript compiler. Ini bukan solusi ideal, tapi realita saat bekerja dengan type definition files yang belum perfect.

---

## 2. Visualisasi Konsep (Type System)

### 2.1. Perbedaan Normal Action Creator vs Thunk Action Creator

```
┌─────────────────────────────────────────────────────────────────────┐
│  NORMAL ACTION CREATOR vs THUNK ACTION CREATOR                       │
└─────────────────────────────────────────────────────────────────────┘

NORMAL ACTION CREATOR (deleteTodo)
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  export const deleteTodo = (id: number): DeleteTodoAction => {      │
│    return {                                                         │
│      type: ActionTypes.DELETE_TODO,                                │
│      payload: id                                                    │
│    };                                                               │
│  };                                                                 │
│                                                                     │
│  Tipe: (id: number) => DeleteTodoAction                             │
│                                                                     │
│  deleteTodo(123)                                                    │
│  ↓                                                                  │
│  { type: 'DELETE_TODO', payload: 123 }  ← Plain object              │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘

THUNK ACTION CREATOR (fetchTodos)
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  export const fetchTodos = (): AppThunk<Promise<void>> => async   │
│    (dispatch) => {                                                  │
│      const response = await axios.get<Todo[]>('/todos');            │
│      dispatch({ type: 'FETCH_TODOS', payload: response.data });     │
│    }                                                                │
│  };                                                                 │
│                                                                     │
│  Tipe: () => (dispatch: Dispatch) => Promise<void>                  │
│                                                                     │
│  fetchTodos()                                                       │
│  ↓                                                                  │
│  (dispatch) => { ... }  ← Function, BUKAN object!                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.2. Error Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│  ERROR FLOW DI CONNECT() FUNCTION                                   │
└─────────────────────────────────────────────────────────────────────┘

STEP 1: Kita Menulis Kode Ini
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  export const App = connect(                                        │
│    mapStateToProps,                                                 │
│    { fetchTodos, deleteTodo }  ← mapDispatchToProps                 │
│  )(_App);                                                           │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
STEP 2: React-Redux Mengecek Tipe mapDispatchToProps
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  React-Redux Expectation:                                          │
│  "Semua action creators harus mengembalikan plain object"           │
│                                                                     │
│  deleteTodo: ✓ OK!                                                  │
│    - (id: number) => DeleteTodoAction                              │
│    - Mengembalikan { type, payload }                               │
│                                                                     │
│  fetchTodos: ✗ ERROR!                                               │
│    - () => (dispatch) => Promise<void>                             │
│    - Mengembalikan FUNCTION, bukan object!                         │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
STEP 3: TypeScript Compiler Error
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Error Message:                                                    │
│  "Type 'Promise<void>' provides no match for signature             │
│   'Promise<Action<any>>'"                                           │
│                                                                     │
│  Artinya:                                                          │
│  "Hei! fetchTodos mengembalikan Promise<void>,                     │
│   tapi aku expect Promise<Action<any>>!"                           │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.3. Type Mismatch Comparison Table

| Aspect | Normal Action Creator (`deleteTodo`) | Thunk Action Creator (`fetchTodos`) | React-Redux Expectation |
|--------|--------------------------------------|-------------------------------------|-------------------------|
| **Return Type** | `DeleteTodoAction` (object) | `(dispatch) => Promise<void>` (function) | Plain object action |
| **Tipe Fungsi** | Synchronous | Asynchronous (thunk) | Synchronous |
| **Di-Dispatch** | Langsung ke reducer | Intersepsi oleh redux-thunk middleware | Langsung ke reducer |
| **Type Definition** | ✓ Compatible | ✗ **NOT Compatible** | Hanya mengerti plain action |
| **Error di connect()** | Tidak error | **TypeScript error!** | N/A |

---

## 3. Penjelasan Detail (Step-by-Step)

### 3.1. Masalah Utama: Type Definition Files

**Apa itu Type Definition Files?**
- File dengan ekstensi `.d.ts`
- Berisi definisi tipe untuk library JavaScript
- Contoh: `react-redux.d.ts`, `redux.d.ts`, `redux-thunk.d.ts`

**Masalahnya:**
```
React-Redux Type Definitions
│
├─ "Saya hanya mengerti action creators yang mengembalikan object!"
│
└─ Redux Thunk itu apa? Saya tidak kenal!
```

**Realita:**
- Type definition files dibuat oleh komunitas
- Tidak selalu perfect atau up-to-date
- Kadang tidak mengerti library eksternal (seperti Redux Thunk)

### 3.2. Analisis Error Message

**Full Error:**
```typescript
Argument of type 'typeof _App' is not assignable to parameter of type
'ComponentType<Matching<{ todos: Todo[]; } & {
  fetchTodos: () => Promise<void>;
  deleteTodo: (id: number) => DeleteTodoAction;
}, ClassAttributes<_App> & AppProps>>'.
```

**Breakdown:**

1. **"Argument of type 'typeof _App'"**
   - Component class `_App` yang kita pass ke `connect()`

2. **"not assignable to parameter"**
   - Tipe `_App` tidak cocok dengan yang diharapkan `connect()`

3. **"fetchTodos: () => Promise<void>"**
   - React-Redux melihat fetchTodos sebagai fungsi yang mengembalikan Promise<void>
   - Tapi React-Redux mengharapkan fungsi yang mengembalikan **Action object**

4. **"provides no match for signature"**
   - Tanda kurang cocok antara harapan dan kenyataan

### 3.3. Mengapa deleteTodo Tidak Error?

**Lihat tipe deleteTodo:**
```typescript
// Action creator
export const deleteTodo = (id: number): DeleteTodoAction => {
  return { type: ActionTypes.DELETE_TODO, payload: id };
};

// Tipe inferred: (id: number) => DeleteTodoAction
// DeleteTodoAction = { type: string; payload: number }
```

✅ **Cocok dengan ekspektasi React-Redux:**
- Mengembalikan plain object
- Punya property `type`
- Punya property `payload`
- Tidak ada Promise, tidak ada function

**Lihat tipe fetchTodos:**
```typescript
// Thunk action creator
export const fetchTodos = (): AppThunk<Promise<void>> => async (dispatch) => {
  const response = await axios.get<Todo[]>('/todos');
  dispatch({ type: 'FETCH_TODOS', payload: response.data });
};

// Tipe inferred: () => (dispatch: Dispatch) => Promise<void>
//                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
//                    Mengembalikan FUNCTION, bukan object!
```

❌ **TIDAK cocok dengan ekspektasi React-Redux:**
- Mengembalikan **function** (thunk)
- Bukan plain object
- Mengandung Promise (async operation)

### 3.4. Solusi Workaround: "Cheat" dengan `Function`

**Kode Sebelum (Error):**
```typescript
interface AppProps {
  todos: Todo[];
  fetchTodos: typeof fetchTodos;  // ← TypeScript error!
  deleteTodo: typeof deleteTodo;
}
```

**Kode Sesudah (Workaround):**
```typescript
interface AppProps {
  todos: Todo[];
  fetchTodos: Function;  // ← "Cheat" dengan tipe generik
  deleteTodo: typeof deleteTodo;
}
```

**Mengapa ini berhasil?**

✅ **Alasan:**
1. **`Function` adalah tipe generik** yang mencakup semua fungsi
2. **React-Redux puas** karena tidak ada tipe spesifik yang bertentangan
3. **Runtime tetap berjalan** karena fetchTodos tetap dipanggil dengan benar

❌ **Konsekuensi:**
1. **Kehilangan type safety** untuk fetchTodos
2. **Tidak ada autocomplete** yang akurat untuk parameter/return value
3. **Manual checking** diperlukan saat menggunakan fetchTodos

### 3.5. Testing di Browser

Setelah menerapkan workaround:

```typescript
// 1. Klik tombol "Fetch"
// → fetchTodos() dipanggil
// → API call ke /api/todos
// → Data ditampilkan

// 2. Klik pada salah satu todo
// → onTodoClick(todo.id) dipanggil
// → deleteTodo(id) dipanggil
// → Todo menghilang dari list
```

✅ **Verifikasi:**
- Fetch berfungsi dengan baik
- Delete berfungsi dengan baik
- Tidak ada runtime error
- TypeScript error hilang

---

## 4. Bedah Kode & Error

### 4.1. Kode Sebelum Workaround

**interface AppProps:**
```typescript
interface AppProps {
  todos: Todo[];
  fetchTodos: typeof fetchTodos;  // ❌ Error!
  deleteTodo: typeof deleteTodo;
}
```

**TypeScript Error:**
```typescript
Error: Type 'typeof _App' is not assignable to parameter...

Mouse over _App shows:
- fetchTodos: () => Promise<void>
- Expected: () => Action<any>

Type mismatch:
- Actual:   Promise<void>
- Expected: Promise<Action<any>>
```

### 4.2. Kode Sesudah Workaround

**interface AppProps:**
```typescript
interface AppProps {
  todos: Todo[];
  fetchTodos: Function;  // ✅ No error!
  deleteTodo: typeof deleteTodo;
}
```

**Hasil:**
```typescript
✅ TypeScript error hilang
✅ Connect berhasil menerima _App
✅ Component berfungsi di runtime
⚠️  Kehilangan type safety untuk fetchTodos
```

### 4.3. Perbandingan Type Inference

**Dengan `typeof fetchTodos`:**
```typescript
const props: AppProps = {
  fetchTodos: async (dispatch) => {
    // TypeScript tahu ini adalah AppThunk
    // Ada autocomplete untuk dispatch
    // Return type: Promise<void>
  }
};
```

**Dengan `Function`:**
```typescript
const props: AppProps = {
  fetchTodos: async (dispatch) => {
    // TypeScript hanya tahu ini adalah "Function"
    // Tidak ada autocomplete yang akurat
    // Return type: any
  }
};
```

---

## 5. Konsep Kunci dari Context7

### 5.1. Redux Thunk dengan TypeScript

**Dari dokumentasi Redux Thunk:**

```typescript
// Thunk action creator mengembalikan function
function makeASandwichWithSecretSauce(forPerson) {
  // Return function yang menerima dispatch
  return function (dispatch) {
    return fetchSecretSauce().then(
      sauce => dispatch(makeASandwich(forPerson, sauce)),
      error => dispatch(apologize('The Sandwich Shop', forPerson, error)),
    )
  }
}

// Bisa di-dispatch seperti action biasa
store.dispatch(makeASandwichWithSecretSauce('Me'))
```

**TypeScript Type untuk Thunk:**
```typescript
type AppThunk<ReturnType = void> = (
  dispatch: Dispatch<Action>,
  getState: () => State
) => ReturnType;

export const fetchTodos = (): AppThunk<Promise<void>> => async (dispatch) => {
  const response = await axios.get<Todo[]>('/todos');
  dispatch({ type: 'FETCH_TODOS', payload: response.data });
};
```

### 5.2. React-Redux connect() dengan Thunk

**Masalah dengan Type Definitions:**

```typescript
// React-Redux type definition mengharapkan:
type ActionCreator = (...args: any[]) => Action<any>;

// Tapi thunk adalah:
type ThunkCreator = (...args: any[]) => (dispatch) => any;

// Tidak cocok! ❌
```

**Solusi Modern (Redux Toolkit):**
```typescript
// Dengan Redux Toolkit, masalah ini teratasi
import { createAsyncThunk } from '@reduxjs/toolkit';

export const fetchTodos = createAsyncThunk(
  'todos/fetch',
  async () => {
    const response = await axios.get('/todos');
    return response.data;
  }
);

// createAsyncThunk menghasilkan action creators
// yang compatible dengan React-Redux connect()
```

### 5.3. ResolveThunks Type Helper

**Dari React-Redux type definitions:**

```typescript
// Helper untuk menangani thunk di mapDispatchToProps
type ResolveThunks<TDispatchProps> = {
  [K in keyof TDispatchProps]: HandleThunkActionCreator<TDispatchProps[K]>
};
```

**Masalahnya:**
- Type helper ini ada di type definitions
- Tapi tidak selalu bekerja perfect dengan custom thunk types
- Kadang perlu manual type casting

---

## 6. Realitas Type Definition Files

### 6.1. Mengapa Masalah Ini Terjadi?

**Alasan:**

1. **React-Redux dibuat untuk Redux "standard":**
   - Action = plain object
   - Action creator = function yang mengembalikan plain object

2. **Redux Thunk adalah "middleware" tambahan:**
   - Mengubah perilaku standar Redux
   - Mengizinkan action berupa function
   - Tidak selalu tercakup dalam type definitions

3. **Type definitions sering tertinggal:**
   - Library JavaScript baru → Type definitions menyusul
   - Fitur baru → Type definitions update kemudian
   - Kompleksitas meningkat → Type definitions belum perfect

### 6.2. Trade-off: Type Safety vs Pragmatisme

| Pendekatan | Keuntungan | Kerugian |
|-----------|-----------|---------|
| **Strict Typing** | Type safety penuh | Banyak error, sulit setup |
| **Workaround (Function)** | Kode berjalan, error hilang | Kehilangan type safety |
| **Redux Toolkit** | Best of both worlds | Perlu refactor kode |

**Pilihan instruktur:**
- Menggunakan workaround `Function` untuk melanjutkan development
- Menerima kehilangan type safety sebagian
- Fokus pada fungsionalitas aplikasi

### 6.3. Best Practice Modern

**Jangan gunakan Redux Thunk + React-Redux lama:**

❌ **Cara Lama (Masalah Type):**
```typescript
export const fetchTodos = (): AppThunk<Promise<void>> => async (dispatch) => {
  const response = await axios.get('/todos');
  dispatch({ type: 'FETCH_TODOS', payload: response.data });
};

interface AppProps {
  fetchTodos: Function;  // Workaround!
}
```

✅ **Cara Modern (Redux Toolkit):**
```typescript
import { createAsyncThunk } from '@reduxjs/toolkit';

export const fetchTodos = createAsyncThunk(
  'todos/fetch',
  async () => {
    const response = await axios.get('/todos');
    return response.data;
  }
);

// Tipe otomatis inferred dengan benar!
interface AppProps {
  fetchTodos: typeof fetchTodos;  // ✅ No error!
}
```

---

## 7. Ringkasan

### Checklist Solusi

✅ **Identifikasi Masalah:**
- [x] fetchTodos adalah thunk, bukan normal action creator
- [x] React-Redux type definitions tidak mengerti thunk
- [x] Error muncul pada `connect()` call

✅ **Implementasi Workaround:**
- [x] Ubah `fetchTodos: typeof fetchTodos` → `fetchTodos: Function`
- [x] TypeScript error hilang
- [x] Runtime berfungsi normal

✅ **Testing:**
- [x] Fetch todos bekerja
- [x] Delete todo bekerja
- [x] UI berfungsi sesuai ekspektasi

⚠️ **Trade-off Diterima:**
- [x] Kehilangan type safety untuk fetchTodos
- [x] Perlu manual checking saat menggunakan fetchTodos
- [x] Bisa di-improve dengan Redux Toolkit di masa depan

---

## 8. Apa Selanjutnya?

Menurut instruktur, video berikutnya akan membahas:

1. **Loading State saat Fetching:**
   - Menampilkan pesan "Loading..." saat mengambil data
   - Menggunakan state untuk tracking loading status
   - Update UI untuk memberikan feedback ke user

2. **Implementation:**
   - Menambah property `loading` ke state
   - Dispatch action loading state
   - Conditional rendering berdasarkan loading state

**Fokus saat ini:**
- Memahami keterbatasan type definition files
- Menggunakan workaround pragmatis
- Melanjutkan development tanpa terblokir error

---

**Referensi:**
- Redux Thunk Documentation: Async action creators
- React-Redux Type Definitions: connect() API
- Transkrip Kursus React + Redux + TypeScript
- Context7: /reduxjs/redux-thunk
- Context7: /reduxjs/react-redux
