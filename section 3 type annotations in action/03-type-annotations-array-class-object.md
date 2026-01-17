# Type Annotations: Array, Class, dan Object Literal

## 1. Inti Pembahasan (TL;DR)

Video ini menjelaskan cara menulis type annotation untuk tipe data yang lebih kompleks: **Array**, **Class**, dan **Object Literal**. Masalah yang diselesaikan adalah bagaimana memberi tahu TypeScript tentang "bentuk" (shape) dari data yang lebih rumit, bukan hanya tipe sederhana seperti string atau number.

---

## 2. Visualisasi Konsep (Type System)

### Tabel Perbandingan: JavaScript vs TypeScript

| Tipe Data | JavaScript (Tanpa Type Safety) | TypeScript (Dengan Type Annotation) |
|-----------|--------------------------------|-------------------------------------|
| **Array** | `let colors = ["red", "green", 10];` ✅ *Tidak ada error* | `let colors: string[] = ["red", "green", 10];` ❌ *Error: 10 bukan string* |
| **Class** | `let car = new Car();` | `let car: Car = new Car();` |
| **Object** | `let point = { x: 10, y: "20" };` ✅ *Tidak ada error* | `let point: { x: number; y: number; } = { x: 10, y: "20" };` ❌ *Error: "20" bukan number* |

### Diagram Struktur Type Annotation

```
┌─────────────────────────────────────────────────────────────────┐
│                     TYPE ANNOTATION PATTERN                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ARRAY:           let nama: type[] = [value1, value2];          │
│                   └───────┬────┘ └───────┬──────┘              │
│                           │               │                    │
│                      Type Annotation    Real Array             │
│                      (Hanya informasi)  (Data sebenarnya)       │
│                                                                 │
│  CLASS:           let nama: ClassName = new ClassName();        │
│                          └───┬───┘      └──────┬──────┘        │
│                              │                │                │
│                         Type (Capital)    Instance (Lowercase)  │
│                                                                 │
│  OBJECT:         let nama: { prop: type; } = { prop: value };   │
│                          └─────┬─────┘    └───────┬───────┘    │
│                                │                  │             │
│                           Shape/Blueprint    Real Object       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### A. Array Type Annotation

**Konsep Utama:**
- Tanda kurung siku `[]` setelah tipe data menunjukkan "array dari tipe tersebut"
- Ini HANYA type annotation, BUKAN membuat array sebenarnya

**Syntax:**
```typescript
let colors: string[] = ["red", "green", "blue"];
```

**Penjelasan:**
- `string[]` = "Array yang isinya hanya string"
- Kurung siku di annotation (`string[]`) ≠ Kurung siku di real array (`["red", "green", "blue"]`)
- Sisi kiri (`: string[]`) = memberi tahu TypeScript bentuk datanya
- Sisi kanan (`= ["red", "green", "blue"]`) = array sebenarnya

**Contoh untuk tipe lain:**
```typescript
let numbers: number[] = [1, 2, 3];           // Array of numbers
let truths: boolean[] = [true, false, true]; // Array of booleans
```

---

### B. Class Type Annotation

**Konsep Utama:**
- Nama class dengan huruf kapital = Type (bentuk/blueprint)
- Nama variable dengan huruf kecil = Instance (objek nyata)

**Syntax:**
```typescript
class Car {}

let car: Car = new Car();
//     ──┬──  ──┬──
//       │      │
//       │      └─ Instance (objek nyata)
//       └─ Type (bentuk class Car)
```

**Penjelasan:**
- `Car` (huruf kapital) = Type annotation, merujuk ke class Car
- `car` (huruf kecil) = Variable yang akan menyimpan instance
- `new Car()` = Membuat instance sebenarnya dari class Car

---

### C. Object Literal Type Annotation

**Konsep Utama:**
- Object literal membutuhkan syntax yang lebih "rumit"
- Kita harus mendefinisikan semua properti beserta tipe datanya

**Syntax:**
```typescript
let point: { x: number; y: number; } = { x: 10, y: 20 };
//         ────────┬───────────────┘   ───────┬──────┘
//                    │                         │
//              Type Annotation          Real Object
//              (Shape/Bentuk)           (Data sebenarnya)
```

**Aturan Penulisan:**
1. Gunakan kurung kurawal `{}` setelah titik dua
2. Sebutkan setiap properti dengan tipe datanya
3. Pisahkan properti dengan titik koma `;`
4. Properti terakhir tidak wajib pakai titik koma

---

## 4. Bedah Kode & Error

### Contoh 1: Array dengan Error ❌

```typescript
// ✅ BENAR
let colors: string[] = ["red", "green", "blue"];

// ❌ SALAH - Tipe tidak cocok
let colors: string[] = ["red", "green", 10];
//                                      ──┬─
//                                        └─ Error: 10 adalah number, bukan string!
```

**Penjelasan Error:**
- TypeScript memeriksa setiap elemen array
- Karena annotation mengatakan `string[]`, semua elemen HARUS string
- Angka `10` melanggar aturan type annotation

---

### Contoh 2: Object dengan Property Salah ❌

```typescript
// ✅ BENAR
let point: { x: number; y: number; } = { x: 10, y: 20 };

// ❌ SALAH - Tipe properti tidak cocok
let point: { x: number; y: number; } = { x: "sepuluh", y: 20 };
//                                        └───┬────┘
//                                            └─ Error: "sepuluh" adalah string!
```

**Penjelasan Error:**
- Property `x` dideklarasikan sebagai `number`
- Nilai `"sepuluh"` adalah string
- TypeScript: "Property X harus number, kamu kasih string!"

---

### Contoh 3: Object dengan Property Kurang ❌

```typescript
// ✅ BENAR
let point: { x: number; y: number; } = { x: 10, y: 20 };

// ❌ SALAH - Properti tidak lengkap
let point: { x: number; y: number; } = { x: 10, a: 20 };
//                                        ───────┬──────
//                                                └─ Error: Property 'a' tidak ada di type!
//                                                   Type mengharapkan property 'y', bukan 'a'!
```

**Penjelasan Error:**
- Type annotation mengharuskan ada property `y`
- Object yang diberikan memiliki property `a` (bukan `y`)
- TypeScript: "Kamu janji ada property Y, kok kasih property A?"

---

### Contoh 4: Semua Benar ✅

```typescript
// Array
let colors: string[] = ["red", "green", "blue"];
let numbers: number[] = [1, 2, 3, 4];
let truths: boolean[] = [true, false, true];

// Class
class Car {}
let car: Car = new Car();

// Object Literal
let point: { x: number; y: number; } = { x: 10, y: 20 };
```

---

## Ringkasan Syntax

| Tipe Data | Syntax Type Annotation |
|-----------|----------------------|
| Array of String | `string[]` |
| Array of Number | `number[]` |
| Array of Boolean | `boolean[]` |
| Class Instance | `NamaClass` (huruf kapital) |
| Object Literal | `{ prop1: type1; prop2: type2; }` |

**Catatan Penting:**
- Type annotation untuk object literal menggunakan titik koma `;` sebagai pemisah
- Property terakhir dalam object annotation boleh tanpa titik koma
- Semua properti yang dideklarasikan dalam annotation WAJIB ada di object
