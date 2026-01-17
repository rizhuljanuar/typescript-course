# Implementasi Interfaces dan Class Summary

## 1. Inti Pembahasan (TL;DR)
Kita memulai refactor besar dengan membuat beberapa file baru. Langkah pertama adalah **memisahkan type `MatchData`** ke file terpisah agar bisa di-import di banyak tempat. Setelah itu, kita membuat file `Summary.ts` yang berisi dua interface (`Analyzer` dan `OutputTarget`) dan satu class (`Summary`) yang menggunakan composition pattern dengan dependency injection melalui constructor.

---

## 2. Visualisasi Konsep (Struktur File & Dependencies)

### Struktur File Baru
```
┌─────────────────────────────────────────────────────────────────┐
│                    STRUKTUR FILE PROJECT                        │
└─────────────────────────────────────────────────────────────────┘

src/
├── MatchData.ts          ← BARU: Type definition
│   └── export type MatchData = [...]
│
├── MatchResult.ts        ← SUDAH ADA: Enum
│   └── export enum MatchResult { ... }
│
├── MatchReader.ts        ← UPDATE: Import MatchData
│   ├── import { MatchData } from './MatchData'
│   └── export class MatchReader { ... }
│
└── Summary.ts            ← BARU: Interfaces dan Class Summary
    ├── import { MatchData } from './MatchData'
    │
    ├── export interface Analyzer {
    │     run(matches: MatchData[]): string
    │   }
    │
    ├── export interface OutputTarget {
    │     print(report: string): void
    │   }
    │
    └── export class Summary {
          constructor(
            public analyzer: Analyzer,
            public outputTarget: OutputTarget
          ) {}
        }
```

### Dependency Graph
```
                    MatchData.ts
                         │
                         │ export type MatchData
                         │
        ┌────────────────┼────────────────┐
        ▼                ▼                ▼
  MatchReader.ts    Summary.ts    (lainnya akan ditambahkan)
        │                │
        │                │
        ▼                ▼
   MatchReader     Summary
   (class)         (class)
```

---

## 3. Penjelasan Detail (Step-by-Step)

### Bagian 1: Extract MatchData ke File Terpisah

#### Masalah: MatchData Terjebak di MatchReader
**Sebelumnya:**
```typescript
// MatchReader.ts
import { MatchResult } from './MatchResult';

type MatchData = [Date, string, string, number, number, MatchResult, string];

export class MatchReader {
  matches: MatchData[] = [];
  // ...
}
```

**Masalah:**
- ❌ Type `MatchData` tidak bisa di-import di file lain
- ❌ Kita butuh `MatchData` di class Summary dan Analyzer
- ❌ Menciptakan dependency ke `MatchReader` hanya untuk type

#### Solusi: Buat File MatchData.ts
**File Baru: MatchData.ts**
```typescript
// MatchData.ts
import { MatchResult } from './MatchResult';

export type MatchData = [Date, string, string, number, number, MatchResult, string];
```

**Update MatchReader.ts:**
```typescript
// MatchReader.ts
import { dateStringToDate } from './utils';
import { MatchResult } from './MatchResult';
import { MatchData } from './MatchData'; // ← Import dari file terpisah

export class MatchReader {
  matches: MatchData[] = [];
  // ...
}
```

**Visualisasi Perubahan:**
```
SEBELUM:
MatchReader.ts
├── type MatchData = [...]  ← Tersembunyi
└── class MatchReader

MASALAH:
Analyzer.ts butuh MatchData → harus import dari MatchReader
OutputTarget.ts butuh MatchData → harus import dari MatchReader
→ Dependency yang tidak perlu!

SESUDAH:
MatchData.ts
└── export type MatchData = [...]  ← Tersedia untuk semua

MatchReader.ts
├── import { MatchData } from './MatchData'
└── class MatchReader

Summary.ts
├── import { MatchData } from './MatchData'
└── interface Analyzer, OutputTarget

→ Semua bisa import langsung dari MatchData.ts!
```

### Bagian 2: Membuat File Summary.ts

#### Struktur File Summary.ts
```typescript
// Summary.ts
import { MatchData } from './MatchData';

// Interface 1: Analyzer
export interface Analyzer {
  run(matches: MatchData[]): string;
}

// Interface 2: OutputTarget
export interface OutputTarget {
  print(report: string): void;
}

// Class: Summary
export class Summary {
  constructor(
    public analyzer: Analyzer,
    public outputTarget: OutputTarget
  ) {}
}
```

### Bagian 3: Interface Analyzer

#### Definisi Analyzer
```typescript
export interface Analyzer {
  run(matches: MatchData[]): string;
}
```

**Penjelasan:**
- **Method:** `run()` - satu-satunya method yang harus ada
- **Parameter:** `matches: MatchData[]` - array data pertandingan
- **Return:** `string` - hasil analisis dalam format string

**Contoh Implementasi (nanti):**
```typescript
class WinsAnalysis implements Analyzer {
  run(matches: MatchData[]): string {
    // Analisis kemenangan tim
    // Return string seperti "Man United won 18 games"
  }
}
```

#### Visualisasi Analyzer
```
Analyzer Interface
├── Method: run()
├── Input: MatchData[]
└── Output: string

Contoh Implementasi:
┌─────────────────────────────────┐
│      WinsAnalysis              │
├─────────────────────────────────┤
│  + run(matches): string {       │
│      // Hitung kemenangan       │
│      return "Tim X won N games" │
│    }                            │
└─────────────────────────────────┘

┌─────────────────────────────────┐
│   AverageGoalsAnalysis         │
├─────────────────────────────────┤
│  + run(matches): string {       │
│      // Hitung rata-rata goals  │
│      return "Avg: 2.5 goals"    │
│    }                            │
└─────────────────────────────────┘
```

### Bagian 4: Interface OutputTarget

#### Definisi OutputTarget
```typescript
export interface OutputTarget {
  print(report: string): void;
}
```

**Penjelasan:**
- **Method:** `print()` - satu-satunya method yang harus ada
- **Parameter:** `report: string` - laporan hasil analisis
- **Return:** `void` - tidak mengembalikan nilai (side-effect)

**Contoh Implementasi (nanti):**
```typescript
class ConsoleReport implements OutputTarget {
  print(report: string): void {
    console.log(report); // Print ke console
  }
}

class HTMLReport implements OutputTarget {
  print(report: string): void {
    // Save to HTML file
    fs.writeFileSync('report.html', report);
  }
}
```

#### Visualisasi OutputTarget
```
OutputTarget Interface
├── Method: print()
├── Input: string (report)
└── Output: void

Contoh Implementasi:
┌─────────────────────────────────┐
│      ConsoleReport              │
├─────────────────────────────────┤
│  + print(report): void {        │
│      console.log(report);       │
│    }                            │
└─────────────────────────────────┘

┌─────────────────────────────────┐
│       HTMLReport                │
├─────────────────────────────────┤
│  + print(report): void {        │
│      fs.writeFile('report.html')│
│    }                            │
└─────────────────────────────────┘
```

### Bagian 5: Class Summary dengan Composition

#### Constructor dengan Dependency Injection
```typescript
export class Summary {
  constructor(
    public analyzer: Analyzer,
    public outputTarget: OutputTarget
  ) {}
}
```

**Penjelasan Constructor:**
- Menggunakan **constructor parameter shorthand**
- `public analyzer: Analyzer` → otomatis membuat property
- `public outputTarget: OutputTarget` → otomatis membuat property

**Apa yang Terjadi:**
```typescript
// Ini ditulis:
constructor(public analyzer: Analyzer, public outputTarget: OutputTarget) {}

// TypeScript mengubahnya menjadi:
private analyzer: Analyzer;
private outputTarget: OutputTarget;

constructor(analyzer: Analyzer, outputTarget: OutputTarget) {
  this.analyzer = analyzer;
  this.outputTarget = outputTarget;
}
```

#### Visualisasi Class Summary
```
┌─────────────────────────────────────────────────────────────┐
│                      Summary                                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Properties:                                                │
│  ├── analyzer: Analyzer           ← Reference ke Analyzer   │
│  └── outputTarget: OutputTarget    ← Reference ke OutputTarget│
│                                                             │
│  Constructor:                                               │
│  └── constructor(                                           │
│        public analyzer: Analyzer,      ← Dependency Injection│
│        public outputTarget: OutputTarget                  │
│      )                                                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. Cara Menggunakan Class Summary

### Contoh Penggunaan
```typescript
// Import yang dibutuhkan
import { Summary } from './Summary';
import { WinsAnalysis } from './WinsAnalysis';  // ← Akan dibuat nanti
import { ConsoleReport } from './ConsoleReport'; // ← Akan dibuat nanti

// 1. Buat instance Analyzer
const winsAnalyzer = new WinsAnalysis('Man United');

// 2. Buat instance OutputTarget
const consoleOutput = new ConsoleReport();

// 3. Buat instance Summary dengan dependency injection
const summary = new Summary(winsAnalyzer, consoleOutput);

// 4. Gunakan summary (method buildAndPrintReport akan ditambahkan nanti)
// summary.buildAndPrintReport(matches);
```

### Visualisasi Penggunaan
```
LANGKAH 1: Buat Analyzer
┌─────────────────────────────────┐
│   new WinsAnalysis('Man United')│
└────────────┬────────────────────┘
             │
             │ Instance Analyzer
             ▼
LANGKAH 2: Buat OutputTarget
┌─────────────────────────────────┐
│   new ConsoleReport()           │
└────────────┬────────────────────┘
             │
             │ Instance OutputTarget
             ▼
LANGKAH 3: Buat Summary dengan Injection
┌─────────────────────────────────────────────────────────┐
│   new Summary(winsAnalyzer, consoleOutput)              │
│                                                          │
│   ┌─────────────────────────────────────────────────┐  │
│   │  Summary instance                               │  │
│   │  ├── analyzer → WinsAnalysis instance            │  │
│   │  └── outputTarget → ConsoleReport instance       │  │
│   └─────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

---

## 5. Penjelasan Export pada Interface

### Kenapa Harus Export Interface?

Instruktur menjelaskan bahwa secara teknis kita tidak **harus** export interface, karena TypeScript bisa secara implisit satisfy interface.

**Tanpa Export Interface:**
```typescript
// Summary.ts
interface Analyzer {
  run(matches: MatchData[]): string;
}

export class Summary {
  constructor(public analyzer: Analyzer) {}
}

// WinsAnalysis.ts
import { Summary } from './Summary';

class WinsAnalysis {
  run(matches: MatchData[]): string {
    // TypeScript akan secara implisit tahu
    // bahwa ini memenuhi interface Analyzer
  }
}
```

**Dengan Export Interface:**
```typescript
// Summary.ts
export interface Analyzer {
  run(matches: MatchData[]): string;
}

export class Summary {
  constructor(public analyzer: Analyzer) {}
}

// WinsAnalysis.ts
import { Analyzer } from './Summary';

class WinsAnalysis implements Analyzer {
  run(matches: MatchData[]): string {
    // Explicitly implements Analyzer
    // TypeScript akan check apakah benar-benar memenuhi interface
  }
}
```

**Keuntungan Export Interface:**
- ✅ Lebih explicit dan jelas
- ✅ TypeScript akan memberikan error jika interface tidak terpenuhi
- ✅ Memudahkan refactoring dan autocomplete
- ✅ Dokumentasi yang lebih baik

### Visualisasi Perbedaan
```
TANPA EXPORT:
Analyzer (internal)
└── Summary class
    └── constructor(analyzer: Analyzer)

Class lain tidak bisa:
- Import Analyzer
- Implements Analyzer secara explicit
- Mendapatkan type checking dari interface

DENGAN EXPORT:
Analyzer (exported)
├── Summary class
│   └── constructor(analyzer: Analyzer)
│
└── Class lain bisa:
    - import { Analyzer } from './Summary'
    - class WinsAnalysis implements Analyzer
    - Mendapatkan error jika method tidak sesuai
```

---

## 6. Naming: Summary vs Analysis

### Instruktur's Thought Process
Instruktur awalnya menamakan class ini `Analysis`, tapi mengubahnya menjadi `Summary` karena:

**Masalah dengan nama `Analysis`:**
```
Analysis (class)
├── analyzer: Analyzer (property)
└── method lain...

→ Membingungkan! Ada "Analysis" dan "Analyzer"
```

**Solusi dengan nama `Summary`:**
```
Summary (class)
├── analyzer: Analyzer (property)
└── buildAndPrintReport() (method)

→ Lebih jelas! Summary dan Analyzer adalah hal berbeda
```

**Instructor's Note:**
> "I really don't like that much... if you want to call this something else, absolutely feel free to do so."

---

## 7. Catatan tentang Verbose Constructor

### Masalah dengan Constructor Injection
```typescript
// Setiap kali buat instance, harus pass semua dependencies
const summary = new Summary(
  new WinsAnalysis('Man United'),
  new ConsoleReport()
);
```

**Instruktur menyebutkan:**
- Pendekatan ini bisa menjadi **verbose** jika banyak dependencies
- Ada **third-party tools** (DI containers) yang bisa membantu
- Tools tersebut "ridiculously complicated" mungkin tidak dibahas di course ini

**Contoh yang Lebih Verbose:**
```typescript
// Jika ada 5-10 dependencies
const summary = new Summary(
  new WinsAnalysis('Man United'),
  new ConsoleReport(),
  new Logger(),
  new Validator(),
  new CacheManager(),
  new ErrorHandler(),
  // ... dan seterusnya
);
```

---

## 8. Checklist Implementasi

✅ Selesai di Video Ini:
- ✅ Membuat file `MatchData.ts` dengan export type `MatchData`
- ✅ Memperbarui `MatchReader.ts` untuk import `MatchData`
- ✅ Membuat file `Summary.ts`
- ✅ Mendefinisikan interface `Analyzer` dengan method `run()`
- ✅ Mendefinisikan interface `OutputTarget` dengan method `print()`
- ✅ Mendefinisikan class `Summary` dengan constructor injection
- ✅ Memahami kenapa perlu export interface

⏳ Akan Dilakukan di Video Berikutnya:
- ⏳ Implementasi concrete classes: `WinsAnalysis`, `AverageGoalsAnalysis`
- ⏳ Implementasi concrete classes: `ConsoleReport`, `HTMLReport`
- ⏳ Menambahkan method `buildAndPrintReport()` di class `Summary`
- ⏳ Update `index.ts` untuk menggunakan arsitektur baru
- ⏳ Testing hasil refactor
