# Evaluasi Pendekatan Buruk

## 1. Inti Pembahasan (TL;DR)

Instruktur mengevaluasi **pendekatan buruk** yang kita gunakan sejauh ini (Union Types + Type Guards) dan menjelaskan mengapa ini bukan solusi yang baik. Masalah utama: **Setiap kali ingin menambah tipe data baru yang bisa di-sort, kita harus memodifikasi class Sorter** dan menambah if-else statement baru. Ini melanggar prinsip **Open/Closed Principle** (seharusnya open for extension, closed for modification). Jika ada 50 tipe data yang berbeda, kita akan memiliki 50 nested if statements yang semuanya melakukan hal yang mirip. Di video berikutnya, kita akan mulai membuat solusi yang BAIK menggunakan pendekatan yang lebih proper.

## 2. Visualisasi Konsep (Masalah dengan Pendekatan Buruk)

### 📊 Skala Masalah: Pendekatan Buruk vs Pendekatan Baik

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│              PENDekatan BURUK: UNION TYPE + TYPE GUARDS                         │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  class Sorter {                                                                  │
│    collection: number[] | string | LinkedList | ... | AnotherType;             │
│                                                                                  │
│    sort(): void {                                                                │
│      for (let i = 0; i < length; i++) {                                          │
│        for (let j = 0; j < length - 1 - i; j++) {                                │
│                                                                                  │
│          ┌─────────────────────────────────────────────────────────────────┐   │
│          │  IF STATEMENT HELL:                                             │   │
│          │                                                                  │   │
│          │  if (Array.isArray(collection)) {                               │   │
│          │    // Logic untuk array                                         │   │
│          │  }                                                               │   │
│          │  else if (typeof collection === 'string') {                      │   │
│          │    // Logic untuk string                                        │   │
│          │  }                                                               │   │
│          │  else if (collection instanceof LinkedList) {                    │   │
│          │    // Logic untuk linked list                                    │   │
│          │  }                                                               │   │
│          │  else if (collection instanceof AnotherType) {                   │   │
│          │    // Logic untuk another type                                  │   │
│          │  }                                                               │   │
│          │  ...                                                              │   │
│          │  else if (collection instanceof Type50) {                        │   │
│          │    // Logic untuk type ke-50                                    │   │
│          │  }                                                               │   │
│          └─────────────────────────────────────────────────────────────────┘   │
│        }                                                                         │
│      }                                                                           │
│    }                                                                             │
│  }                                                                               │
│                                                                                  │
│  ❌ PROBLEMA:                                                                    │
│  • Setiap tambah tipe baru = MODIFY class Sorter                                │
│  • Banyak nested if-else (tidak scalable)                                       │
│  • Duplication of logic                                                         │
│  • Sulit untuk maintain                                                         │
│  • Melanggar Open/Closed Principle                                              │
└─────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────┐
│              PENDekatan BAIK: INTERFACE + POLYMORPHISM (Coming Soon)            │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  interface Sortable {                                                            │
│    compare(leftIndex: number, rightIndex: number): boolean;                     │
│    swap(leftIndex: number, rightIndex: number): void;                           │
│    get length(): number;                                                         │
│  }                                                                               │
│                                                                                  │
│  class NumbersCollection implements Sortable { ... }                             │
│  class StringCollection implements Sortable { ... }                              │
│  class LinkedListCollection implements Sortable { ... }                          │
│                                                                                  │
│  class Sorter {                                                                  │
│    constructor(public collection: Sortable) {}                                   │
│                                                                                  │
│    sort(): void {                                                                │
│      // Satu logic untuk SEMUA tipe!                                            │
│      for (let i = 0; i < collection.length; i++) {                               │
│        for (let j = 0; j < collection.length - 1 - i; j++) {                     │
│          if (collection.compare(j, j + 1)) {                                    │
│            collection.swap(j, j + 1);                                           │
│          }                                                                       │
│        }                                                                         │
│      }                                                                           │
│    }                                                                             │
│  }                                                                               │
│                                                                                  │
│  ✅ KELEBIHAN:                                                                   │
│  • Tambah tipe baru = BUAT class baru (tanpa modify Sorter)                     │
│  • Single Responsibility: Sorter tidak perlu tahu detail tiap tipe              │
│  • Open/Closed Principle: Open for extension, closed for modification          │
│  • Mudah di-maintain dan di-extend                                              │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 🔄 Visualisasi Masalah Skalabilitas

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                    SKALA MASALAH: SEIRING WAKTU                                  │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  AWAL (2 Tipe Data):                                                             │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  class Sorter {                                                          │   │
│  │    collection: number[] | string;                                       │   │
│  │                                                                          │   │
│  │    sort() {                                                              │   │
│  │      if (Array.isArray(collection)) { /* array logic */ }               │   │
│  │      else if (typeof collection === 'string') { /* string logic */ }     │   │
│  │    }                                                                     │   │
│  │  }                                                                       │   │
│  │                                                                          │   │
│  │  Status: ✅ Masih manageable                                            │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
│  6 BULAN KEMUDIAN (5 Tipe Data):                                                 │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  class Sorter {                                                          │   │
│  │    collection: number[] | string | LinkedList |                        │   │
│  │                 Set | Map;                                              │   │
│  │                                                                          │   │
│  │    sort() {                                                              │   │
│  │      if (Array.isArray(collection)) { /* array logic */ }               │   │
│  │      else if (typeof collection === 'string') { /* string logic */ }     │   │
│  │      else if (collection instanceof LinkedList) { /* LL logic */ }       │   │
│  │      else if (collection instanceof Set) { /* set logic */ }             │   │
│  │      else if (collection instanceof Map) { /* map logic */ }             │   │
│  │    }                                                                     │   │
│  │  }                                                                       │   │
│  │                                                                          │   │
│  │  Status: ⚠️ Mulai rumit, 5 nested if-else                               │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
│  1 TAHUN KEMUDIAN (50 Tipe Data):                                                │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  class Sorter {                                                          │   │
│  │    collection: Type1 | Type2 | Type3 | ... | Type50;                    │   │
│  │                                                                          │   │
│  │    sort() {                                                              │   │
│  │      if (collection instanceof Type1) { /* logic 1 */ }                 │   │
│  │      else if (collection instanceof Type2) { /* logic 2 */ }            │   │
│  │      else if (collection instanceof Type3) { /* logic 3 */ }            │   │
│  │      ...                                                                 │   │
│  │      else if (collection instanceof Type50) { /* logic 50 */ }          │   │
│  │    }                                                                     │   │
│  │  }                                                                       │   │
│  │                                                                          │   │
│  │  Status: ❌ IMPOSSIBLE TO MAINTAIN!                                     │   │
│  │  • 50 nested if-else statements                                         │   │
│  │  • Ribuan baris kode dalam satu method                                  │   │
│  │  • Sulit untuk debug                                                    │   │
│  │  • Setiap modifikasi berisiko break sesuatu                             │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### 🎌 **Recap: Pendekatan Buruk yang Kita Gunakan**

Instruktur mereview kode "buruk" yang kita tulis:

```typescript
class Sorter {
  constructor(public collection: number[] | string) {}

  sort(): void {
    const { length } = this.collection;

    for (let i = 0; i < length; i++) {
      for (let j = 0; j < length - 1 - i; j++) {

        // TYPE GUARD 1: Array
        if (Array.isArray(this.collection)) {
          // Logic untuk array numbers
          if (this.collection[j] > this.collection[j + 1]) {
            const leftHand = this.collection[j];
            this.collection[j] = this.collection[j + 1];
            this.collection[j + 1] = leftHand;
          }
        }

        // TYPE GUARD 2: String
        else if (typeof this.collection === 'string') {
          // Logic untuk string (TODO)
        }
      }
    }
  }
}
```

### 📌 **Masalah Utama: Modification Setiap Kali Ada Tipe Baru**

Instruktur menjelaskan:
> "If we ever want to add in some additional things to be sorted here, we would have to go back over to our class sorter and add them into this union."

**Contoh: Menambah Linked List**

```typescript
// SEBELUM: Hanya array dan string
class Sorter {
  constructor(public collection: number[] | string) {}
  // ...
}

// SESUDAH: Harus modify untuk tambah linked list
class Sorter {
  constructor(
    public collection: number[] | string | LinkedList  // ← MODIFY HERE!
  ) {}

  sort(): void {
    // ...
    if (Array.isArray(this.collection)) {
      // Logic array
    }
    else if (typeof this.collection === 'string') {
      // Logic string
    }
    else if (this.collection instanceof LinkedList) {  // ← ADD THIS!
      // Logic linked list
    }
  }
}
```

**Masalahnya:**
- Setiap tambah tipe = **MODIFY** class Sorter
- Modify existing code = **risk** membreak sesuatu
- Harus re-test seluruh Sorter class setiap kali modify

### 📌 **Masalah Skalabilitas: 50 Tipe Data**

Instruktur memberikan contoh ekstrim:
> "If we eventually end up with like 50 different types of things that were supposed to be sortable, well, then all of a sudden we're going to have 50 nested if statements inside of here."

**Visualisasi:**

```typescript
class Sorter {
  constructor(
    public collection:
      Type1 | Type2 | Type3 | Type4 | Type5 |
      Type6 | Type7 | Type8 | Type9 | Type10 |
      /* ... */ |
      Type49 | Type50  // ← Union type menjadi sangat panjang!
  ) {}

  sort(): void {
    for (let i = 0; i < this.collection.length; i++) {
      for (let j = 0; j < this.collection.length - 1 - i; j++) {

        // 50 NESTED IF STATEMENTS!
        if (this.collection instanceof Type1) {
          // Logic Type1
        }
        else if (this.collection instanceof Type2) {
          // Logic Type2
        }
        else if (this.collection instanceof Type3) {
          // Logic Type3
        }
        // ... 47 more if-else statements ...
        else if (this.collection instanceof Type50) {
          // Logic Type50
        }
      }
    }
  }
}
```

**Akibatnya:**
- ❌ **Method sort() menjadi sangat panjang** (ratusan baris)
- ❌ **Sulit untuk dibaca dan dipahami**
- ❌ **Sulit untuk debug**
- ❌ **Performance menurun** (harus cek 50 conditions setiap iterasi)
- ❌ **Risk of bugs** tinggi

### 📌 **Masalah: Duplication of Logic**

Instruktur menunjukkan bahwa banyak tipe mungkin melakukan hal yang sama:

```typescript
sort(): void {
  // ...

  if (this.collection instanceof Type1) {
    // Loop logic: SAMA
    for (let i = 0; i < length; i++) {
      for (let j = 0; j < length - 1 - i; j++) {

        // Comparison logic: MIRIP (hanya beda implementasi)
        if (comparisonType1) {
          // Swap logic: MIRIP (hanya beda implementasi)
          swapType1();
        }
      }
    }
  }
  else if (this.collection instanceof Type2) {
    // Loop logic: SAMA
    for (let i = 0; i < length; i++) {
      for (let j = 0; j < length - 1 - i; j++) {

        // Comparison logic: MIRIP
        if (comparisonType2) {
          // Swap logic: MIRIP
          swapType2();
        }
      }
    }
  }
  // ... dan seterusnya untuk 48 tipe lagi
}
```

**Masalah:**
- Loop logic **di-duplikasi** 50 kali
- Hanya comparison dan swap logic yang berbeda
- Melanggar prinsip **DRY** (Don't Repeat Yourself)

### 📌 **Masalah: Melanggar Open/Closed Principle**

Instruktur menyiratkan pelanggaran prinsip SOLID:

**Open/Closed Principle:**
> Software entities should be **open for extension, but closed for modification**

**Pendekatan Buruk:**
```typescript
// TIDAK mengikuti Open/Closed Principle
class Sorter {
  // Setiap kali ada tipe baru, harus MODIFY class ini
  // CLOSED untuk extension, OPEN untuk modification ❌
}
```

**Seharusnya:**
```typescript
// Mengikuti Open/Closed Principle
class Sorter {
  // Bisa tambah tipe baru dengan membuat class baru
  // TANPA modify Sorter
  // OPEN untuk extension, CLOSED untuk modification ✅
}
```

### 📌 **Perbandingan: Pendekatan Buruk vs Baik**

| Aspek | Pendekatan Buruk (Union + Guards) | Pendekatan Baik (Interface) |
|-------|-----------------------------------|------------------------------|
| **Tambah Tipe Baru** | Modify class Sorter | Buat class baru (tanpa modify Sorter) |
| **Jumlah If-Else** | Bertambah seiring tipe data | Tetap 1 (tidak ada if-else) |
| **Duplication** | Loop logic di-duplikasi | Loop logic ditulis sekali |
| **Readability** | Menurun drastis seiring waktu | Tetap bersih dan jelas |
| **Maintainability** | Sulit (harus edit file yang sama) | Mudah (setiap tipe di file terpisah) |
| **Testing** | Harus re-test seluruh Sorter | Test class baru tanpa affect Sorter |
| **SOLID Principles** | Melanggar Open/Closed | Mengikuti SOLID |
| **Scalability** | Tidak scalable | Sangat scalable |

### 📌 **Masalah Praktis: Developer Experience**

**Scenario:** Tim developer dengan 5 orang

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│           DEVELOPER EXPERIENCE: PENDekatan BURUK                                 │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  Hari 1: Developer A membuat Sorter dengan array dan string                       │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  class Sorter {                                                          │   │
│  │    collection: number[] | string;                                       │   │
│  │    sort() { /* 2 if-else statements */ }                                │   │
│  │  }                                                                       │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
│  Hari 7: Developer B ingin tambah linked list                                     │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  Developer B harus:                                                    │   │
│  │  1. Membuka file Sorter milik Developer A                              │   │
│  │  2. Mengerti logic yang sudah ada                                      │   │
│  │  3. Modify union type                                                  │   │
│  │  4. Tambah if-else untuk linked list                                   │   │
│  │  5. Risk membreak logic array dan string                               │   │
│  │  6. Re-test seluruh Sorter                                             │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
│  Hari 30: Developer C ingin tambah Set                                           │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  Developer C harus:                                                    │   │
│  │  1. Membuka file Sorter (sekarang sudah rumit)                          │   │
│  │  2. Mengerti logic array, string, linked list                          │   │
│  │  3. Modify union type lagi                                            │   │
│  │  4. Tambah if-else untuk Set                                           │   │
│  │  5. Risk membreak 3 logic yang sudah ada                               │   │
│  │  6. Re-test seluruh Sorter lagi                                        │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
│  Hasil Akhir:                                                                     │
│  • Sorter menjadi bottleneck                                                    │
│  • Setiap developer harus mengerti semua logic sebelumnya                        │
│  • Konflik sering terjadi saat multiple developer modify file yang sama          │
│  • Risk bugs meningkat seiring bertambahnya tipe data                           │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## 4. Bedah Kode & Error

### 📝 **Kode Pendekatan Buruk (Versi Lengkap)**

```typescript
// File: src/index.ts

class LinkedList {
  // Linked class (placeholder)
}

class Sorter {
  // Union type bertambah seiring waktu
  constructor(
    public collection: number[] | string | LinkedList
  ) {}

  sort(): void {
    const { length } = this.collection;

    for (let i = 0; i < length; i++) {
      for (let j = 0; j < length - 1 - i; j++) {

        // TYPE GUARD 1: Array
        if (Array.isArray(this.collection)) {
          // Logic untuk array numbers
          if (this.collection[j] > this.collection[j + 1]) {
            const leftHand = this.collection[j];
            this.collection[j] = this.collection[j + 1];
            this.collection[j + 1] = leftHand;
          }
        }

        // TYPE GUARD 2: String
        else if (typeof this.collection === 'string') {
          // Logic untuk string
          // TODO: Implement comparison & swap untuk string
        }

        // TYPE GUARD 3: LinkedList
        else if (this.collection instanceof LinkedList) {
          // Logic untuk linked list
          // TODO: Implement comparison & swap untuk linked list
        }
      }
    }
  }
}

// Usage
const sorter1 = new Sorter([10, 3, -5, 0]);
sorter1.sort();

const sorter2 = new Sorter("Xaa");
sorter2.sort();

const sorter3 = new Sorter(new LinkedList());
sorter3.sort();
```

### 📝 **Demonstrasi Masalah Skalabilitas**

```typescript
// Versi 1: 2 tipe data (manageable)
class SorterV1 {
  constructor(public collection: number[] | string) {}

  sort(): void {
    // ... logic dengan 2 if-else
  }
}

// Versi 2: 5 tipe data (mulai rumit)
class SorterV2 {
  constructor(
    public collection: number[] | string | LinkedList | Set | Map
  ) {}

  sort(): void {
    // ... logic dengan 5 if-else
    // Method jadi lebih panjang
  }
}

// Versi 3: 50 tipe data (nightmare!)
class SorterV3 {
  constructor(
    public collection:
      Type1 | Type2 | Type3 | /* ... */ | Type50
  ) {}

  sort(): void {
    // ... logic dengan 50 if-else
    // Method bisa ratusan baris
    // Impossible to maintain
  }
}
```

### 📝 **Contoh Praktis: Menambah Tipe Baru**

```typescript
// SCENARIO: Client meminta fitur untuk sort Set

// ❌ PENDekatan BURUK:
// 1. Buka file Sorter
// 2. Modify union type
class Sorter {
  constructor(
    public collection: number[] | string | LinkedList | Set  // ← ADD Set
  ) {}

  sort(): void {
    // ...
    if (Array.isArray(this.collection)) {
      // array logic
    }
    else if (typeof this.collection === 'string') {
      // string logic
    }
    else if (this.collection instanceof LinkedList) {
      // linked list logic
    }
    else if (this.collection instanceof Set) {  // ← ADD THIS
      // set logic
    }
  }
}

// Problem:
// - Harus modify existing code
// - Risk break existing logic
// - Harus re-test semuanya
// - File Sorter jadi semakin panjang

// ✅ PENDekatan BAIK (akan datang):
// 1. Buat file baru: SetCollection.ts
// 2. Buat class SetCollection yang implements Sortable
// 3. Sorter TIDAK perlu di-modify!
// 4. Test SetCollection tanpa affect Sorter
```

### 🔴 **Masalah & Konsekuensi**

| Masalah | Konsekuensi | Tingkat Keparahan |
|---------|-------------|-------------------|
| Modification setiap tambah tipe | Risk membreak existing code | 🔴 Tinggi |
| Banyak nested if-else | Kode sulit dibaca | 🟡 Sedang |
| Duplication of loop logic | Sulit maintain | 🟡 Sedang |
| Single file untuk semua tipe | Merge conflicts | 🟡 Sedang |
| Tidak scalable | Must rewrite di masa depan | 🔴 Tinggi |
| Melanggar SOLID principles | Code quality menurun | 🔴 Tinggi |

### 🔴 **Anti-Pattern: God Object**

Instruktur tanpa menyebutkan namanya mendemonstrasikan **God Object anti-pattern**:

```typescript
// ANTI-PATTERN: God Object
class Sorter {
  // Class ini melakukan TERLALU BANYAK hal:
  // 1. Sorting logic
  // 2. Knowledge tentang array
  // 3. Knowledge tentang string
  // 4. Knowledge tentang linked list
  // 5. Knowledge tentang set
  // 6. Knowledge tentang map
  // ... dan seterusnya

  collection: EveryPossibleType[];

  sort(): void {
    // Ratusan baris kode
    // Puluhan if-else statements
    // Semua logic dalam satu tempat
  }
}
```

**Konsekuensi God Object:**
- ❌ Class menjadi sangat besar
- ❌ Sulit untuk di-test
- ❌ Sulit untuk di-debug
- ❌ Sulit untuk di-maintain
- ❌ Setiap change berdampak ke seluruh class

### 💡 **Prinsip yang Akan Diterapkan (Coming Soon)**

Instruktur mengarahkan ke solusi yang lebih baik:

**1. Single Responsibility Principle (SRP)**
```typescript
// Setiap class hanya punya SATU tanggung jawab
class NumbersCollection { /* hanya handle numbers */ }
class StringCollection { /* hanya handle strings */ }
class LinkedListCollection { /* hanya handle linked lists */ }
```

**2. Open/Closed Principle (OCP)**
```typescript
// Sorter tertutup untuk modification
// Tapi terbuka untuk extension
class Sorter {
  constructor(public collection: Sortable) {}
  // Tidak perlu modify saat ada tipe baru!
}
```

**3. Dependency Inversion Principle (DIP)**
```typescript
// Sorter bergantung pada abstraksi (Interface)
// Bukan concrete implementation (number[], string, dll)
interface Sortable {
  compare(leftIndex: number, rightIndex: number): boolean;
  swap(leftIndex: number, rightIndex: number): void;
}
```

**4. Polymorphism**
```typescript
// Satu method bisa bekerja dengan berbagai tipe
class Sorter {
  sort(): void {
    // Logic sama untuk SEMUA tipe!
    if (this.collection.compare(j, j + 1)) {
      this.collection.swap(j, j + 1);
    }
  }
}
```

### 💡 **Tips Menghindari Pendekatan Buruk**

**1. Recognize the Smell:**
- Banyak if-else/switch statements
- Modify existing code saat tambah fitur
- Class/method menjadi sangat panjang
- Duplication of logic

**2. Ask Questions:**
- "Apakah saya harus modify kode yang sudah ada untuk tambah fitur?"
- "Apakah class ini bertanggung jawab atas terlalu banyak hal?"
- "Apakah kode ini scalable ke masa depan?"

**3. Apply Design Patterns:**
- Use Interface untuk abstraksi
- Use Polymorphism untuk menghindari conditionals
- Use Composition over Inheritance
- Follow SOLID principles

**4. Refactor Early:**
- Jangan tunggu sampai 50 tipe data
- Refactor saat melihat smell
- Better to refactor now than rewrite later

---

**📌 Status:** Kita sekarang mengerti sepenuhnya kenapa pendekatan Union Types + Type Guards adalah BURUK! Ini menyelesaikan masalah jangka pendek tapi menciptakan masalah jangka panjang yang lebih besar.

**🎯 Konsep Kunci yang Dipelajari:**
- **Scalability Problem** → Pendekatan buruk tidak scalable
- **Modification Problem** → Harus modify existing code untuk setiap tipe baru
- **Duplication Problem** → Loop logic di-duplikasi untuk setiap tipe
- **Maintainability Problem** → Semakin banyak tipe, semakin sulit maintain
- **Open/Closed Principle** → Seharusnya open for extension, closed for modification
- **God Object Anti-Pattern** → Class yang melakukan terlalu banyak hal

**🚀 Langkah Berikutnya!** Di video berikutnya, kita akan mulai membuat **SOLUSI YANG BAIK** menggunakan **Interface** dan **Polymorphism**! Ini akan mengubah cara kita menulis kode menjadi jauh lebih maintainable dan scalable. Get ready for the good stuff! 🎉
