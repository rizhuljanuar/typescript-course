# Update index.ts dengan MatchReader Baru

## 1. Inti Pembahasan (TL;DR)
Kita mengupdate file `index.ts` untuk menggunakan struktur baru dengan `MatchReader` dan `CSVFileReader` yang terpisah. Perubahan utamanya adalah mengganti pembuatan satu instance `MatchReader` menjadi **dua langkah**: (1) membuat `CSVFileReader` sebagai sumber data, (2) membuat `MatchReader` dengan meng-inject `CSVFileReader`. Setelah itu, kita memanggil method `load()` dan mengubah referensi dari `reader.data` menjadi `matchReader.matches`.

---

## 2. Visualisasi Konsep (Perubahan di index.ts)

### Perbandingan Struktur Kode

#### SEBELUM REFACTOR (Pendekatan Inheritance)
```
┌─────────────────────────────────────────────────┐
│              index.ts (LAMA)                    │
├─────────────────────────────────────────────────┤
│                                                 │
│  import { MatchReader } from './MatchReader';   │
│                                                 │
│  // Satu langkah pembuatan instance             │
│  const reader = new MatchReader('football.csv');│
│  reader.read();                                 │
│                                                 │
│  // Iterasi langsung over reader.data           │
│  for (const match of reader.data) {            │
│    // Analisis match...                         │
│  }                                              │
│                                                 │
└─────────────────────────────────────────────────┘
```

#### SESUDAH REFACTOR (Pendekatan Interface)
```
┌─────────────────────────────────────────────────┐
│             index.ts (BARU)                     │
├─────────────────────────────────────────────────┤
│                                                 │
│  import { MatchReader } from './MatchReader';   │
│  import { CSVFileReader } from './CSVFileReader';│
│                                                 │
│  // Langkah 1: Buat reader (data source)        │
│  const csvFileReader = new CSVFileReader(       │
│    'football.csv'                               │
│  );                                             │
│                                                 │
│  // Langkah 2: Buat MatchReader dengan reader   │
│  const matchReader = new MatchReader(csvFileReader);│
│  matchReader.load();                            │
│                                                 │
│  // Iterasi over matchReader.matches            │
│  for (const match of matchReader.matches) {     │
│    // Analisis match...                         │
│  }                                              │
│                                                 │
└─────────────────────────────────────────────────┘
```

### Visualisasi Dependency Injection
```
LANGKAH 1: Membuat Data Source
┌──────────────────────────────────────┐
│   const csvFileReader =              │
│     new CSVFileReader('football.csv')│
└──────────────┬───────────────────────┘
               │
               │ csvFileReader (implements DataReader)
               ▼
LANGKAH 2: Membuat MatchReader dengan Injection
┌───────────────────────────────────────────────────────┐
│   const matchReader =                                 │
│     new MatchReader(csvFileReader)                    │
└───────────────┬───────────────────────────────────────┘
                │
                │ matchReader (has reader property)
                ▼
LANGKAH 3: Load Data
┌──────────────────────────────────────┐
│   matchReader.load()                 │
│   ├── this.reader.read()             │ ← csvFileReader.read()
│   └── this.matches = transform(...)  │ ← Simpan hasil
└──────────────┬───────────────────────┘
               │
               │ this.matches (MatchData[])
               ▼
LANGKAH 4: Analisis Data
┌──────────────────────────────────────┐
│   for (const match of                │
│     matchReader.matches) { ... }     │
└──────────────────────────────────────┘
```

### Perbandingan Property yang Diakses

| Sebelum Refactor | Sesudah Refactor | Penjelasan |
|------------------|------------------|------------|
| `reader.data` | `matchReader.matches` | Nama property berubah |
| `reader.read()` | `matchReader.load()` | Method berubah (panggil reader.read() di dalamnya) |
| 1 instance | 2 instances | CSVFileReader + MatchReader |

---

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Menghapus Kode Lama
Instruktur memulai dengan menghapus dua baris kode lama di `index.ts`:

**Dihapus:**
```typescript
// Kode lama yang dihapus
const reader = new MatchReader('football.csv');
reader.read();
```

**Alasan:**
- Ingin mengganti secara total dengan pendekatan baru
- Menghindari kebingungan dengan mengedit in-place
- Lebih mudah melihat perbedaan struktur

### Langkah 2: Menambahkan Import CSVFileReader
Menambahkan import untuk class `CSVFileReader`:

```typescript
import { MatchReader } from './MatchReader';
import { CSVFileReader } from './CSVFileReader'; // ← Baru
```

**Penjelasan:**
- `MatchReader` butuh `DataReader` interface
- `CSVFileReader` adalah class yang meng-implement `DataReader`
- Kita perlu meng-import kedua-duanya

### Langkah 3: Membuat Instance CSVFileReader
**Langkah pertama dari dua langkah proses:**

```typescript
const csvFileReader = new CSVFileReader('football.csv');
```

**Penjelasan:**
- Variabel menggunakan lowercase: `csvFileReader` (camelCase)
- Ini adalah **data source** atau sumber informasi
- Membuka file `football.csv` tapi belum membaca isinya
- Memenuhi kontrak interface `DataReader`

**Interface DataReader:**
```typescript
interface DataReader {
  read(): void;     // Method yang tersedia
  data: string[][]; // Property yang tersedia
}
```

### Langkah 4: Membuat Instance MatchReader dengan Injection
**Langkah kedua dari dua langkah proses:**

```typescript
const matchReader = new MatchReader(csvFileReader);
```

**Penjelasan:**
- Membuat `MatchReader` dengan meng-inject `csvFileReader`
- Ini adalah **Dependency Injection** pattern
- `csvFileReader` disimpan di property `reader` dari `MatchReader`
- `matchReader` sekarang punya akses ke data source

**Visualisasi Injection:**
```
csvFileReader instance
       │
       │ Passed to constructor
       ▼
┌────────────────────────────────┐
│   MatchReader instance          │
├────────────────────────────────┤
│   reader: DataReader           │
│     = csvFileReader  ◄─────────┤ Injection point
└────────────────────────────────┘
```

### Langkah 5: Memanggil Method load()
Setelah kedua instance dibuat, kita panggil method `load()`:

```typescript
matchReader.load();
```

**Apa yang Dilakukan load():**
```typescript
load(): void {
  this.reader.read();              // Baca data dari CSV
  this.matches = this.reader.data  // Transform data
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
```

**Penjelasan:**
- `load() == reader.read() + transformasi data`
- Setelah `load()` dipanggil, `matchReader.matches` terisi
- Data siap untuk dianalisis

### Langkah 6: Update Loop Analisis
Mengubah referensi dari `reader.data` ke `matchReader.matches`:

**Sebelum:**
```typescript
for (const match of reader.data) {
  if (match[1] === 'Man United' && match[5] === MatchResult.HomeWin) {
    manUnitedWins++;
  }
}
```

**Sesudah:**
```typescript
for (const match of matchReader.matches) {
  if (match[1] === 'Man United' && match[5] === MatchResult.HomeWin) {
    manUnitedWins++;
  }
}
```

**Penjelasan:**
- `reader.data` tidak ada lagi (property privat di reader)
- `matchReader.matches` berisi data yang sudah di-transform
- Loop tetap sama, hanya sumber data yang berubah

---

## 4. Bedah Kode Lengkap

### index.ts Lengkap (Sesudah Refactor)
```typescript
// index.ts

import { MatchReader } from './MatchReader';
import { CSVFileReader } from './CSVFileReader';
import { MatchResult } from './MatchResult';

// Langkah 1: Buat instance CSVFileReader (data source)
const csvFileReader = new CSVFileReader('football.csv');

// Langkah 2: Buat instance MatchReader dengan injection
const matchReader = new MatchReader(csvFileReader);

// Langkah 3: Load dan transform data
matchReader.load();

// Langkah 4: Analisis data
let manUnitedWins = 0;

for (const match of matchReader.matches) {
  if (match[1] === 'Man United' && match[5] === MatchResult.HomeWin) {
    manUnitedWins++;
  }
}

console.log(`Man United won ${manUnitedWins} games`);
```

### Visualisasi Data Flow
```
FILE football.csv
       │
       ▼
┌────────────────────────────────┐
│  csvFileReader                 │
│  (CSVFileReader instance)      │
├────────────────────────────────┤
│  filename: 'football.csv'      │
│  data: string[][] = []         │
│  read(): void                  │
└────────────┬───────────────────┘
             │ Injection
             ▼
┌────────────────────────────────┐
│  matchReader                   │
│  (MatchReader instance)        │
├────────────────────────────────┤
│  reader: DataReader            │ ← csvFileReader
│  matches: MatchData[] = []     │
│  load(): void                  │
└────────────┬───────────────────┘
             │ .load() dipanggil
             ▼
┌────────────────────────────────┐
│  Process:                      │
│  1. this.reader.read()         │ ← Baca file CSV
│  2. this.reader.data           │ ← Dapat string[][]
│  3. .map() → transform         │ ← Convert ke MatchData[]
│  4. this.matches = result      │ ← Simpan hasil
└────────────┬───────────────────┘
             │
             ▼
┌────────────────────────────────┐
│  this.matches (MatchData[])    │
│  [                             │
│    [Date, "Man United", ...],  │
│    [Date, "Liverpool", ...],   │
│    ...                         │
│  ]                             │
└────────────┬───────────────────┘
             │ Iterasi di for loop
             ▼
┌────────────────────────────────┐
│  Analisis:                     │
│  "Man United won 18 games"     │
└────────────────────────────────┘
```

---

## 5. Testing dan Verifikasi

### Menjalankan Program
Instruktur menjalankan program dengan terminal:

```bash
# Kompilasi (jika perlu)
npm run start

# Atau langsung jalankan
ts-node index.ts

# Output yang diharapkan:
# Man United won 18 games
```

### Restart Program (Ctrl+C)
Instruktur menyarankan untuk restart jika tidak ada output:
```bash
# Tekan Ctrl+C untuk stop
# Lalu restart dengan:
npm run start
```

### Verifikasi Hasil
✅ Output yang benar: **"Man United won 18 games"**

Ini membuktikan bahwa:
- Refactor tidak mengubah behavior program
- Data masih sama seperti sebelumnya
- Analisis tetap berjalan dengan benar

---

## 6. Perbandingan Dua Pendekatan

### Pendekatan 1: Inheritance (Abstract Class + Generics)
```typescript
// Satu langkah, satu instance
const reader = new MatchReader('football.csv');
reader.read();

// Data di reader.data
for (const match of reader.data) {
  // analisis...
}
```

**Kelebihan:**
- Lebih sederhana (satu class)
- Lebih sedikit kode

**Kekurangan:**
- Lebih rumit dipahami (generics)
- Kurang fleksibel (terikat dengan CSV)

### Pendekatan 2: Interface (Dependency Injection)
```typescript
// Dua langkah, dua instances
const csvFileReader = new CSVFileReader('football.csv');
const matchReader = new MatchReader(csvFileReader);
matchReader.load();

// Data di matchReader.matches
for (const match of matchReader.matches) {
  // analisis...
}
```

**Kelebihan:**
- Lebih mudah dipahami (tidak ada generics)
- Lebih fleksibel (bisa ganti reader)
- Separation of concerns yang jelas
- Reusable untuk proyek lain

**Kekurangan:**
- Lebih banyak class dan instance
- Perlu understand dependency injection

---

## 7. Konsep Dependency Injection yang Diterapkan

### Apa itu Dependency Injection?
Dependency Injection adalah pattern di mana dependency sebuah class disediakan dari luar class, bukan dibuat di dalam class.

**Tanpa Dependency Injection:**
```typescript
class MatchReader {
  private reader = new CSVFileReader('football.csv'); // ← Hardcoded
}
```

**Dengan Dependency Injection:**
```typescript
class MatchReader {
  constructor(public reader: DataReader) {} // ← Disuntikkan dari luar
}

// Penggunaan:
const csvReader = new CSVFileReader('football.csv');
const matchReader = new MatchReader(csvReader); // ← Injection point
```

### Manfaat Dependency Injection
1. **Flexibility:** Bisa ganti reader tanpa ubah `MatchReader`
2. **Testability:** Bisa mock reader untuk unit testing
3. **Maintainability:** Loose coupling antara components
4. **Reusability:** `MatchReader` bisa digunakan dengan reader berbeda

### Contoh Fleksibilitas di Masa Depan
```typescript
// Hari ini: Pakai CSV file
const csvReader = new CSVFileReader('football.csv');
const matchReader = new MatchReader(csvReader);

// Bulan depan: Pakai API
const apiReader = new APIReader('https://api.football.com');
const matchReader = new MatchReader(apiReader);

// Tahun depan: Pakai Database
const dbReader = new DatabaseReader(connectionString);
const matchReader = new MatchReader(dbReader);

// Kode MatchReader TETAP SAMA!
```

---

## 8. Checklist Implementasi

✅ Selesai di Video Ini:
- ✅ Menghapus kode lama di `index.ts`
- ✅ Menambahkan import `CSVFileReader`
- ✅ Membuat instance `csvFileReader`
- ✅ Membuat instance `matchReader` dengan injection
- ✅ Memanggil `matchReader.load()`
- ✅ Mengubah loop untuk menggunakan `matchReader.matches`
- ✅ Verifikasi output: "Man United won 18 games"

⏳ Akan Dilakukan di Video Berikutnya:
- ⏳ Retrospeksi/perbandingan dua pendekatan (Inheritance vs Interface)
- ⏳ Analisis kelebihan dan kekurangan masing-masing pendekatan
- ⏳ Best practices kapan harus menggunakan pendekatan mana
