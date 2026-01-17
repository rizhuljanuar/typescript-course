# Interface TypeScript & Deteksi Error

## 1. Inti Pembahasan (TL;DR)
Video ini memperkenalkan **Interface TypeScript** untuk pertama kalinya. Dengan mendefinisikan struktur object menggunakan `interface`, TypeScript dapat **menangkap error typo** secara langsung di editor (seperti `ID` → `id`, `Title` → `title`, `finished` → `completed`) SEBELUM kode dijalankan.

---

## 2. Visualisasi Konsep (Cara Kerja TypeScript)

### Alur Deteksi Error
```
┌─────────────────────────────────────────────────────────────┐
│  TANPA TypeScript (JavaScript)                              │
├─────────────────────────────────────────────────────────────┤
│  1. Tulis kode dengan typo                                   │
│  2. Tidak ada error di editor                                │
│  3. Jalankan kode                                            │
│  4. Output: undefined, undefined, undefined ❌               │
│  5. Baru sadar ada bug (terlambat!)                         │
└─────────────────────────────────────────────────────────────┘

                          ↓

┌─────────────────────────────────────────────────────────────┐
│  DENGAN TypeScript                                          │
├─────────────────────────────────────────────────────────────┤
│  1. Tulis kode dengan typo                                   │
│  2. TypeScript langsung memberi garis merah ⚠️              │
│  3. Hover untuk melihat pesan error                         │
│  4. Perbaiki typo segera                                     │
│  5. Jalankan kode                                            │
│  6. Output benar ✅                                          │
└─────────────────────────────────────────────────────────────┘
```

### Struktur Interface Todo
```
┌─────────────────────────────────────────────────────────────┐
│  interface Todo {                                           │
│    id: number;        // Properti wajib, tipe angka         │
│    title: string;     // Properti wajib, tipe teks          │
│    completed: boolean; // Properti wajib, tipe true/false   │
│  }                                                          │
└─────────────────────────────────────────────────────────────┘
         │
         │ Type Annotation
         ▼
┌─────────────────────────────────────────────────────────────┐
│  response.data as Todo                                      │
│                                                             │
│  TypeScript sekarang tahu bahwa response.data harus         │
│  sesuai dengan struktur interface Todo                      │
└─────────────────────────────────────────────────────────────┘
```

### Perbandingan: Property Name
| yang Ditulis | yang Seharusnya | Status |
|--------------|-----------------|--------|
| `ID` (kapital) | `id` (kecil) | ❌ Salah |
| `Title` (kapital) | `title` (kecil) | ❌ Salah |
| `finished` | `completed` | ❌ Salah |

---

## 3. Penjelasan Detail (Step-by-Step)

### A. Identifikasi Masalah
Bug yang kita buat di video sebelumnya:
```typescript
// ❌ SALAH - Typo pada nama properti
const id = todo.ID;        // Kapital, seharusnya kecil
const title = todo.Title;  // Kapital, seharusnya kecil
const finished = todo.finished; // Nama salah, seharusnya completed
```

**Property yang benar dari JSON:**
```json
{
  "id": 1,              // ← kecil
  "title": "...",       // ← kecil
  "completed": false    // ← completed, bukan finished
}
```

### B. Solusi dengan TypeScript Interface

#### Konsep: "Komentar yang Hidup"
Instruktur menjelaskan interface seperti **komentar yang memberi informasi tentang struktur data**:

```typescript
// Kalau ini komentar biasa (tidak membantu):
// response.data punya properti: id, title, completed

// Dengan TypeScript Interface (lebih powerful):
interface Todo {
  id: number;
  title: string;
  completed: boolean;
}
```

#### Mendefinisikan Interface
```typescript
interface Todo {
  id: number;
  title: string;
  completed: boolean;
}
```

**Penjelasan Syntax:**
- `interface Todo`: Mendefinisikan struktur object bernama "Todo"
- `{ ... }`: Blok yang berisi definisi properti
- `id: number;`: Properti `id` dengan tipe `number` (angka)
- `title: string;`: Properti `title` dengan tipe `string` (teks)
- `completed: boolean;`: Properti `completed` dengan tipe `boolean` (true/false)
- **Semicolon `;`**: Setiap properti diakhiri dengan semicolon

#### Menghubungkan Interface ke Kode
```typescript
const todo = response.data as Todo;
```

**Penjelasan:**
- `as Todo`: Type assertion (memberi tahu TypeScript bahwa `response.data` adalah type `Todo`)
- Sekarang TypeScript tahu struktur object `todo` harus sesuai dengan interface `Todo`

### C. TypeScript Mendeteksi Error

Setelah menambahkan interface dan type assertion:
```typescript
interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

const todo = response.data as Todo;

// ⚠️ TypeScript langsung memberi garis merah:
const id = todo.ID;        // Error: Property 'ID' does not exist
const title = todo.Title;  // Error: Property 'Title' does not exist
const finished = todo.finished; // Error: Property 'finished' does not exist
```

**Pesan Error TypeScript:**
1. Untuk `ID`: "Property 'ID' does not exist on type 'Todo'. Did you mean 'id'?"
2. Untuk `Title`: "Property 'Title' does not exist on type 'Todo'. Did you mean 'title'?"
3. Untuk `finished`: "Property 'finished' does not exist on type 'Todo'."

### D. Memperbaiki Error

Berdasarkan saran TypeScript:
```typescript
// ✅ BENAR - Sesuai dengan interface
const id = todo.id;           // Kecil
const title = todo.title;     // Kecil
const completed = todo.completed; // Nama yang benar
```

**Variable names juga diupdate untuk konsistensi:**
```typescript
const id = todo.id;
const title = todo.title;
const completed = todo.completed;

console.log(`
  The Todo with ID: ${id}
  Has a Title of: ${title}
  Is it finished? ${completed}
`);
```

---

## 4. Bedah Kode Lengkap

### Sebelum (Dengan Bug)
```typescript
import axios from 'axios';

const url = 'https://jsonplaceholder.typicode.com/todos/1';

axios.get(url).then(response => {
  const todo = response.data;

  // ❌ Bug typo
  const id = todo.ID;
  const title = todo.Title;
  const finished = todo.finished;

  console.log(`
    The Todo with ID: ${id}
    Has a Title of: ${title}
    Is it finished? ${finished}
  `);
});
```

### Sesudah (Dengan Interface TypeScript)
```typescript
import axios from 'axios';

// ✅ Definisi interface
interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

const url = 'https://jsonplaceholder.typicode.com/todos/1';

axios.get(url).then(response => {
  // ✅ Type assertion
  const todo = response.data as Todo;

  // ✅ Property name yang benar
  const id = todo.id;
  const title = todo.title;
  const completed = todo.completed;

  console.log(`
    The Todo with ID: ${id}
    Has a Title of: ${title}
    Is it finished? ${completed}
  `);
});
```

---

## 5. Output yang Benar

Setelah memperbaiki semua typo:
```bash
npx tsx index.ts
```

**Output:**
```
The Todo with ID: 1
Has a Title of: delectus aut autem
Is it finished? false
```

---

## 6. Ringkasan

### Apa yang Kita Pelajari?
1. ✅ **Interface** adalah cara TypeScript mendefinisikan struktur object.
2. ✅ **Type assertion** (`as Todo`) memberi tahu TypeScript tipe data suatu variable.
3. ✅ TypeScript **menangkap error typo** langsung di editor (compile-time).
4. ✅ Pesan error TypeScript **sangat membantu** dengan saran perbaikan.
5. ✅ TypeScript mencegah bug yang baru ketahuan saat runtime.

### Keuntungan Utama TypeScript
| Aspek | Tanpa TypeScript | Dengan TypeScript |
|-------|-------------------|-------------------|
| **Waktu Menemukan Bug** | Saat runtime (sudah terlambat) | Saat development (masih awal) |
| **Bantuan Editor** | Tidak ada | Garis merah + pesan error jelas |
| **Produktivitas** | Rendah (bug susah ditemukan) | Tinggi (bug langsung ketahuan) |
| **Kualitas Kode** | Rentan typo | Lebih aman dan terstruktur |

**Langkah Selanjutnya:** Kita akan melakukan satu modifikasi lagi di video berikutnya! 🚀
