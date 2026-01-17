# Membuat Wins Analysis - Implementasi Analyzer Interface

## 1. Inti Pembahasan (TL;DR)
Di video ini, instruktur mulai membangun **analyzer pertama** untuk proyek analisis data pertandingan. Tujuannya adalah mengambil kode analisis yang ada (menghitung jumlah kemenangan Man United) dan membungkusnya ke dalam **class terpisah** yang mengimplementasikan `Analyzer` interface. Class ini akan menerima nama tim sebagai argument dan mengembalikan jumlah kemenangan tim tersebut dalam bentuk string.

---

## 2. Visualisasi Konsep (Arsitektur Analyzer)

### Struktur Folder Proyek
```
src/
├── Summary.ts           (Output Target interface + Analyzer interface)
├── MatchReader.ts       (Generic CSV reader)
├── analyzers/           (FOLDER BARU - semua analyzer disini)
│   ├── WinsAnalysis.ts  (Analyzer pertama - hitung kemenangan tim)
│   ├── (future analyzers akan ditambahkan di sini)
├── enums/
│   ├── MatchResult.ts   (Enum: HomeWin, AwayWin, Draw)
├── types/
│   └── MatchData.ts     (Tuple type: [Date, string, string, number, number, MatchResult, string])
```

### Tabel: Perbandingan Kode Lama vs Baru

| Aspek | Kode Lama (di index.ts) | Kode Baru (WinsAnalysis class) |
|-------|------------------------|--------------------------------|
| **Lokasi** | Langsung di index.ts | Class terpisah di folder analyzers/ |
| **Reusability** | Tidak reusable (hardcoded Man United) | Reusable (bisa analisis tim apa saja) |
| **Struktur** | Fungsi biasa | Class dengan constructor + run method |
| **Interface** | Tidak ada | Mengimplementasikan Analyzer interface |
| **Input** | Hardcoded "Man United" | Team name via constructor argument |
| **Output** | Console.log | Return string (sesuai interface) |

### Diagram: Implementasi Analyzer Interface

```
┌─────────────────────────────────────────────────────────────┐
│              Analyzer Interface (Requirement)               │
├─────────────────────────────────────────────────────────────┤
│  run(matches: MatchData[]): string                          │
│  - Method ini WAJIB ada                                     │
│  - Menerima array MatchData                                 │
│  - Mengembalikan string hasil analisis                      │
└─────────────────────────────────────────────────────────────┘
                            ▲
                            │ implements
                            │
┌─────────────────────────────────────────────────────────────┐
│              WinsAnalysis Class (Implementation)            │
├─────────────────────────────────────────────────────────────┤
│  Properties:                                                │
│  - team: string (nama tim yang dianalisis)                  │
│                                                             │
│  Constructor:                                               │
│  - constructor(public team: string)                         │
│                                                             │
│  Methods:                                                   │
│  - run(matches: MatchData[]): string  ← WAJIB (dari interface)│
│  - (helper methods lain boleh ditambahkan jika perlu)       │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Apa itu Analyzer?
**Analyzer** adalah class yang menjalankan analisis data yang nyata. Instruktur menjelaskan:
- Analyzer akan mencari "jumlah rata-rata gol per pertandingan"
- Atau "jumlah kemenangan per tim"
- Setiap analyzer adalah class terpisah dengan fokus analisis spesifik

**Konsep Penting:** Saat ini kode analisis ada di `index.ts` dan hanya untuk Man United. Kita akan membuatnya reusable untuk tim mana saja.

### Konsep B: Membuat Folder dan File Baru
Instruktur membuat struktur:
1. Folder baru: `analyzers/` (semua analyzer akan ditaruh di sini)
2. File pertama: `WinsAnalysis.ts`

### Konsep C: Implements Keyword (Opsional tapi Berguna)
Instruktur menggunakan **`implements`** keyword saat mendefinisikan class:

```typescript
import { Analyzer } from '../Summary';

export class WinsAnalysis implements Analyzer {
  // ...
}
```

**Apa fungsinya?**
- TypeScript akan ** Mengecek** apakah class benar-benar mengimplementasikan interface dengan benar
- Jika ada method yang kurang, TypeScript akan memberikan error
- **100% OPSIONAL** - tidak wajib, tapi sangat membantu untuk catching bugs

**Catatan Instruktur:** Ini sebabnya `Analyzer` interface di-export dari `Summary.ts` - agar bisa di-import dan digunakan untuk validasi implementation.

### Konsep D: Constructor untuk Team Name
Class ini perlu tahu tim mana yang ingin dianalisis. Instruktur menggunakan **parameter properties shorthand**:

```typescript
constructor(public team: string) {}
```

**Apa yang terjadi?**
- TypeScript otomatis membuat property `team` di class
- TypeScript otomatis assign value dari constructor ke property itu
- Lebih singkat daripada:
  ```typescript
  private team: string;
  constructor(team: string) {
    this.team = team;
  }
  ```

### Konsep E: Implementasi Run Method
Instruktur menyalin kode analisis yang sudah ada dari `index.ts` dan memodifikasinya:

**Perubahan yang dilakukan:**
1. **Rename variable:** `manUnitedWins` → `wins` (lebih generic)
2. **Update loop:** Iterate over `matches` argument, bukan `matchReader.matches`
3. **Import types:** Import `MatchData` tuple dan `MatchResult` enum
4. **Return statement:** Mengembalikan string hasil analisis

### Konsep F: Interface Tidak Membatasi Method Tambahan
Instruktur menekankan: Interface **hanya menentukan minimum requirement**. Class boleh memiliki:
- Helper methods tambahan
- Properties tambahan
- Method private untuk internal logic

Interface hanya memastikan: "Method run dengan signature yang benar HARUS ada".

---

## 4. Bedah Kode & Error

### Kode Lengkap WinsAnalysis.ts

```typescript
// IMPORT: Interface yang harus diimplementasikan
import { Analyzer } from '../Summary';

// IMPORT: Type untuk data pertandingan (tuple)
import { MatchData } from '../MatchData';

// IMPORT: Enum untuk hasil pertandingan
import { MatchResult } from '../MatchResult';

// IMPLEMENTS: TypeScript akan mengecek apakah class ini benar-benar
// mengimplementasikan interface Analyzer dengan benar
export class WinsAnalysis implements Analyzer {
  // CONSTRUCTOR: Menerima nama tim yang ingin dianalisis
  // 'public' keyword membuat TypeScript otomatis membuat property
  constructor(public team: string) {}

  // RUN METHOD: WAJIB ada (dari interface Analyzer)
  run(matches: MatchData[]): string {
    let wins = 0;

    // LOOP: Iterate semua pertandingan yang diterima sebagai argument
    for (let match of matches) {
      // DESTUCTURING: Ambil data dari tuple MatchData
      // [date, homeTeam, awayTeam, homeGoals, awayGoals, result, referee]
      const [homeTeam, awayTeam, result] = match;

      // LOGIC: Cek apakah tim ini menang (sebagai home atau away)
      if (
        (homeTeam === 'Man United' && result === MatchResult.HomeWin) ||
        (awayTeam === 'Man United' && result === MatchResult.AwayWin)
      ) {
        wins++;
      }
    }

    // RETURN: String yang menjelaskan hasil analisis
    return `Team ${this.team} won ${wins} games`;
  }
}
```

### Error yang Dihadapi dan Solusinya

#### Error 1: MatchData Type Not Found
```
❌ Error: Cannot find name 'MatchData'
```

**Penyebab:** Type `MatchData` belum di-import

**Solusi:**
```typescript
import { MatchData } from '../MatchData';
```

#### Error 2: MatchResult Enum Not Found
```
❌ Error: Cannot find name 'MatchResult'
```

**Penyebab:** Enum `MatchResult` belum di-import

**Solusi:**
```typescript
import { MatchResult } from '../MatchResult';
```

#### Error 3: Interface Implementation (tanpa implements keyword)
```
❌ Error (di VS Code hover): Class 'WinsAnalysis' incorrectly implements interface 'Analyzer'
  Property 'run' is missing in type 'WinsAnalysis'
```

**Penyebab:** Menggunakan `implements Analyzer` tapi belum ada method `run`

**Solusi:** Tambahkan method `run(matches: MatchData[]): string`

### Catatan Penting dari Instruktur

1. **Argument Naming di Interface Tidak Mengikat**
   - Interface mendefinisikan: `run(matches: MatchData[])`
   - Saat implementasi, boleh ganti nama argument:
   ```typescript
   run(allMatches: MatchData[]): string { ... }  // ✅ BOLEH
   run(data: MatchData[]): string { ... }        // ✅ BOLEH
   ```

2. **Enum Helper untuk Type Safety**
   - Menggunakan `MatchResult.HomeWin` lebih aman daripada string "H"
   - Mencegah typo: "HomWin" akan error, tapi string "HomWin" tidak

3. **Reusability**
   - Class ini sekarang bisa dipakai untuk tim mana saja:
   ```typescript
   const manUnitedAnalyzer = new WinsAnalysis('Man United');
   const chelseaAnalyzer = new WinsAnalysis('Chelsea');
   const liverpoolAnalyzer = new WinsAnalysis('Liverpool');
   ```

4. **Persiapan Langkah Selanjutnya**
   - Instruktur menyebutkan next step: membuat **Console Report**
   - Setelah itu, proyek bisa di-test kembali
   - Bisa menambahkan analyzer lain (misalnya: average goals analysis)

---

## Ringkasan Perubahan Kode

| Element | Sebelum (index.ts) | Sesudah (WinsAnalysis.ts) |
|---------|-------------------|---------------------------|
| **Struktur** | Fungsi inline | Class dengan constructor |
| **Parameter** | Hardcoded "Man United" | Dynamic via `team` property |
| **Input data** | `matchReader.matches` | `matches` parameter |
| **Output** | Console.log langsung | Return string |
| **Type Safety** | Tidak ada interface | Implements Analyzer |
| **Reusability** | Satu tim only | Semua tim |

---

## Status Proyek

- ✅ `WinsAnalysis` class selesai
- ✅ Mengimplementasikan `Analyzer` interface
- ✅ Reusable untuk berbagai tim
- ⏳ Next: Membuat `ConsoleReport` untuk output hasil
- ⏳ Next: Testing seluruh flow
