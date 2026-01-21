# 21. Type Guard dalam Switch Statement Reducer

## 1. Inti Pembahasan (TL;DR)

Transkrip ini menjelaskan **magic di balik Redux + TypeScript**: bagaimana `switch statement` dalam reducer berfungsi sebagai **Type Guard** yang secara otomatis mempersempit (narrow) tipe data dari union type menjadi tipe spesifik. Sebelum masuk ke case, TypeScript hanya tahu `action` adalah union type (bisa jadi FetchTodos atau DeleteTodo). Tapi SETELAH masuk ke case tertentu, TypeScript tahu PERSIS tipe action-nya beserta payload-nya. Ini memungkinkan kita mengakses `action.payload` dengan aman tanpa error.

---

## 2. Visualisasi Konsep (Type System)

### 2.1. Perbandingan JavaScript vs TypeScript dalam Reducer

| Aspek | JavaScript (Tanpa Type) | TypeScript (Dengan Type Guard) |
|-------|-------------------------|--------------------------------|
| **Tipe Action sebelum switch** | `any` atau unknown | `Action` (union: `FetchTodosAction \| DeleteTodosAction`) |
| **Tipe Action di case `DELETE_TODO`** | Masih `any`, tidak ada kepastian | **Tipe spesifik: `DeleteTodosAction`** |
| **Akses ke payload** | Bisa saja typo, tidak dicek | **Type-safe:** `payload: number` (ID todo) |
| **Error pada build time** | Tidak ada | TypeScript akan memberi error jika salah akses property |

### 2.2. Diagram Alur Type Narrowing dalam Switch Statement

```
┌─────────────────────────────────────────────────────────────┐
│  ACTION MASUK KE REDUCER                                    │
│                                                             │
│  Type: Action = FetchTodosAction | DeleteTodosAction       │
│  (Union Type - TypeScript belum tahu yang mana)             │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│  SWITCH STATEMENT DENGAN ACTION.TYPE                        │
│                                                             │
│  switch (action.type) {                                     │
│    case ActionTypes.FETCH_TODOS:                            │
│      → TypeScript narrowing: Action = FetchTodosAction      │
│      break;                                                 │
│                                                             │
│    case ActionTypes.DELETE_TODO:  ◄── KITA DI SINI         │
│      → TypeScript narrowing: Action = DeleteTodosAction     │
│      → action.payload: number (ID todo)                     │
│      break;                                                 │
│  }                                                          │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│  DI DALAM CASE DELETE_TODO                                  │
│                                                             │
│  ✓ TypeScript TAHU PASTI:                                   │
│    - action.type === ActionTypes.DELETE_TODO                │
│    - action.payload: number                                 │
│    - Tidak ada kemungkinan tipe lain                        │
│                                                             │
│  ✓ Kita bisa AMAN mengakses:                                │
│    action.payload (ID todo yang akan dihapus)               │
└─────────────────────────────────────────────────────────────┘
```

### 2.3. Struktur Type Union Action

```
┌──────────────────────────────────────────────────────────┐
│  TYPE UNION "Action"                                      │
│                                                          │
│  type Action = FetchTodosAction | DeleteTodosAction;    │
│                                                          │
│  ├── FetchTodosAction                                    │
│  │   ├── type: "FETCH_TODOS"                            │
│  │   └── payload: Todo[] (array of todos)               │
│  │                                                      │
│  └── DeleteTodosAction  ◄── Type ini aktif di case ini  │
│      ├── type: "DELETE_TODO"                            │
│      └── payload: number (ID todo)                      │
└──────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 3.1. Menambahkan Case Baru di Switch Statement

Instruktur menambahkan case baru untuk menangani aksi hapus todo:

```typescript
case ActionTypes.DELETE_TODO:
  // Logika hapus todo akan di sini
  break;
```

**Poin Penting:**
- Setiap case dalam switch statement berkorespondensi dengan satu tipe action
- TypeScript menggunakan case statement ini untuk mempersempit tipe (type narrowing)

### 3.2. Fenomena Type Guard dalam Switch Statement

Ini adalah bagian **paling penting** dari transkrip:

**Sebelum Switch Statement:**
```typescript
// Di parameter reducer
function todosReducer(state: State, action: Action) {
  // TypeScript hanya tahu: action adalah union type
  // Bisa FetchTodosAction ATAU DeleteTodosAction
  // Belum tahu yang mana
}
```

**Setelah Masuk ke Case:**
```typescript
case ActionTypes.DELETE_TODO:
  // MAGIC! Sekarang TypeScript tahu PASTI:
  // action bertipe: DeleteTodosAction
  // action.payload bertipe: number (ID todo)
  // Tidak ada kemungkinan tipe lain!
```

**Mengapa bisa terjadi?**
1. **Switch statement sebagai Type Guard:** Switch dengan case berdasarkan `action.type` berfungsi sebagai type guard
2. **Logika TypeScript:** "Jika kita masuk ke case ini, berarti `action.type` PASTI sama dengan `ActionTypes.DELETE_TODO`"
3. **Konsekuensi:** Jika `action.type` pasti `DELETE_TODO`, maka object PASTI bertipe `DeleteTodosAction`
4. **Aman untuk payload:** Karena tipe sudah pasti, TypeScript mengizinkan akses ke `action.payload` dengan keyakinan penuh

### 3.3. Implementasi Logika Delete Todo

Setelah TypeScript tahu tipe pastinya, kita bisa menghapus todo dengan aman:

```typescript
case ActionTypes.DELETE_TODO:
  return state.filter((todo) => todo.id !== action.payload);
```

**Penjelasan:**
- `state.filter()`: Membuat array baru tanpa todo yang ID-nya cocok
- `todo.id !== action.payload`: Bandingkan ID todo dengan payload (ID yang akan dihapus)
- `action.payload` di sini sudah diketahui tipenya sebagai `number`

---

## 4. Bedah Kode & Error

### 4.1. Demonstrasi Type Narrowing (Dari Transkrip)

**Sebelum Case Statement (Mouse over action):**
```typescript
function reducer(state: State, action: Action) {
  // Mouse over 'action' di sini:
  // TypeScript menampilkan: "action: Action"
  // Yang artinya: FetchTodosAction | DeleteTodosAction
}
```

**Setelah Masuk ke Case (Mouse over action):**
```typescript
case ActionTypes.DELETE_TODO:
  // Mouse over 'action' di sini:
  // TypeScript menampilkan: "action: DeleteTodosAction"
  // Tipe sudah dipersempit (narrowed)!

  // Dan sekarang TypeScript tahu:
  // action.type === ActionTypes.DELETE_TODO
  // action.payload: number
```

### 4.2. Kode Lengkap Reducer dengan Delete Logic

```typescript
// Type alias untuk union dari semua action
type Action = FetchTodosAction | DeleteTodosAction;

// Reducer dengan type guard melalui switch statement
function todosReducer(state: State = initialState, action: Action): State {
  switch (action.type) {
    case ActionTypes.FETCH_TODOS:
      return action.payload; // action: FetchTodosAction

    case ActionTypes.DELETE_TODO:
      // ✓ Type narrowing terjadi di sini!
      // TypeScript tahu action adalah DeleteTodosAction
      // ✓ action.payload: number (ID todo)
      return state.filter((todo: Todo) => todo.id !== action.payload);

    default:
      return state;
  }
}
```

### 4.3. Apa yang Terjadi Jika Melanggar Tipe?

```typescript
case ActionTypes.DELETE_TODO:
  // ERROR! TypeScript tidak mengizinkan ini:
  // console.log(action.payload.someMethod());

  // ✓ BENAR - payload adalah number:
  const todoIdToDelete: number = action.payload;

  // ✓ BENAR - filter array dengan number:
  return state.filter(todo => todo.id !== todoIdToDelete);
```

---

## 5. Konsep Kunci dari Context7 (Redux Official Docs)

Berdasarkan dokumentasi Redux resmi tentang TypeScript:

### 5.1. Pattern Legacy vs Modern

**Pattern Legacy (Sedang Kita Pelajari):**
```typescript
// Manual type definitions untuk setiap action
interface AddTodoAction {
  type: typeof ADD_TODO
  text: string
  id: string
}

interface ToggleTodoAction {
  type: typeof TOGGLE_TODO
  id: string
}

// Union type dari semua action
export type TodoActions = AddTodoAction | ToggleTodoAction
```

**Modern dengan Redux Toolkit:**
```typescript
// Redux Toolkit otomatis membuat type-safe actions
const todoAdded = createAction<Todo>('todos/todoAdded');

// Method .match() berfungsi sebagai type guard
if (todoAdded.match(someUnknownAction)) {
  // someUnknownAction sekarang bertipe PayloadAction<Todo>
  console.log(someUnknownAction.payload.text);
}
```

### 5.2. Keuntungan Type Guard dalam Reducer

1. **Type Safety:** Compiler TypeScript memberi error jika salah akses property
2. **Autocomplete:** IDE bisa memberikan saran yang tepat untuk `action.payload`
3. **Refactoring Aman:** Jika tipe action berubah, TypeScript akan menandai semua tempat yang perlu diperbaiki
4. **Prevent Runtime Errors:** Error ketahuan saat development, bukan saat runtime

---

## 6. Ringkasan

### Apa yang Dipelajari dari Transkrip Ini?

✅ **Switch Statement = Type Guard:** Switch berdasarkan `action.type` secara otomatis mempersempit tipe union menjadi tipe spesifik

✅ **Implicit Type Narrowing:** Tanpa perlu menulis type guard manual (seperti `if` dengan `instanceof`), switch statement sudah melakukan narrowing untuk kita

✅ **Magic Redux + TypeScript:** Kombinasi union type (`type Action = ...`) dengan switch statement menciptakan sistem type-safe yang sangat elegan

✅ **Payload Access yang Aman:** Di dalam case spesifik, kita bisa mengakses `action.payload` dengan keyakinan penuh akan tipenya

### Langkah Selanjutnya (Menurut Instruktur)

Transkrip diakhiri dengan janji untuk melanjutkan di video berikutnya:
- Memanggil action creator yang sesuai ketika user mengklik todo di UI
- Menghubungkan UI dengan action delete yang baru kita buat

---

**Referensi:**
- Redux Official Documentation: UsageWithTypescript.md
- Transkrip Kursus React + Redux + TypeScript
- Context7: /reduxjs/redux
