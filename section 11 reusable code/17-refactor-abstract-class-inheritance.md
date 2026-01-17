# Refactor Pendekatan 1: Abstract Class & Inheritance

## 1. Inti Pembahasan (TL;DR)
Kita mulai refactor pertama untuk membuat `CsvFileReader` reusable lagi dengan pendekatan **Abstract Class & Inheritance**. Langkah pertama: Extract anonymous function (conversion logic) ke method `mapRow()`. Ini membuat `read()` method 100% reusable. Langkah kedua: Ubah `CsvFileReader` menjadi **abstract class** dengan `abstract mapRow()` method. Subclass (`MatchReader`) akan implement method ini untuk football-specific logic. Dengan cara ini, `read()` method bisa di-reuse untuk berbagai jenis CSV dengan membuat subclass yang berbeda.

---

## 2. Visualisasi Konsep (Abstract Class Pattern)

### Masalah: Custom Logic Tercampur dengan Generic Logic

```
┌─────────────────────────────────────────────────────────────────────────────┐
│         MASALAH: CUSTOM LOGIC TERCAMPUR DENGAN GENERIC LOGIC                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   READ METHOD SAAT INI:                                                    │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  read(): void {                                                │      │
│   │    this.data = fs                                              │      │
│   │      .readFileSync(this.filename, { encoding: 'utf-8' })      │      │
│   │      .split('\n')                                              │      │
│   │      .map((row: string): string[] => row.split(','))          │      │
│   │      .map((row: string[]): MatchData => {  ← ANONYMOUS FUNCTION │      │
│   │        return [                                                 │      │
│   │          dateStringToDate(row[0]),   ← Football-specific        │      │
│   │          row[1],                     ← Football-specific        │      │
│   │          row[2],                     ← Football-specific        │      │
│   │          parseInt(row[3]),           ← Football-specific        │      │
│   │          parseInt(row[4]),           ← Football-specific        │      │
│   │          row[5] as MatchResult,      ← Football-specific!       │      │
│   │          row[6]                      ← Football-specific        │      │
│   │        ];                                                        │      │
│   │      });                                                          │      │
│   │  }                                                                │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   PEMISAHAN LOGIC:                                                         │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  GENERIC LOGIC (bisa untuk semua CSV):                          │      │
│   │  ────────────────────────────────────────────────────────────  │      │
│   │  - readFileSync() ← Baca file                                   │      │
│   │  - split('\n')     ← Split baris                                │      │
│   │  - map(split(',')) ← Split kolom                                │      │
│   │                                                                  │      │
│   │  CUSTOM LOGIC (hanya untuk football):                           │      │
│   │  ────────────────────────────────────────────────────────────  │      │
│   │  - dateStringToDate(row[0])    ← Football date format           │      │
│   │  - row[5] as MatchResult       ← Football result enum          │      │
│   │  - MatchData tuple             ← Football structure            │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   ❌ MASALAH:                                                              │
│   - Generic logic dan custom logic tercampur dalam satu method            │
│   - Tidak bisa reuse generic logic tanpa custom logic                     │
│   - Anonymous function susah di-override di subclass                     │      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Solusi: Extract Method + Abstract Class

```
┌─────────────────────────────────────────────────────────────────────────────┐
│         SOLUSI: EXTRACT METHOD + ABSTRACT CLASS                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   STEP 1: EXTRACT ANONYMOUS FUNCTION                                       │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  SEBELUM:                                                        │      │
│   │  .map((row: string[]): MatchData => {                            │      │
│   │    return [/* football logic */];                                │      │
│   │  })                                                              │      │
│   │                                                                  │      │
│   │  SESUDAH:                                                        │      │
│   │  .map(this.mapRow)  ← Reference ke method                       │      │
│   │                                                                  │      │
│   │  mapRow(row: string[]): MatchData {                              │      │
│   │    return [/* football logic */];                                │      │
│   │  }                                                               │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   STEP 2: BUAT ABSTRACT CLASS                                              │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  abstract class CsvFileReader {                                  │      │
│   │    data: MatchData[] = [];                                       │      │
│   │                                                                  │      │
│   │    constructor(public filename: string) {}                      │      │
│   │                                                                  │      │
│   │    read(): void {                                               │      │
│   │      // GENERIC LOGIC (reusable!)                               │      │
│   │      const rows = fs                                            │      │
│   │        .readFileSync(this.filename, { encoding: 'utf-8' })      │      │
│   │        .split('\n')                                             │      │
│   │        .map(row => row.split(','));                             │      │
│   │                                                                  │      │
│   │      // Call abstract method (subclass wajib implement)         │      │
│   │      this.data = rows.map(this.mapRow);                         │      │
│   │    }                                                             │      │
│   │                                                                  │      │
│   │    // ABSTRACT METHOD (subclass wajib implement)                │      │
│   │    abstract mapRow(row: string[]): MatchData;                   │      │
│   │  }                                                               │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   STEP 3: BUAT SUBCLASS                                                    │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  class MatchReader extends CsvFileReader {                     │      │
│   │    // Implement abstract method dengan football-specific logic  │      │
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
│   ✅ KELEBIHAN:                                                            │
│   - read() method 100% reusable (semua jenis CSV)                        │      │
│   - Custom logic terisolasi di subclass                                 │      │
│   - Bisa buat banyak subclass untuk CSV berbeda                          │      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Struktur Inheritance: Multiple Subclasses

```
┌─────────────────────────────────────────────────────────────────────────────┐
│         STRUKTUR INHERITANCE: ABSTRACT CLASS & SUBCLASSES                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ABSTRACT CLASS (BASE):                                                   │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                  │      │
│   │   abstract class CsvFileReader<T> {                             │      │
│   │                                                                  │      │
│   │     // GENERIC METHOD (implementasi ada di sini)                │      │
│   │     read(): void {                                              │      │
│   │       // Baca file, split baris & kolom                         │      │
│   │       const rows = fs.readFileSync(...)                          │      │
│   │         .split('\n')                                             │      │
│   │         .map(row => row.split(','));                             │      │
│   │                                                                  │      │
│   │       // Delegate ke subclass                                   │      │
│   │       this.data = rows.map(row => this.mapRow(row));            │      │
│   │     }                                                            │      │
│   │                                                                  │      │
│   │     // ABSTRACT METHOD (subclass wajib implement)               │      │
│   │     abstract mapRow(row: string[]): T;                          │      │
│   │                                                                  │      │
│   │     data: T[] = [];                                             │      │
│   │   }                                                              │      │
│   │                                                                  │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                │                                           │
│                                │ extends                                  │      │
│                ┌───────────────┴───────────────┐                          │
│                │                               │                          │
│                ▼                               ▼                          │
│   ┌────────────────────────┐      ┌────────────────────────┐              │
│   │   SUBCLASS 1           │      │   SUBCLASS 2           │              │
│   │   MatchReader          │      │   MovieReader          │              │
│   │                        │      │                        │              │
│   │   mapRow(row):         │      │   mapRow(row):         │              │
│   │   MatchData {          │      │   MovieData {          │              │
│   │     // Football logic  │      │     // Movie logic      │              │
│   │     return [           │      │     return [           │              │
│   │       Date,            │      │       string,           │              │
│   │       string,          │      │       string,           │              │
│   │       number,          │      │       number,           │              │
│   │       MatchResult,     │      │       number,           │              │
│   │       string           │      │       Rating             │              │
│   │     ];                 │      │     ];                 │              │
│   │   }                    │      │   }                    │              │
│   │ }                      │      │ }                      │              │
│   └────────────────────────┘      └────────────────────────┘              │
│                                                                             │
│   PENGGUNAAN:                                                               │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  // Football CSV                                                │      │
│   │  const matchReader = new MatchReader('football.csv');           │      │
│   │  matchReader.read();                                            │      │
│   │  // read() dari CsvFileReader, mapRow() dari MatchReader       │      │
│   │                                                                  │      │
│   │  // Movie CSV                                                   │      │
│   │  const movieReader = new MovieReader('movies.csv');             │      │
│   │  movieReader.read();                                            │      │
│   │  // read() dari CsvFileReader, mapRow() dari MovieReader       │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 🎯 **Langkah 1: Extract Method (mapRow)**

**Dari Transkrip:**
> "Before we start talking about the big refactor we're going to do, I want to extract this function right here into a helper method on the class. The reason we're doing this is just to help you understand the refactor. We're going to do a little bit better."

**Kenapa Extract Method Dulu?**
- Memisahkan generic logic dari custom logic
- Membuat kode lebih mudah dipahami
- Persiapan untuk abstract class pattern

**Sebelum (Anonymous Function):**
```typescript
// src/CsvFileReader.ts
export class CsvFileReader {
  data: MatchData[] = [];

  read(): void {
    this.data = fs
      .readFileSync(this.filename, { encoding: 'utf-8' })
      .split('\n')
      .map((row: string): string[] => row.split(','))
      .map((row: string[]): MatchData => {  // ← Anonymous function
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

**Sesudah (Extract Method):**
```typescript
// src/CsvFileReader.ts
export class CsvFileReader {
  data: MatchData[] = [];

  read(): void {
    this.data = fs
      .readFileSync(this.filename, { encoding: 'utf-8' })
      .split('\n')
      .map((row: string): string[] => row.split(','))
      .map(this.mapRow);  // ← Reference ke method
  }

  // Helper method (extract dari anonymous function)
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

**Perhatikan:**
```typescript
.map(this.mapRow)  // ← Tanpa parentheses!
```

**Ini bukan:**
```typescript
.map(this.mapRow())  // ❌ Salah! Ini memanggil function
```

**Tapi:**
```typescript
.map(this.mapRow)  // ✅ Benar! Ini me-reference function
```

**Penjelasan:**
- `.map()` butuh function sebagai argument
- `this.mapRow` adalah reference ke method
- `this.mapRow()` adalah hasil pemanggilan method
- Kita ingin passing reference, bukan memanggil method

### 💡 **Kelebihan Extract Method**

**Dari Transkrip:**
> "So this has an immediate impact here. Now, our read method is 100% reusable, more or less. It doesn't have any references inside of here, like very distinctly to any specific CSV file. And we've now isolated all the custom logic into Map Row instead."

**Kelebihan:**

1. **Separation of Concerns:**
   ```typescript
   read() method  → Generic CSV reading logic
   mapRow() method → Football-specific conversion logic
   ```

2. **Reusable:**
   ```typescript
   // read() sekarang reusable untuk semua CSV
   // Hanya mapRow() yang perlu di-override
   ```

3. **Easier to Understand:**
   ```typescript
   // Lebih jelas apa tugas setiap method
   read()  → Baca dan parse CSV
   mapRow() → Konversi satu baris data
   ```

### 🏗️ **Langkah 2: Ubah ke Abstract Class**

**Dari Transkrip:**
> "We're going to turn CSV file reader into an abstract class. Remember what abstract classes are in TypeScript. There are classes that we're never going to use to create an instance of an object. So we're never going to create an instance of CSV file reader anymore."

**Konsep Abstract Class:**
- Class yang tidak bisa di-instantiate langsung
- Bisa memiliki method dengan implementasi
- Bisa memiliki abstract method (tanpa implementasi)
- Subclass wajib implement semua abstract method

**Sebelum (Regular Class):**
```typescript
export class CsvFileReader {
  data: MatchData[] = [];

  read(): void {
    // Implementation
  }

  mapRow(row: string[]): MatchData {
    // Football-specific implementation
  }
}

// Bisa di-instantiate
const reader = new CsvFileReader('football.csv'); // ✅ Works
```

**Sesudah (Abstract Class):**
```typescript
export abstract class CsvFileReader {  // ← abstract keyword
  data: MatchData[] = [];

  read(): void {
    // Generic implementation (reusable)
    const rows = fs
      .readFileSync(this.filename, { encoding: 'utf-8' })
      .split('\n')
      .map(row => row.split(','));

    // Delegate ke abstract method
    this.data = rows.map(this.mapRow);
  }

  // Abstract method (tanpa implementasi)
  abstract mapRow(row: string[]): MatchData;
}

// TIDAK bisa di-instantiate langsung
const reader = new CsvFileReader('football.csv'); // ❌ Error!
```

**Kenapa Error?**
- Abstract class tidak bisa di-instantiate
- Harus lewat subclass yang implement abstract method

### 📝 **Langkah 3: Buat Subclass (MatchReader)**

**Dari Transkrip:**
> "So this subclass right here, which we are going to call a match reader, is going to have some information about how to convert a very specific row of data. And so this match reader would be customized specifically for football CSV."

**Subclass Implementasi:**
```typescript
// src/MatchReader.ts
import { CsvFileReader } from './CsvFileReader';
import { dateStringToDate } from './utils';
import { MatchResult } from './MatchResult';
import { MatchData } from './CsvFileReader'; // Asumsi type di-export

export class MatchReader extends CsvFileReader {
  // Implement abstract method dengan football-specific logic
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

**Penggunaan:**
```typescript
// src/index.ts
import { MatchReader } from './MatchReader';

const reader = new MatchReader('football.csv');
reader.read();

// reader.data sekarang berisi MatchData[]
console.log(reader.data[0]); // [Date, string, string, number, number, MatchResult, string]
```

### 🎯 **Cara Kerja Inheritance**

```
FLOW EXECUTION:

1. new MatchReader('football.csv')
   │
   │  → MatchReader extends CsvFileReader
   │  → Constructor CsvFileReader dipanggil
   │
   ▼
2. reader.read()
   │
   │  → read() method dari CsvFileReader (base class)
   │  → Generic CSV reading logic dijalankan
   │  - Baca file
   │  - Split baris
   │  - Split kolom
   │
   ▼
3. this.mapRow(row)
   │
   │  → mapRow() abstract method diCsvFileReader
   │  → TAPI implementasinya ada di MatchReader!
   │  - Ini adalah polymorphism
   │  - Subclass implement abstract method dari base class
   │
   ▼
4. Football-specific conversion
   │
   │  → mapRow() di MatchReader dipanggil
   │  - dateStringToDate(row[0])
   │  - parseInt(row[3])
   │  - row[5] as MatchResult
   │  - dll
   │
   ▼
5. this.data = convertedData
   │
   │  → Data tersimpan di property
   │  → Siap digunakan untuk analisis
   │
   ▼
6. reader.data
   │
   │  → Array of MatchData tuples
   │  → Type-safe dan siap digunakan
```

### 🔄 **Contoh Subclass Lain: MovieReader**

**Dari Transkrip:**
> "Let's imagine that maybe we want to parse some CSV file. There has information about movies. We might create a new class called like Movie Reader. This would extend to CSV file reader and all we would have to do is implement a map row function that like returns maybe something of type, I don't know, movie data or something like that."

**Type Definition:**
```typescript
// src/MovieReader.ts
type MovieData = [
  string,  // Title
  number,  // Year
  string,  // Director
  number,  // Rating
  string   // Genre
];

export class MovieReader extends CsvFileReader {
  data: MovieData[] = [];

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
```

**Penggunaan:**
```typescript
// src/movies.ts
import { MovieReader } from './MovieReader';

const movieReader = new MovieReader('movies.csv');
movieReader.read();

// read() dari CsvFileReader (reusable!)
// mapRow() dari MovieReader (movie-specific)

console.log(movieReader.data[0]);
// ["The Matrix", 1999, "Wachowskis", 8.7, "Sci-Fi"]
```

---

## 4. Bedah Kode & Perbandingan

### A. Evolusi Kode: Step by Step

#### **Versi 1: Original (Anonymous Function)**
```typescript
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

**Masalah:**
- ❌ Custom logic tercampur dengan generic logic
- ❌ Tidak reusable untuk CSV lain

#### **Versi 2: Extract Method**
```typescript
export class CsvFileReader {
  data: MatchData[] = [];

  read(): void {
    this.data = fs
      .readFileSync(this.filename, { encoding: 'utf-8' })
      .split('\n')
      .map((row: string): string[] => row.split(','))
      .map(this.mapRow);  // ← Reference ke method
  }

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

**Kelebihan:**
- ✅ read() method sekarang lebih jelas
- ✅ Custom logic terisolasi di mapRow()

#### **Versi 3: Abstract Class (Final)**
```typescript
// src/CsvFileReader.ts
export abstract class CsvFileReader {
  data: MatchData[] = [];

  constructor(public filename: string) {}

  read(): void {
    const rows = fs
      .readFileSync(this.filename, { encoding: 'utf-8' })
      .split('\n')
      .map(row => row.split(','));

    this.data = rows.map(this.mapRow);  // ← Delegate ke subclass
  }

  abstract mapRow(row: string[]): MatchData;
}

// src/MatchReader.ts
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

**Kelebihan:**
- ✅ read() 100% reusable
- ✅ Bisa buat banyak subclass
- ✅ Separation of concerns perfect

### B. Perbandingan: Function Reference vs Function Call

#### **❌ SALAH: Function Call**
```typescript
.map(this.mapRow())  // Memanggil method dan passing hasilnya

// Ini sama dengan:
const result = this.mapRow();
.map(result)

// Error! map() butuh function, bukan hasil function
```

#### **✅ BENAR: Function Reference**
```typescript
.map(this.mapRow)  // Me-reference method (tanpa parentheses)

// Ini sama dengan:
.map((row) => this.mapRow(row))

// Benar! map() dapat function yang bisa dipanggil
```

### C. Perbandingan: Regular vs Abstract Class

#### **Regular Class**
```typescript
export class CsvFileReader {
  data: MatchData[] = [];

  read(): void { /* implementation */ }

  mapRow(row: string[]): MatchData { /* implementation */ }
}

// ✅ Bisa di-instantiate
const reader = new CsvFileReader('football.csv');

// ❌ Tidak reusable (logic terikat ke MatchData)
```

#### **Abstract Class**
```typescript
export abstract class CsvFileReader {
  data: MatchData[] = [];

  read(): void { /* implementation */ }

  abstract mapRow(row: string[]): MatchData;  // ← Tanpa implementation
}

// ❌ Tidak bisa di-instantiate langsung
const reader = new CsvFileReader('football.csv'); // Error!

// ✅ Harus lewat subclass
class MatchReader extends CsvFileReader {
  mapRow(row: string[]): MatchData { /* implementation */ }
}

const reader = new MatchReader('football.csv'); // Works!
```

### D. Visualisasi: Generic vs Custom Logic

```
┌─────────────────────────────────────────────────────────────────────────────┐
│      PEMISAHAN: GENERIC LOGIC vs CUSTOM LOGIC                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   GENERIC LOGIC (di CsvFileReader.read()):                                 │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                  │      │
│   │  read(): void {                                                 │      │
│   │    const rows = fs.readFileSync(this.filename)                  │      │
│   │      .split('\n')                                               │      │
│   │      .map(row => row.split(','));                               │      │
│   │                                                                  │      │
│   │    this.data = rows.map(this.mapRow);  ← Delegate ke subclass   │      │
│   │  }                                                              │      │
│   │                                                                  │      │
│   │  ✅ REUSABLE:                                                    │      │
│   │  - Baca file                                                     │      │
│   │  - Split baris & kolom                                          │      │
│   │  - Panggil conversion function                                  │      │
│   │  - Bisa dipakai untuk semua jenis CSV                           │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   CUSTOM LOGIC (di MatchReader.mapRow()):                                 │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                  │      │
│   │  mapRow(row: string[]): MatchData {                              │      │
│   │    return [                                                     │      │
│   │      dateStringToDate(row[0]),  ← Football date format           │      │
│   │      row[1], row[2],           ← Team names                     │      │
│   │      parseInt(row[3]),         ← Goals                         │      │
│   │      parseInt(row[4]),         ← Goals                         │      │
│   │      row[5] as MatchResult,    ← Football result enum           │      │
│   │      row[6]                   ← Referee                        │      │
│   │    ];                                                          │      │
│   │  }                                                              │      │
│   │                                                                  │      │
│   │  ✅ FOOTBALL-SPECIFIC:                                           │      │
│   │  - Hanya untuk football CSV                                     │      │
│   │  - Terisolasi di subclass                                      │      │
│   │  - Subclass lain bisa punya logic berbeda                       │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Common Mistakes & Best Practices

### ✅ DO: Extract Method Before Abstract Class

```typescript
// ✅ BENAR: Extract dulu, baru abstract class
.map(this.mapRow)  // Step 1: Extract

// Kemudian:
abstract mapRow(row: string[]): MatchData;  // Step 2: Make abstract
```

### ❌ DON'T: Jump Straight to Abstract Class

```typescript
// ❌ TERLALU COMPLEX: Langsung abstract class
.map((row): MatchData => {
  return [/* complex logic */];
})

abstract mapRow(row: string[]): MatchData;
// Sulit dipahami tanpa extract method dulu
```

### ✅ DO: Use Function Reference (No Parentheses)

```typescript
// ✅ BENAR: Me-reference function
.map(this.mapRow)  // Reference, tanpa ()
```

### ❌ DON'T: Call Function

```typescript
// ❌ SALAH: Memanggil function
.map(this.mapRow())  // Memanggil, ada ()
// Ini passing hasil function, bukan function itu sendiri
```

### ✅ DO: Make Base Class Abstract

```typescript
// ✅ BENAR: Abstract class untuk reusable base logic
export abstract class CsvFileReader {
  read(): void { /* generic implementation */ }
  abstract mapRow(row: string[]): MatchData;
}
```

### ❌ DON'T: Make Subclass Abstract

```typescript
// ❌ KONTRA-PRODUKTIF: Subclass abstract
export abstract class MatchReader extends CsvFileReader {
  abstract mapRow(row: string[]): MatchData;
  // Masih tidak bisa di-instantiate!
}
```

### ✅ DO: Implement Abstract Method in Subclass

```typescript
// ✅ BENAR: Subclass implement abstract method
export class MatchReader extends CsvFileReader {
  mapRow(row: string[]): MatchData {
    return [/* implementation */];
  }
}
```

### ❌ DON'T: Forget to Implement Abstract Method

```typescript
// ❌ ERROR: Tidak implement abstract method
export class MatchReader extends CsvFileReader {
  // mapRow() tidak diimplementasikan
  // Error: Class 'MatchReader' does not implement inherited abstract member 'mapRow'
}
```

---

## 6. Kesimpulan

### Apa yang Telah Kita Pelajari?

1. ✅ **Extract Method:** Memisahkan anonymous function ke method `mapRow()`
2. ✅ **Function Reference:** Menggunakan `this.mapRow` (tanpa parentheses)
3. ✅ **Abstract Class:** Membuat base class yang tidak bisa di-instantiate
4. ✅ **Inheritance:** Subclass implement abstract method untuk custom logic
5. ✅ **Reusability:** `read()` method sekarang 100% reusable

### Pola Abstract Class

**Kelebihan:**
- ✅ Clear separation: Generic logic di base, custom logic di subclass
- ✅ Reusable: Base class bisa dipakai untuk berbagai jenis CSV
- ✅ Type-safe: TypeScript ensure abstract method diimplementasikan
- ✅ Traditional OOP: Mudah dipahami developer yang familiar dengan OOP

**Kekurangan:**
- ❌ Verbose: Perlu buat subclass untuk setiap jenis CSV
- ❌ Inheritance chain: Bisa jadi kompleks jika banyak level
- ❌ Rigid: Tidak bisa mengubah logic pada runtime

### Langkah Implementasi

1. **Extract Method** (Step 1):
   ```typescript
   .map(this.mapRow)  // Reference ke method
   mapRow(row: string[]): MatchData { /* implementation */ }
   ```

2. **Make Abstract Class** (Step 2):
   ```typescript
   abstract class CsvFileReader {
     read(): void { /* generic implementation */ }
     abstract mapRow(row: string[]): MatchData;
   }
   ```

3. **Create Subclass** (Step 3):
   ```typescript
   class MatchReader extends CsvFileReader {
     mapRow(row: string[]): MatchData { /* implementation */ }
   }
   ```

### Langkah Berikutnya

**Status:** ✅ Konsep abstract class dan inheritance dipahami! Siap implementasi lengkap di video berikutnya.

### Struktur File (Rencana)

```
src/
├── CsvFileReader.ts          ← Abstract base class
├── MatchReader.ts            ← Concrete subclass (football)
├── MovieReader.ts            ← Concrete subclass (movies) - contoh
├── MatchResult.ts
├── utils.ts
├── CsvFileReader.backup.ts  ← Backup untuk pendekatan kedua
└── index.ts
```

**Pendekatan 1:** Abstract Class & Inheritance (sedang dibahas)
**Pendekatan 2:** Generic Class (akan dibahas nanti)
