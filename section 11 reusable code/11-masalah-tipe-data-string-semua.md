# Masalah Baru: Data Array Semua String

## 1. Inti Pembahasan (TL;DR)
Setelah berhasil mengekstrak logic CSV reader ke class terpisah, kita sekarang menghadapi masalah baru: **SEMUA data di array adalah string**. Padahal ada angka (goals scored) dan tanggal (date) yang seharusnya memiliki tipe data yang sesuai. Kita perlu melakukan **DUA operasi**: (1) Parsing: mengubah string menjadi tipe yang sesuai (Date object, number), (2) Update type definition: mengubah definisi tipe di CSVFileReader agar tidak lagi `string[][]` melainkan tipe yang lebih spesifik.

---

## 2. Visualisasi Konsep (Type System)

### Masalah: Semua Data adalah String

```
┌─────────────────────────────────────────────────────────────────────────────┐
│           MASALAH: SEMUA DATA ADALAH STRING                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   CONTOH DATA DARI CSV:                                                    │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  [                                                                 │      │
│   │    "2024-10-15",         ← Seharusnya: Date Object               │      │
│   │    "Man United",         ← String (benar)                         │      │
│   │    "Chelsea",            ← String (benar)                         │      │
│   │    "2",                  ← Seharusnya: number (bukan string!)     │      │
│   │    "1",                  ← Seharusnya: number (bukan string!)     │      │
│   │    "H",                  ← Seharusnya: MatchResult enum           │      │
│   │    "M Arteta",           ← String (benar)                         │      │
│   │  ]                                                                │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   TYPE SAAT INI:                                                           │
│   string[][]  ← Array 2D, semua elemen adalah string                       │
│                                                                             │
│   ❌ MASALAH:                                                              │
│   1. Angka "2" dan "1" adalah string → Tidak bisa dihitung langsung       │
│   2. Tanggal "2024-10-15" adalah string → Tidak bisa manipulasi date      │
│   3. Result "H" adalah string → Tidak type-safe untuk MatchResult enum    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Solusi: Parsing + Type Definition Update

```
┌─────────────────────────────────────────────────────────────────────────────┐
│         SOLUSI: PARSING + UPDATE TYPE DEFINITION                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   OPERASI 1: PARSING VALUES                                                 │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  INPUT (dari CSV)              OUTPUT (setelah parsing)          │      │
│   │  ──────────────────            ──────────────────────             │      │
│   │  "2024-10-15"          →       new Date("2024-10-15")            │      │
│   │  (string date)                (Date object)                      │      │
│   │                                                                      │      │
│   │  "2"                   →       2                                  │      │
│   │  (string number)              (number)                           │      │
│   │                                                                      │      │
│   │  "H"                   →       MatchResult.HomeWin                │      │
│   │  (string letter)              (Enum value)                        │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   OPERASI 2: UPDATE TYPE DEFINITION                                        │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  TYPE LAMA:                        TYPE BARU:                     │      │
│   │  ─────────                         ─────────                      │      │
│   │  string[][]                        [Date, string, string,         │      │
│   │                                     number, number,               │      │
│   │                                     MatchResult, string]          │      │
│   │                                                                      │      │
│   │  Semua elemen string               Setiap elemen memiliki         │      │
│   │                                     tipe yang spesifik            │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   ✅ HASIL AKHIR:                                                          │
│   Data yang terstruktur dengan tipe yang tepat → Type-safe & mudah digunakan│
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Current Output: Console Log

```
┌─────────────────────────────────────────────────────────────────────────────┐
│            ACTUAL OUTPUT: CONSOLE.LOG(reader.data)                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   [                                                                         │
│     [ "2024-10-15", "Man United", "Chelsea", "2", "1", "H", "M Arteta" ]   │
│     [ "2024-10-22", "Liverpool", "Man United", "3", "0", "A", "M Oliver" ]  │
│     [ "2024-11-05", "Man United", "Arsenal", "1", "1", "D", "M Tierney" ]  │
│     ...                                                                     │
│   ]                                                                         │
│                                                                             │
│   PERHATIKAN:                                                               │
│   🔴 "2024-10-15" - Ada di dalam kutip quotes → STRING, bukan Date         │
│   🔴 "2" dan "1" - Ada di dalam kutip quotes → STRING, bukan number        │
│   🔴 "H" - String letter, bukan MatchResult enum                            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 🎯 **Masalah Utama: String vs Actual Data Types**

**Skenario:**
Kita sudah berhasil membuat class CSVFileReader yang membaca file CSV dan mengembalikan 2D array. TAPI, semua data di dalamnya adalah string!

**Dari Transkrip:**
> "So notice how we have some numbers inside of here that are still wrapped inside of strings."
>
> "In addition, you'll notice we also have some date strings inside of here as well. And they have the format day, month, year."
>
> "Having the date inside of here as a string is not super helpful."

**Konfirmasi Masalah:**
```typescript
// Setelah membaca CSV
const reader = new CsvFileReader('football.csv');
reader.read();

console.log(reader.data);
// Output:
// [
//   [ "2024-10-15", "Man United", "Chelsea", "2", "1", "H", "M Arteta" ]
//   ...
// ]
//
// "2" dan "1" adalah string, bukan number!
// "2024-10-15" adalah string, bukan Date object!
// "H" adalah string, bukan MatchResult enum!
```

### 💡 **Solusi: Dua Operasi Terpisah**

**Dari Transkrip:**
> "Now something I want to clarify here and make sure it's really clear is that we're kind of talking about doing two operations."
>
> "So first off, I want to take these different values that are currently being treated as strings and actually are strings. And I want to parse them into some appropriate value."
>
> "So at the same time, not only are we doing this kind of parsing logic, but we also need to kind of update the types that these different values are going to be stored as inside of our data array."

**Operasi 1: Parsing Values**
- Ambil string → Parse ke tipe yang sesuai
- Date string → Date object
- Number string → number
- Result letter → MatchResult enum

**Operasi 2: Update Type Definition**
- Ubah definisi tipe di CSVFileReader
- Dari `string[][]` → Tuple type yang lebih spesifik
- Setiap elemen array memiliki tipe yang sesuai

### 📊 **Menganalisis Setiap Kolom**

Mari kitauraikan setiap kolom dan apa yang perlu dilakukan:

| Index | Kolom | Current Type | Target Type | Parsing Needed |
|-------|-------|--------------|-------------|----------------|
| 0 | Date | string | Date | `new Date(string)` |
| 1 | Home Team | string | string | ✅ None |
| 2 | Away Team | string | string | ✅ None |
| 3 | Home Goals | string | number | `parseInt(string)` |
| 4 | Away Goals | string | number | `parseInt(string)` |
| 5 | Result | string | MatchResult | Map to enum |
| 6 | Referee | string | string | ✅ None |

### 🔍 **Masalah dengan Date String**

**Dari Transkrip:**
> "So first off, I want to take these different values that are currently being treated as strings and actually are strings. And I want to parse them into some appropriate value."
>
> "So in other words, I think we need to take this string right here that represents a date and turn it into an actual date object."

**Masalah:**
```typescript
// Date sebagai string
const dateStr = "2024-10-15";

// Tidak bisa manipulasi date!
// dateStr.getDate()  ❌ Error!
// dateStr.getMonth() ❌ Error!
```

**Solusi yang akan dibuat:**
```typescript
// Date sebagai Date object
const dateObj = new Date("2024-10-15");

// Bisa manipulasi date!
// dateObj.getDate()  ✅ Works!
// dateObj.getMonth() ✅ Works!
```

### 🔢 **Masalah dengan Number String**

**Dari Transkrip:**
> "And then in the case of the number of goals scored, those are currently strings. So we need to parse those strings and get numbers out of them."

**Masalah:**
```typescript
// Goals sebagai string
const homeGoals = "2";
const awayGoals = "1";

// Tidak bisa menghitung!
// homeGoals + awayGoals = "21"  ❌ String concatenation!
// homeGoals > awayGoals   ❌ Comparison dengan string!
```

**Solusi yang akan dibuat:**
```typescript
// Goals sebagai number
const homeGoals = 2;
const awayGoals = 1;

// Bisa menghitung!
// homeGoals + awayGoals = 3  ✅ Number addition!
// homeGoals > awayGoals     ✅ Number comparison!
```

### 🏷️ **Masalah dengan Match Result String**

**Dari Transkrip:**
> "And for the result of the match, we should make sure that it's really clear that this is one of the different values inside of our match result enum."

**Masalah:**
```typescript
// Result sebagai string
const result = "H";

// Tidak type-safe!
// Bisa typo: "Hmited", "Hom", dll
// Tidak ada autocomplete
```

**Solusi yang akan dibuat:**
```typescript
// Result sebagai enum
enum MatchResult {
  HomeWin = "H",
  AwayWin = "A",
  Draw = "D"
}

const result: MatchResult = MatchResult.HomeWin;

// Type-safe!
// Hanya nilai dari enum yang valid
// Ada autocomplete
```

### 📝 **Type Definition vs Value Parsing**

**Dari Transkrip:**
> "So we're not only talking about parsing these values and getting a different value. We're also talking about updating their type definition inside of the CSV file reader as well."

**Perbedaan:**

1. **Parsing Values** (Runtime)
   - Mengubah nilai saat runtime
   - String → Number, String → Date, dll
   - Dilakukan saat membaca file

2. **Type Definition** (Compile-time)
   - Mengubah definisi tipe di TypeScript
   - `string[][]` → `[Date, string, string, number, number, MatchResult, string]`
   - Membantu TypeScript memahami struktur data

**Keduanya diperlukan!**
- Tanpa parsing: Value tetap string di runtime
- Tanpa type definition: TypeScript tidak tahu tipe yang benar

---

## 4. Bedah Kode & Verifikasi

### A. Kode Saat Ini: Console Log untuk Verifikasi

**Dari Transkrip:**
> "So to help you understand what I mean by this, I'm going to flip back over to my index file. And then right after we read the contents of that CSV file, I'm going to add in a console.log or reader.data like so."

**Kode:**
```typescript
// src/index.ts
import { CsvFileReader } from './CsvFileReader';

const reader = new CsvFileReader('football.csv');
reader.read();

// DITAMBAHKAN: Console log untuk melihat data
console.log(reader.data);
```

**Output:**
```typescript
[
  [ "2024-10-15", "Man United", "Chelsea", "2", "1", "H", "M Arteta" ],
  [ "2024-10-22", "Liverpool", "Man United", "3", "0", "A", "M Oliver" ],
  [ "2024-11-05", "Man United", "Arsenal", "1", "1", "D", "M Tierney" ],
  // ... more rows
]
```

**Analisis Output:**
- ✅ File CSV berhasil dibaca
- ✅ Data sudah di-parsing menjadi array 2D
- ❌ SEMUA data adalah string
- ❌ Angka "2", "1", "3", "0" masih dalam quotes
- ❌ Tanggal "2024-10-15" masih dalam quotes
- ❌ Result "H", "A", "D" masih string letter

### B. Type Definition Saat Ini

**Dari Transkrip:**
> "So at the same time, not only are we doing this kind of parsing logic, but we also need to kind of update the types that these different values are going to be stored as inside of our data array."

**Type Saat Ini:**
```typescript
// src/CsvFileReader.ts
export class CsvFileReader {
  data: string[][] = [];  // ← Semua elemen adalah string
  // ...
}
```

**Target Type (yang akan dibuat):**
```typescript
// Target: Tuple type
type MatchData = [
  Date,      // [0] - Date
  string,    // [1] - Home Team
  string,    // [2] - Away Team
  number,    // [3] - Home Goals
  number,    // [4] - Away Goals
  MatchResult, // [5] - Match Result
  string     // [6] - Referee
];

export class CsvFileReader {
  data: MatchData[] = [];  // ← Lebih spesifik!
  // ...
}
```

### C. Perbandingan: String vs Actual Type

**Contoh 1: Date String vs Date Object**

```typescript
// ❌ SAAT INI: Date sebagai string
const dateStr: string = "2024-10-15";

// Tidak bisa manipulasi date
// dateStr.getFullYear();   // ❌ Error: Property doesn't exist
// dateStr.getMonth();      // ❌ Error: Property doesn't exist
// dateStr > new Date();    // ❌ Comparison dengan string tidak berguna

// ✅ SETELAH PARSING: Date sebagai Date object
const dateObj: Date = new Date("2024-10-15");

// Bisa manipulasi date
// dateObj.getFullYear();  // ✅ 2024
// dateObj.getMonth();     // ✅ 9 (October, 0-indexed)
// dateObj > new Date();   // ✅ Bisa bandingkan tanggal
```

**Contoh 2: Number String vs Number**

```typescript
// ❌ SAAT INI: Goals sebagai string
const homeGoals: string = "2";
const awayGoals: string = "1";

// Tidak bisa menghitung
// homeGoals + awayGoals;    // "21" (string concatenation!)
// homeGoals > awayGoals;    // true (string comparison, tidak reliable)
// homeGoals * 2;           // 2 (coercion ke number, tidak type-safe)

// ✅ SETELAH PARSING: Goals sebagai number
const homeGoals: number = 2;
const awayGoals: number = 1;

// Bisa menghitung
// homeGoals + awayGoals;    // 3 (number addition!)
// homeGoals > awayGoals;    // true (number comparison)
// homeGoals * 2;           // 4 (number multiplication)
```

**Contoh 3: Result String vs MatchResult Enum**

```typescript
// ❌ SAAT INI: Result sebagai string
const result: string = "H";

// Tidak type-safe
// Bisa salah ketik
const wrongResult: string = "Hmited"; // ❌ No error!

// Tidak ada autocomplete
// result = ... // Hanya menebak nilai yang valid

// ✅ SETELAH PARSING: Result sebagai enum
enum MatchResult {
  HomeWin = "H",
  AwayWin = "A",
  Draw = "D"
}

const result: MatchResult = MatchResult.HomeWin;

// Type-safe!
// Hanya nilai enum yang valid
// const wrongResult: MatchResult = "Hmited"; // ❌ Error!
const validResult: MatchResult = MatchResult.HomeWin; // ✅ OK

// Ada autocomplete
// result = ... // TypeScript suggest HomeWin, AwayWin, Draw
```

---

## 5. Rencana Implementasi

### Langkah Selanjutnya (dari transkrip)

**Dari Transkrip:**
> "Okay. So let's take a quick pause right here. When we come back, the next video, we're going to start working on a function that's going to take that date string, parse it, and return an actual instance of a date object."

**Rencana:**
1. **Step 1:** Membuat fungsi untuk parsing date string → Date object
2. **Step 2:** Membuat fungsi untuk parsing number string → number
3. **Step 3:** Membuat fungsi untuk parsing result string → MatchResult enum
4. **Step 4:** Update type definition dari `string[][]` ke tuple type yang lebih spesifik
5. **Step 5:** Integrasikan semua fungsi parsing ke dalam CSVFileReader

**Status Saat Ini:**
- ✅ Class CSVFileReader sudah dibuat
- ✅ File CSV berhasil dibaca
- ✅ Masalah diidentifikasi (semua data string)
- ⏳ Menunggu implementasi fungsi parsing (di video berikutnya)

---

## 6. Kesimpulan

### Apa yang Telah Kita Identifikasi?

1. ✅ **Masalah ditemukan:** Semua data di array adalah string
2. ✅ **Analisis selesai:** Setiap kolom memiliki kebutuhan parsing yang berbeda
3. ✅ **Rencana dibuat:** Perlu dua operasi (parsing + type definition update)

### Dua Operasi yang Diperlukan

| Operasi | Purpose | Contoh |
|---------|---------|--------|
| **1. Parsing** | Ubah nilai di runtime | `"2"` → `2`, `"2024-10-15"` → `new Date(...)` |
| **2. Type Definition** | Ubah definisi tipe | `string[][]` → `[Date, string, string, number, ...]` |

### Langkah Berikutnya

Membuat fungsi untuk parsing date string → Date object (akan dibahas di video berikutnya).

**Status:** ✅ Masalah identifikasi selesai! Menunggu implementasi parsing logic.
