# Implementasi MatchReader & Masalah MatchData

## 1. Inti Pembahasan (TL;DR)
Kita mulai implementasi refactor dengan membuat class `MatchReader` yang extends `CsvFileReader`. Kita memindahkan `mapRow()` implementation dan semua import dependencies (`dateStringToDate`, `MatchResult`) ke `MatchReader`. Di `CsvFileReader`, kita mark class sebagai `abstract` dan buat `mapRow()` menjadi abstract method. Namun muncul masalah besar: `CsvFileReader` masih memiliki referensi ke `MatchData` type (di property `data` dan return type `mapRow()`), yang bertentangan dengan tujuan membuat class reusable. Kita perlu menghilangkan referensi ke `MatchData` tapi belum tahu harus menggantinya dengan apa.

---

## 2. Visualisasi Konsep (Masalah Type Dependency)

### Struktur File Saat Ini

```
┌─────────────────────────────────────────────────────────────────────────────┐
│         STRUKTUR FILE SAAT INI (SETELAH EXTRACT METHOD)                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   src/CsvFileReader.ts:                                                    │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  import fs from 'fs';                                            │      │
│   │  import { dateStringToDate } from './utils';                     │      │
│   │  import { MatchResult } from './MatchResult';                   │      │
│   │                                                                  │      │
│   │  type MatchData = [Date, string, string, number, number,        │      │
│   │                   MatchResult, string];                          │      │
│   │                                                                  │      │
│   │  export class CsvFileReader {                                   │      │
│   │    data: MatchData[] = [];  ← Masih reference MatchData!        │      │
│   │                                                                  │      │
│   │    constructor(public filename: string) {}                      │      │
│   │                                                                  │      │
│   │    read(): void {                                               │      │
│   │      this.data = fs.readFileSync(...)                           │      │
│   │        .split('\n')                                             │      │
│   │        .map(row => row.split(','))                              │      │
│   │        .map(this.mapRow);  ← Reference ke mapRow()              │      │
│   │    }                                                             │      │
│   │                                                                  │      │
│   │    mapRow(row: string[]): MatchData {  ← Masih MatchData!       │      │
│   │      return [                                                   │      │
│   │        dateStringToDate(row[0]),                                │      │
│   │        row[1], row[2],                                          │      │
│   │        parseInt(row[3]), parseInt(row[4]),                      │      │
│   │        row[5] as MatchResult,                                   │      │
│   │        row[6]                                                   │      │
│   │      ];                                                         │      │
│   │    }                                                             │      │
│   │  }                                                               │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   ❌ MASALAH:                                                              │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  1. TYPE DEPENDENCY:                                             │      │
│   │     - CsvFileReader bergantung pada MatchData                    │      │
│   │     - MatchData adalah football-specific                         │      │
│   │     - CsvFileReader TIDAK reusable untuk CSV lain!              │      │
│   │                                                                  │      │
│   │  2. IMPORT DEPENDENCY:                                           │      │
│   │     - Import dateStringToDate (football helper)                  │      │
│   │     - Import MatchResult (football enum)                         │      │
│   │     - CsvFileReader TIDAK generic!                               │      │
│   │                                                                  │      │
│   │  3. CONFLICT DENGAN TUJUAN:                                      │      │
│   │     - Tujuan: CsvFileReader reusable untuk semua CSV            │      │
│   │     - Realita: CsvFileReader terikat ke football CSV            │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Solusi: Pindahkan ke MatchReader

```
┌─────────────────────────────────────────────────────────────────────────────┐
│         SOLUSI: PEMINDAHAN KE MATCHREADER                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   src/CsvFileReader.ts (ABSTRACT BASE CLASS):                              │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  import fs from 'fs';                                            │      │
│   │  // Tidak ada import football-specific!                         │      │
│   │                                                                  │      │
│   │  export abstract class CsvFileReader {                           │      │
│   │    data: ??? = [];  ← Masalah: apa tipenya?                     │      │
│   │                                                                  │      │
│   │    constructor(public filename: string) {}                      │      │
│   │                                                                  │      │
│   │    read(): void {                                               │      │
│   │      const rows = fs.readFileSync(...)                           │      │
│   │        .split('\n')                                             │      │
│   │        .map(row => row.split(','));                             │      │
│   │      this.data = rows.map(row => this.mapRow(row));             │      │
│   │    }                                                             │      │
│   │                                                                  │      │
│   │    abstract mapRow(row: string[]): ???;  ← Masalah: return type?│      │
│   │  }                                                               │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   src/MatchReader.ts (CONCRETE SUBCLASS):                                  │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  import { CsvFileReader } from './CsvFileReader';               │      │
│   │  import { dateStringToDate } from './utils';                     │      │
│   │  import { MatchResult } from './MatchResult';                   │      │
│   │                                                                  │      │
│   │  type MatchData = [Date, string, string, number, number,        │      │
│   │                   MatchResult, string];                          │      │
│   │                                                                  │      │
│   │  export class MatchReader extends CsvFileReader {               │      │
│   │    mapRow(row: string[]): MatchData {                            │      │
│   │      return [                                                   │      │
│   │        dateStringToDate(row[0]),                                │      │
│   │        row[1], row[2],                                          │      │
│   │        parseInt(row[3]), parseInt(row[4]),                      │      │
│   │        row[5] as MatchResult,                                   │      │
│   │        row[6]                                                   │      │
│   │      ];                                                         │      │
│   │    }                                                             │      │
│   │  }                                                               │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   ✅ YANG SUDAH BENER:                                                     │
│   - CsvFileReader tidak ada import football-specific                     │
│   - MatchReader handle semua football dependencies                         │
│   - Logic terpisah dengan baik                                            │
│                                                                             │
│   ❌ MASALAH BELUM TERSELESAIKAN:                                          │
│   - `data: ???` → Apa tipe property data di CsvFileReader?                │
│   - `mapRow(): ???` → Apa return type di CsvFileReader?                   │
│   - Tidak bisa pakai `any` (melanggar prinsip type safety)                │
│   - Perlu cara untuk membuat CsvFileReader generic                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Masalah Utama: MatchData Type Coupling

```
┌─────────────────────────────────────────────────────────────────────────────┐
│         MASALAH: MATCHDATA TYPE COUPLING                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   REFERENSI KE MATCHDATA DI CSVFILEREADER:                                  │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                  │      │
│   │  1. PROPERTY TYPE:                                               │      │
│   │     data: MatchData[] = [];                                      │      │
│   │     └─→ CsvFileReader tahu struktur MatchData                    │      │
│   │                                                                  │      │
│   │  2. RETURN TYPE:                                                 │      │
│   │     mapRow(row: string[]): MatchData                             │      │
│   │     └─→ CsvFileReader tahu mapRow return MatchData               │      │
│   │                                                                  │      │
│   │  3. TYPE DEFINITION:                                             │      │
│   │     type MatchData = [Date, string, string, number, number,      │      │
│   │                   MatchResult, string];                          │      │
│   │     └─→ CsvFileReader definisikan MatchData                      │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   DAMPAK TERHADAP REUSABILITY:                                             │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                  │      │
│   │   SCENARIO 1: MOVIE CSV                                          │      │
│   │   ─────────────────                                               │      │
│   │   Jika mau buat MovieReader:                                     │      │
│   │                                                                  │      │
│   │   class MovieReader extends CsvFileReader {                      │      │
│   │     mapRow(row: string[]): MatchData {  ← ERROR!                │      │
│   │       return ["Title", 1999, "Director", 8.7, "Sci-Fi"];        │      │
│   │       // Type error! MovieData ≠ MatchData                      │      │
│   │     }                                                            │      │
│   │   }                                                              │      │
│   │                                                                  │      │
│   │   ❌ TIDAK BISA! CsvFileReader paksa MatchData                   │      │
│   │                                                                  │      │
│   │   SCENARIO 2: WEATHER CSV                                        │      │
│   │   ────────────────────                                           │      │
│   │   Jika mau buat WeatherReader:                                   │      │
│   │                                                                  │      │
│   │   class WeatherReader extends CsvFileReader {                    │      │
│   │     mapRow(row: string[]): MatchData {  ← ERROR!                │      │
│   │       return ["Jakarta", 32, 80, 15, "Sunny"];                   │      │
│   │       // Type error! WeatherData ≠ MatchData                     │      │
│   │     }                                                            │      │
│   │   }                                                              │      │
│   │                                                                  │      │
│   │   ❌ TIDAK BISA! CsvFileReader paksa MatchData                   │      │
│   │                                                                  │      │
│   │   KESIMPULAN:                                                     │      │
│   │   CsvFileReader TIDAK reusable selama ada referensi ke MatchData │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 🏗️ **Step 1: Buat File MatchReader.ts**

**Dari Transkrip:**
> "We're going to first create that class match reader and make sure that it extends the abstract class CSV file reader. So back inside of my code editor, I'm going to create a new file inside of my CRC directory called Match Reader."

```typescript
// src/MatchReader.ts
import { CsvFileReader } from './CsvFileReader';

export class MatchReader extends CsvFileReader {
  // Implementation akan ditambahkan
}
```

**Penjelasan:**
- File baru: `MatchReader.ts`
- Extend `CsvFileReader` (abstract class)
- Akan implement `mapRow()` method

### 📝 **Step 2: Pindahkan mapRow Implementation**

**Dari Transkrip:**
> "So inside of here, we're going to eventually have to define the map row function. Let's do that right now. So I'm going to define map row. This thing is going to take a single row. That is a array of strings and it's going to return something of type match data."

```typescript
// src/MatchReader.ts
import { CsvFileReader } from './CsvFileReader';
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

export class MatchReader extends CsvFileReader {
  mapRow(row: string[]): MatchData {
    return [
      dateStringToDate(row[0]),
      row[1],
      row[2],
      parseInt(row[3]),
      parseInt(row[4]),
      row[5] as MatchResult,
      row[6]
    ];
  }
}
```

**Dari Transkrip:**
> "So rather than rewriting all that stuff, let's just go back over to CSV file reader. We'll find the existing mapper over here and I'm just going to cut and paste that entire return statement."

**Yang Dipindahkan:**
1. `mapRow()` method implementation
2. Import `dateStringToDate` dari `utils`
3. Import `MatchResult` dari `MatchResult`
4. Type definition `MatchData`

### 🔧 **Step 3: Update CsvFileReader ke Abstract Class**

**Dari Transkrip:**
> "So back inside of CSV file reader, we can go up to the top. We don't need the date string to date function anymore, so I'm going to delete that import. Next up, we will mark our class as being abstract. And then inside of this class, we need to mark well, we don't have to per se, but we want to mark our map row function as being abstract."

**Sebelum:**
```typescript
// src/CsvFileReader.ts
import fs from 'fs';
import { dateStringToDate } from './utils';  // ← Hapus ini
import { MatchResult } from './MatchResult'; // ← Hapus ini

type MatchData = [ /* ... */ ];

export class CsvFileReader {
  data: MatchData[] = [];

  constructor(public filename: string) {}

  read(): void {
    this.data = fs
      .readFileSync(this.filename, { encoding: 'utf-8' })
      .split('\n')
      .map((row: string): string[] => row.split(','))
      .map(this.mapRow);
  }

  mapRow(row: string[]): MatchData {
    return [ /* ... */ ];
  }
}
```

**Sesudah:**
```typescript
// src/CsvFileReader.ts
import fs from 'fs';
// Import football-specific dihapus!

export abstract class CsvFileReader {  // ← abstract keyword
  data: MatchData[] = [];  // ← Masalah: masih MatchData!

  constructor(public filename: string) {}

  read(): void {
    const rows = fs
      .readFileSync(this.filename, { encoding: 'utf-8' })
      .split('\n')
      .map((row: string): string[] => row.split(','));

    this.data = rows.map(row => this.mapRow(row));
  }

  // Abstract method (tanpa implementation)
  abstract mapRow(row: string[]): MatchData;  // ← Masalah: masih MatchData!
}
```

**Perubahan:**
1. ❌ Hapus import `dateStringToDate`
2. ❌ Hapus import `MatchResult`
3. ✅ Tambah `abstract` keyword ke class
4. ✅ Ubah `mapRow()` jadi abstract method
5. ✅ Hapus implementation dari `mapRow()`

**Dari Transkrip:**
> "So to mark a method as abstract, which indicates that it's going to be implemented by our child class, we just put the abstract keyword in front of it and then we remove the curly braces for the function itself."

### ⚠️ **Step 4: Masalah yang Muncul - MatchData Dependency**

**Dari Transkrip:**
> "But there's one really big issue that we've kind of been skirting around. We've said several times now that the entire goal is to make CSV file reader reusable. Right. That's the idea. And to really make that occur, we need to make sure that this file, the entire file has no reference whatsoever to anything called match data because match data is customized to work only for the current CSV file we are dealing with."

**Masalah:**

```typescript
// src/CsvFileReader.ts
export abstract class CsvFileReader {
  data: MatchData[] = [];  // ← PROBLEM 1: Property type

  abstract mapRow(row: string[]): MatchData;  // ← PROBLEM 2: Return type
}
```

**Kenapa Masalah?**

1. **Property Type:**
   ```typescript
   data: MatchData[] = [];
   ```
   - `MatchData` adalah football-specific
   - Tidak semua CSV punya struktur ini
   - CsvFileReader tidak reusable

2. **Return Type:**
   ```typescript
   abstract mapRow(row: string[]): MatchData;
   ```
   - Memaksa semua subclass return `MatchData`
   - Subclass lain butuh return type berbeda
   - Tidak flexible

### 🤔 **Step 5: Pertanyaan - Apa yang Harus Diganti?**

**Dari Transkrip:**
> "So we need to somehow extract that type definition out of this file. And not have any reference to it inside of our class. But that's going to make life just a little bit challenging. And why is that? Well, it's because our data property right here, we're saying that this is going to be an array of match data tuples. Likewise, map row right here. We are saying that this is going to return a match data tuple. So on the one hand, we're saying that we want to remove these references, but the big question is what do we replace it with?"

**Pertanyaan:**
- Kalau bukan `MatchData[]`, lalu apa?
- Kalau bukan `MatchData`, lalu apa?

**Opsi yang TIDAK Cocok:**

1. **Opsi 1: `any`**
   ```typescript
   data: any[] = [];
   abstract mapRow(row: string[]): any;
   ```
   - ❌ Melanggar prinsip type safety
   - ❌ Kehilangan semua keuntungan TypeScript

2. **Opsi 2: `string[][]`**
   ```typescript
   data: string[][] = [];
   abstract mapRow(row: string[]): string[];
   ```
   - ❌ Kembali ke masalah awal (semua string)
   - ❌ Tidak type-safe untuk parsed data

3. **Opsi 3: Hardcode ke type lain**
   ```typescript
   data: MovieData[] = [];
   abstract mapRow(row: string[]): MovieData;
   ```
   - ❌ Masih tidak reusable
   - ❌ Hanya berganti dari MatchData ke MovieData

**Solusi yang DIBUTUHKAN:**

**Opsi 4: Generic Type Parameter** (akan dibahas di video berikutnya)
```typescript
export abstract class CsvFileReader<T> {
  data: T[] = [];
  abstract mapRow(row: string[]): T;
}
```
- ✅ Flexible: Bisa dipakai untuk semua jenis CSV
- ✅ Type-safe: TypeScript tetap tracking type
- ✅ Reusable: Satu class untuk semua scenario

---

## 4. Bedah Kode & Perbandingan

### A. Perbandingan: Sebelum vs Sesudah Pemindahan

#### **SEBELUM (Semua di CsvFileReader)**

```typescript
// src/CsvFileReader.ts
import fs from 'fs';
import { dateStringToDate } from './utils';  // Football dependency
import { MatchResult } from './MatchResult'; // Football dependency

type MatchData = [Date, string, string, number, number, MatchResult, string];

export class CsvFileReader {
  data: MatchData[] = [];

  read(): void {
    this.data = fs
      .readFileSync(this.filename, { encoding: 'utf-8' })
      .split('\n')
      .map(row => row.split(','))
      .map(this.mapRow);
  }

  mapRow(row: string[]): MatchData {
    return [
      dateStringToDate(row[0]),
      row[1], row[2],
      parseInt(row[3]), parseInt(row[4]),
      row[5] as MatchResult,
      row[6]
    ];
  }
}
```

**Masalah:**
- ❌ Football dependencies tercampur di base class
- ❌ Tidak reusable
- ❌ Tidak flexible

#### **SESUDAH (Pisah ke MatchReader)**

```typescript
// src/CsvFileReader.ts
import fs from 'fs';
// Tidak ada football dependencies!

export abstract class CsvFileReader {
  data: MatchData[] = [];  // ← MASIH PROBLEM!

  constructor(public filename: string) {}

  read(): void {
    const rows = fs
      .readFileSync(this.filename, { encoding: 'utf-8' })
      .split('\n')
      .map(row => row.split(','));

    this.data = rows.map(row => this.mapRow(row));
  }

  abstract mapRow(row: string[]): MatchData;  // ← MASIH PROBLEM!
}

// src/MatchReader.ts
import { CsvFileReader } from './CsvFileReader';
import { dateStringToDate } from './utils';
import { MatchResult } from './MatchResult';

type MatchData = [Date, string, string, number, number, MatchResult, string];

export class MatchReader extends CsvFileReader {
  mapRow(row: string[]): MatchData {
    return [
      dateStringToDate(row[0]),
      row[1], row[2],
      parseInt(row[3]), parseInt(row[4]),
      row[5] as MatchResult,
      row[6]
    ];
  }
}
```

**Kelebihan:**
- ✅ Football dependencies pindah ke MatchReader
- ✅ CsvFileReader lebih generic
- ❌ MASIH: MatchData dependency di CsvFileReader

### B. Abstract Method Syntax

#### **Regular Method (Concrete)**
```typescript
class CsvFileReader {
  mapRow(row: string[]): MatchData {
    return [ /* implementation */ ];
  }
}
```

**Ciri-ciri:**
- Ada implementation (ada body dengan `{}`)
- Bisa langsung dipanggil
- Subclass bisa override (opsional)

#### **Abstract Method**
```typescript
abstract class CsvFileReader {
  abstract mapRow(row: string[]): MatchData;
  // Tidak ada implementation! Tidak ada {}
}
```

**Ciri-ciri:**
- Tidak ada implementation (tidak ada body)
- Hanya signature
- Subclass WAJIB implement
- Tidak bisa instantiate class yang punya abstract method

### C. Perbandingan: Masalah Reusability

#### **Dengan MatchData Coupling**

```typescript
export abstract class CsvFileReader {
  data: MatchData[] = [];
  abstract mapRow(row: string[]): MatchData;
}

// SCENARIO: Mau buat MovieReader
class MovieReader extends CsvFileReader {
  mapRow(row: string[]): MatchData {  // ERROR!
    return ["The Matrix", 1999, "Wachowskis", 8.7, "Sci-Fi"];
    // Type 'string' is not assignable to type 'Date'
    // Type 'number' is not assignable to type 'MatchResult'
  }
}

// ❌ TIDAK BISA! CsvFileReader paksa MatchData
```

#### **Tanpa MatchData Coupling (Generic)**

```typescript
export abstract class CsvFileReader<T> {
  data: T[] = [];
  abstract mapRow(row: string[]): T;
}

// SCENARIO: Mau buat MovieReader
type MovieData = [string, number, string, number, string];

class MovieReader extends CsvFileReader<MovieData> {
  mapRow(row: string[]): MovieData {
    return ["The Matrix", 1999, "Wachowskis", 8.7, "Sci-Fi"];
    // ✅ Works! Type sesuai dengan MovieData
  }
}

// ✅ BISA! CsvFileReader generic, fleksibel
```

### D. Visualisasi: Dependency Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│         DEPENDENCY FLOW: SEBELUM vs SESUDAH                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   SEBELUM (SEMUA DI CSVFILEREADER):                                        │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                  │      │
│   │  CsvFileReader                                                   │      │
│   │    ├─ Import dateStringFromDate ← Football dependency            │      │
│   │    ├─ Import MatchResult          ← Football dependency            │      │
│   │    ├─ Define MatchData             ← Football type               │      │
│   │    └─ Implement mapRow()          ← Football logic               │      │
│   │                                                                  │      │
│   │  ❌ Semua tercampur, tidak reusable                               │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   SESUDAH (PISAH KE MATCHREADER):                                         │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                  │      │
│   │  CsvFileReader (Abstract Base)                                  │      │
│   │    ├─ Tidak ada import football-specific                         │      │
│   │    ├─ Define MatchData (masih problem!)                          │      │
│   │    ├─ Abstract mapRow()                                          │      │
│   │    └─ Generic read() logic                                       │      │
│   │         │                                                        │      │
│   │         │ extends                                               │      │
│   │         ▼                                                        │      │
│   │  MatchReader (Concrete Subclass)                                │      │
│   │    ├─ Import dateStringFromDate ← Football dependency            │      │
│   │    ├─ Import MatchResult          ← Football dependency            │      │
│   │    ├─ Define MatchData             ← Football type               │      │
│   │    └─ Implement mapRow()          ← Football logic               │      │
│   │                                                                  │      │
│   │  ✅ Logic terpisah, tapi masih ada MatchData coupling            │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Common Mistakes & Best Practices

### ✅ DO: Move Specific Logic to Subclass

```typescript
// ✅ BENAR: Football logic di MatchReader
class MatchReader extends CsvFileReader {
  mapRow(row: string[]): MatchData {
    return [
      dateStringToDate(row[0]),  // Football-specific
      row[5] as MatchResult,     // Football-specific
      // ...
    ];
  }
}
```

### ❌ DON'T: Keep Specific Logic in Base Class

```typescript
// ❌ SALAH: Football logic di base class
abstract class CsvFileReader {
  import { dateStringToDate } from './utils';  // Football dependency!
  import { MatchResult } from './MatchResult'; // Football dependency!

  abstract mapRow(row: string[]): MatchData;   // Football type!
}
```

### ✅ DO: Use Abstract Methods

```typescript
// ✅ BENAR: Abstract method tanpa implementation
abstract class CsvFileReader {
  abstract mapRow(row: string[]): MatchData;
  // Tidak ada body, hanya signature
}
```

### ❌ DON'T: Provide Implementation for Abstract Method

```typescript
// ❌ SALAH: Abstract method dengan implementation
abstract class CsvFileReader {
  abstract mapRow(row: string[]): MatchData {
    return [ /* ... */ ];  // Error! Abstract method tidak boleh ada body
  }
}
```

### ✅ DO: Implement Abstract Method in Subclass

```typescript
// ✅ BENAR: Subclass wajib implement
class MatchReader extends CsvFileReader {
  mapRow(row: string[]): MatchData {  // Implement abstract method
    return [ /* ... */ ];
  }
}
```

### ❌ DON'T: Forget to Implement Abstract Method

```typescript
// ❌ ERROR: Tidak implement abstract method
class MatchReader extends CsvFileReader {
  // Tidak ada mapRow()!
  // Error: Class 'MatchReader' does not implement inherited abstract member 'mapRow'
}
```

---

## 6. Kesimpulan

### Apa yang Telah Kita Capai?

1. ✅ **Buat MatchReader Class:** Subclass yang implement `mapRow()`
2. ✅ **Pindahkan Dependencies:** `dateStringToDate` dan `MatchResult` ke MatchReader
3. ✅ **Ubah ke Abstract Class:** Mark `CsvFileReader` sebagai abstract
4. ✅ **Buat Abstract Method:** `mapRow()` tanpa implementation
5. ⚠️ **Masalah Belum Selesai:** `MatchData` dependency masih ada

### Masalah Utama: MatchData Type Coupling

**Lokasi Masalah:**
1. `data: MatchData[] = [];` ← Property type di CsvFileReader
2. `abstract mapRow(row: string[]): MatchData;` ← Return type di CsvFileReader

**Dampak:**
- CsvFileReader TIDAK reusable untuk CSV lain
- Subclass terpaksa return `MatchData`
- Tidak flexible

### Solusi yang Dibutuhkan: Generic Type Parameter

**Masalah Saat Ini:**
```typescript
export abstract class CsvFileReader {
  data: MatchData[] = [];  // ← Hardcoded ke MatchData
  abstract mapRow(row: string[]): MatchData;  // ← Hardcoded ke MatchData
}
```

**Solusi (Next Video):**
```typescript
export abstract class CsvFileReader<T> {
  data: T[] = [];  // ← Generic! Bisa apa saja
  abstract mapRow(row: string[]): T;  // ← Generic! Bisa apa saja
}
```

### Langkah Berikutnya

**Dari Transkrip:**
> "So let's take a quick pause right here. When we come back, the next video, we're going to really outline what the issue is here and why we don't want to have match data. And we're going to discuss how we're going to fix this up."

**Rencana:**
1. Bahas detail masalah `MatchData` coupling
2. Perkenalkan Generic Type Parameter
3. Implement solusi generic di CsvFileReader
4. Test dengan berbagai jenis subclass (MatchReader, MovieReader, dll)

**Status:** ✅ MatchReader dibuat! ⚠️ Masalah MatchData coupling teridentifikasi! Menunggu solusi generic type parameter.

### Struktur File Saat Ini

```
src/
├── CsvFileReader.ts          ← Abstract base class (masih ada MatchData dependency)
├── MatchReader.ts            ← Concrete subclass (football-specific)
├── MatchResult.ts
├── utils.ts
├── CsvFileReader.backup.ts  ← Backup untuk pendekatan kedua
└── index.ts
```
