# Interface Solution - Dependency Inversion Principle

## 1. Inti Pembahasan (TL;DR)

Video ini memperkenalkan **solusi terbaik** menggunakan **Interface** untuk menyelesaikan masalah code duplication dan tight coupling. Kita membuat interface bernama `Mappable` yang mendefinisikan syarat untuk bisa ditampilkan di peta: harus punya `location` dengan `latitude` dan `longitude`. Ini menerapkan **Dependency Inversion Principle** - bukan CustomMap yang bergantung pada semua class, tapi class lain yang harus memenuhi syarat dari CustomMap.

## 2. Visualisasi Konsep

### Dependency Inversion - Before vs After

```
┌─────────────────────────────────────────────────────────────────┐
│           BEFORE: WRONG DEPENDENCY                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  CustomMap Class:                                              │
│  ┌────────────────────────────────────────┐                   │
│  │ import { User } from './User';         │                   │
│  │ import { Company } from './Company';   │                   │
│  │                                        │                   │
│  │ addMarker(entity: User | Company) {    │                   │
│  │   // Harus tahu User dan Company!      │                   │
│  │ }                                      │                   │
│  └────────────────────────────────────────┘                   │
│           │                                                      │
│           │ CustomMap bergantung pada SEMUA class              │
│           ▼                                                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                     │
│  │   User   │  │ Company  │  │   Park   │                     │
│  └──────────┘  └──────────┘  └──────────┘                     │
│                                                                 │
│  ❌ CustomMap harus update setiap ada class baru               │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│           AFTER: DEPENDENCY INVERSION                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  CustomMap Class:                                              │
│  ┌────────────────────────────────────────┐                   │
│  │ interface Mappable {                  │                   │
│  │   location: { lat, lng };              │                   │
│  │ }                                      │                   │
│  │                                        │                   │
│  │ addMarker(mappable: Mappable) {        │                   │
│  │   // Tidak peduli class apa!           │                   │
│  │ }                                      │                   │
│  └────────────────────────────────────────┘                   │
│           │                                                      │
│           │ Class yang ingin dipetakan harus                   │
│           │ memenuhi syarat Mappable                            │
│           ▼                                                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                     │
│  │   User   │  │ Company  │  │   Park   │                     │
│  │implements│  │implements│  │implements│                     │
│  │Mappable  │  │Mappable  │  │Mappable  │                     │
│  └──────────┘  └──────────┘  └──────────┘                     │
│                                                                 │
│  ✅ CustomMap tidak perlu update untuk class baru              │
└─────────────────────────────────────────────────────────────────┘
```

### Interface sebagai Gatekeeper

```
┌─────────────────────────────────────────────────────────────────┐
│           INTERFACE SEBAGAI GATEKEEPER                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  CustomMap Class:                                              │
│  ┌────────────────────────────────────────┐                   │
│  │                                        │                   │
│  │   🚩 GATEKEEPER: Mappable Interface     │                   │
│  │   ──────────────────────────────       │                   │
│  │                                        │                   │
│  │   Syarat Masuk:                        │                   │
│  │   ✅ Punya property: location           │                   │
│  │   ✅ location adalah object {           │                   │
│  │       latitude: number,                │                   │
│  │       longitude: number                │                   │
│  │     }                                  │                   │
│  │                                        │                   │
│  │   addMarker(mappable: Mappable) { ... }│                   │
│  │                 ^^^^^^^^^^             │                   │
│  │                 Hanya yang lolos       │                   │
│  │                 gatekeeper ini!        │                   │
│  │                                        │                   │
│  └────────────────────────────────────────┘                   │
│                                                                 │
│           ┌──────────────┐                                     │
│           │   USER       │                                     │
│           │   location   │────┐                               │
│           └──────────────┘    │                               │
│                              ├──✅ LOL──→ Boleh masuk!         │
│           ┌──────────────┐    │                               │
│           │  COMPANY     │────┘                               │
│           │   location   │                                     │
│           └──────────────┘                                     │
│                                                                 │
│           ┌──────────────┐                                     │
│           │  CAR WITHOUT │                                     │
│           │   location   │────❌ DITOLAK──→ Tidak boleh masuk! │
│           └──────────────┘                                     │
└─────────────────────────────────────────────────────────────────┘
```

### Multiple Types - Structural Typing

```
┌─────────────────────────────────────────────────────────────────┐
│           SINGLE VALUE, MULTIPLE TYPES                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  const user = new User();                                       │
│                                                                 │
│  User memiliki MULTIPLE TYPES:                                  │
│                                                                 │
│  1. TYPE: User (class)                                         │
│     user adalah instance dari class User                        │
│                                                                 │
│  2. TYPE: Mappable (interface)                                 │
│     user memenuhi syarat interface Mappable                     │
│     (punya location dengan lat & lng)                           │
│                                                                 │
│  ┌──────────────────────────────────────┐                      │
│  │ const user = new User();             │                      │
│  │       ^^^^     ^^^^^^^               │                      │
│  │       (1)       (2)                  │                      │
│  │                                    │                      │
│  │ Type: User + Mappable              │                      │
│  └──────────────────────────────────────┘                      │
│                                                                 │
│  Ini bisa karena TypeScript menggunakan                         │
│  STRUCTURAL TYPING (bukan nominal typing)                       │
│                                                                 │
│  Yang penting: STRUCTURE sesuai, bukan NAMA!                   │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Dependency Inversion Principle (DIP)

**Apa itu DIP?**
- Prinsip SOLID ke-5: **D**ependency **I**nversion **P**rinciple
- High-level module (CustomMap) tidak boleh bergantung pada low-level module (User, Company)
- Keduanya harus bergantung pada **abstraction** (Interface)
- Dependency "dibalik" - bukan CustomMap yang tahu detail class lain

**Before (Wrong):**
```typescript
// CustomMap bergantung pada detail implementasi
class CustomMap {
  addMarker(entity: User | Company) {  // Tight coupling!
    // Harus tahu User dan Company
  }
}
```

**After (Correct):**
```typescript
// CustomMap bergantung pada abstraction
interface Mappable {
  location: { latitude: number; longitude: number; };
}

class CustomMap {
  addMarker(mappable: Mappable) {  // Loose coupling!
    // Tidak peduli class apa, yang penting struktur sesuai
  }
}
```

### Konsep B: Interface sebagai Contract/Instructions

**Apa yang dilakukan Interface?**
- Membuat "kontrak" atau "syarat" untuk bisa menggunakan method
- Mendefinisikan struktur yang harus dipenuhi
- Menjadi "instruction manual" untuk class lain

**Mappable Interface:**
```typescript
// INSTRUCTION MANUAL:
// "Jika kamu ingin ditampilkan di peta,
//  kamu harus punya property ini!"

interface Mappable {
  location: {
    latitude: number;
    longitude: number;
  };
}
```

**Opt-in vs Prescription:**
- **Before:** CustomMap membedakan syarat untuk tiap class
- **After:** Class sendiri yang memutuskan mau ikut atau tidak
- Class "opt-in" dengan memenuhi syarat interface

### Konsep C: Structural Typing di TypeScript

**Nominal vs Structural Typing:**

**Nominal (C#, Java):**
```typescript
// Harus explicitly declare implements
class User implements Mappable {  // ← Explicit
  location: { latitude: number; longitude: number; };
}
```

**Structural (TypeScript):**
```typescript
// Tidak perlu implements! Cukup struktur sesuai
class User {
  location: { latitude: number; longitude: number; };
}

// TypeScript otomatis tahu User adalah Mappable
// karena strukturnya sesuai!
```

**Multiple Types:**
```typescript
const user = new User();

// User memiliki 2 types:
// 1. User (explicit class type)
// 2. Mappable (implicit interface type karena strukturnya)

// Keduanya valid!
function processUser(u: User) { }     // ✅
function processMappable(m: Mappable) { } // ✅

processUser(user);        // Valid
processMappable(user);   // Juga valid!
```

### Konsep D: Mekanisme Interface Matching

**Cara TypeScript mengecek interface:**

```typescript
interface Mappable {
  location: {
    latitude: number;
    longitude: number;
  };
}

class User {
  name: string;
  location: {
    latitude: number;
    longitude: number;
  };
}

// TypeScript mengecek:
// 1. User punya property 'location'? → Ya ✅
// 2. location adalah object? → Ya ✅
// 3. location punya 'latitude: number'? → Ya ✅
// 4. location punya 'longitude: number'? → Ya ✅
// 5. Property lain (name) tidak masalah → Ok ✅

// Hasil: User adalah Mappable!
```

**Partial match juga ok:**
```typescript
class Company {
  companyName: string;
  catchPhrase: string;
  location: {
    latitude: number;
    longitude: number;
  };
}

// Company punya extra properties?
// Tidak masalah! Yang penting required properties ada.
```

### Konsep E: Scalability dengan Interface

**Mudah tambah entity baru:**

**Step 1: Buat class baru**
```typescript
class Park {
  name: string;
  location: { latitude: number; longitude: number; };
  // Tidak perlu implements Mappable!
}
```

**Step 2: Langsung pakai!**
```typescript
const park = new Park();
map.addMarker(park);  // ✅ Works! Tanpa ubah CustomMap!
```

**Tidak perlu:**
- ❌ Import Park di CustomMap
- ❌ Tambah Park ke Union Type
- ❌ Edit method signature
- ❌ Re-compile CustomMap

### Konsep F: Loose Coupling

**Definisi Loose Coupling:**
- CustomMap tidak tergantung pada implementasi detail
- CustomMap hanya tahu "shape" data (interface)
- Mudah diganti, ditambah, atau dihapus entity

**Contoh Loose Coupling:**
```typescript
// CustomMap tidak peduli:
// - Class User dari mana
// - Class Company seperti apa
// - Ada berapa banyak class lain

// CustomMap hanya peduli:
// - Apakah parameter punya structure Mappable?
```

**Manfaat:**
1. **Reusable** - CustomMap bisa dipakai di project lain
2. **Testable** - Mudah membuat mock object
3. **Flexible** - Mudah ganti implementasi
4. **Maintainable** - Perubahan di satu class tidak affect lain

## 4. Bedah Kode & Implementasi

### File: CustomMap.ts (Solution Akhir!)

```typescript
/// <reference types="@types/google.maps" />

// Tidak perlu import User atau Company lagi!
// import { User } from './User';        ← Tidak perlu!
// import { Company } from './Company';  ← Tidak perlu!

// INTERFACE: Definition/Contract untuk bisa dipetakan
export interface Mappable {
  location: {
    latitude: number;
    longitude: number;
  };
}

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

  // ✅ FINAL SOLUTION: Menggunakan Interface
  addMarker(mappable: Mappable): void {
    new google.maps.Marker({
      map: this.googleMap,
      position: {
        lat: mappable.location.latitude,
        lng: mappable.location.longitude
      }
    });
  }
}

// Tidak ada dependency pada User/Company class!
// Hanya bergantung pada Interface Mappable
```

### Implicit Interface Implementation

```typescript
// File: User.ts

// Tidak perlu implements Mappable!
// TypeScript otomatis mengenali sebagai Mappable
export class User {
  name: string;
  location: {
    latitude: number;
    longitude: number;
  };

  constructor() {
    this.name = faker.name.firstName();
    this.location = {
      latitude: parseFloat(faker.address.latitude()),
      longitude: parseFloat(faker.address.longitude())
    };
  }
}

// User secara OTOMATIS adalah:
// 1. Type: User
// 2. Type: Mappable (karena strukturnya sesuai)
```

```typescript
// File: Company.ts

export class Company {
  companyName: string;
  catchPhrase: string;
  location: {
    latitude: number;
    longitude: number;
  };

  constructor() {
    this.companyName = faker.company.companyName();
    this.catchPhrase = faker.company.catchPhrase();
    this.location = {
      latitude: parseFloat(faker.address.latitude()),
      longitude: parseFloat(faker.address.longitude())
    };
  }
}

// Company secara OTOMATIS adalah:
// 1. Type: Company
// 2. Type: Mappable (karena strukturnya sesuai)
```

## 5. Perbandingan Akhir - Semua Approach

| Aspect | 2 Methods | Union Type | Interface (✅ Best) |
|--------|-----------|------------|---------------------|
| **Code Duplication** | ❌ YA | ✅ Tidak | ✅ Tidak |
| **Jumlah Method** | 2 | 1 | 1 |
| **Scalability** | ❌ Buruk | ⚠️ Kurang | ✅ Sangat Baik |
| **Coupling** | Medium | ❌ Tight | ✅ Loose |
| **Method Signature** | N/A | ⚠️ Panjang | ✅ Pendek |
| **Reusability** | Low | Low | ✅ High |
| **Imports Needed** | User, Company | User, Company | ❌ Tidak ada! |
| **New Entity** | Tambah method | Tambah ke Union | ⚠️ Tidak perlu ubah! |
| **SOLID Principles** | ❌ Violated | ⚠️ Partial | ✅ Fully followed |

## 6. Ringkasan SOLID Principles

`` bagaimana Interface menerapkan SOLID:

S - Single Responsibility: ✅
  CustomMap hanya bertugas menambah marker

O - Open/Closed: ✅
  Open for extension (entity baru)
  Closed for modification (tidak ubah CustomMap)

L - Liskov Substitution: ✅
  Semua Mappable bisa substitusi satu sama lain

I - Interface Segregation: ✅
  Interface kecil dan focused (hanya location)

D - Dependency Inversion: ✅
  CustomMap bergantung pada abstraction (Interface)
  Bukan pada concrete classes (User, Company)
```

## Kesimpulan

1. **Dependency Inversion Principle** - high-level module tidak bergantung pada low-level
2. **Interface `Mappable`** mendefinisikan contract untuk bisa dipetakan
3. **Structural Typing** - TypeScript otomatis mengenali class yang memenuhi interface
4. **Multiple Types** - satu value bisa punya beberapa type (User + Mappable)
5. **Loose Coupling** - CustomMap tidak tergantung pada class spesifik
6. **Scalable Solution** - entity baru bisa ditambah tanpa ubah CustomMap

**Poin Utama:** Ini adalah **BEST PRACTICE** yang akan sering kita lihat! Interface memungkinkan **loose coupling**, **high reusability**, dan **scalability**. CustomMap sekarang bisa digunakan untuk **semua object yang punya location** - tidak hanya User dan Company, tapi juga Park, Restaurant, Building, dll - tanpa perlu mengubah satu baris kode pun di CustomMap!

**Progress Project:** Arsitektur code sekarang sudah **SOLID**! Dependency sudah terbalik dengan benar. Di video berikutnya, kita akan melihat bagaimana User dan Company secara otomatis menjadi Mappable dan testing bahwa semuanya bekerja dengan sempurna!
