# Pengenalan Concept Interface untuk Sorting Universal

## 1. Inti Pembahasan (TL;DR)

Ini adalah **"big reveal"** dari seluruh series! Kita akan membuat **Interface** yang mendefinisikan 3 syarat agar suatu class bisa di-sort: `length`, `compare()`, dan `swap()`. Dengan interface ini, Sorter akan bisa mengurutkan **APAPUN** — numbers, strings, linked lists, objects — selama mereka memenuhi 3 syarat tersebut. Ini adalah cara TypeScript mencapai **code reuse** yang maksimal.

## 2. Visualisasi Konsep (Interface Architecture)

### Masalah Saat Ini: Sorter Terlalu Spesifik

```
┌─────────────────────────────────────────────────────────────────┐
│                     SORTER CLASS (SAAT INI)                     │
│                                                                 │
│  constructor(public collection: NumbersCollection)              │
│  ❌ PROBLEM: Hanya bisa menerima NumbersCollection!             │
│                                                                 │
│  Bagaimana dengan:                                              │
│  - String yang ingin di-sort?                                   │
│  - LinkedList yang ingin di-sort?                               │
│  - Array of objects yang ingin di-sort?                         │
│                                                                 │
│  Apakah harus buat Sorter baru untuk setiap tipe data?          │
└─────────────────────────────────────────────────────────────────┘
```

### Solusi: Interface sebagai "Kontrak"

```
┌─────────────────────────────────────────────────────────────────┐
│                      SORTABLE INTERFACE                        │
│  (Kontrak: Syarat agar suatu class bisa di-sort)                │
│                                                                 │
│  📋 REQUIREMENTS (3 Syarat Wajib):                             │
│  ─────────────────────────────────────────────────────────────  │
│  1. length: number              ← Property untuk panjang data  │
│  2. compare(leftIndex, rightIndex): boolean  ← Method banding  │
│  3. swap(leftIndex, rightIndex): void         ← Method tukar   │
│                                                                 │
│  💡 Jika class Anda punya 3 hal ini, Anda bisa di-sort!        │
└─────────────────────────────────────────────────────────────────┘
                              │
                ┌─────────────┼─────────────┐
                │             │             │
                ▼             ▼             ▼
        ┌───────────┐  ┌───────────┐  ┌───────────┐
        │  Numbers  │  │Characters │  │  Linked   │
        │Collection │  │Collection │  │   List    │
        └───────────┘  └───────────┘  └───────────┘
              │              │              │
         ✅ Punya        ✅ Punya       ✅ Punya
         length         length         length
         compare        compare        compare
         swap           swap           swap
```

### Visualisasi "Final Form" Arsitektur

```
┌────────────────────────────────────────────────────────────────────────────┐
│                          SORTER CLASS (UNIVERSAL)                          │
│                                                                           │
│  constructor(public collection: Sortable)  ← Menerima APAPUN yang         │
│                                            mengimplementasi Sortable     │
│                                                                           │
│  sort(): void {                                                           │
│    const { length } = this.collection;     ← Tidak peduli tipe data      │
│                                                                           │
│    for (let i = 0; i < length; i++) {                                     │
│      for (let j = 0; j < length - i - 1; j++) {                           │
│        if (this.collection.compare(j, j + 1)) {   ← Delegate ke collection│
│          this.collection.swap(j, j + 1);               ← Delegate ke      │
│        }                                              collection          │
│      }                                                                    │
│    }                                                                      │
│  }                                                                        │
│                                                                           │
│  ⚡ Algoritma ini TIDAK PERLU DIUBAH untuk tipe data lain!               │
└────────────────────────────────────────────────────────────────────────────┘

                Bekerja dengan berbagai tipe data:
                    (asal implementasi Sortable)

    ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
    │ NumbersCollection│  │CharactersCollect │  │   LinkedList     │
    ├──────────────────┤  ├──────────────────┤  ├──────────────────┤
    │ data: number[]   │  │ data: string     │  │ head: Node       │
    ├──────────────────┤  ├──────────────────┤  ├──────────────────┤
    │ length → 5       │  │ length → 5       │  │ length → 5       │
    │ compare()        │  │ compare()        │  │ compare()        │
    │ swap()           │  │ swap()           │  │ swap()           │
    └──────────────────┘  └──────────────────┘  └──────────────────┘
           │                     │                      │
           ▼                     ▼                      ▼
    [-5, 0, 3, 10]      "aBcDe" → "BCDae"    1→3→5→7→9 (sorted)
```

### Diagram: Perbandingan Pendekatan

| Aspek | Pendekatan Lama | Pendekatan Interface |
|-------|----------------|---------------------|
| **Sorter bisa mengurutkan** | Hanya NumbersCollection | NumbersCollection, CharactersCollection, LinkedList, dll |
| **Jika ingin tambah tipe data baru** | Buat Sorter class baru | Buat collection class baru, implementasi Sortable |
| **Algoritma sort** | Perlu di-copy untuk setiap tipe | Tulis sekali, pakai berkali-kali |
| **Code reuse** | Rendah | Sangat tinggi |
| **Maintainability** | Sulit (banyak duplikasi) | Mudah (single source of truth) |

### Visualisasi 3 Syarat Wajib (Sortable Contract)

```
┌─────────────────────────────────────────────────────────────────────┐
│            SYARAT AGAR CLASS BISA DI-SORT (Sortable)               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  1️⃣ LENGTH PROPERTY                                                 │
│  ───────────────────────────────────────────────────────────────   │
│  length: number                                                     │
│                                                                     │
│  • Mengembalikan jumlah elemen dalam collection                    │
│  • Diperlukan untuk menentukan berapa kali loop berjalan           │
│  • Biasanya: return this.data.length                               │
│                                                                     │
│  Contoh:                                                            │
│    NumbersCollection: [10, 3, -5] → length: 3                      │
│    CharactersCollection: "ABC" → length: 3                         │
│    LinkedList: 1→2→3 → length: 3                                   │
│                                                                     │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  2️⃣ COMPARE METHOD                                                  │
│  ───────────────────────────────────────────────────────────────   │
│  compare(leftIndex: number, rightIndex: number): boolean           │
│                                                                     │
│  • Menerima indeks dua elemen yang bersebelahan                    │
│  • Mengembalikan true jika elemen kiri > elemen kanan              │
│  • Mengembalikan false jika urutan sudah benar                     │
│  • Logic tergantung tipe data!                                     │
│                                                                     │
│  Contoh:                                                            │
│    NumbersCollection:                                               │
│      compare(0, 1) → [10, 3] → 10 > 3 → TRUE (perlu swap)          │
│                                                                     │
│    CharactersCollection:                                            │
│      compare(0, 1) → "aB" → 'a' > 'B' → FALSE (tidak perlu swap)   │
│                                                                     │
│    LinkedList:                                                      │
│      compare(0, 1) → 10↔3 → 10 > 3 → TRUE (perlu swap)             │
│                                                                     │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  3️⃣ SWAP METHOD                                                     │
│  ───────────────────────────────────────────────────────────────   │
│  swap(leftIndex: number, rightIndex: number): void                 │
│                                                                     │
│  • Menerima indeks dua elemen yang akan ditukar                    │
│  • Melakukan pertukaran posisi in-place                            │
│  • Logic tergantung tipe data!                                     │
│  • Tidak mengembalikan nilai (void)                                │
│                                                                     │
│  Contoh:                                                            │
│    NumbersCollection:                                               │
│      swap(0, 1) → [10, 3] → [3, 10] ✓                              │
│                                                                     │
│    CharactersCollection:                                            │
│      swap(0, 1) → "Ba" → "aB" ✓                                    │
│      (String manipulation, lebih kompleks)                          │
│                                                                     │
│    LinkedList:                                                      │
│      swap(0, 1) → 10↔3 → 3↔10 ✓                                    │
│      (Pointer manipulation, sangat kompleks)                        │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Visualisasi Berbagai Collection Types

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      BERBAGAI COLLECTION TYPES                        │
└─────────────────────────────────────────────────────────────────────────┘

1️⃣ NUMBERS COLLECTION
   ┌───────────────────────────────────────────────────────────────────┐
   │  data: number[] = [10, 3, -5, 0]                                 │
   │                                                                   │
   │  get length(): number                                            │
   │    → return this.data.length  // 4                               │
   │                                                                   │
   │  compare(leftIndex: number, rightIndex: number): boolean         │
   │    → return this.data[leftIndex] > this.data[rightIndex]        │
   │    // [10, 3] → 10 > 3 → true                                    │
   │                                                                   │
   │  swap(leftIndex: number, rightIndex: number): void               │
   │    → const leftHand = this.data[leftIndex];                      │
   │      this.data[leftIndex] = this.data[rightIndex];               │
   │      this.data[rightIndex] = leftHand;                           │
   │    // [10, 3] → [3, 10]                                          │
   └───────────────────────────────────────────────────────────────────┘

2️⃣ CHARACTERS COLLECTION
   ┌───────────────────────────────────────────────────────────────────┐
   │  data: string = "BaDC"                                           │
   │                                                                   │
   │  get length(): number                                            │
   │    → return this.data.length  // 4                               │
   │                                                                   │
   │  compare(leftIndex: number, rightIndex: number): boolean         │
   │    → return this.data[leftIndex] > this.data[rightIndex]        │
   │    // "Ba" → 'B' > 'a' → false                                   │
   │                                                                   │
   │  swap(leftIndex: number, rightIndex: number): void               │
   │    → String manipulation (split, swap, join)                     │
   │    // "Ba" → "aB"                                                 │
   └───────────────────────────────────────────────────────────────────┘

3️⃣ LINKED LIST
   ┌───────────────────────────────────────────────────────────────────┐
   │  head: Node = { value: 10, next: { value: 3, next: ... } }      │
   │                                                                   │
   │  get length(): number                                            │
   │    → Traverse dan hitung jumlah node  // 4                        │
   │                                                                   │
   │  compare(leftIndex: number, rightIndex: number): boolean         │
   │    → Traverse ke node[leftIndex] dan node[rightIndex]            │
   │    → return node[left].value > node[right].value                 │
   │    // 10, 3 → 10 > 3 → true                                      │
   │                                                                   │
   │  swap(leftIndex: number, rightIndex: number): void               │
   │    → Pointer manipulation (sangat kompleks!)                     │
   │    // Update next pointers untuk swap posisi node                │
   └───────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Konsep Utama: Interface sebagai "Instructions"

**Definisi Interface menurut instruktur:**
> "Instructions pada bagian atas file yang memberitahu class lain bagaimana cara menjadi eligible untuk sorting"

**Analogi Sederhana:**
Bayangkan interface sebagai **"syarat kelulusan"**:
- Untuk lulus (bisa di-sort), Anda harus memiliki 3 hal:
  1. Nilai length (panjang data)
  2. Kemampuan compare (bandingkan dua elemen)
  3. Kemampuan swap (tukar dua elemen)
- Tidak peduli Anda NumbersCollection, CharactersCollection, atau LinkedList
- Selama punya 3 hal ini, Anda BOLEH di-sort!

### Mengapa Ini "Big Reveal"?

Instruktur bilang ini adalah **"the last sorting algorithm you ever have to write"** karena:

1. **Code Reuse Maksimal:**
   - Tulis algoritma sort sekali
   - Pakai untuk berbagai tipe data selamanya

2. **Extensibility Mudah:**
   - Ingin sort array of objects? Buat ObjectsCollection → implementasikan 3 syarat
   - Ingin sort array of dates? Buat DatesCollection → implementasikan 3 syarat
   - Tidak perlu sentuh Sorter class sama sekali!

3. **Separation of Concerns:**
   - Sorter: Urusan algoritma (generic)
   - Collection: Urusan implementasi spesifik (comparison, swapping)

### Apa yang Akan Kita Lakukan di Video Berikutnya?

1. **Membuat Interface Sortable:**
   ```typescript
   interface Sortable {
     length: number;
     compare(leftIndex: number, rightIndex: number): boolean;
     swap(leftIndex: number, rightIndex: number): void;
   }
   ```

2. **Update Sorter Class:**
   ```typescript
   // Dari:
   constructor(public collection: NumbersCollection) {}

   // Menjadi:
   constructor(public collection: Sortable) {}
   ```

3. **Membuat CharactersCollection:**
   - Untuk meng-sort string
   - Implementasikan length, compare, swap khusus string

4. **Membuat LinkedList:**
   - Untuk meng-sort linked list
   - Implementasikan length, compare, swap khusus linked list

5. **Testing:**
   - Sorter bisa meng-sort semuanya tanpa perubahan kode!

### Poin Penting dari Instruktur

**"Saya tidak tahu cara mengurutkan linked list!"**
- Instruktur jujur mengaku tidak tahu algoritma sort linked list
- Tapi dia TIDAK PERLU tahu!
- Selama dia tahu cara swap, compare, dan dapat length di linked list, Sorter bisa mengurutkannya

**Ini bukan contoh terakhir!**
- Instruktur akan menunjukkan lebih banyak aplikasi interface
- Pola ini akan muncul lagi dan lagi
- Tujuan kursus: membantu Anda benar-benar paham interfaces

## 4. Bedah Kode & Preview

### Kode Sorter Saat Ini (Masih Spesifik)

```typescript
import { NumbersCollection } from './NumbersCollection';

export class Sorter {
  // ❌ MASALAH: Hanya menerima NumbersCollection
  constructor(public collection: NumbersCollection) {}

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

**Masalah:**
```typescript
// ✅ Bisa:
const numbersCollection = new NumbersCollection([10, 3, -5, 0]);
const sorter = new Sorter(numbersCollection);

// ❌ Tidak Bisa:
const charactersCollection = new CharactersCollection("BaDC");
const sorter2 = new Sorter(charactersCollection); // ERROR!

const linkedList = new LinkedList([10, 3, -5, 0]);
const sorter3 = new Sorter(linkedList); // ERROR!
```

### Preview: Interface Sortable

```typescript
// Di Sorter.ts

interface Sortable {
  // 1. Property untuk panjang data
  length: number;

  // 2. Method untuk membandingkan dua elemen
  compare(leftIndex: number, rightIndex: number): boolean;

  // 3. Method untuk menukar dua elemen
  swap(leftIndex: number, rightIndex: number): void;
}

export class Sorter {
  // ✅ SEKARANG: Menerima APAPUN yang mengimplementasi Sortable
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

### Preview: CharactersCollection

```typescript
// CharactersCollection.ts
import { Sortable } from './Sorter';

export class CharactersCollection implements Sortable {
  constructor(public data: string) {}

  // Implementasi syarat #1: length
  get length(): number {
    return this.data.length;
  }

  // Implementasi syarat #2: compare
  compare(leftIndex: number, rightIndex: number): boolean {
    return (
      this.data[leftIndex].toLowerCase() > this.data[rightIndex].toLowerCase()
    );
  }

  // Implementasi syarat #3: swap
  swap(leftIndex: number, rightIndex: number): void {
    // String manipulation untuk swap characters
    const characters = this.data.split('');
    const leftHand = characters[leftIndex];
    characters[leftIndex] = characters[rightIndex];
    characters[rightIndex] = leftHand;
    this.data = characters.join('');
  }
}
```

### Preview: Penggunaan

```typescript
// index-notes.ts
import { Sorter } from './Sorter';
import { NumbersCollection } from './NumbersCollection';
import { CharactersCollection } from './CharactersCollection';
import { LinkedList } from './LinkedList';

// 1. Sort Numbers
const numbersCollection = new NumbersCollection([10, 3, -5, 0]);
const sorter1 = new Sorter(numbersCollection);
sorter1.sort();
console.log(numbersCollection.data); // [-5, 0, 3, 10]

// 2. Sort String (Characters)
const charactersCollection = new CharactersCollection("BaDC");
const sorter2 = new Sorter(charactersCollection);
sorter2.sort();
console.log(charactersCollection.data); // "BCDa"

// 3. Sort LinkedList
const linkedList = new LinkedList([10, 3, -5, 0]);
const sorter3 = new Sorter(linkedList);
sorter3.sort();
console.log(linkedList.print()); // -5 → 0 → 3 → 10
```

### Checklist yang Akan Dilakukan

⏳ Membuat interface Sortable di Sorter.ts
⏳ Update Sorter untuk menerima Sortable (bukan NumbersCollection)
⏳ Membuat CharactersCollection class
⏳ Implementasikan 3 syarat di CharactersCollection
⏳ Membuat LinkedList class
⏳ Implementasikan 3 syarat di LinkedList
⏳ Testing dengan berbagai tipe data
⏳ Verifikasi bahwa Sorter tidak perlu diubah sama sekali!

---

**Status Akhir:** Kita sekarang memahami konsep interface dan siap untuk implementasi! Di video berikutnya, kita akan benar-benar membuat interface Sortable dan mengubah arsitektur kode menjadi fleksibel dan reusable. Ini adalah puncak dari seluruh pembahasan design pattern!
