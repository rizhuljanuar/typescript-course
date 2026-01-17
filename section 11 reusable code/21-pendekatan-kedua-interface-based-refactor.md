# Pendekatan Kedua: Refactoring dengan Interface

## 1. Inti Pembahasan (TL;DR)
Setelah berhasil melakukan refactor dengan **Abstract Class + Generics** yang cukup rumit dipahami, kita akan mencoba pendekatan kedua yang lebih sederhana menggunakan **Interface**. Pendekatan ini membuat `MatchReader` menjadi class mandiri yang memiliki properti `reader` bertipe `DataReader` interface, bukan lagi mewarisi dari `CSVFileReader`. Ini memungkinkan kita untuk menggunakan berbagai jenis reader (CSV, API, Network) selama mereka memenuhi kontrak interface yang sama.

---

## 2. Visualisasi Konsep (Perbandingan Pendekatan)

### Pendekatan Pertama: Inheritance (Abstract Class)
```
┌─────────────────────────────────────┐
│     CSVFileReader (Abstract)        │
│  ├── data: string[][]               │
│  └── read(): void                   │
└──────────────┬──────────────────────┘
               │ extends
               ▼
┌─────────────────────────────────────┐
│        MatchReader                  │
│  ├── mapRow(): MatchData             │
│  └── load(): MatchData[]             │
└─────────────────────────────────────┘
```

### Pendekatan Kedua: Interface (Komposisi)
```
┌─────────────────────────────────────┐
│      DataReader Interface           │
│  ├── read(): void                   │
│  └── data: string[][]               │
└─────────────────────────────────────┘
          ▲               ▲               ▲
          │ implements    │ implements    │ implements
┌─────────────────┐ ┌─────────────┐ ┌──────────────┐
│ CSVFileReader   │ │ APIReader   │ │NetworkReader │
│ ├── read()      │ │ ├── read()  │ │ ├── read()   │
│ └── data        │ │ └── data    │ │ └── data     │
└─────────────────┘ └─────────────┘ └──────────────┘
          │
          │ digunakan oleh
          ▼
┌─────────────────────────────────────┐
│        MatchReader                  │
│  ├── reader: DataReader             │ ← Property, bukan inheritance!
│  ├── mapRow(): MatchData             │
│  └── load(): MatchData[]             │
└─────────────────────────────────────┘
```

### Perbandingan JavaScript vs TypeScript

| Aspek | JavaScript (Tanpa Type) | TypeScript (Dengan Interface) |
|-------|------------------------|-------------------------------|
| Reader Property | `this.reader` (bisa apa saja) | `reader: DataReader` (harus punya `read()` dan `data`) |
| Type Safety | Tidak ada jaminan method ada | Compile-time error jika interface tidak dipenuhi |
| Flexibility | Harus hardcode satu jenis reader | Bisa ganti reader (CSV/API/Network) tanpa ubah `MatchReader` |

---

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Backup Pendekatan Pertama
Instruktur meminta kita untuk menyimpan copy dari implementasi pertama (Abstract Class + Generics) agar bisa dibandingkan dengan pendekatan kedua nantinya.

- Membuat folder baru bernama `Inheritance` di dalam src
- Memindahkan `CSVFileReader.ts` ke folder tersebut
- Memindahkan `MatchReader.ts` ke folder tersebut
- Menolak update import otomatis dari VS Code

### Langkah 2: Kembali ke Clean Slate
- Mengambil backup dari `CSVFileReader.ts` yang sudah ada sebelumnya
- Mengubah ekstensi dari `.bak` menjadi `.ts`
- Sekarang kita kembali ke kondisi awal sebelum refactor pertama

### Langkah 3: Memahami Konsep Interface
**Apa itu Interface?**
Interface adalah **kontrak** atau **janji** bahwa sebuah object harus memiliki properti/method tertentu dengan tipe tertentu.

**DataReader Interface:**
```typescript
interface DataReader {
  read(): void;        // Method untuk membaca data
  data: string[][];    // Property untuk menyimpan data hasil bacaan
}
```

### Langkah 4: Hubungan MatchReader dengan DataReader
Pada pendekatan kedua:
- `MatchReader` adalah class mandiri (tidak extends dari apa pun)
- `MatchReader` memiliki property bernama `reader` dengan tipe `DataReader`
- `CSVFileReader` meng-implement interface `DataReader`
- Di masa depan, bisa saja ada `APIReader` atau `NetworkReader` yang juga meng-implement `DataReader`

### Langkah 5: Alur Kerja Baru
1. `MatchReader` menerima sebuah `reader` (bisa CSV, API, atau Network)
2. Ketika method `load()` dipanggil:
   - `MatchReader` memanggil `reader.read()` untuk membaca data
   - Setelah selesai, `MatchReader` mengakses `reader.data` untuk mendapatkan data mentah
   - `MatchReader` mengubah data mentah menjadi `MatchData[]` dengan proses parsing (tanggal, angka, dll)

---

## 4. Bedah Kode & Error

### Kode Backup (Sebelum Refactor Kedua)
```typescript
// CSVFileReader.ts (versi awal, sebelum inheritance)
class CSVFileReader {
  data: string[][] = [];

  constructor(public filename: string) {}

  read(): void {
    this.data = fs
      .readFileSync(this.filename, {
        encoding: 'utf-8',
      })
      .split('\n')
      .map((row: string): string[] => {
        return row.split(',');
      });
  }
}
```

### Interface yang Akan Dibuat
```typescript
// DataReader.ts (baru)
interface DataReader {
  read(): void;
  data: string[][];
}
```

### Perubahan pada CSVFileReader
```typescript
// CSVFileReader.ts (setelah implementasi interface)
class CSVFileReader implements DataReader {
  // ^^^ Menambahkan "implements DataReader"
  
  data: string[][] = []; // Properti sesuai interface

  constructor(public filename: string) {}

  read(): void { // Method sesuai interface
    this.data = fs
      .readFileSync(this.filename, {
        encoding: 'utf-8',
      })
      .split('\n')
      .map((row: string): string[] => {
        return row.split(',');
      });
  }
}
```

### MatchReader Baru (Dengan Property Reader)
```typescript
// MatchReader.ts (versi baru - belum diimplementasikan di video ini)
class MatchReader {
  // Property reader bertipe DataReader interface
  constructor(public reader: DataReader) {}

  // Method load akan menggunakan reader ini
  load(): MatchData[] {
    this.reader.read(); // Panggil method read dari reader
    
    // Akses data dari reader dan parsing
    return this.reader.data.map((row: string[]): MatchData => {
      return [
        dateStringToDate(row[0]),
        row[1],
        row[2],
        parseInt(row[3]),
        parseInt(row[4]),
        row[5] as MatchResult,
        row[6],
      ];
    });
  }
}
```

### Visualisasi Hubungan Interface
```
DataReader Interface (Kontrak)
├── read(): void
└── data: string[][]

         ▲
         │ implements
         │
┌─────────────────┐
│ CSVFileReader   │
│ ✓ read(): void  │
│ ✓ data: string[][]│
└─────────────────┘
         │
         │ Bisa di-assign ke
         ▼
┌─────────────────────────────────┐
│      MatchReader               │
│  reader: DataReader             │ ← Bisa terima CSVFileReader
│  └── reader.read()              │
│  └── reader.data                │
└─────────────────────────────────┘
```

---

## 5. Kelebihan Pendekatan Interface vs Abstract Class

### Abstract Class + Generics (Pendekatan 1)
✅ Pro: Enforced inheritance structure
❌ Kontra: Lebih rumit dipahami
❌ Kontra: Harus extends dari satu parent class

### Interface (Pendekatan 2)
✅ Pro: Lebih mudah dipahami
✅ Pro: Lebih fleksibel (bisa ganti reader)
✅ Pro: Bisa banyak reader berbeda (CSV, API, Network)
✅ Pro: Follows composition over inheritance principle
❌ Kontra: Perlu understand interface concept well

---

## 6. Persiapan Implementasi Selanjutnya
Di video ini kita baru:
- Membuat backup pendekatan inheritance
- Memahami konsep interface-based refactor
- Membuat diagram perencanaan

Di video berikutnya kita akan:
- Membuat `DataReader` interface
- Membuat `CSVFileReader` implements interface tersebut
- Membuat `MatchReader` baru dengan property `reader: DataReader`
- Menguji fleksibilitas dengan reader berbeda
