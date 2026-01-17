# Type Annotation pada Function Arguments

## 1. Inti Pembahasan (TL;DR)
Video ini menunjukkan contoh kedua bug yang umum: **salah urutan argument saat memanggil function**. Dengan menambahkan **type annotation** pada parameter function, TypeScript dapat menangkap error ini langsung di editor sebelum kode dijalankan.

---

## 2. Visualisasi Konsep (Bug Urutan Argument)

### Alur Error Tanpa TypeScript
```
┌─────────────────────────────────────────────────────────────┐
│  DEFINISI FUNCTION                                          │
├─────────────────────────────────────────────────────────────┤
│  function logTodo(id, title, completed) { ... }            │
│             ↓    ↓     ↓                                    │
│          (1)   (2)      (3)  ← Urutan parameter             │
└─────────────────────────────────────────────────────────────┘

                          ↓

┌─────────────────────────────────────────────────────────────┐
│  PEMANGILAN FUNCTION (SALAH URUTAN) ❌                      │
├─────────────────────────────────────────────────────────────┤
│  logTodo(id, completed, title)                             │
│         ↓    ↓          ↓                                   │
│      (1)    (3)         (2)  ← Urutan argument salah!       │
└─────────────────────────────────────────────────────────────┘

                          ↓

┌─────────────────────────────────────────────────────────────┐
│  OUTPUT YANG SALAH                                          │
├─────────────────────────────────────────────────────────────┤
│  The Todo with ID: 1                                        │
│  Has a Title of: false        ← Salah! (harusnya "delectus")│
│  Is it finished? delectus aut autem  ← Salah! (harusnya false)│
└─────────────────────────────────────────────────────────────┘
```

### Dengan TypeScript Type Annotation
```
┌─────────────────────────────────────────────────────────────┐
│  DEFINISI FUNCTION + TYPE                                  │
├─────────────────────────────────────────────────────────────┤
│  function logTodo(                                         │
│    id: number,      ← Harus angka                          │
│    title: string,   ← Harus teks                           │
│    completed: boolean ← Harus true/false                   │
│  ) { ... }                                                  │
└─────────────────────────────────────────────────────────────┘

                          ↓

┌─────────────────────────────────────────────────────────────┐
│  PEMANGILAN FUNCTION (SALAH URUTAN) → ERROR ⚠️            │
├─────────────────────────────────────────────────────────────┤
│  logTodo(id, completed, title)                             │
│         ↓    ↓          ↓                                   │
│  TypeScript: "Argument of type 'boolean' is not            │
│  assignable to parameter of type 'string'"                 │
└─────────────────────────────────────────────────────────────┘
```

### Perbandingan: Dengan vs Tanpa Type Annotation
| Aspek | Tanpa Type Annotation | Dengan Type Annotation |
|-------|----------------------|------------------------|
| **Deteksi Error** | Saat runtime (output salah) | Saat development (garis merah) |
| **Pesan Error** | Tidak ada (harus manual cek) | Jelas: "boolean is not assignable to string" |
| **Waktu Perbaikan** | Terlambat (setelah jalan) | Segera (saat menulis) |

---

## 3. Penjelasan Detail (Step-by-Step)

### A. Refactoring: Extract ke Helper Function

#### Sebelum (Code Duplikasi)
```typescript
axios.get(url).then(response => {
  const todo = response.data as Todo;

  const id = todo.id;
  const title = todo.title;
  const completed = todo.completed;

  // Console log langsung di sini (kurang rapi)
  console.log(`
    The Todo with ID: ${id}
    Has a Title of: ${title}
    Is it finished? ${completed}
  `);
});
```

#### Sesudah (Helper Function)
```typescript
// Helper function terpisah
const logTodo = (id, title, completed) => {
  console.log(`
    The Todo with ID: ${id}
    Has a Title of: ${title}
    Is it finished? ${completed}
  `);
};

axios.get(url).then(response => {
  const todo = response.data as Todo;

  const id = todo.id;
  const title = todo.title;
  const completed = todo.completed;

  // Panggil helper function
  logTodo(id, completed, title); // ❌ Salah urutan!
});
```

### B. Bug: Salah Urutan Argument

#### Definisi Function
```typescript
const logTodo = (id, title, completed) => {
  console.log(`
    The Todo with ID: ${id}
    Has a Title of: ${title}
    Is it finished? ${completed}
  `);
};
```
**Urutan yang diharapkan:**
1. `id` (pertama)
2. `title` (kedua)
3. `completed` (ketiga)

#### Pemanggilan yang Salah
```typescript
logTodo(id, completed, title);
//      ↓   ↓          ↓
//     (1)   (3)        (2)  ← Urutan salah!
```
**Yang terjadi:**
- `id` → benar di posisi (1)
- `completed` → salah di posisi (2), seharusnya `title`
- `title` → salah di posisi (3), seharusnya `completed`

#### Output yang Salah
```
The Todo with ID: 1
Has a Title of: false         ← Salah! (ini boolean, bukan string)
Is it finished? delectus aut autem  ← Salah! (ini string, bukan boolean)
```

### C. Solusi: Type Annotation

#### Menambahkan Type pada Parameter
```typescript
const logTodo = (
  id: number,          // Type annotation
  title: string,       // Type annotation
  completed: boolean   // Type annotation
) => {
  console.log(`
    The Todo with ID: ${id}
    Has a Title of: ${title}
    Is it finished? ${completed}
  `);
};
```

**Syntax Type Annotation:**
- `parameterName: type`
- Contoh: `id: number` artinya parameter `id` harus bertipe `number`
- Tipe yang digunakan:
  - `number`: Angka (1, 2, 3, dst)
  - `string`: Teks ("hello", "world", dst)
  - `boolean`: True/false (true, false)

#### TypeScript Mendeteksi Error
Setelah menambahkan type annotation:

```typescript
logTodo(id, completed, title);
//      ↑   ↑          ↑
//      │   │          └─ type: string
//      │   └─ type: boolean ⚠️ ERROR!
//      └─ type: number
```

**Pesan Error TypeScript:**
```
Argument of type 'boolean' is not assignable to parameter of type 'string'.
```

**Penjelasan Error:**
- Parameter kedua function `logTodo` mengharapkan `string`
- Tapi kita memberikan `completed` yang bertipe `boolean`
- TypeScript: "Boolean itu bukan String, jadi ini salah!"

### D. Memperbaiki Error

#### Urutan yang Benar
```typescript
logTodo(id, title, completed);
//      ↓   ↓     ↓
//     (1)  (2)    (3)  ← Urutan benar!
```

#### Output yang Benar
```
The Todo with ID: 1
Has a Title of: delectus aut autem
Is it finished? false
```

---

## 4. Bedah Kode Lengkap

### Kode Lengkap dengan Type Annotation
```typescript
import axios from 'axios';

interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

// ✅ Helper function dengan type annotation
const logTodo = (id: number, title: string, completed: boolean) => {
  console.log(`
    The Todo with ID: ${id}
    Has a Title of: ${title}
    Is it finished? ${completed}
  `);
};

const url = 'https://jsonplaceholder.typicode.com/todos/1';

axios.get(url).then(response => {
  const todo = response.data as Todo;

  const id = todo.id;
  const title = todo.title;
  const completed = todo.completed;

  // ✅ Pemanggilan dengan urutan yang benar
  logTodo(id, title, completed);
});
```

---

## 5. Ringkasan Dua Contoh Bug

### Contoh 1: Typo pada Property Object
| Masalah | Tanpa TS | Dengan TS |
|---------|----------|-----------|
| **Bug** | `todo.ID` (salah kapital) | `todo.ID` (salah kapital) |
| **Deteksi** | Saat runtime (undefined) | Saat development (garis merah) |
| **Pesan Error** | Tidak ada | "Property 'ID' does not exist. Did you mean 'id'?" |

### Contoh 2: Salah Urutan Argument
| Masalah | Tanpa TS | Dengan TS |
|---------|----------|-----------|
| **Bug** | `logTodo(id, completed, title)` | `logTodo(id, completed, title)` |
| **Deteksi** | Saat runtime (output salah) | Saat development (garis merah) |
| **Pesan Error** | Tidak ada | "Argument of type 'boolean' is not assignable to parameter of type 'string'" |

### Kesimpulan
Kedua bug ini **sangat umum** terjadi dalam JavaScript:
1. ✅ Typo pada nama property
2. ✅ Salah urutan argument function

Dengan **TypeScript**, keduanya dapat dicegah **sebelum kode dijalankan**!

---

## 6. Istilah Penting

### Type Annotation
Cara memberi tahu TypeScript tentang tipe data dari sebuah variable atau parameter.
```typescript
// Contoh:
const id: number = 1;
const title: string = "Hello";
const isDone: boolean = false;

// Pada function parameter:
function logTodo(id: number, title: string, completed: boolean) {
  // ...
}
```

### Arrow Function
Function shorthand yang sering digunakan di JavaScript/TypeScript.
```typescript
// Cara biasa:
function logTodo(id, title, completed) { ... }

// Arrow function:
const logTodo = (id, title, completed) => { ... };
```

**Langkah Selanjutnya:** Kita akan mulai project baru di video berikutnya! 🚀
