# Perancangan Arsitektur Summary dengan Object Composition

## 1. Inti Pembahasan (TL;DR)
Kita akan menyelesaikan **tiga masalah terakhir** dalam daftar isu dengan menggunakan **object composition**. Masalah-masalah tersebut adalah: (1) variabel bernama tim spesifik, (2) fixed analysis type, dan (3) tidak bisa output dalam format berbeda. Solusinya adalah membuat class `Summary` yang bertindak sebagai coordinator, memiliki referensi ke `Analyzer` dan `OutputTarget`, lalu mendelegasikan analisis dan reporting ke objek-objek tersebut.

---

## 2. Visualisasi Konsep (Arsitektur Baru)

### Struktur Composition untuk Summary

```
┌─────────────────────────────────────────────────────────────────┐
│                    ARSITEKTUR BARU                              │
│                 Object Composition Pattern                      │
└─────────────────────────────────────────────────────────────────┘

                    Interface Analyzer
              ┌───────────────────────────┐
              │  + run(matches): string    │ ← Menerima matches, mengembalikan report
              └─────────────┬─────────────┘
                            │ implements
                ┌───────────┴───────────┐
                ▼                       ▼
    ┌─────────────────────┐  ┌─────────────────────┐
    │ WinsAnalysis       │  │ AverageGoalsAnalysis │
    ├─────────────────────┤  ├─────────────────────┤
    │ + run(matches):    │  │ + run(matches):     │
    │   string           │  │   string             │
    │ (hitung total      │  │ (hitung rata-rata   │
    │  kemenangan tim)   │  │  goals per match)   │
    └─────────────────────┘  └─────────────────────┘
                │                       │
                └───────────┬───────────┘
                            │ used by
                            ▼
                    ┌───────────────┐
                    │   Summary     │ ← COORDINATOR
                    ├───────────────┤
                    │ - analyzer:   │ ← Reference ke Analyzer
                    │     Analyzer  │
                    │ - outputTarget:│ ← Reference ke OutputTarget
                    │     OutputTarget│
                    │               │
                    │ + buildAndPrintReport(): void {
                    │     const report = this.analyzer.run(matches);
                    │     this.outputTarget.print(report);
                    │   }           │
                    └───────────────┘
                            │
                            │ uses
                            ▼
                    Interface OutputTarget
              ┌───────────────────────────┐
              │  + print(report): void    │ ← Menerima report string, output ke target
              └─────────────┬─────────────┘
                            │ implements
                ┌───────────┴───────────┐
                ▼                       ▼
    ┌─────────────────────┐  ┌─────────────────────┐
    │ ConsoleReport       │  │ HTMLReport          │
    ├─────────────────────┤  ├─────────────────────┤
    │ + print(report):    │  │ + print(report):    │
    │   void              │  │   void              │
    │ (console.log report)│  │ (save to HTML file) │
    └─────────────────────┘  └─────────────────────┘
```

### Data Flow dalam Arsitektur Baru

```
┌─────────────────────────────────────────────────────────────┐
│                    DATA FLOW                                 │
└─────────────────────────────────────────────────────────────┘

MatchData[]                           Report String
┌────────────┐                      ┌────────────┐
│ Match 1    │                      │ "Man United│
│ Match 2    │                      │  won 18    │
│ Match 3    │                      │  games"    │
│ ...        │                      └────────────┘
└─────┬──────┘                         │
      │                                │
      │ 1. Analyzer.run(matches)       │
      ├───────────────────────────────>│
      │                                │
      │                                │ 2. OutputTarget.print(report)
      │                                ├──────────────┐
      │                                │              ▼
      │                                │         ┌───────────┐
      │                                │         │ Console   │
      │                                │         │ HTML File │
      │                                │         │ PDF       │
      │                                │         └───────────┘
      │                                │
      ▼                                ▼
┌─────────────────────────────────────────────────────┐
│                  Summary                             │
│  buildAndPrintReport(matches: MatchData[]): void {  │
│    const report = this.analyzer.run(matches);       │ ← Delegation ke Analyzer
│    this.outputTarget.print(report);                 │ ← Delegation ke OutputTarget
│  }                                                   │
└─────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### Bagian 1: Tiga Masalah yang Akan Diselesaikan

#### Masalah 1: Variabel Bernama Tim Spesifik
**Kode Saat Ini:**
```typescript
// index.ts
let manUnitedWins = 0;

for (const match of matchReader.matches) {
  if (match[1] === 'Man United' && match[5] === MatchResult.HomeWin) {
    manUnitedWins++;
  }
}

console.log(`Man United won ${manUnitedWins} games`);
```

**Masalah:**
- ❌ Variabel `manUnitedWins` hanya relevan untuk Man United
- ❌ Jika ingin analisis tim lain, harus ganti nama variabel
- ❌ Tidak reusable

#### Masalah 2: Fixed Analysis Type
**Kode Saat Ini:**
```typescript
// Hanya satu jenis analisis: hitung kemenangan Man United
// Tidak bisa ganti ke analisis lain tanpa delete/comment kode
```

**Masalah:**
- ❌ Hanya satu jenis analisis yang bisa dilakukan
- ❌ Tidak bisa swap antar jenis analisis
- ❌ Harus delete/comment code untuk ganti analisis

#### Masalah 3: Tidak Bisa Output dalam Format Berbeda
**Kode Saat Ini:**
```typescript
// Hanya console.log
console.log(`Man United won ${manUnitedWins} games`);
```

**Masalah:**
- ❌ Output hanya ke console
- ❌ Tidak bisa output ke HTML, PDF, dll
- ❌ Tidak flexible

### Bagian 2: Solusi dengan Object Composition

#### Class Summary sebagai Coordinator
**Peran Summary:**
- Coordinator object yang mengatur alur analisis dan reporting
- Tidak melakukan analisis atau reporting sendiri
- Mendelegasikan ke objek lain (Analyzer dan OutputTarget)

**Struktur Summary:**
```typescript
class Summary {
  constructor(
    public analyzer: Analyzer,        // ← Reference ke Analyzer
    public outputTarget: OutputTarget // ← Reference ke OutputTarget
  ) {}

  buildAndPrintReport(matches: MatchData[]): void {
    // Delegasi analisis ke Analyzer
    const report = this.analyzer.run(matches);

    // Delegasi reporting ke OutputTarget
    this.outputTarget.print(report);
  }
}
```

### Bagian 3: Interface Analyzer

#### Definisi Interface
```typescript
interface Analyzer {
  run(matches: MatchData[]): string;
}
```

**Penjelasan:**
- Menerima array `MatchData[]` sebagai input
- Melakukan analisis terhadap data
- Mengembalikan `string` yang berisi laporan hasil analisis

#### Implementasi Contoh: WinsAnalysis
```typescript
class WinsAnalysis implements Analyzer {
  constructor(public team: string) {}

  run(matches: MatchData[]): string {
    let wins = 0;

    for (const match of matches) {
      if (match[1] === this.team && match[5] === MatchResult.HomeWin) {
        wins++;
      }
      if (match[2] === this.team && match[5] === MatchResult.AwayWin) {
        wins++;
      }
    }

    return `${this.team} won ${wins} games`;
  }
}
```

#### Implementasi Contoh: AverageGoalsAnalysis
```typescript
class AverageGoalsAnalysis implements Analyzer {
  run(matches: MatchData[]): string {
    let totalGoals = 0;

    for (const match of matches) {
      totalGoals += match[3] + match[4]; // home goals + away goals
    }

    const average = totalGoals / matches.length;
    return `Average goals per match: ${average.toFixed(2)}`;
  }
}
```

### Bagian 4: Interface OutputTarget

#### Definisi Interface
```typescript
interface OutputTarget {
  print(report: string): void;
}
```

**Penjelasan:**
- Menerima `string` report dari Analyzer
- Mengirim report ke target output (console, file, dll)
- Tidak mengembalikan nilai (void)

#### Implementasi Contoh: ConsoleReport
```typescript
class ConsoleReport implements OutputTarget {
  print(report: string): void {
    console.log(report);
  }
}
```

#### Implementasi Contoh: HTMLReport
```typescript
class HTMLReport implements OutputTarget {
  print(report: string): void {
    const html = `
      <div>
        <h1>Match Analysis Report</h1>
        <p>${report}</p>
      </div>
    `;

    fs.writeFileSync('report.html', html);
  }
}
```

---

## 4. Visualisasi Perbandingan Lama vs Baru

### Pendekatan Lama (Masalah)
```
┌─────────────────────────────────────────────────────────────┐
│                  PENDAKATAN LAMA                            │
└─────────────────────────────────────────────────────────────┘

index.ts:
├── Variabel spesifik: manUnitedWins
├── Fixed analysis: hitung kemenangan
└── Fixed output: console.log

Masalah:
- Hanya untuk Man United
- Hanya satu jenis analisis
- Hanya satu jenis output
- Tidak reusable
- Tidak flexible
```

### Pendekatan Baru (Solusi)
```
┌─────────────────────────────────────────────────────────────┐
│                  PENDAKATAN BARU                            │
└─────────────────────────────────────────────────────────────┘

Summary (Coordinator)
├── Analyzer: WinsAnalysis/AverageGoalsAnalysis/...
│   └── run(matches): string
└── OutputTarget: ConsoleReport/HTMLReport/PDFReport/...
    └── print(report): void

Kelebihan:
- Bisa analisis tim mana saja (via constructor parameter)
- Bisa ganti jenis analisis (swap Analyzer)
- Bisa ganti jenis output (swap OutputTarget)
- Reusable dan flexible
```

---

## 5. Visualisasi Penggunaan

### Contoh Penggunaan 1: Wins Analysis ke Console
```typescript
// Setup
const csvReader = new CSVFileReader('football.csv');
const matchReader = new MatchReader(csvReader);
matchReader.load();

// Buat analyzer untuk tim spesifik
const winsAnalyzer = new WinsAnalysis('Man United');

// Buat output target
const consoleOutput = new ConsoleReport();

// Buat summary dengan analyzer dan output
const summary = new Summary(winsAnalyzer, consoleOutput);

// Jalankan analisis dan print
summary.buildAndPrintReport(matchReader.matches);
// Output: "Man United won 18 games"
```

### Contoh Penggunaan 2: Average Goals ke HTML
```typescript
// Setup yang sama...
const matchReader = new MatchReader(csvReader);
matchReader.load();

// Analyzer berbeda
const avgGoalsAnalyzer = new AverageGoalsAnalysis();

// Output target berbeda
const htmlOutput = new HTMLReport();

// Summary dengan konfigurasi berbeda
const summary = new Summary(avgGoalsAnalyzer, htmlOutput);

// Jalankan - SAMA SEKALI tidak ada perubahan kode Summary!
summary.buildAndPrintReport(matchReader.matches);
// Output: file report.html dibuat
```

### Contoh Penggunaan 3: Analisis Tim Lain ke Console
```typescript
// Setup yang sama...
const matchReader = new MatchReader(csvReader);
matchReader.load();

// Analyzer untuk tim berbeda
const liverpoolWins = new WinsAnalysis('Liverpool');

// Output ke console
const consoleOutput = new ConsoleReport();

const summary = new Summary(liverpoolWins, consoleOutput);

// Jalankan
summary.buildAndPrintReport(matchReader.matches);
// Output: "Liverpool won 20 games"
```

---

## 6. Visualisasi Flexibility

### Tabel Kombinasi Analyzer × OutputTarget

| Analyzer | OutputTarget | Hasil |
|----------|--------------|-------|
| `WinsAnalysis('Man United')` | `ConsoleReport` | Print kemenangan Man United ke console |
| `WinsAnalysis('Liverpool')` | `ConsoleReport` | Print kemenangan Liverpool ke console |
| `AverageGoalsAnalysis` | `ConsoleReport` | Print rata-rata goals ke console |
| `WinsAnalysis('Arsenal')` | `HTMLReport` | Simpan kemenangan Arsenal ke HTML |
| `AverageGoalsAnalysis` | `HTMLReport` | Simpan rata-rata goals ke HTML |
| `WinsAnalysis('Chelsea')` | `PDFReport` | Simpan kemenangan Chelsea ke PDF |

**Poin Penting:**
- ✅ Class `Summary` SAMA untuk semua kombinasi
- ✅ Tinggal ganti Analyzer dan/atau OutputTarget
- ✅ Tidak perlu ubah kode Summary sama sekali
- ✅ Sangat reusable dan flexible

### Visualisasi Swap Komponen

```
Awal:
Summary(WinsAnalysis('Man United'), ConsoleReport)
        ↓
Ganti Tim:
Summary(WinsAnalysis('Liverpool'), ConsoleReport)
        ↓
Ganti Analisis:
Summary(AverageGoalsAnalysis, ConsoleReport)
        ↓
Ganti Output:
Summary(AverageGoalsAnalysis, HTMLReport)

Class Summary TETAP SAMA!
Hanya parameter constructor yang berubah.
```

---

## 7. Perbandingan dengan Pendekatan Sebelumnya

### Pendekatan Inheritance (Jika Dipakai)

**Jika pakai inheritance:**
```typescript
// Harus buat class untuk setiap kombinasi
class ManUnitedWinsConsoleSummary extends Summary {
  analyze() { /* Man United wins to console */ }
}

class LiverpoolWinsConsoleSummary extends Summary {
  analyze() { /* Liverpool wins to console */ }
}

class ManUnitedWinsHTMLSummary extends Summary {
  analyze() { /* Man United wins to HTML */ }
}

class AverageGoalsConsoleSummary extends Summary {
  analyze() { /* Average goals to console */ }
}

// DAN SETERUSNYA...
// CLASS EXPLOSION!
```

**Masalah:**
- ❌ Class explosion
- ❌ Banyak duplikasi kode
- ❌ Tidak flexible

### Pendekatan Composition (Solusi)

**Dengan composition:**
```typescript
// SATU class Summary
class Summary {
  constructor(
    public analyzer: Analyzer,
    public outputTarget: OutputTarget
  ) {}

  buildAndPrintReport(matches: MatchData[]): void {
    const report = this.analyzer.run(matches);
    this.outputTarget.print(report);
  }
}

// Banyak kombinasi dengan SATU class
const summary1 = new Summary(new WinsAnalysis('Man Utd'), new ConsoleReport());
const summary2 = new Summary(new WinsAnalysis('Liverpool'), new ConsoleReport());
const summary3 = new Summary(new WinsAnalysis('Man Utd'), new HTMLReport());
const summary4 = new Summary(new AvgGoalsAnalysis(), new ConsoleReport());
// DLL...
```

**Kelebihan:**
- ✅ Hanya SATU class Summary
- ✅ Tidak ada duplikasi kode
- ✅ Sangat flexible
- ✅ Mudah menambahkan Analyzer/OutputTarget baru

---

## 8. Checklist Implementasi

✅ Perancangan Arsitektur:
- ✅ Class `Summary` sebagai coordinator
- ✅ Interface `Analyzer` dengan method `run()`
- ✅ Interface `OutputTarget` dengan method `print()`
- ✅ Implementasi `WinsAnalysis`
- ✅ Implementasi `AverageGoalsAnalysis`
- ✅ Implementasi `ConsoleReport`
- ✅ Implementasi `HTMLReport`

✅ Masalah yang Akan Diselesaikan:
- ✅ Variabel spesifik tim → Parameter di constructor Analyzer
- ✅ Fixed analysis type → Bisa swap Analyzer
- ✅ Fixed output format → Bisa swap OutputTarget

⏳ Akan Dilakukan di Video Berikutnya:
- ⏳ Implementasi interface `Analyzer`
- ⏳ Implementasi interface `OutputTarget`
- ⏳ Implementasi class `Summary`
- ⏳ Implementasi concrete classes (WinsAnalysis, ConsoleReport, dll)
- ⏳ Update `index.ts` untuk menggunakan arsitektur baru
- ⏳ Testing berbagai kombinasi Analyzer dan OutputTarget
