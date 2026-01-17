# Implementasi CustomMap Class dengan Private Modifier

## 1. Inti Pembahasan (TL;DR)

Video ini mengimplementasikan **CustomMap Class** yang membungkus Google Maps API dengan menggunakan **private modifier**. Tujuannya adalah menyembunyikan akses langsung ke Google Map instance sehingga engineer lain tidak bisa memanggil dangerous methods. Constructor menerima parameter `divId` agar class lebih reusable untuk elemen HTML yang berbeda.

## 2. Visualisasi Konsep

### Public vs Private Modifier

```
┌─────────────────────────────────────────────────────────────────┐
│           PUBLIC MODIFIER (DEFAULT)                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  class MapWithPublicProperty {                                 │
│    public googleMap: google.maps.Map;  // ← public modifier    │
│                                                                 │
│    constructor() {                                             │
│      this.googleMap = new google.maps.Map(...);                │
│    }                                                           │
│  }                                                             │
│                                                                 │
│  // Di file lain:                                              │
│  const map = new MapWithPublicProperty();                      │
│  map.googleMap.setZoom(100);  // ✅ BISA diakses!              │
│  map.googleMap.setCenter(null); // ✅ BISA merusak app!        │
│  // ... semua dangerous methods terbuka!                       │
│                                                                 │
│  ❌ BAHAYA: Siapa saja bisa break aplikasi                    │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│           PRIVATE MODIFIER (AMAN)                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  class CustomMap {                                             │
│    private googleMap: google.maps.Map; // ← private modifier   │
│                                                                 │
│    constructor(divId: string) {                                │
│      this.googleMap = new google.maps.Map(                     │
│        document.getElementById(divId),                         │
│        { zoom: 1, center: { lat: 0, lng: 0 } }                 │
│      );                                                        │
│    }                                                           │
│  }                                                             │
│                                                                 │
│  // Di file lain:                                              │
│  const map = new CustomMap('map');                             │
│  map.googleMap.setZoom(100);  // ❌ ERROR: Property is private │
│  // Tidak bisa akses googleMap dari luar class!                │
│                                                                 │
│  ✅ AMAN: Dangerous methods tersembunyi!                       │
└─────────────────────────────────────────────────────────────────┘
```

### Struktur CustomMap Class

```
┌─────────────────────────────────────────────────────────────────┐
│           FILE: CustomMap.ts                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  export class CustomMap {                                      │
│    // PROPERTY - Private (hanya bisa diakses di dalam class)   │
│    private googleMap: google.maps.Map;                         │
│                                                                 │
│    // CONSTRUCTOR - Menerima ID elemen HTML                    │
│    constructor(divId: string) {                                │
│      // Buat Google Map instance                               │
│      this.googleMap = new google.maps.Map(                     │
│        document.getElementById(divId),  // Gunakan divId param │
│        {                                                       │
│          zoom: 1,                                              │
│          center: { lat: 0, lng: 0 }                            │
│        }                                                       │
│      );                                                        │
│    }                                                           │
│                                                                 │
│    // METHODS - (Akan ditambahkan di video berikutnya)        │
│    // addMarker(entity: User | Company): void { ... }         │
│  }                                                             │
│                                                                 │
│  // googleMap HANYA bisa diakses dari dalam class ini!        │
└─────────────────────────────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────────────────────────────┐
│           FILE: index.ts                                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  import { CustomMap } from './CustomMap';                      │
│                                                                 │
│  const map = new CustomMap('map');  // Pass ID elemen HTML     │
│                                                                 │
│  // ❌ Tidak bisa:                                            │
│  // map.googleMap.setZoom(10);  // Error: private property!    │
│                                                                 │
│  // ✅ Yang bisa dilakukan:                                    │
│  // 1. Buat instance CustomMap                                 │
│  // 2. Nanti akan ada method addMarker()                       │
│                                                                 │
│  // API Surface Area SANGAT KECIL & AMAN!                     │
└─────────────────────────────────────────────────────────────────┘
```

### Alur Pengembangan CustomMap

```
LANGKAH 1: Buat File CustomMap.ts
┌─────────────────────────────────────────────────────────────────┐
│  - Export class CustomMap                                       │
│  - Definisi property googleMap dengan tipe google.maps.Map     │
│  - Tandai sebagai PRIVATE                                      │
└─────────────────────────────────────────────────────────────────┘
           ↓
LANGKAH 2: Implementasi Constructor
┌─────────────────────────────────────────────────────────────────┐
│  - Pindahkan kode pembuatan Google Map dari index.ts           │
│  - Terima parameter divId: string                              │
│  - Gunakan document.getElementById(divId) bukan hard-code      │
└─────────────────────────────────────────────────────────────────┘
           ↓
LANGKAH 3: Gunakan di index.ts
┌─────────────────────────────────────────────────────────────────┐
│  - Import CustomMap                                            │
│  - Buat instance: new CustomMap('map')                         │
│  - Pass ID elemen HTML sebagai parameter                       │
│  - Verifikasi private modifier bekerja (coba akses googleMap)  │
└─────────────────────────────────────────────────────────────────┘
           ↓
LANGKAH 4: Test di Browser
┌─────────────────────────────────────────────────────────────────┐
│  - Refresh halaman                                             │
│  - Pastikan peta masih muncul                                  │
│  - Verifikasi tidak ada error di console                       │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Access Modifiers di TypeScript

**Apa itu Access Modifiers?**
- Keywords yang mengontrol siapa yang bisa mengakses property/method
- Ada 3 jenis: `public`, `private`, `protected`
- TypeScript fitur (tidak ada di JavaScript murni)

**1. Public (Default)**
```typescript
class Example {
  public property: string;  // Bisa ditulis atau tidak
  property2: string;       // Default = public

  method() { }             // Default = public
}

// Bisa diakses dari luar:
const ex = new Example();
ex.property = "value";     // ✅ Bisa
ex.method();              // ✅ Bisa
```

**2. Private**
```typescript
class Example {
  private property: string;  // Hanya bisa diakses di dalam class

  constructor() {
    this.property = "value"; // ✅ Bisa (di dalam class)
  }
}

// TIDAK bisa diakses dari luar:
const ex = new Example();
ex.property = "value";     // ❌ Error: Property is private
```

**3. Protected** (akan dipelajari nanti)
- Seperti private, tapi bisa diakses oleh child class

### Konsep B: Kenapa Nama "CustomMap"?

**Alasan instruktur menggunakan "CustomMap":**
- Ingin membedakan dengan `google.maps.Map` yang asli
- Supaya jelas ini adalah class kita sendiri, bukan Google Maps
- Nama "Map" saja bisa membingungkan

**Nama alternatif yang bisa dipakai:**
```typescript
class CustomMap { }    // Dipakai di video (jelas)
class MapWrapper { }   // Juga deskriptif
class GoogleMapWrapper { }  // Lebih spesifik
class MapManager { }   // Bermakna "manages" Google Map
```

**Penting:**
- Nama class harus deskriptif
- Bedakan dengan library pihak ketiga
- Hindari konflik nama

### Konsep C: Private Modifier untuk Encapsulation

**Kenapa googleMap harus private?**

```typescript
class CustomMap {
  private googleMap: google.maps.Map;  // ← PRIVATE!

  constructor(divId: string) {
    this.googleMap = new google.maps.Map(...);

    // ✅ Bisa akses di dalam class
    this.googleMap.setZoom(10);  // OK
  }
}

// Di luar class:
const map = new CustomMap('map');
map.googleMap.setZoom(10);  // ❌ ERROR: Property is private
```

**Manfaat:**
1. **Mencegah akses langsung** ke Google Maps instance
2. **Menyembunyikan kompleksitas** Google Maps API
3. **Memaksa penggunaan method yang aman** (nanti: addMarker)
4. **Mengurangi kemungkinan error** dari penggunaan yang salah

### Konsep D: Constructor Parameter - divId

**Hard-coded vs Parameterized**

**SEBELUM (Hard-coded):**
```typescript
class CustomMap {
  private googleMap: google.maps.Map;

  constructor() {
    // ❌ Selalu pakai ID 'map' - tidak fleksibel
    this.googleMap = new google.maps.Map(
      document.getElementById('map'),  // Hard-coded!
      { zoom: 1, center: { lat: 0, lng: 0 } }
    );
  }
}

// Hanya bisa dipakai untuk elemen dengan ID 'map'
const map1 = new CustomMap();  // Pakai 'map'
const map2 = new CustomMap();  // Pakai 'map' juga (tidak bisa beda!)
```

**SESUDAH (Parameterized):**
```typescript
class CustomMap {
  private googleMap: google.maps.Map;

  constructor(divId: string) {  // ✅ Parameter fleksibel
    this.googleMap = new google.maps.Map(
      document.getElementById(divId),  // Gunakan parameter!
      { zoom: 1, center: { lat: 0, lng: 0 } }
    );
  }
}

// Bisa dipakai untuk elemen BERBEDA:
const map1 = new CustomMap('map');      // Pakai elemen #map
const map2 = new CustomMap('map2');     // Pakai elemen #map2
const map3 = new CustomMap('sidebar-map'); // Pakai elemen #sidebar-map
```

**Manfaat Parameter divId:**
1. **Reusable** - bisa dipakai untuk berbagai elemen
2. **Fleksibel** - tidak terikat ke satu ID tertentu
3. **Generic** - class bisa dipakai di project lain
4. **Clean** - tidak perlu edit class untuk ganti ID

### Konsep E: Type Annotation untuk googleMap Property

**Kenapa perlu type annotation?**

```typescript
class CustomMap {
  // TypeScript perlu tahu tipe dari googleMap
  private googleMap: google.maps.Map;
  //                      ^^^^^^^^^^^^^^^^
  //                      Tipe dari class Google Maps
}
```

**Dari mana tahu typenya?**
- Dari type definition `@types/google.maps`
- Saat membuat instance: `new google.maps.Map(...)`
- `google.maps.Map` adalah class, jadi instance-nya bertipe `google.maps.Map`

**Contoh lain:**
```typescript
class Example {
  property1: string;         // Tipe primitif
  property2: number[];       // Array
  property3: User;           // Class kita sendiri
  property4: google.maps.Map; // Class dari library
}
```

### Konsep F: Verifikasi Private Modifier

**Cara test apakah private bekerja:**

```typescript
// CustomMap.ts
export class CustomMap {
  private googleMap: google.maps.Map;

  constructor(divId: string) {
    this.googleMap = new google.maps.Map(
      document.getElementById(divId),
      { zoom: 1, center: { lat: 0, lng: 0 } }
    );
  }
}

// index.ts
import { CustomMap } from './CustomMap';

const map = new CustomMap('map');

// Coba akses property private:
map.googleMap.setZoom(10);

// TypeScript akan menampilkan error:
// ❌ Property 'googleMap' is private and only accessible within class 'CustomMap'.ts(2341)
```

**Ini membuktikan:**
- Private modifier bekerja dengan baik
- Google Maps instance terlindungi dari akses luar
- Engineer lain tidak bisa break app dengan memanggil dangerous methods

## 4. Bedah Kode & Implementasi

### File Lengkap: CustomMap.ts

```typescript
// Import tidak diperlukan karena googleMaps adalah global variable
// (dari script tag dan type definition)

/// <reference types="@types/google.maps" />

export class CustomMap {
  // Private property - Google Map instance
  // Hanya bisa diakses dari dalam class CustomMap
  private googleMap: google.maps.Map;

  // Constructor - Menerima ID elemen HTML untuk me-render map
  constructor(divId: string) {
    // Initialize Google Map
    this.googleMap = new google.maps.Map(
      // Cari elemen HTML berdasarkan ID yang diberikan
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

  // Method akan ditambahkan di video berikutnya:
  // addMarker(entity: User | Company): void { ... }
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

// Buat instance CustomMap
// Pass ID elemen HTML: 'map'
const map = new CustomMap('map');

console.log('User:', user);
console.log('Company:', company);

// ❌ TIDAK BISA: Property googleMap adalah private
// map.googleMap.setZoom(10);
// Error: Property 'googleMap' is private and only accessible within class 'CustomMap'

// ✅ YANG BISA DILAKUKAN:
// 1. new CustomMap(divId) - Buat map
// 2. (Nanti) addMarker(entity) - Tambah marker
```

### HTML: index.html

```html
<!DOCTYPE html>
<html>
<head>
  <title>Maps App</title>
</head>
<body>
  <!-- Div untuk me-render Google Map -->
  <div id="map" style="height: 400px; width: 100%;"></div>

  <!-- Google Maps SDK -->
  <script src="https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY"></script>

  <!-- Script TypeScript -->
  <script src="./src/index.ts"></script>
</body>
</html>
```

### Penggunaan untuk Multiple Maps

```typescript
// index.ts

import { CustomMap } from './CustomMap';

// Bisa membuat MULTIPLE maps dengan elemen BERBEDA:
const mainMap = new CustomMap('map');           // Di elemen #map
const sidebarMap = new CustomMap('sidebar-map'); // Di elemen #sidebar-map
const fullscreenMap = new CustomMap('fullscreen-map'); // Di elemen #fullscreen-map

// Setiap map independen dan bisa dikontrol
// lewat methods yang akan kita tambahkan nanti
```

## 5. Ringkasan Perubahan

| Aspek | Sebelum CustomMap | Sesudah CustomMap |
|-------|-------------------|-------------------|
| **File** | Logic di index.ts | Logic di CustomMap.ts |
| **Akses Google Map** | Langsung (bahaya) | Indirect lewat CustomMap (aman) |
| **API Surface** | 100+ methods | 1 method (constructor) |
| **Reusability** | Hard-coded ID 'map' | Flexible divId parameter |
| **Safety** | Bisa break app | Dilindungi private modifier |
| **Complexity di index.ts** | Tinggi | Rendah |

## 6. Progress API Surface Area

```
EVOLUSI API SURFACE AREA:

1. TANPA CUSTOM MAP:
   index.ts → User (2 methods) + Company (2 methods) + Google Maps (100+ methods)
   Total: 100+ methods

2. DENGAN CUSTOM MAP (saat ini):
   index.ts → User (2 methods) + Company (2 methods) + CustomMap (1 method: constructor)
   Total: 5 methods

3. DENGAN CUSTOM MAP (nanti setelah addMarker):
   index.ts → User (2 methods) + Company (2 methods) + CustomMap (2 methods: constructor + addMarker)
   Total: 6 methods

REDUKSI: 100+ → 6 methods (penurunan 94%!)
```

## Kesimpulan

1. **Private Modifier** menyembunyikan googleMap dari akses luar class
2. **Constructor Parameter divId** membuat class fleksibel dan reusable
3. **Encapsulation** berhasil diterapkan - dangerous methods tersembunyi
4. **Type Annotation** `google.maps.Map` memberikan type safety
5. **API Surface Area** berkurang drastis dari 100+ ke hanya 5 methods
6. **Class lebih reusable** untuk berbagai elemen HTML

**Poin Utama:** Private modifier adalah kunci untuk **encapsulation**. Dengan menjadikan googleMap sebagai private, kita berhasil menyembunyikan kompleksitas Google Maps API dan membatasi akses hanya melalui methods yang aman yang akan kita sediakan (addMarker).

**Progress Project:** CustomMap Class sudah terbentuk dengan private googleMap property. Map berhasil ditampilkan di browser. Di video berikutnya, kita akan menambahkan method `addMarker()` untuk menampilkan User dan Company sebagai marker di peta!
