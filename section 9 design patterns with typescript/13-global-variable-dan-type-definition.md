# Global Variable dan Type Definition untuk Google Maps

## 1. Inti Pembahasan (TL;DR)

Video ini menjelaskan bagaimana Google Maps SDK yang di-load via **script tag** membuat **global variable** bernama `google` yang bisa diakses di mana saja tanpa import. Masalahnya, TypeScript tidak otomatis tahu tentang global variable ini, jadi kita perlu menginstall **Type Definition File** (`@types/google.maps`) agar TypeScript mengerti struktur object `google` dan memberikan auto-completion.

## 2. Visualisasi Konsep

### Perbedaan Import Module vs Global Variable

```
┌─────────────────────────────────────────────────────────────────┐
│           METODE 1: NPM MODULE (biasa)                          │
├─────────────────────────────────────────────────────────────────┤
                                                                 │
│  // File: package.json                                          │
│  {                                                              │
│    "dependencies": {                                            │
│      "faker": "^5.5.3"                                          │
│    }                                                            │
│  }                                                              │
│                                                                 │
│  // File: someFile.ts                                          │
│  import faker from 'faker';  ← HARUS import dulu!              │
│                                                                 │
│  const name = faker.name.firstName();                          │
│                                                                 │
│  ✅ TypeScript otomatis tahu (dari node_modules/@types)       │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│           METODE 2: SCRIPT TAG (Google Maps)                   │
├─────────────────────────────────────────────────────────────────┤
                                                                 │
│  <!-- File: index.html -->                                      │
│  <script src="https://maps.googleapis.com/maps/api/js          │
│   ?key=YOUR_API_KEY"></script>  ← Di-load di HTML              │
│                                                                 │
│  // File: someFile.ts                                          │
│  const map = new google.maps.Map(...);  ← TANPA import!        │
│                 ^^^^^^                                          │
│                 Global variable (tersedia di mana saja)         │
│                                                                 │
│  ❌ TypeScript TIDAK otomatis tahu                             │
│  ❌ Perlu type definition manual!                              │
└─────────────────────────────────────────────────────────────────┘
```

### Masalah dan Solusi TypeScript

```
┌─────────────────────────────────────────────────────────────────┐
│                  MASALAH DI TYPESCRIPT                         │
├─────────────────────────────────────────────────────────────────┤
                                                                 │
│  // File: index.ts                                             │
│                                                                 │
│  const map = new google.maps.Map(...);                         │
│                ^^^^^^                                          │
│                                                                 │
│  ❌ ERROR: Cannot find name 'google'.ts(2304)                 │
│                                                                 │
│  Kenapa?                                                       │
│  - Google Maps SDK membuat global variable di runtime          │
│  - TypeScript tidak tahu saat compile time                     │
│  - Tidak ada import statement yang memberi tahu TypeScript     │
└─────────────────────────────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────────────────────────────┐
│                  SOLUSI: Type Definition                       │
├─────────────────────────────────────────────────────────────────┤
                                                                 │
│  $ npm install @types/google.maps                              │
│                                                                 │
│  /// <reference types="@types/google.maps" />  ← Di index.ts   │
│                                                                 │
│  const map = new google.maps.Map(...);                         │
│                ^^^^^^                                          │
│                                                                 │
│  ✅ TIDAK ADA ERROR!                                           │
│                                                                 │
│  Kenapa?                                                       │
│  - Type definition memberi tahu TypeScript tentang `google`    │
│  - TypeScript sekarang tahu struktur object `google`           │
│  - Auto-completion dan type checking bekerja!                  │
└─────────────────────────────────────────────────────────────────┘
```

### Alur Verifikasi Google Maps Global Variable

```
STEP 1: Verifikasi di Browser Console
┌─────────────────────────────────────────────────────────────────┐
│  Buka Browser → F12 (Chrome DevTools) → Console                │
│                                                                 │
│  Ketik: google                                                 │
│  Output: Object { maps: {...}, ... }                           │
│                                                                 │
│  ✅ Jika muncul object → Google Maps sudah ter-load dengan    │
│      benar                                                     │
│  ❌ Jika error "google is not defined" → Ada masalah setup    │
└─────────────────────────────────────────────────────────────────┘
           ↓
STEP 2: Install Type Definition
┌─────────────────────────────────────────────────────────────────┐
│  $ npm install @types/google.maps                              │
│                                                                 │
│  + @types/google.maps@3.x.x                                    │
│  added 1 package in xs                                          │
└─────────────────────────────────────────────────────────────────┘
           ↓
STEP 3: Verifikasi di TypeScript
┌─────────────────────────────────────────────────────────────────┐
│  // File: index.ts                                             │
│                                                                 │
│  /// <reference types="@types/google.maps" />                  │
│                                                                 │
│  const map = new google.maps.Map(...);                         │
│                ^^^^^^                                          │
│                Hover → Menampilkan type information            │
│                                                                 │
│  ✅ Tidak ada error "Cannot find name 'google'"               │
│  ✅ Auto-completion bekerja saat ketik "google."              │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Global Variable dari Script Tag

**Apa itu Global Variable?**
- Variable yang bisa diakses dari mana saja di aplikasi
- Tidak perlu import statement
- Dibuat secara otomatis oleh script yang di-load via script tag

**Contoh Global Variable yang umum:**
```javascript
// Di browser, ini semua global variables:
console
window
document
google  // Setelah load Google Maps SDK
```

**Bagaimana Google Maps Membuat Global Variable?**
```html
<!-- Di file HTML -->
<script src="https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY"></script>

<!-- Script ini melakukan kira-kira: -->
<script>
window.google = {
  maps: {
    Map: class Map { ... },
    Marker: class Marker { ... },
    // ... ratusan class lain
  }
  // ... property lain
};
</script>
```

### Konsep B: Masalah dengan TypeScript

**TypeScript adalah Compile-Time Language:**
- TypeScript memeriksa kode saat ditulis, bukan saat di-run
- TypeScript tidak tahu apa yang terjadi di runtime
- TypeScript hanya tahu dari import statement dan type definitions

**Masalahnya:**
```typescript
// Di browser (runtime), google ada:
console.log(google); // Object { maps: {...} }

// Tapi di TypeScript (compile-time), google tidak dikenal:
const map = new google.maps.Map(...);
//            ^^^^^^
//            ERROR: Cannot find name 'google'
```

**Kenapa Error?**
- Tidak ada `import google from '...'` statement
- Tidak ada type definition yang memberi tahu TypeScript
- TypeScript menganggap `google` adalah undefined

### Konsep C: Type Definition untuk Global Variable

**Apa yang Dilakukan Type Definition?**
Type definition file untuk Google Maps memberi tahu TypeScript:

```typescript
// Di dalam @types/google.maps (disederhanakan):

// "Hey TypeScript, ada global variable bernama google"
declare var google: {
  // Variable ini punya property bernama "maps"
  maps: {
    // Di dalam maps, ada class bernama "Map"
    Map: {
      new(element: HTMLElement, options?: MapOptions): Map;
      // ... constructor definition
    },

    // Ada juga class "Marker"
    Marker: {
      new(options?: MarkerOptions): Marker;
      // ... constructor definition
    },

    // ... ratusan definisi lain
  },

  // ... property lain dari google
};
```

**Hasilnya:**
```typescript
// TypeScript sekarang mengerti:
const map = new google.maps.Map(...);
//            ^^^^^^ ← Dikenal sebagai namespace
//                  ^^^ ← Dikenal sebagai property
//                      ^^^ ← Dikenal sebagai class

// Auto-completion bekerja:
google.    // Ketik titik → muncul: maps, maps3, ...
google.maps.   // Ketik titik → muncul: Map, Marker, LatLng, ...
```

### Konsep D: Namespace (Akan Dipelajari Nanti)

**Di video disebutkan:**
- `google` disebut sebagai "namespace"
- Akan dipelajari lebih detail nanti di course

**Sekarang cukup tahu:**
- Namespace = cara mengelompokkan kode terkait
- `google.maps` adalah namespace
- `google.maps.Map` adalah class di dalam namespace tersebut

### Konsep E: Menggunakan Type Definition sebagai Dokumentasi

**Cara mengecek Type Definition:**
1. Tulis `google` di kode
2. Tekan `Cmd` (Mac) atau `Ctrl` (Windows)
3. Klik pada `google`
4. Akan dibawa ke file type definition

**Isi Type Definition sebagai Dokumentasi:**
```typescript
// Saat klik google, kita akan lihat:
declare namespace google {
  namespace maps {
    class Map {
      // Constructor
      constructor(mapDiv: Element | null, opts?: MapOptions): Map;

      // Methods
      getBounds(): LatLngBounds | null;
      getCenter(): LatLng;
      getZoom(): number;
      setCenter(center: LatLng|LatLngLiteral): void;
      setZoom(zoom: number): void;
      // ... banyak method lain
    }

    class Marker {
      constructor(opts?: MarkerOptions): Marker;
      getMap(): Map;
      setMap(map: Map|null): void;
      // ... banyak method lain
    }

    // ... banyak class lain
  }
}
```

**Manfaat:**
- Bisa melihat semua method yang tersedia
- Bisa melihat parameter yang dibutuhkan
- Bisa melihat return type dari setiap method
- Lebih lengkap dari dokumentasi online!

### Konsep F: Naming Convention @types

**Pattern umum:**
- Nama package type definition: `@types/[nama_library]`
- Contoh untuk Faker: `@types/faker`
- Contoh untuk Google Maps: `@types/google.maps` (dengan titik!)

**Cara mencari di NPM:**
1. Buka: https://www.npmjs.com/
2. Search: `@types/google.maps`
3. Pastikan nama di dokumentasi sesuai

**Kenapa `google.maps` bukan `googlemaps`?**
- Nama teknis di DefinitelyTyped project adalah `google.maps`
- Harus sesuai persis dengan nama di npm!

## 4. Bedah Kode & Implementasi

### Step 1: Verifikasi Google Maps di Browser

```javascript
// Buka Chrome DevTools → Console
// Ketik:

google

// Output yang diharapkan:
// Object {
//   maps: {
//     Map: class Map { ... },
//     Marker: class Marker { ... },
//     LatLng: class LatLng { ... },
//     ... dan ratusan class lain
//   },
//   maps3: { ... },
//   ... property lain
// }

// Jika error:
// "Uncaught ReferenceError: google is not defined"
// → Ada masalah dengan script tag atau API key
```

### Step 2: Install Type Definition

```bash
# Install type definition untuk Google Maps
$ npm install @types/google.maps

# Output yang diharapkan:
# npm notice created a lockfile as package-lock.json
# npm WARN typescript@4.x.x has no peer dependencies.
# + @types/google.maps@3.x.x
# added 1 package, and audited xxx packages in xs
```

### Step 3: Tambahkan Triple-Slash Directive

**File: index.ts**

```typescript
/// <reference types="@types/google.maps" />
// ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
// Triple-slash directive di BARIS PERTAMA!

// Import class kita
import { User } from './User';
import { Company } from './Company';

// Sekarang google dikenal oleh TypeScript!
const map = new google.maps.Map(
  document.getElementById('map'),
  {
    center: { lat: 0, lng: 0 },
    zoom: 1
  }
);
```

### Step 4: Verifikasi Auto-Completion

```typescript
// Coba ketik ini di VS Code:

google.     // Muncul dropdown dengan: maps, maps3, ...

google.maps.  // Muncul dropdown dengan: Map, Marker, LatLng, ...

google.maps.Map  // Hover → menampilkan informasi class
```

### Step 5: Inspect Type Definition

```typescript
// Klik kanan pada "google" → Go to Definition
// Atau: Cmd/Ctrl + Click pada "google"

// Akan dibawa ke file: node_modules/@types/google.maps/index.d.ts

// Isinya (disederhanakan):
declare namespace google {
  namespace maps {
    class Map {
      constructor(mapDiv: Element | null, opts?: MapOptions): Map;
      // ... banyak definisi method
    }

    class Marker {
      constructor(opts?: MarkerOptions): Marker;
      // ... banyak definisi method
    }

    // ... ratusan class lain
  }
}
```

## 5. Perbandingan: Sebelum vs Sesudah Type Definition

### Sebelum Type Definition

```typescript
// index.ts

import { User } from './User';
import { Company } from './Company';

const user = new User();
const company = new Company();

// ❌ ERROR: Cannot find name 'google'.ts(2304)
const map = new google.maps.Map(
  document.getElementById('map'),
  {
    center: { lat: 0, lng: 0 },
    zoom: 1
  }
);

// Tidak ada auto-completion saat ketik "google."
// TypeScript tidak tahu method apa yang tersedia
```

### Sesudah Type Definition

```typescript
/// <reference types="@types/google.maps" />

import { User } from './User';
import { Company } from './Company';

const user = new User();
const company = new Company();

// ✅ Tidak ada error! TypeScript mengenali google
const map = new google.maps.Map(
  document.getElementById('map'),
  {
    center: { lat: 0, lng: 0 },
    zoom: 1
  }
);

// Auto-completion bekerja:
// google. → muncul maps, maps3, ...
// google.maps. → muncul Map, Marker, LatLng, ...
```

## 6. Ringkasan Alur Kerja

```
1. Load Google Maps SDK di HTML (script tag)
   ↓
2. Global variable "google" tersedia di browser
   ↓
3. Verifikasi di browser console: ketik "google"
   ↓
4. Install type definition: npm install @types/google.maps
   ↓
5. Tambahkan triple-slash directive di index.ts
   ↓
6. TypeScript sekarang mengerti global variable "google"
   ↓
7. Auto-completion dan type checking bekerja!
   ↓
8. Bisa gunakan Cmd/Ctrl + Click untuk inspect type definition
```

## Kesimpulan

1. **Global Variable** dibuat oleh script tag di HTML, tersedia di mana saja tanpa import
2. **TypeScript tidak otomatis tahu** tentang global variable yang dibuat di runtime
3. **Type Definition File** memberi tahu TypeScript tentang global variable tersebut
4. **@types/google.maps** adalah type definition resmi untuk Google Maps SDK
5. **Triple-Slash Directive** diperlukan untuk menghubungkan TypeScript dengan type definition
6. **Auto-Completion** bekerja setelah type definition terinstall

**Poin Utama:** Script tag membuat global variable di runtime, tapi TypeScript butuh type definition untuk memahaminya di compile time. Install `@types/google.maps` adalah jembatan antara keduanya!

**Progress Project:** Sekarang TypeScript sudah mengerti Google Maps SDK. Di video berikutnya, kita akan membuat map yang sebenarnya muncul di layar!
