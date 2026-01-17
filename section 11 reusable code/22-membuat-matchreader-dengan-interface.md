# Membuat MatchReader dengan Interface DataReader

## 1. Inti Pembahasan (TL;DR)
Kita mulai mengimplementasikan pendekatan kedua dengan membuat **interface DataReader** dan **class MatchReader** yang menggunakan interface tersebut. Perbedaan utamanya adalah `MatchReader` sekarang menerima **reader sebagai argument di constructor**, bukan mewarisi dari parent class. Ini membuat `MatchReader` lebih fleksibel karena bisa menerima berbagai jenis reader (CSV, API, dll) selama memenuhi interface `DataReader`.

---

## 2. Visualisasi Konsep (Interface & Constructor)

### Struktur File MatchReader.ts
```
┌─────────────────────────────────────────┐
│         MatchReader.ts                  │
├─────────────────────────────────────────┤
│                                         │
│  ┌───────────────────────────────────┐ │
│  │   interface DataReader            │ │
│  │   ├── read(): void                │ │
│  │   └── data: string[][]            │ │
│  └───────────────────────────────────┘ │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │   class MatchReader               │ │
│  │   ├── constructor(                │ │
│  │   │     public reader: DataReader │ │ ← Parameter otomatis jadi property
│  │   │   )                           │ │
│  │   ├── reader: DataReader          │ │ ← Dibuat otomatis oleh constructor
│  │   └── (method lain akan ditambahkan nanti) │
│  └───────────────────────────────────┘ │
│                                         │
└─────────────────────────────────────────┘
```

### Perbandingan Constructor dengan & tanpa Shortcut Syntax

| Pendekatan | Kode yang Ditulis | Property yang Dibuat |
|------------|-------------------|---------------------|
| **Cara Lama** | `class MatchReader { reader: DataReader; constructor(reader: DataReader) { this.reader = reader; } }` | Manual declare + manual assign |
| **Shortcut** | `class MatchReader { constructor(public reader: DataReader) {} }` | Otomatis declare + assign |

### Alur Pembuatan Instance MatchReader
```
Penggunaan MatchReader:
┌────────────────────────────────────────────────┐
│                                                │
│  const csvReader = new CSVFileReader('file.csv'); │
│  const matchReader = new MatchReader(csvReader); │ ← Pass reader lewat constructor
│                                                │
│  // Nanti bisa juga:                          │
│  const apiReader = new APIReader('api-url');   │
│  const matchReader2 = new MatchReader(apiReader); │ ← Reader berbeda, class sama!
│                                                │
└────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Membuat File Baru
Instruktur membuat file baru bernama `MatchReader.ts` di dalam folder `src`.

**Mengapa satu file berisi interface dan class?**
- Interface `DataReader` dan class `MatchReader` berhubungan erat
- Lebih mudah dikelola jika ditempatkan dalam satu file
- `MatchReader` adalah pengguna utama dari interface `DataReader`

### Langkah 2: Mendefinisikan Interface DataReader
```typescript
interface DataReader {
  read(): void;
  data: string[][];
}
```

**Penjelasan:**
- `read()`: Method yang tidak mengembalikan nilai (`void`)
- `data`: Property yang berisi array 2 dimensi dari string
- Ini adalah **kontrak** yang harus dipenuhi oleh class yang ingin menjadi reader

### Langkah 3: Mendefinisikan Class MatchReader
Instruktur mulai membuat class dengan property `reader` yang bertipe `DataReader`.

**Pertimbangan Desain:**
- Apakah reader harus di-hardcode di dalam class? ❌ Tidak
- Apakah reader harus bisa disesuaikan saat instance dibuat? ✅ Ya
- **Solusi:** Jadikan reader sebagai parameter constructor

### Langkah 4: Menggunakan Constructor Parameter Shorthand
TypeScript memiliki fitur shortcut untuk membuat property dari parameter constructor:

**Cara Lama (Tanpa Shortcut):**
```typescript
class MatchReader {
  reader: DataReader;  // Declare property

  constructor(reader: DataReader) {
    this.reader = reader;  // Assign value
  }
}
```

**Cara Baru (Dengan Shortcut):**
```typescript
class MatchReader {
  constructor(public reader: DataReader) {}
  // ^^^ Keyword 'public' otomatis:
  //     1. Mendeklarasikan property 'reader'
  //     2. Menambahkan tipe 'DataReader'
  //     3. Assign nilai dari parameter ke property
}
```

**Apa yang Terjadi di Balik Layar:**
Ketika Anda menulis `constructor(public reader: DataReader)`, TypeScript secara otomatis mengubahnya menjadi:
```typescript
public reader: DataReader;
constructor(reader: DataReader) {
    this.reader = reader;
}
```

### Langkah 5: Menambahkan Export Statement
Instruktur menambahkan `export` agar class bisa digunakan di file lain:
```typescript
export class MatchReader {
  constructor(public reader: DataReader) {}
}
```

---

## 4. Bedah Kode & Implementasi

### Kode Lengkap MatchReader.ts (Sesuai Transkrip)
```typescript
// MatchReader.ts

// Interface yang mendefinisikan kontrak reader
interface DataReader {
  read(): void;
  data: string[][];
}

// Class MatchReader yang menggunakan DataReader
export class MatchReader {
  constructor(public reader: DataReader) {}
}
```

### Visualisasi Parameter Constructor
```
Constructor: constructor(public reader: DataReader)
                    ↓         ↓           ↓
                  Keyword   Nama       Tipe Data
                    │         │           │
                    └─────────┴───────────┘
                              │
                              ▼
              ┌───────────────────────────────┐
              │  OTOMATIS DIBUAT OLEH TS:     │
              │  - Property: reader           │
              │  - Tipe: DataReader           │
              │  - Nilai: dari parameter      │
              └───────────────────────────────┘
```

### Perbandingan dengan Pendekatan Inheritance (Sebelumnya)

| Aspek | Pendekatan Inheritance | Pendekatan Interface (Sekarang) |
|-------|------------------------|---------------------------------|
| Deklarasi Class | `class MatchReader extends CSVFileReader` | `class MatchReader` |
| Hubungan | Parent-Child (Inheritance) | Composition (Has-a relationship) |
| Fleksibilitas Reader | Hanya bisa pakai CSVFileReader | Bisa pakai reader apa saja yang sesuai interface |
| Constructor | `constructor(filename: string)` | `constructor(reader: DataReader)` |

---

## 5. Keuntungan Menggunakan Constructor Parameter

### 1. **Dependency Injection**
Reader bisa "disuntikkan" (injected) dari luar class:
```typescript
// Bisa gunakan CSV reader
const csvReader = new CSVFileReader('football.csv');
const matchReader1 = new MatchReader(csvReader);

// Bisa gunakan API reader (nanti)
const apiReader = new APIReader('https://api.example.com');
const matchReader2 = new MatchReader(apiReader);
```

### 2. **Testing Lebih Mudah**
Bisa membuat mock reader untuk testing:
```typescript
class MockReader implements DataReader {
  data: string[][] = [['test', 'data']];
  read(): void { console.log('Mock reading...'); }
}

const mockReader = new MockReader();
const matchReader = new MatchReader(mockReader);
```

### 3. **Flexibility**
Class `MatchReader` tidak terikat pada implementasi reader tertentu. Bisa menambahkan jenis reader baru di masa depan tanpa mengubah `MatchReader`.

---

## 6. Persiapan Video Berikutnya
Instruktur mengatakan di video berikutnya akan:
- Melakukan refactor besar pada `CSVFileReader`
- Refactor akan "sedikit rumit" (nasty)
- Ingin memisahkan refactor tersebut ke video tersendiri

**Apa yang Akan Terjadi pada CSVFileReader:**
- `CSVFileReader` akan meng-implement interface `DataReader`
- Perlu menyesuaikan struktur agar sesuai dengan interface
- Mungkin ada perubahan pada method `read()` dan property `data`

---

## 7. Checklist Implementasi
✅ Selesai:
- Membuat interface `DataReader`
- Membuat class `MatchReader` dengan constructor parameter
- Menggunakan shortcut syntax `public reader: DataReader`
- Menambahkan export statement

⏳ Menunggu video berikutnya:
- Refactor `CSVFileReader` agar meng-implement `DataReader`
- Menambahkan method `load()` di `MatchReader`
- Pengujian dengan reader berbeda
