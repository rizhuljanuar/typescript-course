# Implementasi CharactersCollection untuk Sorting String

## 1. Inti Pembahasan (TL;DR)

Kita membuat **CharactersCollection** class yang mengimplementasikan Sortable interface untuk mengurutkan **string**. Implementasi ini menunjukkan kekuatan interface: kita tidak perlu tahu algoritma sorting sama sekali, hanya perlu mengimplementasikan 3 hal: `length`, `compare()`, dan `swap()`. String di-sort secara case-insensitive dengan mengubah ke lowercase sebelum dibandingkan.

## 2. Visualisasi Konsep (CharactersCollection)

### Struktur CharactersCollection

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    CHARACTERS COLLECTION CLASS                          │
│  (Mengimplementasi Sortable untuk sorting string)                        │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Properties:                                                            │
│  ───────────                                                            │
│  data: string  ← String yang akan di-sort                              │
│                                                                         │
│  Getter (implements Sortable.length):                                  │
│  ─────────────────────────────────────────────────────────────────────  │
│  get length(): number                                                   │
│    → return this.data.length  // Panjang string                        │
│                                                                         │
│  Methods (implements Sortable):                                        │
│  ─────────────────────────────────────────────────────────────────────  │
│  compare(leftIndex: number, rightIndex: number): boolean               │
│    → Bandingkan 2 karakter dengan case-insensitive comparison           │
│    → return this.data[leftIndex].toLowerCase() >                       │
│              this.data[rightIndex].toLowerCase()                       │
│                                                                         │
│  swap(leftIndex: number, rightIndex: number): void                     │
│    → Split string → array → swap → join back to string                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Visualisasi Sorting Process pada String

```
┌─────────────────────────────────────────────────────────────────────────┐
│               CONTOH SORTING STRING DENGAN BUBBLE SORT                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  INPUT:  "XaAYb"                                                        │
│  ─────────────────                                                      │
│  Position:  0 1 2 3 4                                                   │
│  Character: X a A Y b                                                   │
│                                                                         │
│  Tujuan: Sort secara case-insensitive → "AabXY"                         │
│  (Huruf kapital dan kecil dianggap sama untuk comparison)              │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  PROSES BUBBLE SORT:                                                    │
│  ───────────────────                                                    │
│                                                                         │
│  Pass 1:                                                                │
│  ───────                                                                │
│  Pair 0-1: "X" vs "a"                                                   │
│    toLowerCase() → "x" vs "a"                                          │
│    "x" > "a" → TRUE → SWAP!                                            │
│    Result: "aXAYb"                                                      │
│                                                                         │
│  Pair 1-2: "X" vs "A"                                                   │
│    toLowerCase() → "x" vs "a"                                          │
│    "x" > "a" → TRUE → SWAP!                                            │
│    Result: "aAXYb"                                                      │
│                                                                         │
│  Pair 2-3: "X" vs "Y"                                                   │
│    toLowerCase() → "x" vs "y"                                          │
│    "x" > "y" → FALSE → Tidak swap                                      │
│    Result: "aAXYb"                                                      │
│                                                                         │
│  Pair 3-4: "Y" vs "b"                                                   │
│    toLowerCase() → "y" vs "b"                                          │
│    "y" > "b" → TRUE → SWAP!                                            │
│    Result: "aAXbY"                                                      │
│                                                                         │
│  Pass 2: (lanjut sampai tidak ada swap)                                 │
│  ───────                                                                │
│  ...                                                                    │
│                                                                         │
│  FINAL RESULT: "AabXY"                                                  │
│  ✅ Tidak ada error karakter kapital di posisi salah                   │
└─────────────────────────────────────────────────────────────────────────┘
```

### Visualisasi Swap Logic untuk String

```
┌─────────────────────────────────────────────────────────────────────────┐
│            SWAP MECHANISM UNTUK STRING (immutable)                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  PROBLEM: String di JavaScript adalah IMMUTABLE                        │
│  ───────────────────────────────────────────────────────────────────   │
│  ❌ Tidak bisa langsung: this.data[0] = 'a'                             │
│  ❌ Tidak bisa langsung: this.data[0] = this.data[1]                   │
│                                                                         │
│  SOLUTION: Split → Swap → Join                                         │
│  ───────────────────────────────────────────────────────────────────   │
│                                                                         │
│  CONTOH: Swap posisi 0 dan 1 pada "Xa"                                 │
│  ───────────────────────────────────────────────────────────────────   │
│                                                                         │
│  Step 1: SPLIT string ke array of characters                           │
│  ───────────────────────────────────────────────────────────────────   │
│  const characters = this.data.split('');                                │
│                                                                          │
│  "Xa" → ['X', 'a']                                                      │
│   0     1                                                              │
│                                                                         │
│  Step 2: SWAP elements dalam array (array adalah mutable)              │
│  ───────────────────────────────────────────────────────────────────   │
│  const leftHand = characters[leftIndex];      // leftHand = 'X'        │
│  characters[leftIndex] = characters[rightIndex];  // ['a', 'a']        │
│  characters[rightIndex] = leftHand;             // ['a', 'X']          │
│                                                                         │
│  ['X', 'a'] → ['a', 'X']                                               │
│                                                                         │
│  Step 3: JOIN array kembali ke string                                   │
│  ───────────────────────────────────────────────────────────────────   │
│  this.data = characters.join('');                                       │
│                                                                         │
│  ['a', 'X'] → "aX"                                                      │
│                                                                         │
│  HASIL: Swap berhasil!                                                  │
└─────────────────────────────────────────────────────────────────────────┘
```

### Perbandingan: NumbersCollection vs CharactersCollection

| Aspect | NumbersCollection | CharactersCollection |
|--------|------------------|---------------------|
| **Data Type** | `number[]` | `string` |
| **length** | `return this.data.length` | `return this.data.length` (sama) |
| **compare()** | `this.data[left] > this.data[right]` | `this.data[left].toLowerCase() > this.data[right].toLowerCase()` |
| **swap()** | Langsung swap dalam array | Split → swap → join |
| **Complexity** | Sederhana | Lebih kompleks (karena string immutable) |
| **Case Handling** | Tidak relevan | Case-insensitive |

### Power of Interface Visualization

```
┌─────────────────────────────────────────────────────────────────────────┐
│              POWER OF INTERFACE: BAGAIMANA KITA MENANGANI SORTING       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  TANPA INTERFACE (Pendekatan Lama):                                     │
│  ───────────────────────────────────────────────────────────────────   │
│  🔴 Masalah:                                                             │
│  - Harus menulis ulang algoritma bubble sort untuk setiap tipe data    │
│  - Harus menghafal nested for loops                                     │
│  - Mudah membuat typo di algoritma                                      │
│  - Sulit menambah tipe data baru                                        │
│                                                                         │
│  DENGAN INTERFACE (Pendekatan Baru):                                    │
│  ───────────────────────────────────────────────────────────────────   │
│  🟢 Solusi:                                                             │
│  - Algoritma bubble sort TULIS SEKALI, PAKAI BERKALI-KALI              │
│  - Tidak perlu hafal for loops                                          │
│  - Untuk menambah tipe data baru, cukup:                                │
│    1. Buat class baru                                                   │
│    2. Implementasi length (getter)                                      │
│    3. Implementasi compare()                                            │
│    4. Implementasi swap()                                               │
│  - Selesai!                                                            │
│                                                                         │
│  CONTOH: Menambah support untuk sorting string                          │
│  ───────────────────────────────────────────────────────────────────   │
│  ✅ Tidak perlu sentuh Sorter class                                     │
│  ✅ Tidak perlu paham bubble sort                                       │
│  ✅ Cukup implementasi 3 method sederhana                               │
│                                                                         │
│  BUKTI:                                                                 │
│  Instruktur bilang: "Jika engineer diminta tambah support sorting     │
│   untuk data structure baru, mereka bisa dengan mudah implementasi     │
│   compare dan swap tanpa perlu lookup dokumentasi sorting algorithm!"  │
└─────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Step 1: Membuat File CharactersCollection.ts

**Konsep:** Membuat class baru yang akan mengimplementasikan Sortable interface untuk sorting string.

```typescript
// CharactersCollection.ts

export class CharactersCollection {
  // Property untuk menampung string
  constructor(public data: string) {}
}
```

**Penjelasan:**
- Constructor shorthand dengan `public` modifier
- `data` bertipe `string` (bukan `number[]` seperti NumbersCollection)

### Step 2: Implementasi Getter length()

**Konsep:** Mengembalikan panjang string.

```typescript
get length(): number {
  return this.data.length;
}
```

**Penjelasan:**
- Sama persis dengan NumbersCollection
- Diakses seperti property: `collection.length`
- Mengembalikan jumlah karakter dalam string

### Step 3: Implementasi compare() dengan Case-Insensitive Comparison

**Konsep Kunci:** String comparison di JavaScript menggunakan **character code**, bukan alphabetical order yang kita harapkan.

**Masalah yang perlu dipecahkan:**
```javascript
// Problematic comparison:
'X' > 'a'  // TRUE! (karena character code 'X' = 88, 'a' = 97)

// Tapi kita ingin case-insensitive:
'x' > 'a'  // FALSE (karena kita lowercase dulu)
```

**Solusi:**
```typescript
compare(leftIndex: number, rightIndex: number): boolean {
  // Lowercase keduanya sebelum compare
  return (
    this.data[leftIndex].toLowerCase() > this.data[rightIndex].toLowerCase()
  );
}
```

**Penjelasan detail:**
1. `this.data[leftIndex]` → Mengambil karakter di posisi leftIndex (return single character string)
2. `.toLowerCase()` → Mengubah ke lowercase (misal: 'X' → 'x')
3. Dilakukan untuk BOTH sides (kiri dan kanan)
4. Hasilnya: comparison yang case-insensitive dan adil

**Contoh concrete:**
```typescript
// String: "Xa"
// compare(0, 1) dipanggil

this.data[0]  // 'X'
this.data[0].toLowerCase()  // 'x'

this.data[1]  // 'a'
this.data[1].toLowerCase()  // 'a'

// Comparison:
'x' > 'a'  // TRUE → perlu swap

// Setelah swap: "aX"
```

### Step 4: Implementasi swap() dengan Split-Swap-Join Pattern

**Konsep Kunci:** String di JavaScript adalah **immutable**, jadi tidak bisa langsung modifikasi karakter.

**Pattern yang digunakan:**
```
STRING → split() → ARRAY → swap → join() → STRING
```

**Implementasi lengkap:**
```typescript
swap(leftIndex: number, rightIndex: number): void {
  // Step 1: Split string menjadi array of characters
  const characters = this.data.split('');

  // Step 2: Swap elements dalam array (array adalah mutable)
  const leftHand = characters[leftIndex];
  characters[leftIndex] = characters[rightIndex];
  characters[rightIndex] = leftHand;

  // Step 3: Join array kembali menjadi string
  this.data = characters.join('');
}
```

**Penjelasan step-by-step:**

**Step 1: Split**
```typescript
const characters = this.data.split('');
```
- `split('')` memecah string menjadi array berdasarkan empty string
- Contoh: `"XaAYb".split('')` → `['X', 'a', 'A', 'Y', 'b']`
- Type: `string[]` (array of single character strings)

**Step 2: Swap dalam array**
```typescript
const leftHand = characters[leftIndex];
characters[leftIndex] = characters[rightIndex];
characters[rightIndex] = leftHand;
```
- Logic sama persis dengan NumbersCollection
- Array adalah mutable, jadi bisa langsung modifikasi
- Contoh: `['X', 'a']` → swap(0, 1) → `['a', 'X']`

**Step 3: Join**
```typescript
this.data = characters.join('');
```
- `join('')` menggabungkan array menjadi string dengan separator empty string
- Contoh: `['a', 'X', 'A', 'Y', 'b'].join('')` → `"aAXYb"`
- Update property `data` dengan string yang sudah di-swap

**Kenapa tidak pakai slice()?**
Instruktur menyebutkan alternatif menggunakan `slice()` method, tapi:
- Terlalu complicated dan overkill untuk use case ini
- Split-swap-join lebih straightforward dan mudah dipahami

### Step 5: Testing CharactersCollection

**Setup testing:**
```typescript
// index-notes.ts

import { Sorter } from './Sorter';
import { CharactersCollection } from './CharactersCollection';

// Create instance dengan string yang ada huruf kapital
const charactersCollection = new CharactersCollection('XaAYb');

// Pass ke Sorter
const sorter = new Sorter(charactersCollection);

// Jalankan sorting
sorter.sort();

// Output hasil
console.log(charactersCollection.data);  // Output: "AabXY"
```

**Verifikasi:**
- ✅ String ter-sort secara alfabetis
- ✅ Case-insensitive: 'X' dan 'x' dianggap sama
- ✅ Huruf kapital 'X' tidak lagi "nyangkut" di awal

### Power of Interface dalam Action

**Poin penting dari instruktur:**

> "Jika diminta menulis sorting algorithm dari scratch, kebanyakan engineer perlu lookup dokumentasi. TAPI jika hanya diminta implementasi compare() dan swap(), engineer bisa melakukannya dengan mudah tanpa lookup!"

**Kenapa ini powerful?**

1. **Abstraksi yang sempurna:**
   - Sorter: Urusan algoritma kompleks (bubble sort)
   - Collection: Urusan 3 method sederhana (length, compare, swap)

2. **Reduced cognitive load:**
   - Tidak perlu menghafal nested for loops
   - Tidak perlu paham bubble sort sama sekali
   - Cukup fokus pada "how to compare" dan "how to swap" untuk tipe data Anda

3. **Error-resistant:**
   - Algoritma sort ditulis sekali, diuji sekali
   - Tidak ada risk typo di for loops setiap kali tambah tipe data baru

4. **Extensibility:**
   - Tambah support untuk Date[]? Buat DatesCollection
   - Tambah support untuk Object[]? Buat ObjectsCollection
   - Semuanya otomatis bisa di-sort dengan Sorter yang sama

## 4. Bedah Kode & Error

### Kode Lengkap: CharactersCollection.ts

```typescript
// CharactersCollection.ts

export class CharactersCollection {
  // Constructor shorthand untuk string property
  constructor(public data: string) {}

  // Implementasi syarat #1: Getter untuk length
  get length(): number {
    return this.data.length;
  }

  // Implementasi syarat #2: Method compare dengan case-insensitive comparison
  compare(leftIndex: number, rightIndex: number): boolean {
    return (
      this.data[leftIndex].toLowerCase() >
      this.data[rightIndex].toLowerCase()
    );
  }

  // Implementasi syarat #3: Method swap dengan split-swap-join pattern
  swap(leftIndex: number, rightIndex: number): void {
    // Step 1: Split string ke array of characters
    const characters = this.data.split('');

    // Step 2: Swap elements dalam array
    const leftHand = characters[leftIndex];
    characters[leftIndex] = characters[rightIndex];
    characters[rightIndex] = leftHand;

    // Step 3: Join array kembali ke string
    this.data = characters.join('');
  }
}
```

### Kode Lengkap: index-notes.ts (Testing)

```typescript
// index-notes.ts

import { Sorter } from './Sorter';
import { CharactersCollection } from './CharactersCollection';

// Test Case 1: String dengan campuran huruf kapital dan kecil
const charactersCollection = new CharactersCollection('XaAYb');

const sorter = new Sorter(charactersCollection);

sorter.sort();

console.log(charactersCollection.data);
// Output: "AabXY"
// Penjelasan:
// - A (posisi 2) pindah ke depan (posisi 0)
// - a (posisi 1) tetap di posisi 1
// - b (posisi 4) pindah ke posisi 2
// - X (posisi 0) pindah ke posisi 3
// - Y (posisi 3) tetap di posisi 4
```

### Error yang Mungkin Terjadi

**Error 1: Salah nama method**

```typescript
// ❌ SALAH: Nama method tidak match dengan interface
export class CharactersCollection {
  constructor(public data: string) {}

  get length(): number {
    return this.data.length;
  }

  // ❌ Salah nama: should be 'compare', bukan 'compareCharacters'
  compareCharacters(leftIndex: number, rightIndex: number): boolean {
    return this.data[leftIndex].toLowerCase() > this.data[rightIndex].toLowerCase();
  }

  swap(leftIndex: number, rightIndex: number): void {
    // swap logic
  }
}

// Error di index-notes.ts:
// Type 'CharactersCollection' is missing the following properties from type 'Sortable': compare
```

**Solusi:** Sesuaikan nama method dengan interface
```typescript
compare(leftIndex: number, rightIndex: number): boolean {
  return this.data[leftIndex].toLowerCase() > this.data[rightIndex].toLowerCase();
}
```

**Error 2: Lupa toLowerCase()**

```typescript
// ❌ SALAH: Lupa case-insensitive comparison
compare(leftIndex: number, rightIndex: number): boolean {
  return this.data[leftIndex] > this.data[rightIndex];
}

// Problem:
// "Xa" akan tetap "Xa" setelah sort
// Karena 'X' > 'a' akan TRUE (berdasarkan character code)
// Jadi huruf kapital akan "nyangkut" di posisi yang salah
```

**Solusi:** Tambahkan toLowerCase()
```typescript
compare(leftIndex: number, rightIndex: number): boolean {
  return (
    this.data[leftIndex].toLowerCase() > this.data[rightIndex].toLowerCase()
  );
}
```

**Error 3: Lupa split() sebelum swap**

```typescript
// ❌ SALAH: Mencoba swap langsung pada string
swap(leftIndex: number, rightIndex: number): void {
  const leftHand = this.data[leftIndex];
  this.data[leftIndex] = this.data[rightIndex];  // ERROR!
  this.data[rightIndex] = leftHand;  // ERROR!
}

// Error:
// Index signature in type 'String' only permits reading
// String adalah immutable, tidak bisa langsung assign
```

**Solusi:** Gunakan pattern split-swap-join
```typescript
swap(leftIndex: number, rightIndex: number): void {
  const characters = this.data.split('');
  const leftHand = characters[leftIndex];
  characters[leftIndex] = characters[rightIndex];
  characters[rightIndex] = leftHand;
  this.data = characters.join('');
}
```

**Error 4: Tipe data salah**

```typescript
// ❌ SALAH: Data property masih number[]
export class CharactersCollection {
  constructor(public data: number[]) {}  // Salah! Harus string
}

// Error ketika membuat instance:
// Argument of type 'string' is not assignable to parameter of type 'number[]'
```

**Solusi:** Ubah tipe data ke string
```typescript
export class CharactersCollection {
  constructor(public data: string) {}
}
```

### Visualisasi Error: Function Name Mismatch

```
┌─────────────────────────────────────────────────────────────────────────┐
│            INTERFACE COMPLIANCE CHECKING                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  INTERFACE Sortable {                                                   │
│    length: number;                                                      │
│    compare(leftIndex: number, rightIndex: number): boolean;            │
│    swap(leftIndex: number, rightIndex: number): void;                  │
│  }                                                                      │
│                                                                         │
│  ✅ CORRECT:                                                            │
│  class CharactersCollection {                                           │
│    get length(): number { ... }              ✅ Match                  │
│    compare(left: number, right: number): boolean { ... }   ✅ Match    │
│    swap(left: number, right: number): void { ... }        ✅ Match     │
│  }                                                                      │
│                                                                         │
│  ❌ WRONG:                                                              │
│  class BadCollection {                                                  │
│    get length(): number { ... }              ✅ Match                  │
│    compareChars(left: number, right: number): boolean { ... } ❌ NO!   │
│    swap(left: number, right: number): void { ... }        ✅ Match     │
│  }                                                                      │
│                                                                         │
│  TypeScript Compiler:                                                  │
│  ❌ Property 'compare' is missing in type 'BadCollection'              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Checklist Implementasi

✅ CharactersCollection class dibuat
✅ Constructor dengan `public data: string`
✅ Getter `length()` diimplementasikan
✅ Method `compare()` dengan case-insensitive comparison
✅ Method `swap()` dengan split-swap-join pattern
✅ Testing berhasil dengan string campuran kapital/kecil
✅ Verifikasi bahwa huruf kapital tidak "nyangkut" di posisi salah
✅ Dipahami power of interface: tidak perlu tahu sorting algorithm

### Apa Selanjutnya?

Menurut instruktur, kita akan membuat **LinkedList** class yang:
- Mengimplementasikan Sortable interface
- Mewakili data structure linked list
- Implementasikan length, compare, swap khusus untuk linked list
- Menunjukkan bahwa bahkan data structure kompleks pun bisa di-sort dengan Sorter yang sama

---

**Status Akhir:** CharactersCollection berhasil dibuat dan tested! Ini adalah bukti nyata kekuatan interface: kita bisa menambah support untuk sorting string tanpa mengubah satu baris pun di Sorter class, dan tanpa perlu paham bubble sort sama sekali. Cukup implementasikan 3 method sederhana!
