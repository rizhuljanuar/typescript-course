# Konsep Inheritance untuk Menambahkan sort() Method

## 1. Inti Pembahasan (TL;DR)

Untuk membuat API lebih intuitive dengan method `sort()` langsung di collection, kita akan menggunakan **inheritance**. Sorter akan menjadi **parent class/superclass** yang berisi algoritma sort, sedangkan NumbersCollection, CharactersCollection, dan LinkedList akan menjadi **child classes** yang meng-extend Sorter. Ini menghilangkan kebutuhan property `collection` dan membuat code lebih reusable.

## 2. Visualisasi Konsep (Inheritance Architecture)

### Current Architecture vs Inheritance Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│          CURRENT ARCHITECTURE (Composition Pattern)                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  User Code:                                                                 │
│  ─────────                                                                 │
│  const collection = new NumbersCollection([500, -10, -3, 4]);                │
│  const sorter = new Sorter(collection);  ← Buat Sorter object              │
│  sorter.sort();                                                             │
│                                                                              │
│  Structure:                                                                 │
│  ┌────────────────────────────────────────────────────────────────────┐    │
│  │  User Code                                                          │    │
│  ├────────────────────────────────────────────────────────────────────┤    │
│  │  const collection = new NumbersCollection([...]);                  │    │
│  │  const sorter = new Sorter(collection);                            │    │
│  │  sorter.sort();                                                    │    │
│  └────────────────────────────────────────────────────────────────────┘    │
│                              │                                               │
│                              ▼                                               │
│  ┌────────────────────────────────────────────────────────────────────┐    │
│  │  Sorter Class                                                       │    │
│  ├────────────────────────────────────────────────────────────────────┤    │
│  │  collection: Sortable  ← Reference ke collection                   │    │
│  │  sort(): void {                                                    │    │
│  │    const { length } = this.collection;                             │    │
│  │    for (...) {                                                     │    │
│  │      if (this.collection.compare(...)) {                           │    │
│  │        this.collection.swap(...);                                  │    │
│  │      }                                                              │
│  │    }                                                                │    │
│  │  }                                                                  │    │
│  └────────────────────────────────────────────────────────────────────┘    │
│                              │                                               │
│                              │ has reference to                              │
│                              ▼                                               │
│  ┌────────────────────────────────────────────────────────────────────┐    │
│  │  NumbersCollection (implements Sortable)                           │    │
│  ├────────────────────────────────────────────────────────────────────┤    │
│  │  data: number[]                                                    │    │
│  │  get length(): number                                             │    │
│  │  compare(leftIndex, rightIndex): boolean                          │    │
│  │  swap(leftIndex, rightIndex): void                                │    │
│  └────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│  ❌ Masalah: Harus buat Sorter object terpisah                             │
└─────────────────────────────────────────────────────────────────────────────┘

                              ↓ REFACTOR

┌─────────────────────────────────────────────────────────────────────────────┐
│          FUTURE ARCHITECTURE (Inheritance Pattern)                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  User Code:                                                                 │
│  ─────────                                                                 │
│  const collection = new NumbersCollection([500, -10, -3, 4]);                │
│  collection.sort();                    ← Langsung sort!                    │
│                                                                              │
│  Structure:                                                                 │
│  ┌────────────────────────────────────────────────────────────────────┐    │
│  │  User Code                                                          │    │
│  ├────────────────────────────────────────────────────────────────────┤    │
│  │  const collection = new NumbersCollection([...]);                  │    │
│  │  collection.sort();                                                │    │
│  └────────────────────────────────────────────────────────────────────┘    │
│                              │                                               │
│                              ▼                                               │
│  ┌────────────────────────────────────────────────────────────────────┐    │
│  │  NumbersCollection (extends Sorter)                                │    │
│  │  Child Class / Subclass                                           │    │
│  ├────────────────────────────────────────────────────────────────────┤    │
│  │  Inherited from Sorter:                                            │    │
│  │  - sort(): void  ← Method ini mewarisi dari Sorter                 │    │
│  │                                                                     │    │
│  │  Own Properties/Methods:                                           │    │
│  │  - data: number[]                                                  │    │
│  │  - get length(): number                                           │    │
│  │  - compare(leftIndex, rightIndex): boolean                         │    │
│  │  - swap(leftIndex, rightIndex): void                               │    │
│  └────────────────────────────────────────────────────────────────────┘    │
│                              │                                               │
│                              │ extends                                      │
│                              ▼                                               │
│  ┌────────────────────────────────────────────────────────────────────┐    │
│  │  Sorter Class                                                       │    │
│  │  Parent Class / Superclass / Base Class                           │    │
│  ├────────────────────────────────────────────────────────────────────┤    │
│  │  TIDAK ADA collection property lagi!                               │    │
│  │                                                                     │    │
│  │  sort(): void {                                                    │    │
│  │    const { length } = this;  ← Direct ke 'this', bukan collection  │    │
│  │    for (...) {                                                     │    │
│  │      if (this.compare(...)) {   ← Panggil method di 'this'        │    │
│  │        this.swap(...);         ← Panggil method di 'this'         │    │
│  │      }                                                            │    │
│  │    }                                                              │    │
│  │  }                                                                │    │
│  └────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│  ✅ Keuntungan: collection.sort() langsung!                                │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Visualisasi Inheritance Relationship

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                  INHERITANCE HIERARCHY DIAGRAM                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                      ┌─────────────────────┐                                │
│                      │   SORTER CLASS      │                                │
│                      │   (Parent/Base)     │                                │
│                      ├─────────────────────┤                                │
│                      │ sort(): void        │  ← Algoritma Bubble Sort        │
│                      │                     │  (Didefinisikan sekali di sini)  │
│                      └──────────┬──────────┘                                │
│                                 │                                          │
│                                 │ extends                                  │
│                                 │ (inheritance)                            │
│                                 │                                          │
│            ┌────────────────────┼────────────────────┐                    │
│            │                    │                    │                    │
│            ▼                    ▼                    ▼                    │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐           │
│  │ NUMBERS         │  │ CHARACTERS      │  │ LINKED LIST      │           │
│  │ COLLECTION      │  │ COLLECTION      │  │                 │           │
│  │ (Child/Derived) │  │ (Child/Derived) │  │ (Child/Derived) │           │
│  ├─────────────────┤  ├─────────────────┤  ├─────────────────┤           │
│  │ Inherits:       │  │ Inherits:       │  │ Inherits:       │           │
│  │ - sort()        │  │ - sort()        │  │ - sort()        │           │
│  │                 │  │                 │  │                 │           │
│  │ Own Members:    │  │ Own Members:    │  │ Own Members:    │           │
│  │ - data: number[]│  │ - data: string  │  │ - head: Node    │           │
│  │ - length        │  │ - length        │  │ - length        │           │
│  │ - compare()     │  │ - compare()     │  │ - compare()     │           │
│  │ - swap()        │  │ - swap()        │  │ - swap()        │           │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘           │
│                                                                              │
│  Key Point:                                                                  │
│  ────────────────────────────────────────────────────────────────          │
│  • Satu implementasi sort() di Sorter                                     │
│  • Tiga child classes mewarisi sort()                                      │
│  • Tidak ada duplikasi code                                                │
│  • Setiap child punya implementasi length/compare/swap sendiri              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Code Transformation: Collection Property → Direct this

```
┌─────────────────────────────────────────────────────────────────────────────┐
│          REFACTORING: DARI COMPOSITION KE INHERITANCE                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  CURRENT CODE (di Sorter):                                                  │
│  ────────────────────────────                                               │
│  export class Sorter {                                                      │
│    constructor(public collection: Sortable) {}                              │
│                                                                              │
│    sort(): void {                                                           │
│      const { length } = this.collection;  ← Ambil dari collection          │
│      for (let i = 0; i < length; i++) {                                     │
│        for (let j = 0; j < length - i - 1; j++) {                           │
│          if (this.collection.compare(j, j + 1)) {  ← Panggil collection    │
│            this.collection.swap(j, j + 1);        ← Panggil collection     │
│          }                                                                  │
│        }                                                                    │
│      }                                                                      │
│    }                                                                        │
│  }                                                                          │
│                                                                              │
│  Flow: Sorter → collection → length/compare/swap                            │
│                                                                              │
│  ─────────────────────────────────────────────────────────────────────────   │
│                                                                              │
│  FUTURE CODE (di Sorter sebagai base class):                                │
│  ────────────────────────────────────────────────────────                   │
│  export abstract class Sorter {                                             │
│    sort(): void {                                                           │
│      const { length } = this;            ← Ambil dari 'this' langsung       │
│      for (let i = 0; i < length; i++) {                                     │
│        for (let j = 0; j < length - i - 1; j++) {                           │
│          if (this.compare(j, j + 1)) {  ← Panggil method di 'this'         │
│            this.swap(j, j + 1);        ← Panggil method di 'this'          │
│          }                                                                  │
│        }                                                                    │
│      }                                                                      │
│    }                                                                        │
│  }                                                                          │
│                                                                              │
│  Flow: Sorter (sebagai this) → length/compare/swap                          │
│                                                                              │
│  PERUBAHAN:                                                                 │
│  ────────────────────────────────────────────────────────────────          │
│  1. Hapus constructor dan collection property                               │
│  2. Ganti `this.collection` → `this`                                        │
│  3. Sorter jadi abstract class (karena compare/swap tidak diimplementasi)   │
│  4. Child classes harus implementasi compare/swap/length                    │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Comparison: Composition vs Inheritance

```
┌─────────────────────────────────────────────────────────────────────────────┐
│          COMPOSITION vs INHERITANCE: WHICH IS BETTER?                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  COMPOSITION (Current Approach):                                            │
│  ────────────────────────────────                                          │
│  ┌────────────────────────────────────────────────────────────────────┐    │
│  │  class Sorter {                                                    │    │
│  │    constructor(public collection: Sortable) {}                     │    │
│  │    sort(): void { /* uses this.collection */ }                     │    │
│  │  }                                                                 │    │
│  │                                                                    │    │
│  │  class NumbersCollection implements Sortable { ... }               │    │
│  │                                                                    │    │
│  │  // Usage:                                                         │    │
│  │  const collection = new NumbersCollection([...]);                 │    │
│  │  const sorter = new Sorter(collection);  ← Separation             │    │
│  │  sorter.sort();                                                   │    │
│  └────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│  Kelebihan:                                                                 │
│  ✅ Clear separation of concerns (Sorter terpisah)                          │
│  ✅ Flexible (bisa ganti Sorter implementation)                             │
│  ✅ Easy to test (bisa mock Sorter)                                        │
│                                                                              │
│  Kekurangan:                                                                │
│  ❌ Verbose (harus buat Sorter object)                                     │
│  ❌ Less intuitive (tidak seperti Array.sort())                             │
│  ❌ Boilerplate code (selalu buat Sorter instance)                          │
│                                                                              │
│  ─────────────────────────────────────────────────────────────────────────   │
│                                                                              │
│  INHERITANCE (Future Approach):                                             │
│  ───────────────────────────────                                           │
│  ┌────────────────────────────────────────────────────────────────────┐    │
│  │  abstract class Sorter {                                           │    │
│  │    sort(): void { /* uses this directly */ }                       │    │
│  │  }                                                                 │    │
│  │                                                                    │    │
│  │  class NumbersCollection extends Sorter {                         │    │
│  │    data: number[];                                                │    │
│  │    get length(): number { ... }                                   │    │
│  │    compare(leftIndex, rightIndex): boolean { ... }                │    │
│  │    swap(leftIndex, rightIndex): void { ... }                       │    │
│  │  }                                                                │    │
│  │                                                                    │    │
│  │  // Usage:                                                         │    │
│  │  const collection = new NumbersCollection([...]);                 │    │
│  │  collection.sort();  ← Intuitive!                                  │    │
│  └────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│  Kelebihan:                                                                 │
│  ✅ Intuitive API (collection.sort())                                      │
│  ✅ Concise (tidak perlu buat Sorter object)                               │
│  ✅ Natural (seperti JavaScript Array.sort())                              │
│  ✅ Code reuse (sort() diimplementasi sekali)                              │
│                                                                              │
│  Kekurangan:                                                                │
│  ⚠️ Tight coupling (child terikat ke parent)                               │
│  ⚠️ Less flexible (tidak bisa ganti Sorter implementation)                  │
│  ⚠️ Diamond problem (jika multiple inheritance)                             │
│                                                                              │
│  KESIMPULAN:                                                                │
│  ────────────────────────────────────────────────────────────────          │
│  Inheritance lebih cocok untuk kasus ini karena:                            │
│  1. Kita ingin intuitive API                                                 │
│  2. Hubungan parent-child bersifat "is-a" (Collection "is-a" Sortable)      │
│  3. Tidak perlu flexibility ganti Sorter implementation                      │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Method Access Pattern Comparison

```
┌─────────────────────────────────────────────────────────────────────────────┐
│          METHOD ACCESS: COLLECTION PROPERTY VS DIRECT THIS                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  CURRENT: Via Collection Property                                           │
│  ────────────────────────────────────                                       │
│  class Sorter {                                                             │
│    constructor(public collection: Sortable) {}                              │
│                                                                              │
│    sort(): void {                                                           │
│      // ↓↓↓ Melalui collection property                                     │
│      const { length } = this.collection;                                    │
│                                                                              │
│      for (let j = 0; j < length - i - 1; j++) {                             │
│        // ↓↓↓ Melalui collection property                                    │
│        if (this.collection.compare(j, j + 1)) {                             │
│          // ↓↓↓ Melalui collection property                                  │
│          this.collection.swap(j, j + 1);                                    │
│        }                                                                    │
│      }                                                                      │
│    }                                                                        │
│  }                                                                          │
│                                                                              │
│  Call chain: this → collection → compare/swap/length                        │
│                                                                              │
│  ─────────────────────────────────────────────────────────────────────────   │
│                                                                              │
│  FUTURE: Via Direct this (Inheritance)                                      │
│  ──────────────────────────────────────────                                 │
│  abstract class Sorter {                                                    │
│    sort(): void {                                                           │
│      // ↓↓↓ Langsung ke 'this'                                              │
│      const { length } = this;                                               │
│                                                                              │
│      for (let j = 0; j < length - i - 1; j++) {                             │
│        // ↓↓↓ Langsung ke 'this'                                            │
│        if (this.compare(j, j + 1)) {                                        │
│          // ↓↓↓ Langsung ke 'this'                                          │
│          this.swap(j, j + 1);                                               │
│        }                                                                    │
│      }                                                                      │
│    }                                                                        │
│  }                                                                          │
│                                                                              │
│  Call chain: this → compare/swap/length                                     │
│  (this adalah NumbersCollection/CharactersCollection/LinkedList)            │
│                                                                              │
│  KEY INSIGHT:                                                               │
│  ────────────────────────────────────────────────────────────────          │
│  • Dengan inheritance, 'this' di sort() mengacu ke child class             │
│  • Method compare/swap/length dipanggil langsung di child class             │
│  • Tidak perlu intermediate 'collection' property                           │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Step 1: Memahami Masalah

**Masalah utama:**
```typescript
// Terlalu verbose!
const collection = new NumbersCollection([500, -10, -3, 4]);
const sorter = new Sorter(collection);  // ← Extra step
sorter.sort();
```

**Tujuan:**
```typescript
// Lebih natural!
const collection = new NumbersCollection([500, -10, -3, 4]);
collection.sort();  // ← Direct call
```

### Step 2: Solusi dengan Inheritance

**Konsep inheritance:**
- Parent class (Sorter) berisi algoritma sort
- Child classes (NumbersCollection, CharactersCollection, LinkedList) meng-extend Sorter
- Child classes mewarisi method sort() dari parent
- Setiap child punya implementasi length/compare/swap sendiri

**Analogi:**
> "Bayangkan Sorter sebagai blueprint, dan NumbersCollection sebagai rumah yang dibangun dari blueprint tersebut. Rumah mewarisi semua struktur dari blueprint, tapi punya dekorasi sendiri."

### Step 3: Refactoring Sorter

**Perubahan yang dibutuhkan:**

1. **Hapus constructor dan collection property:**
   ```typescript
   // Before:
   constructor(public collection: Sortable) {}

   // After:
   // Tidak ada constructor!
   ```

2. **Ubah this.collection → this:**
   ```typescript
   // Before:
   const { length } = this.collection;
   if (this.collection.compare(j, j + 1)) {
     this.collection.swap(j, j + 1);
   }

   // After:
   const { length } = this;
   if (this.compare(j, j + 1)) {
     this.swap(j, j + 1);
   }
   ```

3. **Jadikan Sorter sebagai abstract class:**
   ```typescript
   // Before:
   export class Sorter { ... }

   // After:
   export abstract class Sorter { ... }
   ```

**Kenapa abstract?**
- Sorter tidak akan pernah di-instantiate langsung
- Sorter hanya berfungsi sebagai base class
- Child classes harus implementasi compare/swap/length

### Step 4: Update Child Classes

**Pattern untuk setiap child class:**

```typescript
// NumbersCollection
export class NumbersCollection extends Sorter {
  constructor(public data: number[]) {
    super();  // Panggil constructor parent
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

**Key changes:**
1. `extends Sorter` — Mewarisi method sort()
2. `super()` — Panggil constructor parent
3. compare/swap/length — Implementasi spesifik untuk NumbersCollection

### Step 5: Penggunaan Baru

```typescript
// NumbersCollection
const numbersCollection = new NumbersCollection([500, -10, -3, 4]);
numbersCollection.sort();  // ← Method ini diwarisi dari Sorter!
console.log(numbersCollection.data);  // [-10, -3, 4, 500]

// CharactersCollection
const charactersCollection = new CharactersCollection('XaAYb');
charactersCollection.sort();  // ← Method ini diwarisi dari Sorter!
console.log(charactersCollection.data);  // "AabXY"

// LinkedList
const linkedList = new LinkedList();
linkedList.add(500);
linkedList.add(-10);
linkedList.add(-3);
linkedList.add(4);
linkedList.sort();  // ← Method ini diwarisi dari Sorter!
linkedList.print();  // -10, -3, 4, 500
```

## 4. Bedah Kode & Preparation

### Code Structure Comparison

```typescript
// ============================================
// CURRENT: Composition Pattern
// ============================================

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

// NumbersCollection.ts
export class NumbersCollection implements Sortable {
  constructor(public data: number[]) {}

  get length(): number { return this.data.length; }
  compare(leftIndex: number, rightIndex: number): boolean {
    return this.data[leftIndex] > this.data[rightIndex];
  }
  swap(leftIndex: number, rightIndex: number): void { /* ... */ }
}

// Usage
const collection = new NumbersCollection([500, -10, -3, 4]);
const sorter = new Sorter(collection);
sorter.sort();

// ============================================
// FUTURE: Inheritance Pattern
// ============================================

// Sorter.ts
export abstract class Sorter {
  sort(): void {
    const { length } = this;  // ← Langsung ke 'this'
    for (let i = 0; i < length; i++) {
      for (let j = 0; j < length - i - 1; j++) {
        if (this.compare(j, j + 1)) {  // ← Langsung ke 'this'
          this.swap(j, j + 1);        // ← Langsung ke 'this'
        }
      }
    }
  }
}

// NumbersCollection.ts
export class NumbersCollection extends Sorter {
  constructor(public data: number[]) {
    super();  // ← Panggil constructor parent
  }

  get length(): number { return this.data.length; }
  compare(leftIndex: number, rightIndex: number): boolean {
    return this.data[leftIndex] > this.data[rightIndex];
  }
  swap(leftIndex: number, rightIndex: number): void { /* ... */ }
}

// Usage
const collection = new NumbersCollection([500, -10, -3, 4]);
collection.sort();  // ← Langsung sort!
```

### Refactoring Checklist

✅ Paham masalah: API kurang intuitive
✅ Paham solusi: Gunakan inheritance
✅ Paham arsitektur: Sorter sebagai parent, collections sebagai children
✅ Paham refactoring:
  - Hapus constructor dan collection property dari Sorter
  - Ubah this.collection → this
  - Jadikan Sorter sebagai abstract class
  - Child classes extends Sorter
✅ Siap implementasi di video berikutnya

### Key Takeaways

**1. Inheritance untuk Code Reuse:**
- Satu implementasi sort() di parent class
- Semua child classes mewarisi method tersebut
- Tidak ada duplikasi code

**2. From Composition to Inheritance:**
- Composition: Sorter memiliki reference ke collection
- Inheritance: Collection meng-extend Sorter
- Pilih berdasarkan use case (kita pilih inheritance untuk API yang lebih intuitive)

**3. this Context dalam Inheritance:**
- Di sort(), `this` mengacu ke child class
- Method compare/swap/length dipanggil langsung di child
- Tidak perlu intermediate property

**4. Abstract Class:**
- Sorter tidak akan di-instantiate langsung
- Berfungsi sebagai blueprint/template
- Child classes harus implementasi abstract methods

---

**Status Akhir:** Kita siap untuk refactoring! Video berikutnya akan mengubah arsitektur dari composition ke inheritance, membuat API lebih intuitive dengan `collection.sort()` instead of `new Sorter(collection).sort()`.
