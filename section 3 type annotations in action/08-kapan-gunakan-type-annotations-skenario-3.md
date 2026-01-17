# Kapan Gunakan Type Annotations? (Skenario 3)

## 1. Inti Pembahasan (TL;DR)

Video ini menjelaskan **skenario ketiga** (terakhir) di mana kita harus menggunakan type annotation: ketika sebuah variabel bisa memiliki **lebih dari satu tipe data** yang berbeda. Type inference akan gagal karena TypeScript hanya menebak dari inisialisasi pertama, padahal variabel tersebut bisa diisi dengan tipe yang berbeda. Solusinya adalah menggunakan **Union Type** dengan syntax `|` (pipe/vertical bar) untuk menggabungkan beberapa tipe.

---

## 2. Visualisasi Konsep (Type System)

### Tabel Perbandingan: Single Type vs Union Type

| Fitur | Single Type | Union Type |
|-------|-------------|------------|
| **Syntax** | `boolean` | `boolean \| number` |
| **Arti** | Hanya boolean | Bisa boolean ATAU number |
| **Contoh** | `let x: boolean = true;` | `let x: boolean \| number = true;` |
| **Inference** | ✅ Bisa menebak | ❌ Tidak bisa menejak |

### Diagram Masalah Type Inference dengan Union Types

```
┌─────────────────────────────────────────────────────────────────────────┐
│           TYPE INFERENCE GAGAL DENGAN UNION TYPES                       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  KODE:                                                                 │
│  ─────                                                                 │
│  let numberAboveZero = false;  // Inisialisasi pertama                 │
│                                                                         │
│  for (let i = 0; i < numbers.length; i++) {                            │
│    if (numbers[i] > 0) {                                                │
│      numberAboveZero = numbers[i];  // Error!                          │
│    }                                                                    │
│  }                                                                      │
│                                                                         │
│  ANALISIS TYPE INFERENCE:                                               │
│  ──────────────────────────────                                         │
│                                                                         │
│  Baris 1: let numberAboveZero = false;                                 │
│  ───────────┬──────────────────┬───                                     │
│             │                  │                                        │
│          Declaration      Initialization                               │
│                                │                                        │
│                                ▼                                        │
│                    TypeScript menganalisis:                            │
│                    "Oh, nilainya false (boolean)"                      │
│                                │                                        │
│                                ▼                                        │
│                    TypeScript memutuskan:                              │
│                    numberAboveZero: boolean ✅                         │
│                                                                         │
│  Baris 5: numberAboveZero = numbers[i];                                │
│  ───────────┬────────────────────────┬───                              │
│             │                        │                                 │
│        Assignment                  Nilai                               │
│                                    │                                 │
│                                    ▼                                 │
│                        numbers[i] adalah number                        │
│                                    │                                 │
│                                    ▼                                 │
│                    TypeScript bingung:                                 │
│                    "Tapi tadi sudah aku putuskan boolean!              │
│                     Kok sekarang diberi number? ❌"                     │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  ERROR YANG MUNCUL:                                                     │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ❌ Type 'number' is not assignable to type 'boolean'.                 │
│                                                                         │
│  ALASAN:                                                               │
│  TypeScript menebak dari inisialisasi pertama (boolean)               │
│  dan TIDAK mengerti bahwa variabel ini bisa juga number.              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram Solusi dengan Union Type

```
┌─────────────────────────────────────────────────────────────────────────┐
│                SOLUSI: UNION TYPE DENGAN ANNOTATION                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  KODE DENGAN ANNOTATION:                                                │
│  ────────────────────────────                                          │
│  let numberAboveZero: boolean | number = false;                         │
│  ───────┬──────────────┬───┬───────┬─────┬───                           │
│         │              │   │       │     │                             │
│    Variable         Annotation   Nilai  │                             │
│       Name           (Union Type)  awal  │                             │
│                                        │                             │
│                          boolean | number                            │
│                          ─────┬────┬────                             │
│                               │    │                                 │
│                            Atau  Atau                                 │
│                                                                         │
│  ARTINYA:                                                              │
│  "numberAboveZero bisa berisi boolean ATAU number"                     │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  SEKARANG KODE BERJALAN NORMAL:                                         │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  Baris 1: let numberAboveZero: boolean | number = false;              │
│           │                                                            │
│           └─ Annotation eksplisit (boolean atau number)                │
│                                                                         │
│  Baris 5: numberAboveZero = numbers[i];  // numbers[i] = number        │
│           │                                                            │
│           └─ ✅ OK! number diizinkan                                   │
│                                                                         │
│  Baris 1: let numberAboveZero: boolean | number = false;              │
│           │                                                            │
│           └─ ✅ OK! false diizinkan (boolean)                          │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  HASIL: ✅ TIDAK ADA ERROR!                                             │
│                                                                         │
│  TypeScript mengerti:                                                   │
│  - Bisa diisi boolean (false, true)                                   │
│  - Bisa diisi number (0, 10, -5, dll)                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### A. Skenario 3: Variabel dengan Multiple Types

**Aturan:**
> Jika sebuah variabel bisa memiliki lebih dari satu tipe data yang berbeda, type inference tidak akan bekerja dengan benar. Kita harus menggunakan **Union Type** dengan annotation manual.

**Contoh Masalah:**
```typescript
const numbers = [-10, -1, 12];
let numberAboveZero = false;  // Inisialisasi dengan boolean

for (let i = 0; i < numbers.length; i++) {
  if (numbers[i] > 0) {
    numberAboveZero = numbers[i];  // Error! mencoba assign number
  }
}
```

**Kenapa Inference Gagal?**
1. Baris pertama: `numberAboveZero = false` → TypeScript menebak `boolean`
2. Di dalam loop: `numberAboveZero = numbers[i]` → mencoba assign `number`
3. TypeScript bingung: "Tadi sudah kuputuskan boolean, kok diberi number?"
4. Error muncul!

---

### B. Apa itu Union Type?

**Definisi:**
- **Union Type** = Tipe gabungan dari beberapa tipe
- Menggunakan simbol `|` (pipe/vertical bar)
- Artinya: "Bisa tipe A ATAU tipe B"

**Syntax:**
```typescript
let variable: type1 | type2 | type3;
//              └─┬──┘ └─┬──┘ └─┬──┘
//                 Atau  Atau  Atau
```

**Contoh-contoh:**
```typescript
// Bisa boolean ATAU number
let x: boolean | number;

// Bisa string ATAU number
let y: string | number;

// Bisa number ATAU string ATAU boolean
let z: number | string | boolean;
```

**Cara Membaca:**
- `boolean | number` dibaca: "boolean atau number"
- `string | number` dibaca: "string atau number"
- Tanda `|` seperti "OR" dalam logika

---

### C. Simbol Pipe `|` Bukan Huruf!

⚠️ **PENTING: Bukan Huruf `l` atau `I`!**

```typescript
// ✅ BENAR - Pipe/Vertical Bar
let x: boolean | number;  // Ini karakter pipe

// ❌ SALAH - Huruf kecil L
let x: boolean l number;  // Jangan gunakan huruf L!

// ❌ SALAH - Huruf besar i
let x: boolean I number;  // Jangan gunakan huruf i!
```

**Lokasi di Keyboard:**
- Di atas tombol `Enter` (biasanya)
- Sama tombol dengan `\` (backslash)
- Tekan `Shift` + `\` untuk dapat `|`

---

### D. Contoh Nyata: User Favorite Media

**Kasus Praktis:**
```typescript
// User bisa punya favorite media yang berbeda-beda
// Bisa blog post, image, book, atau movie

type BlogPost = { title: string, type: 'blog' };
type Image = { url: string, type: 'image' };
type Book = { title: string, author: string, type: 'book' };
type Movie = { title: string, duration: number, type: 'movie' };

// Union Type untuk favorite media
let favoriteMedia: BlogPost | Image | Book | Movie;

// Sekarang bisa assign berbagai tipe:
favoriteMedia = { title: "TypeScript Guide", type: 'blog' };
favoriteMedia = { url: "photo.jpg", type: 'image' };
favoriteMedia = { title: "1984", author: "Orwell", type: 'book' };
favoriteMedia = { title: "Inception", duration: 148, type: 'movie' };
```

**Penjelasan:**
- Satu variabel bisa menampung berbagai tipe object
- Praktis untuk data yang bisa berupa salah satu dari beberapa pilihan
- Union type membuat ini mungkin dengan aman

---

### E. Kapan Skenario Ini Terjadi?

**Contoh-contoh Nyata:**

1. **Status dengan Berbagai Tipe**
```typescript
// Status bisa string pesan ATAU number code
let status: string | number;

status = "Success";  // ✅ string
status = 200;        // ✅ number
```

2. **Input yang Bisa Berbagai Format**
```typescript
// Input bisa string URL ATAU object File
let input: string | File;

input = "https://example.com/image.jpg";  // ✅ string
input = new File(["content"], "file.txt"); // ✅ File object
```

3. **Return Value yang Berbeda**
```typescript
// Function bisa return number ATAU null
function findId(items: Item[]): number | null {
  const found = items.find(item => item.id);
  return found ? found.id : null;
}
```

---

## 4. Bedah Kode & Error

### Contoh 1: Error Tanpa Union Type ❌

```typescript
const numbers = [-10, -1, 12];
let numberAboveZero = false;  // TypeScript tebak: boolean

for (let i = 0; i < numbers.length; i++) {
  if (numbers[i] > 0) {
    numberAboveZero = numbers[i];  // ❌ ERROR!
  }
}

// Error yang muncul:
// ❌ Type 'number' is not assignable to type 'boolean'.
// ❌ Variable 'numberAboveZero' is declared as boolean
```

**Penjelasan Error:**
- TypeScript menebak `numberAboveZero` adalah `boolean`
- Kita mencoba assign `number` ke variabel `boolean`
- TypeScript mencegah untuk keamanan type

---

### Contoh 2: Solusi dengan Union Type ✅

```typescript
const numbers = [-10, -1, 12];
let numberAboveZero: boolean | number = false;  // ← Union type annotation

for (let i = 0; i < numbers.length; i++) {
  if (numbers[i] > 0) {
    numberAboveZero = numbers[i];  // ✅ OK! number diizinkan
  }
}

// Tidak ada error!
// TypeScript mengerti numberAboveZero bisa boolean atau number
```

**Penjelasan Solusi:**
- Annotation `boolean | number` memberi tahu TypeScript
- "Variabel ini bisa berisi boolean ATAU number"
- Assign `false` (boolean) = OK ✅
- Assign `numbers[i]` (number) = OK ✅

---

### Contoh 3: Union Type dengan Tiga Tipe

```typescript
// Bisa string, number, ATAU boolean
let multiType: string | number | boolean;

multiType = "hello";  // ✅ string
multiType = 123;      // ✅ number
multiType = true;     // ✅ boolean

// Semua valid karena union type mengizinkan ketiganya
```

---

### Contoh 4: Perbandingan dengan dan tanpa Annotation

```typescript
// ❌ TANPA annotation (inference salah)
let status = "active";
status = 200;  // Error: number tidak bisa assign ke string

// ✅ DENGAN annotation (union type)
let status: string | number = "active";
status = 200;  // OK! string | number mengizinkan keduanya
```

---

### Contoh 5: Praktis - Search Result

```typescript
// Pencarian bisa return User ATAU null jika tidak ditemukan
type User = { name: string, age: number };

function findUser(id: number): User | null {
  const user = database.find(id);
  return user || null;  // Return User atau null
}

const result: User | null = findUser(123);

// result bisa:
// - User object jika ditemukan
// - null jika tidak ditemukan
```

---

## Ringkasan Tiga Skenario Type Annotations

| Skenario | Kapan Digunakan | Solusi |
|----------|-----------------|--------|
| **1. Function return `any`** | Function seperti `JSON.parse()` | Annotation manual untuk hasil return |
| **2. Deklarasi terpisah** | Declaration dan initialization beda baris | Annotation: `let x: type;` ATAU inisialisasi langsung |
| **3. Multiple types** | Variabel bisa berisi berbagai tipe | Union Type: `let x: type1 \| type2;` |

**Aturan Emas:**
1. ✅ Selalu gunakan type inference jika memungkinkan
2. ⚠️ Gunakan annotation dalam 3 skenario di atas
3. 🎯 Tujuan: Hindari tipe `any` sama sekali

**Poin Penting:**
1. Union Type menggunakan simbol `|` (pipe, bukan huruf!)
2. Type inference hanya menebak dari inisialisasi pertama
3. Union Type diperlukan saat variabel bisa berisi berbagai tipe
4. Ini adalah skenario corner case (jarang terjadi tapi penting)
5. Akan dilihat lagi dalam proyek nyata di kursus ini
