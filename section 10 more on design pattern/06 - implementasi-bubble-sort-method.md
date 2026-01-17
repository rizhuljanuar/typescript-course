# Implementasi Bubble Sort dalam Method sort()

## 1. Inti Pembahasan (TL;DR)

Kita sekarang mengisi method `sort()` dengan implementasi **Bubble Sort** yang lengkap. Implementasi ini menggunakan dua nested for loops untuk membandingkan elemen berpasangan dan menukar (swap) posisinya jika perlu. Kita juga belajar teknik **destructuring** untuk mengambil property `length` dari array, serta logika swap klasik menggunakan variabel temporary. Setelah implementasi selesai, kita berhasil mengurutkan array numbers dari `[10, 3, -5, 0] menjadi `[-5, 0, 3, 10]`. Di video berikutnya, kita akan mulai mengabstraksi kode ini agar bisa bekerja untuk berbagai tipe data.

## 2. Visualisasi Konsep (Implementasi Bubble Sort)

### 📊 Struktur Method sort() dengan Bubble Sort

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                    METHOD SORT() - BUBBLE SORT IMPLEMENTATION                  │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  sort(): void {                                                                  │
│    // 1. DESTRUCTURING: Ambil length dari array                                 │
│    const { length } = this.collection;                                           │
│                                                                                  │
│    // 2. NESTED FOR LOOPS                                                        │
│    for (let i = 0; i < length; i++) {          ← LOOP LUAR (Outer Loop)        │
│      // Mengontrol berapa banyak iterasi                                         │
│                                                                                  │
│      for (let j = 0; j < length - 1 - i; j++) { ← LOOP DALAM (Inner Loop)      │
│        // Membandingkan dan swap elemen berpasangan                              │
│                                                                                  │
│        // 3. KONDISI: Apakah elemen kiri > kanan?                               │
│        if (this.collection[j] > this.collection[j + 1]) {                       │
│                                                                                  │
│          // 4. SWAP: Tukar posisi dua elemen                                    │
│          const leftHand = this.collection[j];      ← Simpan elemen kiri         │
│          this.collection[j] = this.collection[j + 1];  ← Kiri ← Kanan           │
│          this.collection[j + 1] = leftHand;          ← Kanan ← Kiri (lama)     │
│        }                                                                         │
│      }                                                                           │
│    }                                                                             │
│  }                                                                               │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 🔄 Visualisasi Proses Swap

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                    PROSES SWAP ELEMEN BERPASANGAN                               │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  Sebelum Swap:                                                                   │
│  ┌──────────────────────────────────────────────────────────────────────┐     │
│  │  this.collection[j]      this.collection[j + 1]                      │     │
│  │        10                          3                                  │     │
│  │         ↑                          ↑                                  │     │
│  │      LEFT HAND                  RIGHT HAND                           │     │
│  └──────────────────────────────────────────────────────────────────────┘     │
│                                                                                  │
│  Kondisi: 10 > 3? → TRUE → Perlu SWAP!                                         │
│                                                                                  │
│  Proses Swap:                                                                    │
│  ┌──────────────────────────────────────────────────────────────────────┐     │
│  │  Step 1: Simpan leftHand = this.collection[j]                        │     │
│  │          leftHand = 10                                               │     │
│  │                                                                        │     │
│  │  Step 2: this.collection[j] = this.collection[j + 1]                  │     │
│  │          this.collection[j] = 3                                       │     │
│  │                                                                        │     │
│  │  Step 3: this.collection[j + 1] = leftHand                            │     │
│  │          this.collection[j + 1] = 10                                  │     │
│  └──────────────────────────────────────────────────────────────────────┘     │
│                                                                                  │
│  Setelah Swap:                                                                   │
│  ┌──────────────────────────────────────────────────────────────────────┐     │
│  │  this.collection[j]      this.collection[j + 1]                      │     │
│  │        3                          10                                 │     │
│  │         ↑                          ↑                                  │     │
│  │      (ex-Right)               (ex-Left)                              │     │
│  └──────────────────────────────────────────────────────────────────────┘     │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 📈 Cara Kerja Nested For Loops

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│              NESTED FOR LOOPS - ITERATION PATTERN                               │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  Array: [10, 3, -5, 0]                                                          │
│  Length: 4                                                                      │
│                                                                                  │
│  ┌───────────────────────────────────────────────────────────────────────┐    │
│  │  ITERASI 1 (i = 0)                                                     │    │
│  │                                                                       │    │
│  │  j: 0 → length - 1 - i = 4 - 1 - 0 = 3                                │    │
│  │                                                                       │    │
│  │  j=0: [10, 3] -5, 0    → 10 > 3? Ya → Swap → [3, 10, -5, 0]          │    │
│  │         ↑   ↑                                                           │    │
│  │                                                                       │    │
│  │  j=1: 3, [10, -5] 0    → 10 > -5? Ya → Swap → [3, -5, 10, 0]         │    │
│  │            ↑    ↑                                                        │    │
│  │                                                                       │    │
│  │  j=2: 3, -5, [10, 0]   → 10 > 0? Ya → Swap → [3, -5, 0, 10]          │    │
│  │               ↑    ↑                                                     │    │
│  │                                                                       │    │
│  │  Hasil Iterasi 1: [3, -5, 0, 10]                                       │    │
│  │                   ↑ Elemen terbesar (10) sudah di posisi benar         │    │
│  └───────────────────────────────────────────────────────────────────────┘    │
│                                                                                  │
│  ┌───────────────────────────────────────────────────────────────────────┐    │
│  │  ITERASI 2 (i = 1)                                                     │    │
│  │                                                                       │    │
│  │  j: 0 → length - 1 - i = 4 - 1 - 1 = 2                                │    │
│  │                                                                       │    │
│  │  j=0: [3, -5] 0, 10    → 3 > -5? Ya → Swap → [-5, 3, 0, 10]          │    │
│  │        ↑   ↑                                                            │    │
│  │                                                                       │    │
│  │  j=1: -5, [3, 0] 10    → 3 > 0? Ya → Swap → [-5, 0, 3, 10]           │    │
│  │           ↑   ↑                                                         │    │
│  │                                                                       │    │
│  │  Hasil Iterasi 2: [-5, 0, 3, 10]                                      │    │
│  │                    ↑↑ Dua elemen terbesar sudah di posisi benar        │    │
│  └───────────────────────────────────────────────────────────────────────┘    │
│                                                                                  │
│  ┌───────────────────────────────────────────────────────────────────────┐    │
│  │  ITERASI 3 (i = 2)                                                     │    │
│  │                                                                       │    │
│  │  j: 0 → length - 1 - i = 4 - 1 - 2 = 1                                │    │
│  │                                                                       │    │
│  │  j=0: [-5, 0] 3, 10    → -5 > 0? Tidak → Tidak swap                   │    │
│  │        ↑   ↑                                                            │    │
│  │                                                                       │    │
│  │  Hasil Iterasi 3: [-5, 0, 3, 10]                                      │    │
│  │  Array SUDAH TERURUT! ✅                                               │    │
│  └───────────────────────────────────────────────────────────────────────┘    │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### 🎌 **Fokus Implementasi, Bukan Struktur**

Instruktur menekankan:
> "Sorting is, believe it or not, not the actual goal here of this application."

**Artinya:**
- Tujuan kita bukan membuat sorting algorithm yang sempurna
- Tujuan kita adalah memahami bagaimana membuat kode yang **reusable**
- Bubble Sort hanyalah sarana untuk belajar **abstraction**

Instruktur juga menyinggung bahwa struktur program saat ini mungkin terlihat aneh:
> "I know, like passing in this array as an argument to some sort of class and then having that thing to the sort. Maybe it feels a little bit weird right now."

**Jangan khawatir!** Struktur ini akan diperbaiki dan dioptimasi nanti.

### 📌 **Langkah 1: Destructuring Property `length`**

**Cara pertama (Langsung):**
```typescript
const length = this.collection.length;
```

**Cara kedua (Destructuring - YANG DIPAKAI):**
```typescript
const { length } = this.collection;
```

**Penjelasan Destructuring:**
- Ini adalah **ES2015 (ES6) destructuring syntax**
- Kita mengambil property `length` dari `this.collection`
- Menyimpannya dalam variable bernama `length`
- TypeScript otomatis infer tipe datanya sebagai `number`

**Kenapa destructuring?**
✅ Lebih concise (lebih pendek)
✅ Lebih idiomatis di modern JavaScript/TypeScript
✅ Tidak perlu menulis `.length` berulang kali

**Contoh destructuring lain:**
```typescript
// Destructuring object
const person = { name: "John", age: 30 };
const { name, age } = person;
// name = "John", age = 30

// Destructuring array
const numbers = [1, 2, 3];
const [first, second] = numbers;
// first = 1, second = 2
```

### 📌 **Langkah 2: Loop Luar (Outer Loop)**

```typescript
for (let i = 0; i < length; i++) {
  // ...
}
```

**Penjelasan:**
- `i` = iterator untuk loop luar
- `i < length` = loop akan berjalan sebanyak panjang array
- Untuk array `[10, 3, -5, 0]` (length = 4), loop berjalan:
  - Iterasi 1: `i = 0`
  - Iterasi 2: `i = 1`
  - Iterasi 3: `i = 2`
  - Iterasi 4: `i = 3` (biasanya tidak perlu, tapi tetap berjalan)

**Fungsi loop luar:**
- Mengontrol berapa banyak iterasi penuh yang dilakukan
- Setiap iterasi penuh, satu elemen terbesar akan "mengapung" ke posisi benar

### 📌 **Langkah 3: Loop Dalam (Inner Loop)**

```typescript
for (let j = 0; j < length - 1 - i; j++) {
  // ...
}
```

**Penjelasan bagian penting:**
- `j` = iterator untuk loop dalam
- `j < length - 1 - i` = batas loop yang dinamis

**Mari kita pecah `length - 1 - i`:**

| Bagian | Fungsi |
|--------|--------|
| `length` | Panjang array |
| `- 1` | Agar tidak out of bounds saat mengakses `j + 1` |
| `- i` | Optimasi: tidak mengecek elemen yang sudah di posisi benar |

**Kenapa `- i`?**
Instruktur menjelaskan:
> "The minus I on here is what's going to account for the fact that after we do a full iteration through our array the first time, the rightmost element will be in the correct location. And so we don't have to try to resort that again in the future."

**Contoh dengan array length 4:**

| Iterasi (i) | Batas j (length - 1 - i) | Maksimal j |
|-------------|-------------------------|------------|
| i = 0 | 4 - 1 - 0 = 3 | j = 0, 1, 2 |
| i = 1 | 4 - 1 - 1 = 2 | j = 0, 1 |
| i = 2 | 4 - 1 - 2 = 1 | j = 0 |
| i = 3 | 4 - 1 - 3 = 0 | Loop tidak berjalan |

### 📌 **Langkah 4: Perbandingan Elemen Berpasangan**

```typescript
if (this.collection[j] > this.collection[j + 1]) {
  // ...
}
```

**Penjelasan:**
- `this.collection[j]` = elemen di posisi `j` (kiri)
- `this.collection[j + 1]` = elemen di posisi `j + 1` (kanan)
- `>` = operator "lebih besar dari"
- Kita mengecek: **Apakah elemen kiri lebih besar dari elemen kanan?**

**Contoh konkret:**
```typescript
// Pada iterasi pertama dengan j = 0:
// Array: [10, 3, -5, 0]
//          ↑   ↑
//          j   j+1

if (this.collection[0] > this.collection[1]) {
  // if (10 > 3) → TRUE
  // Lakukan swap!
}
```

### 📌 **Langkah 5: Swap Logic (Menukar Posisi)**

**Implementasi Swap dengan Variabel Temporary:**

```typescript
// Langkah 1: Simpan elemen kiri ke variable temporary
const leftHand = this.collection[j];

// Langkah 2: Timpa elemen kiri dengan elemen kanan
this.collection[j] = this.collection[j + 1];

// Langkah 3: Timpa elemen kanan dengan nilai kiri yang sudah disimpan
this.collection[j + 1] = leftHand;
```

**Instruktur menyarankan nama variable `leftHand` alih-alih `temp`:**
> "Another name for the temp variable right here, which is very poorly named, would be to call it leftHand."

**Kenapa `leftHand` lebih baik?**
✅ Lebih deskriptif - jelas ini menyimpan elemen di sisi kiri
✅ Lebih mudah dipahami saat membaca kode
✅ Menghindari kebingungan tentang apa yang disimpan

**Proses Swap Visual:**

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│  Sebelum Swap:                                                                  │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  Index:    j      j+1                                                     │   │
│  │  Array:   [10]     [3]                                                   │   │
│  │           ↑        ↑                                                      │   │
│  │        LeftHand  RightHand                                               │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
│  Step 1: const leftHand = this.collection[j]                                   │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  leftHand = 10                                                           │   │
│  │  Array:    [10]     [3]                                                  │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
│  Step 2: this.collection[j] = this.collection[j + 1]                           │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  Array:    [3]      [3]  ← Elemen kanan menimpa elemen kiri              │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
│  Step 3: this.collection[j + 1] = leftHand                                     │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  Array:    [3]      [10] ← Nilai kiri yang sudah disimpan                │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
│  Setelah Swap:                                                                  │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  Index:    j      j+1                                                     │   │
│  │  Array:   [3]      [10]                                                  │   │
│  │           ↑        ↑                                                      │   │
│  │      (ex-Right) (ex-Left)                                               │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 📌 **Langkah 6: Menjalankan dan Testing**

Setelah implementasi selesai, instruktur menjalankan kode:

```typescript
// Test di index.ts
const sorter = new Sorter([10, 3, -5, 0]);
sorter.sort();
console.log(sorter.collection);
```

**Output:**
```
[-5, 0, 3, 10]
```

✅ **Berhasil!** Array sudah terurut dari terkecil ke terbesar.

### 📌 **Instruktur Check for Errors**

Instruktur menekankan pentingnya mengecek error:
> "And you'll notice that inside my code base right now, I have no errors, no typos, nothing like that. So if you have any errors right now, chances are there is a typo somewhere inside of your code."

**Jika ada error:**
- Cek typo dalam penulisan variable name
- Pastikan tanda kurung dan kurung kurawal seimbang
- Pastikan akses array tidak out of bounds
- Cek apakah TypeScript bisa menginfer tipe dengan benar

## 4. Bedah Kode & Error

### 📝 **Kode Lengkap Sorter Class dengan Bubble Sort**

```typescript
// File: src/index.ts

class Sorter {
  constructor(public collection: number[]) {}

  sort(): void {
    // Step 1: Destructuring length dari collection
    const { length } = this.collection;

    // Step 2: Nested for loops untuk Bubble Sort
    for (let i = 0; i < length; i++) {
      // Loop luar: mengontrol jumlah iterasi

      for (let j = 0; j < length - 1 - i; j++) {
        // Loop dalam: membandingkan dan swap

        // Step 3: Cek apakah elemen kiri > kanan
        if (this.collection[j] > this.collection[j + 1]) {
          // Step 4: Swap elemen
          const leftHand = this.collection[j];
          this.collection[j] = this.collection[j + 1];
          this.collection[j + 1] = leftHand;
        }
      }
    }
  }
}

// Test
const sorter = new Sorter([10, 3, -5, 0]);
sorter.sort();
console.log(sorter.collection);
// Output: [-5, 0, 3, 10]
```

### 📝 **Alternatif Implementasi Swap**

**Versi 1: dengan Variable Temporary (DIPAKAI)**
```typescript
const leftHand = this.collection[j];
this.collection[j] = this.collection[j + 1];
this.collection[j + 1] = leftHand;
```

**Versi 2: dengan Array Destructuring (ES6)**
```typescript
[this.collection[j], this.collection[j + 1]] = [this.collection[j + 1], this.collection[j]];
```

**Versi 3: dengan Variable bernama `temp`**
```typescript
const temp = this.collection[j];
this.collection[j] = this.collection[j + 1];
this.collection[j + 1] = temp;
```

**Mana yang terbaik?**
- ✅ Versi 1 (`leftHand`) - Paling jelas dan mudah dipahami
- ⚠️ Versi 2 (destructuring) - Lebih modern tapi mungkin kurang jelas untuk pemula
- ❌ Versi 3 (`temp`) - Kurang deskriptif, tidak jelas apa yang disimpan

### 📝 **Testing dengan Berbagai Array**

```typescript
// Test 1: Array acak
const sorter1 = new Sorter([10, 3, -5, 0]);
sorter1.sort();
console.log(sorter1.collection); // [-5, 0, 3, 10]

// Test 2: Array kosong
const sorter2 = new Sorter([]);
sorter2.sort();
console.log(sorter2.collection); // []

// Test 3: Array satu elemen
const sorter3 = new Sorter([42]);
sorter3.sort();
console.log(sorter3.collection); // [42]

// Test 4: Array sudah terurut
const sorter4 = new Sorter([1, 2, 3, 4, 5]);
sorter4.sort();
console.log(sorter4.collection); // [1, 2, 3, 4, 5]

// Test 5: Array terbalik
const sorter5 = new Sorter([5, 4, 3, 2, 1]);
sorter5.sort();
console.log(sorter5.collection); // [1, 2, 3, 4, 5]

// Test 6: Array dengan elemen sama
const sorter6 = new Sorter([3, 1, 3, 1, 3]);
sorter6.sort();
console.log(sorter6.collection); // [1, 1, 3, 3, 3]

// Test 7: Array dengan angka negatif
const sorter7 = new Sorter([-10, -5, -20, -1]);
sorter7.sort();
console.log(sorter7.collection); // [-20, -10, -5, -1]
```

### 📝 **Trace Execusi dengan Array [10, 3, -5, 0]**

```typescript
const sorter = new Sorter([10, 3, -5, 0]);
sorter.sort();
```

**Trace langkah demi langkah:**

```
INITIAL STATE:
  collection = [10, 3, -5, 0]
  length = 4

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

OUTER LOOP ITERATION 1 (i = 0):
  INNER LOOP: j from 0 to 2

  j = 0:
    Compare: collection[0] (10) > collection[1] (3)? → TRUE
    Swap: [3, 10, -5, 0]

  j = 1:
    Compare: collection[1] (10) > collection[2] (-5)? → TRUE
    Swap: [3, -5, 10, 0]

  j = 2:
    Compare: collection[2] (10) > collection[3] (0)? → TRUE
    Swap: [3, -5, 0, 10]

  After Iteration 1: [3, -5, 0, 10]
  ✅ 10 (largest) is now at the correct position!

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

OUTER LOOP ITERATION 2 (i = 1):
  INNER LOOP: j from 0 to 1

  j = 0:
    Compare: collection[0] (3) > collection[1] (-5)? → TRUE
    Swap: [-5, 3, 0, 10]

  j = 1:
    Compare: collection[1] (3) > collection[2] (0)? → TRUE
    Swap: [-5, 0, 3, 10]

  After Iteration 2: [-5, 0, 3, 10]
  ✅ 0 and 10 are now at the correct positions!

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

OUTER LOOP ITERATION 3 (i = 2):
  INNER LOOP: j from 0 to 0

  j = 0:
    Compare: collection[0] (-5) > collection[1] (0)? → FALSE
    No swap

  After Iteration 3: [-5, 0, 3, 10]
  ✅ Array is fully sorted!

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

FINAL RESULT: [-5, 0, 3, 10]
```

### 🔴 **Error & Masalah yang Mungkin Terjadi**

| Error | Penyebab | Solusi |
|-------|----------|--------|
| `Cannot read property 'length' of undefined` | `this.collection` adalah `undefined` | Pastikan collection diisi saat membuat instance |
| `Cannot read property 'j' of undefined` | Loop melebihi batas array | Pastikan batas loop: `j < length - 1 - i` |
| `Type 'number' is not assignable to type 'never'` | Tipe array tidak terinfer dengan benar | Explicitly define: `collection: number[]` |
| Array tidak terurut dengan benar | Logika perbandingan salah | Pastikan menggunakan `>` bukan `>=` |
| Infinite loop | Loop tidak pernah berhenti | Cek kondisi terminasi loop luar |

### 🔴 **Kesalahan Umum dalam Implementasi**

**❌ Kesalahan 1: Salah batas loop dalam**
```typescript
// SALAH: Bisa menyebabkan out of bounds
for (let j = 0; j < length; j++) {
  if (this.collection[j] > this.collection[j + 1]) {
    // Saat j = length - 1, j + 1 = length (out of bounds!)
  }
}

// BENAR: Batasi loop agar tidak out of bounds
for (let j = 0; j < length - 1 - i; j++) {
  if (this.collection[j] > this.collection[j + 1]) {
    // Aman!
  }
}
```

**❌ Kesalahan 2: Lupa optimasi dengan `- i`**
```typescript
// TIDAK EFISIEN: Selalu mengecek sampai akhir
for (let i = 0; i < length; i++) {
  for (let j = 0; j < length - 1; j++) { // -i tidak ada
    // swap
  }
}

// LEBIH EFISIEN: Mengabaikan elemen yang sudah terurut
for (let i = 0; i < length; i++) {
  for (let j = 0; j < length - 1 - i; j++) { // ada -i
    // swap
  }
}
```

**❌ Kesalahan 3: Salah urutan swap**
```typescript
// SALAH: Kehilangan nilai asli
this.collection[j] = this.collection[j + 1];
this.collection[j + 1] = this.collection[j]; // Nilai sudah tertimpa!

// BENAR: Simpan dulu, baru swap
const leftHand = this.collection[j];
this.collection[j] = this.collection[j + 1];
this.collection[j + 1] = leftHand;
```

**❌ Kesalahan 4: Menggunakan `>=` alih-alih `>`**
```typescript
// SALAH: Menyebabkan swap yang tidak perlu
if (this.collection[j] >= this.collection[j + 1]) {
  // Akan swap meskipun elemen sama (tidak perlu)
}

// BENAR: Hanya swap jika kiri lebih besar
if (this.collection[j] > this.collection[j + 1]) {
  // Swap hanya jika perlu
}
```

### 💡 **Tips Optimasi Tambahan**

**1. Early Exit Optimization**
```typescript
sort(): void {
  const { length } = this.collection;

  for (let i = 0; i < length; i++) {
    let swapped = false; // Flag untuk mengecek swap

    for (let j = 0; j < length - 1 - i; j++) {
      if (this.collection[j] > this.collection[j + 1]) {
        const leftHand = this.collection[j];
        this.collection[j] = this.collection[j + 1];
        this.collection[j + 1] = leftHand;

        swapped = true; // Tandai ada swap
      }
    }

    // Jika tidak ada swap dalam satu iterasi, array sudah terurut!
    if (!swapped) {
      break;
    }
  }
}
```

**2. Error Handling**
```typescript
sort(): void {
  const { length } = this.collection;

  // Handle edge cases
  if (length <= 1) {
    return; // Tidak perlu sort jika kosong atau satu elemen
  }

  for (let i = 0; i < length; i++) {
    for (let j = 0; j < length - 1 - i; j++) {
      if (this.collection[j] > this.collection[j + 1]) {
        const leftHand = this.collection[j];
        this.collection[j] = this.collection[j + 1];
        this.collection[j + 1] = leftHand;
      }
    }
  }
}
```

---

**📌 Status:** Implementasi Bubble Sort untuk array numbers selesai! Kita berhasil membuat method `sort()` yang berfungsi.

**🎯 Konsep Kunci yang Dipelajari:**
- **Destructuring** → Mengambil property `length` dengan sintaks `{ length }`
- **Nested For Loops** → Loop luar untuk iterasi, loop dalam untuk perbandingan
- **Swap Logic** → Menukar posisi dua elemen dengan variable temporary
- **Optimization** → Mengurangi loop dengan `- i` untuk mengabaikan elemen yang sudah terurut
- **In-place Modification** → Mengubah array langsung tanpa return new array

**🚀 Langkah Berikutnya!** Di video berikutnya, kita akan mulai mengabstraksi kode ini agar bisa bekerja untuk berbagai tipe data (strings, linked lists). Ini adalah inti dari design pattern yang kita pelajari!
