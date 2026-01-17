# Implementasi ConsoleReport dan buildAndPrintReport

## 1. Inti Pembahasan (TL;DR)
Di video ini, instruktur menyelesaikan arsitektur analisis dengan membuat **ConsoleReport class** (implementasi pertama dari `OutputTarget` interface) dan mengimplementasikan method **`buildAndPrintReport`** di class `Summary`. Method ini bertindak sebagai **koordinator** yang menghubungkan Analyzer dan OutputTarget menggunakan pola composition - Summary tidak melakukan kerjaan sendiri, melainkan mendelegasikan ke objek lain.

---

## 2. Visualisasi Konsep (Flow Data)

### Alur Data Lengkap (End-to-End)
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    FLOW DATA ANALISIS PERTANDINGAN                         │
└─────────────────────────────────────────────────────────────────────────────┘

INPUT DATA:
┌─────────────────────────────────────────────────────────────┐
│  MatchData[] (array of tuples)                              │
│  [                                                          │
│    [Date, "Man United", "Chelsea", 1, 0, HomeWin, "ref"],  │
│    [Date, "Arsenal", "Man United", 2, 1, AwayWin, "ref"],  │
│    ...                                                      │
│  ]                                                          │
└────────────────────┬────────────────────────────────────────┘
                     │
                     │ Dipassing ke
                     ▼
┌─────────────────────────────────────────────────────────────┐
│  Step 1: ANALYZER (WinsAnalysis)                            │
├─────────────────────────────────────────────────────────────┤
│  run(matches: MatchData[]): string                          │
│                                                             │
│  - Loop semua matches                                        │
│  - Hitung jumlah kemenangan untuk tim tertentu              │
│  - Return string: "Team Man United won 18 games"            │
└────────────────────┬────────────────────────────────────────┘
                     │
                     │ String output
                     ▼
┌─────────────────────────────────────────────────────────────┐
│  Step 2: SUMMARY (Koordinator)                              │
├─────────────────────────────────────────────────────────────┤
│  buildAndPrintReport(matches: MatchData[]): void            │
│                                                             │
│  1. this.analyzer.run(matches)  →  Dapatkan string report  │
│  2. Simpan output: "Team Man United won 18 games"          │
│  3. this.outputTarget.print(output)  →  Kirim ke output     │
└────────────────────┬────────────────────────────────────────┘
                     │
                     │ String report
                     ▼
┌─────────────────────────────────────────────────────────────┐
│  Step 3: OUTPUT TARGET (ConsoleReport)                      │
├─────────────────────────────────────────────────────────────┤
│  print(report: string): void                                │
│                                                             │
│  - Terima string report                                     │
│  - console.log(report)                                      │
│  - Tampilkan di console                                     │
└─────────────────────────────────────────────────────────────┘

OUTPUT:
"Team Man United won 18 games" ← muncul di terminal
```

### Struktur Folder Update
```
src/
├── Summary.ts              ← UPDATE: Tambah buildAndPrintReport()
├── MatchData.ts            ← Type definition
├── MatchResult.ts          ← Enum
├── MatchReader.ts          ← Generic CSV reader
│
├── reportTargets/          ← FOLDER BARU (instruktur menamainya "Report")
│   └── ConsoleReport.ts    ← Implementasi OutputTarget interface
│
└── analyzers/
    └── WinsAnalysis.ts     ← Implementasi Analyzer interface
```

### Tabel: Peran Setiap Komponen

| Komponen | Interface | Role | Tanggung Jawab |
|----------|-----------|------|----------------|
| **WinsAnalysis** | `Analyzer` | Data Analyst | Menganalisis data, return string |
| **ConsoleReport** | `OutputTarget` | Output Handler | Menampilkan report ke user |
| **Summary** | - | Coordinator/Orchestrator | Menghubungkan Analyzer + OutputTarget |

---

## 3. Penjelasan Detail (Step-by-Step)

### Bagian 1: Membuat Folder dan File ConsoleReport

#### Struktur Folder
Instruktur membuat folder baru untuk menampung semua output targets:

**Naming:**
- Instruktur membuat folder bernama `reportTargets` (atau `Report` dengan huruf besar)
- Semua class yang mengimplementasikan `OutputTarget` akan ditaruh di sini
- Contoh: `ConsoleReport.ts`, `HTMLReport.ts`, `JSONReport.ts`, dll.

**Visualisasi:**
```
reportTargets/
├── ConsoleReport.ts     ← Output ke console
├── HTMLReport.ts        ← Output ke file HTML
├── EmailReport.ts       ← Output via email (future)
└── PDFReport.ts         ← Output ke PDF (future)
```

### Bagian 2: Implementasi ConsoleReport Class

#### Kode Lengkap ConsoleReport.ts
```typescript
// Import interface yang akan diimplementasikan
import { OutputTarget } from '../Summary';

// Implement OutputTarget interface
export class ConsoleReport implements OutputTarget {
  // Method WAJIB dari interface
  print(report: string): void {
    console.log(report);
  }
}
```

#### Penjelasan Detail:

**1. Import Interface:**
```typescript
import { OutputTarget } from '../Summary';
```
- Mengambil interface `OutputTarget` dari file `Summary.ts`
- Sama seperti sebelumnya dengan `WinsAnalysis` yang meng-import `Analyzer`
- Tujuannya: TypeScript akan mengecek apakah implementasi benar

**2. Implements Keyword (Opsional):**
```typescript
export class ConsoleReport implements OutputTarget {
  //                    ^^^^^^^^^^^^
  //                    TypeScript akan cek:
  //                    - Apakah method print() ada?
  //                    - Apakah signature-nya benar?
}
```

**Instruktur's Note:**
> "Again, not required. It just makes life a little bit easier."

**3. Method Print:**
```typescript
print(report: string): void {
  console.log(report);
}
```

**Breakdown:**
- `print()` - nama method yang diminta interface
- `report: string` - parameter yang diminta interface
- `: void` - tidak return apa-apa (hanya side effect)
- `console.log(report)` - implementasi sesungguhnya

**Error jika Tanpa Implements:**
```
❌ Error (TypeScript):
Class 'ConsoleReport' incorrectly implements interface 'OutputTarget'.
  Property 'print' is missing in type 'ConsoleReport'.

✅ Solusi: Tambahkan method print(report: string): void
```

### Bagian 3: Implementasi buildAndPrintReport di Summary

#### Method buildAndPrintReport
Instruktur menambahkan method ini di class `Summary`:

```typescript
// Summary.ts
export class Summary {
  constructor(
    public analyzer: Analyzer,
    public outputTarget: OutputTarget
  ) {}

  // METHOD BARU
  buildAndPrintReport(matches: MatchData[]): void {
    // Step 1: Jalankan analyzer
    const output = this.analyzer.run(matches);

    // Step 2: Kirim output ke target
    this.outputTarget.print(output);
  }
}
```

#### Visualisasi Flow Method
```
buildAndPrintReport(matches: MatchData[])
│
├─► Step 1: ANALISIS
│   this.analyzer.run(matches)
│   │
│   └─► WinsAnalysis.run(matches)
│       │
│       ├─► Loop matches
│       ├─► Hitung wins
│       └─► Return: "Team Man United won 18 games"
│
├─► Simpan ke variable 'output'
│   const output = "Team Man United won 18 games"
│
└─► Step 2: OUTPUT
    this.outputTarget.print(output)
    │
    └─► ConsoleReport.print("Team Man United won 18 games")
        │
        └─► console.log("Team Man United won 18 games")
            │
            └─► Muncul di terminal
```

#### Breakdown Baris per Baris:

**Baris 1:**
```typescript
const output = this.analyzer.run(matches);
```

**Penjelasan:**
- `this.analyzer` - reference ke objek analyzer yang di-inject via constructor
- `.run(matches)` - memanggil method `run()` dari analyzer
- `matches` - array data pertandingan yang diterima method ini
- `const output` - menyimpan string hasil analisis

**Apa yang Sebenarnya Terjadi:**
```
this.analyzer.run(matches)
        ↓
Referensi ke WinsAnalysis instance (misalnya)
        ↓
Memanggil WinsAnalysis.run(matches)
        ↓
Method mengembalikan string: "Team Man United won 18 games"
        ↓
String disimpan di variable output
```

**Baris 2:**
```typescript
this.outputTarget.print(output);
```

**Penjelasan:**
- `this.outputTarget` - reference ke objek output target yang di-inject via constructor
- `.print(output)` - memanggil method `print()` dari output target
- `output` - string hasil analisis yang ingin ditampilkan

**Apa yang Sebenarnya Terjadi:**
```
this.outputTarget.print(output)
            ↓
Referensi ke ConsoleReport instance (misalnya)
            ↓
Memanggil ConsoleReport.print("Team Man United won 18 games")
            ↓
Method menjalankan console.log()
            ↓
String muncul di terminal
```

### Bagian 4: Composition Pattern yang Nyata

#### Apa yang Instruteur Maksud dengan "Real Composition"?

**Instruktur's Quote:**
> "Our class summary doesn't really have a lot of behavior to it... Instead, it has references to other objects. Whenever we send a command or call a method on summary, summary is not really responsible for doing anything. Instead, it is going to attempt to use these different objects that it has references to."

**Visualisasi Composition:**
```
┌─────────────────────────────────────────────────────────────────┐
│                     SUMMARY (Coordinator)                       │
│                                                                 │
│  ┌──────────────┐            ┌──────────────────┐              │
│  │   analyzer   │            │  outputTarget    │              │
│  │  (reference) │            │   (reference)    │              │
│  └──────┬───────┘            └────────┬─────────┘              │
│         │                             │                        │
│         │ Delegates to                │ Delegates to          │
│         ▼                             ▼                        │
│  ┌──────────────┐            ┌──────────────────┐              │
│  │    WinsAnalysis│           │  ConsoleReport   │              │
│  │    run()     │            │    print()       │              │
│  │   (does work)│            │   (does work)    │              │
│  └──────────────┘            └──────────────────┘              │
│                                                                 │
│  Summary TIDAK melakukan kerjaan sendiri!                       │
│  Summary HANYA mengkoordinasikan objek lain.                   │
└─────────────────────────────────────────────────────────────────┘
```

**Perbandingan: Inheritance vs Composition**

| Aspek | Inheritance (yang dihindari) | Composition (yang dipakai) |
|-------|----------------------------|---------------------------|
| **Struktur** | Class extends dari parent | Class memiliki references ke objek lain |
| **Behavior** | Mewarisi behavior dari parent | Mendelegasikan ke objek lain |
| **Flexibilitas** | Kurang fleksibel (terikat hierarchy) | Sangat fleksibel (bisa swap objek) |
| **Contoh** | `class WinsSummary extends Summary` | `new Summary(analyzer, reporter)` |
| **Summary's Role** | Base class dengan behavior | Coordinator tanpa behavior sendiri |

#### Kenapa Ini "Perfect Example of Real Composition"?

**Instruktur menjelaskan:**
> "Summary is really like a coordinator of sorts. And the great thing about this approach is that we can freely swap out the analyzer or the output target and get different outputs of information or generate different kinds of reports."

**Visualisasi Swap-ability:**
```
SCENARIO 1: Man United Wins ke Console
┌─────────────────────────────────────────────────────┐
│ new Summary(                                       │
│   new WinsAnalysis('Man United'),  ← Analyzer 1    │
│   new ConsoleReport()               ← Reporter 1    │
│ )                                                   │
│                                                     │
│ Output: "Team Man United won 18 games" di console   │
└─────────────────────────────────────────────────────┘

SCENARIO 2: Chelsea Wins ke Console
┌─────────────────────────────────────────────────────┐
│ new Summary(                                       │
│   new WinsAnalysis('Chelsea'),      ← Analyzer 2    │
│   new ConsoleReport()               ← Reporter 1    │
│ )                                                   │
│                                                     │
│ Output: "Team Chelsea won 15 games" di console      │
└─────────────────────────────────────────────────────┘

SCENARIO 3: Man United Wins ke HTML File
┌─────────────────────────────────────────────────────┐
│ new Summary(                                       │
│   new WinsAnalysis('Man United'),  ← Analyzer 1    │
│   new HTMLReport()                  ← Reporter 2    │
│ )                                                   │
│                                                     │
│ Output: "Team Man United won 18 games" di file.html │
└─────────────────────────────────────────────────────┘

SCENARIO 4: Average Goals ke Console
┌─────────────────────────────────────────────────────┐
│ new Summary(                                       │
│   new AverageGoalsAnalysis(),       ← Analyzer 3    │
│   new ConsoleReport()               ← Reporter 1    │
│ )                                                   │
│                                                     │
│ Output: "Average goals per game: 2.5" di console    │
└─────────────────────────────────────────────────────┘
```

**Keuntungan Utama:**
- ✅ Bisa ganti analyzer tanpa ubah Summary
- ✅ Bisa ganti reporter tanpa ubah Summary
- ✅ Bisa kombinasikan analyzer + reporter secara bebas
- ✅ Summary tidak peduli implementasi detail, hanya peduli interface

---

## 4. Bedah Kode & Error

### Kode Lengkap Update Summary.ts

```typescript
// Summary.ts (FINAL VERSION - setelah method ditambahkan)

import { MatchData } from './MatchData';

// Interface untuk analyzer
export interface Analyzer {
  run(matches: MatchData[]): string;
}

// Interface untuk output target
export interface OutputTarget {
  print(report: string): void;
}

// Class summary dengan composition
export class Summary {
  // Constructor dengan dependency injection
  constructor(
    public analyzer: Analyzer,
    public outputTarget: OutputTarget
  ) {}

  // METHOD BARU: Koordinator analisis dan output
  buildAndPrintReport(matches: MatchData[]): void {
    // Step 1: Jalankan analyzer untuk mendapatkan report
    const output = this.analyzer.run(matches);

    // Step 2: Kirim report ke output target
    this.outputTarget.print(output);
  }
}
```

### Kode Lengkap ConsoleReport.ts

```typescript
// ConsoleReport.ts

import { OutputTarget } from '../Summary';

export class ConsoleReport implements OutputTarget {
  print(report: string): void {
    console.log(report);
  }
}
```

### Error yang Mungkin Muncul

#### Error 1: Lupa Import Interface
```typescript
// ConsoleReport.ts
export class ConsoleReport implements OutputTarget {
  // ❌ Error: Cannot find name 'OutputTarget'
}
```

**Solusi:**
```typescript
import { OutputTarget } from '../Summary';
```

#### Error 2: Method Signature Salah
```typescript
export class ConsoleReport implements OutputTarget {
  print(report: number): void {  // ❌ Error: parameter harus string
    console.log(report);
  }
}
```

**Solusi:**
```typescript
print(report: string): void {  // ✅ Correct
  console.log(report);
}
```

#### Error 3: Lupa Implements Keyword
```typescript
export class ConsoleReport {
  // ❌ TypeScript tidak akan mengecek apakah ini benar
  print(report: string): void {
    console.log(report);
  }
}
```

**Instruktur's Note:**
> "Again, 100% optional. Totally up to you if you want to use this on your own projects."

**Dengan Implements (Type Safety):**
```typescript
export class ConsoleReport implements OutputTarget {
  // ✅ TypeScript akan mengecek dan memberi error jika salah
  print(report: string): void {
    console.log(report);
  }
}
```

#### Error 4: Property tidak ditemukan di Summary
```typescript
// Summary.ts
buildAndPrintReport(matches: MatchData[]): void {
  const output = this.analyzer.run(matches);  // ❌ Error jika analyzer tidak ada
  this.outputTarget.print(output);            // ❌ Error jika outputTarget tidak ada
}
```

**Solusi:**
Pastikan constructor mendefinisikan properties dengan `public` keyword:
```typescript
constructor(
  public analyzer: Analyzer,        // 'public' membuat property
  public outputTarget: OutputTarget // 'public' membuat property
) {}
```

### Variabel Naming yang Instruktur Pertimbangkan

**Instruktur's Thought Process:**
```typescript
// Opsi 1: 'report'
const report = this.analyzer.run(matches);
this.outputTarget.print(report);

// Opsi 2: 'output'
const output = this.analyzer.run(matches);
this.outputTarget.print(output);
```

**Instruktur's Quote:**
> "So I'm going to save that report. Or maybe I could call it report or output. I don't know either one. I'll call it output here."

**Pilihan:**
Instruktur memilih `output` untuk menghindari kebingungan dengan:
- Parameter method `print(report: string)`
- Nama method `buildAndPrintReport`

**Visualisasi:**
```
buildAndPrintReport(matches) {
  const output = this.analyzer.run(matches);
  this.outputTarget.print(output);
  //                   ^^^^^^ parameter
  //                          ^^^^^^ variable yang dipassing
}
```

---

## 5. Preview: Penggunaan di index.ts

Instruktur menyebutkan next step adalah menggunakan arsitektur ini di `index.ts`:

**Contoh yang Akan Datang:**
```typescript
// index.ts (akan di-update di video selanjutnya)

import { MatchReader } from './MatchReader';
import { Summary } from './Summary';
import { WinsAnalysis } from './analyzers/WinsAnalysis';
import { ConsoleReport } from './reportTargets/ConsoleReport';

// 1. Baca file CSV
const matchReader = MatchReader.fromCsv('football.csv');
matchReader.load();

// 2. Buat analyzer
const winsAnalysis = new WinsAnalysis('Man United');

// 3. Buat reporter
const consoleReport = new ConsoleReport();

// 4. Buat summary dengan composition
const summary = new Summary(winsAnalysis, consoleReport);

// 5. Jalankan analisis dan print
summary.buildAndPrintReport(matchReader.matches);

// Output di console:
// "Team Man United won 18 games"
```

---

## 6. Checklist Implementasi

✅ Selesai di Video Ini:
- ✅ Membuat folder `reportTargets/`
- ✅ Membuat file `ConsoleReport.ts`
- ✅ Import dan implement `OutputTarget` interface
- ✅ Implement method `print(report: string): void`
- ✅ Menggunakan `console.log()` untuk output
- ✅ Menambahkan method `buildAndPrintReport()` di `Summary` class
- ✅ Method menerima `MatchData[]` sebagai parameter
- ✅ Method memanggil `this.analyzer.run(matches)`
- ✅ Method memanggil `this.outputTarget.print(output)`
- ✅ Memahami composition pattern dan dependency injection
- ✅ Memahami peran Summary sebagai coordinator

⏳ Akan Dilakukan di Video Berikutnya:
- ⏳ Update `index.ts` untuk menggunakan arsitektur baru
- ⏳ Menghapus kode analisis lama dari `index.ts`
- ⏳ Membuat instance WinsAnalysis
- ⏳ Membuat instance ConsoleReport
- ⏳ Membuat instance Summary
- ⏳ Memanggil `buildAndPrintReport()`
- ⏳ Test dan verifikasi hasil

---

## 7. Ringkasan Pola Desain

### Design Pattern: Strategy Pattern + Dependency Injection

```
┌─────────────────────────────────────────────────────────────┐
│              STRATEGY PATTERN VISUALIZATION                 │
└─────────────────────────────────────────────────────────────┘

Context: Summary
├── Strategy 1: Analyzer (bisa diganti-ganti)
│   ├── Concrete Strategy: WinsAnalysis
│   ├── Concrete Strategy: AverageGoalsAnalysis
│   └── Concrete Strategy: (lainnya)
│
└── Strategy 2: OutputTarget (bisa diganti-ganti)
    ├── Concrete Strategy: ConsoleReport
    ├── Concrete Strategy: HTMLReport
    └── Concrete Strategy: (lainnya)

Client Code:
new Summary(AnalyzerStrategy, OutputTargetStrategy)
           ↓    ↓                    ↓
       Bisa pilih implementation mana saja
```

### Keuntungan Pola Ini:

1. **Open/Closed Principle**
   - Terbuka untuk ekstensi (tambah analyzer/reporter baru)
   - Tertutup untuk modifikasi (tidak perlu ubah Summary)

2. **Single Responsibility Principle**
   - WinsAnalysis: fokus analisis
   - ConsoleReport: fokus output
   - Summary: fokus koordinasi

3. **Dependency Inversion Principle**
   - Summary bergantung pada interface (abstraksi)
   - Bukan concrete implementation

4. **Testability**
   - Mudah mock analyzer dan reporter untuk testing
   - Bisa test Summary terpisah dari komponen lain
