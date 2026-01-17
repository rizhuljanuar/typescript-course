# Membuat HTMLReport - Output Target ke File

## 1. Inti Pembahasan (TL;DR)
Di video ini, instruktur membuat **HTMLReport class** - implementasi kedua dari `OutputTarget` interface. Berbeda dengan ConsoleReport yang hanya `console.log()`, HTMLReport membuat file HTML dengan menggunakan Node.js `fs` module. Kuncinya: **tanpa mengubah satu baris kode pun di Summary**, kita bisa mengubah output dari console ke file HTML. Ini membuktikan kekuatan **interface + composition pattern** yang dramatis.

---

## 2. Visualisasi Konsep (Output HTML)

### Perbandingan Output: Console vs HTML

```
┌─────────────────────────────────────────────────────────────────────────────┐
│              OUTPUT COMPARISON: CONSOLE VS HTML                             │
└─────────────────────────────────────────────────────────────────────────────┘

CONSOLE OUTPUT (ConsoleReport)
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  Terminal:                                                                  │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Team Man United won 18 games                                        │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  - Output muncul di terminal                                               │
│  - Sementara (tidak tersimpan)                                            │
│  - Tidak bisa di-share                                                    │
└─────────────────────────────────────────────────────────────────────────────┘

HTML OUTPUT (HTMLReport)
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  Browser:                                                                   │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │   Analysis Output                                                   │   │
│  │                                                                     │   │
│  │   Team Man United won 18 games                                      │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  - Output tersimpan di file (report.html)                                  │
│  - Permanen (bisa dibuka kembali)                                         │
│  - Bisa di-share via email/dll                                            │
│  - Bisa di-styling dengan CSS                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Struktur File HTML yang Dibuat

```html
<!-- report.html -->
<div>
  <h1>Analysis Output</h1>
  <div>Team Man United won 18 games</div>
</div>
```

### Diagram: FS Module (Write File vs Read File)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    NODE.JS FS MODULE - READ VS WRITE                       │
└─────────────────────────────────────────────────────────────────────────────┘

READ FILE (CsvFileReader / MatchReader)
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  fs.readFileSync(filename, encoding)                                       │
│  │                      │            │                                     │
│  │                      │            └─ 'utf8'                             │
│  │                      └─ 'football.csv'                                  │
│  │                                                                          │
│  └─► Return: string (isi file)                                             │
│                                                                             │
│  Flow:                                                                      │
│  Hard Drive → RAM → String Variable                                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

WRITE FILE (HTMLReport)
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  fs.writeFileSync(filename, data)                                          │
│  │                      │                                                  │
│  │                      └─ HTML string                                      │
│  │                                                                          │
│  └─► Return: void                                                          │
│                                                                             │
│  Flow:                                                                      │
│  RAM → Hard Drive (file baru dibuat/overwrite)                             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Tabel: Perbandingan ConsoleReport vs HTMLReport

| Aspek | ConsoleReport | HTMLReport |
|-------|---------------|------------|
| **Import** | `import { OutputTarget } from '../Summary'` | `import { OutputTarget } from '../Summary'` + `import * as fs from 'fs'` |
| **Constructor** | Tidak butuh argument | Tidak butuh argument (hardcoded filename) |
| **Method Print** | `console.log(report)` | `fs.writeFileSync('report.html', html)` |
| **HTML Generation** | Tidak ada | Template literal dengan backticks |
| **Output Location** | Terminal | File di hard drive |
| **Persistence** | Sementara | Permanen |
| **Complexity** | Sangat sederhana | Sedikit lebih complex (file I/O) |

---

## 3. Penjelasan Detail (Step-by-Step)

### Bagian 1: Membuat File HTMLReport.ts

Instruktur membuat file baru di folder `reportTargets/`:

```
reportTargets/
├── ConsoleReport.ts    ← Sudah ada
└── HTMLReport.ts       ← FILE BARU
```

**File Location:**
```
src/reportTargets/HTMLReport.ts
```

### Bagian 2: Import Interface dan FS Module

```typescript
// Import OutputTarget interface
import { OutputTarget } from '../Summary';

// Import Node.js FS module untuk file operations
import * as fs from 'fs';
```

#### Penjelasan Import:

**1. OutputTarget Interface:**
```typescript
import { OutputTarget } from '../Summary';
```
- Sama persis seperti ConsoleReport
- Diperlukan untuk `implements OutputTarget` (opsional)
- TypeScript akan mengecek implementasi

**2. FS Module:**
```typescript
import * as fs from 'fs';
```
- `fs` = **File System** module dari Node.js Standard Library
- Sudah pernah dipakai di `MatchReader` (untuk READ file)
- Sekarang dipakai untuk WRITE file
- `* as fs` → import semua fungsi dari module `fs`

**Kenapa `* as fs`?**
```typescript
// Import style ini memberikan namespace
import * as fs from 'fs';

// Penggunaan:
fs.readFileSync()     // Read file
fs.writeFileSync()    // Write file
fs.readFile()         // Async read
fs.writeFile()        // Async write
// ... dan banyak lagi
```

**Instruktur's Note:**
> "We use the FS module inside of our CSV file reader to read a file off our hard drive. So now we're just going to do the exact opposite. We're going to attempt to write a file."

### Bagian 3: Class Declaration dengan Implements

```typescript
export class HTMLReport implements OutputTarget {
  // ...
}
```

#### Breakdown:

**1. `export`:**
- Menjadikan class bisa di-import dari file lain

**2. `class HTMLReport`:**
- Nama class: `HTMLReport`
- Mengikuti convention: PascalCase

**3. `implements OutputTarget`:**
- OPSIONAL (instruktur mengulang ini)
- TypeScript akan mengecek apakah class benar-benar mengimplementasikan interface
- Jika method `print()` tidak ada atau salah signature → Error

**Instruktur's Reminder:**
> "Remember importing the interface and using it inside of an implements clause not required. Totally optional."

### Bagian 4: Method Print - Generate HTML Template

```typescript
print(report: string): void {
  const html = `
    <div>
      <h1>Analysis Output</h1>
      <div>${report}</div>
    </div>
  `;
}
```

#### Breakdown HTML Template:

**1. Template Literal (Backticks):**
```typescript
const html = `...`;
//            ^^^
//            Backticks, bukan single quotes!
```

**PENTING!** Instruktur menekankan ini:

**❌ SALAH - Single Quotes:**
```typescript
const html = '<div>...</div>';
//            ^                 ^
//            Syntax Error dengan multi-line!
```

**✅ BENAR - Backticks:**
```typescript
const html = `
  <div>
    <h1>Analysis Output</h1>
    <div>${report}</div>
  </div>
`;
```

**Kenapa Harus Backticks?**
- Single quotes `''` atau double quotes `""` tidak support multi-line string
- Multi-line string dengan quotes akan menyebabkan syntax error
- Backticks `` `` adalah Template Literal yang support:
  - Multi-line strings
  - String interpolation dengan `${expression}`

**2. HTML Structure:**
```html
<div>
  <h1>Analysis Output</h1>    ← Judul report
  <div>${report}</div>        ← Isi report (dynamic)
</div>
```

**Breakdown Tags:**
- `<div>` → Container utama
- `<h1>` → Heading level 1 (judul besar)
- `<div>` (nested) → Container untuk isi report
- `${report}` → String interpolation, akan diganti dengan hasil analisis

**3. String Interpolation:**
```typescript
const html = `
  <div>
    <div>${report}</div>
  </div>
`;
//         ^^^^^^^
//         Variable report akan di-inject ke sini
```

**Contoh Result:**
```typescript
// Jika report = "Team Man United won 18 games"
const html = `
  <div>
    <h1>Analysis Output</h1>
    <div>Team Man United won 18 games</div>
  </div>
`;
```

### Bagian 5: Write File dengan FS Module

```typescript
print(report: string): void {
  // Generate HTML
  const html = `
    <div>
      <h1>Analysis Output</h1>
      <div>${report}</div>
    </div>
  `;

  // Write to file
  fs.writeFileSync('report.html', html);
}
```

#### Breakdown fs.writeFileSync():

**Signature:**
```typescript
fs.writeFileSync(path: string, data: string): void
```

**Instruktur's Discovery Process:**

Instruktur tidak melihat documentation, melainkan menggunakan **Type Definitions**:

> "The first argument is going to be a path... essentially the name of the file that I want to generate. And then the second argument is something called data."

**Cara Instruktur Mencari Tahu:**
1. Hover di `writeFileSync`
2. Tooltip muncul menunjukkan signature
3. Baca parameter names dan types
4. Pahami tanpa perlu baca documentation

**Visualisasi Tooltip:**
```
fs.writeFileSync(path: string, data: string): void
                   ^^^^^^^^^^^^^  ^^^^^^^^^^^^^^
                   Parameter 1     Parameter 2
```

**Parameter 1: path (filename)**
```typescript
fs.writeFileSync('report.html', html);
//                   ^^^^^^^^^^^^^
//                   Nama file yang akan dibuat/overwrite
```

**Parameter 2: data (content)**
```typescript
fs.writeFileSync('report.html', html);
//                                  ^^^^
//                                  Isi file (HTML string)
```

#### Apa yang Terjadi Saat Write File?

```
fs.writeFileSync('report.html', html)
        ↓
Node.js File System Module
        ↓
1. Cek apakah file 'report.html' ada
   - Jika ADA: overwrite (replace isi lama)
   - Jika TIDAK ADA: buat file baru
        ↓
2. Tulis string html ke file
        ↓
3. Save ke hard drive
        ↓
4. Return void (selesai)
```

**Visualisasi Hard Drive:**
```
Project Root/
├── src/
├── football.csv
├── package.json
└── report.html          ← FILE BARU DIBUAT!
    ├── <div>
    │   <h1>Analysis Output</h1>
    │   <div>Team Man United won 18 games</div>
    └── </div>
```

### Bagian 6: Update index.ts

Instruktur mengubah satu baris saja di `index.ts`:

**Perubahan:**
```typescript
// KODE LAMA
import { ConsoleReport } from './reportTargets/ConsoleReport';
const consoleReport = new ConsoleReport();
const summary = new Summary(winsAnalyzer, consoleReport);

// KODE BARU
import { HTMLReport } from './reportTargets/HTMLReport';
const htmlReport = new HTMLReport();
const summary = new Summary(winsAnalyzer, htmlReport);
```

#### Hanya SATU Baris yang Berubah!

```typescript
const summary = new Summary(winsAnalyzer, htmlReport);
//                                              ^^^^^^^^^^^
//                                              Sebelumnya: consoleReport
```

**Instruktur's Observation:**
> "So now the instant I save this file, remember, our code is going to be reran at the terminal, and so we should see a HTML file generated inside of our root project directory."

#### Visualisasi Perubahan:

```
SEBELUM (ConsoleReport):
┌─────────────────────────────────────────────────────────────┐
│ const summary = new Summary(                                │
│   winsAnalyzer,                                             │
│   consoleReport  ← Output ke terminal                       │
│ );                                                          │
│                                                             │
│ Output: "Team Man United won 18 games" di console          │
└─────────────────────────────────────────────────────────────┘

SESUDAH (HTMLReport):
┌─────────────────────────────────────────────────────────────┐
│ const summary = new Summary(                                │
│   winsAnalyzer,                                             │
│   htmlReport  ← Output ke file HTML                         │
│ );                                                          │
│                                                             │
│ Output: File report.html dibuat dengan isi report          │
└─────────────────────────────────────────────────────────────┘

HANYA SATU INSTANCE YANG BERUBAH!
Summary class TIDAK BERUBAH SAMA SEKALI!
```

### Bagian 7: Buka File HTML di Browser

Instruktur membuka file HTML yang baru dibuat:

**macOS:**
```bash
open report.html
```

**Windows:**
- Buka File Explorer
- Cari project directory
- Double-click `report.html`

**Linux:**
```bash
xdg-open report.html
```

#### Hasil di Browser:

```
┌─────────────────────────────────────────────────────────────┐
│                    Browser Window                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Analysis Output                                           │
│                                                             │
│   Team Man United won 18 games                              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. Bedah Kode & Error

### Kode Lengkap HTMLReport.ts

```typescript
// HTMLReport.ts

// Import interface untuk type checking
import { OutputTarget } from '../Summary';

// Import FS module untuk file operations
import * as fs from 'fs';

// Implement OutputTarget interface
export class HTMLReport implements OutputTarget {
  // Method print - WAJIB ada dari interface
  print(report: string): void {
    // Generate HTML dengan template literal
    const html = `
      <div>
        <h1>Analysis Output</h1>
        <div>${report}</div>
      </div>
    `;

    // Write HTML string ke file
    fs.writeFileSync('report.html', html);
  }
}
```

### Kode Update index.ts

```typescript
// index.ts

import { MatchReader } from './MatchReader';
import { dateStringToDate } from './utils';
import { WinsAnalysis } from './analyzers/WinsAnalysis';
import { HTMLReport } from './reportTargets/HTMLReport';  // ← Import baru
import { Summary } from './Summary';

// Baca file CSV
const matchReader = MatchReader.fromCsv('football.csv');
matchReader.load();

// Buat analyzer
const winsAnalyzer = new WinsAnalysis('Man United');

// Buat HTML report (bukan console report lagi)
const htmlReport = new HTMLReport();

// Buat summary dengan composition
const summary = new Summary(winsAnalyzer, htmlReport);
//                                              ^^^^^^^^^^
//                                              Changed!

// Jalankan
summary.buildAndPrintReport(matchReader.matches);
// File report.html akan dibuat
```

### Error yang Mungkin Muncul

#### Error 1: Lupa Import FS Module
```typescript
// HTMLReport.ts
export class HTMLReport implements OutputTarget {
  print(report: string): void {
    const html = `...`;
    fs.writeFileSync('report.html', html);
    // ❌ Error: Cannot find name 'fs'
  }
}
```

**Solusi:**
```typescript
import * as fs from 'fs';
```

#### Error 2: Single Quotes untuk Multi-line String
```typescript
const html = '
  <div>
    <h1>Analysis Output</h1>
  </div>
';
// ❌ Error: SyntaxError - Unexpected token
```

**Solusi:**
```typescript
const html = `
  <div>
    <h1>Analysis Output</h1>
  </div>
`;
// ✅ Correct - gunakan backticks
```

#### Error 3: Lupa Template Interpolation
```typescript
const html = `
  <div>
    <h1>Analysis Output</h1>
    <div>report</div>
  </div>
`;
//                   ^^^^^^^
//                   String literal 'report', bukan variable!
```

**Hasil:**
```
Analysis Output
report  ← Salah! Harusnya "Team Man United won 18 games"
```

**Solusi:**
```typescript
const html = `
  <div>
    <h1>Analysis Output</h1>
    <div>${report}</div>
  </div>
`;
//          ^^^^^^^^
//          ${variable} untuk interpolation
```

#### Error 4: Salah Path saat Import
```typescript
import { HTMLReport } from './HTMLReport';
// ❌ Error: Cannot find module './HTMLReport'
```

**Solusi:**
```typescript
import { HTMLReport } from './reportTargets/HTMLReport';
// ✅ Correct - file ada di subfolder reportTargets/
```

#### Error 5: File Permission (Linux/Mac)

```typescript
fs.writeFileSync('report.html', html);
// ❌ Error: EACCES: permission denied
```

**Solusi:**
- Cek permission directory
- Pastikan user punya write permission
- Coba run dengan `sudo` (tidak disarankan) atau fix permission

### Exercise: Constructor Argument untuk Filename

**Instruktur's Challenge:**
> "It would be nice to be able to pass in the name of a file as a constructor argument, but I'll leave that as an exercise up to you."

**Solusi Exercise:**

```typescript
export class HTMLReport implements OutputTarget {
  // Tambah property untuk filename
  private filename: string;

  // Constructor dengan filename parameter
  constructor(filename: string = 'report.html') {
    // Default 'report.html' jika tidak diberikan
    this.filename = filename;
  }

  print(report: string): void {
    const html = `
      <div>
        <h1>Analysis Output</h1>
        <div>${report}</div>
      </div>
    `;

    // Gunakan this.filename
    fs.writeFileSync(this.filename, html);
  }
}

// Penggunaan:
const report1 = new HTMLReport(); // report.html
const report2 = new HTMLReport('man-united.html'); // man-united.html
const report3 = new HTMLReport('chelsea.html'); // chelsea.html
```

---

## 5. Demonstrasi Kekuatan Interface + Composition

### Apa yang Terbukti di Video Ini?

**Instruktur's Key Point:**
> "By making use of an interface and object composition, we can very dramatically change the behaviour of our application without having to make dramatic changes in the actual code."

### Visualisasi Perubahan Dramatik

```
┌─────────────────────────────────────────────────────────────────────────────┐
│           PERUBAHAN DRAMATIK DENGAN SEDIKIT KODE                            │
└─────────────────────────────────────────────────────────────────────────────┘

OUTPUT BERUBAH DARI:
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  Terminal:                                                                  │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Team Man United won 18 games                                        │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

MENJADI:
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  Browser + File HTML:                                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │   Analysis Output                                                   │   │
│  │                                                                     │   │
│  │   Team Man United won 18 games                                      │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  - File tersimpan permanen                                                │
│  - Bisa di-share                                                          │
│  - Bisa di-styling                                                        │
│  - Bisa di-email                                                          │
└─────────────────────────────────────────────────────────────────────────────┘

KODE YANG BERUBAH:
┌─────────────────────────────────────────────────────────────────────────────┐
│  HANYA 2 BARIS DI index.ts!                                                │
│                                                                             │
│  Import:                                                                    │
│  - import { ConsoleReport } from ...                                       │
│  + import { HTMLReport } from ...                                          │
│                                                                             │
│  Instance:                                                                  │
│  - const consoleReport = new ConsoleReport();                              │
│  + const htmlReport = new HTMLReport();                                    │
│                                                                             │
│  Summary class, WinsAnalysis, MatchReader - TIDAK BERUBAH!                 │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Tabel: Perbandingan Effort vs Impact

| Metric | Value |
|--------|-------|
| **Baris Kode yang Berubah** | 2 baris |
| **File yang Diubah** | 1 file (index.ts) |
| **Class yang Diubah** | 0 class |
| **Interface yang Berubah** | 0 interface |
| **Impact pada Output** | DRASTIS (console → file HTML) |
| **Fitur Baru yang Didapat** | Persistence, shareability, styling capability |

### Matrix: Kombinasi Analyzer + Reporter

Dengan arsitektur ini, kita bisa membuat kombinasi apapun:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│              COMBINATION MATRIX: ANALYZER × REPORTER                        │
└─────────────────────────────────────────────────────────────────────────────┘

                    ConsoleReport          HTMLReport
                        │                     │
         ┌──────────────┼──────────────┐     │
         │              │              │     │
         ▼              ▼              ▼     ▼
   ┌───────────┐  ┌───────────┐  ┌───────────┐
   │   Man     │  │  Chelsea  │  │ Arsenal   │
   │  United   │  │           │  │           │
   │  Wins     │  │  Wins     │  │  Wins     │
   └───────────┘  └───────────┘  └───────────┘
         │              │              │
         └──────────────┼──────────────┘
                        │
        6 Kombinasi berbeda dengan 3 analyzer + 2 reporter!

        Contoh:
        - WinsAnalysis + ConsoleReport → Console output
        - WinsAnalysis + HTMLReport → HTML file
        - AverageGoals + ConsoleReport → Console output
        - AverageGoals + HTMLReport → HTML file
        - (dan seterusnya...)
```

---

## 6. Checklist Implementasi

✅ Selesai di Video Ini:
- ✅ Membuat file `HTMLReport.ts` di folder `reportTargets/`
- ✅ Import `OutputTarget` interface dari `../Summary`
- ✅ Import `fs` module dari Node.js standard library
- ✅ Export class `HTMLReport` yang implements `OutputTarget`
- ✅ Implement method `print(report: string): void`
- ✅ Generate HTML template dengan template literal (backticks)
- ✅ Gunakan string interpolation `${report}` untuk dynamic content
- ✅ Write file HTML dengan `fs.writeFileSync('report.html', html)`
- ✅ Update `index.ts` untuk import `HTMLReport`
- ✅ Ganti `ConsoleReport` dengan `HTMLReport` di Summary
- ✅ Save file dan lihat `report.html` ter-generate di project root
- ✅ Buka file HTML di browser untuk melihat hasil
- ✅ Membuktikan kekuatan interface + composition pattern

⏳ Akan Dilakukan di Video Berikutnya:
- ⏳ Wrap up dan recap seluruh aplikasi
- ⏳ Highlight poin-poin penting dari proyek
- ⏳ Review konsep-konsep yang sudah dipelajari
- ⏳ (Course mungkin selesai atau ada bonus content)

---

## 7. Ringkasan Pola Desain

### Design Patterns yang Telah Dipelajari:

**1. Interface Segregation Principle:**
- `Analyzer` interface dengan 1 method
- `OutputTarget` interface dengan 1 method
- Kecil, focused, easy to implement

**2. Dependency Injection:**
- Summary menerima dependencies via constructor
- Memudahkan testing dan swapping implementations

**3. Composition over Inheritance:**
- Summary meng-compose Analyzer dan OutputTarget
- Bukan mewarisi dari base class

**4. Strategy Pattern:**
- Analyzer dan OutputTarget adalah strategies
- Bisa diganti-ganti saat runtime

**5. Template Method Pattern:**
- Summary mendefinisikan alur (buildAndPrintReport)
- Delegate implementation ke strategy classes

### Keuntungan Arsitektur:

1. **Open/Closed Principle:**
   - Terbuka untuk ekstensi (tambah analyzer/reporter baru)
   - Tertutup untuk modifikasi (tidak perlu ubah Summary)

2. **Single Responsibility Principle:**
   - WinsAnalysis: fokus analisis kemenangan
   - ConsoleReport: fokus output console
   - HTMLReport: fokus output HTML
   - Summary: fokus koordinasi

3. **Liskov Substitution Principle:**
   - Bisa ganti WinsAnalysis dengan analyzer lain
   - Bisa ganti ConsoleReport dengan reporter lain

4. **Dependency Inversion Principle:**
   - Summary bergantung pada interface (abstrak)
   - Bukan concrete implementation

5. **Testability:**
   - Mudah unit test masing-masing class
   - Mudah mock dependencies
