# Tuple Type: MatchData Definition

## 1. Inti Pembahasan (TL;DR)
Kita mengganti type `any` dengan **Tuple Type** untuk mendefinisikan struktur data yang tepat. Tuple adalah array dengan urutan elemen yang tetap dan tipe yang spesifik untuk setiap posisi. Kita membuat type alias `MatchData` yang berisi: `[Date, string, string, number, number, MatchResult, string]`. Ini lebih baik daripada `Array<Date | string | number | MatchResult>` karena TypeScript tahu persis tipe setiap posisi tanpa perlu type guard.

---

## 2. Visualisasi Konsep (Tuple vs Array)

### Masalah: Union Type Array vs Tuple

```
┌─────────────────────────────────────────────────────────────────────────────┐
│         MASALAH: UNION TYPE ARRAY KURANG IDEAL                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Opsi 1: Union Type Array (Kurang Ideal)                                  │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  type Row = Array<Date | string | number | MatchResult>;        │      │
│   │                                                                  │      │
│   │  const row: Row = [                                             │      │
│   │    Date(2018,9,28),  "Man United", "Chelsea", 2, 1,             │      │
│   │    MatchResult.HomeWin, "M Arteta"                               │      │
│   │  ];                                                              │      │
│   │                                                                  │      │
│   │  ❌ MASALAH:                                                     │      │
│   │  - TypeScript tidak tahu posisi pasti setiap tipe              │      │
│   │  - Perlu type guard untuk akses elemen                          │      │
│   │  - Tidak type-safe untuk indexing                               │      │
│   │                                                                  │      │
│   │  Contoh akses:                                                  │      │
│   │  row[0]  → Date | string | number | MatchResult  ← Ambigu!     │      │
│   │  row[1]  → Date | string | number | MatchResult  ← Ambigu!     │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   Opsi 2: Tuple Type (Ideal) ✅                                            │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  type MatchData = [                                             │      │
│   │    Date,         // [0] - Tanggal pertandingan                  │      │
│   │    string,       // [1] - Tim tuan rumah                        │      │
│   │    string,       // [2] - Tim tamu                             │      │
│   │    number,       // [3] - Gol tuan rumah                        │      │
│   │    number,       // [4] - Gol tim tamu                         │      │
│   │    MatchResult,  // [5] - Hasil pertandingan                   │      │
│   │    string        // [6] - Wasit                                │      │
│   │  ];                                                              │      │
│   │                                                                  │      │
│   │  const row: MatchData = [                                       │      │
│   │    Date(2018,9,28), "Man United", "Chelsea", 2, 1,             │      │
│   │    MatchResult.HomeWin, "M Arteta"                              │      │
│   │  ];                                                              │      │
│   │                                                                  │      │
│   │  ✅ KELEBIHAN:                                                   │      │
│   │  - TypeScript tahu persis tipe setiap posisi                   │      │
│   │  - Tidak perlu type guard                                      │      │
│   │  - Full type-safe untuk indexing                               │      │
│   │                                                                  │      │
│   │  Contoh akses:                                                  │      │
│   │  row[0]  → Date  ← Jelas!                                       │      │
│   │  row[1]  → string  ← Jelas!                                     │      │
│   │  row[3]  → number  ← Jelas!                                     │      │
│   │  row[5]  → MatchResult  ← Jelas!                                │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Visualisasi: Tuple Structure

```
┌─────────────────────────────────────────────────────────────────────────────┐
│            TUPLE STRUCTURE: MATCHDATA                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   type MatchData = [Date, string, string, number, number, MatchResult, string]│
│                                                                             │
│   INDEX  │  TYPE          │  KOLOM          │  CONTOH VALUE                │
│   ───────┼────────────────┼─────────────────┼───────────────────────────  │
│     [0]  │  Date          │  Date           │  Date(2018, 9, 28)          │
│     [1]  │  string        │  Home Team      │  "Man United"               │
│     [2]  │  string        │  Away Team      │  "Chelsea"                  │
│     [3]  │  number        │  Home Goals     │  2                          │
│     [4]  │  number        │  Away Goals     │  1                          │
│     [5]  │  MatchResult   │  Result         │  MatchResult.HomeWin        │
│     [6]  │  string        │  Referee        │  "M Arteta"                 │
│                                                                             │
│   CONTOH TUPLE:                                                            │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  [                                                                 │      │
│   │    Date(2018, 9, 28),      ← [0] Date object                     │      │
│   │    "Man United",           ← [1] string (Home Team)              │      │
│   │    "Chelsea",              ← [2] string (Away Team)              │      │
│   │    2,                      ← [3] number (Home Goals)             │      │
│   │    1,                      ← [4] number (Away Goals)             │      │
│   │    MatchResult.HomeWin,    ← [5] MatchResult enum               │      │
│   │    "M Arteta"              ← [6] string (Referee)                │      │
│   │  ]                                                                │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   PERBANDINGAN: ARRAY vs TUPLE                                             │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  ARRAY (Union Type):               TUPLE (Fixed Order):          │      │
│   │  ──────────────────────             ──────────────────────        │      │
│   │  Array<Date|string|number>          [Date, string, number]       │      │
│   │                                                                  │      │
│   │  Urutan bebas                       Urutan TETAP                 │      │
│   │  Tipe tidak spesifik per posisi     Tipe spesifik per posisi    │      │
│   │  Perlu type guard                   Tidak perlu type guard       │      │
│   │  Kurang type-safe                   Lebih type-safe              │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Contoh Analogi: Drink Tuple

```
┌─────────────────────────────────────────────────────────────────────────────┐
│         ANALOGI: DRINK OBJECT vs DRINK TUPLE                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   OBJECT:                                                                   │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  const drink = {                                                │      │
│   │    color: "Brown",      ← string                                │      │
│   │    carbonated: true,   ← boolean                               │      │
│   │    sugar: 40           ← number                                │      │
│   │  };                                                              │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   TUPLE (Equivalent):                                                      │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  type Drink = [string, boolean, number];                        │      │
│   │                                                                  │      │
│   │  const drink: Drink = ["Brown", true, 40];                      │      │
│   │                       │      │    │                             │      │
│   │                       │      │    └─→ [2] sugar (number)        │      │
│   │                       │      └───────→ [1] carbonated (boolean) │      │
│   │                       └──────────────→ [0] color (string)       │      │
│   │                                                                  │      │
│   │  ✅ URUTAN PENTING:                                              │      │
│   │  - [0] selalu color (string)                                    │      │
│   │  - [1] selalu carbonated (boolean)                              │      │
│   │  - [2] selalu sugar (number)                                    │      │
│   │  - Kalau salah urut, tuple tidak masuk akal!                    │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   SAMA DENGAN MATCHDATA:                                                   │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  type MatchData = [Date, string, string, number, number, ...];  │      │
│   │                                                                  │      │
│   │  Urutan SAMA PENTINGNYA:                                         │      │
│   │  - [0] selalu Date                                              │      │
│   │  - [1] selalu Home Team (string)                                │      │
│   │  - [3-4] selalu Goals (number)                                  │      │
│   │  - [5] selalu MatchResult                                       │      │
│   │  - Kalau salah urut, data tidak valid!                          │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 🎯 **Masalah: Union Type Array Tidak Ideal**

**Dari Transkrip:**
> "Now, the only issue is that if we treat this thing as an array, we would have to add an annotation that looked a little something like this. We would have to write out something like this is going to be date or string or number or match result. And then we could put on square brackets like so to indicate that this is going to be an array that has a date or a string or a number or a match result inside of it. This is not super ideal."

**Masalah dengan Union Type Array:**

```typescript
// ❌ Kurang ideal
type Row = Array<Date | string | number | MatchResult>;

const row: Row = [
  Date(2018, 9, 28),
  "Man United",
  "Chelsea",
  2,
  1,
  MatchResult.HomeWin,
  "M Arteta"
];

// Masalah:
row[0];  // Type: Date | string | number | MatchResult
// TypeScript tidak tahu ini Date!

row[3];  // Type: Date | string | number | MatchResult
// TypeScript tidak tahu ini number!

// Perlu type guard:
if (row[0] instanceof Date) {
  row[0].getFullYear();  // Baru bisa akses method Date
}
```

### 💡 **Solusi: Tuple Type**

**Dari Transkrip:**
> "So we did talk about another data structure available to us inside of TypeScript that can address this issue very well. You might remember that we spoke about tuples much earlier. So remember a tuple looks very similar to an array, but it's meant to organize elements inside of it in a very specific order."

**Kelebihan Tuple:**
- Urutan elemen TETAP
- Tipe spesifik untuk SETIAP posisi
- Tidak perlu type guard
- Full type-safe

### 🏗️ **Step 1: Buat Type Alias MatchData**

**Dari Transkrip:**
> "Now, you might recall the first thing we have to do to make use of a tuple is add in the tuple as a new type. So at the top of our file, we need to add in a new type definition or a type alias that describes the structure of the tuple we're going to be working with."

```typescript
// src/CsvFileReader.ts
import fs from 'fs';
import { dateStringToDate } from './utils';
import { MatchResult } from './MatchResult';

// Type alias untuk tuple
type MatchData = [
  Date,         // [0] - Date of match
  string,       // [1] - Home team
  string,       // [2] - Away team
  number,       // [3] - Home goals
  number,       // [4] - Away goals
  MatchResult,  // [5] - Match result
  string        // [6] - Referee
];

export class CsvFileReader {
  // ...
}
```

**Penjelasan:**
- `type MatchData = [...]` - Mendefinisikan type alias untuk tuple
- Setiap posisi memiliki tipe yang spesifik
- Urutan TETAP dan tidak boleh diubah

### 📋 **Struktur Tuple: MatchData**

```typescript
type MatchData = [
  Date,         // Position 0
  string,       // Position 1
  string,       // Position 2
  number,       // Position 3
  number,       // Position 4
  MatchResult,  // Position 5
  string        // Position 6
];
```

| Position | Type | Description | Example |
|----------|------|-------------|---------|
| 0 | `Date` | Tanggal pertandingan | `Date(2018, 9, 28)` |
| 1 | `string` | Tim tuan rumah | `"Man United"` |
| 2 | `string` | Tim tamu | `"Chelsea"` |
| 3 | `number` | Gol tuan rumah | `2` |
| 4 | `number` | Gol tim tamu | `1` |
| 5 | `MatchResult` | Hasil pertandingan | `MatchResult.HomeWin` |
| 6 | `string` | Wasit | `"M Arteta"` |

### 🔧 **Step 2: Update Return Type Map Function**

**Dari Transkrip:**
> "So we can go back down to our mapping statement. We're going to update this definition or this type annotation right here. So we're going to say that we're going to call this mapping function. We're going to take in and a row of or a array of strings. And then we're going to return something right here that has the exact same structure as the match data tuple."

```typescript
// src/CsvFileReader.ts
read(): void {
  this.data = fs
    .readFileSync(this.filename, { encoding: 'utf-8' })
    .split('\n')
    .map((row: string): string[] => row.split(','))
    .map((row: string[]): MatchData => {  // ← Return type: MatchData
      return [
        dateStringToDate(row[0]),
        row[1],
        row[2],
        parseInt(row[3]),
        parseInt(row[4]),
        row[5] as MatchResult,
        row[6]
      ];
    });
}
```

**Perubahan:**
- Sebelumnya: `any[]` (tidak type-safe)
- Sekarang: `MatchData` (fully type-safe)

### 🏠 **Step 3: Update Property Type**

**Dari Transkrip:**
> "So now the last thing we have to do is update our data property right here and change its type annotation because we are no longer going to be working with data that is a 2D array of strings. Instead, we've got an array of tuples."

**Sebelumnya:**
```typescript
export class CsvFileReader {
  data: string[][] = [];  // ← 2D array of strings
  // ...
}
```

**Sekarang:**
```typescript
export class CsvFileReader {
  data: MatchData[] = [];  // ← Array of MatchData tuples
  // ...
}
```

**Penjelasan Perubahan:**

```
string[][]  →  MatchData[]

Sebelum:
  string[][] = Array of Array of strings
  = [["28/10/2018", "Man United", ...], [...]]
    │          │
    │          └─→ string[]
    └─→ string[][]

Sekarang:
  MatchData[] = Array of MatchData tuples
  = [[Date, string, string, number, number, MatchResult, string], [...]]
     │                                                  │
     │                                                  └─→ MatchData
     └─→ MatchData[]
```

### ✅ **Verifikasi: Type Inference Berhasil**

**Dari Transkrip:**
> "If we now flip back over to index.ts. We can take a look at, say, reader, actually, let's write out a console log right here. We could do something like reader data and then put down our index notation. We can do something like zero. And when we write that out and hover over it, TypeScript should be telling us... So we're now getting the very first match inside there, and we're pulling out the first element which we know is going to be a date. So if we now hover over date of first match, we will see type inference kick in."

**Testing:**
```typescript
// src/index.ts
import { CsvFileReader } from './CsvFileReader';

const reader = new CsvFileReader('football.csv');
reader.read();

// Access first match, first element
const dateOfFirstMatch = reader.data[0][0];

// Hover over dateOfFirstMatch:
// TypeScript infers: Date ✅

console.log(dateOfFirstMatch.getFullYear());  // Works!
```

**Type Inference:**
- `reader.data[0]` → Type: `MatchData`
- `reader.data[0][0]` → Type: `Date` (bukan union type!)
- `reader.data[0][3]` → Type: `number`
- `reader.data[0][5]` → Type: `MatchResult`

### 🎯 **Kelebihan Tuple vs Union Array**

#### **Union Type Array (Sebelumnya)**

```typescript
type Row = Array<Date | string | number | MatchResult>;

const row: Row = [/* ... */];

row[0];  // Type: Date | string | number | MatchResult
// ❌ Tidak spesifik
// ❌ Perlu type guard
// ❌ Tidak bisa langsung akses method/property
```

#### **Tuple Type (Sekarang)** ✅

```typescript
type MatchData = [Date, string, string, number, number, MatchResult, string];

const row: MatchData = [/* ... */];

row[0];  // Type: Date
// ✅ Spesifik
// ✅ Tidak perlu type guard
// ✅ Bisa langsung akses method/property

row[0].getFullYear();  // ✅ Works!
row[3].toFixed(2);     // ✅ Works!
row[5] === MatchResult.HomeWin;  // ✅ Works!
```

---

## 4. Bedah Kode & Perbandingan

### A. Evolusi Type Definition

#### **Versi 1: string[][] (Awal)**
```typescript
export class CsvFileReader {
  data: string[][] = [];

  read(): void {
    this.data = fs
      .readFileSync(this.filename, { encoding: 'utf-8' })
      .split('\n')
      .map((row: string): string[] => row.split(','));
  }
}
```

**Masalah:**
- Semua string
- Tidak type-safe untuk angka dan tanggal

#### **Versi 2: any[] (Sementara)**
```typescript
export class CsvFileReader {
  data: any[][] = [];

  read(): void {
    this.data = fs
      .readFileSync(this.filename, { encoding: 'utf-8' })
      .split('\n')
      .map((row: string): string[] => row.split(','))
      .map((row: string[]): any[] => {
        return [
          dateStringToDate(row[0]),
          row[1],
          row[2],
          parseInt(row[3]),
          parseInt(row[4]),
          row[5] as MatchResult,
          row[6]
        ];
      });
  }
}
```

**Masalah:**
- Masih pakai `any`
- Tidak type-safe

#### **Versi 3: MatchData[] (Final) ✅**
```typescript
type MatchData = [
  Date, string, string, number, number, MatchResult, string
];

export class CsvFileReader {
  data: MatchData[] = [];

  read(): void {
    this.data = fs
      .readFileSync(this.filename, { encoding: 'utf-8' })
      .split('\n')
      .map((row: string): string[] => row.split(','))
      .map((row: string[]): MatchData => {
        return [
          dateStringToDate(row[0]),
          row[1],
          row[2],
          parseInt(row[3]),
          parseInt(row[4]),
          row[5] as MatchResult,
          row[6]
        ];
      });
  }
}
```

**Kelebihan:**
- ✅ Fully type-safe
- ✅ Tidak perlu type guard
- ✅ Type inference berfungsi sempurna

### B. Perbandingan: Akses Elemen

#### **Union Type Array**
```typescript
type Row = Array<Date | string | number | MatchResult>;
const row: Row = [/* ... */];

// Akses elemen
const date = row[0];  // Type: Date | string | number | MatchResult

// Perlu type guard
if (date instanceof Date) {
  console.log(date.getFullYear());  // ✅ Works setelah type guard
}

// Tidak bisa langsung
console.log(date.getFullYear());  // ❌ Error!
```

#### **Tuple Type**
```typescript
type MatchData = [Date, string, string, number, number, MatchResult, string];
const row: MatchData = [/* ... */];

// Akses elemen
const date = row[0];  // Type: Date (spesifik!)

// Bisa langsung akses
console.log(date.getFullYear());  // ✅ Works tanpa type guard!

const homeGoals = row[3];  // Type: number (spesifik!)
console.log(homeGoals * 2);  // ✅ Works!

const result = row[5];  // Type: MatchResult (spesifik!)
console.log(result === MatchResult.HomeWin);  // ✅ Works!
```

### C. Contoh Penggunaan Praktis

#### **Analisis Data dengan Tuple**

```typescript
// src/index.ts
import { CsvFileReader } from './CsvFileReader';

const reader = new CsvFileReader('football.csv');
reader.read();

// Contoh 1: Total gol dalam satu pertandingan
const firstMatch = reader.data[0];
const totalGoals = firstMatch[3] + firstMatch[4];  // Home + Away
// Type inference: firstMatch[3] = number, firstMatch[4] = number
console.log(`Total goals: ${totalGoals}`);  // ✅ Works!

// Contoh 2: Tanggal pertandingan
const matchDate = reader.data[0][0];
console.log(`Match date: ${matchDate.toDateString()}`);
// Type inference: matchDate = Date
// ✅ Bisa akses method Date!

// Contoh 3: Hasil pertandingan
const matchResult = reader.data[0][5];
if (matchResult === MatchResult.HomeWin) {
  console.log('Home team won!');
}
// Type inference: matchResult = MatchResult
// ✅ Bisa bandingkan dengan enum!

// Contoh 4: Nama tim
const homeTeam = reader.data[0][1];
const awayTeam = reader.data[0][2];
console.log(`${homeTeam} vs ${awayTeam}`);
// Type inference: homeTeam = string, awayTeam = string
// ✅ Bisa langsung gunakan sebagai string!
```

---

## 5. Common Mistakes & Best Practices

### ✅ DO: Use Tuple for Fixed-Order Data

```typescript
// ✅ BENAR: Tuple untuk data dengan urutan tetap
type MatchData = [
  Date, string, string, number, number, MatchResult, string
];
```

### ❌ DON'T: Use Union Array for Fixed-Order Data

```typescript
// ❌ KURANG IDEAL: Union array untuk data dengan urutan tetap
type MatchData = Array<Date | string | number | MatchResult>;
// Kehilangan informasi posisi
```

### ✅ DO: Match Tuple Order to Data Structure

```typescript
// ✅ BENAR: Urutan tuple sesuai dengan CSV
type MatchData = [
  Date,         // [0] - First column in CSV
  string,       // [1] - Second column
  string,       // [2] - Third column
  number,       // [3] - Fourth column
  number,       // [4] - Fifth column
  MatchResult,  // [5] - Sixth column
  string        // [6] - Seventh column
];
```

### ❌ DON'T: Scramble Tuple Order

```typescript
// ❌ SALAH: Urutan tuple tidak sesuai dengan CSV
type MatchData = [
  string,    // [0] - Harusnya Date
  number,    // [1] - Harusnya string
  Date,      // [2] - Harusnya string
  // ...
];
// Data tidak valid!
```

### ✅ DO: Use Type Alias for Complex Tuples

```typescript
// ✅ BENAR: Type alias untuk tuple yang kompleks
type MatchData = [
  Date, string, string, number, number, MatchResult, string
];

export class CsvFileReader {
  data: MatchData[] = [];
}
```

### ❌ DON'T: Inline Complex Tuple Types

```typescript
// ❌ KURANG JELAS: Tuple type inline
export class CsvFileReader {
  data: [Date, string, string, number, number, MatchResult, string][] = [];
}
// Sulit dibaca dan tidak reusable
```

### ✅ DO: Access Elements by Index

```typescript
// ✅ BENAR: Akses elemen dengan index
const date = match[0];     // Date
const homeTeam = match[1]; // string
const goals = match[3];    // number
```

### ❌ DON'T: Use Array Methods on Tuples

```typescript
// ❌ BERBAHAYA: Array method pada tuple
match.push('extra value');   // Tuple sekarang tidak valid!
match.pop();                  // Tuple sekarang tidak valid!
// Tuple harusnya fixed-length
```

---

## 6. Kesimpulan

### Apa yang Telah Kita Capai?

1. ✅ **Mengganti `any` dengan Tuple Type** - Type safety penuh
2. ✅ **Membuat Type Alias `MatchData`** - Struktur data yang jelas
3. ✅ **Update Property Type** - Dari `string[][]` ke `MatchData[]`
4. ✅ **Type Inference Berfungsi** - TypeScript tahu tipe setiap posisi
5. ✅ **Tidak Perlu Type Guard** - Langsung bisa akses method/property

### Prinsip yang Dipelajari

- **Tuple vs Array:** Tuple untuk urutan tetap, Array untuk urutan bebas
- **Type Alias:** Buat kode lebih readable dan reusable
- **Type Inference:** TypeScript bisa infer tipe dari tuple definition
- **Type Safety:** Tuple memberikan type safety tanpa type guard

### Perbedaan Utama: Array vs Tuple

| Karakteristik | Array | Tuple |
|---------------|-------|--------|
| Urutan elemen | Bebas | Tetap |
| Tipe elemen | Sama untuk semua | Spesifik per posisi |
| Length | Dinamis | Fixed |
| Type inference | Union type | Spesifik per index |
| Type guard | Diperlukan | Tidak diperlukan |

### Langkah Berikutnya

**Dari Transkrip:**
> "So this is definitely a good improvement. So let's take a quick pause right here. We're going to come back to the next video and move on to our next big issue."

**Status:** ✅ Type definition dengan tuple selesai! Data sekarang fully type-safe dan siap untuk analisis lebih lanjut.

### Ringkasan MatchData Tuple

```typescript
type MatchData = [
  Date,         // [0] Date of match
  string,       // [1] Home team
  string,       // [2] Away team
  number,       // [3] Home goals
  number,       // [4] Away goals
  MatchResult,  // [5] Match result
  string        // [6] Referee
];

export class CsvFileReader {
  data: MatchData[] = [];
  // Array of tuples, fully type-safe!
}
```
