# Membuat Class Company dengan Faker

## 1. Inti Pembahasan (TL;DR)

Video ini menunjukkan cara membuat **Class Company** kedua dengan pola yang sama seperti Class User. Kita menggunakan Faker library untuk menghasilkan data random (company name, catch phrase, latitude, longitude) dan mengaplikasikan konsep yang sudah dipelajari: export/import class dan inisialisasi object dengan benar.

## 2. Visualisasi Konsep

### Struktur Class Company vs User

```
┌─────────────────────────────────────────────────────────────────┐
│                      CLASS USER                                 │
├─────────────────────────────────────────────────────────────────┤
│  Properties:                                                    │
│  - name: string                 (nama orang)                   │
│  - location: {                   (koordinat)                    │
│      latitude: number,                                          │
│      longitude: number                                         │
│    }                                                            │
│                                                                 │
│  Constructor initialize dengan Faker:                           │
│  - faker.name.firstName()       → name                         │
│  - faker.address.latitude()     → latitude (pakai parseFloat)   │
│  - faker.address.longitude()    → longitude (pakai parseFloat)  │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                      CLASS COMPANY                              │
├─────────────────────────────────────────────────────────────────┤
│  Properties:                                                    │
│  - companyName: string           (nama perusahaan)             │
│  - catchPhrase: string           (slogan perusahaan)           │
│  - location: {                   (koordinat kantor)            │
│      latitude: number,                                          │
│      longitude: number                                         │
│    }                                                            │
│                                                                 │
│  Constructor initialize dengan Faker:                           │
│  - faker.company.companyName()   → companyName                 │
│  - faker.company.catchPhrase()   → catchPhrase                 │
│  - faker.address.latitude()     → latitude (pakai parseFloat)   │
│  - faker.address.longitude()    → longitude (pakai parseFloat)  │
└─────────────────────────────────────────────────────────────────┘
```

### Alur Pembuatan Class Company

```
1. Buat file baru: src/Company.ts
   ↓
2. Import Faker library
   ↓
3. Definisi class dengan export
   ↓
4. Deklarasikan properties:
   - companyName: string
   - catchPhrase: string
   - location: { latitude, longitude }
   ↓
5. Implementasi constructor:
   - Initialize object location dulu
   - Parse float untuk latitude/longitude
   ↓
6. Export dan import ke index.ts
   ↓
7. Buat instance dan test output
```

### Faker API yang Digunakan

| Faker Method | Return Type | Deskripsi | Contoh Output |
|--------------|-------------|-----------|---------------|
| `faker.company.companyName()` | `string` | Nama perusahaan random | "King Group", "Tech Corp" |
| `faker.company.catchPhrase()` | `string` | Slogan perusahaan random | "Persistent directional function" |
| `faker.address.latitude()` | `string` → `number` | Latitude (perlu parseFloat) | "-6.2088" → -6.2088 |
| `faker.address.longitude()` | `string` → `number` | Longitude (perlu parseFloat) | "106.8456" → 106.8456 |

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Reuse Pattern dari User Class

Video ini menerapkan **pola yang sama persis** dengan pembuatan User class:
1. Struktur file yang sama (single class per file)
2. Menggunakan Faker untuk data random
3. Property location dengan latitude/longitude
4. Inisialisasi object di constructor
5. Export class dan import di file utama

**Manfaat reuse pattern:**
- Konsistensi kode dalam project
- Lebih mudah di-maintain
- Mengurangi cognitive load (sudah familiar)

### Konsep B: Naming Convention - companyName vs name

**Pertimbangan naming di video:**
- Class User: pakai `name` (sederhana, jelas)
- Class Company: pakai `companyName` (lebih spesifik)

**Alasan instruktur:**
- Meskipun `name` lebih ideal untuk company
- Dipilih `companyName` untuk **differentiation** (pembeda)
- Supaya lebih jelas perbedaan antara User dan Company

**Best practice sebenarnya:**
- Di Company class sebaiknya pakai `name` saja
- Karena konteksnya sudah jelas itu milik Company
- `company.name` lebih natural daripada `company.companyName`

Tapi untuk **tujuan pembelajaran**, `companyName` membantu pemula membedakan dua class.

### Konsep C: Properties Company Class

**Tiga properties utama:**

1. **companyName: string**
   - Nama perusahaan random dari Faker
   - Contoh: "King Group", "Smith Inc", "Tech Solutions"

2. **catchPhrase: string**
   - Slogan atau tagline perusahaan
   - Contoh: "Persistent directional function", "Organic radical synergy"

3. **location: { latitude, longitude }**
   - Koordinat fisik kantor perusahaan
   - Akan dipakai untuk menampilkan marker di Google Map
   - Sama persis dengan User location

### Konsep D: Inisialisasi Object Location (PENTING!)

**Ingat kembali masalah dari video sebelumnya:**

```typescript
// ❌ SALAH - Location belum diinisialisasi
constructor() {
  this.location.latitude = parseFloat(faker.address.latitude());
  // ERROR: Cannot read property 'latitude' of undefined
}
```

```typescript
// ✅ BENAR - Initialize object dulu
constructor() {
  this.location = {
    latitude: parseFloat(faker.address.latitude()),
    longitude: parseFloat(faker.address.longitude())
  };
}
```

**Kenapa harus begini?**
- Deklarasi `location: { ... }` HANYA memberi tahu TypeScript bentuk datanya
- TIDAK otomatis membuat object-nya
- Kita harus membuat object secara eksplisit di constructor

### Konsep E: parseFloat untuk Latitude/Longitude

**Masalah yang sama muncul lagi:**
- Faker mengembalikan string untuk latitude/longitude
- TypeScript mengharapkan number
- Harus dikonversi dengan `parseFloat()`

```typescript
// Tanpa parseFloat - ERROR
latitude: faker.address.latitude()  // string "−6.2088"

// Dengan parseFloat - BENAR
latitude: parseFloat(faker.address.latitude())  // number −6.2088
```

### Konsep F: Export dan Import Class

**Pattern yang sama dengan User:**

```typescript
// File: Company.ts
export class Company {
  // properties
  constructor() {
    // initialization
  }
}

// File: index.ts
import { Company } from './Company';  // Named import dengan {}
```

**Selalu gunakan:**
- Named export: `export class Company`
- Named import: `import { Company } from './Company'`
- Konsisten dengan konvensi TypeScript

## 4. Bedah Kode & Implementasi

### File Lengkap: Company.ts

```typescript
// Import Faker library
import faker from 'faker';

// Export class Company
export class Company {
  // Deklarasi properties
  companyName: string;
  catchPhrase: string;
  location: {
    latitude: number;
    longitude: number;
  };

  // Constructor untuk inisialisasi
  constructor() {
    // Generate nama company random
    this.companyName = faker.company.companyName();

    // Generate catch phrase random
    this.catchPhrase = faker.company.catchPhrase();

    // Initialize location object dengan latitude & longitude
    // PENTING: Buat object dulu, baru isi nilainya!
    this.location = {
      latitude: parseFloat(faker.address.latitude()),
      longitude: parseFloat(faker.address.longitude())
    };
  }
}
```

### Menggunakan Company di index.ts

```typescript
// Import class Company
import { Company } from './Company';

// Buat instance company baru
const company = new Company();

// Test output
console.log(company);

// Contoh output:
// Company {
//   companyName: 'King Group',
//   catchPhrase: 'Persistent directional function',
//   location: {
//     latitude: -6.2088,
//     longitude: 106.8456
//   }
// }
```

### Perbandingan User vs Company Implementation

```typescript
// USER CLASS
export class User {
  name: string;
  location: { latitude: number; longitude: number; };

  constructor() {
    this.name = faker.name.firstName();
    this.location = {
      latitude: parseFloat(faker.address.latitude()),
      longitude: parseFloat(faker.address.longitude())
    };
  }
}

// COMPANY CLASS
export class Company {
  companyName: string;       // Beda: lebih spesifik
  catchPhrase: string;       // Tambahan: tidak ada di User
  location: { latitude: number; longitude: number; };

  constructor() {
    this.companyName = faker.company.companyName();  // Beda API
    this.catchPhrase = faker.company.catchPhrase();  // Tambahan
    this.location = {
      latitude: parseFloat(faker.address.latitude()),
      longitude: parseFloat(faker.address.longitude())
    };
  }
}
```

### Testing Output di Browser Console

```typescript
// Setelah membuat instance
const user = new User();
const company = new Company();

console.log('User:', user);
console.log('Company:', company);

// Output di console browser:
//
// User: {
//   name: "John",
//   location: { latitude: -6.2088, longitude: 106.8456 }
// }
//
// Company: {
//   companyName: "King Group",
//   catchPhrase: "Persistent directional function",
//   location: { latitude: 40.7128, longitude: -74.0060 }
// }
```

## 5. Ringkasan Pola yang Dipelajari

```
PATTERN MEMBUAT CLASS DENGAN FAKER:

1. Buat file terpisah untuk class
   ↓
2. Import faker dari 'faker'
   ↓
3. Export class dengan properties
   ↓
4. Di constructor:
   - Generate data dengan faker
   - ParseFloat untuk koordinat
   - Initialize object location
   ↓
5. Import di index.ts
   ↓
6. Buat instance dan console.log
   ↓
7. Test di browser console
```

## Kesimpulan

1. **Pattern reuse** - Menerapkan pola yang sama dari User class ke Company class
2. **Naming consideration** - `companyName` vs `name` untuk differentiation
3. **Faker API** - Menggunakan module `company` untuk companyName dan catchPhrase
4. **Location initialization** - Selalu buat object dulu sebelum assign properties
5. **Type conversion** - ParseFloat wajib untuk latitude/longitude dari Faker
6. **Export/Import** - Konsisten gunakan named export/import dengan kurung kurawal

**Progress Project:** Sekarang kita punya dua class utama (User dan Company) yang siap digunakan untuk menampilkan data di Google Map di sesi berikutnya!

**Poin Utama:** Praktik membuat class dengan data random dari Faker adalah skill penting untuk testing dan development. Konsistensi pattern membuat kode lebih mudah di-maintain.
