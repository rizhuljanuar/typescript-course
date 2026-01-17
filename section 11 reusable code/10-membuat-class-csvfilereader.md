# Membuat Class: CSVFileReader

## 1. Inti Pembahasan (TL;DR)
Kita mengatasi masalah **hardcoded data source** dengan membuat class `CSVFileReader` terpisah. Class ini bertugas membaca dan parsing file CSV menjadi 2D array of strings. Dengan memisahkan logic ini ke class terpisah, kita bisa: (1) Tidak perlu menghapus kode CSV reading jika mau ganti ke API, (2) Reuse class ini untuk proyek lain yang butuh baca CSV. Class memiliki 2 property (`filename` dan `data`) dan 1 method (`read()`).

---

## 2. Visualisasi Konsep (Struktur Class)

### Masalah: Hardcoded Data Source

```
┌─────────────────────────────────────────────────────────────────────────────┐
│              MASALAH: HARDCODED DATA SOURCE                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   KODE SAAT INI (SEMUA DI SATU FILE):                                      │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  // src/index.ts                                                │      │
│   │                                                                 │      │
│   │  import fs from 'fs';                                           │      │
│   │                                                                 │      │
│   │  // Logic untuk baca CSV:                                       │      │
│   │  const matches = fs                                            │      │
│   │    .readFileSync('football.csv', { encoding: 'utf-8' })        │      │
│   │    .split('\n')                                                │      │
│   │    .map((row: string): string[] => row.split(','));            │      │
│   │                                                                 │      │
│   │  // Logic analisis:                                             │      │
│   │  let manUnitedWins = 0;                                         │      │
│   │  for (let match of matches) { ... }                             │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   ❌ MASALAH:                                                              │
│   Kalau mau ganti ke API, harus DELETE semua kode CSV reading (20+ baris)! │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Solusi: CSVFileReader Class

```
┌─────────────────────────────────────────────────────────────────────────────┐
│           SOLUSI: CSVFileReader CLASS                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   STRUKTUR BARU (TERPISAH):                                                 │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  // src/CsvFileReader.ts                                        │      │
│   │                                                                 │      │
│   │  export class CsvFileReader {                                   │      │
│   │    constructor(public filename: string) {}                      │      │
│   │                                                                 │      │
│   │    data: string[][] = [];                    ← Property 1       │      │
│   │                                                                 │      │
│   │    read(): void {                               ← Method          │      │
│   │      this.data = fs.readFileSync(...)                           │      │
│   │        .split('\n')                                             │      │
│   │        .map(row => row.split(','));                             │      │
│   │    }                                                             │      │
│   │  }                                                               │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                  │                                         │
│                                  ▼                                         │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  // src/index.ts                                                │      │
│   │                                                                 │      │
│   │  import { CsvFileReader } from './CsvFileReader';               │      │
│   │                                                                 │      │
│   │  const reader = new CsvFileReader('football.csv');  ← HANYA 2   │      │
│   │  reader.read();                                    BARIS INI!   │      │
│   │                                                                 │      │
│   │  // Logic analisis ( sama seperti sebelumnya )                  │      │
│   │  for (let match of reader.data) { ... }                         │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   ✅ KELEBIHAN:                                                            │
│   1. Kalau mau ganti ke API: Hapus 2 baris (new CsvFileReader + read)      │
│   2. Logic CSV reading tersimpan dan reusable untuk proyek lain           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Class Structure: Properties & Methods

```
┌─────────────────────────────────────────────────────────────────────────────┐
│            CSVFILEREADER CLASS STRUCTURE                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   class CsvFileReader {                                                     │
│                                                                             │
│     ├── PROPERTY 1: filename                                               │
│     │   Type: string                                                       │
│     │   Access: public (dari constructor)                                  │
│     │   Purpose: Nama file CSV yang akan dibaca                            │
│     │   Example: 'football.csv'                                            │
│     │                                                                      │
│     ├── PROPERTY 2: data                                                   │
│     │   Type: string[][]                                                   │
│     │   Access: public                                                     │
│     │   Initial value: []                                                  │
│     │   Purpose: Menyimpan hasil parsing CSV                               │
│     │   Example: [['Date','HomeTeam',...], ['2018-08-11',...]]             │
│     │                                                                      │
│     └── METHOD: read()                                                     │
│         Type: void (tidak return apa-apa)                                  │
│         Purpose: Membaca file dan parsing ke data                          │
│         Logic: readFileSync → split → map                                  │
│                                                                             │
│   }                                                                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 🎯 **Masalah: Hardcoded Data Source**

**Skenario:**
Sekarang kita baca data dari file CSV. Bagaimana kalau besok mau baca dari API?

**Kode Lama (Hardcoded):**
```typescript
// src/index.ts
import fs from 'fs';

// Logic CSV reading tercampur dengan analisis
const matches = fs
  .readFileSync('football.csv', { encoding: 'utf-8' })
  .split('\n')
  .map((row: string): string[] => row.split(','));

// Analisis...
let manUnitedWins = 0;
for (let match of matches) { ... }
```

**Masalah:**
- Kalau mau ganti ke API: harus DELETE/COMMENT semua logic CSV reading (10+ baris)
- Logic CSV reading tidak reusable untuk proyek lain
- Semua tercampur dalam satu file

### 💡 **Solusi: Extract ke Class Terpisah**

**Ide:** Buat class khusus untuk membaca CSV

**Kenapa Class?**
- **Encapsulation**: Semua logic CSV reading terkumpul di satu tempat
- **Reusability**: Bisa dipakai untuk proyek lain
- **Flexibility**: Mudah diganti dengan data source lain

### 🏗️ **Membuat Class: CsvFileReader**

**Step 1: Buat file baru**
```
src/
├── index.ts           ← Main application
└── CsvFileReader.ts   ← Baru! Class untuk baca CSV
```

**Step 2: Definisikan class dengan properties**

```typescript
// src/CsvFileReader.ts
import fs from 'fs';

export class CsvFileReader {
  // Property 1: data (hasil parsing)
  data: string[][] = [];

  // Property 2: filename (dari constructor)
  constructor(public filename: string) {
    // Public modifier otomatis membuat property
    // Tidak perlu logic tambahan di constructor
  }
}
```

**Penjelasan Properties:**

| Property | Type | Initial Value | Purpose |
|----------|------|---------------|---------|
| `filename` | `string` | Dari constructor | Nama file CSV yang akan dibaca |
| `data` | `string[][]` | `[]` | Array 2D untuk menyimpan hasil parsing |

### 🔍 **Public Modifier di Constructor**

```typescript
constructor(public filename: string) {}
```

**Ini adalah shortcut TypeScript!**

**Tanpa shortcut (lebih verbose):**
```typescript
// Property
private filename: string;

// Constructor dengan assignment
constructor(filename: string) {
  this.filename = filename;
}
```

**Dengan shortcut (lebih clean):**
```typescript
// Semua dalam satu baris!
constructor(public filename: string) {}
```

**Apa yang terjadi:**
- TypeScript otomatis membuat property bernama `filename`
- TypeScript otomatis assign parameter ke property itu
- Tidak perlu logic tambahan dalam constructor

### 📖 **Method: read()**

```typescript
read(): void {
  // Baca file dan parsing
  this.data = fs
    .readFileSync(this.filename, { encoding: 'utf-8' })
    .split('\n')
    .map((row: string): string[] => row.split(','));
}
```

**Penjelasan:**
- **Return type**: `void` (tidak return apa-apa)
- **Logic**: Sama seperti sebelumnya (readFileSync → split → map)
- **Perubahan**: `this.filename` (bukan hardcoded 'football.csv')
- **Assignment**: Hasil parsing disimpan ke `this.data`

**Kenapa `this.filename`?**
- Kita pakai property dari class, bukan hardcoded string
- Jadi class bisa dipakai untuk file CSV apapun!

### 🔧 **Menggunakan Class di Main Application**

```typescript
// src/index.ts
import { CsvFileReader } from './CsvFileReader';

// Step 1: Buat instance
const reader = new CsvFileReader('football.csv');

// Step 2: Baca file
reader.read();

// Step 3: Gunakan data
for (let match of reader.data) {
  // Logic analisis...
}
```

**Penjelasan:**
1. `new CsvFileReader('football.csv')` - Membuat instance dengan filename
2. `reader.read()` - Membaca file dan mengisi `reader.data`
3. `reader.data` - Mengakses hasil parsing untuk analisis

---

## 4. Bedah Kode & Perbandingan

### A. Kode Lama (Sebelum Refactoring)

```typescript
// src/index.ts
import fs from 'fs';

// SEMUA dalam satu file
const matches = fs
  .readFileSync('football.csv', { encoding: 'utf-8' })
  .split('\n')
  .map((row: string): string[] => row.split(','));

let manUnitedWins = 0;

for (let match of matches) {
  if (match[1] === 'Man United' && match[5] === MatchResult.HomeWin) {
    manUnitedWins++;
  }
  else if (match[2] === 'Man United' && match[5] === MatchResult.AwayWin) {
    manUnitedWins++;
  }
}

console.log(`Man United won ${manUnitedWins} games`);
```

**Masalah:**
- Logic CSV reading tercampur dengan analisis
- Kalau mau ganti ke API: harus delete 10+ baris
- Tidak reusable

### B. Kode Baru (Setelah Refactoring)

**File 1: CsvFileReader.ts**
```typescript
// src/CsvFileReader.ts
import fs from 'fs';

export class CsvFileReader {
  data: string[][] = [];

  constructor(public filename: string) {}

  read(): void {
    this.data = fs
      .readFileSync(this.filename, { encoding: 'utf-8' })
      .split('\n')
      .map((row: string): string[] => row.split(','));
  }
}
```

**File 2: index.ts**
```typescript
// src/index.ts
import { CsvFileReader } from './CsvFileReader';
import { MatchResult } from './MatchResult'; // Asumsi enum di file terpisah

// HANYA 2 baris untuk setup CSV!
const reader = new CsvFileReader('football.csv');
reader.read();

// Logic analisis (bersih dan terpisah)
let manUnitedWins = 0;

for (let match of reader.data) {
  if (match[1] === 'Man United' && match[5] === MatchResult.HomeWin) {
    manUnitedWins++;
  }
  else if (match[2] === 'Man United' && match[5] === MatchResult.AwayWin) {
    manUnitedWins++;
  }
}

console.log(`Man United won ${manUnitedWins} games`);
```

**Kelebihan:**
- ✅ Logic CSV reading terpisah di class sendiri
- ✅ Kalau mau ganti ke API: cukup hapus 2 baris (new CsvFileReader + read)
- ✅ Class reusable untuk proyek lain
- ✅ Main application lebih bersih

### C. Perbandingan: Ganti Data Source

#### ❌ **Tanpa Class (Kode Lama)**

Kalau mau ganti ke API:

```typescript
// src/index.ts

// DELETE semua ini (10+ baris):
// const matches = fs
//   .readFileSync('football.csv', { encoding: 'utf-8' })
//   .split('\n')
//   .map((row: string): string[] => row.split(','));

// GANTI dengan:
const matches = await fetchFromAPI('https://api.football.com/data');
const matchesData = parseApiResponse(matches);
```

**Masalah:** Harus delete banyak baris kode

#### ✅ **Dengan Class (Kode Baru)**

Kalau mau ganti ke API:

```typescript
// src/index.ts

// DELETE hanya 2 baris:
// const reader = new CsvFileReader('football.csv');
// reader.read();

// GANTI dengan:
const apiReader = new ApiDataReader('https://api.football.com/data');
apiReader.read();

// Atau langsung:
const matches = await fetchFromAPI('https://api.football.com/data');

// Sisanya tetap sama:
for (let match of matches) { ... }
```

**Kelebihan:** Hapus minimal kode, logic analisis tetap sama!

### D. Reusability: Class untuk Proyek Lain

**Class CsvFileReader bisa dipakai untuk:**

```typescript
// Proyek 1: Analisis Sepak Bola
const footballReader = new CsvFileReader('football.csv');
footballReader.read();

// Proyek 2: Analisis Penjualan
const salesReader = new CsvFileReader('sales.csv');
salesReader.read();

// Proyek 3: Analisis Weather
const weatherReader = new CsvFileReader('weather.csv');
weatherReader.read();

// Sama untuk semua file CSV!
```

---

## 5. Common Mistakes & Best Practices

### ✅ DO: Constructor Parameter Modifier

```typescript
// ✅ BENAR: Public modifier
constructor(public filename: string) {}

// Otomatis membuat property `filename`
// Tidak perlu manual assignment
```

### ❌ DON'T: Manual Assignment (Verbose)

```typescript
// ❌ LEBIH VERBOSE: Manual property & assignment
private filename: string;

constructor(filename: string) {
  this.filename = filename;
}

// Hasilnya sama, tapi lebih banyak kode
```

### ✅ DO: Assign ke Property, Bukan Variable

```typescript
// ✅ BENAR: Assign ke property class
read(): void {
  this.data = fs.readFileSync(...)  // ← this.data
    .split('\n')
    .map(...);
}
```

### ❌ DON'T: Assign ke Variable Lokal

```typescript
// ❌ SALAH: Assign ke variable lokal (tidak tersimpan)
read(): void {
  const data = fs.readFileSync(...)  // ← Local variable!
    .split('\n')
    .map(...);
  // `data` hilang setelah method selesai
  // `this.data` tetap kosong!
}
```

### ✅ DO: Tipe Data yang Jelas

```typescript
// ✅ BENAR: Tipe data jelas
data: string[][] = [];
```

### ❌ DON'T: Tipe Data Implicit

```typescript
// ❌ KURANG JELAS: Tipe data tidak eksplisit
data = [];  // Apa ini? any[]? string[][]?
```

---

## 6. Kesimpulan

### Apa yang Telah Kita Capai?

1. ✅ **Extract CSV reading logic** ke class terpisah
2. ✅ **Membuat kode reusable** untuk proyek lain
3. ✅ **Memudahkan pergantian data source** (CSV → API)
4. ✅ **Memisahkan concern**: Reading vs Analysis

### Prinsip yang Dipelajari

- **Separation of Concerns**: Logic baca file terpisah dari logic analisis
- **Reusability**: Class bisa dipakai untuk berbagai file CSV
- **Flexibility**: Mudah ganti data source tanpa delete banyak kode

**Status:** ✅ Class CSVFileReader berhasil dibuat! Selanjutnya: Lanjut ke masalah berikutnya untuk di-refactor.
