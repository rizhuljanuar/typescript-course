# Update index.ts dan Testing Arsitektur Composition

## 1. Inti Pembahasan (TL;DR)
Video ini adalah **momen kebenaran** di mana instruktur menghubungkan semua komponen yang sudah dibuat dan menguji arsitektur composition yang baru. Instruktur membersihkan kode lama di `index.ts`, meng-import class baru (WinsAnalysis, ConsoleReport, Summary), membuat instance dengan dependency injection, dan menjalankan method `buildAndPrintReport`. Hasilnya berhasil: "Team Man United won 18 games" muncul di terminal, membuktikan composition pattern berjalan sempurna.

---

## 2. Visualisasi Konsep (Perjalanan Kode)

### Timeline Perubahan index.ts

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                   EVOLUSI index.ts - DARI AWAL SAMPAI AKHIR                │
└─────────────────────────────────────────────────────────────────────────────┘

PHASE 1: KODE AWAL (sebelum refactor)
┌─────────────────────────────────────────────────────────────────────────────┐
│ index.ts (OLD)                                                             │
│                                                                             │
│  1. Baca file CSV                                                          │
│  2. Parse data                                                             │
│  3. Analisis kemenangan Man United (hardcoded logic)                        │
│  4. console.log hasil                                                       │
│                                                                             │
│ MASALAH:                                                                    │
│ - Logic analisis tercampur dengan file reading                             │
│ - Tidak reusable untuk tim lain                                            │
│ - Tidak reusable untuk output lain selain console                          │
└─────────────────────────────────────────────────────────────────────────────┘
                            ↓
                         REFACTOR
                            ↓
PHASE 2: KODE BARU (setelah refactor)
┌─────────────────────────────────────────────────────────────────────────────┐
│ index.ts (NEW)                                                             │
│                                                                             │
│  1. Baca file CSV (tetap sama)                                             │
│  2. Import class baru: WinsAnalysis, ConsoleReport, Summary                │
│  3. Buat instance WinsAnalysis dengan parameter tim                        │
│  4. Buat instance ConsoleReport                                            │
│  5. Buat instance Summary dengan composition                               │
│  6. Jalankan summary.buildAndPrintReport(matches)                          │
│                                                                             │
│ KEUNTUNGAN:                                                                 │
│ - Logic analisis terpisah (WinsAnalysis)                                   │
│ - Logic output terpisah (ConsoleReport)                                    │
│ - Bisa ganti tim atau output target dengan mudah                           │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Struktur Folder Final

```
src/
├── index.ts                 ← UPDATE: Clean up, import baru, composition
├── Summary.ts               ← Coordinator interface + class
├── MatchData.ts             ← Tuple type definition
├── MatchResult.ts           ← Enum definition
├── MatchReader.ts           ← Generic CSV reader
├── utils.ts                 ← Helper functions
│
├── reportTargets/           ← Folder baru
│   └── ConsoleReport.ts     ← Output ke console
│
└── analyzers/               ← Folder baru
    └── WinsAnalysis.ts      ← Analisis kemenangan tim
```

### Diagram: Instance Creation dan Flow Data

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    LANGKAH DEMI LANGKAH DI index.ts                        │
└─────────────────────────────────────────────────────────────────────────────┘

LANGKAH 1: Import semua yang dibutuhkan
┌─────────────────────────────────────────────────────────────────────────────┐
│ import { MatchReader } from './MatchReader';                               │
│ import { WinsAnalysis } from './analyzers/WinsAnalysis';                   │
│ import { ConsoleReport } from './reportTargets/ConsoleReport';             │
│ import { Summary } from './Summary';                                       │
└─────────────────────────────────────────────────────────────────────────────┘
                            ↓
LANGKAH 2: Baca file CSV
┌─────────────────────────────────────────────────────────────────────────────┐
│ const matchReader = MatchReader.fromCsv('football.csv');                   │
│ matchReader.load();                                                        │
│ // matchReader.matches berisi array MatchData[]                            │
└─────────────────────────────────────────────────────────────────────────────┘
                            ↓
LANGKAH 3: Buat instance Analyzer
┌─────────────────────────────────────────────────────────────────────────────┐
│ const winsAnalyzer = new WinsAnalysis('Man United');                       │
│ //                         ^^^^^^^^^^^^^^                                  │
│ //                         Constructor argument: nama tim                   │
└─────────────────────────────────────────────────────────────────────────────┘
                            ↓
LANGKAH 4: Buat instance OutputTarget
┌─────────────────────────────────────────────────────────────────────────────┐
│ const consoleReport = new ConsoleReport();                                 │
│ // Tidak butuh argument (constructor kosong)                               │
└─────────────────────────────────────────────────────────────────────────────┘
                            ↓
LANGKAH 5: Buat instance Summary dengan Dependency Injection
┌─────────────────────────────────────────────────────────────────────────────┐
│ const summary = new Summary(winsAnalyzer, consoleReport);                  │
│ //                      ^^^^^^^^^^^^^  ^^^^^^^^^^^^^                       │
│ //                      analyzer        outputTarget                       │
│                                                                             │
│ // Sekarang summary punya dua references:                                  │
│ // - this.analyzer = winsAnalyzer                                          │
│ // - this.outputTarget = consoleReport                                     │
└─────────────────────────────────────────────────────────────────────────────┘
                            ↓
LANGKAH 6: Jalankan analisis dan output
┌─────────────────────────────────────────────────────────────────────────────┐
│ summary.buildAndPrintReport(matchReader.matches);                          │
│ //^^^^^^                                    ^^^^^^^^^^^^^^^^               │
│ //method koordinator                        array MatchData                 │
│                                                                             │
│ // Flow:                                                                    │
│ // 1. summary.analyzer.run(matches) → "Team Man United won 18 games"       │
│ // 2. summary.outputTarget.print(output) → console.log()                   │
└─────────────────────────────────────────────────────────────────────────────┘
                            ↓
OUTPUT di Terminal:
"Team Man United won 18 games"
```

### Tabel: Perbandingan Kode Lama vs Baru

| Aspek | Kode Lama (index.ts) | Kode Baru (index.ts) |
|-------|---------------------|----------------------|
| **Import** | `MatchResult` enum (untuk hardcoded logic) | `WinsAnalysis`, `ConsoleReport`, `Summary` |
| **Analisis Logic** | Hardcoded for loop di index.ts | Dipindah ke `WinsAnalysis` class |
| **Output Logic** | `console.log()` langsung di index.ts | Dipindah ke `ConsoleReport` class |
| **Setup** | Tidak ada setup khusus | Buat 3 instances dan compose |
| **Execution** | Loop + console.log | Panggil `buildAndPrintReport()` |
| **Reusability** | Tidak reusable | Bisa ganti tim/reporter |

---

## 3. Penjelasan Detail (Step-by-Step)

### Bagian 1: Cleanup Kode Lama

Instruktur melakukan pembersihan terlebih dahulu:

#### Kode yang Dihapus:

**1. Console.log Lama:**
```typescript
// KODE LAMA - DIHAPUS
console.log(`Man United won ${manUnitedWins} games`);
```

**Kenapa dihapus?**
- Logic analisis sekarang ada di `WinsAnalysis`
- Logic output sekarang ada di `ConsoleReport`
- Tidak perlu hardcoded console.log lagi

**2. Import MatchResult:**
```typescript
// KODE LAMA - DIHAPUS
import { MatchResult } from './MatchResult';
```

**Kenapa dihapus?**
- `MatchResult` enum digunakan di hardcoded logic
- Sekarang logic ada di `WinsAnalysis` (yang sudah import MatchResult)
- `index.ts` tidak perlu lagi enum ini

#### Kode yang Tetap:

**Yang TIDAK dihapus:**
```typescript
// KODE INI TETAP ADA
import { MatchReader } from './MatchReader';
import { dateStringToDate } from './utils';

const matchReader = MatchReader.fromCsv('football.csv');
matchReader.load();
```

**Kenapa tetap?**
- Ini adalah kode untuk **membaca file CSV**
- Ini adalah kode untuk **parsing data**
- Ini adalah kode yang menghasilkan `matchReader.matches` (array MatchData)
- Ini adalah **input** ke arsitektur composition yang baru

### Bagian 2: Import Class Baru

Instruktur menambahkan tiga import baru:

```typescript
// Import baru
import { WinsAnalysis } from './analyzers/WinsAnalysis';
import { ConsoleReport } from './reportTargets/ConsoleReport';
import { Summary } from './Summary';
```

#### Breakdown Import:

**1. Import WinsAnalysis:**
```typescript
import { WinsAnalysis } from './analyzers/WinsAnalysis';
//                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
//                      Path ke file WinsAnalysis.ts
```

**2. Import ConsoleReport:**
```typescript
import { ConsoleReport } from './reportTargets/ConsoleReport';
//                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
//                        Path ke file ConsoleReport.ts
```

**3. Import Summary:**
```typescript
import { Summary } from './Summary';
//                  ^^^^^^^^^^^^^
//                  Path ke file Summary.ts (sama directory)
```

#### Visualisasi Import Dependencies:
```
index.ts
├── import { MatchReader } from './MatchReader'
├── import { WinsAnalysis } from './analyzers/WinsAnalysis'
│   └── WinsAnalysis.ts
│       └── import { MatchData } from '../MatchData'
│       └── import { MatchResult } from '../MatchResult'
│
├── import { ConsoleReport } from './reportTargets/ConsoleReport'
│   └── ConsoleReport.ts
│       └── import { OutputTarget } from '../Summary'
│
└── import { Summary } from './Summary'
    └── Summary.ts
        └── import { MatchData } from './MatchData'
        └── export interface Analyzer
        └── export interface OutputTarget
```

### Bagian 3: Membuat Instance WinsAnalysis

Instruktur membuat instance analyzer:

```typescript
const winsAnalyzer = new WinsAnalysis('Man United');
//                         ^^^^^^^^^^^^^
//                         Constructor argument
```

#### Apa yang Terjadi di Constructor?

**Constructor WinsAnalysis:**
```typescript
// WinsAnalysis.ts
export class WinsAnalysis implements Analyzer {
  constructor(public team: string) {}
  //                    ^^^^
  //                    Parameter name
  //                    'public' keyword membuat property otomatis
  // ...
}
```

**Saat `new WinsAnalysis('Man United')` dieksekusi:**
1. TypeScript membuat instance baru dari `WinsAnalysis`
2. String `'Man United'` dipassing ke constructor
3. `public team: string` membuat property bernama `team`
4. Value `'Man United'` disimpan di `this.team`

**Visualisasi:**
```
new WinsAnalysis('Man United')
        ↓
┌─────────────────────────────────┐
│   WinsAnalysis Instance         │
├─────────────────────────────────┤
│  team: "Man United"             │  ← Property yang dibuat
├─────────────────────────────────┤
│  run(matches: MatchData[]): string {
│    // Logic akan menggunakan this.team
│  }                               │
└─────────────────────────────────┘
```

#### Instruktur's Self-Correction:

Instruktur awalnya lupa passing argument:

```typescript
// KODE SALAH (instruktur sementara lupa)
const winsAnalyzer = new WinsAnalysis();  // ❌ Error!

// KODE BENAR (instruktur memperbaiki)
const winsAnalyzer = new WinsAnalysis('Man United');  // ✅ Correct
```

**Error yang Muncul:**
```
❌ Error: Expected 1 arguments, but got 0.
```

**Kenapa wajib ada argument?**
- Constructor `WinsAnalysis` butuh 1 parameter: `team: string`
- Parameter ini **required** (tidak optional)
- Tanpa ini, analyzer tidak tahu tim mana yang mau dianalisis

### Bagian 4: Membuat Instance ConsoleReport

Instruktur membuat instance output target:

```typescript
const consoleReport = new ConsoleReport();
//                         ^^^^^^^^^^^^^^
//                         Constructor kosong
```

#### Apa yang Terjadi di Constructor?

**Constructor ConsoleReport:**
```typescript
// ConsoleReport.ts
export class ConsoleReport implements OutputTarget {
  // Tidak ada constructor yang didefinisikan
  // TypeScript otomatis membuat default constructor

  print(report: string): void {
    console.log(report);
  }
}
```

**Saat `new ConsoleReport()` dieksekusi:**
1. TypeScript membuat instance baru dari `ConsoleReport`
2. Tidak ada parameter yang diperlukan
3. Tidak ada property yang perlu di-initialize

**Visualisasi:**
```
new ConsoleReport()
        ↓
┌─────────────────────────────────┐
│   ConsoleReport Instance        │
├─────────────────────────────────┤
│  print(report: string): void {  │
│    console.log(report);         │
│  }                               │
└─────────────────────────────────┘
```

### Bagian 5: Membuat Instance Summary dengan Composition

Instruktur membuat instance summary dan meng-inject dependencies:

```typescript
const summary = new Summary(winsAnalyzer, consoleReport);
//                   ^^^^^^^^^^^^^  ^^^^^^^^^^^^^
//                   Analyzer        OutputTarget
```

#### Apa yang Terjadi di Constructor?

**Constructor Summary:**
```typescript
// Summary.ts
export class Summary {
  constructor(
    public analyzer: Analyzer,
    public outputTarget: OutputTarget
  ) {}
}
```

**Saat `new Summary(winsAnalyzer, consoleReport)` dieksekusi:**
1. TypeScript membuat instance baru dari `Summary`
2. Instance `winsAnalyzer` dipassing ke parameter pertama
3. Instance `consoleReport` dipassing ke parameter kedua
4. `public analyzer: Analyzer` membuat property `analyzer`
5. `public outputTarget: OutputTarget` membuat property `outputTarget`
6. References disimpan di instance

**Visualisasi:**
```
new Summary(winsAnalyzer, consoleReport)
        ↓
┌─────────────────────────────────────────────────────────────────┐
│                      Summary Instance                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────┐    ┌─────────────────────────────┐    │
│  │ analyzer            │    │ outputTarget                │    │
│  │ (WinsAnalysis inst.) │    │ (ConsoleReport inst.)        │    │
│  │                     │    │                             │    │
│  │ team: "Man United"  │    │ print(report) {...}        │    │
│  └─────────────────────┘    └─────────────────────────────┘    │
│          │                              │                        │
│          │                              │                        │
│          │ this.analyzer                │ this.outputTarget      │
│          │                              │                        │
│          ▼                              ▼                        │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  buildAndPrintReport(matches: MatchData[]): void {     │    │
│  │    const output = this.analyzer.run(matches);          │    │
│  │    this.outputTarget.print(output);                    │    │
│  │  }                                                     │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**Ini adalah Composition yang Sesungguhnya:**
- Summary **memiliki** analyzer
- Summary **memiliki** outputTarget
- Summary **menggunakan** mereka untuk melakukan pekerjaan
- Summary sendiri **tidak melakukan** analisis atau output

### Bagian 6: Memanggil buildAndPrintReport

Instruktur menjalankan method koordinator:

```typescript
summary.buildAndPrintReport(matchReader.matches);
//^^^^^^                     ^^^^^^^^^^^^^^^^
//instance Summary           array MatchData[]
```

#### Step-by-Step Eksekusi:

**Step 1: Method Dipanggil**
```typescript
summary.buildAndPrintReport(matchReader.matches);
```
- `matchReader.matches` adalah array `MatchData[]`
- Array ini berisi semua pertandingan dari file CSV
- Array dipassing sebagai parameter ke method

**Step 2: Di Dalam buildAndPrintReport**
```typescript
buildAndPrintReport(matches: MatchData[]): void {
  const output = this.analyzer.run(matches);
  this.outputTarget.print(output);
}
```

**Breakdown:**

**Line 1:**
```typescript
const output = this.analyzer.run(matches);
```
- `this.analyzer` → reference ke `winsAnalyzer` instance
- `.run(matches)` → memanggil method `run()` dari WinsAnalysis
- `matches` → array MatchData[] yang diterima dari parameter
- Hasil return disimpan di variable `output`

**Apa yang Terjadi di WinsAnalysis.run():**
```typescript
// WinsAnalysis.ts
run(matches: MatchData[]): string {
  let wins = 0;

  for (let match of matches) {
    const [homeTeam, awayTeam, result] = match;

    if (
      (homeTeam === 'Man United' && result === MatchResult.HomeWin) ||
      (awayTeam === 'Man United' && result === MatchResult.AwayWin)
    ) {
      wins++;
    }
  }

  return `Team ${this.team} won ${wins} games`;
  //                ^^^^^^^^^^
  //                "Man United"
}
```

**Return value:**
```
"Team Man United won 18 games"
```

**Line 2:**
```typescript
this.outputTarget.print(output);
```
- `this.outputTarget` → reference ke `consoleReport` instance
- `.print(output)` → memanggil method `print()` dari ConsoleReport
- `output` → string "Team Man United won 18 games"

**Apa yang Terjadi di ConsoleReport.print():**
```typescript
// ConsoleReport.ts
print(report: string): void {
  console.log(report);
  //           ^^^^^^
  //           "Team Man United won 18 games"
}
```

**Hasil Akhir:**
```
Terminal Output:
Team Man United won 18 games
```

---

## 4. Bedah Kode & Error

### Kode Lengkap index.ts (Final Version)

```typescript
// index.ts

// Import untuk membaca file CSV
import { MatchReader } from './MatchReader';
import { dateStringToDate } from './utils';

// Import class baru untuk composition
import { WinsAnalysis } from './analyzers/WinsAnalysis';
import { ConsoleReport } from './reportTargets/ConsoleReport';
import { Summary } from './Summary';

// 1. Baca file CSV
const matchReader = MatchReader.fromCsv('football.csv');
matchReader.load();

// 2. Buat instance analyzer
const winsAnalyzer = new WinsAnalysis('Man United');

// 3. Buat instance output target
const consoleReport = new ConsoleReport();

// 4. Buat instance summary dengan composition
const summary = new Summary(winsAnalyzer, consoleReport);

// 5. Jalankan analisis dan print
summary.buildAndPrintReport(matchReader.matches);
```

### Error yang Mungkin Muncul

#### Error 1: Lupa Constructor Argument
```typescript
const winsAnalyzer = new WinsAnalysis();
// ❌ Error: Expected 1 arguments, but got 0.
```

**Solusi:**
```typescript
const winsAnalyzer = new WinsAnalysis('Man United');
// ✅ Correct - passing team name
```

#### Error 2: Salah Import Path
```typescript
import { WinsAnalysis } from './WinsAnalysis';
// ❌ Error: Cannot find module './WinsAnalysis'
```

**Solusi:**
```typescript
import { WinsAnalysis } from './analyzers/WinsAnalysis';
// ✅ Correct - file ada di subfolder analyzers/
```

#### Error 3: Lupa Load MatchReader
```typescript
const matchReader = MatchReader.fromCsv('football.csv');
// Lupa: matchReader.load();

summary.buildAndPrintReport(matchReader.matches);
// ❌ matchReader.matches kosong!
```

**Solusi:**
```typescript
const matchReader = MatchReader.fromCsv('football.csv');
matchReader.load(); // ← WAJIB dipanggil dulu

summary.buildAndPrintReport(matchReader.matches);
// ✅ matchReader.matches berisi data
```

#### Error 4: Salah Property Name
```typescript
summary.buildAndPrintReport(matchReader.data);
// ❌ Error: Property 'data' does not exist on type 'MatchReader'
```

**Solusi:**
```typescript
summary.buildAndPrintReport(matchReader.matches);
// ✅ Correct - nama property-nya 'matches', bukan 'data'
```

### Instruktur's Slips of the Tongue

Instruktur membuat beberapa kesalahan kecil saat menjelaskan:

**1. "match reader.data" vs "match reader.matches"**
```
Instruktur: "match reader data"
Correction: "match reader matches" (koreksi langsung)
```

**2. Lupa new keyword**
```
Instruktur sementara: "const summary = Summary(...)"  // ❌ Lupa 'new'
Correction: "const summary = new Summary(...)"       // ✅
```

**Ini hal yang wajar!** Menunjukkan bahkan expert juga bisa melakukan small mistakes.

---

## 5. Testing dan Verifikasi

### Expected Output
```
Terminal:
$ npm start

Team Man United won 18 games
```

### Verifikasi Flow

**Checklist:**
- ✅ File CSV berhasil dibaca
- ✅ Data berhasil di-parsing menjadi `MatchData[]`
- ✅ `WinsAnalysis` berhasil dibuat dengan team "Man United"
- ✅ `ConsoleReport` berhasil dibuat
- ✅ `Summary` berhasil dibuat dengan composition
- ✅ Method `buildAndPrintReport` berhasil dipanggil
- ✅ Analyzer berhasil menghitung kemenangan (18 games)
- ✅ Output berhasil ditampilkan di console

### Jika Output Berbeda

**Jika angka berbeda (misal 20 atau 15):**
- Cek apakah file `football.csv` sama
- Cek apakah ada data yang duplikat
- Cek apakah logic filtering benar

**Jika error muncul:**
- Cek import path
- Cek constructor arguments
- Cek property names (`matches` bukan `data`)

---

## 6. Recap: Arsitektur Composition

### Apa yang Telah Kita Bangun?

**Instruktur's Quote:**
> "So this is an example of composition brought all the way through."

**Visualisasi Akhir:**
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    COMPOSITION PATTERN - COMPLETE                           │
└─────────────────────────────────────────────────────────────────────────────┘

Client Code (index.ts)
│
├─► Create: WinsAnalysis('Man United')
│   └─► Analisis kemenangan tim
│
├─► Create: ConsoleReport()
│   └─► Output ke console
│
├─► Create: Summary(analyzer, reporter)
│   └─► Compose kedua component
│
└─► Call: summary.buildAndPrintReport(matches)
    │
    ├─► Step 1: this.analyzer.run(matches)
    │   └─► "Team Man United won 18 games"
    │
    └─► Step 2: this.outputTarget.print(output)
        └─► console.log("Team Man United won 18 games")

RESULT: Reusable, Flexible, Testable architecture!
```

### Keuntungan yang Telah Dicapai:

**1. Reusability:**
```typescript
// Analisis tim berbeda
const chelseaAnalyzer = new WinsAnalysis('Chelsea');
const chelseaSummary = new Summary(chelseaAnalyzer, consoleReport);
chelseaSummary.buildAndPrintReport(matches);
// Output: "Team Chelsea won 15 games"
```

**2. Flexibility:**
```typescript
// Analisis berbeda, output sama
const goalsAnalyzer = new AverageGoalsAnalysis(); // (hypothetical)
const goalsSummary = new Summary(goalsAnalyzer, consoleReport);
goalsSummary.buildAndPrintReport(matches);
// Output: "Average goals per game: 2.5"
```

**3. Swap-ability:**
```typescript
// Analisis sama, output berbeda
const htmlReport = new HTMLReport(); // (will be created next)
const htmlSummary = new Summary(winsAnalyzer, htmlReport);
htmlSummary.buildAndPrintReport(matches);
// Output: File report.html dibuat
```

---

## 7. Preview: HTML Report

Instruktur menyebutkan next step adalah membuat `HTMLReport` class:

**Instruktur's Quote:**
> "I think that you can agree with me that it would be kind of nice to see maybe something just slightly more complex than our console report. So let's take a quick pause right here. When we come back in the next video, we're going to try putting together a different type of reporting target. We're going to try to create just a very, very simple HTML file that's going to take in some result of an analysis and then print it out inside that HTML file."

**Apa yang Akan Datang:**
- Membuat file `HTMLReport.ts` di folder `reportTargets/`
- Implement `OutputTarget` interface
- Method `print(report: string): void` akan membuat file HTML
- Menggunakan Node.js `fs` module untuk write file
- Report akan muncul di file HTML, bukan console

---

## 8. Checklist Implementasi

✅ Selesai di Video Ini:
- ✅ Cleanup kode lama di `index.ts`
- ✅ Menghapus import `MatchResult` yang tidak perlu
- ✅ Menghapus hardcoded console.log
- ✅ Import `WinsAnalysis` dari `./analyzers/WinsAnalysis`
- ✅ Import `ConsoleReport` dari `./reportTargets/ConsoleReport`
- ✅ Import `Summary` dari `./Summary`
- ✅ Membuat instance `WinsAnalysis` dengan argument "Man United"
- ✅ Membuat instance `ConsoleReport`
- ✅ Membuat instance `Summary` dengan dependency injection
- ✅ Memanggil `buildAndPrintReport(matchReader.matches)`
- ✅ Output berhasil muncul di terminal: "Team Man United won 18 games"
- ✅ Membuktikan composition pattern berfungsi dengan sempurna

⏳ Akan Dilakukan di Video Berikutnya:
- ⏳ Membuat file `HTMLReport.ts`
- ⏳ Implement `OutputTarget` interface untuk HTML
- ⏳ Menggunakan `fs` module untuk write file
- ⏳ Test HTML report dengan Summary
- ⏳ Membuka file HTML di browser untuk melihat hasil
