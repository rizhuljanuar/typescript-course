# Pendekatan Buruk dengan Union Types

## 1. Inti Pembahasan (TL;DR)

Instruktur menunjukkan **pendekatan yang buruk** untuk menyelesaikan masalah sorting array vs string: menggunakan **Union Type** (`number[] | string`) dan **Type Guards** dengan if-else statement. Pendekatan ini akan membuat kode menjadi rumit dengan banyak conditional logic. Kita juga mempelajari bagaimana **Union Operator** bekerja di TypeScript: ketika kita menggabungkan dua tipe dengan `|`, TypeScript hanya mengizinkan akses ke **properties/methods yang dimiliki oleh KEDUA tipe** (intersection). Ini menyebabkan error "Index signature only permits reading" karena string immutable tidak mengizinkan index assignment.

## 2. Visualisasi Konsep (Union Type & Type Guards)

### 📊 Pendekatan Buruk: Union Type + If-Else Type Guards

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│              PENDEKATAN BURUK: UNION TYPE + TYPE GUARDS                        │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  class Sorter {                                                                  │
│    collection: number[] | string;  ← Union Type (bisa salah satu)               │
│                                                                                  │
│    sort(): void {                                                                │
│      const { length } = this.collection;                                         │
│                                                                                  │
│      for (let i = 0; i < length; i++) {                                          │
│        for (let j = 0; j < length - 1 - i; j++) {                                │
│                                                                                  │
│          ┌─────────────────────────────────────────────────────────────────┐   │
│          │  TYPE GUARD: Cek tipe collection                                │   │
│          │                                                                  │   │
│          │  if (collection adalah number[]) {                              │   │
│          │    // Logika untuk array numbers                                │   │
│          │    if (this.collection[j] > this.collection[j + 1]) {           │   │
│          │      // Swap dengan temp variable                                │   │
│          │    }                                                             │   │
│          │  }                                                               │   │
│          │  else if (collection adalah string) {                            │   │
│          │    // Logika untuk string                                       │   │
│          │    // Logika berbeda untuk comparison dan swap                  │   │
│          │  }                                                               │   │
│          └─────────────────────────────────────────────────────────────────┘   │
│        }                                                                         │
│      }                                                                           │
│    }                                                                             │
│  }                                                                               │
│                                                                                  │
│  ❌ PROBLEMA:                                                                    │
│  - Kode menjadi rumit dengan banyak if-else                                     │
│  - Sulit untuk maintain                                                         │
│  - Melanggar prinsip DRY (Don't Repeat Yourself)                                │
│  - Setiap tambah tipe data baru, harus tambah if-else baru                      │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 🔍 Cara Kerja Union Operator (Intersection of Properties)

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│            UNION OPERATOR: HANYA PROPERTIES YANG SAMA (INTERSECTION)           │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  TYPE 1: number[]                                          │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  Properties:                                                             │   │
│  │  ✅ length           ✅ slice()             ✅ indexOf()                 │   │
│  │  ✅ map()            ✅ filter()            ✅ forEach()                 │   │
│  │  ✅ push()           ✅ pop()               ❌ toUpperCase()             │   │
│  │  ✅ [index] (read & write)                                           │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
│  TYPE 2: string                                                   │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  Properties:                                                             │   │
│  │  ✅ length           ✅ slice()             ✅ indexOf()                 │   │
│  │  ✅ toUpperCase()   ✅ toLowerCase()       ❌ map()                     │   │
│  │  ✅ toLowerCase()   ✅ charAt()            ❌ push()                    │   │
│  │  ✅ [index] (read only) ❌ tidak bisa write                           │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
│  UNION: number[] | string                                                        │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  Properties yang BOLEH diakses (Hanya yang ada di KEDUA tipe):         │   │
│  │                                                                         │   │
│  │  ✅ length           → Ada di array dan string                          │   │
│  │  ✅ slice()          → Ada di array dan string                          │   │
│  │  ✅ indexOf()        → Ada di array dan string                          │   │
│  │  ❌ push()           → Hanya di array                                   │   │
│  │  ❌ toUpperCase()    → Hanya di string                                  │   │
│  │  ⚠️ [index]          → BISA read, TIDAK BISA write!                     │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 🚫 Masalah Index Assignment dengan Union Type

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│              ERROR: INDEX SIGNATURE ONLY PERMITS READING                       │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  collection: number[] | string;                                                │
│                                                                                  │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  CODE:                                                                   │   │
│  │  this.collection[0] = 10;  ← Error!                                      │   │
│  │                                                                          │   │
│  │  ERROR MESSAGE:                                                          │   │
│  │  "Index signature in type 'string | number[]' only permits reading."    │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
│  KENAPA ERROR?                                                                   │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  • number[]: [index] bisa READ dan WRITE ✅                            │   │
│  │  • string:   [index] hanya bisa READ ❌ (immutable)                    │   │
│  │                                                                          │   │
│  │  TypeScript mengambil "common denominator"                              │   │
│  │  → Karena string tidak bisa write, union type juga tidak bisa write    │   │
│  │                                                                          │   │
│  │  Logika: "Jika salah satu tidak bisa write, gabungan juga tidak bisa"  │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
│  VISUALISASI:                                                                    │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  number[]  →  [10, 3, -5]  →  numbers[0] = 200  ✅ BERHASIL             │   │
│  │  string    →  "red"       →  color[0] = 'Y'      ❌ GAGAL (immutable)   │   │
│  │                                                                          │   │
│  │  Union: number[] | string                                                │   │
│  │  → collection[0] = 10  ❌ ERROR!                                         │   │
│  │    (TypeScript melindungi dari operasi yang tidak aman)                 │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 📊 Perbandingan Properties: Array vs String

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│             COMPARISON PROPERTIES: number[] vs string                          │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  PROPERTY/METHOD          │ number[]  │ string   │ number[] │ string          │
│                            │           │          │ | string │ UNION ONLY ✅   │
│  ─────────────────────────────────────────────────────────────────────────────  │
│  length                    │ ✅         │ ✅       │ ✅                          │
│  [index] - READ             │ ✅         │ ✅       │ ✅                          │
│  [index] - WRITE            │ ✅         │ ❌       │ ❌ (restricted)            │
│  slice()                    │ ✅         │ ✅       │ ✅                          │
│  indexOf()                  │ ✅         │ ✅       │ ✅                          │
│  toString()                │ ✅         │ ✅       │ ✅                          │
│  map()                      │ ✅         │ ❌       │ ❌                          │
│  filter()                   │ ✅         │ ❌       │ ❌                          │
│  push()                     │ ✅         │ ❌       │ ❌                          │
│  pop()                      │ ✅         │ ❌       │ ❌                          │
│  toUpperCase()              │ ❌         │ ✅       │ ❌                          │
│  toLowerCase()              │ ❌         │ ✅       │ ❌                          │
│  charCodeAt()               │ ❌         │ ✅       │ ❌                          │
│  charAt()                   │ ❌         │ ✅       │ ❌                          │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### 🎌 **Recap Masalah dari Video Sebelumnya**

Instruktur mereview dua masalah utama:

**Masalah 1: Comparison**
```typescript
if (this.collection[j] > this.collection[j + 1]) {
  // Untuk array numbers: ✅ Works (10 > 3 → true)
  // Untuk string: ❌ Broken ('X' > 'a' → false, karena ASCII)
}
```

**Masalah 2: Swap**
```typescript
const leftHand = this.collection[j];
this.collection[j] = this.collection[j + 1];      ❌ Error untuk string!
this.collection[j + 1] = leftHand;               ❌ Error untuk string!
// Untuk array numbers: ✅ Works
// Untuk string: ❌ Error (string immutable)
```

### 📌 **Pendekatan Buruk: Union Type**

Instruktur memperkenalkan pendekatan yang TIDAK direkomendasikan:

**Langkah 1: Update tipe collection dengan Union Type**
```typescript
class Sorter {
  constructor(public collection: number[] | string) {}
  //                                                ↑
  //                                      Union Operator (|)
  sort(): void {
    // ...
  }
}
```

**Penjelasan Union Operator (`|`):**
- `number[] | string` artinya collection bisa berupa:
  - Array of numbers, ATAU
  - String
- Ini adalah **Union Type**
- Bukan "keduanya sekaligus", tapi "salah satu dari keduanya"

### 📌 **Langkah 2: Memahami Union Type dengan Contoh Sebelumnya**

Instrustruktur mereview project sebelumnya tentang Company dan User:

```typescript
// Dari project sebelumnya
type Company = {
  companyName: string;
  catchphrase: string;
  location: { lat: number; lng: number };
};

type User = {
  name: string;
  location: { lat: number; lng: number };
};

// Union Type
type CompanyOrUser = Company | User;

// Hanya properties yang sama di KEDUA tipe yang bisa diakses:
const entity: CompanyOrUser = getEntity();

console.log(entity.location); // ✅ Works (ada di Company dan User)
console.log(entity.companyName); // ❌ Error (hanya di Company)
console.log(entity.name); // ❌ Error (hanya di User)
console.log(entity.catchphrase); // ❌ Error (hanya di Company)
```

**Aturan Union Type:**
> TypeScript mengizinkan akses hanya ke properties/methods yang ada di SEMUA tipe dalam union

### 📌 **Langkah 3: Menerapkan ke Array dan String**

Sekarang mari kita lihat apa yang terjadi dengan `number[] | string`:

```typescript
class Sorter {
  constructor(public collection: number[] | string) {}

  sort(): void {
    const { length } = this.collection; // ✅ Works (ada di array dan string)

    // Coba akses property/method:
    this.collection.push(10);  // ❌ Error (hanya di array)
    this.collection.toUpperCase(); // ❌ Error (hanya di string)
    this.collection.slice(0, 1); // ✅ Works (ada di array dan string)
  }
}
```

**Visualisasi Properties:**
```
number[]                string                 number[] | string
─────────────────────────────────────────────────────────────────
✅ length              ✅ length              ✅ length
✅ slice()             ✅ slice()             ✅ slice()
✅ indexOf()           ✅ indexOf()           ✅ indexOf()
✅ push()              ❌ push()              ❌ push()
❌ toUpperCase()       ✅ toUpperCase()       ❌ toUpperCase()
```

### 📌 **Langkah 4: Masalah Index Assignment**

Ini adalah bagian yang paling penting!

```typescript
class Sorter {
  constructor(public collection: number[] | string) {}

  sort(): void {
    const { length } = this.collection;

    for (let i = 0; i < length; i++) {
      for (let j = 0; j < length - 1 - i; j++) {
        // ❌ ERROR DI SINI!
        if (this.collection[j] > this.collection[j + 1]) {
          const leftHand = this.collection[j];
          this.collection[j] = this.collection[j + 1];      ❌ ERROR!
          this.collection[j + 1] = leftHand;               ❌ ERROR!
        }
      }
    }
  }
}
```

**Error Message:**
```
Index signature in type 'string | number[]' only permits reading.
```

**Kenapa error?**

Instruktur menjelaskan dengan diagram:
> "TypeScript is 100% aware that we can update values inside of an array by using that index notation... TypeScript knows that strings do not support that."

**Logika TypeScript:**
1. `number[]` mengizinkan index assignment: `arr[0] = 10` ✅
2. `string` TIDAK mengizinkan index assignment: `str[0] = 'a'` ❌
3. Karena union type mengambil "common denominator":
   - Jika salah satu TIDAK mengizinkan write
   - Maka union type JUGA TIDAK mengizinkan write
4. Hasilnya: `number[] | string` hanya mengizinkan **READ**, bukan **WRITE**

**Analogi Sederhana:**
```
Anda punya dua kartu:
- Kartu A: Bisa masuk ke Ruang Merah dan Ruang Biru
- Kartu B: Hanya bisa masuk ke Ruang Biru

Jika Anda punya "Kartu A atau Kartu B" (Union):
→ Anda hanya bisa masuk ke Ruang Biru (irisan dari keduanya)

Sama seperti:
- number[]: Bisa READ dan WRITE
- string: Hanya bisa READ
- number[] | string: Hanya bisa READ (irisan dari keduanya)
```

### 📌 **Langkah 5: Pendekatan Buruk dengan Type Guards**

Instruktur menunjukkan bagaimana developer mungkin mencoba menyelesaikan masalah ini:

```typescript
class Sorter {
  constructor(public collection: number[] | string) {}

  sort(): void {
    const { length } = this.collection;

    for (let i = 0; i < length; i++) {
      for (let j = 0; j < length - 1 - i; j++) {

        // TYPE GUARD: Cek apakah collection adalah array
        if (Array.isArray(this.collection)) {
          // Logika untuk array numbers
          if (this.collection[j] > this.collection[j + 1]) {
            const leftHand = this.collection[j];
            this.collection[j] = this.collection[j + 1];      ✅ OK sekarang!
            this.collection[j + 1] = leftHand;               ✅ OK sekarang!
          }
        }
        // TYPE GUARD untuk string
        else if (typeof this.collection === 'string') {
          // Logika untuk string
          // ... logic khusus string
        }
      }
    }
  }
}
```

**Kenapa Type Guard membuat error hilang?**

Ketika kita menggunakan `Array.isArray(this.collection)`:
- TypeScript mempersempit (narrows) tipe `collection` dari `number[] | string`
- Menjadi hanya `number[]` di dalam blok `if`
- Jadi index assignment menjadi valid

**TAPI ini masih PENDekATAN YANG BURUK karena:**
- Kode menjadi rumit dengan banyak if-else
- Sulit untuk maintain
- Melanggar prinsip DRY
- Setiap tambah tipe data baru, harus tambah if-else baru

### 📌 **Recap: Union Type Restriction**

Instruktur memberikan diagram yang jelas:

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                  UNION TYPE RESTRICTION: number[] | string                     │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  TypeScript bertanya: "Apa properties yang dimiliki KEDUA tipe?"                 │
│                                                                                  │
│  Properties Check:                                                              │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  Property          │ number[]  │ string   │ Can Access?                │   │
│  ├─────────────────────────────────────────────────────────────────────────┤   │
│  │  length            │    ✅     │   ✅     │     ✅ YES                  │   │
│  │  slice()           │    ✅     │   ✅     │     ✅ YES                  │   │
│  │  indexOf()         │    ✅     │   ✅     │     ✅ YES                  │   │
│  │  [index] READ      │    ✅     │   ✅     │     ✅ YES                  │   │
│  │  [index] WRITE     │    ✅     │   ❌     │     ❌ NO                  │   │
│  │  push()            │    ✅     │   ❌     │     ❌ NO                  │   │
│  │  toUpperCase()     │    ❌     │   ✅     │     ❌ NO                  │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
│  KESIMPULAN:                                                                    │
│  Hanya properties yang ada di KEDUA tipe yang bisa diakses                       │
│  Untuk operasi WRITE: hanya boleh jika KEDUA tipe mengizinkan                   │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## 4. Bedah Kode & Error

### 📝 **Kode Pendekatan Buruk dengan Union Type**

```typescript
// File: src/index.ts

class Sorter {
  // Union Type: collection bisa number[] ATAU string
  constructor(public collection: number[] | string) {}

  sort(): void {
    const { length } = this.collection; // ✅ Works (ada di keduanya)

    for (let i = 0; i < length; i++) {
      for (let j = 0; j < length - 1 - i; j++) {

        // ❌ ERROR: Index signature only permits reading
        if (this.collection[j] > this.collection[j + 1]) {
          const leftHand = this.collection[j];
          this.collection[j] = this.collection[j + 1];      ❌ ERROR!
          this.collection[j + 1] = leftHand;               ❌ ERROR!
        }
      }
    }
  }
}
```

### 📝 **Error Message Lengkap**

```
Error: Index signature in type 'string | number[]' only permits reading.

this.collection[j] = this.collection[j + 1];
~~~~~~~~~~~~~~~~~~~~~~~~~

Error: Index signature in type 'string | number[]' only permits reading.

this.collection[j + 1] = leftHand;
~~~~~~~~~~~~~~~~~~~~~~~~~
```

### 📝 **Penjelasan Error Message**

**Apa artinya?**
- TypeScript melindungi dari operasi yang tidak aman
- `string` tidak mengizinkan index assignment (immutable)
- `number[] | string` mengambil sifat paling restriktif
- Hasilnya: union type juga tidak mengizinkan index assignment

**Kenapa begitu?**
```
Jika TypeScript mengizinkan ini:
  this.collection[0] = 10;

Dan collection ternyata string, maka:
  "hello"[0] = 10  → Ini akan GAGAL di runtime!

Jadi TypeScript mencegahnya di compile time untuk keamanan.
```

### 📝 **Demonstrasi Union Type Restriction**

```typescript
// Demo 1: Properties yang boleh diakses
const collection: number[] | string = [10, 3, -5];

console.log(collection.length);     // ✅ Works
console.log(collection.slice(0, 1)); // ✅ Works
console.log(collection.indexOf(3));  // ✅ Works

collection.push(10);                // ❌ Error
collection.toUpperCase();           // ❌ Error

// Demo 2: Index access
const arr: number[] | string = [10, 3, -5];

console.log(arr[0]);    // ✅ READ: Works
arr[0] = 200;          // ❌ WRITE: Error!

// Demo 3: Narowing dengan Type Guard
if (Array.isArray(arr)) {
  console.log(arr[0]);    // ✅ READ: Works
  arr[0] = 200;          // ✅ WRITE: Works sekarang!
  // TypeScript tahu ini number[] di dalam blok if
}
```

### 📝 **Contoh Lengkap Pendekatan Buruk**

```typescript
class Sorter {
  constructor(public collection: number[] | string) {}

  sort(): void {
    const { length } = this.collection;

    for (let i = 0; i < length; i++) {
      for (let j = 0; j < length - 1 - i; j++) {

        // TYPE GUARD 1: Array
        if (Array.isArray(this.collection)) {
          // TypeScript narrows ke number[] di sini
          if (this.collection[j] > this.collection[j + 1]) {
            const leftHand = this.collection[j];
            this.collection[j] = this.collection[j + 1];      ✅ OK
            this.collection[j + 1] = leftHand;               ✅ OK
          }
        }
        // TYPE GUARD 2: String
        else if (typeof this.collection === 'string') {
          // TypeScript narrows ke string di sini
          // Logika khusus string harus di sini
          // ...
        }
      }
    }
  }
}
```

### 🔴 **Error & Masalah yang Mungkin Terjadi**

| Error | Penyebab | Solusi |
|-------|----------|--------|
| `Index signature only permits reading` | Union type `string \| number[]` tidak mengizinkan write | Gunakan type guard untuk narrow tipe |
| `Property 'push' does not exist` | `push()` hanya ada di array, bukan string | Gunakan type guard `Array.isArray()` |
| `Property 'toUpperCase' does not exist` | `toUpperCase()` hanya ada di string | Gunakan type guard `typeof === 'string'` |
| Kode menjadi rumit | Banyak if-else untuk setiap tipe | Gunakan pendekatan yang lebih baik (polymorphism) |

### 🔴 **Masalah dengan Pendekatan Union Type + Type Guards**

**❌ Masalah 1: Kode Menjadi Rumit**
```typescript
// Setiap tipe butuh logic sendiri
if (Array.isArray(collection)) {
  // Logic array
} else if (typeof collection === 'string') {
  // Logic string
} else if (// linked list?) {
  // Logic linked list
} // ... dan seterusnya
```

**❌ Masalah 2: Sulit Diperluas**
```typescript
// Setiap kali tambah tipe baru, harus:
// 1. Update union type
// 2. Tambah type guard baru
// 3. Tambah logic baru
// 4. Risk of breaking existing code
```

**❌ Masalah 3: Melanggar Open/Closed Principle**
```typescript
// Software entities should be:
// - Open for extension
// - Closed for modification

// Dengan pendekatan ini:
// - Setiap tipe baru = modify existing code ❌
```

**❌ Masalah 4: Duplication of Logic**
```typescript
// Loop logic sama, tapi comparison/swap logic beda
for (let i = 0; i < length; i++) {
  for (let j = 0; j < length - 1 - i; j++) {
    if (array) {
      // comparison & swap array
    } else if (string) {
      // comparison & swap string
    }
  }
}
```

### 💡 **Tips Memahami Union Type**

**1. Ingat Aturan Utama:**
```
Union Type (A | B) = Hanya properties yang ada di A DAN B
```

**2. Visualisasi dengan Venn Diagram:**
```
    A               B
  ┌─────┐         ┌─────┐
  │  ●  │         │  ●  │
  │ ●●● │         │ ●●● │
  │  ●  │         │  ●  │
  └─────┘         └─────┘
      └─────────┬─────────┘
              A | B
         (Intersection)
```

**3. Narowing Type dengan Type Guards:**
```typescript
function process(value: string | number) {
  // Di sini: string | number

  if (typeof value === 'string') {
    // Di sini: string (narrowed)
    value.toUpperCase(); // ✅
  } else {
    // Di sini: number (narrowed)
    value.toFixed(2); // ✅
  }
}
```

**4. Common Type Guards:**
```typescript
// Primitives
typeof value === 'string'
typeof value === 'number'
typeof value === 'boolean'

// Arrays
Array.isArray(value)

// Objects with specific property
'value' in obj
instanceof Constructor
```

---

**📌 Status:** Kita memahami pendekatan buruk dengan union types! Meskipun bisa bekerja dengan type guards, pendekatan ini membuat kode rumit dan sulit di-maintain.

**🎯 Konsep Kunci yang Dipelajari:**
- **Union Type (`|`)** → Menggabungkan tipe, hanya properties yang sama yang bisa diakses
- **Type Guards** → Menpersempit tipe dengan conditional check
- **Union Restriction** → Untuk operasi write, semua tipe harus mengizinkannya
- **Index Signature** → Union `string | number[]` hanya permit reading
- **Common Denominator** → TypeScript mengambil sifat paling restriktif

**🚀 Langkah Berikutnya!** Di video berikutnya, kita akan melihat pendekatan yang BAIK menggunakan **Interface dan Polymorphism** untuk membuat kode yang真正 reusable dan mudah di-maintain!
