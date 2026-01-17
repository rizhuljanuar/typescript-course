# Implementasi addCompanyMarker dan Identifikasi Masalah Duplication

## 1. Inti Pembahasan (TL;DR)

Video ini menyelesaikan implementasi `addCompanyMarker()` yang sekarang membuat **kedua marker** (User dan Company) berhasil muncul di peta. Namun, setelah melihat kedua method berdampingan, menjadi jelas bahwa ada **code duplication yang parah** - kedua method memiliki logic yang hampir identik, hanya berbeda di tipe parameter (User vs Company). Ini menandakan kebutuhan untuk **refactor** menggunakan **Interfaces**.

## 2. Visualisasi Konsep

### Code Duplication yang Jelas

```
┌─────────────────────────────────────────────────────────────────┐
│           MASALAH: CODE DUPLICATION                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  addUserMarker(user: User): void {                              │
│    new google.maps.Marker({                                    │
│      map: this.googleMap,                                      │
│      position: {                                               │
│        lat: user.location.latitude,     ← SAMA                │
│        lng: user.location.longitude     ← SAMA                │
│      }                                                         │
│    });                                                         │
│  }                                                             │
│                                                                 │
│  addCompanyMarker(company: Company): void {                    │
│    new google.maps.Marker({                                    │
│      map: this.googleMap,                                      │
│      position: {                                               │
│        lat: company.location.latitude,  ← SAMA HANYA BEDA     │
│        lng: company.location.longitude  ← NAMA PARAMETER!      │
│      }                                                         │
│    });                                                         │
│  }                                                             │
│                                                                 │
│  ❌ MASALAH BESAR:                                             │
│  - Logic 100% sama                                             │
│  - Hanya beda: user vs company                                 │
│  - Duplication melanggar DRY principle                         │
│  - Maintenance nightmare                                       │
└─────────────────────────────────────────────────────────────────┘
```

### Need for Interface - Common Pattern

```
┌─────────────────────────────────────────────────────────────────┐
│           PERSPEKTIF: APA YANG KITA INGINKAN                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Sekarang:                                                      │
│  - Method terpisah untuk User                                   │
│  - Method terpisah untuk Company                                │
│  - Jika ada entity baru (Location, Product, dll)               │
│    → Harus buat method lagi!                                   │
│                                                                 │
│  Yang Kita Inginkan:                                            │
│  - SATU method untuk SEMUA yang punya location                 │
│  - Parameter flexible: bisa User, Company, dll                  │
│  - Syarat: harus punya latitude dan longitude                  │
│                                                                 │
│  ↓ Interface akan solve ini!                                   │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│           SOLUTION: INTERFACE (NANTI)                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  interface Mappable {  ← Interface untuk yang punya location    │
│    location: {                                                 │
│      latitude: number;                                         │
│      longitude: number;                                        │
│    };                                                          │
│  }                                                             │
│                                                                 │
│  addMarker(mappable: Mappable): void {                          │
│    new google.maps.Marker({                                    │
│      map: this.googleMap,                                      │
│      position: {                                               │
│        lat: mappable.location.latitude,  ← Bisa User ATAU      │
│        lng: mappable.location.longitude  ← Company!            │
│      }                                                         │
│    });                                                         │
│  }                                                             │
│                                                                 │
│  ✅ Hasil:                                                     │
│  - SATU method untuk semua                                     │
│  - Tidak ada duplication                                       │
│  - Mudah tambah entity baru                                    │
└─────────────────────────────────────────────────────────────────┘
```

### Common Structure Antara User dan Company

```
┌─────────────────────────────────────────────────────────────────┐
│           PERSAMAAN USER DAN COMPANY                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────┐  ┌─────────────────────────┐ │
│  │ class User                  │  │ class Company            │ │
│  ├─────────────────────────────┤  ├─────────────────────────┤ │
│  │ name: string;               │  │ companyName: string;     │ │
│  │ location: {                 │  │ catchPhrase: string;     │ │
│  │   latitude: number;  ← SAMA │  │ location: {              │ │
│  │   longitude: number; ← SAMA │  │   latitude: number; ← ID │
│  │ }                          │  │   longitude: number;← TIK │
│  │ }                          │  │ }                         │ │
│  └─────────────────────────────┘  └─────────────────────────┘ │
│           │                                      │             │
│           └──────────────┬───────────────────────┘             │
│                          │                                     │
│                          ▼                                     │
│              KEDUANYA PUNYA:                                   │
│              location.latitude  → number                       │
│              location.longitude → number                       │
│                                                                 │
│              INILAH COMMON PATTERN YANG AKAN                 │
│              DIEKSTRAK MENJADI INTERFACE!                     │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Implementasi addCompanyMarker

**Code lengkap untuk addCompanyMarker:**

```typescript
addCompanyMarker(company: Company): void {
  new google.maps.Marker({
    map: this.googleMap,
    position: {
      lat: company.location.latitude,
      lng: company.location.longitude
    }
  });
}
```

**Perbandingan addUserMarker vs addCompanyMarker:**

```typescript
// addUserMarker
position: {
  lat: user.location.latitude,      // ← user
  lng: user.location.longitude
}

// addCompanyMarker
position: {
  lat: company.location.latitude,   // ← company
  lng: company.location.longitude
}
```

**Satu-satunya perbedaan:**
- `user` vs `company`
- Logic lainnya 100% sama!

### Konsep B: Melihat Duplication Berdampingan

**Saat kedua method diletakkan berdampingan:**

```typescript
class CustomMap {
  // Method 1
  addUserMarker(user: User): void {
    new google.maps.Marker({
      map: this.googleMap,
      position: {
        lat: user.location.latitude,
        lng: user.location.longitude
      }
    });
  }

  // Method 2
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

**Yang menjadi jelas:**
1. Kode yang sama ditulis dua kali
2. Hanya parameter yang berbeda
3. Ini adalah code smell yang jelas
4. Melanggar DRY (Don't Repeat Yourself) principle

### Konsep C: DRY Principle

**Apa itu DRY?**
- **D**on't **R**epeat **Y**ourself
- Prinsip yang mengatakan: setiap logic harus punya single source of truth
- Duplication adalah source of bugs dan maintenance burden

**Konsekuensi melanggar DRY:**

**Sekarang:**
```typescript
// Logic marker ditulis 2 kali
addUserMarker(user: User) { ... }      // Kopi 1
addCompanyMarker(company: Company) { ... } // Kopi 2
```

**Jika harus ubah logic marker:**
```typescript
// Harus ubah di 2 tempat!
addUserMarker(user: User) {
  // Ubah di sini juga
  new google.maps.Marker({
    map: this.googleMap,
    position: { ... },
    animation: google.maps.Animation.DROP  // Fitur baru!
  });
}

addCompanyMarker(company: Company) {
  // Dan juga di sini!
  new google.maps.Marker({
    map: this.googleMap,
    position: { ... },
    animation: google.maps.Animation.DROP  // Duplication!
  });
}
```

**Risiko:**
- Lupa update salah satu → inkonsistensi
- Bug di satu harus diperbaiki di dua tempat
- Semakin banyak method → semakin besar risiko

### Konsep D: Ideal Solution - One Method to Rule Them All

**Apa yang kita inginkan:**

```typescript
// SEKARANG (Bad):
map.addUserMarker(user);
map.addCompanyMarker(company);

// YANG DIINGINKAN (Good):
map.addMarker(user);      // Bisa User
map.addMarker(company);   // Bisa Company
map.addMarker(somethingElse); // Bisa apa saja yang punya location!
```

**Syarat untuk parameter method:**
- Harus punya property `location`
- `location` harus punya `latitude` dan `longitude`
- Tidak peduli tipe class-nya (User, Company, dll)

**Inilah yang akan diselesaikan dengan Interface!**

### Konsep E: Common Pattern Recognition

**Mengenali pola yang sama:**

```typescript
// User punya:
user.location.latitude
user.location.longitude

// Company punya:
company.location.latitude
company.location.longitude
```

**Pola:**
- Kedua class punya struktur location yang sama
- Keduanya punya latitude dan longitude
- Ini adalah **common pattern** yang bisa di-abstrasikan

**Abstraction:**
```typescript
// Abstraksi: "Something with location"
interface SomethingWithLocation {
  location: {
    latitude: number;
    longitude: number;
  };
}

// Sekarang method bisa menerima:
addMarker(entity: SomethingWithLocation) {
  // Bisa User, Company, atau apa saja
  // yang punya struktur ini!
}
```

### Konsep F: Testing - Kedua Marker Muncul

**Setelah implementasi:**

```typescript
// index.ts
const user = new User();
const company = new Company();

const map = new CustomMap('map');

map.addUserMarker(user);        // Marker user
map.addCompanyMarker(company);  // Marker company
```

**Hasil di Browser:**
- Dua marker muncul di peta
- Satu untuk User (random location)
- Satu untuk Company (random location)
- Location berbeda setiap refresh (karena random)

**Perilaku Random Location:**
```typescript
// Kadang:
// - User marker di daratan, Company di lautan
// - Keduanya di daratan
// - Keduanya di lautan (tidak terlihat)
// - Terlalu jauh untuk dilihat di zoom level 1
```

**Ini normal!** Karena Faker menghasilkan koordinat random.

## 4. Bedah Kode & Implementasi

### File Lengkap: CustomMap.ts (Bad Code)

```typescript
/// <reference types="@types/google.maps" />

import { User } from './User';
import { Company } from './Company';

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

  // ❌ BAD CODE: Duplication 1
  addUserMarker(user: User): void {
    new google.maps.Marker({
      map: this.googleMap,
      position: {
        lat: user.location.latitude,
        lng: user.location.longitude
      }
    });
  }

  // ❌ BAD CODE: Duplication 2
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

### File: index.ts

```typescript
/// <reference types="@types/google.maps" />

import { User } from './User';
import { Company } from './Company';
import { CustomMap } from './CustomMap';

// Create instances
const user = new User();
const company = new Company();

console.log('User:', user);
console.log('Company:', company);

// Create map
const map = new CustomMap('map');

// Add both markers
map.addUserMarker(user);
map.addCompanyMarker(company);

// Result: Dua marker muncul di peta!
```

## 5. Ringkasan Masalah

| Aspect | Current State (Bad) | Desired State (Good) |
|--------|---------------------|----------------------|
| **Jumlah Method** | 2 methods (addUserMarker, addCompanyMarker) | 1 method (addMarker) |
| **Code Duplication** | 100% logic sama | 0% duplication |
| **Scalability** | Setiap entity baru butuh method baru | Satu method untuk semua |
| **Maintenance** | Update logic = update 2 tempat | Update logic = update 1 tempat |
| **DRY Principle** | ❌ Dilanggar | ✅ Diikuti |

## 6. Checklist Identifikasi Code Smell

✅ **Ceklist untuk mengenali duplication:**

- [x] Dua atau lebih method dengan logic hampir sama
- [x] Hanya berbeda di tipe parameter (User vs Company)
- [x] Jika harus ubah logic, harus update di multiple tempat
- [x] Menambah entity baru memerlukan method baru
- [x] Ada common pattern yang bisa di-abstrasikan

**Jika semua checklist tercentang → TIME TO REFACTOR!**

## 7. Alur Menuju Interface

```
STEP 1: Identifikasi Masalah (VIDEO INI - SELESAI)
  - Lihat duplication antara addUserMarker dan addCompanyMarker
  - Sadari bahwa ini melanggar DRY principle

STEP 2: Analisis Common Pattern (VIDEO INI - SELESAI)
  - User dan Company punya location dengan struktur sama
  - Keduanya punya latitude dan longitude

STEP 3: Ekstrak Interface (VIDEO BERIKUTNYA)
  - Buat interface untuk meng-abstrasikan common pattern
  - Beri nama: Mappable

STEP 4: Implementasi Satu Method (VIDEO BERIKUTNYA)
  - Gabungkan dua method menjadi satu: addMarker()
  - Parameter bertipe interface yang baru dibuat

STEP 5: Clean Up (VIDEO BERIKUTNYA)
  - Hapus dua method lama
  - Test kode baru
```

## Kesimpulan

1. **addCompanyMarker()** berhasil diimplementasikan dengan logic sama seperti `addUserMarker()`
2. **Kedua marker** (User dan Company) berhasil muncul di peta
3. **Code duplication** menjadi sangat jelas saat kedua method berdampingan
4. **DRY principle** dilanggar - logic sama ditulis dua kali
5. **Scalability issue** - setiap entity baru akan butuh method baru
6. **Perlu refactor** menggunakan **Interface** untuk mengabstraksi common pattern

**Poin Utama:** Video ini menunjukkan **problem statement** yang jelas. Sekarang kita punya dua method yang berfungsi tapi mengalami duplication parah. Ini adalah **setup sempurna** untuk mempelajari **Interfaces** di video berikutnya - bagaimana meng-abstrasikan common pattern menjadi satu method serbaguna yang bisa menangani User, Company, dan entity lain yang punya location!

**Progress Project:** Aplikasi berfungsi dengan dua marker yang muncul di peta. Namun, code quality jelek karena duplication. Saatnya untuk belajar **Interfaces** dan melakukan **refactoring** untuk menghilangkan duplication dan membuat code lebih maintainable!
