# Refactor CSVFileReader: Menjadi 100% Generic dan Reusable

## 1. Inti Pembahasan (TL;DR)
Tujuan utama refactor ini adalah membuat `CSVFileReader` menjadi **100% standalone dan reusable** dengan memindahkan semua logika yang berhubungan dengan `Match` ke `MatchReader`. `CSVFileReader` sekarang hanya fokus pada membaca file CSV dan mengembalikan data mentah (string[][]), tanpa ada referensi sama sekali ke Match, MatchData, MatchResult, atau fungsi parsing tanggal. Ini membuat `CSVFileReader` bisa digunakan untuk proyek lain yang membutuhkan pembaca CSV.

---

## 2. Visualisasi Konsep (Pemisahan Tanggung Jawab)

### Sebelum Refactor (CSVFileReader Campur Aduk)
```
┌─────────────────────────────────────────────────┐
│          CSVFileReader (LAMA)                   │
├─────────────────────────────────────────────────┤
│                                                 │
│  ├── import { dateStringToDate }                │ ← Tidak seharusnya ada
│  ├── import { MatchResult }                     │ ← Tidak seharusnya ada
│  ├── type MatchData = [...]                     │ ← Tidak seharusnya ada
│  ├── data: MatchData[]                          │ ← Tidak seharusnya ada
│  ├── read()                                     │ ✓ Boleh ada
│  └── .map(row => [...])                         │ ← Tidak seharusnya ada
│      (parsing Match data)                       │   (Logic Match)
│                                                 │
└─────────────────────────────────────────────────┘
         ❌ TIDAK REUSABLE - Terikat dengan Match
```

### Sesudah Refactor (CSVFileReader Generic)
```
┌─────────────────────────────────────────────────┐
│        CSVFileReader (BARU - GENERIC)           │
├─────────────────────────────────────────────────┤
│                                                 │
│  ├── data: string[][]                           │ ✓ Hanya data mentah
│  └── read(): void                               │ ✓ Hanya baca file
│                                                 │
└─────────────────────────────────────────────────┘
         ✅ 100% REUSABLE - Tidak ada ketergantungan
                    │
                    │ Memenuhi kontrak DataReader
                    ▼
┌─────────────────────────────────────────────────┐
│         Interface DataReader                    │
├─────────────────────────────────────────────────┤
│  ├── read(): void                               │
│  └── data: string[][]                           │
└─────────────────────────────────────────────────┘

                    │
                    │ Digunakan oleh
                    ▼
┌─────────────────────────────────────────────────┐
│            MatchReader                          │
├─────────────────────────────────────────────────┤
│  ├── import { dateStringToDate }                │ ✓ Logic Match ada di sini
│  ├── import { MatchResult }                     │ ✓ Logic Match ada di sini
│  ├── type MatchData = [...]                     │ ✓ Logic Match ada di sini
│  ├── reader: DataReader                         │ ✓ Dependency injection
│  └── load(): MatchData[]                        │ ✓ Parsing logic
│                                                 │
└─────────────────────────────────────────────────┘
```

### Perbandingan Tanggung Jawab

| Tanggung Jawab | Sebelum Refactor | Sesudah Refactor |
|----------------|------------------|------------------|
| **Membaca File CSV** | CSVFileReader | CSVFileReader |
| **Parsing Tanggal** | CSVFileReader | MatchReader |
| **Parsing Angka** | CSVFileReader | MatchReader |
| **Konversi ke MatchData** | CSVFileReader | MatchReader |
| **Definisi Tipe Match** | CSVFileReader | MatchReader |
| **Reusability** | ❌ Hanya untuk Match | ✅ Untuk semua CSV |

---

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Memindahkan Import dateStringToDate
**Sebelum (di CSVFileReader):**
```typescript
import { dateStringToDate } from './utils';
```

**Sesudah (di MatchReader):**
```typescript
// Di MatchReader.ts
import { dateStringToDate } from './utils';
```

**Alasan:**
- `dateStringToDate` adalah fungsi khusus untuk parsing tanggal Match
- `CSVFileReader` seharusnya tidak peduli tentang format tanggal
- Fungsi ini adalah bagian dari business logic Match

### Langkah 2: Memindahkan Import MatchResult
**Sebelum (di CSVFileReader):**
```typescript
import { MatchResult } from './MatchResult';
```

**Sesudah (di MatchReader):**
```typescript
// Di MatchReader.ts
import { MatchResult } from './MatchResult';
```

**Alasan:**
- `MatchResult` adalah enum spesifik untuk domain Match
- Reader generic tidak boleh tahu tentang domain bisnis tertentu
- Membuat `CSVFileReader` bisa digunakan untuk CSV lain (produk, user, dll)

### Langkah 3: Memindahkan Type Definition MatchData
**Sebelum (di CSVFileReader):**
```typescript
type MatchData = [Date, string, string, number, number, MatchResult, string];
```

**Sesudah (di MatchReader):**
```typescript
// Di MatchReader.ts
type MatchData = [Date, string, string, number, number, MatchResult, string];
```

**Alasan:**
- `MatchData` adalah tipe spesifik untuk Match
- Tipe ini tidak relevan untuk CSV lain
- Menjaga `CSVFileReader` tetap generic

### Langkah 4: Mengubah Tipe Data Property
**Sebelum:**
```typescript
data: MatchData[] = [];
```

**Sesudah:**
```typescript
data: string[][] = [];
```

**Alasan:**
- Sesuai dengan interface `DataReader`
- `CSVFileReader` hanya bertugas membaca data mentah
- Tidak ada konversi tipe di level ini

### Langkah 5: Menghapus Logic Konversi Data
**Sebelum (di CSVFileReader.read()):**
```typescript
this.data = fs.readFileSync(this.filename)
  .split('\n')
  .map((row: string): MatchData => {
    const [dateString, homeTeam, awayTeam, homeScore, awayScore, result, referee] = row.split(',');
    return [
      dateStringToDate(dateString),
      homeTeam,
      awayTeam,
      parseInt(homeScore),
      parseInt(awayScore),
      result as MatchResult,
      referee
    ];
  });
```

**Sesudah (di MatchReader - dalam komentar):**
```typescript
// Logika konversi dipindah ke sini, akan diimplementasikan di load()
// [
//   dateStringToDate(row[0]),
//   row[1],
//   row[2],
//   parseInt(row[3]),
//   parseInt(row[4]),
//   row[5] as MatchResult,
//   row[6]
// ]
```

**Sekarang di CSVFileReader.read():**
```typescript
this.data = fs.readFileSync(this.filename)
  .split('\n')
  .map((row: string): string[] => {
    return row.split(',');
  });
```

---

## 4. Bedah Kode & Transformasi

### Kode CSVFileReader Sebelum Refactor
```typescript
import { dateStringToDate } from './utils';
import { MatchResult } from './MatchResult';
import fs from 'fs';

type MatchData = [Date, string, string, number, number, MatchResult, string];

export class CSVFileReader {
  data: MatchData[] = [];

  constructor(public filename: string) {}

  read(): void {
    this.data = fs.readFileSync(this.filename, {
      encoding: 'utf-8',
    })
    .split('\n')
    .map((row: string): MatchData => {
      const [dateString, homeTeam, awayTeam, homeScore, awayScore, result, referee] = row.split(',');
      return [
        dateStringToDate(dateString),
        homeTeam,
        awayTeam,
        parseInt(homeScore),
        parseInt(awayScore),
        result as MatchResult,
        referee,
      ];
    });
  }
}
```

### Kode CSVFileReader Sesudah Refactor (Generic)
```typescript
import fs from 'fs';

export class CSVFileReader {
  data: string[][] = [];  // ← Hanya string mentah, bukan MatchData

  constructor(public filename: string) {}

  read(): void {
    this.data = fs.readFileSync(this.filename, {
      encoding: 'utf-8',
    })
    .split('\n')
    .map((row: string): string[] => {
      return row.split(',');
    });
  }
}
```

### Visualisasi Perubahan Tipe Data
```
DATA FLOW:
┌─────────────────────┐
│   File Football.csv │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────────────────────────────────┐
│         CSVFileReader.read()                    │
├─────────────────────────────────────────────────┤
│  Input: "27/10/2024,Man United,Arsenal,2,1,..."│
│  Output: ["27/10/2024", "Man United", "Arsenal",│
│           "2", "1", "H", "Martin Atkinson"]     │
│  Tipe: string[][]                               │
└─────────────────────────────────────────────────┘
           │
           │ Data mentah dikirim ke MatchReader
           ▼
┌─────────────────────────────────────────────────┐
│         MatchReader.load()                      │
├─────────────────────────────────────────────────┤
│  Input: ["27/10/2024", "Man United", ...]      │
│  Proses:                                        │
│    - Parse tanggal → Date object                │
│    - Parse angka → number                       │
│    - Cast string → MatchResult                  │
│  Output: [Date, string, string, number, ...]    │
│  Tipe: MatchData[]                              │
└─────────────────────────────────────────────────┘
```

### MatchReader dengan Logic Konversi (Draft)
```typescript
// MatchReader.ts

import { dateStringToDate } from './utils';
import { MatchResult } from './MatchResult';
import { CSVFileReader } from './CSVFileReader';

type MatchData = [Date, string, string, number, number, MatchResult, string];

interface DataReader {
  read(): void;
  data: string[][];
}

export class MatchReader {
  constructor(public reader: DataReader) {}

  // Method load akan ditambahkan di video berikutnya
  // load(): MatchData[] {
  //   this.reader.read();
  //   return this.reader.data.map((row: string[]): MatchData => {
  //     return [
  //       dateStringToDate(row[0]),
  //       row[1],
  //       row[2],
  //       parseInt(row[3]),
  //       parseInt(row[4]),
  //       row[5] as MatchResult,
  //       row[6],
  //     ];
  //   });
  // }
}
```

---

## 5. Prinsip Desain yang Diterapkan

### 1. Single Responsibility Principle (SRP)
**Sebelum:**
- `CSVFileReader` bertanggung jawab atas:
  - Membaca file CSV
  - Parsing tanggal
  - Parsing angka
  - Konversi ke MatchData

**Sesudah:**
- `CSVFileReader` bertanggung jawab hanya: Membaca file CSV
- `MatchReader` bertanggung jawab: Konversi data ke MatchData

### 2. Separation of Concerns
- **Reader Layer:** Mengurus I/O (input/output) file
- **Business Logic Layer:** Mengurus parsing dan konversi data

### 3. Reusability
Setelah refactor, `CSVFileReader` bisa digunakan untuk:
```typescript
// Untuk data produk
const productReader = new CSVFileReader('products.csv');
productReader.read();
// productReader.data sekarang berisi data produk mentah

// Untuk data user
const userReader = new CSVFileReader('users.csv');
userReader.read();
// userReader.data sekarang berisi data user mentah

// Untuk data match
const matchReader = new MatchReader(new CSVFileReader('football.csv'));
matchReader.load(); // Akan ditambahkan nanti
```

---

## 6. Checklist Refactor

✅ Selesai di Video Ini:
- ✅ Memindahkan import `dateStringToDate` ke MatchReader
- ✅ Memindahkan import `MatchResult` ke MatchReader
- ✅ Memindahkan type `MatchData` ke MatchReader
- ✅ Mengubah tipe `data` dari `MatchData[]` menjadi `string[][]`
- ✅ Menghapus logic konversi/parsing dari `CSVFileReader.read()`
- ✅ `CSVFileReader` sekarang 100% generic

⏳ Akan Dilakukan di Video Berikutnya:
- ⏳ Menambahkan method `load()` di MatchReader
- ⏳ Implementasi logic konversi data di dalam `load()`
- ⏳ Pengujian hasil refactor

---

## 7. Manfaat Refactor Ini

### Manfaat Utama:
1. **Reusability:** `CSVFileReader` bisa digunakan untuk proyek lain
2. **Maintainability:** Logic Match terpisah dan mudah ditemukan
3. **Testability:** Bisa test `CSVFileReader` tanpa dependency Match
4. **Flexibility:** Bisa mengganti reader (API, Network) tanpa ubah MatchReader
5. **Clarity:** Setiap class punya tanggung jawab yang jelas

### Trade-off:
- Sedikit lebih banyak file dan class
- Perlu understand pattern dependency injection
- Tambahan satu layer (interface) antara components
