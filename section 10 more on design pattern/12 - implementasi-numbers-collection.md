# Implementasi NumbersCollection Class

## 1. Inti Pembahasan (TL;DR)

Kita membuat **NumbersCollection class** yang menampung logic spesifik untuk array of numbers: comparison dan swapping. Logic ini diekstrak dari Sorter class sehingga Sorter menjadi 100% generik, sedangkan NumbersCollection menangani semua operasi yang spesifik untuk tipe data number. Kita juga mempelajari **getter keyword** untuk membuat property yang terasa natural seperti `array.length`.

## 2. Visualisasi Konsep (NumbersCollection Architecture)

### Struktur NumbersCollection Class

```
┌─────────────────────────────────────────────────────────────────┐
│                   NUMBERS COLLECTION CLASS                      │
│  (Khusus untuk Array of Numbers)                                │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  Properties:                                              │  │
│  │  - data: number[]    ← Array numbers yang akan di-sort   │  │
│  │                                                         │  │
│  │  Getter:                                                 │  │
│  │  - get length(): number  ← Mengembalikan panjang array  │  │
│  │                         (dipanggil seperti property)     │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  Methods:                                                  │  │
│  │                                                           │  │
│  │  compare(leftIndex, rightIndex): boolean                  │  │
│  │  ───────────────────────────────────────────────────────  │  │
│  │  Input:  Index dua elemen yang akan dibandingkan         │  │
│  │  Output: true  → perlu swap                               │  │
│  │          false → sudah benar, tidak perlu swap            │  │
│  │                                                           │  │
│  │  swap(leftIndex, rightIndex): void                        │  │
│  │  ───────────────────────────────────────────────────────  │  │
│  │  Input:  Index dua elemen yang akan ditukar              │  │
│  │  Output: Melakukan swapping in-place pada array data     │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### Alur Data dari NumbersCollection ke Sorter

```
┌─────────────────────────────────────────────────────────────────┐
│                     INDEX-NOTES.TS                              │
│                                                                 │
│  1. Buat NumbersCollection dengan data                          │
│     numbersCollection = new NumbersCollection([10, 3, -5, 0])   │
│                                                                 │
│  2. Buat Sorter dan masukkan collection                         │
│     sorter = new Sorter(numbersCollection)                      │
│                                                                 │
│  3. Jalankan sorting                                            │
│     sorter.sort()                                               │
│                                                                 │
│  4. Akses hasil sorting                                          │
│     numbersCollection.data → [-5, 0, 3, 10]                     │
└─────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                     SORTER.SORT() METHOD                        │
│                                                                 │
│  sort(): void {                                                 │
│    const { length } = this.collection;  // ← Getter dipanggil   │
│                                                                 │
│    for (let i = 0; i < length; i++) {                           │
│      for (let j = 0; j < length - i - 1; j++) {                 │
│        // DELEGATE ke NumbersCollection                         │
│        if (this.collection.compare(j, j + 1)) {  // ← compare   │
│          this.collection.swap(j, j + 1);           // ← swap    │
│        }                                                        │
│      }                                                          │
│    }                                                            │
│  }                                                              │
└─────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                  NUMBERS COLLECTION METHODS                     │
│                                                                 │
│  compare(leftIndex: number, rightIndex: number): boolean {     │
│    return this.data[leftIndex] > this.data[rightIndex];        │
│    // true jika elemen kiri > elemen kanan (perlu swap)        │
│  }                                                              │
│                                                                 │
│  swap(leftIndex: number, rightIndex: number): void {           │
│    const leftHand = this.data[leftIndex];                      │
│    this.data[leftIndex] = this.data[rightIndex];               │
│    this.data[rightIndex] = leftHand;                           │
│    // Swap posisi dua elemen                                   │
│  }                                                              │
│                                                                 │
│  get length(): number {                                         │
│    return this.data.length;                                    │
│    // Dipanggil tanpa parentheses: collection.length           │
│  }                                                              │
└─────────────────────────────────────────────────────────────────┘
```

### Perbandingan: Method vs Getter

| Aspek | Method Biasa | Getter (get keyword) |
|-------|--------------|---------------------|
| **Syntax definisi** | `length(): number` | `get length(): number` |
| **Syntax pemanggilan** | `collection.length()` | `collection.length` |
| **Kapan digunakan** | Untuk aksi/operasi | Untuk mengambil nilai properti |
| **Contoh familiar** | `array.toString()` | `array.length` |
| **Tujuan di sini** | Kurang natural | Lebih natural, mirip array/string |

### Visualisasi Swap Logic

```
BEFORE SWAP (leftIndex=0, rightIndex=1):
┌─────┬─────┬─────┬─────┐
│  10 │  3  │ -5  │  0  │
└─────┴─────┴─────┴─────┘
   ↑     ↑
   │     │
 left   right
 Index  Index

compare(0, 1) → 10 > 3 → TRUE → Perlu swap!

SWAP PROCESS:
┌─────────────────────────────────────────────────────┐
│  const leftHand = this.data[0];     // 10           │
│  this.data[0] = this.data[1];       // data[0] = 3  │
│  this.data[1] = leftHand;           // data[1] = 10 │
└─────────────────────────────────────────────────────┘

AFTER SWAP:
┌─────┬─────┬─────┬─────┐
│  3  │ 10  │ -5  │  0  │
└─────┴─────┴─────┴─────┘
   ↑     ↑
  3     10
```

## 3. Penjelasan Detail (Step-by-Step)

### Step 1: Membuat File NumbersCollection.ts

**Konsep:** Kita membuat file terpisah untuk class yang menangani logic spesifik array of numbers.

**Struktur awal:**
```typescript
export class NumbersCollection {
  // Property untuk menampung array numbers
  data: number[];

  // Constructor untuk menerima array numbers
  constructor(data: number[]) {
    this.data = data;
  }
}
```

### Step 2: Menggunakan Constructor Shorthand

**Konsep:** TypeScript memiliki shortcut untuk mendeklarasikan property dan sekaligus menerima argument di constructor.

**Sebelum:**
```typescript
data: number[];

constructor(data: number[]) {
  this.data = data;
}
```

**Sesudah (dengan modifier):**
```typescript
constructor(public data: number[]) {}
```

**Penjelasan:**
- Keyword `public` di depan parameter `data` otomatis:
  1. Membuat property bernama `data`
  2. Menyimpan nilai parameter ke property tersebut
- 100% equivalent, tapi lebih ringkas

### Step 3: Implementasi compare() Method

**Konsep:** Method ini memutuskan apakah dua elemen perlu ditukar posisinya.

**Signature:**
```typescript
compare(leftIndex: number, rightIndex: number): boolean
```

**Parameter:**
- `leftIndex`: Posisi elemen di kiri pair
- `rightIndex`: Posisi elemen di kanan pair

**Return value:**
- `true`: Elemen kiri lebih besar dari kanan → perlu swap
- `false`: Elemen kiri lebih kecil atau sama → tidak perlu swap

**Implementasi:**
```typescript
compare(leftIndex: number, rightIndex: number): boolean {
  return this.data[leftIndex] > this.data[rightIndex];
}
```

**Kenapa butuh dua parameter?**
Instruktur menjelaskan bahwa secara teknis kita hanya butuh `leftIndex` karena `rightIndex` selalu `leftIndex + 1`. Tapi dia sengaja memberi dua parameter untuk:
- Membuat code lebih explicit dan jelas
- Memudahkan pembaca memahami bahwa kita membandingkan DUA elemen
- Lebih mudah dipahami untuk pemula

### Step 4: Implementasi swap() Method

**Konsep:** Method ini melakukan swapping posisi dua elemen dalam array.

**Signature:**
```typescript
swap(leftIndex: number, rightIndex: number): void
```

**Logic swapping:**
```typescript
swap(leftIndex: number, rightIndex: number): void {
  // 1. Simpan nilai elemen kiri ke temporary variable
  const leftHand = this.data[leftIndex];

  // 2. Timpa elemen kiri dengan elemen kanan
  this.data[leftIndex] = this.data[rightIndex];

  // 3. Timpa elemen kanan dengan nilai kiri yang sudah disimpan
  this.data[rightIndex] = leftHand;
}
```

**Urutan penting!** Jika tidak pakai temporary variable, kita akan kehilangan nilai asli:

❌ **Salah (tanpa temporary):**
```typescript
this.data[leftIndex] = this.data[rightIndex];  // Nilai left hilang!
this.data[rightIndex] = this.data[leftIndex];  // Kedua posisi jadi sama
```

✅ **Benar (dengan temporary):**
```typescript
const leftHand = this.data[leftIndex];         // Simpan dulu
this.data[leftIndex] = this.data[rightIndex];  // Timpa left
this.data[rightIndex] = leftHand;              // Timpa right dengan nilai left asli
```

### Step 5: Implementasi Getter untuk length

**Konsep:** Kita perlu cara untuk Sorter bisa mendapatkan panjang collection. Ada dua cara:

**Opsi 1: Method biasa**
```typescript
length(): number {
  return this.data.length;
}

// Dipanggil dengan: collection.length()
```

**Opsi 2: Getter (dipilih)**
```typescript
get length(): number {
  return this.data.length;
}

// Dipanggil dengan: collection.length (tanpa parentheses)
```

**Kenapa pakai getter?**
- Lebih natural, konsisten dengan cara kita mengakses `array.length` atau `string.length`
- Sorter tidak perlu tahu bahwa ini adalah method call
- Syntax lebih clean

**Keyword `get` membuat:**
- Function dipanggil seperti property
- Tidak perlu parentheses saat pemanggilan
- Tetap bisa mengambil return value

**Contoh penggunaan:**
```typescript
const collection = new NumbersCollection([10, 3, -5, 0]);

// Dengan getter:
console.log(collection.length);  // 4 (tanpa parentheses)

// Jika pakai method biasa:
console.log(collection.length()); // 4 (dengan parentheses)
```

### Step 6: Update Sorter Class

**Perubahan yang dilakukan:**

1. **Import NumbersCollection:**
   ```typescript
   import { NumbersCollection } from './NumbersCollection';
   ```

2. **Update type annotation:**
   ```typescript
   // Sebelumnya:
   constructor(public collection: any /* TODO: Fix type later */) {}

   // Sekarang:
   constructor(public collection: NumbersCollection) {}
   ```

3. **Delegasi comparison ke collection:**
   ```typescript
   // Sebelumnya:
   if (this.collection[j] > this.collection[j + 1]) {

   // Sekarang:
   if (this.collection.compare(j, j + 1)) {
   ```

4. **Delegasi swapping ke collection:**
   ```typescript
   // Sebelumnya:
   const temp = this.collection[j];
   this.collection[j] = this.collection[j + 1];
   this.collection[j + 1] = temp;

   // Sekarang:
   this.collection.swap(j, j + 1);
   ```

### Step 7: Testing di index-notes.ts

**Flow penggunaan baru:**

```typescript
// Import class yang diperlukan
import { Sorter } from './Sorter';
import { NumbersCollection } from './NumbersCollection';

// 1. Buat NumbersCollection dengan data yang akan di-sort
const numbersCollection = new NumbersCollection([10, 3, -5, 0]);

// 2. Buat Sorter dan masukkan collection
const sorter = new Sorter(numbersCollection);

// 3. Jalankan sorting
sorter.sort();

// 4. Akses hasil dari NumbersCollection.data
console.log(numbersCollection.data);  // Output: [-5, 0, 3, 10]
```

**Perubahan dari flow lama:**
- ❌ Lama: `new Sorter([10, 3, -5, 0])` → langsung pass array
- ✅ Baru: `new NumbersCollection([10, 3, -5, 0])` → bungkus dulu, lalu pass ke Sorter

## 4. Bedah Kode & Error

### Kode Lengkap: NumbersCollection.ts

```typescript
export class NumbersCollection {
  // Constructor shorthand: public keyword otomatis membuat property
  constructor(public data: number[]) {}

  // Method untuk membandingkan dua elemen
  compare(leftIndex: number, rightIndex: number): boolean {
    // Return true jika elemen kiri lebih besar dari kanan
    // Ini menandakan bubble sort perlu menukar posisi
    return this.data[leftIndex] > this.data[rightIndex];
  }

  // Method untuk menukar posisi dua elemen
  swap(leftIndex: number, rightIndex: number): void {
    // Simpan nilai elemen kiri (penting! jangan sampai hilang)
    const leftHand = this.data[leftIndex];

    // Timpa posisi kiri dengan elemen kanan
    this.data[leftIndex] = this.data[rightIndex];

    // Timpa posisi kanan dengan nilai kiri yang sudah disimpan
    this.data[rightIndex] = leftHand;
  }

  // Getter untuk mengakses panjang array seperti property
  get length(): number {
    return this.data.length;
  }
}
```

### Kode Lengkap: Sorter.ts (Updated)

```typescript
import { NumbersCollection } from './NumbersCollection';

export class Sorter {
  // Type annotation sekarang spesifik: NumbersCollection
  constructor(public collection: NumbersCollection) {}

  sort(): void {
    // Getter length dipanggil tanpa parentheses
    const { length } = this.collection;

    for (let i = 0; i < length; i++) {
      for (let j = 0; j < length - i - 1; j++) {
        // Delegasi comparison ke NumbersCollection
        // Return true jika perlu swap
        if (this.collection.compare(j, j + 1)) {
          // Delegasi swapping ke NumbersCollection
          this.collection.swap(j, j + 1);
        }
      }
    }
  }
}
```

### Kode Lengkap: index-notes.ts (Testing)

```typescript
import { Sorter } from './Sorter';
import { NumbersCollection } from './NumbersCollection';

// Test Case 1: Array biasa
const numbersCollection = new NumbersCollection([10, 3, -5, 0]);
const sorter = new Sorter(numbersCollection);

sorter.sort();

console.log(numbersCollection.data);  // Output: [-5, 0, 3, 10]

// Test Case 2: Array dengan angka besar
const numbersCollection2 = new NumbersCollection([100000, 3, -5, 0]);
const sorter2 = new Sorter(numbersCollection2);

sorter2.sort();

console.log(numbersCollection2.data);  // Output: [-5, 0, 3, 100000]
```

### Error yang Mungkin Terjadi

**Error 1: Typo dalam swap() method**

```typescript
// ❌ SALAH: Typo pada variable name
swap(leftIndex: number, rightIndex: number): void {
  const leftHand = this.data[leftIndex];
  this.data[leftIndex] = this.data[rightIndex];
  this.data[rightIndex] = leftHandd;  // Typo: leftHandd
}

// Error: Cannot find name 'leftHandd'
```

**Solusi:** Pastikan semua variable name konsisten. Editor akan men-highlight jika ada typo.

**Error 2: Memanggil getter seperti method**

```typescript
// ❌ SALAH: Memanggil getter dengan parentheses
const collection = new NumbersCollection([1, 2, 3]);
console.log(collection.length());  // Error: This expression is not callable

// ✅ BENAR: Getter dipanggil tanpa parentheses
console.log(collection.length);  // 3
```

**Error 3: Lupa export keyword**

```typescript
// ❌ SALAH: Lupa export di NumbersCollection.ts
class NumbersCollection { ... }

// Error di Sorter.ts:
// Module '"./NumbersCollection"' has no exported member 'NumbersCollection'
```

**Solusi:** Tambahkan `export` keyword:
```typescript
export class NumbersCollection { ... }
```

### Checklist yang Sudah Selesai

✅ NumbersCollection class dibuat dengan property `data`
✅ Constructor shorthand menggunakan `public` modifier
✅ `compare()` method diimplementasikan dengan return boolean
✅ `swap()` method diimplementasikan dengan 3-step logic
✅ Getter `length` dibuat dengan `get` keyword
✅ Sorter class diupdate dengan import NumbersCollection
✅ Type annotation `collection` diubah dari `any` ke `NumbersCollection`
✅ Logic comparison di Sorter di-delegate ke `collection.compare()`
✅ Logic swapping di Sorter di-delegate ke `collection.swap()`
✅ Testing berhasil dengan berbagai input

### Apa Selanjutnya?

Menurut instruktur, masih ada **satu kekurangan (deficiency)** dari pendekatan ini. Di video berikutnya, kita akan:

1. Mengidentifikasi kekurangan dari NumbersCollection approach
2. Melakukan refactor terakhir untuk memperbaikinya
3. Kemungkinan besar menuju implementasi **Interface** yang sesungguhnya

---

**Status Akhir:** Kita sekarang memiliki pemisahan yang jelas antara logic generik (Sorter) dan logic spesifik (NumbersCollection). Tapi masih ada satu masalah yang akan dibahas di video berikutnya!
