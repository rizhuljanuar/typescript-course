# Implementasi Generics: CsvFileReader Reusable

## 1. Inti Pembahasan (TL;DR)
Kita mengimplementasikan **generic abstract class** untuk `CsvFileReader` dan menyelesaikan refactor pendekatan pertama. `CsvFileReader` sekarang adalah `abstract class CsvFileReader<T>` dengan type parameter `T` yang menggantikan semua referensi ke `MatchData`. `MatchData` type dipindahkan ke `MatchReader.ts`. Di `index.ts`, kita ganti `CsvFileReader` dengan `MatchReader`. Hasilnya: CsvFileReader sekarang **100% reusable** untuk semua jenis CSV, tidak ada lagi referensi ke football-specific types.

---

## 2. Visualisasi Konsep (Generic Abstract Class)

### Struktur Final: Generic Abstract Class

```
┌─────────────────────────────────────────────────────────────────────────────┐
│      STRUKTUR FINAL: GENERIC ABSTRACT CLASS PATTERN                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   CSVFILEREADER.TS (GENERIC ABSTRACT BASE CLASS):                          │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  import fs from 'fs';                                            │      │
│   │  // Tidak ada import football-specific!                         │      │
│   │                                                                  │      │
│   │  export abstract class CsvFileReader<T> {  ← GENERIC CLASS      │      │
│   │    data: T[] = [];  ← Generic property                          │      │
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
│   │    abstract mapRow(row: string[]): T;  ← Generic method         │      │
│   │  }                                                               │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   MATCHREADER.TS (CONCRETE SUBCLASS):                                      │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  import { CsvFileReader } from './CsvFileReader';               │      │
│   │  import { dateStringToDate } from './utils';                     │      │
│   │  import { MatchResult } from './MatchResult';                   │      │
│   │                                                                  │      │
│   │  type MatchData = [Date, string, string, number, number,        │      │
│   │                   MatchResult, string];                          │      │
│   │                                                                  │      │
│   │  export class MatchReader extends CsvFileReader<MatchData> {   │      │
│   │    // ↑ Pass MatchData sebagai type parameter T                 │      │
│   │                                                                  │      │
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
│   INDEX.TS (PENGGUNAAN):                                                    │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  import { MatchReader } from './MatchReader';  // Bukan CsvFile! │      │
│   │  import { MatchResult } from './MatchResult';                    │      │
│   │                                                                  │      │
│   │  const reader = new MatchReader('football.csv');                │      │
│   │  reader.read();                                                 │      │
│   │                                                                  │      │
│   │  let manUnitedWins = 0;                                          │      │
│   │  for (let match of reader.data) {                               │      │
│   │    if (match[1] === 'Man United' && match[5] === MatchResult.HomeWin) │      │
│   │      manUnitedWins++;                                            │      │
│   │    }                                                             │      │
│   │  }                                                               │      │
│   │  console.log(`Man United won ${manUnitedWins} games`);          │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Generic Type Replacement

```
┌─────────────────────────────────────────────────────────────────────────────┐
│      GENERIC TYPE REPLACEMENT: CSVFILEREADER<T>                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   DEFINISI GENERIC:                                                        │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                  │      │
│   │  export abstract class CsvFileReader<T> {                       │      │
│   │    data: T[] = [];                                              │      │
│   │    abstract mapRow(row: string[]): T;                            │      │
│   │  }                                                               │      │
│   │                                                                  │      │
│   │  T adalah placeholder untuk type yang akan ditentukan nanti      │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   PENGGUNAAN 1: MatchReader dengan MatchData                              │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                  │      │
│   │  class MatchReader extends CsvFileReader<MatchData> {           │      │
│   │    mapRow(row: string[]): MatchData { /* ... */ }              │      │
│   │  }                                                               │      │
│   │                                                                  │      │
│   │  TypeScript "mengganti" T dengan MatchData:                     │      │
│   │  export abstract class CsvFileReader<MatchData> {              │      │
│   │    data: MatchData[] = [];                                      │      │
│   │    abstract mapRow(row: string[]): MatchData;                   │      │
│   │  }                                                               │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   PENGGUNAAN 2: MovieReader dengan MovieData (Contoh)                     │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                  │      │
│   │  type MovieData = [string, number, string, number, string];     │      │
│   │                                                                  │      │
│   │  class MovieReader extends CsvFileReader<MovieData> {           │      │
│   │    mapRow(row: string[]): MovieData { /* ... */ }              │      │
│   │  }                                                               │      │
│   │                                                                  │      │
│   │  TypeScript "mengganti" T dengan MovieData:                     │      │
│   │  export abstract class CsvFileReader<MovieData> {               │      │
│   │    data: MovieData[] = [];                                      │      │
│   │    abstract mapRow(row: string[]): MovieData;                   │      │
│   │  }                                                               │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   KELEBIHAN:                                                                │
│   - Satu CsvFileReader class untuk semua jenis CSV                        │      │
│   - Type-safe: TypeScript tahu exact type untuk setiap subclass          │      │
│   - Reusable: Logic CSV reading tidak perlu ditulis ulang                │      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Perubahan File Structure

```
┌─────────────────────────────────────────────────────────────────────────────┐
│      PERUBAHAN FILE STRUCTURE                                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   SEBELUM REFACTOR:                                                        │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  src/                                                            │      │
│   │  ├── CsvFileReader.ts          ← Semua logic (football + generic)│      │
│   │  ├── MatchResult.ts                                              │      │
│   │  ├── utils.ts                                                    │      │
│   │  └── index.ts                                                    │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   SESUDAH REFACTOR (VERSION 1):                                            │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  src/                                                            │      │
│   │  ├── CsvFileReader.ts          ← Generic abstract base class   │      │
│   │  ├── MatchReader.ts            ← Football-specific subclass    │      │
│   │  ├── MatchResult.ts                                              │      │
│   │  ├── utils.ts                                                    │      │
│   │  ├── CsvFileReader.backup.ts  ← Backup untuk version 2          │      │
│   │  └── index.ts                    ← Pakai MatchReader            │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   PERUBAHAN PENTING:                                                        │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  1. CsvFileReader.ts                                            │      │
│   │     - Menjadi generic abstract class                            │      │
│   │     - Tidak ada referensi ke MatchData/MatchResult              │      │
│   │     - 100% reusable untuk semua CSV                             │      │
│   │                                                                  │      │
│   │  2. MatchReader.ts (BARU!)                                       │      │
│   │     - Subclass untuk football-specific logic                    │      │
│   │     - Define MatchData type                                      │      │
│   │     - Implement mapRow() method                                  │      │
│   │                                                                  │      │
│   │  3. index.ts                                                      │      │
│   │     - Import MatchReader (bukan CsvFileReader)                   │      │
│   │     - Instantiate MatchReader                                    │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 🎯 **Step 1: Update CsvFileReader ke Generic Class**

**Dari Transkrip:**
> "So CSV file reader is now going to be a generic class. So whenever we make use of this class in any way, shape or form, we're going to have to pass in the type to customize CSV file reader."

**Sebelum (Masih ada MatchData):**
```typescript
// src/CsvFileReader.ts
import fs from 'fs';
import { MatchResult } from './MatchResult';  // ← Hapus ini

type MatchData = [Date, string, string, number, number, MatchResult, string];  // ← Hapus ini

export abstract class CsvFileReader {  // ← Bukan generic
  data: MatchData[] = [];  // ← Hardcoded MatchData

  constructor(public filename: string) {}

  read(): void {
    const rows = fs
      .readFileSync(this.filename, { encoding: 'utf-8' })
      .split('\n')
      .map(row => row.split(','));

    this.data = rows.map(row => this.mapRow(row));
  }

  abstract mapRow(row: string[]): MatchData;  // ← Hardcoded MatchData
}
```

**Sesudah (Generic Class):**
```typescript
// src/CsvFileReader.ts
import fs from 'fs';
// Tidak ada import football-specific!

export abstract class CsvFileReader<T> {  // ← Generic type parameter T
  data: T[] = [];  // ← Generic property

  constructor(public filename: string) {}

  read(): void {
    const rows = fs
      .readFileSync(this.filename, { encoding: 'utf-8' })
      .split('\n')
      .map(row => row.split(','));

    this.data = rows.map(row => this.mapRow(row));
  }

  abstract mapRow(row: string[]): T;  // ← Generic return type
}
```

**Perubahan:**
1. ❌ Hapus import `MatchResult`
2. ❌ Hapus type definition `MatchData`
3. ✅ Tambah type parameter `<T>` ke class
4. ✅ Ubah `data: MatchData[]` → `data: T[]`
5. ✅ Ubah `mapRow(): MatchData` → `mapRow(): T`

### 📝 **Step 2: Pindahkan MatchData ke MatchReader**

**Dari Transkrip:**
> "I'm not going to take our type data definition because we don't need this inside of this file anymore. I'm going to cut it out and I'm going to put it over inside of Match Reader."

**Update MatchReader:**
```typescript
// src/MatchReader.ts
import { CsvFileReader } from './CsvFileReader';
import { dateStringToDate } from './utils';
import { MatchResult } from './MatchResult';

// MatchData dipindahkan ke sini
type MatchData = [
  Date,
  string,
  string,
  number,
  number,
  MatchResult,
  string
];

// Pass MatchData sebagai type parameter T
export class MatchReader extends CsvFileReader<MatchData> {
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

**Penjelasan:**
- `MatchData` sekarang di `MatchReader.ts`
- `MatchReader extends CsvFileReader<MatchData>`
- TypeScript mengganti `T` dengan `MatchData` di CsvFileReader

### 🔧 **Step 3: Update index.ts**

**Dari Transkrip:**
> "So I'm going to flip back over there. We still have a reference to CSV file reader here. Remember, we are no longer going to create references or instances of CSV file reader. Instead, this is going to be a match reader. So I'm going to update the import statement. And update the file as well."

**Sebelum:**
```typescript
// src/index.ts
import { CsvFileReader } from './CsvFileReader';  // ← Import base class
import { MatchResult } from './MatchResult';

const reader = new CsvFileReader('football.csv');  // ← Tidak bisa lagi!
// Error! Cannot create an instance of an abstract class
```

**Sesudah:**
```typescript
// src/index.ts
import { MatchReader } from './MatchReader';  // ← Import subclass
import { MatchResult } from './MatchResult';

const reader = new MatchReader('football.csv');  // ← Concrete class
reader.read();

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

**Perubahan:**
1. Import `MatchReader` (bukan `CsvFileReader`)
2. Instantiate `MatchReader` (bukan `CsvFileReader`)
3. Sisanya tetap sama!

### ✅ **Step 4: Testing**

**Dari Transkrip:**
> "So now we can save everything, flip back over to our terminal, and we should see. Man United won 18 games. Awesome."

**Output:**
```bash
$ npm start
Man United won 18 games
```

**Verifikasi:**
- ✅ Program berjalan tanpa error
- ✅ Hasil tetap sama (18 wins)
- ✅ CsvFileReader sekarang reusable

### 📊 **Generic Type Usage dalam Class**

**Dari Transkrip:**
> "Now, we spoke about changing the type of the data property right here. But just to be clear, we can use the generic for anything inside the class body that we want. So for example, we could have a function inside of here called like add and we can say that maybe add takes a argument of type T and it returns an argument of type T as well."

**Contoh Penggunaan Generic dalam Class:**

```typescript
class HoldAnything<T> {
  data: T;

  // Generic untuk property
  constructor(data: T) {
    this.data = data;
  }

  // Generic untuk method parameter dan return type
  add(value: T): T {
    return value;
  }

  // Generic untuk return type saja
  getData(): T {
    return this.data;
  }
}

// Instance 1: number
const holdNumber = new HoldAnything<number>(123);
holdNumber.add(456);  // T = number
holdNumber.getData();  // Returns number

// Instance 2: string
const holdString = new HoldAnything<string>("hello");
holdString.add("world");  // T = string
holdString.getData();  // Returns string
```

---

## 4. Bedah Kode & Perbandingan

### A. Perbandingan: Sebelum vs Sesudah Generic

#### **SEBELUM (Hardcoded MatchData)**

```typescript
// CsvFileReader.ts
export abstract class CsvFileReader {
  data: MatchData[] = [];  // ← Hardcoded
  abstract mapRow(row: string[]): MatchData;  // ← Hardcoded
}

// MatchReader.ts
export class MatchReader extends CsvFileReader {
  mapRow(row: string[]): MatchData { /* ... */ }
}

// index.ts
const reader = new CsvFileReader('football.csv');  // Error! Abstract class
```

**Masalah:**
- ❌ CsvFileReader terikat ke MatchData
- ❌ Tidak reusable untuk CSV lain
- ❌ Tidak bisa instantiate abstract class

#### **SESUDAH (Generic T)**

```typescript
// CsvFileReader.ts
export abstract class CsvFileReader<T> {
  data: T[] = [];  // ← Generic!
  abstract mapRow(row: string[]): T;  // ← Generic!
}

// MatchReader.ts
export class MatchReader extends CsvFileReader<MatchData> {
  mapRow(row: string[]): MatchData { /* ... */ }
}

// index.ts
const reader = new MatchReader('football.csv');  // Works!
```

**Kelebihan:**
- ✅ CsvFileReader generic dan reusable
- ✅ Bisa dipakai untuk semua jenis CSV
- ✅ Concrete class bisa di-instantiate

### B. Visualisasi Generic Type Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│      GENERIC TYPE FLOW: DEFINISI → PENGGUNAAN → REPLACEMENT                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   1. DEFINISI GENERIC CLASS                                                 │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                  │      │
│   │  export abstract class CsvFileReader<T> {                       │      │
│   │    data: T[] = [];                                              │      │
│   │    abstract mapRow(row: string[]): T;                            │      │
│   │  }                                                               │      │
│   │                                                                  │      │
│   │  T adalah placeholder (seperti variable untuk type)              │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                              │                                           │
│                              │ extends                                  │      │
│                              ▼                                           │      │
│   2. SUBCLASS MENGEXTEND DENGAN TYPE PARAMETER                        │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                  │      │
│   │  class MatchReader extends CsvFileReader<MatchData> {           │      │
│   │    mapRow(row: string[]): MatchData { /* ... */ }              │      │
│   │  }                                                               │      │
│   │                  └───────────┬───────────┘                       │      │
│   │                              │                                   │      │
│   │                              └─→ Pass MatchData sebagai T         │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                              │                                           │      │
│                              │ TypeScript "mengganti" T               │      │
│                              ▼                                           │      │
│   3. TYPE REPLACEMENT (INTERNAL)                                       │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                  │      │
│   │  export abstract class CsvFileReader<MatchData> {              │      │
│   │    data: MatchData[] = [];  // T → MatchData                   │      │
│   │    abstract mapRow(row: string[]): MatchData;  // T → MatchData │      │
│   │  }                                                               │      │
│   │                                                                  │      │
│   │  Setiap T diganti dengan MatchData                              │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                              │                                           │      │
│                              │ instance                                  │      │
│                              ▼                                           │      │
│   4. INSTANSIASI CONCRETE CLASS                                          │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                  │      │
│   │  const reader = new MatchReader('football.csv');                │      │
│   │                                                                  │      │
│   │  reader.data adalah MatchData[]                                  │      │
│   │  reader.mapRow() return MatchData                                │      │
│   │                                                                  │      │
│   │  Type inference bekerja dengan sempurna!                         │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### C. Contoh Subclass Lain: MovieReader

**Untuk menunjukkan reusability:**

```typescript
// src/MovieReader.ts
import { CsvFileReader } from './CsvFileReader';

type MovieData = [
  string,  // Title
  number,  // Year
  string,  // Director
  number,  // Rating
  string   // Genre
];

export class MovieReader extends CsvFileReader<MovieData> {
  mapRow(row: string[]): MovieData {
    return [
      row[0],              // Title
      parseInt(row[1]),    // Year
      row[2],              // Director
      parseFloat(row[3]),  // Rating
      row[4]               // Genre
    ];
  }
}

// Penggunaan
import { MovieReader } from './MovieReader';

const movieReader = new MovieReader('movies.csv');
movieReader.read();

// movieReader.data adalah MovieData[]
console.log(movieReader.data[0][0]);  // Title (string)
console.log(movieReader.data[0][3]);  // Rating (number)
```

**Kelebihan:**
- ✅ CsvFileReader reusable untuk movies CSV
- ✅ Tidak perlu tulis ulang CSV reading logic
- ✅ Type-safe untuk MovieData

### D. Perbandingan: Dua Pendekatan Refactor

| Aspect | Pendekatan 1: Abstract Class + Generic | Pendekatan 2: (Akan dibahas) |
|--------|----------------------------------------|-------------------------------|
| **Pattern** | Inheritance | Composition |
| **Base Class** | `CsvFileReader<T>` abstract | Generic class |
| **Subclass** | `MatchReader` extends base | Converter function |
| **Flexibility** | Good | Very Good |
| **Complexity** | Medium | Low |
| **Type Safety** | Excellent | Excellent |
| **Reusability** | High | Very High |

---

## 5. Common Mistakes & Best Practices

### ✅ DO: Make Base Class Generic

```typescript
// ✅ BENAR: Generic abstract base class
export abstract class CsvFileReader<T> {
  data: T[] = [];
  abstract mapRow(row: string[]): T;
}
```

### ❌ DON'T: Keep Base Class Hardcoded

```typescript
// ❌ SALAH: Hardcoded type di base class
export abstract class CsvFileReader {
  data: MatchData[] = [];  // Tidak reusable!
  abstract mapRow(row: string[]): MatchData;
}
```

### ✅ DO: Pass Type Parameter in Subclass

```typescript
// ✅ BENAR: Subclass pass type parameter
export class MatchReader extends CsvFileReader<MatchData> {
  mapRow(row: string[]): MatchData { /* ... */ }
}
```

### ❌ DON'T: Forget Type Parameter

```typescript
// ❌ ERROR: Lupa type parameter
export class MatchReader extends CsvFileReader {
  // Error! Generic type 'T' requires 1 type argument(s)
}
```

### ✅ DO: Move Specific Types to Subclass

```typescript
// ✅ BENAR: MatchData di subclass
class MatchReader extends CsvFileReader<MatchData> {
  mapRow(row: string[]): MatchData { /* ... */ }
}

// CsvFileReader tidak tahu tentang MatchData
```

### ❌ DON'T: Keep Specific Types in Base Class

```typescript
// ❌ SALAH: MatchData di base class
import { MatchResult } from './MatchResult';  // Football dependency!

type MatchData = [Date, string, string, number, number, MatchResult, string];

export abstract class CsvFileReader<T> {
  data: MatchData[] = [];  // Tidak gunakan T!
}
```

### ✅ DO: Use Concrete Subclass in Application

```typescript
// ✅ BENAR: Gunakan concrete subclass
import { MatchReader } from './MatchReader';

const reader = new MatchReader('football.csv');
```

### ❌ DON'T: Try to Instantiate Abstract Class

```typescript
// ❌ ERROR: Tidak bisa instantiate abstract class
import { CsvFileReader } from './CsvFileReader';

const reader = new CsvFileReader('football.csv');
// Error! Cannot create an instance of an abstract class
```

---

## 6. Kesimpulan

### Apa yang Telah Kita Capai?

1. ✅ **Implement Generic Class:** `CsvFileReader<T>` sekarang generic
2. ✅ **Hapus Football Dependencies:** Tidak ada `MatchData` di base class
3. ✅ **Pindahkan MatchData:** Type definition pindah ke `MatchReader`
4. ✅ **Update index.ts:** Ganti ke `MatchReader`
5. ✅ **Testing Berhasil:** Output "Man United won 18 games"
6. ✅ **100% Reusable:** CsvFileReader bisa dipakai untuk semua CSV

### Struktur Final: Version 1 Refactor

```typescript
// CsvFileReader.ts - Generic Abstract Base Class
export abstract class CsvFileReader<T> {
  data: T[] = [];
  constructor(public filename: string) {}
  read(): void { /* generic CSV reading logic */ }
  abstract mapRow(row: string[]): T;
}

// MatchReader.ts - Football-Specific Subclass
type MatchData = [Date, string, string, number, number, MatchResult, string];

export class MatchReader extends CsvFileReader<MatchData> {
  mapRow(row: string[]): MatchData { /* football logic */ }
}

// index.ts - Application Code
const reader = new MatchReader('football.csv');
reader.read();
// reader.data adalah MatchData[]
```

### Kelebihan Pendekatan 1

**Abstract Class + Generic:**
- ✅ Clear separation: Generic logic di base, specific logic di subclass
- ✅ Traditional OOP: Mudah dipahami developer familiar dengan inheritance
- ✅ Type-safe: TypeScript ensure generic type consistency
- ✅ Reusable: Satu base class untuk semua jenis CSV

### Langkah Berikutnya

**Dari Transkrip:**
> "So let's take a quick pause right here. When we come back to the next video, we're going to start to refactor CSV file reader a second time and take a look at a very different way of getting some amount of code reuse without using an abstract class."

**Pendekatan 2 (Next):**
- Tidak menggunakan abstract class
- Tidak menggunakan inheritance
- Menggunakan composition pattern
- Akan dibahas di video berikutnya

### Struktur File Final

```
src/
├── CsvFileReader.ts          ← Generic abstract base class (Version 1)
├── MatchReader.ts            ← Concrete subclass (football)
├── MatchResult.ts
├── utils.ts
├── CsvFileReader.backup.ts  ← Backup untuk Version 2
└── index.ts
```

**Status:** ✅ Version 1 refactor selesai! CsvFileReader sekarang 100% reusable dengan generic abstract class pattern. Siap untuk pendekatan refactor kedua.
