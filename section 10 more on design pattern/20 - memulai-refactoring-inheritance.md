# Memulai Refactoring: Inheritance dan Masalah TypeScript

## 1. Inti Pembahasan (TL;DR)

Kita mulai refactoring dengan membuat NumbersCollection **meng-extend** Sorter menggunakan keyword `extends`. Kita juga memanggil `super()` di constructor child untuk menjalankan constructor parent. Setelah menghapus property `collection` dari Sorter dan mengganti `this.collection` dengan `this`, muncul **error TypeScript** karena compiler tidak tahu bahwa method `compare()` dan `swap()` akan ada di child class.

## 2. Visualisasi Konsep (Extends dan Super)

### Implementasi extends pada NumbersCollection

```
┌─────────────────────────────────────────────────────────────────────────────┐
│            LANGKAH 1: NUMBERS COLLECTION EXTENDS SORTER                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  NumbersCollection.ts                                                       │
│  ────────────────────────────────────────────────────                       │
│                                                                              │
│  // Import Sorter class                                                     │
│  import { Sorter } from './Sorter';                                          │
│                                                                              │
│  // Tambahkan extends Sorter                                                │
│  export class NumbersCollection extends Sorter {  ← "extends" keyword       │
│    constructor(public data: number[]) {                                     │
│      super();  ← "super()" memanggil constructor parent                   │
│    }                                                                        │
│                                                                              │
│    get length(): number {                                                   │
│      return this.data.length;                                               │
│    }                                                                        │
│                                                                              │
│    compare(leftIndex: number, rightIndex: number): boolean {               │
│      return this.data[leftIndex] > this.data[rightIndex];                  │
│    }                                                                        │
│                                                                              │
│    swap(leftIndex: number, rightIndex: number): void {                     │
│      // swap logic                                                          │
│    }                                                                        │
│  }                                                                          │
│                                                                              │
│  APA YANG TERJADI?                                                          │
│  ────────────────────────────────────────────────────────────────          │
│  1. NumbersCollection sekarang adalah child class dari Sorter               │
│  2. NumbersCollection mewarisi method sort() dari Sorter                    │
│  3. NumbersCollection tetap punya length/compare/swap sendiri               │
│  4. super() memastikan constructor parent dijalankan                       │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Super() Function Explained

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SUPER() FUNCTION: MEMANGGIL CONSTRUCTOR PARENT          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  CONCEPT:                                                                   │
│  ────────                                                                   │
│  Ketika child class punya constructor, ia WAJIB memanggil super()           │
│  super() = reference ke constructor class parent                           │
│                                                                              │
│  CODE STRUCTURE:                                                            │
│  ────────────────                                                           │
│  export class NumbersCollection extends Sorter {                           │
│    constructor(public data: number[]) {                                     │
│      super();  ← WAJIB! Memanggil constructor Sorter                       │
│      // Di sini baru bisa inisialisasi property NumbersCollection          │
│    }                                                                        │
│  }                                                                          │
│                                                                              │
│  FLOW EKSEKUSI:                                                             │
│  ────────────────                                                           │
│  const collection = new NumbersCollection([10, 3, -5]);                      │
│                                                                              │
│  1. new NumbersCollection() dipanggil                                      │
│  2. Constructor NumbersCollection dijalankan                               │
│  3. Baris pertama: super() dipanggil                                       │
│  4. Kontrol pindah ke constructor Sorter                                   │
│  5. Constructor Sorter dijalankan (jika ada)                                │
│  6. Kembali ke constructor NumbersCollection                               │
│  7. Baris berikutnya di constructor NumbersCollection dijalankan          │
│  8. Property data di-inisialisasi                                           │
│  9. Instance NumbersCollection selesai dibuat                              │
│                                                                              │
│  KENAPA WAJIB?                                                              │
│  ──────────────                                                             │
│  TypeScript aturan: "Jika child class punya constructor dan                │
│  extends parent class, constructor child harus memanggil super()"          │
│                                                                              │
│  Alasannya:                                                                  │
│  1. Parent class mungkin punya initialization logic penting                │
│  2. super() memastikan logic tersebut dijalankan                           │
│  3. Mencegah bug karena parent tidak diinisialisasi dengan benar            │
│                                                                              │
│  CONTOH KASUS:                                                              │
│  ────────────────────────────────────────────────────────────────          │
│  // Parent                                                                  │
│  class Vehicle {                                                            │
│    constructor() {                                                          │
│      console.log('Vehicle diinisialisasi');                                 │
│    }                                                                        │
│  }                                                                          │
│                                                                              │
│  // Child                                                                   │
│  class Car extends Vehicle {                                                │
│    constructor() {                                                          │
│      super();  ← Tanpa ini, 'Vehicle diinisialisasi' tidak akan muncul     │
│      console.log('Car diinisialisasi');                                     │
│    }                                                                        │
│  }                                                                          │
│                                                                              │
│  const car = new Car();                                                     │
│  // Output:                                                                 │
│  // Vehicle diinisialisasi                                                  │
│  // Car diinisialisasi                                                      │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Konseptual "Copy-Paste" Method

```
┌─────────────────────────────────────────────────────────────────────────────┐
│          KONSEP: METHOD SORT() "DICOPY-PASTE" KE CHILD CLASS              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  INILAH YANG DIMAKSUDKAN DENGAN INHERITANCE (secara konseptual):          │
│  ────────────────────────────────────────────────────────────────          │
│                                                                              │
│  AWAL (Sorter sebagai separate class):                                      │
│  ────────────────────────────────────────────────                           │
│  class Sorter {                                                              │
│    constructor(public collection: Sortable) {}                              │
│                                                                              │
│    sort(): void {                                                           │
│      const { length } = this.collection;  ← Akses via collection            │
│      for (let i = 0; i < length; i++) {                                     │
│        for (let j = 0; j < length - i - 1; j++) {                           │
│          if (this.collection.compare(j, j + 1)) {  ← Via collection        │
│            this.collection.swap(j, j + 1);        ← Via collection          │
│          }                                                                  │
│        }                                                                    │
│      }                                                                      │
│    }                                                                        │
│  }                                                                          │
│                                                                              │
│  NumbersCollection implements Sortable { ... }                               │
│                                                                              │
│  ─────────────────────────────────────────────────────────────────────────   │
│                                                                              │
│  SETELAH EXTENDS (secara konseptual, seolah-olah method dicopy):          │
│  ────────────────────────────────────────────────────────────────          │
│  class Sorter {                                                              │
│    sort(): void {                                                           │
│      const { length } = this;            ← Langsung ke 'this'               │
│      for (let i = 0; i < length; i++) {                                     │
│        for (let j = 0; j < length - i - 1; j++) {                           │
│          if (this.compare(j, j + 1)) {  ← Method di NumbersCollection!     │
│            this.swap(j, j + 1);        ← Method di NumbersCollection!     │
│          }                                                                  │
│        }                                                                    │
│      }                                                                      │
│    }                                                                        │
│  }                                                                          │
│                                                                              │
│  class NumbersCollection extends Sorter {                                   │
│    data: number[];                                                          │
│                                                                              │
│    get length(): number { return this.data.length; }                        │
│    compare(leftIndex, rightIndex): boolean { ... }                          │
│    swap(leftIndex, rightIndex): void { ... }                                │
│                                                                              │
│    // sort() muncul di sini seolah-olah dicopy dari Sorter!               │
│  }                                                                          │
│                                                                              │
│  PENTING: Ini bukan LITERAL copy-paste!                                    │
│  ────────────────────────────────────────────────────────────────          │
│  • Inheritance membuat method sort() available di NumbersCollection        │
│  • Ketika sort() dipanggil, 'this' mengacu ke NumbersCollection            │
│  • Method compare/swap/length yang dipanggil adalah milik NumbersCollection│
│  • Tidak ada duplikasi code sesungguhnya                                     │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Refactoring: Hapus Collection Property

```
┌─────────────────────────────────────────────────────────────────────────────┐
│            REFACTORING: MENGHAPUS COLLECTION PROPERTY DARI SORTER          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  STEP 1: Hapus Constructor                                                  │
│  ────────────────────────────────                                          │
│  // BEFORE                                                                  │
│  export class Sorter {                                                      │
│    constructor(public collection: Sortable) {}  ← Hapus ini!                │
│    sort(): void { ... }                                                     │
│  }                                                                          │
│                                                                              │
│  // AFTER                                                                   │
│  export class Sorter {                                                      │
│    // Tidak ada constructor!                                                │
│    sort(): void { ... }                                                     │
│  }                                                                          │
│                                                                              │
│  ─────────────────────────────────────────────────────────────────────────   │
│                                                                              │
│  STEP 2: Ubah this.collection → this                                        │
│  ────────────────────────────────────────                                   │
│  // BEFORE                                                                  │
│  sort(): void {                                                             │
│    const { length } = this.collection;                                      │
│    for (let i = 0; i < length; i++) {                                       │
│      for (let j = 0; j < length - i - 1; j++) {                             │
│        if (this.collection.compare(j, j + 1)) {                             │
│          this.collection.swap(j, j + 1);                                    │
│        }                                                                    │
│      }                                                                      │
│    }                                                                        │
│  }                                                                          │
│                                                                              │
│  // AFTER                                                                   │
│  sort(): void {                                                             │
│    const { length } = this;              ← Direct ke 'this'                  │
│    for (let i = 0; i < length; i++) {                                       │
│      for (let j = 0; j < length - i - 1; j++) {                             │
│        if (this.compare(j, j + 1)) {  ← Method di child class              │
│          this.swap(j, j + 1);        ← Method di child class               │
│        }                                                                    │
│      }                                                                      │
│    }                                                                        │
│  }                                                                          │
│                                                                              │
│  PERUBAHAN:                                                                 │
│  ────────────────────────────────────────────────────────────────          │
│  • Tidak ada lagi perantara 'collection'                                    │
│  • Method sort() langsung memanggil method di child class                   │
│  • 'this' akan mengacu ke NumbersCollection/CharactersCollection/LinkedList│
└─────────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Step 1: Import Sorter dan Tambah extends

**Kode di NumbersCollection.ts:**
```typescript
// Import Sorter
import { Sorter } from './Sorter';

// Tambah extends Sorter
export class NumbersCollection extends Sorter {
  constructor(public data: number[]) {
    super();
  }

  // ... rest of the class
}
```

**Penjelasan:**
- `extends Sorter` memberitahu TypeScript bahwa NumbersCollection mewarisi dari Sorter
- NumbersCollection sekarang adalah child class, Sorter adalah parent class
- NumbersCollection akan memiliki semua method yang ada di Sorter

### Step 2: Memanggil super() di Constructor

**Error yang muncul jika lupa super():**
```
Constructors for derived classes must contain a 'super' call.
```

**Kode yang benar:**
```typescript
export class NumbersCollection extends Sorter {
  constructor(public data: number[]) {
    super();  // ← WAJIB! Memanggil constructor parent
  }
}
```

**Penjelasan:**
- `super()` memanggil constructor dari Sorter (parent class)
- Wajib dilakukan di constructor child class yang extends parent
- Meskipun Sorter belum punya constructor, ini tetap wajib
- TypeScript memastikan parent diinisialisasi dengan benar

**Jika Sorter punya constructor:**
```typescript
// Sorter.ts
export class Sorter {
  constructor(someImportantSetup: string) {
    console.log('Sorter initialization:', someImportantSetup);
  }
}

// NumbersCollection.ts
export class NumbersCollection extends Sorter {
  constructor(public data: number[]) {
    super('important setup');  // ← Pass argumen ke parent constructor
  }
}
```

### Step 3: Hapus Constructor dan Collection dari Sorter

**Kode sebelum diubah:**
```typescript
// Sorter.ts
export class Sorter {
  constructor(public collection: Sortable) {}

  sort(): void {
    const { length } = this.collection;
    for (let i = 0; i < length; i++) {
      for (let j = 0; j < length - i - 1; j++) {
        if (this.collection.compare(j, j + 1)) {
          this.collection.swap(j, j + 1);
        }
      }
    }
  }
}
```

**Kode setelah diubah:**
```typescript
// Sorter.ts
export class Sorter {
  // Constructor dihapus!

  sort(): void {
    const { length } = this;  // ← Langsung ke 'this'
    for (let i = 0; i < length; i++) {
      for (let j = 0; j < length - i - 1; j++) {
        if (this.compare(j, j + 1)) {  // ← Method di child
          this.swap(j, j + 1);        // ← Method di child
        }
      }
    }
  }
}
```

**Penjelasan perubahan:**
1. Constructor dihapus karena tidak perlu lagi ada collection property
2. `this.collection` diganti menjadi `this`
3. Method sort() sekarang mengasumsikan compare/swap/length ada di child class

### Step 4: Error TypeScript yang Muncul

**Error yang muncul:**
```
Property 'compare' does not exist on type 'Sorter'.
Property 'swap' does not exist on type 'Sorter'.
Property 'length' does not exist on type 'Sorter'.
```

**Kenapa error muncul?**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│              MASALAH: TYPESCRIPT ANALYZE SORTER SECARA ISOLASI            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  TypeScript memeriksa Sorter class secara ISOLASI                           │
│  ────────────────────────────────────────────────────────────────          │
│                                                                              │
│  export class Sorter {                                                      │
│    sort(): void {                                                           │
│      const { length } = this;           ← Error! Property 'length' tidak ada │
│      if (this.compare(j, j + 1)) {     ← Error! Method 'compare' tidak ada  │
│        this.swap(j, j + 1);           ← Error! Method 'swap' tidak ada      │
│      }                                                                    │
│    }                                                                        │
│  }                                                                          │
│                                                                              │
│  PERTANYAAN TYPESCRIPT:                                                     │
│  "Wait, Sorter tidak punya property length, method compare, dan swap!       │
│   Dari mana ini?"                                                           │
│                                                                              │
│  JAWABAN KITA:                                                              │
│  "Itu akan ada di child class! NumbersCollection punya length,             │
│   compare, dan swap!"                                                       │
│                                                                              │
│  MASALAH:                                                                   │
│  TypeScript TIDAK TAHU bahwa Sorter hanya akan dipakai sebagai base class!  │
│  TypeScript berpikir: "Bisa saja user buat instance Sorter langsung!"      │
│                                                                              │
│  // Bisa saja (secara TypeScript):                                          │
│  const sorter = new Sorter();  ← TypeScript pikir ini mungkin terjadi       │
│  sorter.sort();  ← ERROR! compare/swap/length tidak ada                     │
│                                                                              │
│  KENAPA KITA TAHU INI TIDAK AKAN TERJADI?                                   │
│  ────────────────────────────────────────────────────────────────          │
│  • Kita akan selalu pakai Sorter sebagai parent class                       │
│  • Child class akan selalu implementasi length/compare/swap                 │
│  • Kita tidak akan pernah instantiate Sorter langsung                       │
│                                                                              │
│  TAPI TYPESCRIPT TIDAK TAHU!                                                │
│  ────────────────────────────────────────────────────────────────          │
│  TypeScript analyze code secara statis, tidak tahu intensi kita             │
│  TypeScript perlu diberitahu: "Hey, ini adalah base class!"                 │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 4. Bedah Kode & Error

### Kode Lengkap: NumbersCollection dengan extends

```typescript
// NumbersCollection.ts

import { Sorter } from './Sorter';

export class NumbersCollection extends Sorter {
  constructor(public data: number[]) {
    super();  // ← WAJIB! Memanggil constructor parent
  }

  get length(): number {
    return this.data.length;
  }

  compare(leftIndex: number, rightIndex: number): boolean {
    return this.data[leftIndex] > this.data[rightIndex];
  }

  swap(leftIndex: number, rightIndex: number): void {
    const leftHand = this.data[leftIndex];
    this.data[leftIndex] = this.data[rightIndex];
    this.data[rightIndex] = leftHand;
  }
}
```

### Kode Lengkap: Sorter Setelah Refactoring (dengan Error)

```typescript
// Sorter.ts

export class Sorter {
  // Constructor dihapus

  sort(): void {
    // TypeScript ERROR: Property 'length' does not exist on type 'Sorter'
    const { length } = this;

    for (let i = 0; i < length; i++) {
      for (let j = 0; j < length - i - 1; j++) {
        // TypeScript ERROR: Property 'compare' does not exist on type 'Sorter'
        if (this.compare(j, j + 1)) {
          // TypeScript ERROR: Property 'swap' does not exist on type 'Sorter'
          this.swap(j, j + 1);
        }
      }
    }
  }
}
```

### Error yang Mungkin Terjadi

**Error 1: Lupa super()**

```typescript
// ❌ SALAH: Lupa super()
export class NumbersCollection extends Sorter {
  constructor(public data: number[]) {
    // Lupa super()!
  }
}

// Error:
// Constructors for derived classes must contain a 'super' call.
```

**Solusi:**
```typescript
// ✅ BENAR: Panggil super()
export class NumbersCollection extends Sorter {
  constructor(public data: number[]) {
    super();  // ← Tambahkan ini
  }
}
```

**Error 2: Salah urutan super()**

```typescript
// ❌ SALAH: super() harus dipanggil pertama
export class NumbersCollection extends Sorter {
  constructor(public data: number[]) {
    this.data = data;  ← Error! 'super()' must be called before accessing
    super();
  }
}

// Error:
// 'super()' must be called before accessing 'this' in the constructor of a derived class.
```

**Solusi:**
```typescript
// ✅ BENAR: super() dipanggil pertama
export class NumbersCollection extends Sorter {
  constructor(public data: number[]) {
    super();       // ← super() dulu
    // this.data sudah di-inisialisasi oleh public keyword di parameter
  }
}
```

**Error 3: TypeScript error pada Sorter**

```typescript
// Sorter.ts
export class Sorter {
  sort(): void {
    const { length } = this;  // Error: Property 'length' does not exist
    if (this.compare(0, 1)) { // Error: Property 'compare' does not exist
      this.swap(0, 1);       // Error: Property 'swap' does not exist
    }
  }
}
```

**Solusi (akan dibahas di video berikutnya):**
- Jadikan Sorter sebagai abstract class
- Definisikan abstract methods untuk compare/swap/length

### Checklist Progress

✅ NumbersCollection extends Sorter
✅ Import Sorter di NumbersCollection
✅ super() dipanggil di constructor NumbersCollection
✅ Constructor Sorter dihapus
✅ this.collection diubah menjadi this di Sorter
⏳ TypeScript error pada Sorter (perlu abstract class)
⏳ Update CharactersCollection dan LinkedList

### Apa Selanjutnya?

Menurut instruktur, kita akan:
1. Membuat Sorter sebagai **abstract class**
2. Mendefinisikan **abstract methods** untuk compare/swap/length
3. Memberitahu TypeScript bahwa Sorter adalah base class
4. Menghilangkan error TypeScript dengan cara yang proper

**Hint:** Abstract class akan memberitahu TypeScript: "Method ini akan diimplementasikan oleh child class!"

---

**Status Akhir:** Kita sudah berhasil membuat NumbersCollection meng-extend Sorter dan menghapus collection property. Namun, muncul TypeScript error karena compiler tidak tahu bahwa method compare/swap/length akan ada di child class. Solusinya adalah menggunakan abstract class yang akan dibahas di video berikutnya!
