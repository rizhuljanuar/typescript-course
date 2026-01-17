# Perbedaan Array vs String untuk Sorting

## 1. Inti Pembahasan (TL;DR)

Kita sekarang menganalisis mengapa implementasi Bubble Sort yang bekerja untuk **array of numbers** TIDAK akan bekerja untuk **string of characters**. Ada DUA masalah utama: (1) String di JavaScript adalah **immutable** - tidak bisa mengubah karakter individual langsung, dan (2) Perbandingan karakter menggunakan **character code** (ASCII), di mana uppercase letters memiliki code lebih kecil dari lowercase, sehingga `'X' > 'a'` adalah `false` padahal secara alphabet kita ingin `'X'` dianggap lebih besar. Kesimpulan: untuk tipe collection yang berbeda, kita membutuhkan **metode comparison dan swap yang berbeda**.

## 2. Visualisasi Konsep (Array vs String)

### 📊 Perbedaan Mendasar: Array vs String

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                    ARRAY OF NUMBERS - MUTABLE                                  │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  const numbers = [10, 3, -5, 0];                                                │
│                                                                                  │
│  ┌─────────────────────────────────────────────────────────────────────┐       │
│  │  INDEX:     0     1     2     3                                      │       │
│  │  VALUE:    [10]   [3]   [-5]   [0]                                   │       │
│  │            ↑      ↑      ↑     ↑                                     │       │
│  │         Mutable - BISA diubah langsung                                │       │
│  └─────────────────────────────────────────────────────────────────────┘       │
│                                                                                  │
│  // MENGUBAH ELEMEN:                                                            │
│  numbers[0] = 200;  ✅ BERHASIL                                                 │
│  console.log(numbers); // [200, 3, -5, 0]                                       │
│                                                                                  │
│  // SWAP ELEMEN:                                                                │
│  const temp = numbers[0];                                                       │
│  numbers[0] = numbers[1];                                                       │
│  numbers[1] = temp;  ✅ BERHASIL                                                 │
│  console.log(numbers); // [3, 200, -5, 0]                                       │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────┐
│                    STRING OF CHARACTERS - IMMUTABLE                             │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  const color = "red";                                                            │
│                                                                                  │
│  ┌─────────────────────────────────────────────────────────────────────┐       │
│  │  INDEX:     0     1     2                                            │       │
│  │  VALUE:    ['r']  ['e']  ['d']                                        │       │
│  │            ↑      ↑      ↑                                            │       │
│  │         Immutable - TIDAK BISA diubah langsung                         │       │
│  └─────────────────────────────────────────────────────────────────────┘       │
│                                                                                  │
│  // MENGUBAH KARAKTER:                                                           │
│  color[0] = 'Y';  ❌ TIDAK BERHASIL (sepertinya berhasil tapi sebenarnya tidak) │
│  console.log(color); // "red" (TIDAK BERUBAH!)                                 │
│                                                                                  │
│  // SATU-SATUNYA CARA: Buat string baru                                         │
│  color = "Yed";  ✅ BARU bisa mengubah (tapi ini membuat string baru)           │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 🔤 Masalah Character Code dalam Perbandingan String

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│              MASALAH PERBANDINGAN KARAKTER (CHARACTER CODE)                     │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  Contoh String: "Xaa"                                                           │
│  Target Sortir: "aaX" (secara alfabet)                                          │
│                                                                                  │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  ASCII TABLE (Character Codes)                                         │   │
│  │  ┌─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┐           │   │
│  │  │  A  │  B  │ ... │  X  │  Y  │  Z  │  a  │  b  │ ... │  z  │           │   │
│  │  │ 65  │ 66  │     │ 88  │ 89  │ 90  │ 97  │ 98  │     │ 122 │           │   │
│  │  └─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┘           │   │
│  │        ↑ Uppercase (65-90)      ↑ Lowercase (97-122)                      │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
│  PERBANDINGAN YANG KITA INGINKAN (Alfabetis):                                   │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  'X' > 'a' → TRUE (karena X di akhir alphabet)                          │   │
│  │  Hasil sort: "Xaa" → "aaX" ✅                                           │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
│  PERBANDINGAN YANG TERJADI DI JAVASCRIPT (Character Code):                      │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  'X' (code 88) > 'a' (code 97) → FALSE ❌                              │   │
│  │  Kenapa? Karena 88 < 97!                                               │   │
│  │  Hasil sort: "Xaa" → TIDAK TERURUT DENGAN BENAR ❌                     │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
│  VISUALISASI MASALAH:                                                            │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  String: "Xaa"                                                          │   │
│  │                                                                           │   │
│  │  Step 1: Compare 'X' dan 'a'                                            │   │
│  │          'X' > 'a' ?                                                    │   │
│  │          88 > 97 ? → FALSE ❌                                          │   │
│  │          Tidak swap!                                                    │   │
│  │                                                                           │   │
│  │  Step 2: Compare 'a' dan 'a' (elemen kedua & ketiga)                     │   │
│  │          'a' > 'a' ? → FALSE                                           │   │
│  │          Tidak swap!                                                    │   │
│  │                                                                           │   │
│  │  Hasil: "Xaa" (TIDAK TERURUT!)                                          │   │
│  │  Yang diinginkan: "aaX"                                                 │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 🔄 Perbandingan: Array Numbers vs String Characters

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│              APA YANG BERFUNGSI vs TIDAK BERFUNGSI                              │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  OPERASI                    │ ARRAY NUMBERS  │ STRING CHARACTERS                │
│  ─────────────────────────────────────────────────────────────────────────────  │
│  Access elemen               │ ✅ numbers[0]    │ ✅ color[0]                     │
│  (Bracket notation)          │ ✅ BERHASIL     │ ✅ BERHASIL                    │
│                              │                 │                                  │
│  Modify elemen langsung      │ ✅ numbers[0]=200│ ❌ color[0]='Y'                │
│  (Assignment)                │ ✅ BERHASIL     │ ❌ GAGAL (immutable)           │
│                              │                 │                                  │
│  Swap dua elemen             │ ✅ Dengan temp   │ ❌ TIDAK BISA langsung         │
│  (In-place)                  │ ✅ BERHASIL     │ ❌ Harus buat string baru       │
│                              │                 │                                  │
│  Comparison elemen           │ ✅ 10 > 3       │ ⚠️ 'X' > 'a'                    │
│  (Greater than)              │ ✅ true         │ ❌ false (karena ASCII code)    │
│                              │                 │                                  │
│  Bubble Sort implementation   │ ✅ BERHASIL     │ ❌ GAGAL TOTAL                  │
│  (Saat ini)                  │ ✅ Works!       │ ❌ Broken!                      │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### 🎌 **Tujuan Analisis Ini**

Instruktur menjelaskan:
> "Right now, the algorithm only works with an array of numbers. But remember, we eventually want this to work with a string of characters or even a linked list."

**Fokus saat ini:**
- Menganalisis apa yang harus diubah jika `collection` adalah **string**, bukan array numbers
- Memahami perbedaan mendasar antara array dan string di JavaScript
- Menemukan bagian kode yang akan **break** jika digunakan untuk string

### 📌 **Konsep 1: Array - Mutable (Bisa Diubah)**

Instruktur mendemonstrasikan bagaimana array bekerja:

```javascript
// Membuat array of numbers
const numbers = [10, 3, -5, 0];

// Access elemen dengan bracket notation
const first = numbers[0]; // 10
console.log(first); // 10

// Modify elemen langsung
numbers[0] = 200; // ✅ BERHASIL!
console.log(numbers[0]); // 200
console.log(numbers); // [200, 3, -5, 0]
```

**Penjelasan:**
- Array di JavaScript adalah **mutable**
- Kita bisa mengubah elemen individual secara langsung
- Perubahan langsung terlihat pada array yang sama
- Ini membuat swap operation sangat mudah

### 📌 **Konsep 2: String - Immutable (Tidak Bisa Diubah)**

Instruktur mendemonstrasikan perilaku string:

```javascript
// Membuat string
const color = "red";

// Access karakter dengan bracket notation
const firstChar = color[0]; // 'r'
console.log(firstChar); // 'r' ✅ Works!

// Mencoba mengubah karakter langsung
color[0] = 'Y'; // ❌ Sepertinya berhasil...
console.log(color); // "red" ❌ TAPI TIDAK BERUBAH!
```

**Kenapa tidak berubah?**
- String di JavaScript adalah **immutable**
- Tidak bisa mengubah karakter individual secara langsung
- Setiap operasi yang "mengubah" string sebenarnya membuat **string baru**

**Satu-satunya cara mengubah string:**
```javascript
// Tidak bisa: color[0] = 'Y'; ❌

// Harus buat string baru:
let color = "red";
color = "Yed"; // ✅ Ini membuat string baru, bukan mengubah yang lama
console.log(color); // "Yed"
```

### 📌 **Konsep 3: Masalah Swap dengan String**

Mari kita lihat mengapa swap logic kita tidak akan bekerja untuk string:

**Swap Logic yang kita punya (untuk array):**
```typescript
// Di dalam method sort()
const leftHand = this.collection[j];
this.collection[j] = this.collection[j + 1];
this.collection[j + 1] = leftHand;
```

**Kenapa tidak bekerja untuk string:**

```typescript
// Anggap this.collection = "Xaa"

// Langkah 1: Simpan karakter kiri
const leftHand = this.collection[0]; // 'X'

// Langkah 2: Coba timpa karakter kiri dengan kanan
this.collection[0] = this.collection[1]; // ❌ GAGAL!
// String tidak bisa diubah langsung!

// Langkah 3: Tidak akan pernah tercapai karena langkah 2 gagal
this.collection[1] = leftHand; // ❌ GAGAL!
```

**Kesimpulan:**
❌ Swap logic yang bekerja untuk array TIDAK akan bekerja untuk string
✅ Untuk string, kita harus membuat string baru seluruhnya

### 📌 **Konsep 4: Masalah Perbandingan Karakter (Character Code)**

Instruktur menunjukkan masalah kedua yang lebih subtle:

**Contoh string yang ingin diurutkan:**
```
String awal: "Xaa"
Hasil yang diinginkan: "aaX" (secara alfabet)
```

**Logika Bubble Sort:**
1. Bandingkan 'X' dan 'a'
2. Jika 'X' > 'a', swap
3. Ulangi untuk semua pasangan
4. Hasil: 'X' akan "mengapung" ke kanan

**Tapi di JavaScript:**
```javascript
const comparison = 'X' > 'a';
console.log(comparison); // false ❌
```

**Kenapa `false`?**

Instruktur menjelaskan tentang **character code**:
> "Every string in JavaScript has a charCodeAt method. So this gives us something called a character code."

**Character Code (ASCII):**
```javascript
const xCode = 'X'.charCodeAt(0); // 88
const aCode = 'a'.charCodeAt(0); // 97

console.log(xCode); // 88
console.log(aCode); // 97

// Jadi perbandingan sebenarnya:
console.log(88 > 97); // false ❌
```

**ASCII Table (Partial):**
```
┌──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┐
│  A   │  B   │ ...  │  X   │  Y   │  Z   │  a   │  b   │
│  65  │  66  │      │  88  │  89  │  90  │  97  │  98  │
└──────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┘
     ↑ Uppercase Letters              ↑ Lowercase Letters
     (65-90)                          (97-122)
```

**Masalahnya:**
- Uppercase letters (A-Z): codes 65-90
- Lowercase letters (a-z): codes 97-122
- 'X' (88) < 'a' (97)
- Jadi 'X' > 'a' adalah **false** di JavaScript!
- Tapi secara alfabet, 'X' seharusnya dianggap "lebih besar" dan ditaruh di akhir

### 📌 **Konsep 5: Dua Masalah Utama dengan String**

Instruktur merangkum:
> "So we've now identified two statements inside of our algorithm that work really well for an array of numbers, but would not work at all if we had a string of characters."

**Masalah 1: Swap Logic**
```typescript
// ❌ TIDAK BEKERJA untuk string
const leftHand = this.collection[j];
this.collection[j] = this.collection[j + 1];
this.collection[j + 1] = leftHand;
```

**Masalah 2: Comparison Logic**
```typescript
// ❌ TIDAK BEKERJA untuk string
if (this.collection[j] > this.collection[j + 1]) {
  // Swap
}
// 'X' > 'a' adalah false (karena character code)
// Tapi secara alfabet, X harusnya > a
```

### 📌 **Konsep 6: Kesimpulan - Butuh Metode Berbeda**

Instruktur menekankan poin penting:
> "So given different types of collections, we need to do a very different method of comparison and we need to do a very different method of swapping."

**Artinya:**

| Tipe Collection | Metode Comparison | Metode Swap |
|-----------------|-------------------|-------------|
| **Array of Numbers** | `arr[j] > arr[j+1]` | Swap dengan temp variable |
| **String of Characters** | Perbandingan khusus (bukan character code) | Buat string baru (tidak in-place) |
| **Linked List** | Compare node values | Swap node references |
| **Array of Strings** | Compare strings secara alfabet | Swap elemen array |

## 4. Bedah Kode & Error

### 📝 **Demo Array vs String di JavaScript Console**

**Array (Mutable):**
```javascript
// Setup
const numbers = [10, 3, -5, 0];
console.log(numbers); // [10, 3, -5, 0]

// Access
console.log(numbers[0]); // 10

// Modify langsung
numbers[0] = 200;
console.log(numbers); // [200, 3, -5, 0] ✅ BERHASIL

// Swap
let temp = numbers[0];
numbers[0] = numbers[1];
numbers[1] = temp;
console.log(numbers); // [3, 200, -5, 0] ✅ BERHASIL
```

**String (Immutable):**
```javascript
// Setup
const color = "red";
console.log(color); // "red"

// Access
console.log(color[0]); // 'r' ✅ Works

// Mencoba modify langsung
color[0] = 'Y';
console.log(color); // "red" ❌ TIDAK BERUBAH!

// Kenapa? Karena string immutable
console.log(color[0]); // Masih 'r'! ❌

// Satu-satunya cara: buat string baru
let newColor = "Yed";
console.log(newColor); // "Yed" ✅
```

### 📝 **Demo Character Code Comparison**

```javascript
// Character codes
console.log('X'.charCodeAt(0)); // 88
console.log('a'.charCodeAt(0)); // 97

// Perbandingan langsung
console.log('X' > 'a'); // false ❌

// Perbandingan character code
console.log(88 > 97); // false ❌

// Contoh lain
console.log('A'.charCodeAt(0)); // 65
console.log('Z'.charCodeAt(0)); // 90
console.log('a'.charCodeAt(0)); // 97
console.log('z'.charCodeAt(0)); // 122

// Perbandingan uppercase vs lowercase
console.log('Z' > 'a'); // false (90 > 97)
console.log('A' > 'a'); // false (65 > 97)
console.log('a' > 'Z'); // true (97 > 90) ✅
```

### 📝 **Demo Bubble Sort dengan String (Broken)**

```typescript
// Anggap kita punya Sorter class yang menerima string
const stringSorter = new Sorter("Xaa");

// Coba sort
stringSorter.sort();

// Apa yang terjadi?
console.log(stringSorter.collection);
// Output: "Xaa" ❌ TIDAK TERURUT!
// Yang diinginkan: "aaX"
```

**Kenapa gagal?**

```typescript
// Di dalam method sort():

// Iterasi 1, j = 0:
if (this.collection[0] > this.collection[1]) {
  // if ('X' > 'a') → if (false) ❌
  // Tidak masuk ke blok if, tidak swap!
}

// Hasil: "Xaa" tetap "Xaa"
// 'X' tidak bergerak ke kanan
```

### 🔴 **Error & Masalah yang Mungkin Terjadi**

| Error | Penyebab | Solusi |
|-------|----------|--------|
| String tidak berubah setelah assignment | String immutable di JavaScript | Buat string baru, jangan modify langsung |
| Perbandingan character tidak sesuai ekspektasi | Menggunakan character code (ASCII) | Gunakan metode comparison khusus untuk string |
| Sort tidak bekerja untuk string | Menggunakan array logic untuk string | Implementasikan logic khusus untuk string |
 | 'A' > 'a' menghasilkan false | Uppercase (65-90) < lowercase (97-122) | Pahami character code atau gunakan helper function |

### 🔴 **Kesalahan Umum dalam Memahami String**

**❌ Kesalahan 1: Mengira string bisa di-modify langsung**
```javascript
// SALAH
let str = "hello";
str[0] = 'H';
console.log(str); // "hello" (tidak berubah!)

// BENAR
let str = "hello";
str = "Hello"; // Buat string baru
console.log(str); // "Hello"
```

**❌ Kesalahan 2: Mengira perbandingan character bersifat alfabetis**
```javascript
// SALAH: Mengira 'Z' > 'a' karena alphabet
if ('Z' > 'a') {
  console.log('Z lebih besar');
} else {
  console.log('a lebih besar'); // Ini yang jalan ❌
}

// PENJELASAN: 'Z' (90) < 'a' (97) dalam ASCII
```

**❌ Kesalahan 3: Mencoba swap pada string seperti array**
```typescript
// SALAH: Menggunakan swap logic array pada string
const leftHand = this.collection[j];
this.collection[j] = this.collection[j + 1]; // ❌ GAGAL!
this.collection[j + 1] = leftHand; // ❌ GAGAL!

// BENAR: Untuk string, harus buat string baru
// Ini akan diimplementasikan nanti
```

### 💡 **Tips Memahami Character Code**

**1. Cek character code dengan `charCodeAt()`**
```javascript
console.log('A'.charCodeAt(0)); // 65
console.log('Z'.charCodeAt(0)); // 90
console.log('a'.charCodeAt(0)); // 97
console.log('z'.charCodeAt(0)); // 122
```

**2. Pahami urutan ASCII:**
- Numbers: 48-57 ('0'-'9')
- Uppercase: 65-90 ('A'-'Z')
- Lowercase: 97-122 ('a'-'z')

**3. Untuk comparison alfabetis yang benar:**
```javascript
// Opsi 1: Convert ke lowercase dulu
const compare1 = 'X'.toLowerCase() > 'a'.toLowerCase(); // true ✅

// Opsi 2: Gunakan localeCompare
const compare2 = 'X'.localeCompare('a'); // 1 (berarti 'X' > 'a')

// Opsi 3: Implement logic khusus (akan kita lakukan nanti)
```

**4. Visual ASCII Table (penting untuk diingat):**
```
Dec  Char           Dec  Char           Dec  Char
────────────────────────────────────────────────────
65   'A'            97   'a'            48   '0'
66   'B'            98   'b'            57   '9'
...  ...            ...  ...            ...  ...
88   'X'            120  'x'
89   'Y'            121  'y'
90   'Z'            122  'z'
```

### 💡 **Strategi Mengatasi Masalah String**

**Masalah 1: Immutable String**
- **Solusi:** Jangan modify string langsung
- **Pendekatan:** Buat string baru setiap kali ada swap
- **Implementasi akan datang di video berikutnya**

**Masalah 2: Character Code Comparison**
- **Solusi:** Jangan gunakan `>` langsung pada character
- **Pendekatan:** Gunakan metode comparison khusus
- **Opsi:**
  - Convert ke lowercase/uppercase
  - Gunakan `localeCompare()`
  - Implement custom comparison logic

**Rencana Implementasi:**
1. Buat metode comparison yang bisa menangani berbagai tipe
2. Buat metode swap yang bisa menangani berbagai tipe
3. Gunakan polymorphism (interface) untuk mengabstraksi perbedaan

---

**📌 Status:** Kita sekarang mengerti kenapa implementasi saat ini tidak akan bekerja untuk string! Ada dua masalah utama: string immutable dan character code comparison.

**🎯 Konsep Kunci yang Dipelajari:**
- **Immutability** → String tidak bisa di-modify langsung, harus buat string baru
- **Character Code** → Perbandingan character menggunakan ASCII code, bukan urutan alfabet
- **Mutable vs Immutable** → Array bisa diubah langsung, string tidak bisa
- **ASCII Table** → Uppercase (65-90), lowercase (97-122)

**🚀 Langkah Berikutnya!** Di video berikutnya, kita akan mulai memperbaiki kode untuk bisa menangani string dengan menggunakan interface dan polymorphism. Ini adalah inti dari reusable code!
