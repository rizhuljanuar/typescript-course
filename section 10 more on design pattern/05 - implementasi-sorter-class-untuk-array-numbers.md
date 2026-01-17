# Implementasi Sorter Class untuk Array Numbers

## 1. Inti Pembahasan (TL;DR)

Kita mulai mengimplementasikan Bubble Sort dengan membuat **Class Sorter** yang pertama kali hanya fokus pada **array of numbers**. Class ini memiliki property `collection` yang berisi array angka yang akan diurutkan, dan sebuah method `sort()` yang akan mengurutkan array tersebut. Kita juga belajar **shorthand syntax** TypeScript untuk membuat constructor dengan parameter modifier `public` yang secara otomatis membuat property dan assignment. Ini adalah langkah awal sebelum kita membuat kode ini reusable untuk berbagai tipe data.

## 2. Visualisasi Konsep (Struktur Sorter Class)

### 📦 Struktur Class Sorter (Versi Awal)

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                         CLASS SORTER (Array of Numbers)                        │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  PROPERTIES                                                              │   │
│  │  ┌──────────────────────────────────────────────────────────────────┐   │   │
│  │  │  collection: number[]                                              │   │   │
│  │  │  - Menyimpan array angka yang akan diurutkan                      │   │   │
│  │  │  - Contoh: [10, 3, -5, 0]                                         │   │   │
│  │  └──────────────────────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  CONSTRUCTOR                                                             │   │
│  │  ┌──────────────────────────────────────────────────────────────────┐   │   │
│  │  │  constructor(collection: number[])                                │   │   │
│  │  │  - Menerima array of numbers saat instance dibuat                 │   │   │
│  │  │  - Menyimpannya ke property this.collection                       │   │   │
│  │  └──────────────────────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  METHODS                                                                  │   │
│  │  ┌──────────────────────────────────────────────────────────────────┐   │   │
│  │  │  sort(): void                                                      │   │   │
│  │  │  - Mengurutkan array this.collection menggunakan Bubble Sort      │   │   │
│  │  │  - Mengubah urutan elemen secara in-place (tanpa return array)     │   │   │
│  │  │  - Tidak mengembalikan nilai (void)                                │   │   │
│  │  └──────────────────────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 🔄 Perbandingan Syntax Constructor (Long vs Shorthand)

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                    CARA PANJANG (Traditional Syntax)                           │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  class Sorter {                                                                  │
│    collection: number[];  ← Definisi property di class body                     │
│                                                                                  │
│    constructor(collection: number[]) {                                           │
│      this.collection = collection; ← Assignment manual                          │
│    }                                                                              │
│  }                                                                                │
│                                                                                  │
│  ❌ Lebih verbose (lebih banyak kode)                                           │
│  ❌ Harus mendefinisikan property dan melakukan assignment secara terpisah      │
└─────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────┐
│                    CARA SINGKAT (Shorthand Syntax)                             │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  class Sorter {                                                                  │
│    constructor(public collection: number[]) {}  ← Modifier 'public'              │
│  }                                                                               │
│                                                                                  │
│  ✅ Lebih concise (lebih sedikit kode)                                          │
│  ✅ TypeScript otomatis membuat property dan assignment                         │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 🎯 Alur Penggunaan Sorter Class

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                        CONTOH PENGGUNAAN SORTER CLASS                           │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  1. Buat array numbers yang belum terurut:                                      │
│     ┌─────────────────────────────────────────────────────────────────┐        │
│     │  const numbers = [10, 3, -5, 0];                                 │        │
│     └─────────────────────────────────────────────────────────────────┘        │
│                                                                                  │
│  2. Buat instance Sorter dengan array tersebut:                                 │
│     ┌─────────────────────────────────────────────────────────────────┐        │
│     │  const sorter = new Sorter(numbers);                             │        │
│     │                                                                  │        │
│     │  Di dalam sorter:                                                │        │
│     │  ┌─────────────────────────────────────────────────────────┐    │        │
│     │  │  this.collection = [10, 3, -5, 0];                       │    │        │
│     │  └─────────────────────────────────────────────────────────┘    │        │
│     └─────────────────────────────────────────────────────────────────┘        │
│                                                                                  │
│  3. Panggil method sort():                                                      │
│     ┌─────────────────────────────────────────────────────────────────┐        │
│     │  sorter.sort();                                                 │        │
│     │                                                                  │        │
│     │  Method ini akan mengurutkan this.collection secara in-place:    │        │
│     │  ┌─────────────────────────────────────────────────────────┐    │        │
│     │  │  this.collection = [-5, 0, 3, 10];  (SUDAH TERURUT!)     │    │        │
│     │  └─────────────────────────────────────────────────────────┘    │        │
│     └─────────────────────────────────────────────────────────────────┘        │
│                                                                                  │
│  4. Akses hasil sortir:                                                         │
│     ┌─────────────────────────────────────────────────────────────────┐        │
│     │  console.log(sorter.collection);                                │        │
│     │  Output: [-5, 0, 3, 10]                                         │        │
│     └─────────────────────────────────────────────────────────────────┘        │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### 🎌 **Tujuan Video Ini**

Instruktur menjelaskan fokus saat ini:
> "We're not going to worry about any code re-use or anything like that just yet. Let's just get an implementation put together."

**Artinya:**
- Kita fokus membuat implementasi yang **bekerja** dulu
- Untuk **array of numbers** saja dulu
- Baru nanti kita pikirkan bagaimana membuatnya reusable untuk strings dan linked lists

### 📌 **Langkah 1: Membersihkan File index.ts**

Pertama, instruktur membersihkan file yang sudah ada:

```typescript
// Sebelumnya ada console.log statements
// Semua dihapus untuk membuat class baru
```

### 📌 **Langkah 2: Membuat Class Sorter - Property Definition**

**Cara Panjang (Traditional):**

```typescript
class Sorter {
  // Definisi property di class body
  collection: number[];
}
```

**Penjelasan:**
- `collection` = nama property
- `number[]` = tipe datanya (array of numbers)
- Ini akan menyimpan data yang ingin kita urutkan

**Kenapa `number[]`?**
- Untuk saat ini, kita hanya fokus pada array of numbers
- Nanti akan kita ubah agar bisa menerima tipe data lain

### 📌 **Langkah 3: Membuat Constructor**

**Cara Panjang (Traditional):**

```typescript
class Sorter {
  collection: number[];

  // Constructor menerima parameter dengan tipe yang sama
  constructor(collection: number[]) {
    // Assignment manual ke property
    this.collection = collection;
  }
}
```

**Penjelasan:**
- Constructor adalah method khusus yang dijalankan saat instance dibuat
- Parameter `collection` harus sama tipenya dengan property `collection: number[]`
- `this.collection = collection` menyimpan nilai parameter ke property class

### 📌 **Langkah 4: Menggunakan Shorthand Syntax (Parameter Properties)**

**Cara Singkat (Shorthand):**

```typescript
class Sorter {
  constructor(public collection: number[]) {}
}
```

**Ini 100% setara dengan cara panjang!**

**Apa yang terjadi di balik layar?**
- Modifier `public` di depan parameter `collection` memberitahu TypeScript:
  1. Buat property bernama `collection`
  2. Beri tipe `number[]`
  3. Assign nilai parameter ke property tersebut secara otomatis

**Perbandingan Side-by-Side:**

| Cara Panjang | Cara Singkat |
|--------------|--------------|
| ```typescript<br>class Sorter {<br>  collection: number[];<br><br>  constructor(collection: number[]) {<br>    this.collection = collection;<br>  }<br>}``` | ```typescript<br>class Sorter {<br>  constructor(public collection: number[]) {}<br>} ``` |

**Mana yang harus digunakan?**
- ✅ **Cara singkat** lebih disukai di TypeScript
- ✅ Lebih sedikit kode = lebih mudah dibaca
- ✅ Mengurangi boilerplate code
- ⚠️ Tapi cara panjang penting untuk dipahami agar tahu apa yang terjadi

### 📌 **Langkah 5: Membuat Method Sort()**

Sekarang kita tambahkan method untuk melakukan sorting:

```typescript
class Sorter {
  constructor(public collection: number[]) {}

  sort(): void {
    // TODO: Implementasikan Bubble Sort di sini
  }
}
```

**Penjelasan:**
- `sort()` = nama method
- `: void` = method ini tidak mengembalikan nilai apa pun
- Method ini akan mengubah `this.collection` secara **in-place**
  - **In-place** = mengubah array asli, bukan membuat array baru

**Kenapa `void`, bukan `number[]`?**

Ada dua pendekatan:

1. **Return new array (Functional style)**
   ```typescript
   sort(): number[] {
     // Return array baru yang sudah terurut
     return newArray;
   }
   ```

2. **Modify in-place (Imperative style) - YANG KITA PAKAI**
   ```typescript
   sort(): void {
     // Ubah this.collection langsung
     // Tidak perlu return apa-apa
   }
   ```

Kita memilih pendekatan **in-place** karena:
- Lebih efisien (tidak perlu membuat array baru)
- Lebih sederhana untuk Bubble Sort
- Kita bisa langsung mengakses `this.collection` setelah memanggil `sort()`

### 📌 **Langkah 6: Contoh Penggunaan**

```typescript
// 1. Buat array yang belum terurut
const numbers = [10, 3, -5, 0];

// 2. Buat instance Sorter
const sorter = new Sorter(numbers);

// 3. Panggil method sort()
sorter.sort();

// 4. Akses hasil sortir
console.log(sorter.collection);
// Output: [-5, 0, 3, 10]
```

**Penjelasan langkah demi langkah:**

**Langkah 1: Membuat Data**
```typescript
const numbers = [10, 3, -5, 0];
```
- Ini adalah array of numbers yang belum terurut

**Langkah 2: Membuat Instance Sorter**
```typescript
const sorter = new Sorter(numbers);
```
- `new Sorter(numbers)` memanggil constructor
- Constructor menyimpan `numbers` ke `this.collection`
- Sekarang `sorter.collection` = `[10, 3, -5, 0]`

**Langkah 3: Memanggil Method sort()**
```typescript
sorter.sort();
```
- Method ini akan mengimplementasikan Bubble Sort
- Mengubah `this.collection` secara in-place
- Setelah selesai, `sorter.collection` = `[-5, 0, 3, 10]`

**Langkah 4: Melihat Hasil**
```typescript
console.log(sorter.collection);
// Output: [-5, 0, 3, 10]
```
- Kita mengakses property `collection` langsung
- Array sekarang sudah terurut!

### 📌 **Modifier Public di Constructor**

Instruktur menekankan pentingnya modifier `public`:

**Tanpa `public`:**
```typescript
class Sorter {
  constructor(collection: number[]) {}
  // collection hanya ada sebagai parameter, tidak menjadi property
}

const sorter = new Sorter([10, 3, -5, 0]);
console.log(sorter.collection); // ERROR! Property tidak ada
```

**Dengan `public`:**
```typescript
class Sorter {
  constructor(public collection: number[]) {}
  // collection otomatis menjadi property class
}

const sorter = new Sorter([10, 3, -5, 0]);
console.log(sorter.collection); // Works! Output: [10, 3, -5, 0]
```

**Modifier lain yang tersedia:**
- `public` → Property bisa diakses dari mana saja (default)
- `private` → Hanya bisa diakses dari dalam class
- `protected` → Bisa diakses dari class dan child classes
- `readonly` → Property tidak bisa diubah setelah di-set

## 4. Bedah Kode & Error

### 📝 **Kode Lengkap Sorter Class (Saat Ini)**

```typescript
// File: src/index.ts

class Sorter {
  constructor(public collection: number[]) {}

  sort(): void {
    // Implementasi Bubble Sort akan ditambahkan di video berikutnya
    // Untuk saat ini, method ini kosong
  }
}

// Contoh penggunaan:
const sorter = new Sorter([10, 3, -5, 0]);
sorter.sort();
console.log(sorter.collection);
// Output (sebelum implementasi): [10, 3, -5, 0]
// Output (setelah implementasi): [-5, 0, 3, 10]
```

### 📝 **Perbandingan Dua Syntax Constructor**

**Versi Panjang (Lebih Jelas untuk Pemula):**

```typescript
class Sorter {
  // 1. Deklarasi property
  collection: number[];

  // 2. Constructor dengan parameter
  constructor(collection: number[]) {
    // 3. Assignment manual
    this.collection = collection;
  }

  sort(): void {
    // Implementation
  }
}
```

**Flow eksekusi:**
1. TypeScript membaca deklarasi `collection: number[]`
2. Constructor dipanggil dengan parameter
3. `this.collection` di-assign dengan nilai parameter

**Versi Singkat (Lebih Idiomatis di TypeScript):**

```typescript
class Sorter {
  // Satu baris untuk semuanya!
  constructor(public collection: number[]) {}

  sort(): void {
    // Implementation
  }
}
```

**Flow eksekusi:**
1. TypeScript melihat `public collection: number[]`
2. Otomatis membuat property `collection: number[]`
3. Otomatis meng-assign nilai parameter ke property

### 📝 **Testing Class Sorter**

```typescript
// Test 1: Array biasa
const numbers = [10, 3, -5, 0];
const sorter1 = new Sorter(numbers);
console.log("Sebelum sort:", sorter1.collection);
sorter1.sort();
console.log("Setelah sort:", sorter1.collection);
// Expected: [-5, 0, 3, 10]

// Test 2: Array kosong
const empty = [];
const sorter2 = new Sorter(empty);
sorter2.sort();
console.log("Array kosong:", sorter2.collection);
// Expected: []

// Test 3: Array dengan satu elemen
const single = [42];
const sorter3 = new Sorter(single);
sorter3.sort();
console.log("Satu elemen:", sorter3.collection);
// Expected: [42]

// Test 4: Array yang sudah terurut
const sorted = [1, 2, 3, 4, 5];
const sorter4 = new Sorter(sorted);
sorter4.sort();
console.log("Sudah terurut:", sorter4.collection);
// Expected: [1, 2, 3, 4, 5]

// Test 5: Array terbalik
const reverse = [5, 4, 3, 2, 1];
const sorter5 = new Sorter(reverse);
sorter5.sort();
console.log("Terbalik:", sorter5.collection);
// Expected: [1, 2, 3, 4, 5]
```

### 📝 **Menjalankan dengan npm start**

Setelah menulis kode di `src/index.ts`:

```bash
# Terminal akan otomatis:
# 1. Compile TypeScript ke build/index.js (karena watch mode)
# 2. Nodemon akan restart Node.js (karena file berubah)
```

**Output yang diharapkan:**
```
[1] [nodemon] restarting due to changes...
[1] Sebelum sort: [ 10, 3, -5, 0 ]
[1] Setelah sort: [ -5, 0, 3, 10 ]
[1] Array kosong: []
[1] Satu elemen: [ 42 ]
[1] Sudah terurut: [ 1, 2, 3, 4, 5 ]
[1] Terbalik: [ 1, 2, 3, 4, 5 ]
```

### 🔴 **Error & Masalah yang Mungkin Terjadi**

| Error | Penyebab | Solusi |
|-------|----------|--------|
| `Property 'collection' does not exist` | Lupa modifier `public` di constructor | Tambahkan `public`: `constructor(public collection: number[])` |
| `Argument of type 'number' is not assignable to parameter of type 'number[]'` | Memberikan single number, bukan array | Pastikan parameter adalah array: `new Sorter([10])` bukan `new Sorter(10)` |
| `Cannot read property 'sort' of undefined` | Method `sort()` belum diimplementasikan | Implementasikan method `sort()` di dalam class |
| `Type 'number[]' is not assignable to type 'never[]'` | Type inference salah | Explicitly define type: `collection: number[]` |

### 🔴 **Kesalahan Umum dalam Definisi Class**

**❌ Kesalahan 1: Lupa `public` modifier**
```typescript
// SALAH
class Sorter {
  constructor(collection: number[]) {}
}

const sorter = new Sorter([10, 3, -5, 0]);
console.log(sorter.collection); // ERROR! Property 'collection' does not exist
```

**✅ BENAR**
```typescript
class Sorter {
  constructor(public collection: number[]) {}
}

const sorter = new Sorter([10, 3, -5, 0]);
console.log(sorter.collection); // Works! [10, 3, -5, 0]
```

**❌ Kesalahan 2: Salah tipe data**
```typescript
// SALAH
class Sorter {
  constructor(public collection: number) {} // Bukan array
}

const sorter = new Sorter([10, 3, -5, 0]); // Type error!
```

**✅ BENAR**
```typescript
class Sorter {
  constructor(public collection: number[]) {} // Array of numbers
}
```

**❌ Kesalahan 3: Mengembalikan nilai padahal `void`**
```typescript
// SALAH
class Sorter {
  constructor(public collection: number[]) {}

  sort(): void {
    return this.collection; // ERROR! Type 'number[]' is not assignable to type 'void'
  }
}
```

**✅ BENAR**
```typescript
class Sorter {
  constructor(public collection: number[]) {}

  sort(): void {
    // Ubah this.collection secara in-place
    // Tidak perlu return
  }
}
```

### 💡 **Tips Memahami Parameter Properties**

1. **Pahami `this` keyword**
   - `this` merujuk ke instance class
   - `this.collection` = property `collection` dari instance ini

2. **Ingat shorthand syntax**
   - `constructor(public collection: number[]) {}`
   - Sama dengan: deklarasi property + assignment dalam constructor

3. **Kapan gunakan cara panjang vs singkat?**
   - **Cara singkat**: Untuk simple property assignment
   - **Cara panjang**: Jika perlu logic tambahan di constructor
   ```typescript
   // Cara panjang berguna jika perlu validasi:
   constructor(collection: number[]) {
     if (collection.length === 0) {
       throw new Error("Collection cannot be empty");
     }
     this.collection = collection;
   }
   ```

4. **Modifier access control**
   - `public` = bisa diakses dari mana saja (default)
   - `private` = hanya di dalam class
   - Jika tidak perlu diakses dari luar, gunakan `private`:
   ```typescript
   constructor(private collection: number[]) {}
   // collection sekarang private, tidak bisa: sorter.collection
   ```

---

**📌 Status:** Kita telah membuat struktur Sorter Class! Sekarang class ini sudah siap untuk diisi dengan implementasi Bubble Sort di video berikutnya.

**🎯 Konsep Kunci yang Dipelajari:**
- **Class Structure** → Property, Constructor, Method
- **Parameter Properties** → Shorthand syntax dengan `public` modifier
- **Constructor** → Method khusus untuk inisialisasi instance
- **In-place Modification** → Mengubah data langsung tanpa return new array
- **TypeScript Shorthand** → Cara lebih ringkas untuk menulis class

**🚀 Siap untuk implementasi Bubble Sort di video berikutnya!** Kita akan mengisi method `sort()` dengan logika Bubble Sort yang sudah kita pelajari.
