# Type Annotations: Functions & Type Inference

## 1. Inti Pembahasan (TL;DR)

Video ini menjelaskan dua hal penting: (1) Cara menulis type annotation untuk **function** yang paling rumit syntax-nya, dan (2) Konsep **Type Inference** di mana TypeScript bisa menebak tipe data secara otomatis tanpa kita menulis annotation secara eksplisit. Masalah yang diselesaikan adalah memahami kapan kita perlu menulis type annotation dan kapan TypeScript bisa melakukannya untuk kita.

---

## 2. Visualisasi Konsep (Type System)

### Tabel Perbandingan: Annotation vs Inference

| Fitur | Type Annotation (Eksplisit) | Type Inference (Otomatis) |
|-------|----------------------------|---------------------------|
| **Syntax** | `let apples: number = 5;` | `let apples = 5;` |
| **Kerja TypeScript** | Kita TENTUKAN tipe | TypeScript TEBAK tipe |
| **Hasil** | Sama: `apples: number` | Sama: `apples: number` |
| **Kapan Digunakan** | Saat inference gagal/membingungkan | Saat tipe data jelas terlihat |

### Diagram Struktur Function Type Annotation

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    FUNCTION TYPE ANNOTATION PATTERN                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  let logNumber: (i: number) => void = (i: number) => { console.log(i); }│
│  ──────┬─────────┬───────┬──┬───── ──┬── ───────┬───────┬──────┬──┬───┤
│        │         │       │  │        │          │       │      │  │   │
│    Variable    Annotation           Implementation        │      │  │   │
│    Name        (DESCRIPTION)         (ACTUAL FUNCTION)    │      │  │   │
│                                                    Arg    Body   │  │   │
│                                                            │      │  │   │
│  ═══════════════════════════════════════════════════════════════════════│
│                                                                         │
│  BAGIAN KIRI (Annotation) = DESKRIPSI fungsi, BUKAN fungsi sebenarnya   │
│  ─────────────────────────────────────────────────────────────────────│
│  (i: number) => void                                                    │
│   └───┬───┘    └─┬─┘                                                      │
│       │         │                                                        │
│    Argument   Return                                                    │
│    Type       Type                                                      │
│                                                                         │
│  BAGIAN KANAN (Implementation) = FUNGSI SEBENARNYA                      │
│  ─────────────────────────────────────────────────────────────────────│
│  (i: number) => { console.log(i); }                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram Alur Type Inference

```
┌─────────────────────────────────────────────────────────────────┐
│                     TYPE INFERENCE FLOW                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Kita tulis:      let apples = 5;                               │
│                        │                                        │
│                        ▼                                        │
│  TypeScript menganalisis nilai awal                             │
│  "Oh, ini angka 5, berarti tipe-nya number!"                   │
│                        │                                        │
│                        ▼                                        │
│  TypeScript otomatis beri tipe: apples: number                 │
│                        │                                        │
│                        ▼                                        │
│  Hasil akhir: Sama seperti jika kita tulis manual!              │
│                                                                 │
│  let apples: number = 5;     ← Manual (Annotation)             │
│  let apples = 5;             ← Otomatis (Inference)            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### A. Type Annotation untuk Function

**Konsep Utama:**
- Function type annotation adalah syntax PALING rumit di TypeScript
- Annotation untuk function mendeskripsikan: (1) Tipe argument input, (2) Tipe return value
- Annotation BUKAN fungsi sebenarnya, hanya deskripsi/blueprint

**Syntax Dasar:**
```typescript
let logNumber: (i: number) => void = (i: number) => {
  console.log(i);
};
// ──────┬─────────┬───────┬──┬─── ────┬────┬───────┬──┬───
//       │         │       │  │        │    │       │  │
//   Variable    Annotation      Implementation
//   Name        (DESCRIPSI)     (FUNGSI ASLI)
```

**Penjelasan Bagian Annotation:**
```typescript
(i: number) => void
 └───┬───┘    └─┬─┘
     │         │
   Argument  Return
   Type      Type
```

1. **(i: number)** = Argument yang diterima function
   - `i` = nama argument
   - `number` = tipe data dari argument

2. **=> void** = Return value dari function
   - `void` = tipe khusus untuk "tidak mengembalikan apa-apa"
   - Jika function return number, maka diganti dengan `=> number`

---

### B. Perbedaan Annotation vs Implementation

**Annotation (Kiri):**
```typescript
let logNumber: (i: number) => void
```
- HANYA deskripsi
- Tidak di-eksekusi
- Seperti komentar untuk TypeScript

**Implementation (Kanan):**
```typescript
(i: number) => { console.log(i); }
```
- Function sebenarnya
- Kode yang benar-benar dijalankan
- Logika nyata dari function

**Penting untuk dipahami:**
> Annotation terlihat seperti function, tapi itu BUKAN function yang akan dijalankan. Itu hanya deskripsi tentang "bentuk" function tersebut.

---

### C. Type Inference (Menebak Tipe Otomatis)

**Konsep Utama:**
- TypeScript bisa menebak tipe data dari nilai awal (initial value)
- Kita tidak SELALU perlu menulis type annotation
- Jika tipe data jelas, biarkan TypeScript menebak

**Contoh Perbandingan:**

**Dengan Annotation (Manual):**
```typescript
let apples: number = 5;
```

**Tanpa Annotation (Inference):**
```typescript
let apples = 5;
// TypeScript otomatis: "Oh, apples adalah number!"
```

**Hasilnya SAMA!**
```typescript
// Hover atas "apples" pada kedua kasus:
// apples: number
```

---

### D. Kapan Annotation Diperlukan?

**Aturan Umum:**
- Jika TypeScript bisa menebak → Gunakan inference (lebih bersih)
- Jika TypeScript bingung → Gunakan annotation (lebih jelas)

**Contoh di Video:**
```typescript
// SEMUA annotation ini sebenarnya TIDAK WAJIB!

// Array
let colors: string[] = ["red", "green", "blue"];
// Bisa juga: let colors = ["red", "green", "blue"];

// Class
class Car {}
let car: Car = new Car();
// Bisa juga: let car = new Car();

// Object
let point: { x: number; y: number; } = { x: 10, y: 20 };
// Bisa juga: let point = { x: 10, y: 20 };

// Function
let logNumber: (i: number) => void = (i: number) => { console.log(i); };
// Bisa juga: let logNumber = (i: number) => { console.log(i); };
```

**Tetapi TIDAK ADA ERROR!**
- Semua annotation bisa dihapus
- TypeScript tetap tahu tipe datanya
- Semua berjalan normal

---

## 4. Bedah Kode & Error

### Contoh 1: Function Annotation Lengkap

```typescript
// ✅ BENAR - Annotation lengkap
let logNumber: (i: number) => void = (i: number) => {
  console.log(i);
};

// Penjelasan:
// (i: number) => void  → "Function ini terima number, return nothing"
// (i: number) => {...} → Implementasi sebenarnya
```

---

### Contoh 2: Menghapus Semua Annotation

```typescript
// ✅ MASIH BENAR - Tanpa annotation, TypeScript tetap tahu
let colors = ["red", "green", "blue"];
let numbers = [1, 2, 3];
let truths = [true, false];

class Car {}
let car = new Car();

let point = { x: 10, y: 20 };

let logNumber = (i: number) => {
  console.log(i);
};

// HASIL: TIDAK ADA ERROR!
// TypeScript tetap tahu semua tipe datanya
```

**Kenapa tidak error?**
- TypeScript menganalisis nilai awal (initial value)
- Dari `["red", "green", "blue"]` → TypeScript tahu ini array of string
- Dari `new Car()` → TypeScript tahu ini instance of Car
- Dari `{ x: 10, y: 20 }` → TypeScript tahu object dengan x dan y sebagai number

---

### Contoh 3: Hover untuk Melihat Tipe

```typescript
let apples = 5;  // Kita tidak tulis annotation

// Coba hover cursor atas "apples"
// TypeScript akan menampilkan: apples: number

// Sama seperti jika kita tulis:
let apples: number = 5;  // Hasilnya SAMA PERSIS
```

---

## Ringkasan Syntax

| Konsep | Syntax | Keterangan |
|--------|--------|------------|
| **Function Annotation** | `(arg: type) => returnType` | Deskripsi function, bukan function asli |
| **Void** | `void` | Tipe khusus untuk "tidak return apa-apa" |
| **Type Inference** | `let x = value;` | TypeScript menebak tipe dari value |
| **Type Annotation** | `let x: type = value;` | Kita tentukan tipe secara eksplisit |

**Poin Penting dari Video:**
1. Function type annotation syntax paling rumit, tapi akan sering dilihat
2. Annotation mendeskripsikan input arguments dan return value
3. Type inference membuat TypeScript menebak tipe otomatis
4. Kita TIDAK SELALU perlu menulis type annotation
5. Annotation diperlukan saat inference tidak cukup atau untuk kejelasan kode
