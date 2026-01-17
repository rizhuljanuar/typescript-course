# Static Methods - Shortcut untuk Instance Creation

## 1. Inti Pembahasan (TL;DR)
Di video ini, instruktur menambahkan **final polish** dengan memperkenalkan **static methods** untuk menyederhanakan kode di `index.ts`. Masalahnya: membuat instance Summary dengan dependency injection terlalu verbose (harus create WinsAnalysis, HTMLReport, lalu Summary). Solusinya: membuat static method `winsAnalysisWithHTMLReport()` yang mengembalikan instance Summary yang sudah pre-configured. Ini adalah **factory method pattern** yang memudahkan pembuatan objek dengan konfigurasi standar.

---

## 2. Visualisasi Konsep (Instance Methods vs Static Methods)

### Perbedaan Instance Methods vs Static Methods

```
┌─────────────────────────────────────────────────────────────────────────────┐
│         INSTANCE METHODS VS STATIC METHODS - PERBANDINGAN                   │
└─────────────────────────────────────────────────────────────────────────────┘

INSTANCE METHOD (biasa)
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  1. Harus buat instance DULU                                               │
│  2. Baru bisa memanggil method                                             │
│                                                                             │
│  const summary = new Summary(analyzer, reporter);  ← Step 1: Instance     │
│  summary.buildAndPrintReport(matches);              ← Step 2: Call method  │
│  ^^^^^^^                                                                │
│  Instance                                                                 │
│                                                                             │
│  Karakteristik:                                                             │
│  - Method milik instance objek                                             │
│  - Bisa akses properties instance (this.analyzer, this.outputTarget)       │
│  - Diakses dengan: instanceName.methodName()                               │
└─────────────────────────────────────────────────────────────────────────────┘

STATIC METHOD
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  1. TIDAK perlu buat instance                                               │
│  2. Langsung memanggil method dari class                                    │
│                                                                             │
│  Summary.winsAnalysisWithHTMLReport('Man United');  ← Langsung dari class  │
│  ^^^^^^^                                                                │
│  Class name (bukan instance!)                                              │
│                                                                             │
│  Karakteristik:                                                             │
│  - Method milik class itu sendiri                                          │
│  - TIDAK BISA akses properties instance (tidak ada 'this')                  │
│  - Diakses dengan: ClassName.methodName()                                  │
│  - Biasanya untuk utility functions atau factory methods                   │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Visualisasi Masalah dan Solusi

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     MASALAH: VERBOUS INSTANCE CREATION                      │
└─────────────────────────────────────────────────────────────────────────────┘

KODE LAMA (Verbose):
┌─────────────────────────────────────────────────────────────────────────────┐
│  // index.ts                                                                │
│                                                                             │
│  const winsAnalyzer = new WinsAnalysis('Man United');      ← Baris 1        │
│  const htmlReport = new HTMLReport();                     ← Baris 2        │
│  const summary = new Summary(winsAnalyzer, htmlReport);    ← Baris 3        │
│                                                                             │
│  summary.buildAndPrintReport(matchReader.matches);       ← Baris 4        │
│                                                                             │
│  Total: 4 baris untuk setup                                                │
└─────────────────────────────────────────────────────────────────────────────┘
                            ↓
                        SOLUSI
                            ↓
KODE BARU (Concise):
┌─────────────────────────────────────────────────────────────────────────────┐
│  // index.ts                                                                │
│                                                                             │
│  const summary = Summary.winsAnalysisWithHTMLReport('Man United');          │
│                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^                  │
│                    Static method factory                                   │
│                                                                             │
│  summary.buildAndPrintReport(matchReader.matches);                          │
│                                                                             │
│  Total: 2 baris untuk setup                                                │
└─────────────────────────────────────────────────────────────────────────────┘

Hemat 50% baris kode!
```

### Diagram: Static Method sebagai Factory

```
┌─────────────────────────────────────────────────────────────────────────────┐
│              STATIC METHOD SEBAGAI FACTORY METHOD                           │
└─────────────────────────────────────────────────────────────────────────────┘

USER CODE (index.ts)
│
└─► Panggil: Summary.winsAnalysisWithHTMLReport('Man United')
    │
    │
    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  SUMMARY CLASS (Static Method)                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  static winsAnalysisWithHTMLReport(team: string): Summary {                │
│    // 1. Buat instance WinsAnalysis                                        │
│    const analyzer = new WinsAnalysis(team);                                │
│                                                                             │
│    // 2. Buat instance HTMLReport                                         │
│    const reporter = new HTMLReport();                                      │
│                                                                             │
│    // 3. Buat instance Summary dengan dependencies                         │
│    return new Summary(analyzer, reporter);                                 │
│  }                                                                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
    │
    │ Return instance Summary yang sudah pre-configured
    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  SUMMARY INSTANCE (Result)                                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌───────────────────┐    ┌───────────────────┐                           │
│  │ analyzer          │    │ outputTarget      │                           │
│  │ (WinsAnalysis)    │    │ (HTMLReport)      │                           │
│  │                   │    │                   │                           │
│  │ team: "Man Utd"   │    │ print() {...}     │                           │
│  └───────────────────┘    └───────────────────┘                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Tabel: Perbandingan Pendekatan

| Aspek | Manual Instance Creation | Static Method Factory |
|-------|-------------------------|----------------------|
| **Jumlah Baris** | 3-4 baris setup | 1 baris setup |
| **Verbosity** | Tinggi | Rendah |
| **Explicit 'new'** | Ya (jelas) | Tidak (hidden di factory) |
| **Flexibility** | Penuh (custom config) | Terbatas (pre-configured) |
| **Readability** | Jelas apa yang terjadi | Perlu tau apa yang dilakukan method |
| **Best Use Case** | Konfigurasi custom | Konfigurasi berulang/standar |

---

## 3. Penjelasan Detail (Step-by-Step)

### Bagian 1: Masalah Verbosity di index.ts

Instruktur menyoroti masalah ini di `index.ts`:

```typescript
// KODE YANG TERLALU VERBOSE
const winsAnalyzer = new WinsAnalysis('Man United');
const htmlReport = new HTMLReport();
const summary = new Summary(winsAnalyzer, htmlReport);

summary.buildAndPrintReport(matchReader.matches);
```

#### Breakdown Masalah:

**1. Terlalu Banyak Setup Code:**
```typescript
// Baris 1: Buat analyzer
const winsAnalyzer = new WinsAnalysis('Man United');

// Baris 2: Buat reporter
const htmlReport = new HTMLReport();

// Baris 3: Buat summary dengan dependencies
const summary = new Summary(winsAnalyzer, htmlReport);

// Baris 4: Baru bisa pakai
summary.buildAndPrintReport(matchReader.matches);
```

**2. Repetitive untuk Konfigurasi yang Sama:**
```typescript
// Jika sering pakai WinsAnalysis + HTMLReport
// Harus ulang setup ini berulang kali
const summary1 = new Summary(
  new WinsAnalysis('Man United'),
  new HTMLReport()
);

const summary2 = new Summary(
  new WinsAnalysis('Chelsea'),
  new HTMLReport()
);

const summary3 = new Summary(
  new WinsAnalysis('Arsenal'),
  new HTMLReport()
);
// ... dan seterusnya
```

**Instruktur's Observation:**
> "Having to create a new instance of summary right here and then pass in new wins analysis and new HTML report... well, that's just a little bit verbose. Chances are whenever we create a summary, we might always want to have this same analysis."

### Bagian 2: Pengenalan Static Methods

Instruktur menjelaskan konsep static methods dengan contoh sederhana:

#### Contoh Static Method Dasar:

```typescript
// Summary.ts

export class Summary {
  constructor(public analyzer: Analyzer, public outputTarget: OutputTarget) {}

  buildAndPrintReport(matches: MatchData[]): void {
    // Instance method
  }

  // STATIC METHOD BARU
  static printHello(): void {
    console.log('Hi');
  }
}
```

#### Cara Memanggil:

```typescript
// index.ts

// Static method - langsung dari class TANPA instance
Summary.printHello();
// ^^^^^^^
// Class name, bukan instance!

// Instance method - harus ada instance dulu
const summary = new Summary(analyzer, reporter);
summary.buildAndPrintReport(matches);
// ^^^^^^^
// Instance
```

#### Perbedaan Kunci:

```
INSTANCE METHOD:
┌─────────────────────────────────────────────────────────────┐
│ 1. const summary = new Summary(...);  ← Buat instance      │
│ 2. summary.buildAndPrintReport();     ← Panggil method      │
│    ^^^^^^^                                                  │
│    Instance                                                  │
└─────────────────────────────────────────────────────────────┘

STATIC METHOD:
┌─────────────────────────────────────────────────────────────┐
│ Summary.printHello();  ← Langsung panggil dari class       │
│ ^^^^^^^                                                       │
│ Class (bukan instance!)                                      │
│                                                                │
│ TIDAK PERLU: const summary = new Summary(...)               │
└─────────────────────────────────────────────────────────────┘
```

#### Error Jika Salah:

```typescript
// SALAH - Instance method tidak bisa dipanggil dari class
Summary.buildAndPrintReport(matches);
// ❌ Error: Property 'buildAndPrintReport' does not exist on type 'typeof Summary'

// BENAR - Instance method dipanggil dari instance
const summary = new Summary(analyzer, reporter);
summary.buildAndPrintReport(matches);
// ✅ Correct
```

### Bagian 3: Membuat Static Factory Method

Instruktur membuat static method yang mengembalikan instance Summary yang sudah pre-configured:

#### Step 1: Import Dependencies

```typescript
// Summary.ts

// Import yang sudah ada
import { MatchData } from './MatchData';
import { Analyzer } from './Analyzer';
import { OutputTarget } from './OutputTarget';

// IMPORT BARU - untuk factory method
import { WinsAnalysis } from './analyzers/WinsAnalysis';
import { HTMLReport } from './reportTargets/HTMLReport';

export class Summary {
  // ...
}
```

#### Step 2: Define Static Method

```typescript
// Summary.ts

export class Summary {
  constructor(public analyzer: Analyzer, public outputTarget: OutputTarget) {}

  buildAndPrintReport(matches: MatchData[]): void {
    const output = this.analyzer.run(matches);
    this.outputTarget.print(output);
  }

  // STATIC FACTORY METHOD
  static winsAnalysisWithHTMLReport(team: string): Summary {
    // 1. Buat analyzer
    const analyzer = new WinsAnalysis(team);

    // 2. Buat reporter
    const reporter = new HTMLReport();

    // 3. Buat dan return instance summary
    return new Summary(analyzer, reporter);
  }
}
```

#### Breakdown Static Method:

**1. Method Signature:**
```typescript
static winsAnalysisWithHTMLReport(team: string): Summary
       ^^^^^^^^^^^^^^^^^^^^^^^^^^^    ^^^^    ^^^^^^^
       Method name                    Param   Return type
```

**2. `static` Keyword:**
- Menandakan method ini milik class, bukan instance
- Bisa dipanggil tanpa membuat instance

**3. Parameter `team: string`:**
- Menerima nama tim untuk dianalisis
- Akan diteruskan ke `WinsAnalysis` constructor

**4. Return Type `Summary`:**
- Method mengembalikan instance dari class `Summary`
- TypeScript akan mengecek ini

**5. Method Body:**
```typescript
// Step 1: Create analyzer
const analyzer = new WinsAnalysis(team);

// Step 2: Create reporter
const reporter = new HTMLReport();

// Step 3: Create summary with dependencies
return new Summary(analyzer, reporter);
```

#### Visualisasi Alur:

```
PANGGIL STATIC METHOD
│
└─► Summary.winsAnalysisWithHTMLReport('Man United')
    │
    │ team = 'Man United'
    ▼
┌─────────────────────────────────────────────────────────────┐
│  Step 1: Buat WinsAnalysis                                 │
│  const analyzer = new WinsAnalysis('Man United');          │
│                                                             │
│  ┌─────────────────────────────────┐                       │
│  │  WinsAnalysis Instance          │                       │
│  │  team: "Man United"             │                       │
│  └─────────────────────────────────┘                       │
└─────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────┐
│  Step 2: Buat HTMLReport                                   │
│  const reporter = new HTMLReport();                         │
│                                                             │
│  ┌─────────────────────────────────┐                       │
│  │  HTMLReport Instance            │                       │
│  │  print(report) {...}            │                       │
│  └─────────────────────────────────┘                       │
└─────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────┐
│  Step 3: Buat Summary dengan Dependencies                   │
│  return new Summary(analyzer, reporter);                    │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Summary Instance                                  │   │
│  │                                                     │   │
│  │  ┌───────────────────┐  ┌──────────────────────┐  │   │
│  │  │ analyzer          │  │ outputTarget         │  │   │
│  │  │ (WinsAnalysis)    │  │ (HTMLReport)         │  │   │
│  │  │ team: "Man Utd"   │  │ print() {...}        │  │   │
│  │  └───────────────────┘  └──────────────────────┘  │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
    │
    │ Return instance
    ▼
Back to caller (index.ts)
```

### Bagian 4: Menggunakan Static Method di index.ts

#### Perubahan di index.ts:

**SEBELUM (Verbose):**
```typescript
// index.ts

const winsAnalyzer = new WinsAnalysis('Man United');
const htmlReport = new HTMLReport();
const summary = new Summary(winsAnalyzer, htmlReport);

summary.buildAndPrintReport(matchReader.matches);
```

**SESUDAH (Concise):**
```typescript
// index.ts

const summary = Summary.winsAnalysisWithHTMLReport('Man United');

summary.buildAndPrintReport(matchReader.matches);
```

#### Perbedaan Kunci:

```
MANUAL CREATION:
const winsAnalyzer = new WinsAnalysis('Man United');  ← Baris terpisah
const htmlReport = new HTMLReport();                  ← Baris terpisah
const summary = new Summary(winsAnalyzer, htmlReport);← Baris terpisah
           ^^^^
           'new' keyword jelas menunjukkan pembuatan instance

STATIC FACTORY:
const summary = Summary.winsAnalysisWithHTMLReport('Man United');
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
           Tidak ada 'new' keyword!
           Tidak jelas bahwa ini mengembalikan instance baru
```

#### Instruktur's Warning:

> "So the one thing that's kind of bad about this approach is that it is not immediately evident that we were returning an instance of summary as it is when we were previously using the new keyword here."

**Trade-off:**
- ✅ **Pro:** Lebih sedikit kode (3 baris → 1 baris)
- ❌ **Kontra:** Tidak explicit bahwa instance baru dibuat
- ❌ **Kontra:** Method name yang sangat panjang

### Bagian 5: Method Naming

Instruktur menggunakan nama yang sangat panjang untuk kejelasan:

```typescript
static winsAnalysisWithHTMLReport(team: string): Summary
       ^^^^^^^^^^^^^^^^^^^^^^^^^^
       Sangat panjang, tapi sangat deskriptif!
```

#### Alternatif Naming:

**Opsi 1: Deskriptif (Instruktur's choice)**
```typescript
Summary.winsAnalysisWithHTMLReport('Man United')
```
- ✅ Sangat jelas apa yang dilakukan
- ❌ Terlalu panjang

**Opsi 2: Pendek**
```typescript
Summary.winsHTML('Man United')
```
- ✅ Pendek
- ❌ Tidak sejelas opsi 1

**Opsi 3: Medium**
```typescript
Summary.winsWithHTML('Man United')
```
- ✅ Balance antara jelas dan pendek

**Opsi 4: Generic**
```typescript
Summary.withWinsAndHTML('Man United')
```
- ✅ Mudah diingat
- ❌ Kurang spesifik

**Instruktur's Reasoning:**
> "I used a very long method name for this, but I only use the long method name just to make sure there was really clear what we were doing with this method."

---

## 4. Bedah Kode & Error

### Kode Lengkap Summary.ts (Final Version)

```typescript
// Summary.ts

import { MatchData } from './MatchData';

// Interfaces
export interface Analyzer {
  run(matches: MatchData[]): string;
}

export interface OutputTarget {
  print(report: string): void;
}

// Import concrete classes untuk factory method
import { WinsAnalysis } from './analyzers/WinsAnalysis';
import { HTMLReport } from './reportTargets/HTMLReport';

export class Summary {
  constructor(
    public analyzer: Analyzer,
    public outputTarget: OutputTarget
  ) {}

  // Instance method - butuh instance
  buildAndPrintReport(matches: MatchData[]): void {
    const output = this.analyzer.run(matches);
    this.outputTarget.print(output);
  }

  // Static factory method - tidak butuh instance
  static winsAnalysisWithHTMLReport(team: string): Summary {
    // Create analyzer
    const analyzer = new WinsAnalysis(team);

    // Create reporter
    const reporter = new HTMLReport();

    // Create and return pre-configured summary
    return new Summary(analyzer, reporter);
  }
}
```

### Kode Update index.ts (Final Version)

```typescript
// index.ts

import { MatchReader } from './MatchReader';
import { dateStringToDate } from './utils';
import { Summary } from './Summary';

// Tidak perlu import WinsAnalysis dan HTMLReport lagi!
// Sudah ditangani oleh static method

// Baca file CSV
const matchReader = MatchReader.fromCsv('football.csv');
matchReader.load();

// Buat summary dengan static factory method
const summary = Summary.winsAnalysisWithHTMLReport('Man United');

// Jalankan analisis
summary.buildAndPrintReport(matchReader.matches);
```

### Error yang Mungkin Muncul

#### Error 1: Lupa Import di Summary.ts

```typescript
// Summary.ts
export class Summary {
  static winsAnalysisWithHTMLReport(team: string): Summary {
    const analyzer = new WinsAnalysis(team);
    // ❌ Error: Cannot find name 'WinsAnalysis'
  }
}
```

**Solusi:**
```typescript
import { WinsAnalysis } from './analyzers/WinsAnalysis';
import { HTMLReport } from './reportTargets/HTMLReport';
```

#### Error 2: Salah Panggil Static Method

```typescript
// index.ts
const summary = new Summary.winsAnalysisWithHTMLReport('Man United');
//                  ^^^
// ❌ Error: Cannot use 'new' with static method
```

**Solusi:**
```typescript
const summary = Summary.winsAnalysisWithHTMLReport('Man United');
// Tanpa 'new' keyword untuk static method
```

#### Error 3: Salah Panggil Instance Method

```typescript
// index.ts
Summary.buildAndPrintReport(matchReader.matches);
// ^^^^^^^
// ❌ Error: Property 'buildAndPrintReport' does not exist on type 'typeof Summary'
```

**Solusi:**
```typescript
const summary = Summary.winsAnalysisWithHTMLReport('Man United');
summary.buildAndPrintReport(matchReader.matches);
// Panggil dari instance, bukan class
```

#### Error 4: Lupa Return Type Annotation

```typescript
static winsAnalysisWithHTMLReport(team: string) {
  // ❌ TypeScript tidak bisa infer return type dengan baik
  return new Summary(analyzer, reporter);
}
```

**Solusi (Best Practice):**
```typescript
static winsAnalysisWithHTMLReport(team: string): Summary {
  // ✅ Explicit return type
  return new Summary(analyzer, reporter);
}
```

### Video Error: Instruktur's Mistake

Di akhir video, instruktur mengalami error:

```
Instruktur: "And you know what? I think I must have missed a step in here."
Terminal: (Error muncul)
```

**Kemungkinan Penyebab:**
1. Lupa import `WinsAnalysis` atau `HTMLReport`
2. Syntax error di method definition
3. Salah nama file atau path

**Instruktur's Response:**
> "So let's take a quick pause. I'm going to hunt down that issue, and then we'll find out what is going wrong."

---

## 5. Recap: Factory Method Pattern

### Apa yang Telah Kita Pelajari?

**Static Method sebagai Factory:**
```typescript
// Factory method pattern
static winsAnalysisWithHTMLReport(team: string): Summary {
  return new Summary(
    new WinsAnalysis(team),
    new HTMLReport()
  );
}
```

### Keuntungan Factory Method:

**1. Reduced Boilerplate:**
```typescript
// Manual: 3 baris
const a = new WinsAnalysis('Man United');
const r = new HTMLReport();
const s = new Summary(a, r);

// Factory: 1 baris
const s = Summary.winsAnalysisWithHTMLReport('Man United');
```

**2. Encapsulation:**
- Logic pembuatan objek dikapsulasi di method
- User tidak perlu tau detail pembuatan

**3. Consistency:**
- Semua instance dibuat dengan cara yang sama
- Mengurangi kesalahan (missed dependencies, dll)

**4. Named Creation:**
- Method name menjelaskan apa yang dibuat
- Lebih jelas daripada `new Summary(...)` saja

### Kerugian Factory Method:

**1. Less Explicit:**
```typescript
// Manual - jelas instance baru dibuat
const summary = new Summary(...);

// Factory - tidak jelas tanpa lihat implementation
const summary = Summary.winsAnalysisWithHTMLReport(...);
```

**2. Less Flexible:**
- Hanya bisa membuat konfigurasi yang sudah didefinisikan
- Tidak bisa custom konfigurasi tanpa ubah factory method

**3. Hidden Dependencies:**
- User harus tau apa yang dilakukan factory method
- Tidak immediately evident dari kode

---

## 6. Alternatif: Banyak Factory Methods

### Multiple Factory Methods untuk Berbagai Use Cases:

```typescript
export class Summary {
  constructor(
    public analyzer: Analyzer,
    public outputTarget: OutputTarget
  ) {}

  // Factory 1: Wins analysis dengan HTML report
  static winsWithHTML(team: string): Summary {
    return new Summary(
      new WinsAnalysis(team),
      new HTMLReport()
    );
  }

  // Factory 2: Wins analysis dengan console report
  static winsWithConsole(team: string): Summary {
    return new Summary(
      new WinsAnalysis(team),
      new ConsoleReport()
    );
  }

  // Factory 3: Average goals dengan HTML report
  static averageGoalsWithHTML(): Summary {
    return new Summary(
      new AverageGoalsAnalysis(),
      new HTMLReport()
    );
  }

  // Factory 4: Console report analyzer
  static consoleAnalysis(): Summary {
    return new Summary(
      new ConsoleAnalysis(),
      new ConsoleReport()
    );
  }
}
```

### Penggunaan:

```typescript
// Pilih factory method yang sesuai kebutuhan
const summary1 = Summary.winsWithHTML('Man United');
const summary2 = Summary.winsWithConsole('Chelsea');
const summary3 = Summary.averageGoalsWithHTML();
const summary4 = Summary.consoleAnalysis();
```

---

## 7. Preview: Masalah di Video

Instruktur menemukan error di akhir video:

**Symptoms:**
- Code tidak berjalan setelah perubahan
- Error di terminal

**Kemungkinan Penyebab:**
1. Lupa import dependencies di `Summary.ts`
2. Syntax error di static method
3. Path yang salah untuk imports

**Apa yang Akan Terjadi:**
- Instruktur akan debug dan menemukan masalah
- Mungkin ada perbaikan kecil yang diperlukan
- Video selanjutnya akan menyelesaikan masalah ini

---

## 8. Checklist Implementasi

✅ Selesai di Video Ini:
- ✅ Memahami masalah verbosity di kode
- ✅ Memahami perbedaan instance methods vs static methods
- ✅ Belajar cara membuat static methods
- ✅ Membuat static factory method `winsAnalysisWithHTMLReport()`
- ✅ Import `WinsAnalysis` dan `HTMLReport` di `Summary.ts`
- ✅ Implement static method dengan parameter `team: string`
- ✅ Return instance `Summary` yang sudah pre-configured
- ✅ Update `index.ts` untuk menggunakan static method
- ✅ Mengurangi kode dari 3-4 baris menjadi 1 baris
- ✅ Memahami trade-off: less code vs less explicit
- ✅ Mengetahui best practices untuk method naming

⏳ Akan Dilakukan di Video Berikutnya:
- ⏳ Debug error yang muncul di akhir video
- ⏳ Memastikan kode berjalan dengan benar
- ⏳ Final testing dan verification
- ⏳ Wrap up dan recap seluruh course
