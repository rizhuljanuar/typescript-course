# Section 17: React dan Redux dengan TypeScript

## 1. Inti Pembahasan (TL;DR)

Bagian ini membahas cara mengintegrasikan **TypeScript** dengan **React** dan **Redux**. TypeScript membantu menghilangkan kesalahan umum (seperti typo pada action types), memberikan kejelasan tentang tipe data yang mengalir di aplikasi, dan mempermudah refactoring. Namun, ada tantangan seperti definisi tipe yang tidak stabil, banyaknya generics, kompleksitas imports, dan ketidakcocokan antara sifat fungsional Redux dengan sifat berbasis class TypeScript.

---

## 2. Visualisasi Konsep

### Tabel Perbandingan: JavaScript vs TypeScript dalam React & Redux

| Aspek | JavaScript + React/Redux | TypeScript + React/Redux |
|-------|-------------------------|-------------------------|
| **Action Type Errors** | <span style="color:red">❌ Typo pada action types tidak terdeteksi sampai runtime</span> | <span style="color:green">✅ Error terdeteksi langsung saat compile-time</span> |
| **Data Flow Clarity** | <span style="color:red">❌ Tidak jelas tipe data dari Redux store</span> | <span style="color:green">✅ Tipe data terdokumentasi dengan jelas</span> |
| **Refactoring** | <span style="color:red">❌ Harus refactoring manual, rawan error</span> | <span style="color:green">✅ Editor memberi notifikasi otomatis perubahan yang diperlukan</span> |
| **Code Completion** | <span style="color:orange">⚠️ Terbatas</span> | <span style="color:green">✅ IntelliSense lengkap untuk props, state, actions</span> |

### Diagram Arsitektur TypeScript dalam React + Redux

```
┌─────────────────────────────────────────────────────────────────┐
│                    TypeScript Type Layer                         │
│  (Interface & Type Definitions untuk semua data)                │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                        React Components                          │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   Component  │    │   Component  │    │   Component  │      │
│  │   Props:     │    │   Props:     │    │   Props:     │      │
│  │   Interface  │    │   Interface  │    │   Interface  │      │
│  └──────────────┘    └──────────────┘    └──────────────┘      │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                         Redux Layer                              │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   Action     │    │   Reducer    │    │    Store     │      │
│  │   Creators   │───▶│   (Typed)    │───▶│   (Typed)    │      │
│  └──────────────┘    └──────────────┘    └──────────────┘      │
│         ↑                                     │                 │
│         └─────────────────────────────────────┘                 │
│                   (Semua terhubung dengan Type Definitions)      │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### Prasyarat Penting
Sebelum memulai, instruktur menekankan bahwa Anda **sudah harus familiar dengan React dan Redux**. Materi ini tidak mengajarkan React/Redux dari nol, melainkan fokus pada integrasinya dengan TypeScript. Diasumsikan Anda memiliki pengetahuan level intermediate.

### ✅ Keuntungan (Pros) Menggunakan TypeScript dengan React & Redux

#### **3.1 Menghilangkan Kelas Kesalahan Mudah**
TypeScript menghilangkan kesalahan-kesalahan umum yang sangat mudah terjadi di React dan Redux:

- **Masalah di JavaScript:** Typo pada action types adalah kesalahan klasik
  ```javascript
  // JavaScript - Error tidak terdeteksi!
  case 'ADD_TODP': // Typo! Seharusnya 'ADD_TODO'
    return state;
  ```

- **Solusi TypeScript:** Error langsung terdeteksi
  ```typescript
  // TypeScript - Error terdeteksi saat compile!
  case 'ADD_TODP': // ❌ Error: Property 'ADD_TODP' does not exist
    return state;
  ```

#### **3.2 Kejelasan Aliran Informasi**
Di aplikasi React + Redux biasa (JavaScript), Redux mengalir di mana-mana dan Anda tidak selalu tahu persis tipe data apa yang keluar dari Redux store. TypeScript memberikan kejelasan penuh tentang semua tipe data di dalam aplikasi.

- Anda tidak akan bingung: *"Props apa yang mengalir ke komponen ini?"*
- Compiler, anotasi tipe, dan sistem tipe memberikan gambaran ekscelent tentang semua tipe data berbeda

#### **3.3 Refactoring Menjadi Sangat Mudah**
Mengubah struktur state dari reducer menjadi **jauh lebih efisien**:

- **JavaScript:** Harus melakukan refactoring manual yang sangat banyak - pengalaman yang tidak menyenangkan
- **TypeScript:** Begitu Anda mengubah struktur store, Anda akan mendapatkan banyak notifikasi/error di editor yang memberitahu perubahan apa saja yang perlu dilakukan

### ⚠️ Tantangan (Cons) yang Perlu Diketahui

Instruktur **tetap menyarankan** penggunaan TypeScript dengan React dan Redux (100% fantastic choice), tapi Anda perlu waspada terhadap tantangan berikut:

#### **3.4 File Definisi Tipe yang Tidak Stabil**
- Mirip dengan masalah di aplikasi Express yang sudah dibahas
- File definisi tipe kadang tidak reliable
- **Khusus di Redux library:** Masih ada pekerjaan yang perlu dilakukan pada file definisi tipe
- Mungkin akan ada update di masa depan, tapi saat ini masih ada masalah

#### **3.5 Banyaknya Generics**
- Tidak sebanyak aplikasi Express, tapi **lebih banyak** dari Express
- Jika Anda bingung dengan generics, Redux mungkin juga membingungkan
- **Di Redux:** Banyak generics yang muncul
- **Di React:** Secara teknis setiap komponen adalah generic, tapi **sangat mudah** dibandingkan generics di Redux

#### **3.6 Kompleksitas Imports (Biggest Issue!)**
Ini adalah **masalah terbesar** menurut pengalaman instruktur:

- Banyak imports yang mengalir ke mana-mana
- Banyak file berbeda dengan kode yang highly interconnected
- **Tight coupling** (ketergantungan erat) antar bagian aplikasi
- Semua hal di Redux perlu tahu segalanya:
  - Action creator perlu tahu payload type
  - Action perlu tahu payload (karena dia membawa payload)
  - Reducer perlu tahu payload type
  - Store perlu tahu payload type
  - React components perlu tahu data dari Redux

**Masalahnya:** Saat Anda menambah tipe data baru (misalnya JSON data yang masuk ke aplikasi), informasi itu harus mengalir ke **HAMPIR SETIAP FILE**. Ini bisa sangat menyakitkan.

#### **3.7 Ketidakcocokan Paradigma (Functional vs OOP)**
- **Redux & React:** Sangat fungsional (berbasis fungsi)
- **TypeScript:** Sangat berbasis class dan Object-Oriented

**Masalahnya:**
- Redux bekerja melalui fungsi - kita membuat fungsi, itu cara kerja Redux
- TypeScript semua tentang classes
- Menggabungkan keduanya kadang **tidak terasa quite right**
- Terasa seperti kita tidak menggunakan 100% kekuatan TypeScript
- TypeScript akan meng-amplify kode Redux dan membuatnya lebih baik, tapi sulit menggunakan setiap fitur TypeScript dengan tepat

---

## 4. Bedah Kode & Contoh Praktis

Berikut adalah contoh bagaimana TypeScript membantu dalam React + Redux:

### Example 1: Action Creators dengan TypeScript

**Tanpa TypeScript (JavaScript):**
```javascript
// actions.js - Rawan error!
export const addTodo = (text) => {
  return {
    type: 'ADD_TODO',
    payload: text
  }
}

// Typo tidak terdeteksi!
dispatch({ type: 'ADD_TODP', payload: 'Belajar TypeScript' });
```

**Dengan TypeScript:**
```typescript
// actions.ts - Aman dan terdokumentasi
interface AddTodoAction {
  type: 'ADD_TODO';
  payload: string;
}

export const addTodo = (text: string): AddTodoAction => {
  return {
    type: 'ADD_TODO',
    payload: text
  }
}

// Error langsung terdeteksi!
// ❌ Error: Type '"ADD_TODP"' is not assignable to type '"ADD_TODO"'
dispatch({ type: 'ADD_TODP', payload: 'Belajar TypeScript' });
```

### Example 2: Reducer dengan Type Safety

```typescript
// types.ts
interface Todo {
  id: number;
  text: string;
  completed: boolean;
}

interface TodoState {
  todos: Todo[];
}

// reducer.ts
const initialState: TodoState = {
  todos: []
};

function todosReducer(state: TodoState = initialState, action: AddTodoAction): TodoState {
  switch (action.type) {
    case 'ADD_TODO':
      // TypeScript tahu bahwa action.payload adalah string
      return {
        ...state,
        todos: [
          ...state.todos,
          {
            id: Date.now(),
            text: action.payload, // ✅ Type safety terjamin
            completed: false
          }
        ]
      };
    default:
      return state;
  }
}
```

### Example 3: React Component dengan Props Typed

```typescript
// TodoList.tsx
interface TodoListProps {
  todos: Todo[]; // Mengambil dari interface Todo yang sama
  onToggle: (id: number) => void;
}

function TodoList({ todos, onToggle }: TodoListProps) {
  return (
    <ul>
      {todos.map((todo) => (
        <li key={todo.id}>
          {/* TypeScript memastikan todo memiliki properti yang benar */}
          <span>{todo.text}</span>
          <button onClick={() => onToggle(todo.id)}>
            Toggle
          </button>
        </li>
      ))}
    </ul>
  );
}
```

---

## 5. Rangkuman Perbandingan Pro dan Kontra

### ✅ PRO (Keuntungan)
1. **Menghilangkan class kesalahan mudah** (typo action types, dll)
2. **Kejelasan tipe data** yang mengalir di aplikasi
3. **Refactoring menjadi mudah** dengan notifikasi otomatis
4. **IntelliSense lengkap** untuk development experience yang lebih baik

### ⚠️ KONTRA (Tantangan)
1. **Type definition files** yang kadang unreliable
2. **Banyaknya generics** (terutama di Redux)
3. **Complex imports** dan tight coupling antar file
4. **Paradigma mismatch:** Functional Redux vs OOP TypeScript

---

## 6. Catatan Penting untuk Lanjutan

Instruktur mengingatkan bahwa kita **akan melihat实例 dari setiap masalah** ini di bagian selanjutnya. Setiap tantangan akan dibahas dan solusinya akan dijelaskan. Bagian ini hanya pengantar - implementasi lengkap akan datang di section berikutnya saat kita mulai membangun aplikasi.

**Persiapan berikutnya:** Kita akan membahas aplikasi apa yang akan kita bangun untuk mempraktekkan semua konsep ini!
