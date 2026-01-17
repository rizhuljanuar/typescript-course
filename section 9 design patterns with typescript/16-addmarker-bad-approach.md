# Implementasi addMarker - Pendekatan yang Kurang Baik

## 1. Inti Pembahasan (TL;DR)

Video ini menunjukkan **pendekatan yang kurang baik** untuk menambah marker ke peta dengan membuat dua method terpisah: `addUserMarker()` dan `addCompanyMarker()`. Kita belajar membaca **Type Definition File** untuk memahami cara membuat Google Maps Marker dengan configuration object yang memiliki property `map` dan `position`. Video ini sengaja menunjukkan bad code untuk nanti di-refactor menggunakan **Interfaces**.

## 2. Visualisasi Konsep

### Pendekatan Bad Code - Dua Method Terpisah

```
┌─────────────────────────────────────────────────────────────────┐
│           BAD CODE - Dua Method Terpisah                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  class CustomMap {                                             │
│    private googleMap: google.maps.Map;                         │
│                                                                 │
│    // Method 1: Khusus untuk User                              │
│    addUserMarker(user: User): void {                           │
│      // Logic tambah marker user                               │
│    }                                                           │
│                                                                 │
│    // Method 2: Khusus untuk Company                           │
│    addCompanyMarker(company: Company): void {                  │
│      // Logic tambah marker company                            │
│    }                                                           │
│  }                                                             │
│                                                                 │
│  // PENGGUNAAN:                                                │
│  const map = new CustomMap('map');                             │
│  map.addUserMarker(user);       // Method khusus user          │
│  map.addCompanyMarker(company); // Method khusus company       │
│                                                                 │
│  ❌ MASALAH:                                                   │
│  - Code duplication (logic sama diulang)                       │
│  - Sulit ditambah tipe entity baru                             │
│  - Melanggar DRY principle                                     │
│  - Tidak scalable                                              │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│           BETER CODE (nanti dengan Interfaces)                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  class CustomMap {                                             │
│    private googleMap: google.maps.Map;                         │
│                                                                 │
│    // Satu method untuk semua tipe!                           │
│    addMarker(entity: User | Company): void {                   │
│      // Logic tambah marker yang bisa handle User ATAU Company │
│    }                                                           │
│  }                                                             │
│                                                                 │
│  // PENGGUNAAN:                                                │
│  const map = new CustomMap('map');                             │
│  map.addMarker(user);      // Method serbaguna!                │
│  map.addMarker(company);  // Method serbaguna!                 │
│                                                                 │
│  ✅ LEBIH BAIK:                                                 │
│  - Tidak ada code duplication                                  │
│  - Mudah ditambah tipe entity baru                             │
│  - Mengikuti DRY principle                                     │
│  - Scalable                                                    │
└─────────────────────────────────────────────────────────────────┘
```

### Struktur Google Maps Marker

```
┌─────────────────────────────────────────────────────────────────┐
│           MEMBUAT GOOGLE MAPS MARKER                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  // Marker membutuhkan 2 property penting:                     │
│                                                                 │
│  1. MAP - Map mana untuk menampilkan marker                   │
│  2. POSITION - Di mana marker harus ditempatkan                │
│                                                                 │
│  const marker = new google.maps.Marker({                       │
│    map: mapInstance,        // Map untuk menampilkan marker    │
│    position: {              // Koordinat marker                │
│      lat: -6.2088,          // Latitude                       │
│      lng: 106.8456          // Longitude                      │
│    }                                                         │
│  });                                                           │
│                                                                 │
│  Hasil: Marker muncul di peta! 📍                              │
└─────────────────────────────────────────────────────────────────┘
```

### Type Definition File sebagai Dokumentasi

```
┌─────────────────────────────────────────────────────────────────┐
│           CARA MEMBACA TYPE DEFINITION FILE                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. Cmd/Ctrl + Click pada "google.maps.Marker"                │
│     ↓                                                           │
│  2. Muncul file: node_modules/@types/google.maps/index.d.ts   │
│     ↓                                                           │
│  3. Cari class Marker:                                         │
│     ┌─────────────────────────────────────────┐                │
│     │ class Marker {                           │                │
│     │   constructor(options?: MarkerOptions)   │ ← Constructor  │
│     │   // ... other methods                   │                │
│     │ }                                         │                │
│     └─────────────────────────────────────────┘                │
│     ↓                                                           │
│  4. Cmd/Ctrl + Click pada "MarkerOptions"                      │
│     ↓                                                           │
│  5. Lihat interface MarkerOptions:                             │
│     ┌─────────────────────────────────────────┐                │
│     │ interface MarkerOptions {                │                │
│     │   map?: Map | null;           ← Property 1              │
│     │   position?: LatLng | LatLngLiteral;  ← Property 2      │
│     │   // ... banyak optional properties lain                │
│     │ }                                         │                │
│     └─────────────────────────────────────────┘                │
│     ↓                                                           │
│  6. Pahami:                                                    │
│     - map: Map untuk menampilkan marker                        │
│     - position: LatLng atau object {lat, lng}                  │
│     - Keduanya OPTIONAL (ada tanda ?)                          │
└─────────────────────────────────────────────────────────────────┘
```

### Dual Nature Class - Value dan Type

```
┌─────────────────────────────────────────────────────────────────┐
│           CLASS ADALAH VALUE DAN TYPE SEKALIGUS                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  // Sebagai VALUE (untuk membuat instance)                     │
│  const user = new User();  // User adalah constructor/nilai    │
│  const company = new Company(); // Company adalah constructor  │
│                                                                 │
│  // Sebagai TYPE (untuk type annotation)                       │
│  function processUser(user: User) { ... }      // User = type   │
│  function processCompany(c: Company) { ... } // Company = type │
│                                                                 │
│  // Di method:                                                  │
│  class CustomMap {                                             │
│    // User di sini adalah TYPE, bukan value                   │
│    addUserMarker(user: User) { ... }   // User = type annotation│
│  }                                                             │
│                                                                 │
│  Dual nature:                                                  │
│  1. VALUE: Constructor function untuk membuat object           │
│  2. TYPE: Type untuk annotation dan type checking              │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Bad Code - Dua Method Terpisah

**Kenapa disebut "Bad Code"?**

```typescript
class CustomMap {
  // Method khusus untuk User
  addUserMarker(user: User): void {
    new google.maps.Marker({
      map: this.googleMap,
      position: {
        lat: user.location.latitude,
        lng: user.location.longitude
      }
    });
  }

  // Method khusus untuk Company
  addCompanyMarker(company: Company): void {
    new google.maps.Marker({
      map: this.googleMap,
      position: {
        lat: company.location.latitude,
        lng: company.location.longitude
      }
    });
  }
}
```

**Masalah yang muncul:**
1. **Code Duplication** - Logic yang sama diulang dua kali
2. **Violating DRY** - Don't Repeat Yourself principle dilanggar
3. **Not Scalable** - Jika ada entity baru (misal: `Location`), harus buat method lagi
4. **Maintenance Burden** - Jika harus ubah logic marker, harus ubah di dua tempat

**Analogi:**
- Seperti membuat dua tombol terpisah untuk menyalakan lampu di ruangan yang sama
- Satu tombol untuk "User", satu tombol untuk "Company"
- Lebih baik satu tombol yang bisa menyalakan lampu untuk siapa saja

### Konsep B: Type Definition File sebagai Dokumentasi

**Langkah membaca Type Definition:**

**Step 1: Temukan Class**
```typescript
// Ketik: google.maps.Marker
// Cmd/Ctrl + Click pada "Marker"
```

**Step 2: Lihat Constructor**
```typescript
// Di file index.d.ts, cari:
class Marker {
  constructor(options?: MarkerOptions);
  //        ^^^^^^ Parameter options dengan tipe MarkerOptions
}
```

**Step 3: Pahami Interface MarkerOptions**
```typescript
interface MarkerOptions {
  map?: Map | null;                    // Property 1: Map
  position?: LatLng | LatLngLiteral;   // Property 2: Position
  title?: string;                      // Property 3: Title tooltip
  // ... banyak optional properties lain
}
```

**Step 4: Pahami LatLng vs LatLngLiteral**
```typescript
// LatLng (instance dari class)
const position1 = new google.maps.LatLng(-6.2088, 106.8456);

// LatLngLiteral (plain object)
const position2 = { lat: -6.2088, lng: 106.8456 };

// Keduanya bisa digunakan untuk position!
```

**Manfaat Membaca Type Definition:**
- Tidak perlu cari dokumentasi di web
- Lebih cepat dari searching Stack Overflow
- Mendapatkan informasi yang akurat
- Melihat semua available options sekaligus

### Konsep C: Marker Options - Map Property

**Kenapa perlu map property?**

```typescript
const marker = new google.maps.Marker({
  map: this.googleMap,  // ← Map untuk menampilkan marker
  position: { lat: -6.2088, lng: 106.8456 }
});
```

**Penjelasan:**
- Satu halaman bisa memiliki **multiple maps**
- Setiap marker harus ditentukan map mana yang akan menampilkannya
- Tanpa `map` property, marker dibuat tapi tidak ditampilkan di mana pun

**Contoh Multiple Maps:**
```typescript
const map1 = new google.maps.Map(document.getElementById('map1'), ...);
const map2 = new google.maps.Map(document.getElementById('map2'), ...);

// Marker untuk map1
const marker1 = new google.maps.Marker({
  map: map1,  // Tampilkan di map1
  position: { lat: 0, lng: 0 }
});

// Marker untuk map2
const marker2 = new google.maps.Marker({
  map: map2,  // Tampilkan di map2
  position: { lat: 10, lng: 10 }
});
```

### Konsep D: Marker Options - Position Property

**Dua cara menentukan position:**

**Cara 1: LatLng Instance**
```typescript
const position = new google.maps.LatLng(-6.2088, 106.8456);

const marker = new google.maps.Marker({
  map: this.googleMap,
  position: position  // LatLng instance
});
```

**Cara 2: LatLngLiteral (Plain Object) - LEBIH SEDERHANA**
```typescript
const marker = new google.maps.Marker({
  map: this.googleMap,
  position: {        // LatLngLiteral
    lat: -6.2088,
    lng: 106.8456
  }
});
```

**Yang kita gunakan:**
```typescript
// Mengambil dari User object
position: {
  lat: user.location.latitude,   // Dari User
  lng: user.location.longitude
}
```

### Konsep E: Dual Nature of Classes

**Class sebagai Value:**
```typescript
// Class sebagai constructor (value)
const user = new User();
//      ^^^^
//      User adalah value (constructor function)

const company = new Company();
//      ^^^^^^^
//      Company adalah value (constructor function)
```

**Class sebagai Type:**
```typescript
// Class sebagai type annotation
function processUser(user: User) {
  //                   ^^^^
  //                   User adalah type
}

class CustomMap {
  addUserMarker(user: User) {
    //                ^^^^
    //                User adalah type annotation
  }
}
```

**Ini terjadi karena:**
- TypeScript class = constructor function + type definition
- Bisa digunakan sebagai keduanya
- Dikenal sebagai "dual nature"

**Contoh lain dengan dual nature:**
```typescript
// Enum juga punya dual nature
enum Color { Red, Blue }

// Sebagai value
const favorite = Color.Red;

// Sebagai type
function paint(color: Color) { ... }
```

### Konsep F: Random Location - Kadang Tidak Terlihat

**Kenapa kadang marker tidak muncul?**

```typescript
// User dan Company location RANDOM
constructor() {
  this.location = {
    latitude: parseFloat(faker.address.latitude()),
    longitude: parseFloat(faker.address.longitude())
  };
}
```

**Masalah yang mungkin terjadi:**
1. **Latitude/Longitude di luar range** yang wajar
2. **Marker di tengah laut** (tidak ada daratan di koordinat tersebut)
3. **Zoom level terlalu kecil** sehingga marker tidak kelihatan

**Solusi sementara:**
- Refresh halaman untuk generate location baru
- Nanti akan di-improve dengan proper bounds

**Fakta tentang Faker coordinates:**
- Kadang menghasilkan koordinat yang valid
- Kadang menghasilkan koordinat di tengah samudra
- Ini tergantung "randomness" dari Faker

## 4. Bedah Kode & Implementasi

### File: CustomMap.ts (Bad Approach)

```typescript
/// <reference types="@types/google.maps" />

import { User } from './User';      // Import User class
import { Company } from './Company'; // Import Company class

export class CustomMap {
  private googleMap: google.maps.Map;

  constructor(divId: string) {
    this.googleMap = new google.maps.Map(
      document.getElementById(divId),
      {
        zoom: 1,
        center: {
          lat: 0,
          lng: 0
        }
      }
    );
  }

  // ❌ BAD CODE: Method khusus untuk User
  addUserMarker(user: User): void {
    // Buat marker baru
    new google.maps.Marker({
      // Map untuk menampilkan marker
      map: this.googleMap,

      // Position dari user location
      position: {
        lat: user.location.latitude,
        lng: user.location.longitude
      }
    });
  }

  // ❌ BAD CODE: Method khusus untuk Company
  addCompanyMarker(company: Company): void {
    // Buat marker baru
    new google.maps.Marker({
      // Map untuk menampilkan marker
      map: this.googleMap,

      // Position dari company location
      position: {
        lat: company.location.latitude,
        lng: company.location.longitude
      }
    });
  }
}
```

### File: index.ts

```typescript
/// <reference types="@types/google.maps" />

import { User } from './User';
import { Company } from './Company';
import { CustomMap } from './CustomMap';

// Buat instance User dan Company
const user = new User();
const company = new Company();

console.log('User:', user);
console.log('Company:', company);

// Buat instance CustomMap
const map = new CustomMap('map');

// Tambahkan marker untuk user
map.addUserMarker(user);

// Nanti: map.addCompanyMarker(company);
```

## 5. Ringkasan Masalah Bad Code

| Aspect | Bad Code (Dua Method) | Good Code (Satu Method) |
|--------|----------------------|-------------------------|
| **Jumlah Method** | 2 methods (addUserMarker, addCompanyMarker) | 1 method (addMarker) |
| **Code Duplication** | YA - logic sama diulang | TIDAK |
| **Scalability** | Sulit tambah entity baru | Mudah tambah entity |
| **Maintenance** | Harus update di 2 tempat | Cukup update 1 tempat |
| **DRY Principle** | Dilanggar | Diikuti |

## 6. Alur Refactoring (Preview)

```
BAD CODE (Sekarang):
  addUserMarker(user: User)
  addCompanyMarker(company: Company)
           ↓
         REFACTOR
           ↓
GOOD CODE (Nanti):
  addMarker(entity: User | Company)
          ↑
    Menggunakan Interface untuk
    mengabstraksi common properties
```

## Kesimpulan

1. **Bad Code ditampilkan sengaja** untuk memahami code smell dan refactor
2. **Dua method terpisah** menyebabkan code duplication dan tidak scalable
3. **Type Definition File** adalah dokumentasi terbaik untuk memahami API
4. **Marker membutuhkan map dan position** untuk ditampilkan di peta
5. **Dual nature class** - bisa sebagai value (constructor) dan type (annotation)
6. **Random location** kadang menghasilkan koordinat yang tidak terlihat di peta

**Poin Utama:** Video ini menunjukkan **anti-pattern** untuk dipelajari. Pendekatan dua method terpisah adalah **code smell** yang akan di-refactor di video berikutnya menggunakan **Interfaces** untuk membuat satu method serbaguna yang bisa menangani User dan Company (dan entity lain di masa depan).

**Progress Project:** Marker berhasil ditampilkan di peta menggunakan `addUserMarker()`. Namun, code saat ini mengalami duplication dan perlu di-refactor. Di video berikutnya, kita akan belajar **Interfaces** untuk memperbaiki design ini!
