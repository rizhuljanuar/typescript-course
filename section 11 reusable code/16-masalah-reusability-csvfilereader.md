# Masalah Reusability: CsvFileReader Tidak Lagi Reusable

## 1. Inti Pembahasan (TL;DR)
Setelah refactor ke `MatchData` tuple, class `CsvFileReader` **TIDAK LAGI REUSABLE**. Class sekarang terikat pada struktur CSV spesifik (football match data) dan tidak bisa dipakai untuk CSV file dengan struktur berbeda. Ada 2 alasan awal membuat class ini: (1) Bisa ganti data source (CSV → API) tanpa delete banyak kode, (2) Reusable untuk project lain yang butuh baca CSV. Kita akan melakukan refactor dengan 2 pendekatan berbeda untuk membuatnya reusable lagi. Sebelum mulai, kita backup file `CsvFileReader.ts` ke `CsvFileReader.backup.ts`.

---

## 2. Visualisasi Konsep (Reusability Problem)

### Alasan Awal Membuat CsvFileReader

```
┌─────────────────────────────────────────────────────────────────────────────┐
│      ALASAN AWAL MEMBUAT CSVFILEREADER CLASS                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ALASAN 1: Mudah Ganti Data Source                                        │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                  │      │
│   │  Tanpa Class:                                                    │      │
│   │  ┌─────────────────────────────────────────────────────────┐    │      │
│   │  │  const matches = fs                                      │    │      │
│   │  │    .readFileSync('football.csv')                        │    │      │
│   │  │    .split('\n')                                         │    │      │
│   │  │    .map(row => row.split(','));                         │    │      │
│   │  │                                                          │    │      │
│   │  │  // ... 20 baris logic analisis ...                      │    │      │
│   │  └─────────────────────────────────────────────────────────┘    │      │
│   │                                                                  │      │
│   │  ❌ Masalah: Kalau mau ganti ke API, harus DELETE 20+ baris!    │      │
│   │                                                                  │      │
│   │  Dengan Class:                                                   │      │
│   │  ┌─────────────────────────────────────────────────────────┐    │      │
│   │  │  const reader = new CsvFileReader('football.csv');       │    │      │
│   │  │  reader.read();                                          │    │      │
│   │  │                                                          │    │      │
│   │  │  // ... logic analisis ...                               │    │      │
│   │  │                                                          │    │      │
│   │  │  // Ganti ke API? Hapus 2 baris ini:                     │    │      │
│   │  │  // const reader = new CsvFileReader('football.csv');    │    │      │
│   │  │  // reader.read();                                        │    │      │
│   │  └─────────────────────────────────────────────────────────┘    │      │
│   │                                                                  │      │
│   │  ✅ Kelebihan: Mudah ganti data source!                        │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   ALASAN 2: Reusable untuk Project Lain                                   │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                  │      │
│   │  Project 1: Football Analysis                                   │      │
│   │  const reader = new CsvFileReader('football.csv');              │      │
│   │  reader.read();                                                 │      │
│   │                                                                  │      │
│   │  Project 2: Sales Data                                          │      │
│   │  const reader = new CsvFileReader('sales.csv');                 │      │
│   │  reader.read();                                                 │      │
│   │                                                                  │      │
│   │  Project 3: Weather Data                                        │      │
│   │  const reader = new CsvFileReader('weather.csv');               │      │
│   │  reader.read();                                                 │      │
│   │                                                                  │      │
│   │  ✅ Kelebihan: Satu class untuk semua CSV files!               │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Masalah: CsvFileReader Tidak Reusable Lagi

```
┌─────────────────────────────────────────────────────────────────────────────┐
│         MASALAH: CSVFILEREADER TIDAK LAGI REUSABLE                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   SETELAH REFACTOR KE MATCHDATA:                                           │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  // src/CsvFileReader.ts                                        │      │
│   │                                                                  │      │
│   │  type MatchData = [                                              │      │
│   │    Date, string, string, number, number, MatchResult, string    │      │
│   │  ];                                                              │      │
│   │                                                                  │      │
│   │  export class CsvFileReader {                                    │      │
│   │    data: MatchData[] = [];  ← Hardcoded ke MatchData!           │      │
│   │                                                                  │      │
│   │    read(): void {                                                │      │
│   │      this.data = fs                                              │      │
│   │        .readFileSync(this.filename, { encoding: 'utf-8' })      │      │
│   │        .split('\n')                                              │      │
│   │        .map((row: string): string[] => row.split(','))          │      │
│   │        .map((row: string[]): MatchData => {  ← Hardcoded!       │      │
│   │          return [                                                 │      │
│   │            dateStringToDate(row[0]),   ← Football-specific       │      │
│   │            row[1],                   ← Football-specific         │      │
│   │            row[2],                   ← Football-specific         │      │
│   │            parseInt(row[3]),         ← Football-specific         │      │
│   │            parseInt(row[4]),         ← Football-specific         │      │
│   │            row[5] as MatchResult,    ← Football-specific!        │      │
│   │            row[6]                    ← Football-specific         │      │
│   │          ];                                                        │      │
│   │        });                                                          │      │
│   │    }                                                                │      │
│   │  }                                                                  │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   ❌ MASALAH UTAMA:                                                        │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  1. TERIKAT KE STRUKTUR FOOTBALL MATCH                           │      │
│   │     - MatchData tuple hanya untuk football                       │      │
│   │     - Conversion logic hanya untuk football                      │      │
│   │     - Tidak bisa dipakai untuk CSV lain!                        │      │
│   │                                                                  │      │
│   │  2. TIDAK FLEKSIBEL                                              │      │
│   │     - Kalau CSV struktur berubah, harus edit class               │      │
│   │     - Tidak generic, sangat spesifik                            │      │
│   │                                                                  │      │
│   │  3. MELANGGAR PRINSIP REUSABILITY                                │      │
│   │     - Tidak bisa dipakai di project lain                        │      │
│   │     - Tidak bisa dipakai untuk CSV file lain                    │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Contoh: Gagal Reuse untuk CSV Berbeda

```
┌─────────────────────────────────────────────────────────────────────────────┐
│      CONTOH KEGAGALAN REUSE UNTUK CSV BERBEDA                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   CSV 1: Football Matches (BISA DIPAKAI)                                   │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  Date,HomeTeam,AwayTeam,HomeGoals,AwayGoals,Result,Referee     │      │
│   │  28/10/2018,Man United,Chelsea,2,1,H,M Arteta                  │      │
│   │  01/01/2020,Liverpool,Man United,3,0,A,M Oliver                 │      │
│   │                                                                  │      │
│   │  ✅ WORKS! Struktur sesuai dengan MatchData tuple               │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   CSV 2: Sales Data (TIDAK BISA DIPAKAI)                                   │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  Date,Product,Category,Quantity,Price,Total,Customer            │      │
│   │  2024-01-15,Laptop,Elec,1,999.99,999.99,John Doe                │      │
│   │  2024-01-16,Mouse,Elec,5,29.99,149.95,Jane Smith                │      │
│   │                                                                  │      │
│   │  ❌ FAILS! Struktur berbeda:                                     │      │
│   │     - Index 3: Quantity (bukan Home Goals)                      │      │
│   │     - Index 5: Total (bukan MatchResult)                        │      │
│   │     - Parse salah: parseInt(Total) akan error!                  │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   CSV 3: Weather Data (TIDAK BISA DIPAKAI)                                 │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  Date,City,Temperature,Humidity,WindSpeed,Condition             │      │
│   │  2024-01-15,Jakarta,32,80,15,Sunny                               │      │
│   │  2024-01-16,Bandung,28,85,10,Cloudy                             │      │
│   │                                                                  │      │
│   │  ❌ FAILS! Struktur berbeda:                                     │      │
│   │     - Index 5: Condition (bukan MatchResult enum)               │      │
│   │     - "Sunny" as MatchResult akan error!                        │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   KESIMPULAN:                                                              │
│   Class CsvFileReader sekarang HANYA bisa dipakai untuk football.csv!     │
│   Tidak reusable untuk CSV file lain!                                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Rencana Solusi: Dua Pendekatan Refactor

```
┌─────────────────────────────────────────────────────────────────────────────┐
│         RENCANA SOLUSI: DUA PENDAKATAN REFACTOR                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   TUJUAN:                                                                  │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  Membuat CsvFileReader reusable lagi untuk:                      │      │
│   │  1. Semua jenis CSV file (struktur berbeda)                     │      │
│   │  2. Semua project yang butuh baca CSV                            │      │
│   │                                                                  │      │
│   │  TAPI tetap mempertahankan:                                      │      │
│   │  1. MatchData tuple (untuk football analysis)                   │      │
│   │  2. Conversion logic (parsing Date, number, enum)               │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   PENDAKATAN 1: Generic Class (akan dibahas di video berikutnya)          │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  Strategy: Buat class GENERIC                                   │      │
│   │                                                                  │      │
│   │  class CsvFileReader<T> {                                       │      │
│   │    data: T[] = [];                                              │      │
│   │    read(): void { ... }                                         │      │
│   │  }                                                              │      │
│   │                                                                  │      │
│   │  ✅ Kelebihan:                                                   │      │
│   │  - Satu class bisa handle semua jenis CSV                      │      │
│   │  - Type-safe dengan Generics                                    │      │
│   │  - Flexible dan reusable                                        │      │
│   │                                                                  │      │
│   │  Cara Pakai:                                                     │      │
│   │  const reader = new CsvFileReader<MatchData>('football.csv');  │      │
│   │  const reader = new CsvFileReader<SalesData>('sales.csv');      │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   PENDAKATAN 2: Composition / Inheritance (akan dibahas nanti)             │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  Strategy: Pisah base class dan subclass                        │      │
│   │                                                                  │      │
│   │  class CsvFileReader {                                          │      │
│   │    data: string[][] = [];  ← Generic CSV reading               │      │
│   │    read(): void { ... }                                         │      │
│   │  }                                                              │      │
│   │                                                                  │      │
│   │  class MatchReader extends CsvFileReader {                     │      │
│   │    // Football-specific parsing logic                          │      │
│   │  }                                                              │      │
│   │                                                                  │      │
│   │  ✅ Kelebihan:                                                   │      │
│   │  - Separation of concerns                                      │      │
│   │  - Base class reusable, subclass spesifik                     │      │
│   │  - OOP principles                                              │      │
│   │                                                                  │      │
│   │  Cara Pakai:                                                     │      │
│   │  const reader = new MatchReader('football.csv');               │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   PERBANDINGAN PENDAKATAN:                                                 │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  Generic Class                    Inheritance/Composition       │      │
│   │  ──────────────────                ──────────────────────        │      │
│   │  Satu class fleksible              Multiple class                │      │
│   │  Type parameter <T>                 Base + subclass              │      │
│   │  Lebih concise                     Lebih explicit               │      │
│   │  Modern TypeScript                 Traditional OOP               │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Backup File

```
┌─────────────────────────────────────────────────────────────────────────────┐
│            BACKUP: CSVFILEREADER.BACKUP.TS                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Kenapa Backup?                                                            │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  - Kita akan mencoba 2 pendekatan refactor berbeda              │      │
│   │  - Perlu simpan kode saat ini sebagai starting point            │      │
│   │  - Backup akan dipakai untuk pendekatan kedua                   │      │
│   │                                                                  │      │
│   │  Cara backup:                                                    │      │
│   │  1. Copy semua kode dari CsvFileReader.ts                       │      │
│   │  2. Paste ke file baru: CsvFileReader.backup.ts                 │      │
│   │  3. Simpan dan tutup file backup                                │      │
│   │                                                                  │      │
│   │  Struktur file:                                                 │      │
│   │  src/                                                           │      │
│   │  ├── CsvFileReader.ts          ← Akan di-refactor (Pendekatan 1)│      │
│   │  ├── CsvFileReader.backup.ts  ← Backup kode saat ini           │      │
│   │  ├── MatchResult.ts                                            │      │
│   │  └── utils.ts                                                   │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 🎯 **Review: Kenapa Membuat CsvFileReader?**

**Dari Transkrip:**
> "There were two big reasons we created this thing. The first one, we had said that we wanted to have a reusable source of information into our program. So at some future point in time, we might decide to get information about these different football matches from some outside API."

**Alasan 1: Mudah Ganti Data Source**
- Tanpa class: Logic CSV reading tercampur dengan analisis
- Kalau mau ganti ke API: Harus delete 20+ baris kode
- Dengan class: Hapus 2 baris (new CsvFileReader + read)

**Dari Transkrip:**
> "The other big reason we created this class was so that we would have a class that could be used on future projects as well to open up CSV files and read information from them. So we wanted to be able to use this class on different types of CSV files as well."

**Alasan 2: Reusable untuk Project Lain**
- Satu class untuk semua jenis CSV file
- Bisa dipakai di project lain (Sales, Weather, dll)
- Generic CSV reading logic

### ❌ **Masalah: Setelah Refactor ke MatchData**

**Dari Transkrip:**
> "So I now have a big question for you. Do you think, given the refactor we just did around match data and this mapping function down here, do you think this class is still reusable? Well, I would definitely say no, without a doubt. No, this thing is not reusable."

**Kenapa Tidak Reusable?**

```typescript
// src/CsvFileReader.ts
type MatchData = [
  Date, string, string, number, number, MatchResult, string
];

export class CsvFileReader {
  data: MatchData[] = [];  // ← Hardcoded ke MatchData

  read(): void {
    this.data = fs
      .readFileSync(this.filename, { encoding: 'utf-8' })
      .split('\n')
      .map((row: string): string[] => row.split(','))
      .map((row: string[]): MatchData => {  // ← Hardcoded ke MatchData
        return [
          dateStringToDate(row[0]),   // Football-specific
          row[1],                     // Football-specific
          row[2],                     // Football-specific
          parseInt(row[3]),           // Football-specific
          parseInt(row[4]),           // Football-specific
          row[5] as MatchResult,      // Football-specific!
          row[6]                      // Football-specific
        ];
      });
  }
}
```

**Masalah:**
1. **Terikat ke MatchData:** Type property dan return type hardcoded ke `MatchData`
2. **Conversion logic spesifik:** Parsing logic hanya untuk football match
3. **Tidak fleksibel:** Tidak bisa handle CSV dengan struktur berbeda

### 🔍 **Analisis: Referensi ke MatchData**

**Dari Transkrip:**
> "And the reason for that is that we now have a ton of references to match data. And this conversion function right here as well. So this class is now only going to work when we have a CSV file of exactly this structure, namely a date, a string, a string, a number, a number and then a character that is either an H and A or a D and then a string on the very end."

**Referensi ke MatchData di CsvFileReader:**

| Lokasi | Referensi | Masalah |
|--------|-----------|---------|
| Property type | `data: MatchData[]` | Hardcoded ke MatchData tuple |
| Map return type | `: MatchData` | Harus return MatchData |
| Conversion logic | `dateStringToDate(row[0])` | Football-specific parsing |
| Conversion logic | `row[5] as MatchResult` | Football-specific enum |

**Struktur CSV yang Di-hardcode:**
```
[0] Date string → Date object
[1] String → String (Home Team)
[2] String → String (Away Team)
[3] String → Number (Home Goals)
[4] String → Number (Away Goals)
[5] String → MatchResult enum
[6] String → String (Referee)
```

### 📋 **Contoh Kegagalan Reuse**

**Dari Transkrip:**
> "If our CSV file structure ever changes from this, we would have to open up this class and start making some changes. So I would say that our class is no longer reusable. We cannot make use of this on future projects."

#### **Contoh 1: Sales CSV (Gagal)**

```csv
Date,Product,Category,Quantity,Price,Total,Customer
2024-01-15,Laptop,Elec,1,999.99,999.99,John Doe
2024-01-16,Mouse,Elec,5,29.99,149.95,Jane Smith
```

**Jika dipaksa pakai CsvFileReader:**

```typescript
const reader = new CsvFileReader('sales.csv');
reader.read();

// Akan terjadi masalah:
// - row[0] = "2024-01-15" → dateStringToDate() ✅ Works (kebetulan)
// - row[1] = "Laptop" → string ✅ Works
// - row[3] = "1" → parseInt(row[3]) ✅ Works (kebetulan)
// - row[4] = "999.99" → parseInt(row[4]) ❌ Error! Hasil: 999 (hilang .99)
// - row[5] = "999.99" → row[5] as MatchResult ❌ Error! "999.99" bukan "H"/"A"/"D"
```

#### **Contoh 2: Weather CSV (Gagal)**

```csv
Date,City,Temperature,Humidity,WindSpeed,Condition
2024-01-15,Jakarta,32,80,15,Sunny
2024-01-16,Bandung,28,85,10,Cloudy
```

**Jika dipaksa pakai CsvFileReader:**

```typescript
const reader = new CsvFileReader('weather.csv');
reader.read();

// Akan terjadi masalah:
// - row[5] = "Sunny" → row[5] as MatchResult ❌ Error!
//   "Sunny" tidak valid sebagai MatchResult enum (hanya "H", "A", "D")
```

### 💡 **Solusi: Refactor dengan 2 Pendekatan**

**Dari Transkrip:**
> "So in this video and the next couple, I want to start to refactor this thing and make it reusable again. I still want to have the idea of match data like that's very valuable. I still want to have the match data tuple and I still want to have this conversion logic, but I want to have it somewhere else."

**Tujuan Refactor:**
1. ✅ CsvFileReader reusable untuk semua jenis CSV
2. ✅ MatchData tetap ada (untuk football analysis)
3. ✅ Conversion logic tetap ada (tapi dipindah)
4. ✅ Flexible dan bisa dipakai di project lain

### 💾 **Step: Buat Backup File**

**Dari Transkrip:**
> "Now, before we get started, I want to do one quick thing here. I want to make a quick backup of our CSV file reader. We could do this using git, but honestly it would be a lot easier if we just created a new file and did a little bit of copy paste. So inside of my CRC directory, I'm going to make a new file called CSV File Reader. Back. Stands for backup."

```bash
# Di terminal (tapi kita akan create file langsung)
touch src/CsvFileReader.backup.ts
```

```typescript
// src/CsvFileReader.backup.ts
import fs from 'fs';
import { dateStringToDate } from './utils';
import { MatchResult } from './MatchResult';

type MatchData = [
  Date,
  string,
  string,
  number,
  number,
  MatchResult,
  string
];

export class CsvFileReader {
  data: MatchData[] = [];

  constructor(public filename: string) {}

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

**Kenapa Backup?**
- Untuk pendekatan refactor kedua (nanti)
- Kalau refactor pertama gagal, bisa revert
- Membandingkan dua pendekatan refactor

### 📊 **Pendekatan Refactor yang Akan Dibahas**

#### **Pendekatan 1: Generic Class (Next Video)**

```typescript
// Akan dibahas di video berikutnya
class CsvFileReader<T> {
  data: T[] = [];
  
  constructor(
    public filename: string,
    private converter: (row: string[]) => T  // Conversion function
  ) {}
  
  read(): void {
    this.data = fs
      .readFileSync(this.filename, { encoding: 'utf-8' })
      .split('\n')
      .map((row: string): string[] => row.split(','))
      .map(this.converter);  // Gunakan converter function
  }
}

// Penggunaan:
const reader = new CsvFileReader<MatchData>(
  'football.csv',
  (row: string[]): MatchData => [
    dateStringToDate(row[0]),
    row[1],
    row[2],
    parseInt(row[3]),
    parseInt(row[4]),
    row[5] as MatchResult,
    row[6]
  ]
);
```

#### **Pendekatan 2: Inheritance/Composition (Nanti)**

```typescript
// Akan dibahas setelah pendekatan 1
class CsvFileReader {
  data: string[][] = [];
  
  constructor(public filename: string) {}
  
  read(): void {
    this.data = fs
      .readFileSync(this.filename, { encoding: 'utf-8' })
      .split('\n')
      .map((row: string): string[] => row.split(','));
  }
}

class MatchReader extends CsvFileReader {
  matchData: MatchData[] = [];
  
  read(): void {
    super.read();
    this.matchData = this.data.map((row: string[]): MatchData => [
      dateStringToDate(row[0]),
      row[1],
      row[2],
      parseInt(row[3]),
      parseInt(row[4]),
      row[5] as MatchResult,
      row[6]
    ]);
  }
}
```

---

## 4. Bedah Kode & Perbandingan

### A. CsvFileReader Saat Ini (Tidak Reusable)

```typescript
// src/CsvFileReader.ts
import fs from 'fs';
import { dateStringToDate } from './utils';
import { MatchResult } from './MatchResult';

type MatchData = [
  Date, string, string, number, number, MatchResult, string
];

export class CsvFileReader {
  data: MatchData[] = [];  // ← PROBLEM: Hardcoded type

  constructor(public filename: string) {}

  read(): void {
    this.data = fs
      .readFileSync(this.filename, { encoding: 'utf-8' })
      .split('\n')
      .map((row: string): string[] => row.split(','))
      .map((row: string[]): MatchData => {  // ← PROBLEM: Hardcoded type
        return [
          dateStringToDate(row[0]),   // ← PROBLEM: Football-specific
          row[1],
          row[2],
          parseInt(row[3]),
          parseInt(row[4]),
          row[5] as MatchResult,      // ← PROBLEM: Football-specific!
          row[6]
        ];
      });
  }
}
```

**Masalah:**
- ❌ Tidak reusable untuk CSV lain
- ❌ Terikat ke struktur football match
- ❌ Conversion logic tercampur dengan reading logic

### B. Penggunaan di Berbagai Project

#### **Project 1: Football Analysis (Works) ✅**

```typescript
// src/index.ts
import { CsvFileReader } from './CsvFileReader';

const reader = new CsvFileReader('football.csv');
reader.read();

// ✅ WORKS! Struktur CSV sesuai dengan MatchData
const firstMatch = reader.data[0];
console.log(firstMatch[0].getFullYear());  // Date methods work!
console.log(firstMatch[3] + firstMatch[4]); // Number operations work!
```

#### **Project 2: Sales Analysis (Fails) ❌**

```typescript
// src/sales.ts
import { CsvFileReader } from './CsvFileReader';

const reader = new CsvFileReader('sales.csv');
reader.read();

// ❌ FAILS! Struktur CSV berbeda
const firstSale = reader.data[0];
// row[5] = "999.99" → row[5] as MatchResult → ERROR!
// "999.99" tidak valid sebagai MatchResult enum
```

#### **Project 3: Weather Analysis (Fails) ❌**

```typescript
// src/weather.ts
import { CsvFileReader } from './CsvFileReader';

const reader = new CsvFileReader('weather.csv');
reader.read();

// ❌ FAILS! Struktur CSV berbeda
const firstDay = reader.data[0];
// row[5] = "Sunny" → row[5] as MatchResult → ERROR!
// "Sunny" tidak valid sebagai MatchResult enum
```

### C. Perbandingan: Reusable vs Tidak Reusable

| Kriteria | Versi Awal (Reusable) | Versi MatchData (Tidak Reusable) |
|----------|----------------------|----------------------------------|
| Baca CSV apa saja? | ✅ Ya | ❌ Hanya football |
| Perlu edit class untuk CSV baru? | ❌ Tidak | ✅ Ya |
| Bisa dipakai di project lain? | ✅ Ya | ❌ Tidak |
| Type-safe? | ❌ Tidak (`string[][]`) | ✅ Ya (`MatchData[]`) |
| Flexible? | ✅ Ya | ❌ Tidak |

---

## 5. Common Mistakes & Best Practices

### ✅ DO: Create Backup Before Major Refactor

```typescript
// ✅ BENAR: Backup sebelum refactor
// CsvFileReader.backup.ts
export class CsvFileReader {
  // Original implementation
}
```

### ❌ DON'T: Refactor Without Backup

```typescript
// ❌ SALAH: Langsung refactor tanpa backup
// Kalau salah, harus nulis ulang dari awal!
```

### ✅ DO: Identify Reusability Issues

```typescript
// ✅ BENAR: Sadar bahwa class tidak reusable
// "Hmm, class ini terikat ke MatchData. Tidak bisa dipakai untuk CSV lain."
```

### ❌ DON'T: Ignore Hardcoded Types

```typescript
// ❌ SALAH: Abaikan hardcoded types
// "Ah, nanti saja dipikirin."
// Masalah akan makin rumit nanti!
```

### ✅ DO: Plan Multiple Refactor Approaches

```typescript
// ✅ BENAR: Rencanakan beberapa pendekatan
// Pendekatan 1: Generic class
// Pendekatan 2: Inheritance/composition
// Bandingkan dan pilih yang terbaik
```

### ❌ DON'T: Rush into First Solution

```typescript
// ❌ SALAH: Langsung ambil solusi pertama
// Pendekatan yang terbaik belum tentu yang pertama
```

---

## 6. Kesimpulan

### Apa yang Telah Kita Identifikasi?

1. ✅ **Masalah Ditemukan:** CsvFileReader tidak lagi reusable setelah refactor ke MatchData
2. ✅ **Analisis Selesai:** Class terikat ke struktur football match spesifik
3. ✅ **Backup Dibuat:** CsvFileReader.backup.ts untuk keperluan refactor
4. ✅ **Rencana Disusun:** Akan coba 2 pendekatan refactor berbeda

### Masalah Utama

**CsvFileReader Tidak Reusable Karena:**
- Property type hardcoded ke `MatchData[]`
- Return type hardcoded ke `MatchData`
- Conversion logic spesifik untuk football match
- Tidak bisa handle CSV dengan struktur berbeda

### Dua Pendekatan Refactor

| Pendekatan | Konsep | Kelebihan |
|------------|--------|-----------|
| **Generic Class** | Type parameter `<T>` | Satu class fleksibel |
| **Inheritance/Composition** | Base class + subclass | Separation of concerns |

### Langkah Berikutnya

**Dari Transkrip:**
> "So now we understand the goal. Let's take a quick pause right here. When we come back in the next video, we're going to start to refactor this class into the first reusable version."

**Rencana:**
1. **Pendekatan 1 (Next Video):** Generic class dengan type parameter
2. **Pendekatan 2 (Nanti):** Inheritance/composition pattern
3. **Perbandingan:** Evaluasi kelebihan dan kekurangan masing-masing

**Status:** ✅ Masalah identifikasi selesai! Backup siap. Siap refactor dengan pendekatan pertama (Generic Class).

### Struktur File Saat Ini

```
src/
├── CsvFileReader.ts          ← Akan di-refactor (Pendekatan 1: Generic)
├── CsvFileReader.backup.ts  ← Backup kode saat ini (untuk Pendekatan 2)
├── MatchResult.ts
├── utils.ts
└── index.ts
```
