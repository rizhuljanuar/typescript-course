# Implementasi Method Load di MatchReader

## 1. Inti Pembahasan (TL;DR)
Kita menambahkan method `load()` pada `MatchReader` yang bertugas memanggil `reader.read()` untuk membaca data mentah, lalu mengubah data mentah (string[][]) menjadi data terformat (MatchData[]) melalui proses mapping. Hasil transformasi disimpan di property `matches` sebagai array of MatchData. Method ini tidak mengembalikan nilai (void) tetapi menyimpan hasilnya di dalam class.

---

## 2. Visualisasi Konsep (Alur Kerja Method Load)

### Flow Diagram Method load()
```
┌───────────────────────────────────────────────────────────────┐
│                    matchReader.load()                         │
└───────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌───────────────────────────────────────────────────────────────┐
│   Step 1: Panggil reader.read()                              │
│   ─────────────────────────────────────                        │
│   reader.read() → Membaca file CSV                            │
│                  → Mengisi reader.data dengan string[][]      │
└───────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌───────────────────────────────────────────────────────────────┐
│   Step 2: Akses reader.data (string[][])                      │
│   ────────────────────────────────────────                     │
│   reader.data = [                                             │
│     ["27/10/2024", "Man United", "Arsenal", "2", "1", ...],   │
│     ["28/10/2024", "Liverpool", "Chelsea", "3", "2", ...],    │
│     ...                                                       │
│   ]                                                           │
└───────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌───────────────────────────────────────────────────────────────┐
│   Step 3: Transformasi dengan .map()                          │
│   ─────────────────────────────────────                        │
│   reader.data.map(row => [                                    │
│     dateStringToDate(row[0]),  // → Date object               │
│     row[1],                     // → string                   │
│     row[2],                     // → string                   │
│     parseInt(row[3]),           // → number                   │
│     parseInt(row[4]),           // → number                   │
│     row[5] as MatchResult,      // → MatchResult              │
│     row[6]                      // → string                   │
│   ])                                                          │
└───────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌───────────────────────────────────────────────────────────────┐
│   Step 4: Simpan ke this.matches                              │
│   ─────────────────────────────────                            │
│   this.matches = [MatchData, MatchData, ...]                  │
└───────────────────────────────────────────────────────────────┘
```

### Visualisasi Transformasi Data
```
DATA MENTAH (reader.data - string[][]):
┌─────────────────────────────────────────────────────┐
│ ["27/10/2024", "Man United", "Arsenal", "2", "1", "H", "Martin"] │
│ ["28/10/2024", "Liverpool", "Chelsea", "3", "2", "H", "Anthony"] │
│ ...                                                │
└─────────────────────────────────────────────────────┘
                         │ .map()
                         ▼
DATA TERFORMAT (this.matches - MatchData[]):
┌─────────────────────────────────────────────────────┐
│ [Date(2024,10,27), "Man United", "Arsenal", 2, 1, Win, "Martin"] │
│ [Date(2024,10,28), "Liverpool", "Chelsea", 3, 2, Win, "Anthony"] │
│ ...                                                │
└─────────────────────────────────────────────────────┘
```

### Perbandingan Property Reader vs Matches

| Property | Tipe Data | Waktu Diisi | Keterangan |
|----------|-----------|-------------|------------|
| `reader` | `DataReader` | Saat constructor (instance dibuat) | Dependency yang di-inject |
| `reader.data` | `string[][]` | Setelah `reader.read()` dipanggil | Data mentah dari CSV |
| `matches` | `MatchData[]` | Setelah `load()` selesai | Data hasil transformasi |

---

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Menambahkan Property matches
Sebelum membuat method `load()`, kita perlu menambahkan property untuk menyimpan hasil transformasi:

```typescript
export class MatchReader {
  matches: MatchData[] = [];  // ← Property baru
  
  constructor(public reader: DataReader) {}
}
```

**Alasan:**
- Perlu menyimpan array of MatchData
- Diinisialisasi sebagai array kosong
- Akan diisi setelah method `load()` dipanggil

### Langkah 2: Membuat Method load()
Method ini tidak menerima argumen dan tidak mengembalikan nilai:

```typescript
load(): void {
  // Implementation here
}
```

**Penjelasan:**
- Tidak perlu argumen karena semua info sudah ada di `this.reader`
- Tidak return value karena hasil disimpan di `this.matches`
- Menggunakan `void` karena ini adalah operasi side-effect

### Langkah 3: Memanggil reader.read()
Langkah pertama dalam method `load()` adalah memanggil method `read()` dari reader:

```typescript
load(): void {
  this.reader.read();
  // Sekarang this.reader.data sudah terisi dengan string[][]
}
```

**Apa yang Terjadi:**
- `this.reader` bisa berupa `CSVFileReader` atau `APIReader` atau reader lainnya
- Polymorphism: Kita tidak peduli implementasi spesifiknya
- Semua reader yang meng-implement `DataReader` punya method `read()`

### Langkah 4: Transformasi Data dengan .map()
Setelah data dibaca, kit transform data mentah menjadi MatchData:

```typescript
load(): void {
  this.reader.read();
  
  this.matches = this.reader.data.map((row: string[]): MatchData => {
    return [
      dateStringToDate(row[0]),  // Parse string → Date
      row[1],                     // Nama tim home (string)
      row[2],                     // Nama tim away (string)
      parseInt(row[3]),           // Skor home (string → number)
      parseInt(row[4]),           // Skor away (string → number)
      row[5] as MatchResult,      // Hasil pertandingan (string → MatchResult)
      row[6]                      // Nama wasit (string)
    ];
  });
}
```

**Penjelasan Transformasi:**
- `row[0]`: Tanggal dalam format string → dikonversi ke Date object
- `row[1]` & `row[2]`: Nama tim → tetap string
- `row[3]` & `row[4]`: Skor dalam string → dikonversi ke number dengan `parseInt()`
- `row[5]`: Hasil pertandingan → dikonversi ke enum MatchResult
- `row[6]`: Nama wasit → tetap string

### Langkah 5: Immutability dan .map()
Instruktur menekankan bahwa `.map()` **tidak mengubah array asli** (immutable):

```typescript
// reader.data TIDAK berubah
const originalData = this.reader.data;  // string[][]

// .map() membuat array BARU
const transformedData = this.reader.data.map(...);  // MatchData[]

// Kita simpan array baru ke this.matches
this.matches = transformedData;
```

**Konsep Immutability:**
- `.map()` tidak mengubah array yang dikerjakan
- `.map()` mengembalikan array baru dengan hasil transformasi
- Array asli (`reader.data`) tetap utuh sebagai `string[][]`
- Array baru (`this.matches`) berisi `MatchData[]`

---

## 4. Bedah Kode & Implementasi Lengkap

### Kode Lengkap MatchReader.ts
```typescript
// MatchReader.ts

import { dateStringToDate } from './utils';
import { MatchResult } from './MatchResult';
import { CSVFileReader } from './CSVFileReader';

// Type definition untuk tuple MatchData
type MatchData = [Date, string, string, number, number, MatchResult, string];

// Interface DataReader
interface DataReader {
  read(): void;
  data: string[][];
}

export class MatchReader {
  // Property untuk menyimpan hasil transformasi
  matches: MatchData[] = [];

  // Constructor dengan dependency injection
  constructor(public reader: DataReader) {}

  // Method untuk memuat dan mengubah data
  load(): void {
    // Langkah 1: Baca data mentah
    this.reader.read();

    // Langkah 2: Transform data mentah ke MatchData
    this.matches = this.reader.data.map((row: string[]): MatchData => {
      return [
        dateStringToDate(row[0]),  // "27/10/2024" → Date object
        row[1],                     // "Man United"
        row[2],                     // "Arsenal"
        parseInt(row[3]),           // "2" → 2
        parseInt(row[4]),           // "1" → 1
        row[5] as MatchResult,      // "H" → MatchResult.HomeWin
        row[6]                      // "Martin Atkinson"
      ];
    });
  }
}
```

### Visualisasi Struktur MatchReader
```
┌───────────────────────────────────────────────────────────┐
│                    MatchReader                            │
├───────────────────────────────────────────────────────────┤
│                                                           │
│  Properties:                                              │
│  ├── reader: DataReader              ← Dependency         │
│  └── matches: MatchData[] = []       ← Hasil transformasi │
│                                                           │
│  Constructor:                                             │
│  └── constructor(public reader: DataReader)               │
│                                                           │
│  Methods:                                                 │
│  └── load(): void                                        │
│      ├── this.reader.read()                              │
│      └── this.matches = this.reader.data.map(...)        │
│                                                           │
└───────────────────────────────────────────────────────────┘
```

### Perbandingan Kode Sebelum dan Sesudah

| Aspek | Sebelum Refactor | Sesudah Refactor |
|-------|------------------|------------------|
| **Lokasi Parsing** | Di `CSVFileReader.read()` | Di `MatchReader.load()` |
| **Tipe Data Property** | `data: MatchData[]` | `matches: MatchData[]` |
| **Method Loading** | `read()` | `load()` (panggil `reader.read()` dulu) |
| **Flow** | Baca + Parse sekaligus | Baca dulu, parse kemudian |

---

## 5. Contoh Penggunaan MatchReader

### Cara Menggunakan MatchReader Baru
```typescript
// Langkah 1: Buat instance CSVFileReader
const csvReader = new CSVFileReader('football.csv');

// Langkah 2: Buat instance MatchReader dengan CSV reader
const matchReader = new MatchReader(csvReader);

// Langkah 3: Load data
matchReader.load();

// Langkah 4: Akses data yang sudah di-transform
console.log(matchReader.matches);
// Output: MatchData[] dengan tipe data yang sudah sesuai
```

### Flow Diagram Penggunaan
```
USER CODE
   │
   ▼
┌─────────────────────────────────────────────────┐
│ const csvReader = new CSVFileReader('file.csv') │
└─────────────────────────────────────────────────┘
   │
   ▼
┌─────────────────────────────────────────────────┐
│ const reader = new MatchReader(csvReader)       │
│         (Dependency Injection)                   │
└─────────────────────────────────────────────────┘
   │
   ▼
┌─────────────────────────────────────────────────┐
│ reader.load()                                   │
│   ├── this.reader.read()                        │
│   └── this.matches = transform(this.reader.data)│
└─────────────────────────────────────────────────┘
   │
   ▼
┌─────────────────────────────────────────────────┐
│ console.log(reader.matches)                     │
│ (Akses data MatchData[])                        │
└─────────────────────────────────────────────────┘
```

---

## 6. Konsep Penting yang Diterapkan

### 1. Dependency Injection
```typescript
// Reader "disuntikkan" dari luar class
const csvReader = new CSVFileReader('football.csv');
const matchReader = new MatchReader(csvReader); // ← Injection
```

**Manfaat:**
- Bisa ganti reader tanpa ubah `MatchReader`
- Bisa mock reader untuk testing
- Loose coupling antara components

### 2. Polymorphism dengan Interface
```typescript
// reader bisa berupa apa saja yang meng-implement DataReader
interface DataReader {
  read(): void;
  data: string[][];
}

// CSVFileReader meng-implement DataReader
// APIReader bisa meng-implement DataReader (di masa depan)
// NetworkReader bisa meng-implement DataReader (di masa depan)
```

### 3. Separation of Concerns
- **Reader Layer:** `CSVFileReader` hanya baca file
- **Transformation Layer:** `MatchReader` hanya transform data
- Setiap class punya satu tanggung jawab yang jelas

### 4. Immutability dengan .map()
```typescript
const original = [1, 2, 3];
const doubled = original.map(x => x * 2);

console.log(original); // [1, 2, 3] ← Tidak berubah
console.log(doubled);  // [2, 4, 6] ← Array baru
```

---

## 7. Checklist Implementasi

✅ Selesai di Video Ini:
- ✅ Menambahkan property `matches: MatchData[] = []`
- ✅ Membuat method `load(): void`
- ✅ Memanggil `this.reader.read()` untuk membaca data
- ✅ Menggunakan `.map()` untuk transformasi `string[][]` → `MatchData[]`
- ✅ Menyimpan hasil transformasi ke `this.matches`
- ✅ Memahami konsep immutability dengan `.map()`

⏳ Akan Dilakukan di Video Berikutnya:
- ⏳ Mengupdate `index.ts` untuk menggunakan `MatchReader` baru
- ⏳ Menguji apakah refactor berjalan dengan baik
- ⏳ Verifikasi output masih sama seperti sebelumnya

---

## 8. Persiapan Update index.ts
Instruktur mengatakan video berikutnya akan mengupdate file `index.ts` untuk menggunakan struktur baru:

**Perubahan yang Akan Dilakukan:**
```typescript
// LAMA (di index.ts):
const reader = new MatchReader('football.csv');
reader.read();
// Lalu akses reader.data

// BARU (di index.ts):
const csvReader = new CSVFileReader('football.csv');
const matchReader = new MatchReader(csvReader);
matchReader.load();
// Lalu akses matchReader.matches
```
