# Retrospeksi: Inheritance vs Composition

## 1. Inti Pembahasan (TL;DR)
Kita telah menyelesaikan dua refactor besar dengan pendekatan berbeda: **Inheritance** (Abstract Class + Generics) dan **Composition** (Interface + Dependency Injection). Video ini membahas perbedaan mendasar antara kedua pendekatan tersebut dengan mnemonik sederhana: **"Is-A" relationship** untuk inheritance dan **"Has-A" relationship** untuk composition. Kita akan menganalisis mana yang lebih baik untuk kasus penggunaan kita.

---

## 2. Visualisasi Konsep (Inheritance vs Composition)

### Perbandingan Struktur Kode

#### INHERITANCE (Pendekatan Pertama)
```
┌───────────────────────────────────────────────────────────┐
│                  INHERITANCE                              │
│                  "Is-A" Relationship                      │
└───────────────────────────────────────────────────────────┘

  Parent Class (Abstract)
┌─────────────────────────────────┐
│     CSVFileReader              │
│  ├── data: T[][]                │
│  ├── read(): void               │
│  └── mapRow(row): T (abstract)  │ ← Method abstrak
└────────────┬────────────────────┘
             │ extends
             ▼
  Child Class (Concrete)
┌─────────────────────────────────┐
│     MatchReader                │
│  ├── mapRow(row): MatchData     │ ← Implementasi abstrak
│  └── read() → inherited         │ ← Mewarisi semua
└─────────────────────────────────┘

Hubungan: MatchReader IS-A CSVFileReader
"MatchReader adalah CSVFileReader"
```

#### COMPOSITION (Pendekatan Kedua)
```
┌───────────────────────────────────────────────────────────┐
│                  COMPOSITION                              │
│                  "Has-A" Relationship                      │
└───────────────────────────────────────────────────────────┘

  Interface (Kontrak)
┌─────────────────────────────────┐
│     DataReader                  │
│  ├── read(): void               │
│  └── data: string[][]            │
└────────────┬────────────────────┘
             │ implements
             ▼
┌─────────────────────────────────┐
│     CSVFileReader              │
│  ├── read(): void               │
│  └── data: string[][]            │
└─────────────────────────────────┘
             │
             │ used by
             ▼
┌─────────────────────────────────┐
│     MatchReader                │
│  ├── reader: DataReader         │ ← Reference ke objek lain
│  ├── matches: MatchData[]       │
│  └── load(): void               │ ← Delegasi ke reader
└─────────────────────────────────┘

Hubungan: MatchReader HAS-A DataReader
"MatchReader memiliki DataReader"
```

### Visualisasi Perbandingan Language

| Pertanyaan | Inheritance | Composition |
|------------|-------------|-------------|
| **"Apa itu MatchReader?"** | MatchReader **adalah** CSVFileReader | MatchReader **memiliki** reader |
| **"Bagaimana hubungan mereka?"** | Parent-child (Family tree) | Container-contained (Box dengan isi) |
| **"Bagaimana akses fitur?"** | Otomatis mewarisi semua parent | Perlu explicit delegation |
| **"Seberapa erat hubungan?"** | Sangat erat (tight coupling) | Lebih longgar (loose coupling) |

---

## 3. Penjelasan Detail (Step-by-Step)

### Bagian 1: Memahami Inheritance

#### Definisi Inheritance
Inheritance adalah teknik di mana sebuah class (child) mewarisi properti dan method dari class lain (parent).

**Ciri-Ciri Inheritance:**
- Child class secara otomatis memiliki semua properti dan method parent
- Hubungan "IS-A" (adalah)
- Child memperluas (extends) parent
- Bisa meng-override behavior parent

**Contoh Kita:**
```typescript
// Parent class (Abstract)
abstract class CSVFileReader<T> {
  data: T[][] = [];
  abstract mapRow(row: string[]): T;
  
  read(): void {
    // Core functionality untuk membaca CSV
  }
}

// Child class (Concrete)
class MatchReader extends CSVFileReader<MatchData> {
  mapRow(row: string[]): MatchData {
    // Implementasi spesifik untuk Match
    return [
      dateStringToDate(row[0]),
      row[1],
      row[2],
      parseInt(row[3]),
      parseInt(row[4]),
      row[5] as MatchResult,
      row[6]
    ];
  }
}
```

**Hubungan IS-A:**
```
MatchReader IS-A CSVFileReader
("MatchReader adalah CSVFileReader")

Artinya:
- MatchReader memiliki semua kemampuan CSVFileReader
- MatchReader bisa melakukan semua yang CSVFileReader lakukan
- MatchReader adalah "versi khusus" dari CSVFileReader
```

#### Visualisasi Inheritance
```
FAMILY TREE (Pohon Keluarga)

     CSVFileReader (Orang Tua)
          │
          │ extends
          ▼
     MatchReader (Anak)

Anak mewarisi:
- Semua properti orang tua (data)
- Semua method orang tua (read)
- Bisa menambah properti baru
- Bisa mengubah method (override)
```

### Bagian 2: Memahami Composition

#### Definisi Composition
Composition adalah teknik di mana sebuah class memiliki referensi ke objek lain dan mendekorasikan behavior dengan menggunakan objek tersebut.

**Ciri-Ciri Composition:**
- Class memiliki properti yang merujuk ke objek lain
- Hubungan "HAS-A" (memiliki)
- Delegasi tugas ke objek yang dimiliki
- Lebih fleksibel karena bisa ganti objek

**Contoh Kita:**
```typescript
// Interface (Kontrak)
interface DataReader {
  read(): void;
  data: string[][];
}

// Class yang meng-implement interface
class CSVFileReader implements DataReader {
  data: string[][] = [];
  
  constructor(public filename: string) {}
  
  read(): void {
    // Implementasi membaca CSV
  }
}

// Class yang menggunakan composition
class MatchReader {
  // HAS-A relationship
  constructor(public reader: DataReader) {}
  
  matches: MatchData[] = [];
  
  load(): void {
    // Delegasi membaca data ke reader
    this.reader.read();
    
    // Transformasi data
    this.matches = this.reader.data.map(...);
  }
}
```

**Hubungan HAS-A:**
```
MatchReader HAS-A DataReader
("MatchReader memiliki DataReader")

Artinya:
- MatchReader memiliki properti bernama reader
- Reader bertipe DataReader (interface)
- Reader bisa berupa CSVFileReader, APIReader, dll
- MatchReader mend delegasikan pembacaan data ke reader
```

#### Visualisasi Composition
```
CONTAINER MODEL (Model Kotak)

┌─────────────────────────────────┐
│      MatchReader (Kotak Besar)  │
├─────────────────────────────────┤
│                                 │
│  ┌───────────────────────────┐  │
│  │  reader: DataReader       │  │ ← Kotak kecil di dalam
│  │  (CSVFileReader instance) │  │
│  └───────────────────────────┘  │
│                                 │
│  Properti lain:                 │
│  - matches: MatchData[]         │
│  - load(): void                 │
└─────────────────────────────────┘

MatchReader "memiliki" reader
Reader bisa diganti-ganti (swap)
```

### Bagian 3: Mnemonik "IS-A" vs "HAS-A"

#### Cara Menentukan Pendekatan yang Digunakan

**Pertanyaan Kunci:**
> "Apakah class A adalah class B, atau class A memiliki class B?"

**Contoh Inheritance (IS-A):**
```
Dog IS-A Animal
("Anjing adalah Hewan")

class Dog extends Animal {}

Manajer IS-A Karyawan
("Manajer adalah Karyawan")

class Manager extends Employee {}

MatchReader IS-A CSVFileReader
("MatchReader adalah CSVFileReader")

class MatchReader extends CSVFileReader {}
```

**Contoh Composition (HAS-A):**
```
Car HAS-A Engine
("Mobil memiliki Mesin")

class Car {
  constructor(public engine: Engine) {}
}

Computer HAS-A Processor
("Komputer memiliki Processor")

class Computer {
  constructor(public processor: Processor) {}
}

MatchReader HAS-A DataReader
("MatchReader memiliki DataReader")

class MatchReader {
  constructor(public reader: DataReader) {}
}
```

---

## 4. Perbandingan Detail Inheritance vs Composition

### Kelebihan Inheritance

| Kelebihan | Penjelasan |
|-----------|------------|
| **Sederhana** | Lebih mudah dipahami untuk kasus sederhana |
| **Kode Lebih Sedikit** | Tidak perlu membuat interface terpisah |
| **Mewarisi Otomatis** | Child class otomatis punya semua fitur parent |
| **Hierarki Jelas** | Hubungan parent-child mudah divisualisasikan |

### Kekurangan Inheritance

| Kekurangan | Penjelasan |
|------------|------------|
| **Tight Coupling** | Child sangat bergantung pada parent |
| **Rigid** | Sulit mengubah behavior di runtime |
| **Fragile Base Class** | Perubahan parent bisa mempengaruhi semua child |
| **Explosion of Subclasses** | Bisa menghasilkan banyak subclass jika banyak variasi |

### Kelebihan Composition

| Kelebihan | Penjelasan |
|------------|------------|
| **Loose Coupling** | Class lebih independen |
| **Flexible** | Bisa ganti behavior di runtime |
| **Reusable** | Component bisa digunakan di banyak tempat |
| **Testable** | Mudah membuat mock untuk testing |
| **Single Responsibility** | Setiap class punya tanggung jawab jelas |

### Kekurangan Composition

| Kekurangan | Penjelasan |
|------------|------------|
| **Lebih Kompleks** | Perlu membuat interface dan delegation |
| **Lebih Banyak Kode** | Perlu define method untuk delegation |
| **Overhead** | Ada tambahan layer (interface) |
| **Learning Curve** | Perlu understand dependency injection |

---

## 5. Analisis untuk Kasus Kita

### Pendekatan 1: Inheritance (Abstract Class + Generics)

**Kode:**
```typescript
abstract class CSVFileReader<T> {
  data: T[][] = [];
  abstract mapRow(row: string[]): T;
  
  read(): void {
    this.data = fs.readFileSync(this.filename)
      .split('\n')
      .map(row => this.mapRow(row.split(',')));
  }
}

class MatchReader extends CSVFileReader<MatchData> {
  mapRow(row: string[]): MatchData {
    return [
      dateStringToDate(row[0]),
      row[1],
      row[2],
      parseInt(row[3]),
      parseInt(row[4]),
      row[5] as MatchResult,
      row[6]
    ];
  }
}
```

**Analisis:**
- ✅ MatchReader IS-A CSVFileReader
- ✅ Reusable untuk berbagai tipe data (generics)
- ❌ Lebih kompleks dengan generics
- ❌ MatchReader terikat pada CSV file
- ❌ Sulit menggunakan sumber data lain (API, database)

### Pendekatan 2: Composition (Interface + Dependency Injection)

**Kode:**
```typescript
interface DataReader {
  read(): void;
  data: string[][];
}

class CSVFileReader implements DataReader {
  data: string[][] = [];
  constructor(public filename: string) {}
  
  read(): void {
    this.data = fs.readFileSync(this.filename)
      .split('\n')
      .map(row => row.split(','));
  }
}

class MatchReader {
  matches: MatchData[] = [];
  
  constructor(public reader: DataReader) {}
  
  load(): void {
    this.reader.read();
    this.matches = this.reader.data.map(...);
  }
}
```

**Analisis:**
- ✅ MatchReader HAS-A DataReader
- ✅ Sangat fleksibel (bisa ganti reader)
- ✅ CSVFileReader 100% reusable
- ✅ Mudah menambahkan reader baru (API, network, database)
- ✅ Lebih mudah dipahami (tidak ada generics)

---

## 6. Visualisasi Fleksibilitas Composition

### Scenario: Mengganti Sumber Data

#### Dengan Inheritance (Sulit)
```typescript
// Hanya bisa pakai CSV
class MatchReader extends CSVFileReader<MatchData> {
  // Terikat pada CSV file
}

// Untuk API, harus buat class baru
class APIReader extends SomeOtherReader {
  // Banyak duplikasi kode
}

// MatchReader harus diubah untuk pakai API
class MatchReaderFromAPI extends APIReader {
  // Complex inheritance chain
}
```

#### Dengan Composition (Mudah)
```typescript
// Hari ini: Pakai CSV
const csvReader = new CSVFileReader('football.csv');
const matchReader = new MatchReader(csvReader);

// Bulan depan: Pakai API
const apiReader = new APIReader('https://api.football.com');
const matchReader = new MatchReader(apiReader);

// Kode MatchReader SAMA SEKALI tidak berubah!
```

### Visualisasi Swap Reader
```
COMPOSITION: Swap Reader

┌─────────────────────────────────────────┐
│         MatchReader                     │
│  (Tetap sama, tidak berubah)            │
├─────────────────────────────────────────┤
│  constructor(public reader: DataReader) │
│  load(): void { ... }                   │
└───────────┬─────────────────────────────┘
            │
            │ Bisa menerima:
            │
            ├── CSVFileReader
            ├── APIReader
            ├── DatabaseReader
            ├── NetworkReader
            └── MockReader (untuk testing)
```

---

## 7. Checklist Pemahaman

✅ Konsep yang Dipahami:
- ✅ Inheritance = "IS-A" relationship
- ✅ Composition = "HAS-A" relationship
- ✅ Inheritance menggunakan `extends`
- ✅ Composition menggunakan dependency injection
- ✅ Inheritance lebih rigid
- ✅ Composition lebih flexible
- ✅ Mnemonik untuk membedakan keduanya

⏳ Akan Dibahas di Video Berikutnya:
- ⏳ Analisis mendalam kelebihan masing-masing pendekatan
- ⏳ Kapan sebaiknya menggunakan inheritance
- ⏳ Kapan sebaiknya menggunakan composition
- ⏳ Best practices dan rekomendasi untuk kasus kita
