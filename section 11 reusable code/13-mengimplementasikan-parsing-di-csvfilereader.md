# Mengimplementasikan Parsing Logic di CsvFileReader

## 1. Inti Pembahasan (TL;DR)
Kita mengimplementasikan logic parsing di dalam class `CsvFileReader` dengan menambahkan map kedua yang mengkonversi setiap nilai dalam array string ke tipe yang sesuai. Map pertama tetap split baris menjadi array string, map kedua mengkonversi: date string → Date object, goal strings → numbers, dan result string → MatchResult enum. Sementara menggunakan `any` sebagai return type yang akan diperbaiki di video berikutnya.

---

## 2. Visualisasi Konsep (Chaining Map)

### Alur Parsing: Dua Map Bertingkat

```
┌─────────────────────────────────────────────────────────────────────────────┐
│         ALUR PARSING: DUA MAP BERTINGKAT                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   FILE CSV CONTENT:                                                        │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  Date,HomeTeam,AwayTeam,HomeGoals,AwayGoals,Result,Referee     │      │
│   │  28/10/2018,Man United,Chelsea,2,1,H,M Arteta                  │      │
│   │  01/01/2020,Liverpool,Man United,3,0,A,M Oliver                 │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   READ METHOD:                                                             │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                  │      │
│   │  readFileSync('football.csv')                                   │      │
│   │    ↓                                                              │      │
│   │  split('\n')  ─────────────────────────────────────────────┐    │      │
│   │    │                                                         │    │      │
│   │    └─→ ["Date,HomeTeam,AwayTeam...",                           │    │      │
│   │         "28/10/2018,Man United,Chelsea...",                    │    │      │
│   │         "01/01/2020,Liverpool,Man United..."]                  │    │      │
│   │                                                             │    │      │
│   │  MAP 1: Split baris menjadi array string                     │    │      │
│   │  ─────────────────────────────────────────────────────────  │    │      │
│   │    │                                                         │    │      │
│   │    └─→ .map((row: string): string[] => row.split(','))       │    │      │
│   │        │                                                      │    │      │
│   │        └─→ [["28/10/2018","Man United","Chelsea","2","1","H","M Arteta"]    │
│   │             ["01/01/2020","Liverpool","Man United","3","0","A","M Oliver"]]  │
│   │                                                             │    │      │
│   │  MAP 2: Konversi setiap nilai ke tipe yang sesuai           │    │      │
│   │  ─────────────────────────────────────────────────────────  │    │      │
│   │    │                                                         │    │      │
│   │    └─→ .map((row: string[]): any[] => [                     │    │      │
│   │           dateStringToDate(row[0]),    → Date object         │    │      │
│   │           row[1],                      → string              │    │      │
│   │           row[2],                      → string              │    │      │
│   │           parseInt(row[3]),            → number              │    │      │
│   │           parseInt(row[4]),            → number              │    │      │
│   │           convertToEnum(row[5]),       → MatchResult         │    │      │
│   │           row[6]                       → string              │    │      │
│   │         ])                                                      │    │      │
│   │        │                                                      │    │      │
│   │        └─→ [[Date(2018,9,28),"Man United","Chelsea",2,1,MatchResult.H,"M Arteta"]    │
│   │             [Date(2020,0,1),"Liverpool","Man United",3,0,MatchResult.A,"M Oliver"]]   │
│   │                                                             │    │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Perbandingan: Sebelum vs Sesudah Parsing

```
┌─────────────────────────────────────────────────────────────────────────────┐
│      PERBANDINGAN: SEBELUM vs SESUDAH PARSING                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   SEBELUM PARSING (MAP 1 SAJA):                                            │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  [                                                                 │      │
│   │    ["28/10/2018", "Man United", "Chelsea", "2", "1", "H", "M Arteta"]  │      │
│   │    ["01/01/2020", "Liverpool", "Man United", "3", "0", "A", "M Oliver"] │      │
│   │  ]                                                                │      │
│   │                                                                   │      │
│   │  Type: string[][]  ← Semua elemen adalah string                  │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   SESUDAH PARSING (MAP 1 + MAP 2):                                         │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  [                                                                 │      │
│   │    [Date(2018,9,28), "Man United", "Chelsea", 2, 1, MatchResult.H, "M Arteta"]   │      │
│   │    [Date(2020,0,1), "Liverpool", "Man United", 3, 0, MatchResult.A, "M Oliver"]   │      │
│   │  ]                                                                │      │
│   │                                                                   │      │
│   │  Type: (Date | string | number | MatchResult)[][]  ← Mixed types │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   PERUBAHAN TIPE SETIAP KOLOM:                                             │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  Index  Kolom        Before        After         Conversion      │      │
│   │  ─────  ───────────  ──────────    ──────────    ──────────────  │      │
│   │    0    Date         string        Date          dateStringToDate │      │
│   │    1    Home Team    string        string        (no change)     │      │
│   │    2    Away Team    string        string        (no change)     │      │
│   │    3    Home Goals   string        number        parseInt        │      │
│   │    4    Away Goals   string        number        parseInt        │      │
│   │    5    Result       string        MatchResult   (todo)          │      │
│   │    6    Referee      string        string        (no change)     │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Structure: Chaining Map

```
┌─────────────────────────────────────────────────────────────────────────────┐
│            STRUCTURE: CHAINING MAP                                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   read(): void {                                                           │
│     this.data = fs                                                          │
│       .readFileSync(this.filename, { encoding: 'utf-8' })                  │
│       .split('\n')                    ← STEP 1: String → String[]         │
│       .map((row: string): string[] => row.split(','))     │                │
│       .map((row: string[]): any[] => [...])            ← STEP 2: Parsing   │
│   }                                                                        │
│                                                                             │
│   MAP 1: Split baris                                                       │
│   ─────────────────                                                         │
│   Input:  "28/10/2018,Man United,Chelsea,2,1,H,M Arteta"                   │
│   Output: ["28/10/2018", "Man United", "Chelsea", "2", "1", "H", "M Arteta"]│
│                                                                             │
│   MAP 2: Parsing values                                                    │
│   ─────────────────                                                         │
│   Input:  ["28/10/2018", "Man United", "Chelsea", "2", "1", "H", "M Arteta"]│
│   Output: [Date, "Man United", "Chelsea", 2, 1, MatchResult, "M Arteta"]   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 🎯 **Tujuan: Konversi Setiap Nilai ke Tipe yang Sesuai**

**Dari Transkrip:**
> "So now we can go through our CSV file reader and after we read some information out of the CSV file, we can now go through each individual row and convert each value inside of each of those rows into some appropriate type."

**Kenapa Perlu?**
- String date tidak bisa dimanipulasi → Butuh Date object
- String angka tidak bisa dihitung → Butuh number
- String result tidak type-safe → Butuh MatchResult enum

### 📥 **Step 1: Import Helper Function**

**Dari Transkrip:**
> "At the very top of this file, I'm going to import that helper we just created. So that's date string. To date. From the utils file."

```typescript
// src/CsvFileReader.ts
import fs from 'fs';
import { dateStringToDate } from './utils';  // ← Import helper function

export class CsvFileReader {
  data: string[][] = [];
  constructor(public filename: string) {}

  read(): void {
    // Implementation here
  }
}
```

### 🔗 **Step 2: Chaining Map - Kenapa Dua Map?**

**Dari Transkrip:**
> "So we could definitely add in some logic to the DOT map that already exists to take each element inside of each row and convert them. But I think that it might be just a little bit more clear to just use a separate map statement, because then we would know very well that this MAP statement is first going to split a single string row into an array of strings, and then the next map statement will do the actual conversion process for each of those values."

**Pilihan 1: Satu Map (Less Clear)**
```typescript
// ❌ Kurang jelas: Mixing split dan conversion logic
.readFileSync(...)
.split('\n')
.map((row: string): any[] => {
  const parts = row.split(',');
  return [
    dateStringToDate(parts[0]),  // Split + conversion in one map
    parts[1],
    parts[2],
    parseInt(parts[3]),
    // ...
  ];
});
```

**Pilihan 2: Dua Map (Lebih Clear) ✅**
```typescript
// ✅ Lebih jelas: Separation of concerns
.readFileSync(...)
.split('\n')
.map((row: string): string[] => row.split(','))       // MAP 1: Split
.map((row: string[]): any[] => {                      // MAP 2: Conversion
  return [
    dateStringToDate(row[0]),
    row[1],
    row[2],
    parseInt(row[3]),
    // ...
  ];
});
```

**Kelebihan Dua Map:**
- ✅ **Clarity:** Setiap map memiliki tanggung jawab yang jelas
- ✅ **Maintainability:** Lebih mudah dimodifikasi
- ✅ **Debugging:** Lebih mudah trace masalah

### 🔄 **Step 3: Implement Map Kedua dengan Any Type**

**Dari Transkrip:**
> "So right now, I'm going to cheat just a little bit and I'm going to put on any right there. Remember, in general, we don't ever want to use the any type, but I just want to get something working for right now and we're going to come back to that and really decide what we are returning from this function in just a moment."

```typescript
// src/CsvFileReader.ts
read(): void {
  this.data = fs
    .readFileSync(this.filename, { encoding: 'utf-8' })
    .split('\n')
    .map((row: string): string[] => row.split(','))
    .map((row: string[]): any[] => {  // ← Temporary: any type
      return [
        // Conversion logic here
      ];
    });
}
```

**Kenapa Pakai `any` Dulu?**
- ✅ Fokus ke logic parsing dulu
- ✅ Type definition akan diperbaiki nanti
- ✅ "Get it working first, then improve types"

### 📅 **Step 4: Konversi Date String → Date Object**

**Dari Transkrip:**
> "So our first element is going to be the converted date string. So we want to take in that first element, run it through that function we just put together and spit out the date on the other side. So I'm going to take date string. To date. And put in row at zero."

```typescript
.map((row: string[]): any[] => {
  return [
    dateStringToDate(row[0]),  // ← Index 0: Date
    // ...
  ];
});
```

**Penjelasan:**
- `row[0]` = "28/10/2018" (string)
- `dateStringToDate(row[0])` = Date(2018, 9, 28) (Date object)

### 📝 **Step 5: Biarkan String Tetap String**

**Dari Transkrip:**
> "So the next two elements we're not going to do any conversion on those are going to stay as strings. So the next element will be row at one. Then row it to."

```typescript
.map((row: string[]): any[] => {
  return [
    dateStringToDate(row[0]),  // Index 0: Date
    row[1],                    // Index 1: string (Home Team)
    row[2],                    // Index 2: string (Away Team)
    // ...
  ];
});
```

**Penjelasan:**
- `row[1]` = "Man United" (tetap string)
- `row[2]` = "Chelsea" (tetap string)
- Tidak perlu konversi

### 🔢 **Step 6: Konversi Goal Strings → Numbers**

**Dari Transkrip:**
> "Then three and four are going to be the number of goals scored. Right now they are strings. We need to turn them into numbers. To do that, we'll just use the parsing function again. So we'll do a pars int with Rowe at three. A percent with Roe at four."

```typescript
.map((row: string[]): any[] => {
  return [
    dateStringToDate(row[0]),  // Index 0: Date
    row[1],                    // Index 1: string (Home Team)
    row[2],                    // Index 2: string (Away Team)
    parseInt(row[3]),          // Index 3: number (Home Goals)
    parseInt(row[4]),          // Index 4: number (Away Goals)
    // ...
  ];
});
```

**Penjelasan:**
- `row[3]` = "2" (string) → `parseInt(row[3])` = 2 (number)
- `row[4]` = "1" (string) → `parseInt(row[4])` = 1 (number)

### 🏷️ **Step 7: Konversi Result String → MatchResult Enum**

**Dari Transkrip:**
> "Now the next one is going to be a little bit more challenging. We currently have a string inside of our row and we want to make sure it's really clear that this string is going to be one of the possible values of our match result enum."

**Status:** Belum selesai, akan dibahas di video berikutnya

```typescript
.map((row: string[]): any[] => {
  return [
    dateStringToDate(row[0]),
    row[1],
    row[2],
    parseInt(row[3]),
    parseInt(row[4]),
    // TODO: Convert row[5] to MatchResult enum
    // row[5] = "H" → MatchResult.HomeWin
    // row[5] = "A" → MatchResult.AwayWin
    // row[5] = "D" → MatchResult.Draw
    row[6],  // Index 6: string (Referee)
  ];
});
```

### 📋 **Step 8: Tambahkan Referee (Tetap String)**

**Dari Transkrip:**
> "And then if we need to convert it, well, we will convert it on the fly."

```typescript
.map((row: string[]): any[] => {
  return [
    dateStringToDate(row[0]),
    row[1],
    row[2],
    parseInt(row[3]),
    parseInt(row[4]),
    // row[5] - Match result (TODO)
    row[6],  // Index 6: string (Referee)
  ];
});
```

### ✅ **Implementasi Sementara (Sebelum MatchResult)**

```typescript
// src/CsvFileReader.ts
import fs from 'fs';
import { dateStringToDate } from './utils';

export class CsvFileReader {
  data: string[][] = [];
  constructor(public filename: string) {}

  read(): void {
    this.data = fs
      .readFileSync(this.filename, { encoding: 'utf-8' })
      .split('\n')
      .map((row: string): string[] => row.split(','))
      .map((row: string[]): any[] => {
        return [
          dateStringToDate(row[0]),  // Date object
          row[1],                    // Home Team (string)
          row[2],                    // Away Team (string)
          parseInt(row[3]),          // Home Goals (number)
          parseInt(row[4]),          // Away Goals (number)
          // row[5] - Match Result (TODO: convert to enum)
          row[6]                     // Referee (string)
        ];
      });
  }
}
```

---

## 4. Bedah Kode & Perbandingan

### A. Evolusi Kode: Step by Step

#### **Versi 1: Hanya Map 1 (Split)**
```typescript
// Sebelumnya
read(): void {
  this.data = fs
    .readFileSync(this.filename, { encoding: 'utf-8' })
    .split('\n')
    .map((row: string): string[] => row.split(','));
    // Hanya split, semua tetap string
}
```

**Output:**
```typescript
[
  ["28/10/2018", "Man United", "Chelsea", "2", "1", "H", "M Arteta"],
  // Semua string
]
```

#### **Versi 2: Map 1 + Map 2 (Parsing)**
```typescript
// Sekarang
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
        row[5],  // TODO: Convert to enum
        row[6]
      ];
    });
}
```

**Output:**
```typescript
[
  [Date(2018,9,28), "Man United", "Chelsea", 2, 1, "H", "M Arteta"],
  // Mixed types: Date, string, number
]
```

### B. Perbandingan: Single Map vs Double Map

#### **Option 1: Single Map (Less Clear)**
```typescript
// ❌ Satu map untuk split dan conversion
.readFileSync(...)
.split('\n')
.map((row: string): any[] => {
  const parts = row.split(',');
  return [
    dateStringToDate(parts[0]),
    parts[1],
    parts[2],
    parseInt(parts[3]),
    parseInt(parts[4]),
    parts[5],
    parts[6]
  ];
});
```

**Kekurangan:**
- ❌ Logic split dan conversion tercampur
- ❌ Lebih sulit dibaca
- ❌ Lebih sulit di-debug

#### **Option 2: Double Map (More Clear) ✅**
```typescript
// ✅ Dua map dengan tanggung jawab berbeda
.readFileSync(...)
.split('\n')
.map((row: string): string[] => row.split(','))       // MAP 1: Split
.map((row: string[]): any[] => {                      // MAP 2: Conversion
  return [
    dateStringToDate(row[0]),
    row[1],
    row[2],
    parseInt(row[3]),
    parseInt(row[4]),
    row[5],
    row[6]
  ];
});
```

**Kelebihan:**
- ✅ Separation of concerns
- ✅ Lebih mudah dibaca
- ✅ Lebih mudah di-debug
- ✅ Setiap map memiliki tanggung jawab yang jelas

### C. Tabel Konversi Setiap Kolom

| Index | Kolom | Input (String) | Conversion | Output Type | Fungsi |
|-------|-------|----------------|------------|-------------|---------|
| 0 | Date | `"28/10/2018"` | `dateStringToDate(row[0])` | `Date` | Helper function |
| 1 | Home Team | `"Man United"` | `row[1]` | `string` | No conversion |
| 2 | Away Team | `"Chelsea"` | `row[2]` | `string` | No conversion |
| 3 | Home Goals | `"2"` | `parseInt(row[3])` | `number` | Built-in function |
| 4 | Away Goals | `"1"` | `parseInt(row[4])` | `number` | Built-in function |
| 5 | Result | `"H"` | TODO | `MatchResult` | Will convert to enum |
| 6 | Referee | `"M Arteta"` | `row[6]` | `string` | No conversion |

### D. Visualisasi Transformasi Data

```
SINGLE ROW TRANSFORMATION:

INPUT (dari split):
┌─────────────────────────────────────────────────────────────────┐
│ ["28/10/2018", "Man United", "Chelsea", "2", "1", "H", "M Arteta"]│
│    │           │            │           │   │   │      │         │
│    │           │            │           │   │   │      └─→ Referee (string)         │
│    │           │            │           │   │   └────────→ Result (string → enum)   │
│    │           │            │           │   └────────────→ Away Goals (string → number)
│    │           │            │           └────────────────→ Home Goals (string → number)
│    │           │            └──────────────────────────→ Away Team (string)           │
│    │           └───────────────────────────────────────→ Home Team (string)          │
│    └──────────────────────────────────────────────────→ Date (string → Date)          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
OUTPUT (setelah conversion):
┌─────────────────────────────────────────────────────────────────┐
│ [Date(2018,9,28), "Man United", "Chelsea", 2, 1, MatchResult.H, "M Arteta"]│
│      │               │            │        │  │       │            │        │
│      │               │            │        │  │       │            └─→ Referee (string)     │
│      │               │            │        │  │       └───────────────→ Result (enum)        │
│      │               │            │        │  └──────────────────────→ Away Goals (number)   │
│      │               │            │        └─────────────────────────→ Home Goals (number)   │
│      │               │            └─────────────────────────────────→ Away Team (string)     │
│      │               └─────────────────────────────────────────────→ Home Team (string)     │
│      └─────────────────────────────────────────────────────────────→ Date (Date object)      │
└─────────────────────────────────────────────────────────────────┘
```

---

## 5. Common Mistakes & Best Practices

### ✅ DO: Separate Maps for Different Concerns

```typescript
// ✅ BENAR: Dua map dengan tanggung jawab berbeda
.map((row: string): string[] => row.split(','))       // Split
.map((row: string[]): any[] => convertRow(row));      // Convert
```

### ❌ DON'T: Mix Split and Conversion in One Map

```typescript
// ❌ KURANG JELAS: Split dan conversion tercampur
.map((row: string): any[] => {
  const parts = row.split(',');
  return [convert(parts[0]), parts[1], ...];
});
```

### ✅ DO: Use Temporary `any` to Get Working First

```typescript
// ✅ BENAR: Fokus logic dulu, type nanti
.map((row: string[]): any[] => {
  return [/* conversion logic */];
});
// Nanti akan diperbaiki ke proper type
```

### ❌ DON'T: Get Bogged Down by Types Initially

```typescript
// ❌ TERLALU COMPLEX: Terlalu fokus ke type sebelum logic jalan
.map((row: string[]): [Date, string, string, number, number, MatchResult, string] => {
  return [/* complex logic */];
});
```

### ✅ DO: Parse Numbers with parseInt

```typescript
// ✅ BENAR: Gunakan parseInt untuk string → number
parseInt(row[3])  // "2" → 2
parseInt(row[4])  // "1" → 1
```

### ❌ DON'T: Leave Numbers as Strings

```typescript
// ❌ SALAH: Tidak parse numbers
row[3]  // "2" (tetap string, tidak bisa dihitung)
row[4]  // "1" (tetap string, tidak bisa dihitung)
```

### ✅ DO: Use Helper Functions

```typescript
// ✅ BENAR: Gunakan helper function untuk complex parsing
dateStringToDate(row[0])  // Reusable, testable, clear
```

### ❌ DON'T: Inline Complex Logic

```typescript
// ❌ KURANG JELAS: Logic parsing inline
new Date(
  parseInt(row[0].split('/')[2]),
  parseInt(row[0].split('/')[1]) - 1,
  parseInt(row[0].split('/')[0])
)
// Sulit dibaca dan tidak reusable
```

---

## 6. Kesimpulan

### Apa yang Telah Kita Capai?

1. ✅ **Import Helper Function** - `dateStringToDate` di-import dari utils
2. ✅ **Implement Chaining Maps** - Map 1 untuk split, Map 2 untuk conversion
3. ✅ **Convert Date Strings** - "28/10/2018" → Date object
4. ✅ **Convert Goal Strings** - "2" dan "1" → numbers
5. ✅ **Keep Strings as Strings** - Team names dan referee tetap string
6. ⏳ **Match Result Conversion** - Akan dibahas di video berikutnya

### Prinsip yang Dipelajari

- **Separation of Concerns:** Dua map dengan tanggung jawab berbeda
- **Incremental Development:** Gunakan `any` dulu, perbaiki type nanti
- **Helper Functions:** Reusable parsing logic

### Langkah Berikutnya

**Dari Transkrip:**
> "So to convert a string into one of the values from our match result enum, we first need to get access to the enum type definition inside this file. Now that's going to be just a little bit of a process."

**Rencana:**
- Import `MatchResult` enum ke `CsvFileReader`
- Implement konversi string "H", "A", "D" ke `MatchResult.HomeWin`, `MatchResult.AwayWin`, `MatchResult.Draw`
- Update return type dari `any` ke proper tuple type

**Status:** ✅ Date dan Goals parsing selesai! Menunggu implementasi MatchResult conversion.
