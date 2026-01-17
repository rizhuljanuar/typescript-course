# Implementasi Abstract Class - Mengubah Sorter Menjadi Abstract Class

## 1. Inti Pembahasan (TL;DR)

Kita mengubah class `Sorter` menjadi abstract class dengan menambahkan keyword `abstract` dan membuat abstract method untuk `compare`, `swap`, dan `length`. Abstract method ini hanya berisi signature (tipe parameter dan return type) tanpa implementasi. Child class seperti `NumbersCollection` **wajib** mengimplementasi semua abstract method ini, jika tidak akan muncul error dari TypeScript.

## 2. Visualisasi Konsep (Syntax & Struktur)

### Tabel: Normal Method vs Abstract Method

| Aspek | Normal Method | Abstract Method |
|-------|--------------|-----------------|
| **Keyword** | Tidak ada keyword khusus | `abstract` sebelum nama method |
| **Implementasi** | Punya body/code di dalam kurung kurawal `{}` | Tidak punya body, hanya signature |
| **Tujuan** | Method siap pakai | Kontrak/janji untuk child class |
| **Contoh** | `sort(): void { /* kode */ }` | `abstract compare(leftIdx: number, rightIdx: number): boolean;` |

### Diagram: Struktur Abstract Class Sorter

```
┌──────────────────────────────────────────────────────────────────┐
│              ABSTRACT CLASS - SORTER                             │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  abstract class Sorter {                                         │
│                                                                  │
│    ┌────────────────────────────────────────────────────────┐   │
│    │  sort(): void {                                         │   │
│    │    // IMPLEMENTASI NYATA - ada body/code               │   │
│    │    const { length } = this;                             │   │
│    │    for (let i = 0; i < length; i++) {                  │   │
│    │      for (let j = 0; j < length - i - 1; j++) {        │   │
│    │        if (this.compare(j, j + 1)) {                   │   │
│    │          this.swap(j, j + 1);                          │   │
│    │        }                                                │   │
│    │      }                                                  │   │
│    │    }                                                    │   │
│    │  }                                                      │   │
│    └────────────────────────────────────────────────────────┘   │
│                                                                  │
│    ┌────────────────────────────────────────────────────────┐   │
│    │  ABSTRACT METHODS - Hanya signature, tanpa body         │   │
│    │                                                         │   │
│    │  abstract compare(                                      │   │
│    │    leftIndex: number,                                  │   │
│    │    rightIndex: number                                  │   │
│    │  ): boolean;                                            │   │
│    │                                                         │   │
│    │  abstract swap(                                         │   │
│    │    leftIndex: number,                                  │   │
│    │    rightIndex: number                                  │   │
│    │  ): void;                                               │   │
│    │                                                         │   │
│    │  abstract length: number;                               │   │
│    └────────────────────────────────────────────────────────┘   │
│                                                                  │
│  }                                                               │
└──────────────────────────────────────────────────────────────────┘

                            ↓

┌──────────────────────────────────────────────────────────────────┐
│         CHILD CLASS - NUMBERS COLLECTION                          │
│         (WAJIB implementasi semua abstract method)                │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  class NumbersCollection extends Sorter {                        │
│                                                                  │
│    ┌────────────────────────────────────────────────────────┐   │
│    │  IMPLEMENTASI WAJIB dari abstract method                │   │
│    │                                                         │   │
│    │  compare(leftIndex: number, rightIndex: number):       │   │
│    │    boolean {                                            │   │
│    │    // Implementasi khusus untuk number                  │   │
│    │    return this.data[leftIndex] > this.data[rightIndex];│   │
│    │  }                                                      │   │
│    │                                                         │   │
│    │  swap(leftIndex: number, rightIndex: number): void {   │   │
│    │    // Implementasi khusus untuk number                  │   │
│    │    const temp = this.data[leftIndex];                  │   │
│    │    this.data[leftIndex] = this.data[rightIndex];       │   │
│    │    this.data[rightIndex] = temp;                       │   │
│    │  }                                                      │   │
│    │                                                         │   │
│    │  get length(): number {                                 │   │
│    │    // Implementasi khusus untuk number                  │   │
│    │    return this.data.length;                            │   │
│    │  }                                                      │   │
│    └────────────────────────────────────────────────────────┘   │
│                                                                  │
│    // sort() otomatis tersedia dari parent class                │
│  }                                                               │
└──────────────────────────────────────────────────────────────────┘
```

### Alur: TypeScript Validasi

```
1. DEFINISI ABSTRACT METHOD
   abstract compare(leftIdx: number, rightIdx: number): boolean;
   abstract swap(leftIdx: number, rightIdx: number): void;
   abstract length: number;

2. TYPESCRIPT MENGANALISIS SORTER
   TypeScript melihat method sort() menggunakan:
   ┌─────────────────────────────────────┐
   │ this.length   ← Ada di abstract? ✅ │
   │ this.compare() ← Ada di abstract? ✅ │
   │ this.swap()    ← Ada di abstract? ✅ │
   └─────────────────────────────────────┘
   Hasil: Tidak ada error!

3. CHILD CLASS MENG-EXTEND
   TypeScript mengecek NumbersCollection:
   ┌──────────────────────────────────────────────┐
   │ Apakah implementasi compare ada? ✅          │
   │ Apakah implementasi swap ada? ✅             │
   │ Apakah implementasi length ada? ✅           │
   │ Apakah signature sesuai? ✅                  │
   └──────────────────────────────────────────────┘
   Hasil: Valid! Bisa menggunakan method sort()
```

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Tambahkan Keyword `abstract` pada Class

**Sebelum:**
```typescript
class Sorter {
  sort(): void {
    // ... implementation
  }
}
```

**Sesudah:**
```typescript
abstract class Sorter {
  sort(): void {
    // ... implementation
  }
}
```

**Apa yang berubah:**
- Menambahkan keyword `abstract` sebelum `class`
- Sekarang `Sorter` tidak bisa diinstansiasi langsung
- `new Sorter()` akan menyebabkan error

**Kenapa这么做:**
- Memberi tahu TypeScript bahwa class ini hanya untuk di-extend
- Tidak untuk membuat instance langsung

### Langkah 2: Buat Abstract Method untuk `compare`

**Kode yang ditambahkan:**
```typescript
abstract class Sorter {
  // Method lain...

  abstract compare(leftIndex: number, rightIndex: number): boolean;
}
```

**Penjelasan syntax:**
- `abstract` - Keyword yang menandakan ini adalah abstract method
- `compare` - Nama method yang akan diimplementasi oleh child class
- `leftIndex: number` - Parameter pertama dengan tipe number
- `rightIndex: number` - Parameter kedua dengan tipe number
- `: boolean` - Return type, method ini akan mengembalikan boolean
- `;` - Tidak ada body/kurung kurawal, hanya diakhiri dengan titik koma

**Artinya:**
> "Child class yang meng-extend Sorter harus punya method bernama `compare` dengan 2 parameter number dan mengembalikan boolean"

**Hasil:**
- Error pada `this.compare()` di method `sort` menghilang
- TypeScript sekarang tahu bahwa `compare` akan ada di child class

### Langkah 3: Buat Abstract Method untuk `swap`

**Kode yang ditambahkan:**
```typescript
abstract class Sorter {
  abstract compare(leftIndex: number, rightIndex: number): boolean;

  abstract swap(leftIndex: number, rightIndex: number): void;
}
```

**Penjelasan syntax:**
- `abstract swap` - Nama method
- `leftIndex: number, rightIndex: number` - Dua parameter dengan tipe number
- `: void` - Tidak mengembalikan apa-apa

**Artinya:**
> "Child class harus punya method `swap` dengan 2 parameter number dan tidak mengembalikan nilai"

**Hasil:**
- Error pada `this.swap()` di method `sort` menghilang

### Langkah 4: Buat Abstract Property untuk `length`

**Kode yang ditambahkan:**
```typescript
abstract class Sorter {
  abstract compare(leftIndex: number, rightIndex: number): boolean;
  abstract swap(leftIndex: number, rightIndex: number): void;

  abstract length: number;
}
```

**Penjelasan syntax:**
- `abstract length` - Nama property (bukan method, jadi tidak pakai kurung)
- `: number` - Tipe data dari property ini adalah number

**Catatan penting:**
- Di `NumbersCollection`, `length` adalah getter
- Tapi di abstract class, kita treat sebagai simple property
- Tidak masalah apakah child class mengimplementasikannya sebagai property atau getter

**Artinya:**
> "Child class harus punya property bernama `length` dengan tipe number"

**Hasil:**
- Error pada `this.length` di method `sort` menghilang
- Semua error di class `Sorter` sekarang hilang!

### Langkah 5: TypeScript Mengvalidasi Child Class

Setelah `Sorter` menjadi abstract class, TypeScript akan mengecek child class:

**Yang dicek TypeScript:**
1. Apakah `NumbersCollection` meng-extend `Sorter`? ✅
2. Apakah `NumbersCollection` punya method `compare`? ✅
3. Apakah signature `compare` sesuai? (2 number parameters, return boolean) ✅
4. Apakah `NumbersCollection` punya method `swap`? ✅
5. Apakah signature `swap` sesuai? (2 number parameters, return void) ✅
6. Apakah `NumbersCollection` punya property `length`? ✅
7. Apakah tipe `length` sesuai? (number) ✅

**Jika semua ✅:** Child class valid dan bisa menggunakan method `sort()`

**Jika ada ❌:** Akan muncul error

### Konsep: Janji (Promise) dari Abstract Class

**Analogi:**
Abstract class seperti kontrak kerja:
- **Parent class (Sorter):** Membuat kontrak yang berisi "Anda harus punya method compare, swap, dan length"
- **Child class (NumbersCollection):** Menandatangani kontrak dengan mengimplementasi semua method tersebut
- **TypeScript:** Inspektur yang memastikan kontrak dipatuhi

**Keuntungan:**
1. **Type Safety:** TypeScript memastikan semua method yang dibutuhkan ada
2. **Reusable Code:** Method `sort` hanya ditulis sekali di parent class
3. **Custom Implementation:** Setiap child class punya implementasi unik sesuai kebutuhan
4. **Clear Design:** Jelas bahwa `Sorter` untuk di-extend, bukan diinstansiasi

## 4. Bedah Kode & Error

### Kode Lengkap: Abstract Class Sorter

```typescript
// sorter.ts
export abstract class Sorter {
  // Implementasi nyata dari method sort
  sort(): void {
    const { length } = this;

    for (let i = 0; i < length; i++) {
      for (let j = 0; j < length - i - 1; j++) {
        // Menggunakan abstract method yang akan ada di child class
        if (this.compare(j, j + 1)) {
          this.swap(j, j + 1);
        }
      }
    }
  }

  // Abstract methods - hanya signature, tanpa implementasi
  // Child class WAJIB mengimplementasi ini
  abstract compare(leftIndex: number, rightIndex: number): boolean;
  abstract swap(leftIndex: number, rightIndex: number): void;
  abstract length: number;
}
```

### Kode Lengkap: NumbersCollection (Child Class)

```typescript
// NumbersCollection.ts
import { Sorter } from './Sorter';

export class NumbersCollection extends Sorter {
  constructor(public data: number[]) {
    super();
  }

  // Implementasi dari abstract compare
  compare(leftIndex: number, rightIndex: number): boolean {
    return this.data[leftIndex] > this.data[rightIndex];
  }

  // Implementasi dari abstract swap
  swap(leftIndex: number, rightIndex: number): void {
    const temp = this.data[leftIndex];
    this.data[leftIndex] = this.data[rightIndex];
    this.data[rightIndex] = temp;
  }

  // Implementasi dari abstract length (sebagai getter)
  get length(): number {
    return this.data.length;
  }
}
```

### Error: Jika Child Class Tidak Implementasi Abstract Method

**Kode yang menyebabkan error:**
```typescript
class NumbersCollection extends Sorter {
  constructor(public data: number[]) {
    super();
  }

  // Method compare diubah namanya
  compareValues(leftIndex: number, rightIndex: number): boolean {
    return this.data[leftIndex] > this.data[rightIndex];
  }

  // Method swap diubah namanya
  exchangeValues(leftIndex: number, rightIndex: number): void {
    // ...
  }

  // length tidak diimplementasi
}
```

**Error yang muncul:**
```
❌ Error: Class 'NumbersCollection' incorrectly implements base class 'Sorter'.
   - Property 'compare' is missing in type 'NumbersCollection' but required in type 'Sorter'.
   - Property 'swap' is missing in type 'NumbersCollection' but required in type 'Sorter'.
   - Property 'length' is missing in type 'NumbersCollection' but required in type 'Sorter'.
```

**Kenapa error:**
- `NumbersCollection` menandatangani kontrak dengan meng-extend `Sorter`
- Kontraknya: "Harus punya method bernama `compare`, `swap`, dan `length`"
- `NumbersCollection` melanggar kontrak dengan mengubah nama method
- TypeScript menolak dan memberikan error

**Cara memperbaiki:**
```typescript
class NumbersCollection extends Sorter {
  // Nama method harus sama persis dengan abstract method
  compare(leftIndex: number, rightIndex: number): boolean { ... } ✅
  swap(leftIndex: number, rightIndex: number): void { ... } ✅
  get length(): number { ... } ✅
}
```

### Error: Jika Signature Tidak Sesuai

**Kode yang menyebabkan error:**
```typescript
class NumbersCollection extends Sorter {
  // Parameter tidak sesuai - seharusnya 2 parameter
  compare(leftIndex: number): boolean {
    // Error: Signature tidak sama
  }

  // Return type tidak sesuai - seharusnya boolean
  swap(leftIndex: number, rightIndex: number): number {
    // Error: Harus return void, bukan number
  }
}
```

**Aturan Signature:**
- Nama method harus **sama persis**
- Jumlah parameter harus **sama**
- Tipe parameter harus **sama** (atau compatible)
- Return type harus **sama** (atau compatible)

### Perbandingan: Sebelum vs Sesudah Abstract Class

| Aspek | Sebelum Abstract Class | Sesudah Abstract Class |
|-------|----------------------|------------------------|
| **Error di Sorter** | ❌ Error: Property tidak exists | ✅ Tidak ada error |
| **Instansiasi Sorter** | ⚠️ Bisa `new Sorter()` | ❌ Tidak bisa `new Sorter()` |
| **Desain** | ⚠️ Tidak jelas tujuan class | ✅ Jelas: untuk di-extend |
| **Child class** | ⚠️ Bisa lupa implementasi method | ❌ Wajib implementasi atau error |
| **Type safety** | ⚠️ Runtime error mungkin terjadi | ✅ Compile-time safety |

### Contoh Penggunaan

```typescript
// index.ts
import { NumbersCollection } from './NumbersCollection';

// Membuat instance dari NumbersCollection
const collection = new NumbersCollection([50, -10, 5, 0, 100]);

// Menggunakan method sort dari Sorter
collection.sort();

// Melihat hasil
console.log(collection.data); // [-10, 0, 5, 50, 100]

// Tidak bisa membuat instance dari Sorter langsung
// const sorter = new Sorter(); ❌ Error: Cannot create an instance of an abstract class
```

### Poin Penting dari Transkrip

1. **"Abstract is used to mark certain methods as existing in the future"**
   - Abstract method adalah janji bahwa method ini akan ada
   - "Akan ada" artinya diimplementasi oleh child class

2. **"We did not actually define a method or an actual implementation of a method"**
   - Kita hanya menulis signature (nama + parameter + return type)
   - Tidak ada body code di abstract method

3. **"We promise that when we eventually inherit from Sorter, the child class will implement this method with this signature"**
   - Abstract method adalah kontrak/janji
   - Child class harus menepati janji ini

4. **"TypeScript has enough information to actually analyze the sort method and the Sorter class in isolation"**
   - Dengan abstract method, TypeScript bisa validasi code
   - TypeScript tahu bahwa method ini akan ada di child class

5. **"It is now up to the job of our NumbersCollection to make sure that we implement all of these different promises"**
   - Tanggung jawab implementasi ada di child class
   - TypeScript akan mengecek dan memastikan semua janji dipenuhi

6. **"We are going to use them any time that we want to provide some like reusable implementation of some function"**
   - Gunakan abstract class untuk reusable code
   - Code yang bisa dipakai di banyak child class

7. **"That function might depend upon some other functions that we cannot yet implement"**
   - Method sort membutuhkan compare, swap, length
   - Tapi implementasi ini berbeda untuk setiap child class
   - Abstract class memungkinkan kita membuat reusable sort tanpa implementasi spesifik

### Rangkuman Alur Implementasi

```
LANGKAH 1: Tambahkan keyword abstract pada class
abstract class Sorter { ... }

LANGKAH 2: Buat abstract method untuk semua method yang dibutuhkan sort
abstract compare(leftIdx: number, rightIdx: number): boolean;
abstract swap(leftIdx: number, rightIdx: number): void;
abstract length: number;

LANGKAH 3: TypeScript menganalisis Sorter
✅ sort() bisa menggunakan length, compare, swap
✅ Tidak ada error di Sorter

LANGKAH 4: Child class meng-extend dan mengimplementasi
class NumbersCollection extends Sorter {
  compare(...) { /* implementasi */ }
  swap(...) { /* implementasi */ }
  get length() { /* implementasi */ }
}

LANGKAH 5: TypeScript memvalidasi child class
✅ Semua abstract method sudah diimplementasi
✅ Signature sesuai
✅ Bisa menggunakan method sort()
```
