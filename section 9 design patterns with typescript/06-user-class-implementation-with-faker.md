# Implementasi User Class dengan Faker - Part 1

## 1. Inti Pembahasan (TL;DR)
Di video ini kita mulai mengimplementasikan **User class** dengan properties yang akan di-generate secara random menggunakan **Faker library**. Kita mendefinisikan dua properties utama untuk User: **`name`** (string) dan **`location`** (object dengan `lat` dan `lng` sebagai numbers). Kita juga membuat **constructor** untuk menginisialisasi properties ini. Faker library di-install via npm dan di-import untuk generate data random, namun muncul **error declaration file** yang akan kita bahas di video berikutnya.

---

## 2. Visualisasi Konsep (User Class Structure)

### Diagram Struktur User Class

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    USER CLASS - STRUCTURE                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ╔═══════════════════════════════════════════════════════════════════╗  │
│  ║                    class User                                      ║  │
│  ╠═══════════════════════════════════════════════════════════════════╣  │
│  ║                                                                   ║  │
│  ║  PROPERTIES:                                                       ║  │
│  ║  ┌─────────────────────────────────────────────────────────────┐ ║  │
│  ║  │  name: string;                                              │ ║  │
│  ║  │  → Menyimpan nama user (dari faker.name.firstName())       │ ║  │
│  ║  │  → Contoh: "John", "Jane", "Mike"                          │ ║  │
│  ║  └─────────────────────────────────────────────────────────────┘ ║  │
│  ║                                                                   ║  │
│  ║  ┌─────────────────────────────────────────────────────────────┐ ║  │
│  ║  │  location: {                                                │ ║  │
│  ║  │    lat: number;  → Latitude  (contoh: 40.7128)             │ ║  │
│  ║  │    lng: number;  → Longitude (contoh: -74.0060)            │ ║  │
│  ║  │  }                                                          │ ║  │
│  ║  │  → Koordinat lokasi user di peta                           │ ║  │
│  ║  └─────────────────────────────────────────────────────────────┘ ║  │
│  ║                                                                   ║  │
│  ║  CONSTRUCTOR:                                                      ║  │
│  ║  ┌─────────────────────────────────────────────────────────────┐ ║  │
│  ║  │  constructor() {                                             │ ║  │
│  ║  │    // Initialize name dengan random name                    │ ║  │
│  ║  │    // Initialize location dengan random coordinates         │ ║  │
│  ║  │  }                                                          │ ║  │
│  ║  └─────────────────────────────────────────────────────────────┘ ║  │
│  ║                                                                   ║  │
│  ╚═══════════════════════════════════════════════════════════════════╝  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Tabel Properties User Class

| Property | Type | Description | Contoh Value |
|----------|------|-------------|--------------|
| **name** | `string` | Nama depan user (di-generate random) | `"John"`, `"Jane"`, `"Mike"` |
| **location** | `{ lat: number; lng: number; }` | Koordinat lokasi user | `{ lat: 40.7128, lng: -74.0060 }` |
| **location.lat** | `number` | Latitude - posisi utara/selatan | `40.7128` (New York) |
| **location.lng** | `number` | Longitude - posisi timur/barat | `-74.0060` (New York) |

### Diagram Alur Pembuatan User Object

```
┌─────────────────────────────────────────────────────────────────────────┐
│           ALUR MEMBUAT USER OBJECT DENGAN FAKER                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. DEFINISI PROPERTIES                                                 │
│     ┌──────────────────────────────────────────────────────────────┐   │
│     │  class User {                                               │   │
│     │    name: string;                                            │   │
│     │    location: { lat: number; lng: number; }                  │   │
│     │  }                                                          │   │
│     └──────────────────────────────────────────────────────────────┘   │
│                           │                                            │
│                           ▼                                            │
│  2. BUAT CONSTRUCTOR                                                     │
│     ┌──────────────────────────────────────────────────────────────┐   │
│     │  constructor() {                                             │   │
│     │    // Initialize properties di sini                          │   │
│     │  }                                                          │   │
│     └──────────────────────────────────────────────────────────────┘   │
│                           │                                            │
│                           ▼                                            │
│  3. IMPORT FAKER LIBRARY                                               │
│     ┌──────────────────────────────────────────────────────────────┐   │
│     │  import faker from 'faker';  // ← Warning akan muncul!      │   │
│     └──────────────────────────────────────────────────────────────┘   │
│                           │                                            │
│                           ▼                                            │
│  4. GUNAKAN FAKER DI CONSTRUCTOR                                        │
│     ┌──────────────────────────────────────────────────────────────┐   │
│     │  constructor() {                                             │   │
│     │    this.name = faker.name.firstName();  // "John"           │   │
│     │    this.location = {                                         │   │
│     │      lat: faker.address.latitude(),   // 40.7128            │   │
│     │      lng: faker.address.longitude()   // -74.0060           │   │
│     │    };                                                        │   │
│     │  }                                                          │   │
│     └──────────────────────────────────────────────────────────────┘   │
│                           │                                            │
│                           ▼                                            │
│  5. BUAT INSTANCE                                                       │
│     ┌──────────────────────────────────────────────────────────────┐   │
│     │  const user = new User();                                    │   │
│     │  console.log(user);                                          │   │
│     │  // Output:                                                  │   │
│     │  // User {                                                   │   │
│     │  //   name: "John",                                          │   │
│     │  //   location: { lat: 40.7128, lng: -74.0060 }              │   │
│     │  // }                                                        │   │
│     └──────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Tabel Faker Modules yang Digunakan

| Faker Module | Method | Return Type | Contoh Output | Penggunaan |
|--------------|--------|-------------|---------------|------------|
| **name** | `firstName()` | `string` | `"John"`, `"Jane"` | Generate nama depan untuk User |
| **address** | `latitude()` | `string` | `"40.7128"` | Generate koordinat latitude |
| **address** | `longitude()` | `string` | `"-74.0060"` | Generate koordinat longitude |
| **company** | `companyName()` | `string` | `"Acme Corp"` | (Nanti) Generate nama perusahaan |
| **company** | `catchPhrase()` | `string` | `"Business-focused"` | (Nanti) Generate slogan perusahaan |

---

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Mendefinisikan Properties User

**Konsep:**
Setiap User butuh data untuk direpresentasikan di map:
- **Nama:** Untuk identifikasi user
- **Location:** Koordinat untuk menempatkan marker di map

**Code:**
```typescript
export class User {
  // Property 1: Nama user
  name: string;

  // Property 2: Lokasi user (koordinat)
  location: {
    lat: number;  // Latitude - posisi utara/selatan
    lng: number;  // Longitude - posisi timur/barat
  };
}
```

**Penjelasan Detail:**

1. **`name: string;`**
   - Tipe data `string` untuk menyimpan nama
   - Akan diisi dengan nama random dari Faker
   - Contoh: "John", "Jane", "Mike", dll

2. **`location: { lat: number; lng: number; };`**
   - Object dengan dua properties
   - `lat` = Latitude (garis lintang)
     - Range: -90 sampai 90
     - Positif = Utara, Negatif = Selatan
   - `lng` = Longitude (garis bujur)
     - Range: -180 sampai 180
     - Positif = Timur, Negatif = Barat
   - Contoh: `{ lat: 40.7128, lng: -74.0060 }` (New York City)

### Langkah 2: Membuat Constructor

**Kenapa Butuh Constructor?**
- Properties perlu di-initialize sebelum dipakai
- Tidak bisa gunakan hardcoded value (kita mau random)
- Constructor adalah tempat yang tepat untuk generate data random

**Dua Cara Initialize Properties:**

**Cara 1: Inline Initialization (Hardcoded)**
```typescript
export class User {
  name: string = "John";  // ✅ Kalau nilai selalu sama
  age: number = 28;       // ✅ Kalau nilai hardcoded
}
```

**Cara 2: Constructor Initialization (Dynamic/Random)**
```typescript
export class User {
  name: string;
  location: { lat: number; lng: number; };

  constructor() {
    this.name = faker.name.firstName();  // ✅ Random value
    this.location = {
      lat: parseFloat(faker.address.latitude()),  // ✅ Random value
      lng: parseFloat(faker.address.longitude())
    };
  }
}
```

**Kenapa Kita Pakai Constructor?**
- Kita butuh data **random** setiap kali instance dibuat
- Tidak bisa gunakan hardcoded value
- Setiap User harus punya nama dan lokasi yang berbeda

### Langkah 3: Mengenal Faker Library

**Apa itu Faker?**
- Library untuk generate data dummy/random
- Sangat berguna untuk testing dan development
- Tidak perlu manual input data

**Dokumentasi Faker di NPM:**
1. Buka npmjs.com
2. Search "faker"
3. Lihat dokumentasi API

**Modules yang Tersedia:**

**Module: `name`**
```javascript
faker.name.firstName()   // "John"
faker.name.lastName()    // "Doe"
faker.name.fullName()    // "John Doe"
```

**Module: `address`**
```javascript
faker.address.zipCode()     // "12345"
faker.address.city()        // "New York"
faker.address.streetName()  // "Main Street"
faker.address.latitude()    // "40.7128"
faker.address.longitude()   // "-74.0060"
```

**Module: `company`**
```javascript
faker.company.companyName()   // "Acme Corp"
faker.company.catchPhrase()   // "Business-focused solution"
```

**Modules yang Kita Gunakan untuk Project:**
| Class | Module Faker | Methods yang Dipakai |
|-------|--------------|---------------------|
| **User** | `name`, `address` | `firstName()`, `latitude()`, `longitude()` |
| **Company** | `company`, `address` | `companyName()`, `catchPhrase()`, `latitude()`, `longitude()` |

### Langkah 4: Install Faker Library

**Step-by-Step Installation:**

**1. Stop Parcel Server:**
```bash
# Di terminal, tekan:
Ctrl + C
```

**Kenapa Stop?**
- Server sedang berjalan
- Perlu stop sebelum install package
- Parcel akan di-start lagi setelah install selesai

**2. Install Faker:**
```bash
npm install faker
```

**Output yang Diharapkan:**
```
added 32 packages, and audited 123 packages in 3s
```

**3. Start Parcel Lagi:**
```bash
npx parcel index.html
```

**Catatan Penting:**
- Di video, instruktur menggunakan `faker` (versi lama)
- Di panduan sebelumnya, kita sudah belajar pakai `@faker-js/faker` (versi baru)
- Import syntax akan berbeda sedikit

### Langkah 5: Import Faker di TypeScript

**Syntax Import (ES6/TypeScript):**
```typescript
import faker from 'faker';
```

**Penjelasan:**
- `import` = keyword untuk import module
- `faker` = nama variable yang kita buat untuk akses library
- `from 'faker'` = nama package di `node_modules`

**Analogi:**
```typescript
import namaVariable dari 'namaPackage';
```

**Lokasi File:**
```
node_modules/
└── faker/
    └── index.js  ← File yang di-import
```

**Import di User.ts:**
```typescript
// Di bagian atas file
import faker from 'faker';

export class User {
  name: string;
  location: { lat: number; lng: number; };
}
```

### Error yang Muncul: Declaration File Warning

**Error Message:**
```
Could not find a declaration file for module 'faker'.
```

**Apa Artinya?**
- TypeScript tidak bisa menemukan **type definitions** untuk Faker
- Faker adalah library JavaScript murni (bukan TypeScript)
- TypeScript butuh file `.d.ts` untuk mengerti types dari library JS

**Kenapa Ini Terjadi?**
```
┌────────────────────────────────────────────────────────────┐
│  TypeScript Library (dengan types)                          │
│  ├── source code (.ts)                                     │
│  ├── compiled code (.js)                                   │
│  └── type definitions (.d.ts) ← Types included            │
└────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────┐
│  JavaScript Library (tanpa types)                          │
│  ├── source code (.js)                                     │
│  └── ❌ type definitions (.d.ts) ← Missing!               │
└────────────────────────────────────────────────────────────┘
```

**Seberapa Sering Kita Lihat Error Ini?**
> "This is an error or a warning that you're going to see many, many, many times"

- Sering terjadi saat install JavaScript library
- Banyak library npm yang belum TypeScript-ready
- Ini adalah masalah umum di TypeScript development

---

## 4. Bedah Kode & Implementation

### File: src/User.ts (Sebelum Import Faker)

```typescript
export class User {
  name: string;
  location: {
    lat: number;
    lng: number;
  };
}
```

**Status:**
- ✅ Class didefinisikan
- ✅ Properties dideklarasikan
- ❌ Belum di-initialize (akan muncul warning)

### File: src/User.ts (Setelah Import Faker)

```typescript
import faker from 'faker';  // ← Warning muncul di sini!

export class User {
  name: string;
  location: {
    lat: number;
    lng: number;
  };
}
```

**Warning yang Muncul:**
```typescript
// ⚠️ Warning di bawah tulisan "faker"
Could not find a declaration file for module 'faker'.
```

### Complete Implementation (Preview Video Berikutnya)

```typescript
import faker from 'faker';

export class User {
  name: string;
  location: {
    lat: number;
    lng: number;
  };

  constructor() {
    this.name = faker.name.firstName();
    this.location = {
      lat: parseFloat(faker.address.latitude()),
      lng: parseFloat(faker.address.longitude())
    };
  }
}
```

### Struktur node_modules Setelah Install

```
node_modules/
├── faker/
│   ├── index.js           ← Main code
│   ├── package.json       ← Package metadata
│   ├── README.md          ← Documentation
│   └── lib/               └── Modules (name, address, company)
└── (other packages)
```

### Flow Data dari Faker ke User Object

```
┌─────────────────────────────────────────────────────────────────────────┐
│           DATA FLOW: FAKER → USER OBJECT                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. FAKER LIBRARY                                                       │
│     ┌──────────────────────────────────────────────────────────────┐   │
│     │  faker.name.firstName()                                      │   │
│     │    ↓                                                         │   │
│     │  Randomly selects from: ["John", "Jane", "Mike", ...]       │   │
│     │    ↓                                                         │   │
│     │  Returns: "John"                                             │   │
│     └──────────────────────────────────────────────────────────────┘   │
│                           │                                            │
│                           ▼                                            │
│  2. USER CONSTRUCTOR                                                    │
│     ┌──────────────────────────────────────────────────────────────┐   │
│     │  constructor() {                                             │   │
│     │    this.name = faker.name.firstName();                      │   │
│     │    // "John" disimpan ke this.name                          │   │
│     │  }                                                          │   │
│     └──────────────────────────────────────────────────────────────┘   │
│                           │                                            │
│                           ▼                                            │
│  3. USER INSTANCE                                                       │
│     ┌──────────────────────────────────────────────────────────────┐   │
│     │  const user = new User();                                    │   │
│     │  user.name === "John"  ← Data dari faker                    │   │
│     │  user.location.lat === 40.7128                               │   │
│     │  user.location.lng === -74.0060                              │   │
│     └──────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Testing Faker di Browser Console

**Test Code:**
```typescript
// Di User.ts
import faker from 'faker';

console.log(faker.name.firstName());
console.log(faker.address.latitude());
console.log(faker.address.longitude());
```

**Output yang Diharapkan di Console:**
```
John
40.7128
-74.0060
```

### Perbandingan: Manual vs Faker

**Tanpa Faker (Manual):**
```typescript
export class User {
  name: string = "John";  // ❌ Sama untuk semua user
  location: {
    lat: number = 40.7128;  // ❌ Sama untuk semua user
    lng: number = -74.0060
  };
}

// Hasil:
const user1 = new User();
const user2 = new User();
user1.name === user2.name  // true (tidak variatif!)
```

**Dengan Faker (Random):**
```typescript
export class User {
  name: string;
  location: { lat: number; lng: number; };

  constructor() {
    this.name = faker.name.firstName();  // ✅ Random setiap kali
    this.location = {
      lat: parseFloat(faker.address.latitude()),
      lng: parseFloat(faker.address.longitude())
    };
  }
}

// Hasil:
const user1 = new User();
const user2 = new User();
user1.name === user2.name  // false (kemungkinan besar berbeda!)
```

---

## Catatan Penting

🎯 **FOKUS VIDEO INI:**
- Mendefinisikan properties User class
- Membuat constructor untuk initialization
- Install dan import Faker library
- Menemukan error "declaration file not found"

📦 **FAKER LIBRARY:**
- Package untuk generate data random
- Modules: `name`, `address`, `company`
- Methods: `firstName()`, `latitude()`, `longitude()`

⚠️ **ERROR YANG MUNCUL:**
- **"Could not find a declaration file for module 'faker'"**
- Ini karena Faker adalah JavaScript library
- Tidak memiliki built-in TypeScript types
- Akan dibahas cara mengatasinya di video berikutnya

🔜 **LANGKAH BERIKUTNYA:**
- Memahami tentang type definitions
- Install `@types/faker` package
- Menghilangkan warning declaration file
- Mengimplementasikan constructor dengan Faker

💡 **KEY CONCEPT:**
- **Properties** = data yang disimpan dalam class
- **Constructor** = tempat initialize properties
- **Faker** = tool untuk generate random data

📝 **NAMING CONVENTION:**
- `lat` = Latitude (garis lintang)
- `lng` = Longitude (garis bujur)
- Digunakan untuk representasi lokasi di peta

🔄 **WORKFLOW:**
1. Define properties
2. Create constructor
3. Install library
4. Import library
5. Use library in constructor
6. Handle type definitions error (next video)

⚠️ **CATATAN PENTING:**
Video ini menggunakan Faker versi lama. Di production, gunakan `@faker-js/faker` seperti yang sudah dibahas di file panduan sebelumnya!
