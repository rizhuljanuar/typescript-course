# Custom Map Class dan Encapsulation Pattern

## 1. Inti Pembahasan (TL;DR)

Video ini memperkenalkan konsep **Encapsulation** dengan membuat **Custom Map Class** yang membungkus (wraps) Google Maps API. Tujuannya adalah menyembunyikan "dangerous methods" dari Google Maps agar engineer lain tidak bisa sembarangan memanggil method yang bisa merusak aplikasi. Kita hanya akan expose method yang aman dan sudah diuji seperti `addMarker()`.

## 2. Visualisasi Konsep

### Masalah: Terlalu Banyak Akses ke Google Maps Methods

```
┌─────────────────────────────────────────────────────────────────┐
│           MASALAH DI index.ts (SEKARANG)                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  // index.ts                                                    │
│                                                                 │
│  const company = new Company();  ✅ Aman                       │
│  console.log(company.companyName);                             │
│                                                                 │
│  const user = new User();  ✅ Aman                             │
│  console.log(user.name);                                        │
│                                                                 │
│  const googleMap = new google.maps.Map(...);  ⚠️ BAHAYA!       │
│                                                                 │
│  // Engineer lain bisa melakukan:                              │
│  googleMap.setZoom(100);        ❌ Bisa break app!            │
│  googleMap.setCenter(null);     ❌ Bisa break app!            │
│  googleMap.setTilt(45);         ❌ Bisa break app!            │
│  googleMap.fitBounds(...);      ❌ Bisa break app!            │
│  // ... 100+ method lain yang belum kita uji!                 │
│                                                                 │
│  Problem:                                                      │
│  - Kita tidak vet/test semua method Google Maps                │
│  - Engineer lain bisa break aplikasi dengan mudah              │
│  - Surface area terlalu besar untuk error                     │
└─────────────────────────────────────────────────────────────────┘
```

### Solusi: Custom Map Class dengan Encapsulation

```
┌─────────────────────────────────────────────────────────────────┐
│           SOLUSI: Custom Map Class                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  // index.ts                                                    │
│                                                                 │
│  const company = new Company();  ✅ Aman                       │
│  console.log(company.companyName);                             │
│                                                                 │
│  const user = new User();  ✅ Aman                             │
│  console.log(user.name);                                        │
│                                                                 │
│  const map = new CustomMap('map');  ✅ SANGAT AMAN!           │
│  map.addMarker(company);  ✅ Hanya method yang sudah di-uji!  │
│  map.addMarker(user);  ✅ Hanya method yang sudah di-uji!     │
│                                                                 │
│  // Engineer lain TIDAK BISA:                                  │
│  map.setZoom(100);      ❌ Method tidak ada!                  │
│  map.setCenter(...);    ❌ Method tidak ada!                  │
│  map.fitBounds(...);    ❌ Method tidak ada!                  │
│                                                                 │
│  Benefit:                                                      │
│  - Hanya expose method yang aman                              │
│  - Kurangi kemungkinan engineer lain break app                │
│  - Surface area terkontrol                                     │
└─────────────────────────────────────────────────────────────────┘
```

### Struktur Custom Map Class

```
┌─────────────────────────────────────────────────────────────────┐
│           FILE: CustomMap.ts (class baru)                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  export class CustomMap {                                      │
│    // PRIVATE - Google Map instance (disembunyikan!)           │
│    private googleMap: google.maps.Map;                         │
│                                                                 │
│    // CONSTRUCTOR - Membuat Google Map                         │
│    constructor(divId: string) {                                │
│      this.googleMap = new google.maps.Map(document            │
│        .getElementById(divId),                                 │
│        {                                                       │
│          zoom: 1,                                              │
│          center: {                                             │
│            lat: 0,                                             │
│            lng: 0                                              │
│          }                                                     │
│        }                                                       │
│      );                                                        │
│    }                                                           │
│                                                                 │
│    // PUBLIC - Method aman untuk ditambahkan marker            │
│    public addMarker(entity: User | Company): void {           │
│      // Logika menambah marker ke Google Map                   │
│      // ...                                                     │
│    }                                                           │
│  }                                                             │
│                                                                 │
│  // Google Maps methods DISIMPAN di dalam class                │
│  // TIDAK expose ke luar!                                      │
└─────────────────────────────────────────────────────────────────┘
```

### Perbandingan Surface Area

```
┌─────────────────────────────────────────────────────────────────┐
│           TANPA CUSTOM MAP (BAHAYA)                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  API Surface Area:                                             │
│  - User class: 2 methods (constructor, properties)             │
│  - Company class: 2 methods (constructor, properties)          │
│  - Google Maps: 100+ methods! 😱                              │
│                                                                 │
│  Total: 100+ methods yang bisa dipanggil di index.ts          │
│  Banyak yang belum kita uji dan bisa break app!                │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│           DENGAN CUSTOM MAP (AMAN)                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  API Surface Area:                                             │
│  - User class:  methods (constructor, properties)             │
│  - Company class: 2 methods (constructor, properties)          │
│  - CustomMap: 2 methods (constructor, addMarker)               │
│                                                                 │
│  Total: HANYA 6 methods yang bisa dipanggil di index.ts       │
│  Semuanya aman dan sudah di-uji! ✅                           │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Surface Area API

**Apa itu Surface Area?**
- Jumlah total methods/properties yang bisa diakses
- Semakin besar surface area = semakin besar risiko error
- Idealnya: surface area sekecil mungkin untuk file utama

**Analogi Sederhana:**
- Tanpa Custom Map = Seperti memberi orang kunci ke setiap ruangan di gedung
- Dengan Custom Map = Hanya memberi akses ke ruangan yang diperlukan

**Di index.ts sekarang:**
```typescript
// User dan Company: surface area kecil
const user = new User();           // 1 method: constructor
console.log(user.name);             // 1 property: name

// Google Maps: surface area BESAR
const map = new google.maps.Map(...);  // 100+ methods!
// setZoom, setCenter, setTilt, fitBounds, panTo, ...
// Banyak yang belum kita test!
```

### Konsep B: Dangerous Methods

**Apa yang dimaksud "Dangerous"?**
- Method yang belum kita uji coba
- Method yang bisa membuat aplikasi crash jika dipanggil dengan parameter salah
- Method yang bisa mengubah state peta secara tak terduga

**Contoh dangerous methods:**
```typescript
const googleMap = new google.maps.Map(...);

// Bisa break aplikasi:
googleMap.setZoom(100);        // Zoom terlalu besar, mungkin crash
googleMap.setCenter(null);     // Null parameter, pasti error
googleMap.fitBounds(undefined); // Undefined, akan error
googleMap.setTilt(90);         // Tilt mungkin tidak didukung
// ... 100+ method lain
```

**Masalahnya:**
- Kita tidak tahu parameter mana yang valid
- Kita tidak tahu kombinasi method mana yang safe
- Engineer lain tidak tahu batasannya

### Konsep C: Encapsulation Pattern

**Apa itu Encapsulation?**
- Design pattern untuk menyembunyikan kompleksitas
- Membungkus implementation detail dalam class
- Hanya expose interface yang aman dan terdokumentasi

**Analogi:**
```typescript
// Tanpa Encapsulation:
const car = new Car();
car.engine.ignition.start();    // User harus paham mesin
car.engine.fuelInject(100);     // Bahaya jika salah!
car.wheels.frontLeft.rotate();  // Terlalu kompleks

// Dengan Encapsulation:
const car = new Car();
car.drive();                    // User hanya perlu ini!
car.stop();                     // Simple dan aman
```

**Untuk Google Maps:**
```typescript
// Tanpa Encapsulation:
const map = new google.maps.Map(...);
map.setCenter({ lat: 0, lng: 0 });  // User harus paham koordinat
map.setZoom(10);                    // User harus paham zoom level
map.addListener('click', ...);      // User harus paham event handling

// Dengan Encapsulation:
const map = new CustomMap('map');
map.addMarker(user);     // User hanya perlu ini!
map.addMarker(company);  // Simple dan aman
```

### Konsep D: Facade Pattern

**Apa itu Facade?**
- Facade = "wajah depan" atau interface sederhana
- Menyediakan interface yang simple untuk sistem kompleks
- Menyembunyikan kompleksitas di balik facade

**Custom Map sebagai Facade:**
```
┌─────────────────────────────────────────────────────────────────┐
│              CUSTOM MAP (FACADE)                                │
│                  Interface Sederhana                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  addMarker(entity)  ← Satu method untuk semua kebutuhan marker │
│                                                                 │
└──────────────────────┬──────────────────────────────────────────┘
                       │ Facade menyembunyikan kompleksitas
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│           GOOGLE MAPS (COMPLEX SYSTEM)                          │
│             Banyak Methods yang Kompleks                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  - setCenter(), setZoom(), setTilt(), ...                       │
│  - addListener(), fitBounds(), panTo(), ...                     │
│  - Marker class, InfoWindow class, ...                          │
│  - ratusan method dan class lain                                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Konsep E: Manfaat Custom Map Class

**1. Mengurangi Surface Area**
```typescript
// Dari 100+ methods → hanya 2 methods!
const map = new CustomMap('map');  // 1 method: constructor
map.addMarker(user);               // 1 method: addMarker
```

**2. Mencegah Penggunaan yang Salah**
```typescript
// Tidak bisa memanggil dangerous methods:
map.setZoom(100);      // Error: Method tidak ada!
map.setCenter(null);   // Error: Method tidak ada!
```

**3. Centralized Logic**
```typescript
// Semua logika Google Maps di satu tempat
class CustomMap {
  addMarker(entity: User | Company) {
    // Logic membuat marker
    // Logic set position
    // Logic add info window
    // Semua di sini, bukan tersebar di index.ts
  }
}
```

**4. Mudah Di-maintain**
```typescript
// Jika Google Maps API berubah:
// Hanya ubah di CustomMap class
// Tidak perlu ubah di semua tempat
```

**5. Self-Documenting Code**
```typescript
const map = new CustomMap('map');
map.addMarker(user);     // Jelas: tambah marker user
map.addMarker(company);  // Jelas: tambah marker company

// vs

const googleMap = new google.maps.Map(...);
const marker = new google.maps.Marker({  // Apa ini?
  position: { lat: user.location.latitude, lng: user.location.longitude },
  map: googleMap,
  title: user.name
});
```

### Konsep F: Black Box Concept

**Custom Map sebagai Black Box:**
```
┌─────────────────────────────────────────────────────────────────┐
│           CUSTOM MAP (BLACK BOX)                                │
│   Input: User/Company → Output: Marker di Map                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  User/Company ──────→ [ BLACK BOX ] ──────→ Marker di Map      │
│                          ↑                                       │
│                          │                                       │
│                    Engineer tidak tahu                         │
│                    cara kerja di dalam!                        │
│                                                                 │
│  Yang mereka tahu:                                             │
│  - Input: object User atau Company                             │
│  - Output: marker muncul di peta                               │
│  - Implementation: TERSEMBUNYI                                 │
└─────────────────────────────────────────────────────────────────┘
```

**Analogi Black Box:**
- Remote TV = Black Box
- User hanya tahu: tombol on/off, channel, volume
- User tidak tahu: bagaimana signal diproses, infrared, dll
- Terlalu kompleks untuk dipahami user biasa

**Custom Map = Black Box untuk Google Maps:**
- Engineer hanya tahu: `addMarker(user)`
- Engineer tidak perlu tahu: detail Google Maps API
- Terlalu kompleks dan berbahaya jika diekspos

## 4. Bedah Kode & Rencana Implementasi

### Struktur yang Akan Dibuat

**File: CustomMap.ts (BARU)**
```typescript
export class CustomMap {
  // Private Google Map instance
  private googleMap: google.maps.Map;

  constructor(divId: string) {
    // Initialize Google Map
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

  // Public method untuk menambah marker
  addMarker(entity: User | Company): void {
    // Logic untuk menambah marker ke map
    // Akan diimplementasikan di video berikutnya
  }
}
```

**File: index.ts (SETELAH)**
```typescript
/// <reference types="@types/google.maps" />

import { User } from './User';
import { Company } from './Company';
import { CustomMap } from './CustomMap';  // Import CustomMap

const user = new User();
const company = new Company();

// GUNAKAN CustomMap, bukan google.maps.Map langsung!
const map = new CustomMap('map');

// Hanya method yang aman!
map.addMarker(user);
map.addMarker(company);

// Tidak bisa memanggil dangerous methods:
// map.setZoom(100);  // Error: Property does not exist
```

## 5. Ringkasan Design Pattern

```
PROBLEM:
  Google Maps API terlalu besar dan kompleks
  Banyak methods yang belum kita uji
  Bisa break aplikasi jika dipanggil sembarangan

SOLUTION:
  Buat Custom Class yang membungkus Google Maps
  Hanya expose methods yang aman
  Sembunyikan dangerous methods

PATTERN:
  - Encapsulation: Bungkus kompleksitas
  - Facade: Interface sederhana untuk sistem kompleks
  - Black Box: Sembunyikan implementation detail

BENEFIT:
  - Surface area lebih kecil
  - Lebih aman
  - Lebih mudah di-maintain
  - Self-documenting code
```

## Kesimpulan

1. **Surface Area API** harus dikontrol di file utama (index.ts)
2. **Google Maps memiliki 100+ methods** yang belum kita uji - berbahaya!
3. **Encapsulation Pattern** menyembunyikan kompleksitas dan dangerous methods
4. **Custom Map Class** bertindak sebagai Facade yang sederhana dan aman
5. **Hanya expose methods yang aman** seperti `addMarker()`
6. **Black Box concept** - engineer tidak perlu tahu detail implementation

**Poin Utama:** Tujuan bukan untuk membatasi engineer, tapi untuk **melindungi aplikasi** dari penggunaan methods yang belum diuji. Custom Map Class membatasi API surface area hanya pada methods yang sudah kita vet dan verifikasi keamanannya!

**Progress Project:** Rencana implementasi Custom Map sudah siap. Di video berikutnya, kita akan mulai coding Custom Map Class yang sebenarnya dengan constructor dan method `addMarker()`!
