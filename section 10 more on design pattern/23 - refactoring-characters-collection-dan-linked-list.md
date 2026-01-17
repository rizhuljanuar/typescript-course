# Refactoring Characters Collection dan Linked List - Menerapkan Abstract Class

## 1. Inti Pembahasan (TL;DR)

Setelah `NumbersCollection` berhasil menggunakan abstract class `Sorter`, kita refactor `CharactersCollection` dan `LinkedList` untuk meng-extend `Sorter` juga. Prosesnya mudah karena kedua class ini sudah memiliki method `compare`, `swap`, dan `length` sesuai dengan abstract method yang didefinisikan. Setelah refactor, kita testing semua collection dan semuanya berjalan dengan baik.

## 2. Visualisasi Konsep (Refactoring Process)

### Tabel: Status Sebelum vs Sesudah Refactoring

| Collection | Sebelum Refactoring | Sesudah Refactoring |
|-----------|--------------------|---------------------|
| **NumbersCollection** | ✅ Sudah extends Sorter | ✅ Tetap extends Sorter |
| **CharactersCollection** | ❌ Belum extends Sorter | ✅ Extend Sorter |
| **LinkedList** | ❌ Belum extends Sorter | ✅ Extend Sorter |
| **Sorter** | ✅ Abstract class | ✅ Abstract class |

### Diagram: Hirarki Inheritance Setelah Refactoring

```
┌─────────────────────────────────────────────────────────────────┐
│                    ABSTRACT CLASS                                │
│                      SORTER                                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  abstract class Sorter {                                         │
│    sort(): void { /* implementation */ }                         │
│    abstract compare(leftIdx: number, rightIdx: number): boolean; │
│    abstract swap(leftIdx: number, rightIdx: number): void;       │
│    abstract length: number;                                       │
│  }                                                               │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
                           ▲           ▲           ▲
                           │           │           │
                           │           │           │
            ┌──────────────┴─────┐     │           │
            │                     │     │           │
            │                     │     │           │
┌─────────────────────┐  ┌──────────────────────┐  ┌──────────────────┐
│ NumbersCollection   │  │ CharactersCollection │  │   LinkedList      │
├─────────────────────┤  ├──────────────────────┤  ├──────────────────┤
│ extends Sorter ✅   │  │ extends Sorter ✅    │  │ extends Sorter ✅ │
├─────────────────────┤  ├──────────────────────┤  ├──────────────────┤
│ compare() ✅        │  │ compare() ✅         │  │ compare() ✅      │
│ swap() ✅           │  │ swap() ✅            │  │ swap() ✅         │
│ length (getter) ✅  │  │ length (getter) ✅   │  │ length (getter) ✅│
│ sort() available ✅ │  │ sort() available ✅  │  │ sort() available ✅│
└─────────────────────┘  └──────────────────────┘  └──────────────────┘
```

### Alur Refactoring Step by Step

```
LANGKAH 1: Characters Collection
┌─────────────────────────────────────────────┐
│ 1. Import Sorter                            │
│    import { Sorter } from './Sorter';       │
│                                             │
│ 2. Tambahkan extends Sorter                 │
│    export class CharactersCollection        │
│      extends Sorter { ... }                 │
│                                             │
│ 3. Tambahkan super() di constructor         │
│    constructor(public data: string) {       │
│      super(); // ← Wajib ditambahkan        │
│    }                                        │
└─────────────────────────────────────────────┘

LANGKAH 2: Linked List
┌─────────────────────────────────────────────┐
│ 1. Import Sorter                            │
│    import { Sorter } from './Sorter';       │
│                                             │
│ 2. Tambahkan extends Sorter                 │
│    export class LinkedList                  │
│      extends Sorter { ... }                 │
│                                             │
│ 3. Tidak perlu super()                      │
│    (LinkedList tidak punya constructor)     │
└─────────────────────────────────────────────┘

LANGKAH 3: Testing
┌─────────────────────────────────────────────┐
│ Test NumbersCollection: [10, 3, -5, 0]      │
│ Result: [-5, 0, 3, 10] ✅                   │
│                                             │
│ Test CharactersCollection: "xaCFbD"         │
│ Result: "CDFabx" ✅                         │
│                                             │
│ Test LinkedList: 500 → 10 → 5 → 200        │
│ Result: 5 → 10 → 200 → 500 ✅               │
└─────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Testing NumbersCollection (Verifikasi)

Sebelum refactor class lain, kita pastikan dulu bahwa `NumbersCollection` sudah berjalan dengan baik:

```typescript
// index.ts
import { NumbersCollection } from './NumbersCollection';

const numbersCollection = new NumbersCollection([10, 3, -5, 0]);
numbersCollection.sort();

console.log(numbersCollection.data);
// Output: [-5, 0, 3, 10]
```

**Yang dicek:**
- ✅ Error di `numbersCollection.sort()` sudah hilang
- ✅ Sorting berjalan dengan benar
- ✅ Hasil sorting sesuai harapan

### Langkah 2: Refactoring CharactersCollection

**Step 2.1: Import Sorter**
```typescript
// charactersCollection.ts
import { Sorter } from './Sorter';

export class CharactersCollection {
  // ...
}
```

**Step 2.2: Extend Sorter**
```typescript
export class CharactersCollection extends Sorter {
  constructor(public data: string) {
    super(); // ← Wajib ditambahkan!
  }

  compare(leftIndex: number, rightIndex: number): boolean {
    return (
      this.data[leftIndex].toLowerCase() > this.data[rightIndex].toLowerCase()
    );
  }

  swap(leftIndex: number, rightIndex: number): void {
    const characters = this.data.split('');

    const temp = characters[leftIndex];
    characters[leftIndex] = characters[rightIndex];
    characters[rightIndex] = temp;

    this.data = characters.join('');
  }

  get length(): number {
    return this.data.length;
  }
}
```

**Penjelasan penting:**
- **Constructor Error:** Saat kita extends class yang punya constructor, kita harus memanggil `super()` di constructor child class
- **super()** memanggil constructor dari parent class (`Sorter`)
- Meskipun `Sorter` tidak punya constructor, TypeScript tetap meminta kita untuk memanggil `super()` karena mungkin parent class punya initialization logic

**Kenapa wajib `super()`:**
```
Child class extends Parent class
├── Child punya constructor? YES → Wajib panggil super()
└── Child punya constructor? NO → Tidak perlu (otomatis)
```

### Langkah 3: Refactoring LinkedList

**Step 3.1: Import Sorter**
```typescript
// linkedList.ts
import { Sorter } from './Sorter';

export class LinkedList {
  // ...
}
```

**Step 3.2: Extend Sorter**
```typescript
export class LinkedList extends Sorter {
  // Tidak ada constructor di LinkedList
  // Jadi tidak perlu menambahkan super()

  add(number: number): void {
    this.node = new Node(number, this.node);
  }

  compare(leftIndex: number, rightIndex: number): boolean {
    if (!this.node) {
      throw new Error('List is empty');
    }

    const leftNode = this.at(leftIndex);
    const rightNode = this.at(rightIndex);

    return leftNode.value > rightNode.value;
  }

  swap(leftIndex: number, rightIndex: number): void {
    const leftNode = this.at(leftIndex);
    const rightNode = this.at(rightIndex);

    const leftHand = leftNode.value;
    leftNode.value = rightNode.value;
    rightNode.value = leftHand;
  }

  get length(): number {
    if (!this.node) {
      return 0;
    }

    let length = 1;
    let node = this.node;

    while (node.next) {
      length++;
      node = node.next;
    }

    return length;
  }
}
```

**Perbedaan dengan CharactersCollection:**
- **LinkedList tidak punya constructor**, jadi tidak perlu memanggil `super()`
- Jika child class tidak mendefinisikan constructor, constructor parent class akan otomatis dipanggil
- Tidak ada error yang muncul karena LinkedList memang tidak punya constructor sejak awal

### Langkah 4: Testing CharactersCollection

**Kode testing:**
```typescript
// index.ts
import { CharactersCollection } from './CharactersCollection';

const charactersCollection = new CharactersCollection('xaCFbD');
charactersCollection.sort();

console.log(charactersCollection.data);
// Output: "CDFabx"
```

**Hasil:**
- ✅ Karakter berhasil di-sort
- ✅ Case insensitive (huruf besar dan kecil dianggap sama)
- ✅ Urutan: C, D, F, a, b, x (berdasarkan lowercase)

### Langkah 5: Testing LinkedList

**Kode testing:**
```typescript
// index.ts
import { LinkedList } from './LinkedList';

const linkedList = new LinkedList();
linkedList.add(500);
linkedList.add(10);
linkedList.add(5);
linkedList.add(200);

// Kode lama (tidak boleh dipakai lagi):
// const sorter = new Sorter(linkedList); ❌ ERROR!
// sorter.sort(); ❌ ERROR!

// Kode baru (cara yang benar):
linkedList.sort(); // ✅ Panggil sort langsung di linkedList

linkedList.print();
// Output: 5 → 10 → 200 → 500
```

**Penting:**
- ❌ **Tidak bisa** membuat `new Sorter()` karena Sorter sudah jadi abstract class
- ✅ **Harus** memanggil `sort()` langsung di instance child class

**Error yang muncul jika mencoba membuat instance Sorter:**
```typescript
const sorter = new Sorter(linkedList);
// ❌ Error: Cannot create an instance of an abstract class
```

### Langkah 6: Verifikasi Semua Collection Bekerja

**Semua collection sekarang:**
1. ✅ Meng-extend `Sorter`
2. ✅ Mengimplementasi semua abstract method (`compare`, `swap`, `length`)
3. ✅ Memiliki method `sort()` yang tersedia dari parent class
4. ✅ Bisa melakukan sorting dengan benar

## 4. Bedah Kode & Error

### Kode Lengkap: CharactersCollection Setelah Refactor

```typescript
// CharactersCollection.ts
import { Sorter } from './Sorter';

export class CharactersCollection extends Sorter {
  constructor(public data: string) {
    super(); // Wajib karena mendefinisikan constructor
  }

  // Implementasi abstract method compare
  compare(leftIndex: number, rightIndex: number): boolean {
    return (
      this.data[leftIndex].toLowerCase() > this.data[rightIndex].toLowerCase()
    );
  }

  // Implementasi abstract method swap
  swap(leftIndex: number, rightIndex: number): void {
    const characters = this.data.split('');

    const leftHand = characters[leftIndex];
    characters[leftIndex] = characters[rightIndex];
    characters[rightIndex] = leftHand;

    this.data = characters.join('');
  }

  // Implementasi abstract property length
  get length(): number {
    return this.data.length;
  }
}
```

### Kode Lengkap: LinkedList Setelah Refactor

```typescript
// LinkedList.ts
import { Sorter } from './Sorter';

export class LinkedList extends Sorter {
  // Tidak ada constructor, jadi tidak perlu super()

  add(number: number): void {
    this.node = new Node(number, this.node);
  }

  // Implementasi abstract method compare
  compare(leftIndex: number, rightIndex: number): boolean {
    if (!this.node) {
      throw new Error('List is empty');
    }

    const leftNode = this.at(leftIndex);
    const rightNode = this.at(rightIndex);

    return leftNode.value > rightNode.value;
  }

  // Implementasi abstract method swap
  swap(leftIndex: number, rightIndex: number): void {
    const leftNode = this.at(leftIndex);
    const rightNode = this.at(rightIndex);

    const leftHand = leftNode.value;
    leftNode.value = rightNode.value;
    rightNode.value = leftHand;
  }

  // Implementasi abstract property length
  get length(): number {
    if (!this.node) {
      return 0;
    }

    let length = 1;
    let node = this.node;

    while (node.next) {
      length++;
      node = node.next;
    }

    return length;
  }

  // Method lain (at, print, dll)
  at(index: number): Node {
    if (!this.node) {
      throw new Error('Index out of bounds');
    }

    let counter = 0;
    let node: Node | null = this.node;

    while (node) {
      if (counter === index) {
        return node;
      }

      counter++;
      node = node.next;
    }

    throw new Error('Index out of bounds');
  }

  print(): void {
    if (!this.node) {
      console.log('List is empty');
      return;
    }

    let node: Node | null = this.node;
    const values: number[] = [];

    while (node) {
      values.push(node.value);
      node = node.next;
    }

    console.log(values.join(' → '));
  }
}
```

### Error: Tidak Bisa Membuat Instance dari Abstract Class

**Kode yang menyebabkan error:**
```typescript
// Cara lama (tidak boleh dipakai lagi)
const linkedList = new LinkedList();
linkedList.add(500);
linkedList.add(10);

const sorter = new Sorter(linkedList); // ❌ ERROR!
sorter.sort(); // ❌ ERROR!
```

**Error message:**
```
❌ Error: Cannot create an instance of an abstract class
```

**Kenapa error:**
- `Sorter` sekarang adalah abstract class
- Abstract class tidak bisa diinstansiasi langsung
- Hanya bisa di-extend oleh child class

**Cara memperbaiki:**
```typescript
// Cara baru (yang benar)
const linkedList = new LinkedList();
linkedList.add(500);
linkedList.add(10);
linkedList.add(5);
linkedList.add(200);

// Panggil sort langsung di linkedList
linkedList.sort(); // ✅ BENAR!

linkedList.print(); // Output: 5 → 10 → 200 → 500
```

### Error: Constructor Tanpa super()

**Kode yang menyebabkan error:**
```typescript
export class CharactersCollection extends Sorter {
  constructor(public data: string) {
    // ❌ ERROR! Lupa memanggil super()
  }
}
```

**Error message:**
```
❌ Error: Constructors for derived classes must contain a 'super' call
```

**Kenapa error:**
- Child class yang mendefinisikan constructor wajib memanggil `super()`
- `super()` memanggil constructor dari parent class
- Ini untuk memastikan parent class diinisialisasi dengan benar

**Cara memperbaiki:**
```typescript
export class CharactersCollection extends Sorter {
  constructor(public data: string) {
    super(); // ✅ BENAR! Memanggil constructor parent
  }
}
```

### Tabel: Aturan Constructor saat Inheritance

| Skenario | Perlu super()? | Penjelasan |
|----------|----------------|------------|
| Child punya constructor, Parent punya constructor | ✅ Ya | Wajib panggil super() |
| Child punya constructor, Parent TIDAK punya constructor | ✅ Ya | Tetap wajib (TypeScript requirement) |
| Child TIDAK punya constructor | ❌ Tidak | Otomatis dipanggil |
| Abstract class sebagai parent | - | Tidak bisa diinstansiasi |

### Perbandingan: Sebelum vs Sesudah Refactoring

| Aspek | Sebelum Refactoring | Sesudah Refactoring |
|-------|--------------------|---------------------|
| **CharactersCollection** | ❌ Punya method sendiri | ✅ Extend Sorter |
| **LinkedList** | ❌ Punya method sendiri | ✅ Extend Sorter |
| **Penggunaan Sorter** | `new Sorter(collection)` | ❌ Tidak bisa (abstract) |
| **Cara sorting** | `sorter.sort()` | `collection.sort()` |
| **Code reuse** | ❌ Duplikasi method sort | ✅ sort() dari parent |
| **Interface** | ✅ Masih ada | ⚠️ Tidak digunakan |

### Poin Penting dari Transkrip

1. **"They already satisfy all these abstract method requirements"**
   - CharactersCollection dan LinkedList sudah punya method compare, swap, length
   - Jadi refactor sangat mudah, tinggal menambahkan `extends Sorter`

2. **"If the child class doesn't define a constructor, we don't have to call super"**
   - LinkedList tidak punya constructor, jadi tidak perlu super()
   - CharactersCollection punya constructor, jadi wajib super()

3. **"Sorter's constructor will be automatically called for us instead"**
   - Jika child tidak punya constructor, parent constructor otomatis dipanggil
   - TypeScript menangani ini secara otomatis

4. **"We are not allowed to create an instance of an abstract class"**
   - `new Sorter()` sekarang menyebabkan error
   - Hanya bisa di-extend, tidak bisa diinstansiasi

5. **"We've gone from a bad implementation to interfaces to abstract classes"**
   - Evolution dari pendekatan yang buruk ke interface ke abstract class
   - Setiap tahap memperbaiki desain kode

6. **"Interface is still super key to TypeScript"**
   - Interface masih sangat penting
   - Membantu memahami apa yang terjadi meskipun pakai abstract class
   - Interface dan abstract class bukan saling menggantikan, melainkan komplementer

### Rangkuman Perjalanan Refactoring

```
PERJALANAN REFACTORING:
═══════════════════════════════════════════════════════════

TAHAP 1: Implementasi Buruk (Bad Implementation)
├── Duplikasi method sort di setiap collection
├── Sulit untuk maintenance
└── Banyak code yang berulang

TAHAP 2: Interface
├── Definisikan interface Sortable
├── Setiap collection mengimplementasi interface
├── Masih perlu class Sorter terpisah
└── Usage: new Sorter(collection)

TAHAP 3: Abstract Class (Solusi Terbaik)
├── Sorter menjadi abstract class
├── Setiap collection extends Sorter
├── Method sort reusable di satu tempat
├── Tidak perlu membuat instance Sorter
└── Usage: collection.sort() langsung

HASIL AKHIR:
✅ Code lebih bersih
✅ Reusable logic
✅ Type safety
✅ Mudah untuk menambah collection baru
```

### Pertanyaan: Interface vs Abstract Class?

**Dari transkrip:**
> "You might be thinking that by using the abstract class, I'm essentially saying, hey, like we don't need to use interfaces because we're going to use this abstract class thing instead"

**Jawaban:**
> "Well, that's really not what I'm saying here. At the end of the day, interfaces are still super key to TypeScript"

**Interface tetap penting karena:**
1. Mendefinisikan kontrak (contract) yang jelas
2. Bisa diimplementasi oleh multiple class (tidak seperti inheritance)
3. Membantu dalam memahami struktur data
4. Bisa digunakan untuk type checking
5. Lebih fleksibel daripada abstract class

**Di video ini:**
- Interface `Sortable` masih ada di kode
- Tapi tidak digunakan secara langsung
- Abstract class `Sorter` menggantikan peran interface
- Namun interface masih berguna untuk dokumentasi dan type safety
