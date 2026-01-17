# Implementasi Interface Sortable

## 1. Inti Pembahasan (TL;DR)

Kita benar-benar membuat **Interface Sortable** yang berisi 3 syarat wajib: `length` (property), `compare()` (method), dan `swap()` (method). Sorter sekarang menerima **Sortable** sebagai type annotation, bukan NumbersCollection lagi. NumbersCollection otomatis kompatibel karena sudah memenuhi ketiga syarat tersebut. Ini adalah bentuk final dari Sorter class!

## 2. Visualisasi Konsep (Interface Implementation)

### Dari NumbersCollection ke Sortable Interface

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    SEBELUM INTERFACE (Spesifik)                        │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  // Sorter.ts                                                           │
│  import { NumbersCollection } from './NumbersCollection';               │
│                                                                         │
│  export class Sorter {                                                  │
│    constructor(public collection: NumbersCollection) {  // ❌ Hanya ini! │
│    }                                                                    │
│  }                                                                      │
│                                                                         │
│  HANYA NumbersCollection yang bisa di-sort!                             │
└─────────────────────────────────────────────────────────────────────────┘

                              ↓ REFACTOR

┌─────────────────────────────────────────────────────────────────────────┐
│                    SESUDAH INTERFACE (Universal)                        │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  // Sorter.ts                                                           │
│  interface Sortable {                                                   │
│    length: number;                                                      │
│    compare(leftIndex: number, rightIndex: number): boolean;            │
│    swap(leftIndex: number, rightIndex: number): void;                  │
│  }                                                                      │
│                                                                         │
│  export class Sorter {                                                  │
│    constructor(public collection: Sortable) {  // ✅ Apapun yang Sortable│
│    }                                                                    │
│  }                                                                      │
│                                                                         │
│  NumbersCollection, CharactersCollection, LinkedList, dll bisa di-sort! │
└─────────────────────────────────────────────────────────────────────────┘
```

### Visualisasi Interface Contract

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      INTERFACE SORTABLE                                 │
│           (Kontrak/Perjanjian yang harus dipenuhi)                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  📜 DEFINISI INTERFACE:                                                 │
│  ───────────────────────────────────────────────────────────────────   │
│  interface Sortable {                                                   │
│    length: number;                           ← Property (bukan method)  │
│    compare(leftIndex: number, rightIndex: number): boolean;           │
│    swap(leftIndex: number, rightIndex: number): void;                 │
│  }                                                                      │
│                                                                         │
│  💡 ATURAN:                                                             │
│  "Class yang ingin di-sort HARUS punya 3 hal ini!"                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
                              │
                ┌─────────────┼─────────────┐
                │             │             │
                ▼             ▼             ▼
        ┌───────────┐  ┌───────────┐  ┌───────────┐
        │  Numbers  │  │Characters │  │  Linked   │
        │Collection │  │Collection │  │   List    │
        │implements │  │implements │  │implements │
        │ Sortable  │  │ Sortable  │  │ Sortable  │
        └───────────┘  └───────────┘  └───────────┘
              │              │              │
         ✅ Punya        ✅ Punya       ✅ Punya
         length         length         length
         compare        compare        compare
         swap           swap           swap
```

### Detail Implementasi: NumbersCollection Memenuhi Sortable

```
┌─────────────────────────────────────────────────────────────────────────┐
│              NUMBERS COLLECTION mengimplementasi SORTABLE               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  SYARAT #1: length: number                                              │
│  ─────────────────────────────────────────────────────────────────────  │
│  ✅ get length(): number {                                              │
│       return this.data.length;                                          │
│     }                                                                   │
│     Diakses tanpa parentheses: collection.length                       │
│                                                                         │
│  SYARAT #2: compare(leftIndex: number, rightIndex: number): boolean    │
│  ─────────────────────────────────────────────────────────────────────  │
│  ✅ compare(leftIndex: number, rightIndex: number): boolean {           │
│       return this.data[leftIndex] > this.data[rightIndex];             │
│     }                                                                   │
│     Mengembalikan true jika perlu swap                                  │
│                                                                         │
│  SYARAT #3: swap(leftIndex: number, rightIndex: number): void          │
│  ─────────────────────────────────────────────────────────────────────  │
│  ✅ swap(leftIndex: number, rightIndex: number): void {                │
│       const leftHand = this.data[leftIndex];                           │
│       this.data[leftIndex] = this.data[rightIndex];                    │
│       this.data[rightIndex] = leftHand;                                │
│     }                                                                   │
│     Menukar posisi dua elemen                                          │
│                                                                         │
│  HASIL: NumbersCollection ✅ ELIGIBLE untuk di-sort!                   │
└─────────────────────────────────────────────────────────────────────────┘
```

### Perbandingan: Interface vs Implementation

| Aspek | Interface (Sortable) | Implementation (NumbersCollection) |
|-------|---------------------|-----------------------------------|
| **Purpose** | Mendefinisikan "kontrak" atau syarat | Melakukan implementasi nyata |
| **Isi** | Hanya signature (nama & tipe) | Full implementation (logic) |
| **length** | `length: number` (property) | `get length(): number { return this.data.length; }` |
| **compare** | `compare(leftIndex: number, rightIndex: number): boolean;` | `compare(leftIndex: number, rightIndex: number): boolean { return this.data[leftIndex] > this.data[rightIndex]; }` |
| **swap** | `swap(leftIndex: number, rightIndex: number): void;` | `swap(leftIndex: number, rightIndex: number): void { // actual swap logic }` |
| **Bisa pakai Sorter?** | ❌ Interface tidak bisa di-instantiate | ✅ Ya, jika memenuhi interface |

### Visualisasi: Argument Naming Fleksibilitas

```
┌─────────────────────────────────────────────────────────────────────────┐
│          ARGUMENT Naming TIDAK HARUS SAMA (Flexible!)                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Interface Sortable {                                                   │
│    compare(                                                            │
│      leftIndex: number,     ← Nama ini hanya untuk konteks!            │
│      rightIndex: number     ← Bisa diganti dengan nama lain            │
│    ): boolean;                                                          │
│  }                                                                      │
│                                                                         │
│  ───────────────────────────────────────────────────────────────────   │
│                                                                         │
│  class NumbersCollection implements Sortable {                          │
│    compare(                                                            │
│      leftIndex: number,     ← ✅ Bisa sama                             │
│      rightIndex: number     ← ✅ Bisa sama                             │
│    ): boolean {                                                         │
│      return this.data[leftIndex] > this.data[rightIndex];              │
│    }                                                                    │
│  }                                                                      │
│                                                                         │
│  ───────────────────────────────────────────────────────────────────   │
│                                                                         │
│  class CharactersCollection implements Sortable {                       │
│    compare(                                                            │
│      a: number,            ← ✅ BEDA JUGA BOLEH!                       │
│      b: number            ← ✅ Yang penting TIPE DATANYA sama!          │
│    ): boolean {                                                         │
│      return this.data[a] > this.data[b];                               │
│    }                                                                    │
│  }                                                                      │
│                                                                         │
│  💡 PENTING:                                                           │
│  - Nama argumen di Interface hanya untuk dokumentasi/konteks           │
│  - Yang penting: TIPE DATA dan RETURN TYPE harus sama                  │
│  - Urutan argumen harus sama (number, number)                          │
└─────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Step 1: Mendefinisikan Interface Sortable

**Konsep:** Interface adalah seperti "kontrak" atau "syarat" yang harus dipenuhi oleh class yang ingin menggunakannya.

**Kode Interface:**
```typescript
interface Sortable {
  // Syarat #1: Property untuk panjang data
  length: number;

  // Syarat #2: Method untuk membandingkan dua elemen
  compare(leftIndex: number, rightIndex: number): boolean;

  // Syarat #3: Method untuk menukar dua elemen
  swap(leftIndex: number, rightIndex: number): void;
}
```

**Penjelasan masing-masing syarat:**

1. **`length: number`**
   - Ini adalah property, bukan method
   - Diakses tanpa parentheses: `collection.length`
   - Mengembalikan jumlah elemen dalam collection

2. **`compare(leftIndex: number, rightIndex: number): boolean`**
   - Method yang menerima dua angka (index)
   - Mengembalikan `true` jika elemen kiri lebih besar dari kanan
   - Mengembalikan `false` jika urutan sudah benar

3. **`swap(leftIndex: number, rightIndex: number): void`**
   - Method yang menerima dua angka (index)
   - Melakukan pertukaran posisi dua elemen
   - Tidak mengembalikan nilai (void)

### Step 2: Mengubah Type Annotation di Sorter

**Sebelum:**
```typescript
import { NumbersCollection } from './NumbersCollection';

export class Sorter {
  constructor(public collection: NumbersCollection) {}
}
```

**Sesudah:**
```typescript
export class Sorter {
  constructor(public collection: Sortable) {}
}
```

**Perubahan penting:**
- ❌ Tidak perlu import NumbersCollection lagi
- ✅ Type annotation diubah ke `Sortable`
- ✅ Sekarang bisa menerima APAPUN yang mengimplementasi Sortable

### Step 3: Memahami Getter dalam Interface

**Pertanyaan penting:** Di NumbersCollection, `length` adalah getter (method dengan `get` keyword). Tapi di interface, didefinisikan sebagai property `length: number`.

**Jawaban:** Dalam interface, getter ditulis sebagai property biasa.

```typescript
// Dalam NumbersCollection (Implementation)
get length(): number {
  return this.data.length;
}

// Dalam Interface Sortable
interface Sortable {
  length: number;  // Getter ditulis sebagai property
}
```

**Kenapa begitu?**
- Interface mendeskripsikan **bagaimana sesuatu digunakan**, bukan bagaimana diimplementasikan
- Dari sudut pandang pengguna (Sorter), `length` diakses seperti property: `collection.length`
- Tidak peduli apakah di belakang layar itu getter atau property biasa

### Step 4: Flexibilitas Argument Naming

**Konsep kunci:** Nama argumen di interface TIDAK HARUS sama dengan implementasi.

**Contoh yang valid:**

```typescript
// Interface
interface Sortable {
  compare(leftIndex: number, rightIndex: number): boolean;
}

// Implementation #1 - Nama sama
class NumbersCollection implements Sortable {
  compare(leftIndex: number, rightIndex: number): boolean {
    return this.data[leftIndex] > this.data[rightIndex];
  }
}

// Implementation #2 - Nama berbeda (JUGA VALID!)
class CharactersCollection implements Sortable {
  compare(i: number, j: number): boolean {
    return this.data[i] > this.data[j];
  }
}

// Implementation #3 - Nama sangat berbeda (MASIH VALID!)
class LinkedList implements Sortable {
  compare(idx1: number, idx2: number): boolean {
    // traverse to idx1 and idx2, then compare
    return this.getValueAt(idx1) > this.getValueAt(idx2);
  }
}
```

**Yang harus sama:**
1. ✅ Nama method: `compare`
2. ✅ Tipe data argumen: `(number, number)`
3. ✅ Tipe data return: `boolean`
4. ✅ Urutan argumen: `leftIndex` dulu, `rightIndex` kedua

**Yang boleh berbeda:**
- ✅ Nama argumen: `leftIndex/rightIndex` vs `i/j` vs `idx1/idx2`
- ✅ Implementasi internal: bagaimana method bekerja

**Kenapa interface punya nama argumen?**
- Hanya untuk dokumentasi dan konteks
- Membantu engineer lain memahami tujuan argumen
- Memberi hint bahwa `leftIndex` adalah index elemen di kiri pair

### Step 5: Testing Compatibility

**Karena NumbersCollection sudah memenuhi ketiga syarat:**

```typescript
// NumbersCollection secara otomatis kompatibel dengan Sortable
const numbersCollection = new NumbersCollection([50, 3, -5, 0]);
const sorter = new Sorter(numbersCollection); // ✅ Tidak ada error!

sorter.sort();
console.log(numbersCollection.data); // [-5, 0, 3, 50]
```

**TypeScript compiler secara otomatis tahu:**
- NumbersCollection punya `length` (getter) → cocok dengan `length: number`
- NumbersCollection punya `compare(leftIndex, rightIndex)` → cocok dengan interface
- NumbersCollection punya `swap(leftIndex, rightIndex)` → cocok dengan interface

## 4. Bedah Kode & Error

### Kode Lengkap: Sorter.ts (Final Form)

```typescript
// Sorter.ts

// Interface Sortable mendefinisikan syarat agar class bisa di-sort
interface Sortable {
  // Syarat #1: Property untuk panjang collection
  length: number;

  // Syarat #2: Method untuk membandingkan dua elemen
  compare(leftIndex: number, rightIndex: number): boolean;

  // Syarat #3: Method untuk menukar dua elemen
  swap(leftIndex: number, rightIndex: number): void;
}

export class Sorter {
  // Constructor menerima APAPUN yang mengimplementasi Sortable
  constructor(public collection: Sortable) {}

  sort(): void {
    // Getter length dipanggil seperti property
    const { length } = this.collection;

    // Algoritma Bubble Sort (100% Generic)
    for (let i = 0; i < length; i++) {
      for (let j = 0; j < length - i - 1; j++) {
        // Delegate comparison ke collection
        if (this.collection.compare(j, j + 1)) {
          // Delegate swapping ke collection
          this.collection.swap(j, j + 1);
        }
      }
    }
  }
}
```

**Perubahan dari versi sebelumnya:**
1. ✅ Menambahkan `interface Sortable` di bagian atas file
2. ✅ Mengubah `collection: NumbersCollection` → `collection: Sortable`
3. ✅ Menghapus `import { NumbersCollection }` (tidak perlu lagi)
4. ✅ Logic sort() TIDAK BERUBAH SAMA SEKALI

### Kode Lengkap: NumbersCollection.ts

```typescript
// NumbersCollection.ts

export class NumbersCollection {
  // Constructor shorthand untuk data property
  constructor(public data: number[]) {}

  // Implementasi syarat #1: Getter untuk length
  get length(): number {
    return this.data.length;
  }

  // Implementasi syarat #2: Method compare
  compare(leftIndex: number, rightIndex: number): boolean {
    return this.data[leftIndex] > this.data[rightIndex];
  }

  // Implementasi syarat #3: Method swap
  swap(leftIndex: number, rightIndex: number): void {
    const leftHand = this.data[leftIndex];
    this.data[leftIndex] = this.data[rightIndex];
    this.data[rightIndex] = leftHand;
  }
}
```

**Catatan penting:**
- Tidak ada `implements Sortable` secara eksplisit
- TypeScript otomatis tahu NumbersCollection memenuhi Sortable
- Ini disebut **"structural typing"** atau **"duck typing"**

### Kode Testing: index-notes.ts

```typescript
// index-notes.ts

import { Sorter } from './Sorter';
import { NumbersCollection } from './NumbersCollection';

// Test Case 1: Array dengan angka besar di awal
const numbersCollection = new NumbersCollection([50, 3, -5, 0]);
const sorter = new Sorter(numbersCollection);

sorter.sort();

console.log(numbersCollection.data); // Output: [-5, 0, 3, 50]
```

**Verifikasi:**
- ✅ Angka 50 pindah ke posisi paling kanan
- ✅ Array sudah terurut dari kecil ke besar
- ✅ Tidak ada error TypeScript

### Error yang Mungkin Terjadi

**Error 1: Lupa salah satu syarat**

```typescript
// ❌ SALAH: Lupa implementasi swap
class BrokenCollection implements Sortable {
  constructor(public data: number[]) {}

  get length(): number {
    return this.data.length;
  }

  compare(leftIndex: number, rightIndex: number): boolean {
    return this.data[leftIndex] > this.data[rightIndex];
  }

  // ❌ Lupa swap() method!
}

// Error:
// Class 'BrokenCollection' incorrectly implements interface 'Sortable'.
// Property 'swap' is missing in type 'BrokenCollection' but required in type 'Sortable'.
```

**Solusi:** Tambahkan method yang hilang:
```typescript
swap(leftIndex: number, rightIndex: number): void {
  // swap logic
}
```

**Error 2: Tipe data return salah**

```typescript
// ❌ SALAH: Return type salah
class WrongCollection implements Sortable {
  constructor(public data: number[]) {}

  get length(): number {
    return this.data.length;
  }

  // ❌ Harus return boolean, tapi return number
  compare(leftIndex: number, rightIndex: number): number {
    return this.data[leftIndex] - this.data[rightIndex];
  }

  swap(leftIndex: number, rightIndex: number): void {
    // swap logic
  }
}

// Error:
// Property 'compare' in type 'WrongCollection' is not assignable to the same property in type 'Sortable'.
// Type 'number' is not assignable to type 'boolean'.
```

**Solusi:** Ubah return type ke boolean:
```typescript
compare(leftIndex: number, rightIndex: number): boolean {
  return this.data[leftIndex] > this.data[rightIndex];
}
```

**Error 3: Signature method tidak cocok**

```typescript
// ❌ SALAH: Urutan argumen terbalik
class BackwardCollection implements Sortable {
  constructor(public data: number[]) {}

  get length(): number {
    return this.data.length;
  }

  // ❌ Urutan argumen terbalik: (right, left) bukan (left, right)
  compare(rightIndex: number, leftIndex: number): boolean {
    return this.data[leftIndex] > this.data[rightIndex];
  }

  swap(leftIndex: number, rightIndex: number): void {
    // swap logic
  }
}

// Error:
// Property 'compare' in type 'BackwardCollection' is not assignable to the same property in type 'Sortable'.
// Types of parameters 'rightIndex' and 'leftIndex' are incompatible.
```

**Solusi:** Sesuaikan urutan argumen:
```typescript
compare(leftIndex: number, rightIndex: number): boolean {
  return this.data[leftIndex] > this.data[rightIndex];
}
```

### Checklist Implementasi

✅ Interface Sortable didefinisikan dengan 3 syarat
✅ Sorter constructor type annotation diubah ke Sortable
✅ Import NumbersCollection dihapus dari Sorter.ts
✅ NumbersCollection tetap kompatibel (structural typing)
✅ Testing berhasil dengan array yang berbeda
✅ Dipahami bahwa nama argumen boleh berbeda antara interface & implementation
✅ Dipahami bahwa getter ditulis sebagai property dalam interface

### Apa Selanjutnya?

Menurut instruktur, kita sekarang akan membuat **CharactersCollection** yang:
- Mengimplementasi Sortable
- Membungkus string (bukan array numbers)
- Implementasikan length, compare, swap khusus untuk string
- Bisa di-sort dengan Sorter yang sama

---

**Status Akhir:** Sorter sekarang dalam bentuk final yang universal! Dengan interface Sortable, kita bisa membuat berbagai jenis collection dan semuanya bisa di-sort dengan algoritma yang sama. NumbersCollection secara otomatis kompatibel tanpa perlu ubah satu baris kode pun!
