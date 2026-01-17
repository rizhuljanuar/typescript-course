# Kategori Types dan Alasan Penting

## 1. Inti Pembahasan (TL;DR)
Video ini menjelaskan **dua kategori types** (Primitive vs Object) dan **dua alasan utama** mengapa types penting: (1) TypeScript compiler menggunakan types untuk **mendeteksi error**, (2) Types membantu engineer lain **memahami flow data** dalam kode.

---

## 2. Visualisasi Konsep (Kategori Types)

### Hierarki Types di TypeScript
```
┌─────────────────────────────────────────────────────────────┐
│                 TYPES IN TYPESCRIPT                         │
└─────────────────────────────────────────────────────────────┘
         │                                    │
         ▼                                    ▼
┌─────────────────────┐         ┌─────────────────────────────┐
│   PRIMITIVE TYPES   │         │      OBJECT TYPES           │
├─────────────────────┤         ├─────────────────────────────┤
│ • number            │         │ • function                  │
│ • string            │         │ • class                     │
│ • boolean           │         │ • array                     │
│ • null              │         │ • object (interface)        │
│ • undefined         │         │ • Date                      │
│ • symbol            │         │ • Custom types              │
│ • void              │         │                             │
│                     │         │ (Bisa dimanipulasi dengan   │
│ (Built-in basic)    │         │  type tricks)               │
└─────────────────────┘         └─────────────────────────────┘
```

### Perbedaan Primitive vs Object Types
| Aspek | Primitive Types | Object Types |
|-------|-----------------|--------------|
| **Contoh** | number, string, boolean, null, undefined | function, class, array, object/interface |
| **Sifat** | Basic, fundamental | Kompleks, bisa dibuat user |
| **Manipulasi Type** | Tidak bisa "ditipu" | Bisa "ditipu" dengan type tricks |
| **Penggunaan** | Data sederhana | Struktur data kompleks |

### Contoh Primitive Types
```
┌─────────────────────────────────────────────────────────────┐
│  STRING                                                      │
├─────────────────────────────────────────────────────────────┤
│  "hi there"          → ✅ string                            │
│  "" (empty)          → ✅ string                            │
│  "today is Monday"   → ✅ string                            │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  NUMBER (Tidak ada subtypes!)                               │
├─────────────────────────────────────────────────────────────┤
│  3.14 (decimal)      → ✅ number                            │
│  -42 (negative)      → ✅ number                            │
│  1000000 (large)     → ✅ number                            │
│  5 (integer)         → ✅ number                            │
│                                                      │
│  Di TypeScript: SEMUA angka adalah "number"!              │
│  (Tidak ada int, float, double, dll seperti bahasa lain)   │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  BOOLEAN                                                     │
├─────────────────────────────────────────────────────────────┤
│  true                → ✅ boolean                           │
│  false               → ✅ boolean                           │
└─────────────────────────────────────────────────────────────┘
```

### Contoh Object Types
```
┌─────────────────────────────────────────────────────────────┐
│  CUSTOM TYPE (Interface)                                     │
├─────────────────────────────────────────────────────────────┤
│  interface Todo {                                           │
│    id: number;                                               │
│    title: string;                                            │
│    completed: boolean;                                       │
│  }                                                           │
│                                                              │
│  const todo: Todo = {                                        │
│    id: 1,                                                    │
│    title: "Belajar TypeScript",                              │
│    completed: false                                          │
│  };                                                          │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  BUILT-IN OBJECT TYPES                                       │
├─────────────────────────────────────────────────────────────┤
│  new Date()          → ✅ Date                              │
│  [1, 2, 3]           → ✅ number[] (array)                  │
│  function() {}       → ✅ function                          │
│  class User {}       → ✅ class                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Visualisasi Konsep (Mengapa Types Penting)

### Alasan 1: Deteksi Error oleh Compiler
```
┌─────────────────────────────────────────────────────────────┐
│  DENGAN TYPE                                                 │
├─────────────────────────────────────────────────────────────┤
│  interface Todo {                                           │
│    id: number;                                               │
│    title: string;                                            │
│    completed: boolean;                                       │
│  }                                                           │
│                                                              │
│  const todo = response.data as Todo;                         │
│                                                              │
│  console.log(todo.ID);  // ❌ ERROR!                         │
│  // "Property 'ID' does not exist on type 'Todo'"           │
│                                                              │
│  TypeScript tahu bahwa object Todo HANYA punya:             │
│  - id (kecil)                                                │
│  - title                                                     │
│  - completed                                                 │
│  Jadi property lain langsung terdeteksi sebagai error!       │
└─────────────────────────────────────────────────────────────┘

                          ↓

┌─────────────────────────────────────────────────────────────┐
│  TANPA TYPE (JavaScript Murni)                              │
├─────────────────────────────────────────────────────────────┤
│  const todo = response.data;                                 │
│                                                              │
│  console.log(todo.ID);  // ✅ Tidak ada error!              │
│  // Tapi saat dijalankan: undefined                         │
│  // Bug baru ketahuan saat runtime! ❌                      │
└─────────────────────────────────────────────────────────────┘
```

### Alasan 2: Dokumentasi untuk Engineer Lain
```
┌─────────────────────────────────────────────────────────────┐
│  TANPA TYPE ANNOTATION (Membingungkan) ❌                   │
├─────────────────────────────────────────────────────────────┤
│  function process(a, b) {                                   │
│    // Apa itu 'a' dan 'b'?                                  │
│    // String? Number? Object?                               │
│    // Susah dimengerti!                                     │
│  }                                                           │
└─────────────────────────────────────────────────────────────┘

                          ↓

┌─────────────────────────────────────────────────────────────┐
│  DENGAN TYPE ANNOTATION (Jelas!) ✅                         │
├─────────────────────────────────────────────────────────────┤
│  function process(                                          │
│    id: number,              // Jelas: ini ID angka          │
│    title: string            // Jelas: ini judul teks        │
│  ) {                                                         │
│    // Sekarang engineer lain tahu:                         │
│    // - Parameter pertama adalah number (ID)               │
│    // - Parameter kedua adalah string (title)              │
│  }                                                           │
└─────────────────────────────────────────────────────────────┘
```

### Perbandingan: Dengan vs Tanpa Types
| Aspek | Tanpa Types (JS) | Dengan Types (TS) |
|-------|------------------|-------------------|
| **Deteksi Error** | Saat runtime (terlambat) | Saat development (cepat) |
| **Dokumentasi** | Tidak jelas | Otomatis terdokumentasi |
| **Collaboration** | Sulit dimengerti | Mudah dimengerti |
| **Refactoring** | Berbahaya | Aman dengan compiler check |

---

## 4. Penjelasan Detail (Step-by-Step)

### A. Contoh Primitive Types

#### String
```typescript
"hi there"          // string
""                  // string (empty string)
"today is Monday"   // string
```

#### Number (Semua Jenis Angka!)
```typescript
3.14       // number (decimal)
-42        // number (negative)
1000000    // number (large)
5          // number (integer)
```

**Penting:** Di TypeScript, TIDAK ADA subtypes untuk number seperti:
- ❌ Tidak ada `int` (integer)
- ❌ Tidak ada `float` (decimal)
- ❌ Tidak ada `double`
- ✅ Semuanya cukup pakai `number`!

#### Boolean
```typescript
true   // boolean
false  // boolean
```

### B. Contoh Object Types

#### Built-in Object Types
```typescript
new Date()           // Type: Date
[1, 2, 3]            // Type: number[]
function() {}        // Type: function
class User {}        // Type: class
```

#### Custom Object Types (Interface)
```typescript
interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

// Variable dengan type Todo
const todo: Todo = {
  id: 1,
  title: "Belajar TypeScript",
  completed: false
};
```

### C. Mengapa Dua Kategori?

#### Pertanyaan: Kenapa Primitive vs Object?

**Jawaban:** Karena hanya **Object Types** yang bisa "ditipu" dengan type tricks!

Contoh (akan dibahas detail nanti):
```typescript
// Object types bisa dimanipulasi
let value: any = "hello";
value = 42;  // Bisa! (type trick)

// Primitive types TIDAK bisa
let num: number = 42;
num = "hello";  // ERROR! Tidak bisa ditipu
```

### D. Alasan 1: Deteksi Error

#### Cara Kerja TypeScript Compiler

1. **Definisikan Type**
   ```typescript
   interface Todo {
     id: number;
     title: string;
     completed: boolean;
   }
   ```

2. **Beri Tahu TypeScript**
   ```typescript
   const todo = response.data as Todo;
   ```

3. **TypeScript "Mengingat"**
   - TypeScript tahu `todo` HANYA punya 3 properti:
     - `id` (number)
     - `title` (string)
     - `completed` (boolean)

4. **Deteksi Error**
   ```typescript
   todo.ID;  // ❌ ERROR: Property 'ID' does not exist
   todo.finished;  // ❌ ERROR: Property 'finished' does not exist
   ```

**Mengapa Penting?**
- ✅ Error langsung kelihatan di editor
- ✅ Tidak perlu jalankan kode dulu
- ✅ Cegah bug sebelum terjadi

### E. Alasan 2: Dokumentasi untuk Engineer

#### Masalah di Large JavaScript Project

**Tanpa Types:**
```javascript
// function ini ngapain ya?
function process(a, b) {
  return a + b;
}
```

**Pertanyaan Engineer Baru:**
- Apa itu `a`? String? Number?
- Apa itu `b`? Object? Array?
- Apa yang direturn? Number? String?
- **Sangat membingungkan!** 😵

**Dengan Types:**
```typescript
function process(
  id: number,        // Oh, ini ID angka
  title: string      // Oh, ini judul teks
): Todo {            // Oh, return-nya Todo object
  return {
    id,
    title,
    completed: false
  };
}
```

**Sekarang Engineer Baru Tahu:**
- Parameter 1: Angka (ID)
- Parameter 2: Teks (title)
- Return: Object Todo dengan id, title, completed
- **Sangat jelas!** 😊

---

## 5. Ringkasan

### Dua Kategori Types
| Kategori | Contoh | Karakteristik |
|----------|--------|---------------|
| **Primitive** | number, string, boolean, null, undefined, symbol, void | Basic, tidak bisa dimanipulasi |
| **Object** | function, class, array, object/interface, Date | Kompleks, bisa dimanipulasi |

### Dua Alasan Mengapa Types Penting
1. **Error Detection**
   - TypeScript compiler menggunakan types untuk menganalisis kode
   - Deteksi error saat development, bukan runtime
   - Cegah bug typo, salah urutan argument, dll

2. **Documentation**
   - Types berfungsi sebagai dokumentasi otomatis
   - Membantu engineer lain memahami flow data
   - Memudahkan collaboration di large project

### Takeaway
> "Types bukan hanya tentang mencegah error, tapi juga tentang komunikasi antar developer!"

**Langkah Selanjutnya:** Kita akan lihat lebih banyak contoh kode di video berikutnya! 🚀
