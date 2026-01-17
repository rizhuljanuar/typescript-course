# Union Type Approach dan Masalah Skalabilitas

## 1. Inti Pembahasan (TL;DR)

Video ini mencoba pendekatan pertama untuk menggabungkan `addUserMarker()` dan `addCompanyMarker()` menggunakan **Union Type** (`User | Company`). Pendekatan ini bekerja karena TypeScript secara otomatis membatasi akses hanya ke **common properties** (hanya `location`). Namun, pendekatan ini memiliki masalah skalabilitas - setiap entity baru harus ditambahkan ke Union Type, menyebabkan **tight coupling** dan method signature yang sangat panjang.

## 2. Visualisasi Konsep

### Union Type - Intersection Properties

```
┌─────────────────────────────────────────────────────────────────┐
│           UNION TYPE: User | Company                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  User:                                                         │
│  ┌──────────────────────────────────────┐                      │
│  │ name: string                        │ ← Tidak ada di Company │
│  │ location: { lat, lng }               │ ← ADA di Company     │
│  └──────────────────────────────────────┘                      │
│                                                                 │
│  Company:                                                      │
│  ┌──────────────────────────────────────┐                      │
│  │ companyName: string                 │ ← Tidak ada di User    │
│  │ catchPhrase: string                 │ ← Tidak ada di User    │
│  │ location: { lat, lng }               │ ← ADA di User        │
│  └──────────────────────────────────────┘                      │
│                                                                 │
│  ↓ Union Type (User | Company)                                 │
│                                                                 │
│  Hanya Bisa Akses:                                             │
│  ✅ location (common property)                                 │
│  ❌ name (hanya di User)                                       │
│  ❌ companyName (hanya di Company)                             │
│  ❌ catchPhrase (hanya di Company)                             │
│                                                                 │
│  TypeScript otomatis filter!                                   │
└─────────────────────────────────────────────────────────────────┘
```

### Union Type Operator - Behind the Scenes

```
┌─────────────────────────────────────────────────────────────────┐
│           BAGAIMANA UNION TYPE BEKERJA                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  addMarker(mappable: User | Company) {                         │
│    // TypeScript melakukan filtering:                          │
│                                                                 │
│    // Cek property User:                                       │
│    User.name → Company.name? → TIDAK ADA → ❌ Blocked          │
│    User.location → Company.location? → ADA → ✅ Allowed        │
│                                                                 │
│    // Cek property Company:                                    │
│    Company.companyName → User.companyName? → TIDAK → ❌        │
│    Company.catchPhrase → User.catchPhrase? → TIDAK → ❌        │
│    Company.location → User.location? → ADA → ✅ Allowed        │
│                                                                 │
│    // Hasil: Hanya location yang bisa diakses!                 │
│    mappable.location.latitude   ✅                            │
│    mappable.location.longitude  ✅                            │
│    mappable.name                 ❌ Error                      │
│    mappable.companyName         ❌ Error                      │
│  }                                                             │
└─────────────────────────────────────────────────────────────────┘
```

### Masalah Skalabilitas Union Type

```
┌─────────────────────────────────────────────────────────────────┐
│           SEKARANG (2 Entity)                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  addMarker(mappable: User | Company) { ... }                   │
│                     ^^^^^^^^^^^^^^^^                           │
│                     Masih OK...                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
           ↓ Tambah Entity Baru
┌─────────────────────────────────────────────────────────────────┐
│           NANTI (4+ Entity)                                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  import { User } from './User';                                │
│  import { Company } from './Company';                          │
│  import { Park } from './Park';                                │
│  import { CarLot } from './CarLot';                            │
│                                                                 │
│  addMarker(mappable: User | Company | Park | CarLot) {         │
│    //               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^            │
│  }                                                             │
│                                                                 │
│  ❌ MASALAH BESAR:                                             │
│  - Method signature panjang banget                             │
│  - Harus import setiap entity baru                             │
│  - Tight coupling antara CustomMap dan semua entity            │
│  - Setiap entity baru = edit method ini                        │
└─────────────────────────────────────────────────────────────────┘
```

### Tight Coupling Problem

```
┌─────────────────────────────────────────────────────────────────┐
│           TIGHT COUPLING DENGAN UNION TYPE                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  CustomMap Class:                                              │
│  ┌────────────────────────────────────────┐                   │
│  │ import { User } from './User';         │ ← Coupling ke User │
│  │ import { Company } from './Company';   │ ← Coupling ke Comp │
│  │                                        │                   │
│  │ addMarker(mappable: User | Company) {  │                   │
│  │   // Harus tahu detail tiap entity!    │                   │
│  │ }                                      │                   │
│  └────────────────────────────────────────┘                   │
│           │                                                      │
│           │ Harus update setiap ada entity baru!               │
│           ▼                                                      │
│                                                                 │
│  Entity Classes:                                                │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                     │
│  │   User   │  │ Company  │  │   Park   │ (baru!)             │
│  └──────────┘  └──────────┘  └──────────┘                     │
│         │             │              │                         │
│         └─────────────┴──────────────┘                         │
│                       │                                         │
│                       ▼                                         │
│  CustomMap harus tahu SEMUA entity! ❌                         │
│                                                                 │
│  Bukan prinsip loose coupling!                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Union Type Operator (|)

**Syntax Union Type:**
```typescript
// Union Type dengan pipe operator
function addMarker(mappable: User | Company) {
  //                   ^^^^ ^^^^^^^^
  //                   Union Type operator
}

// Pipe operator: |
// Keyboard: Shift + \ (di atas Enter key)
```

**Apa artinya?**
- Parameter bisa berupa **User ATAU Company**
- Bukan keduanya sekaligus
- TypeScript akan memfilter hanya common properties

**Contoh sederhana:**
```typescript
function printId(id: number | string) {
  console.log(id);
  // Bisa pass number atau string
}

printId(123);      // ✅ Valid (number)
printId("abc");    // ✅ Valid (string)
printId(true);     // ❌ Error (boolean tidak diizinkan)
```

### Konsep B: Intersection Properties - TypeScript Filtering

**Proses filtering otomatis TypeScript:**

```typescript
// User class
class User {
  name: string;
  location: { latitude: number; longitude: number; };
}

// Company class
class Company {
  companyName: string;
  catchPhrase: string;
  location: { latitude: number; longitude: number; };
}

// Union Type
function process(entity: User | Company) {
  // TypeScript melakukan filtering:

  // Cek: Apakah User punya 'name'?
  // Ya! Apakah Company punya 'name'?
  // Tidak! → ❌ Tidak boleh akses entity.name

  // Cek: Apakah User punya 'location'?
  // Ya! Apakah Company punya 'location'?
  // Ya! → ✅ Boleh akses entity.location
}
```

**Demo di editor:**
```typescript
function addMarker(mappable: User | Company) {
  mappable. // Ketik titik, auto-complete hanya muncul:
  // - location ← Hanya ini!

  // Tidak muncul:
  // - name
  // - companyName
  // - catchPhrase
}
```

### Konsep C: Mengapa Ini Bekerja untuk Kita?

**Karena kita hanya butuh common property:**

```typescript
addMarker(mappable: User | Company) {
  new google.maps.Marker({
    map: this.googleMap,
    position: {
      lat: mappable.location.latitude,   // ✅ Common
      lng: mappable.location.longitude   // ✅ Common
    }
  });
}
```

**Kita tidak butuh:**
- `user.name` atau `company.companyName`
- `company.catchPhrase`
- Property spesifik lainnya

**Jadi Union Type cocok untuk kasus ini!**

### Konsep D: Masalah 1 - Method Signature Menjadi Panjang

**Sekarang (2 entity):**
```typescript
addMarker(mappable: User | Company) { }
```

**Nanti (4 entity):**
```typescript
addMarker(mappable: User | Company | Park | CarLot) { }
//               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
//               Panjang dan sulit dibaca!
```

**Masa depan (30 entity):**
```typescript
addMarker(mappable: User | Company | Park | CarLot | Building |
          School | Hospital | Restaurant | Shop | Hotel | ... ) {
  // Tidak praktis!
}
```

### Konsep E: Masalah 2 - Tight Coupling

**Definisi Tight Coupling:**
- CustomMap tergantung pada semua entity class
- Setiap perubahan di entity → mungkin perlu ubah CustomMap
- CustomMap harus tahu detail setiap entity yang ingin dipetakan

**Contoh Tight Coupling:**
```typescript
// CustomMap harus tahu SEMUA entity:
import { User } from './User';
import { Company } from './Company';
import { Park } from './Park';
import { CarLot } from './CarLot';
// ... dan seterusnya

class CustomMap {
  addMarker(mappable: User | Company | Park | CarLot) {
    // Harus tahu tipe-tipe ini!
  }
}
```

**Masalah Tight Coupling:**
1. **Tidak reusable** - CustomMap hanya bisa dipakai untuk entity ini
2. **Sulit di-maintain** - Banyak dependency
3. **Testing susah** - Harus mock semua entity
4. **Violates Open/Closed** - Harus edit class untuk setiap entity baru

### Konsep F: Masalah 3 - Tidak Skalabel

**Scenario penambahan entity:**

**Step 1: Buat class Park**
```typescript
export class Park {
  name: string;
  location: { latitude: number; longitude: number; };
  // ...
}
```

**Step 2: Import di CustomMap**
```typescript
import { Park } from './Park'; // ← Import baru
```

**Step 3: Update method signature**
```typescript
addMarker(mappable: User | Company | Park) { }
//                            ^^^^^^^^
//                            Tambah ini!
```

**Step 4: Ulangi untuk setiap entity baru!**

**Ini tidak scalable!**

## 4. Bedah Kode & Implementasi

### Pendekatan Union Type - CustomMap.ts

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
        center: { lat: 0, lng: 0 }
      }
    );
  }

  // ❌ APPROACH: Union Type (Bekerja tapi tidak ideal)
  addMarker(mappable: User | Company): void {
    // TypeScript hanya mengizinkan akses ke common properties
    new google.maps.Marker({
      map: this.googleMap,
      position: {
        lat: mappable.location.latitude,   // ✅ Common
        lng: mappable.location.longitude   // ✅ Common
      }
    });

    // ❌ Tidak bisa akses property spesifik:
    // console.log(mappable.name);         // Error!
    // console.log(mappable.companyName);  // Error!
    // console.log(mappable.catchPhrase);  // Error!
  }

  // Method lama (commented out untuk referensi)
  // addCompanyMarker(company: Company): void { }
}
```

### File: index.ts

```typescript
/// <reference types="@types/google.maps" />

import { User } from './User';
import { Company } from './Company';
import { CustomMap } from './CustomMap';

const user = new User();
const company = new Company();

const map = new CustomMap('map');

// Sekarang bisa gunakan SATU method untuk keduanya!
map.addMarker(user);     // ✅ Bisa User
map.addMarker(company);  // ✅ Bisa Company

// Result: Sama seperti sebelumnya, tapi lebih clean!
```

## 5. Perbandingan Approach

| Aspect | Bad Approach (2 Methods) | Union Type Approach | Interface Approach (Nanti) |
|--------|--------------------------|---------------------|---------------------------|
| **Jumlah Method** | 2 methods | 1 method | 1 method |
| **Code Duplication** | YA | TIDAK | TIDAK |
| **Scalability** | ❌ Buruk | ⚠️ Kurang baik | ✅ Baik |
| **Coupling** | Medium | ❌ Tight coupling | ✅ Loose coupling |
| **Method Signature** | N/A | ⚠️ Panjang jika banyak entity | ✅ Pendek dan jelas |
| **Reusability** | Low | Low | High |

## 6. Ringkasan Masalah Union Type

```
PROBLEM DENGAN UNION TYPE (User | Company | Park | ...):

1. ❌ Method signature menjadi sangat panjang
2. ❌ Harus import setiap entity class
3. ❌ Tight coupling dengan semua entity
4. ❌ Tidak reusable untuk project lain
5. ❌ Harus edit method untuk setiap entity baru
6. ❌ Melanggar Open/Closed Principle

SOLUTION (NANTI): INTERFACE!

✅ Method signature pendek dan jelas
✅ Tidak perlu import entity class
✅ Loose coupling
✅ Reusable untuk project apa saja
✅ Tidak perlu edit untuk entity baru
✅ Mengikuti Open/Closed Principle
```

## 7. Diagram Alur Refactoring

```
AWAL (2 Methods):
  addUserMarker(user: User)
  addCompanyMarker(company: Company)
           ↓
ATTEMPT 1 (Union Type):
  addMarker(mappable: User | Company)
  ✅ Works!
  ❌ Tidak scalable
           ↓
ATTEMPT 2 (Interface - COMING UP):
  addMarker(mappable: Mappable)
  ✅ Works!
  ✅ Scalable!
  ✅ Best practice!
```

## Kesimpulan

1. **Union Type (`User | Company`)** adalah solusi yang **bekerja** untuk menggabungkan dua method
2. **TypeScript otomatis memfilter** hanya common properties (hanya `location`)
3. **Masalah utama:** tidak scalable - setiap entity baru harus ditambahkan ke Union Type
4. **Tight coupling** terjadi antara CustomMap dan semua entity class
5. **Method signature menjadi sangat panjang** jika ada banyak entity
6. **Union Type bukan solusi terbaik** - kita akan refactor ke **Interface** di video berikutnya

**Poin Utama:** Union Type adalah **langkah maju** dari dua method terpisah, tapi masih merupakan **solusi sementara**. Ini mendemonstrasikan konsep **Intersection Properties** dari TypeScript, tapi tetap memiliki masalah skalabilitas yang signifikan. Video ini mempersiapkan kita untuk **solusi final** dengan Interfaces yang akan menyelesaikan semua masalah ini!

**Progress Project:** Satu method `addMarker()` berhasil dibuat dengan Union Type. Code lebih pendek, tapi masih belum ideal. Saatnya untuk mempelajari **Interfaces** - solusi yang akan memberikan **loose coupling**, **scalability**, dan **reusability** yang sebenarnya!
