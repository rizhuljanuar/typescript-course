# Membuat Fungsi Parsing: dateStringToDate

## 1. Inti Pembahasan (TL;DR)
Kita membuat fungsi `dateStringToDate` untuk mengkonversi string tanggal (format "28/10/2018") menjadi `Date object` yang sebenarnya. Fungsi ini disimpan dalam file terpisah bernama `utils.ts` karena merupakan utility function yang reusable. Logic-nya: split string berdasarkan "/", map setiap bagian menjadi number dengan `parseInt`, lalu feed ke `Date constructor` dengan urutan (year, month-1, day). Month dikurangi 1 karena Date constructor menggunakan zero-indexed month (January = 0).

---

## 2. Visualisasi Konsep (Date Parsing)

### Masalah: Date String vs Date Object

```
┌─────────────────────────────────────────────────────────────────────────────┐
│           MASALAH: DATE STRING TIDAK BISA DIMANIPULASI                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   INPUT DARI CSV:                                                          │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  "28/10/2018"  ← String (day/month/year format)                 │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   ❌ MASALAH DENGAN STRING:                                                │
│   - Tidak bisa dapat tahun: "28/10/2018".getFullYear()  ❌ Error!         │
│   - Tidak bisa dapat bulan: "28/10/2018".getMonth()   ❌ Error!         │
│   - Tidak bisa bandingkan: "28/10/2018" > new Date() ❌ Tidak berguna!   │
│                                                                             │
│   ✅ YANG DIBUTUHKAN:                                                      │
│   Date Object yang bisa dimanipulasi!                                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Solusi: Date Constructor & Parsing Logic

```
┌─────────────────────────────────────────────────────────────────────────────┐
│         SOLUSI: DATE STRING → DATE OBJECT                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   PROSES PARSING:                                                          │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                  │      │
│   │  INPUT: "28/10/2018"                                            │      │
│   │    │                                                             │      │
│   │    ├─→ STEP 1: SPLIT by "/"                                     │      │
│   │    │     Output: ["28", "10", "2018"]                           │      │
│   │    │                                                             │      │
│   │    ├─→ STEP 2: MAP to parseInt()                                │      │
│   │    │     Output: [28, 10, 2018]                                 │      │
│   │    │                                                             │      │
│   │    ├─→ STEP 3: FEED to Date Constructor                         │      │
│   │    │     new Date(year, month-1, day)                           │      │
│   │    │     new Date(2018, 9, 28)  ← Month 10-1=9 (October)        │      │
│   │    │                                                             │      │
│   │    └─→ OUTPUT: Date Object                                      │      │
│   │                                                                  │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   CARA KERJA DATE CONSTRUCTOR:                                             │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │   new Date(year, month, day)                                    │      │
│   │             │     │      │                                       │      │
│   │             │     │      └─→ Day (1-31)                         │      │
│   │             │     └────────→ Month (0-11, ZERO-INDEXED!)       │      │
│   │             └──────────────→ Year (4-digit)                     │      │
│   │                                                                     │      │
│   │   CONTOH:                                                           │      │
│   │   new Date(2020, 0, 1)   = January 1st, 2020                       │      │
│   │   new Date(2020, 0, 15)  = January 15th, 2020                      │      │
│   │   new Date(2020, 11, 25) = December 25th, 2020                     │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   ⚠️ PENTING: ZERO-INDEXED MONTH                                           │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │   Month    →   Date Constructor Value                           │      │
│   │   ─────────────────────────────────────────                      │      │
│   │   January   →   0   (karena -1 dari 1)                           │      │
│   │   February  →   1   (karena -1 dari 2)                           │      │
│   │   October   →   9   (karena -1 dari 10)                          │      │
│   │   December  →   11  (karena -1 dari 12)                          │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Struktur File: utils.ts

```
┌─────────────────────────────────────────────────────────────────────────────┐
│            STRUKTUR FILE: utils.ts                                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   src/                                                                      │
│   ├── index.ts                 ← Main application                          │
│   ├── CsvFileReader.ts         ← Class untuk baca CSV                      │
│   ├── MatchResult.ts           ← Enum untuk hasil pertandingan             │
│   └── utils.ts                 ← Baru! Utility functions                  │
│                                                                     │      │
│       ┌─────────────────────────────────────────────────────────┐         │
│       │  // src/utils.ts                                        │         │
│       │                                                          │         │
│       │  export function dateStringToDate(dateString: string): Date {      │
│       │    // Logic parsing date string → Date object            │         │
│       │  }                                                        │         │
│       └─────────────────────────────────────────────────────────┘         │
│                                                                             │
│   KENAPA FILE TERPISAH?                                                     │
│   ✅ Utility function yang reusable untuk project lain                     │
│   ✅ Memisahkan concern (parsing logic terpisah dari business logic)       │
│   ✅ Lebih mudah di-test dan di-maintain                                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 🎯 **Review: Date Constructor di JavaScript**

**Dari Transkrip:**
> "Before we start writing any code, I want to give you a quick review on how we create a date object in JavaScript in general."

**Membuat Date Object:**
```javascript
// Syntax dasar
new Date(year, month, day);

// Contoh 1: January 1st, 2020
new Date(2020, 0, 1);
//        ────  ──  ─
//        year  month (0 = January)
//              day

// Contoh 2: January 15th, 2020
new Date(2020, 0, 15);

// Contoh 3: October 28th, 2018
new Date(2018, 9, 28);
//        ────  ──  ──
//        year  month (9 = October)
//              day
```

**⚠️ Penting: Month adalah ZERO-INDEXED!**

**Dari Transkrip:**
> "As a second argument we can put in the month that we want the state object to point to for the month we have to do it, use it zero indexed. So in other words, January is reflected as zero. February is one and so on."

| Bulan | Nilai di Date Constructor | Keterangan |
|-------|---------------------------|------------|
| January | 0 | Bulan pertama = 0 |
| February | 1 | Bulan kedua = 1 |
| March | 2 | Bulan ketiga = 2 |
| ... | ... | ... |
| October | 9 | Bulan kesepuluh = 9 |
| November | 10 | Bulan kesebelas = 10 |
| December | 11 | Bulan keduabelas = 11 |

### 💡 **Rencana Implementasi**

**Dari Transkrip:**
> "So in effect, all we have to do here to create this date object is split apart. The string right here extract the month, day and year. We're going to subtract the month by one, and then we're going to feed all those different values into the date constructor. And that's pretty much it."

**Algoritma:**
1. **Input:** String tanggal format "day/month/year" (contoh: "28/10/2018")
2. **Step 1:** Split string by "/" → ["28", "10", "2018"]
3. **Step 2:** Map array ke numbers → [28, 10, 2018]
4. **Step 3:** Kurangi month by 1 → 10 - 1 = 9
5. **Step 4:** Feed ke Date constructor → `new Date(2018, 9, 28)`
6. **Output:** Date object

### 🏗️ **Membuat File: utils.ts**

**Dari Transkrip:**
> "And to create this part state function, we're going to make a new, separate file to store this code. This code that's going to convert that date doesn't really have anything to do with anything else inside of our current application. So I'm going to put it inside of a new file that I'm just going to call utilities. Utils being short for utilities."

**Kenapa File Terpisah?**
- **Reusability:** Fungsi ini bisa dipakai di project lain yang butuh parse date
- **Separation of Concerns:** Logic parsing terpisah dari business logic
- **Maintainability:** Lebih mudah di-test dan di-modify

### 📝 **Implementasi Fungsi: dateStringToDate**

**Step 1: Type Annotation**

**Dari Transkrip:**
> "So then inside of here, I'm going to create an export, a new function called date string to date. And then I'm going to annotate this thing. The first argument is going to be something I'll call date string and it's going to be of type string. And then this overall function is going to return an object of type date."

```typescript
// src/utils.ts
export function dateStringToDate(dateString: string): Date {
  // Implementation here
}
```

**Penjelasan Type Annotation:**
- **Parameter name:** `dateString` (nama deskriptif)
- **Parameter type:** `string` (menerima string tanggal)
- **Return type:** `Date` (mengembalikan Date object)

### 🔧 **Step 2: Split String**

**Dari Transkrip:**
> "So then inside of here, we're first going to take that date string and split it apart based on those forward slashes. So to do so, we'll write out something like. About date parts is date string. Dot split on Ford like so."

```typescript
// src/utils.ts
export function dateStringToDate(dateString: string): Date {
  // Split "28/10/2018" → ["28", "10", "2018"]
  const dateParts = dateString.split('/');
}
```

**Penjelasan:**
- `dateString.split('/')` - Memisahkan string berdasarkan "/"
- Hasil: Array of strings `["28", "10", "2018"]`
- `dateParts[0]` = "28" (day)
- `dateParts[1]` = "10" (month)
- `dateParts[2]` = "2018" (year)

### 🔄 **Step 3: Map Strings to Numbers**

**Dari Transkrip:**
> "So we now have to iterate through the array. We get back, take each of those strings and turn them into the respective numbers that they represent. So to do that, I'm going to just chain on a simple map statement right here. So this map statement is going to be coupled with something else called value as just an arbitrary argument name here, and that's going to be a string. And then our goal is to return a number."

```typescript
// src/utils.ts
export function dateStringToDate(dateString: string): Date {
  // Split "28/10/2018" → ["28", "10", "2018"]
  // Map to numbers → [28, 10, 2018]
  const dateParts = dateString
    .split('/')
    .map((value: string): number => {
      return parseInt(value);
    });
}
```

**Penjelasan:**
- `.map((value: string): number => ...)` - Transform setiap string ke number
- `parseInt(value)` - Convert string ke number
- Hasil: Array of numbers `[28, 10, 2018]`

**Kenapa Perlu Map?**

**Dari Transkrip:**
> "These strings are not super useful to us because when we use that date constructor, we have to pass in actual numbers, not strings."

```typescript
// ❌ TANPA MAP: Strings tidak berguna
["28", "10", "2018"]  // Semua string
// Date constructor butuh numbers!
// new Date("2018", "10", "28")  ❌ Tidak optimal!

// ✅ DENGAN MAP: Numbers yang berguna
[28, 10, 2018]  // Semua number
// Bisa langsung feed ke Date constructor
// new Date(2018, 10, 28)  ✅ Perfect!
```

### 📅 **Step 4: Create Date Object**

**Dari Transkrip:**
> "So now date parts is going to be an array of numbers. The first element will be the day, then the month, then the year. So we can now pass each of those into a date constructor and return it. Sol then return a new date. I'm going to first put in date parts at two because we want our year first. Then we'll put in the month, which will be date parts at one minus one."

```typescript
// src/utils.ts
export function dateStringToDate(dateString: string): Date {
  const dateParts = dateString
    .split('/')
    .map((value: string): number => {
      return parseInt(value);
    });

  // Create Date object
  // dateParts = [28, 10, 2018]
  //             [day, month, year]
  return new Date(dateParts[2], dateParts[1] - 1, dateParts[0]);
  //            ──────────────  ─────────────────  ──────────────
  //            year (2018)     month-1 (10-1=9)    day (28)
}
```

**Penjelasan Indexing:**
- `dateParts[0]` = 28 (day)
- `dateParts[1]` = 10 (month)
- `dateParts[2]` = 2018 (year)

**Urutan Date Constructor:**
```typescript
new Date(year, month, day)
//        ────  ──────  ───
//        [2]   [1]-1   [0]
```

**Kenapa Month - 1?**

**Dari Transkrip:**
> "Remember, the minus one is on here because our month inside the date constructor is zero indexed. So January is supposed to be zero."

```typescript
// CSV format: October = 10
// Date constructor: October = 9

// Jadi perlu dikurangi 1
dateParts[1] - 1  // 10 - 1 = 9 (October)
```

### ✅ **Final Implementation**

```typescript
// src/utils.ts
export function dateStringToDate(dateString: string): Date {
  const dateParts = dateString
    .split('/')
    .map((value: string): number => {
      return parseInt(value);
    });

  return new Date(dateParts[2], dateParts[1] - 1, dateParts[0]);
}
```

---

## 4. Bedah Kode & Contoh Penggunaan

### A. Contoh Penggunaan Fungsi

```typescript
// Import fungsi
import { dateStringToDate } from './utils';

// Test Case 1: October 28, 2018
const date1 = dateStringToDate('28/10/2018');
console.log(date1.getFullYear());  // 2018
console.log(date1.getMonth());     // 9 (October)
console.log(date1.getDate());      // 28

// Test Case 2: January 1, 2020
const date2 = dateStringToDate('01/01/2020');
console.log(date2.getFullYear());  // 2020
console.log(date2.getMonth());     // 0 (January)
console.log(date2.getDate());      // 1

// Test Case 3: December 25, 2024
const date3 = dateStringToDate('25/12/2024');
console.log(date3.getFullYear());  // 2024
console.log(date3.getMonth());     // 11 (December)
console.log(date3.getDate());      // 25
```

### B. Flow Lengkap: String → Date Object

```
INPUT: "28/10/2018"
  │
  ├─→ split('/')        →  ["28", "10", "2018"]
  │                         │      │      │
  │                         │      │      └─→ Year string
  │                         │      └─────────→ Month string
  │                         └──────────────────→ Day string
  │
  ├─→ map(parseInt)      →  [28, 10, 2018]
  │                         │    │    │
  │                         │    │    └─→ Year number
  │                         │    └───────→ Month number
  │                         └────────────→ Day number
  │
  └─→ new Date([2], [1]-1, [0])
                             │   │    │
                             │   │    └─→ 28 (day)
                             │   └───────→ 10-1=9 (October)
                             └───────────→ 2018 (year)

OUTPUT: Date Object (October 28, 2018)
```

### C. Perbandingan: Sebelum vs Sesudah

#### ❌ **Tanpa Fungsi (Manual Parsing)**

```typescript
// Cara manual, tidak reusable
const dateString = "28/10/2018";
const parts = dateString.split('/');
const day = parseInt(parts[0]);
const month = parseInt(parts[1]) - 1;
const year = parseInt(parts[2]);
const date = new Date(year, month, day);

// Harus ulang logic ini untuk setiap date string!
```

#### ✅ **Dengan Fungsi (Reusable)**

```typescript
// Cara dengan fungsi, clean dan reusable
import { dateStringToDate } from './utils';

const date1 = dateStringToDate("28/10/2018");
const date2 = dateStringToDate("01/01/2020");
const date3 = dateStringToDate("25/12/2024");

// Logic parsing terpusat di satu tempat!
```

### D. Edge Cases & Validasi

**Saat ini:** Fungsi tidak memiliki error handling

```typescript
// ✅ Input valid
dateStringToDate('28/10/2018');  // Works!

// ❌ Input invalid (akan menyebabkan masalah)
dateStringToDate('invalid');     // NaN, NaN, NaN
dateStringToDate('28-10-2018');  // Split by "-", bukan "/"
dateStringToDate('');           // Empty string
```

**Improvement yang mungkin ditambahkan nanti:**
- Validasi format input
- Error handling untuk invalid date
- Support different date formats

---

## 5. Common Mistakes & Best Practices

### ✅ DO: Map dengan parseInt

```typescript
// ✅ BENAR: Map string ke number
.split('/')
.map((value: string): number => {
  return parseInt(value);
});
```

### ❌ DON'T: Lupa Map

```typescript
// ❌ SALAH: Tidak map, tetap string
const dateParts = dateString.split('/');
// dateParts = ["28", "10", "2018"]  ← Masih string!
// new Date(dateParts[2], ...)  ← Type error!
```

### ✅ DO: Kurangi Month dengan 1

```typescript
// ✅ BENAR: Month - 1 untuk zero-indexed
return new Date(dateParts[2], dateParts[1] - 1, dateParts[0]);
//                                  ──────────────
//                                  October = 10-1 = 9
```

### ❌ DON'T: Lupa Kurangi Month

```typescript
// ❌ SALAH: Tidak kurangi month
return new Date(dateParts[2], dateParts[1], dateParts[0]);
//                                  ─────────────
//                                  October = 10 (salah! harusnya 9)
// Hasil: November, bukan October!
```

### ✅ DO: Urutan Parameter yang Benar

```typescript
// ✅ BENAR: Year, Month-1, Day
new Date(dateParts[2], dateParts[1] - 1, dateParts[0]);
//       ─────────────  ─────────────────  ─────────────
//       Year           Month-1             Day
```

### ❌ DON'T: Urutan Parameter Salah

```typescript
// ❌ SALAH: Day, Month, Year (salah urutan!)
new Date(dateParts[0], dateParts[1], dateParts[2]);
//       ─────────────  ─────────────  ─────────────
//       Day            Month          Year
// Hasil: Year 28, Month 10, Day 2018 (salah total!)
```

### ✅ DO: Type Annotation yang Jelas

```typescript
// ✅ BENAR: Type annotation jelas
export function dateStringToDate(dateString: string): Date {
  // ...
}

.map((value: string): number => {
  return parseInt(value);
});
```

### ❌ DON'T: Type Annotation Implicit

```typescript
// ❌ KURANG JELAS: Tidak ada type annotation
export function dateStringToDate(dateString) {
  // Apa return type-nya?
}

.map((value) => {
  return parseInt(value);
  // Apa tipe value? Apa return type?
});
```

---

## 6. Kesimpulan

### Apa yang Telah Kita Capai?

1. ✅ **Memahami Date Constructor** - Termasuk konsep zero-indexed month
2. ✅ **Membuat Utility Function** - Fungsi reusable untuk parsing date string
3. ✅ **Implementasi Parsing Logic** - Split → Map → Create Date
4. ✅ **File Organization** - Memisahkan utility logic ke file tersendiri

### Prinsip yang Dipelajari

- **Separation of Concerns:** Utility function terpisah dari business logic
- **Reusability:** Fungsi bisa dipakai di berbagai tempat
- **Type Safety:** Type annotation yang jelas untuk input dan output

### Langkah Berikutnya

**Dari Transkrip:**
> "When we come back in the next video, we're going to be able to make use of this date string to date, function to convert. That date string into an actual date and will also handle conversion of a couple of other elements inside of each row as well."

**Rencana:**
- Menggunakan fungsi `dateStringToDate` di dalam CSVFileReader
- Membuat fungsi parsing untuk tipe data lain (number string → number, result string → MatchResult)
- Update type definition untuk data array

**Status:** ✅ Fungsi `dateStringToDate` berhasil dibuat! Siap digunakan untuk memproses data CSV.
