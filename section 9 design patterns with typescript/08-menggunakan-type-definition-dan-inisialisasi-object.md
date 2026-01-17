# Menggunakan Type Definition File & Inisialisasi Object

## 1. Inti Pembahasan (TL;DR)

Video ini menjelaskan bagaimana **Type Definition File** bisa digunakan sebagai dokumentasi interaktif, bagaimana cara mengaksesnya dengan shortcut keyboard, dan cara yang benar untuk **menginisialisasi object** di dalam class. Kita juga belajar mengatasi masalah ketika tipe data dari library JavaScript (seperti Faker) tidak sesuai dengan yang kita harapkan (string vs number).

## 2. Visualisasi Konsep

### Type Definition File sebagai Dokumentasi Interaktif

```
┌─────────────────────────────────────────────────────────────┐
│              TYPE DEFINITION FILE (.d.ts)                   │
│                  (index.d.ts dari @types/faker)             │
├─────────────────────────────────────────────────────────────┤
│  export interface Faker {                                   │
│    name: NameModule;      // ← Dokumentasi: ada module name │
│    address: AddressModule; // ← Dokumentasi: ada module     │
│                            //   address dengan latitude/    │
│                            //   longitude                   │
│  }                                                          │
│                                                             │
│  export interface AddressModule {                           │
│    latitude(): string;  // ← INFORMASI PENTING: return     │
│    longitude(): string; //     string, bukan number!        │
│  }                                                          │
└─────────────────────────────────────────────────────────────┘
           ▲
           │
           │ Cmd/Ctrl + Click (Shortcut)
           │
           │
┌──────────┴──────────────────────────────────────────────────┐
│              KODE TYPESCRIPT KITA                           │
│  import faker from 'faker';                                 │
│                                                             │
│  // Bisa klik faker → langsung ke dokumentasi!             │
│  const lat = faker.address.latitude();                     │
└─────────────────────────────────────────────────────────────┘
```

### Masalah Inisialisasi Object yang SANGAT PENTING

```
❌ SALAH - Object belum diinisialisasi!
┌─────────────────────────────────────────────────────────────┐
│  class User {                                               │
│    location: {                                              │
│      latitude: number;  // ← Ini hanya DEKLARASI tipe!      │
│      longitude: number; //   BUKAN inisialisasi object!     │
│    };                                                       │
│                                                             │
│    constructor() {                                          │
│      // ❌ ERROR: Cannot read property 'latitude' of        │
│      //          undefined                                  │
│      this.location.latitude = faker.address.latitude();     │
│    }                                                        │
│  }                                                          │
└─────────────────────────────────────────────────────────────┘
Penjelasan: location masih undefined, belum ada object-nya!


✅ BENAR - Object diinisialisasi dulu!
┌─────────────────────────────────────────────────────────────┐
│  class User {                                               │
│    location: {                                              │
│      latitude: number;                                      │
│      longitude: number;                                     │
│    };                                                       │
│                                                             │
│    constructor() {                                          │
│      // ✅ Buat object dulu, baru isi nilainya              │
│      this.location = {                                      │
│        latitude: parseFloat(faker.address.latitude()),      │
│        longitude: parseFloat(faker.address.longitude())     │
│      };                                                     │
│    }                                                        │
│  }                                                          │
└─────────────────────────────────────────────────────────────┘
```

### Perbandingan Tipe Data: Ekspektasi vs Realita

| Property | Ekspektasi Logis | Faker Return Value | Solusi |
|----------|------------------|-------------------|--------|
| `latitude` | `number` (misal: -6.2088) | `string` (misal: "-6.2088") | `parseFloat()` |
| `longitude` | `number` (misal: 106.8456) | `string` (misal: "106.8456") | `parseFloat()` |
| `firstName` | `string` | `string` | Tidak perlu konversi |

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Type Definition File sebagai Dokumentasi

**Keuntungan besar Type Definition File:**
- Bisa diakses langsung dari kode dengan shortcut keyboard
- Mac: `Cmd + Click` pada nama library (faker)
- Windows: `Ctrl + Click` pada nama library (faker)

**Apa yang ada di dalam Type Definition File?**
- File berekstensi `.d.ts` (contoh: `index.d.ts`)
- Berisi **HANYA deklarasi tipe**, bukan implementasi fungsi
- Menjelaskan semua fungsi, object, class yang tersedia
- Menunjukkan tipe parameter dan return value

**Cara menggunakan sebagai dokumentasi:**
1. Buka file type definition dengan Cmd/Ctrl + Click
2. Cari module yang diinginkan (misal: `address`, `name`)
3. Lihat fungsi apa saja yang tersedia
4. Cek tipe parameter dan return value

### Konsep B: Informasi Lebih dari Type Definition File

Kadang-kadang Type Definition File memberikan **informasi LEBIH lengkap** daripada dokumentasi resmi!

Contoh dari video:
- Dokumentasi resmi Faker: Tidak menampilkan parameter `gender` untuk `firstName()`
- Type Definition File: **MENAMPILKAN** bahwa `firstName()` bisa menerima parameter `gender`

Ini keuntungan besar karena TypeScript secara eksplisit mendefinisikan semua kemungkinan penggunaan fungsi.

### Konsep C: Masalah CRITICAL - Deklarasi vs Inisialisasi

**PENTING - Ini yang sering membuat pemula bingung:**

```typescript
class User {
  location: {
    latitude: number;
    longitude: number;
  };

  constructor() {
    // ❌ INI SALAH!
    // Deklarasi di atas HANYA mengatakan ke TypeScript:
    // "Location akan ada dan bentuknya seperti ini"
    // TAPI tidak membuat object-nya!
  }
}
```

**Analogi Sederhana:**
- Deklarasi tipe = Membuat blueprint rumah
- Inisialisasi object = Membangun rumah sesungguhnya

Deklarasi TIDAK otomatis membuat object!

### Konsep D: Masalah Tipe Data - String vs Number

**Masalah yang muncul:**
- Faker mengembalikan `latitude` dan `longitude` sebagai **STRING**
- Kita mendefinisikan tipe sebagai **NUMBER**
- TypeScript akan menolak: *"Type string is not assignable to type number"*

**Ini oversight dari pembuat Faker:**
- Secara logis, latitude/longitude seharusnya number
- Tapi Faker mengembalikannya sebagai string
- Kita harus melakukan konversi manual

### Konsep E: Konversi String ke Number dengan parseFloat

**JavaScript function: `parseFloat()`**
- Fungsi bawaan JavaScript
- Mengubah string menjadi number dengan desimal
- Contoh: `parseFloat("-6.2088")` → `-6.2088` (number)

**Kenapa parseFloat, bukan parseInt?**
- `latitude` dan `longitude` memiliki nilai desimal
- `parseInt` hanya mengambil bilangan bulat
- `parseFloat` mempertahankan nilai desimal

## 4. Bedah Kode & Error

### Error 1: Mengakses Property Object yang Belum Diinisialisasi

```typescript
class User {
  name: string;
  location: {
    latitude: number;
    longitude: number;
  };

  constructor() {
    // Generate name
    this.name = faker.name.firstName();

    // ❌ ERROR: Cannot read property 'latitude' of undefined
    this.location.latitude = parseFloat(faker.address.latitude());
    this.location.longitude = parseFloat(faker.address.longitude());
  }
}
```

**Penjelasan Error:**
- `this.location` masih `undefined`
- Kita hanya mendeklarasikan bentuk object `location`
- Tapi belum membuat object-nya dengan `= {}`

**Solusi:**
```typescript
constructor() {
  // Generate name
  this.name = faker.name.firstName();

  // ✅ Buat object dulu, baru isi nilainya
  this.location = {
    latitude: parseFloat(faker.address.latitude()),
    longitude: parseFloat(faker.address.longitude())
  };
}
```

### Error 2: Type Mismatch - String vs Number

```typescript
constructor() {
  this.location = {
    // ❌ ERROR: Type 'string' is not assignable to type 'number'
    latitude: faker.address.latitude(),    // return string
    longitude: faker.address.longitude()   // return string
  };
}
```

**Penjelasan Error:**
- Faker mengembalikan string: `"-6.2088"`, `"106.8456"`
- TypeScript tahu kita mendefinisikan sebagai `number`
- TypeScript menolak assignment string ke number

**Solusi dengan parseFloat:**
```typescript
constructor() {
  this.location = {
    // ✅ Konversi string ke number
    latitude: parseFloat(faker.address.latitude()),
    longitude: parseFloat(faker.address.longitude())
  };
}
```

### Kode Lengkap yang Benar

```typescript
import faker from 'faker';

class User {
  name: string;
  location: {
    latitude: number;
    longitude: number;
  };

  constructor() {
    // Generate random name
    this.name = faker.name.firstName();

    // Initialize location object with proper type conversion
    this.location = {
      latitude: parseFloat(faker.address.latitude()),
      longitude: parseFloat(faker.address.longitude())
    };
  }
}

// Membuat instance user baru
const user = new User();
console.log(user);      // User dengan name, latitude, longitude random
console.log(user.name); // String: nama random
console.log(user.location.latitude);   // Number: latitude random
console.log(user.location.longitude);  // Number: longitude random
```

### Mengakses Type Definition File

```typescript
import faker from 'faker';

// Cara 1: Lihat dokumentasi interaktif
// Mac: Tekan Cmd, lalu klik pada 'faker'
// Windows: Tekan Ctrl, lalu klik pada 'faker'
// Anda akan diarahkan ke file index.d.ts

// Cara 2: Cari fungsi yang diinginkan
// Di dalam file .d.ts, cari module 'address'
// Lihat fungsi latitude() dan longitude()
// Perhatikan return type-nya: string, bukan number!
```

## 5. Ringkasan Alur Kerja

```
1. Import library JavaScript
   ↓
2. Akses Type Definition File (Cmd/Ctrl + Click)
   ↓
3. Cari fungsi yang dibutuhkan di dalam .d.ts
   ↓
4. Perhatikan tipe parameter dan return value
   ↓
5. Jika tipe tidak sesuai, lakukan konversi
   ↓
6. Inisialisasi object dengan benar di constructor
   ↓
7. ParseFloat untuk konversi string ke number
```

## Kesimpulan

1. **Type Definition File** adalah dokumentasi interaktif yang bisa diakses dengan Cmd/Ctrl + Click
2. Type Definition File sering memberikan informasi LEBIH lengkap daripada dokumentasi resmi
3. **CRITICAL:** Deklarasi tipe ≠ Inisialisasi object. Harus buat object secara eksplisit!
4. Ketika tipe data dari library tidak sesuai, lakukan konversi (misal: `parseFloat()` untuk string ke number)
5. Selalu periksa return type di Type Definition File sebelum menggunakan fungsi dari library JavaScript

**Poin Utama:** TypeScript membantu kita menemukan ketidakcocokan tipe data yang mungkin terlewatkan jika menggunakan JavaScript biasa!
