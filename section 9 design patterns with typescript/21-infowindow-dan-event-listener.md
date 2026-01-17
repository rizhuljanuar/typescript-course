# InfoWindow dan Event Listener - Menampilkan Popup saat Marker Diklik

## 1. Inti Pembahasan (TL;DR)

Video ini menambahkan fitur **InfoWindow** - popup yang muncul saat marker diklik. Kita belajar menggunakan **Google Maps InfoWindow API** untuk menampilkan informasi dengan mengombinasikan **Marker**, **InfoWindow**, dan **Event Listener**. Untuk saat ini, InfoWindow menampilkan teks generik "Hi there" tanpa informasi spesifik tentang User atau Company.

## 2. Visualisasi Konsep

### Alur Kerja InfoWindow

```
┌─────────────────────────────────────────────────────────────────┐
│           ALUR KERJA INFOWINDOW                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. MARKER DIBUAT                                              │
│     ↓                                                           │
│     new google.maps.Marker({ ... })                             │
│                                                                 │
│  2. EVENT LISTENER DITAMBAHKAN                                  │
│     ↓                                                           │
│     marker.addListener('click', function) { ... }               │
│                                                                 │
│  3. USER KLIK MARKER                                           │
│     ↓                                                           │
│     🖱️ Click event triggered!                                   │
│                                                                 │
│  4. INFOWINDOW DIBUAT                                           │
│     ↓                                                           │
│     new google.maps.InfoWindow({ content: 'Hi there' })         │
│                                                                 │
│  5. INFOWINDOW DIBUKA DI ATAS MARKER                            │
│     ↓                                                           │
│     infoWindow.open(map, marker)                                │
│                                                                 │
│  6. POPUP MUNCUL!                                              │
│     ┌─────────────────┐                                        │
│     │   Hi there!     │ ← InfoWindow dengan content            │
│     └─────────────────┘                                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Komponen InfoWindow

```
┌─────────────────────────────────────────────────────────────────┐
│           KOMPONEN INFOWINDOW                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. MARKER                                                      │
│     ┌────────────────────────────────────┐                    │
│     │           📍 Marker               │                    │
│     │  (Clickable point di map)          │                    │
│     └────────────────────────────────────┘                    │
│                     │                                            │
│                     │ addEventListener('click', ...)            │
│                     ▼                                            │
│  2. EVENT LISTENER                                              │
│     ┌────────────────────────────────────┐                    │
│     │  Menunggu user klik marker          │                    │
│     │  Saat diklik → jalankan function    │                    │
│     └────────────────────────────────────┘                    │
│                     │                                            │
│                     │ Function dijalankan                      │
│                     ▼                                            │
│  3. INFOWINDOW                                                   │
│     ┌────────────────────────────────────┐                    │
│     │  ┌──────────────────────────┐    │                    │
│     │  │       Content: HTML       │    │                    │
│     │  │       atau String         │    │                    │
│     │  └──────────────────────────┘    │                    │
│     │  ┌──────────────────────────┐    │                    │
│     │  │       Hi there!           │    │                    │
│     │  └──────────────────────────┘    │                    │
│     │                                    │                    │
│     │  Popup window dengan informasi     │                    │
│     └────────────────────────────────────┘                    │
│                     │                                            │
│                     │ infoWindow.open(map, marker)             │
│                     ▼                                            │
│  4. RESULT                                                       │
│     ┌────────────────────────────────────┐                    │
│     │            🗺️ Google Map           │                    │
│     │                                      │                    │
│     │              📍                     │                    │
│     │          ┌─────────┐               │                    │
│     │          │Hi there!│ ← Popup muncul!│                    │
│     │          └─────────┘               │                    │
│     └────────────────────────────────────┘                    │
└─────────────────────────────────────────────────────────────────┘
```

### Type Definition - InfoWindowOptions

```
┌─────────────────────────────────────────────────────────────────┐
│           TYPE DEFINITION: InfoWindowOptions                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  // Cmd/Ctrl + Click pada "InfoWindow"                         │
│                                                                 │
│  class InfoWindow {                                             │
│    constructor(options?: InfoWindowOptions);                    │
│    //           ^^^^^^^^^^^^^^^^^^                             │
│    //           Options untuk customize InfoWindow              │
│                                                                 │
│    open(map: Map | StreetViewPanorama, anchor?: Marker): void; │
│  }                                                             │
│                                                                 │
│  // Cmd/Ctrl + Click pada "InfoWindowOptions"                   │
│                                                                 │
│  interface InfoWindowOptions {                                  │
│    content?: string | Node;         ← PROPERTY YANG KITA PAKAI  │
│    //                                                                 │
│    // Banyak optional properties lain:                         │
│    // ariaAccessible?: boolean;                                │
│    // disableAutoPan?: boolean;                                │
│    // maxWidth?: number;                                       │
│    // minWidth?: number;                                       │
│    // pixelOffset?: Size;                                      │
│    // position?: LatLng;                                       │
│    // zIndex?: number;                                         │
│    // ... dan banyak lagi                                      │
│  }                                                             │
│                                                                 │
│  YANG KITA GUNAKAN:                                            │
│  new google.maps.InfoWindow({                                  │
│    content: 'Hi there'  ← String/plain HTML                    │
│  });                                                           │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: InfoWindow API

**Apa itu InfoWindow?**
- Popup window yang muncul di atas Google Map
- Biasanya berisi informasi tentang marker yang diklik
- Bisa berisi teks, HTML, atau elemen DOM
- Dapat dicustomize (size, position, style, dll)

**Cara kerja dasar:**
```typescript
// 1. Buat InfoWindow dengan content
const infoWindow = new google.maps.InfoWindow({
  content: 'Hello World!'
});

// 2. Buka InfoWindow di atas marker
infoWindow.open(map, marker);
```

**Komponen penting:**
1. **content** - Teks/HTML yang ditampilkan (WAJIB)
2. **open()** - Method untuk membuka popup
3. **map** - Map tempat InfoWindow ditampilkan
4. **anchor/marker** - Marker di atasnya InfoWindow muncul

### Konsep B: Event Listener pada Marker

**Apa itu Event Listener?**
- Function yang "mendengarkan" event tertentu
- Menunggu user melakukan sesuatu (klik, hover, drag, dll)
- Menjalankan function saat event terjadi

**Syntax Google Maps Event Listener:**
```typescript
marker.addListener('click', function() {
  // Code yang dijalankan saat marker diklik
});
```

**Event umum di Google Maps:**
```typescript
// Click event
marker.addListener('click', () => { });

// Double click event
marker.addListener('dblclick', () => { });

// Right click event
marker.addListener('rightclick', () => { });

// Mouse over event
marker.addListener('mouseover', () => { });

// Mouse out event
marker.addListener('mouseout', () => { });

// Drag event
marker.addListener('drag', () => { });
```

### Konsep C: Dua Pendekatan Implementasi

**Pendekatan 1 - Buat InfoWindow di luar event handler:**
```typescript
// InfoWindow dibuat di awal
const infoWindow = new google.maps.InfoWindow({
  content: 'Hi there'
});

marker.addListener('click', () => {
  // Hanya membuka InfoWindow yang sudah ada
  infoWindow.open(map, marker);
});
```

**Pendekatan 2 - Buat InfoWindow di dalam event handler:**
```typescript
marker.addListener('click', () => {
  // InfoWindow dibuat setiap kali marker diklik
  const infoWindow = new google.maps.InfoWindow({
    content: 'Hi there'
  });
  
  infoWindow.open(map, marker);
});
```

**Perbedaan:**
- **Pendekatan 1:** InfoWindow dibuat sekali, lebih efisien jika banyak marker
- **Pendekatan 2:** InfoWindow dibuat baru setiap klik, lebih fleksibel untuk content dinamis

**Yang dipakai di video:** Pendekatan 2 (lebih mudah dimengerti)

### Konsep D: Mengakses Type Definition File

**Cara mencari InfoWindow:**

**Step 1:** Buka file CustomMap.ts
```typescript
// Cmd/Ctrl + Click pada "google.maps.Map"
export class CustomMap {
  private googleMap: google.maps.Map;  ← Klik di sini
}
```

**Step 2:** Cari class InfoWindow
```typescript
// Di file: node_modules/@types/google.maps/index.d.ts
// Search: "InfoWindow"

class InfoWindow {
  constructor(options?: InfoWindowOptions);
  // ...
}
```

**Step 3:** Lihat interface InfoWindowOptions
```typescript
// Cmd/Ctrl + Click pada "InfoWindowOptions"

interface InfoWindowOptions {
  content?: string | Node;
  ariaAccessible?: boolean;
  disableAutoPan?: boolean;
  maxWidth?: number;
  // ... banyak lagi
}
```

**Manfaat Type Definition:**
- Tidak perlu buka dokumentasi online
- Lihat semua available options sekaligus
- Dapat type checking dan auto-completion
- Lebih cepat dari searching di web

### Konsep E: Method open() - Map dan Anchor

**Signature method open():**
```typescript
infoWindow.open(
  map: Map | StreetViewPanorama,  // Parameter 1: Map atau StreetView
  anchor?: Marker                  // Parameter 2: Marker (optional)
): void;
```

**Penjelasan parameter:**
1. **Map** - Map tempat InfoWindow ditampilkan
2. **Anchor/Marker** - Marker di atasnya InfoWindow muncul

**Contoh:**
```typescript
// Dengan anchor marker
infoWindow.open(map, marker);
// InfoWindow muncul tepat di atas marker

// Tanpa anchor (menggunakan position)
const infoWindow = new google.maps.InfoWindow({
  content: 'Hello',
  position: { lat: -6.2088, lng: 106.8456 }
});
infoWindow.open(map);
// InfoWindow muncul di koordinat yang ditentukan
```

### Konsep F: Content Property - String atau Node

**Content bisa berupa:**

**1. Plain String:**
```typescript
const infoWindow = new google.maps.InfoWindow({
  content: 'Hello World!'
});
```

**2. HTML String:**
```typescript
const infoWindow = new google.maps.InfoWindow({
  content: '<div><h1>User Info</h1><p>Name: John</p></div>'
});
```

**3. DOM Node:**
```typescript
const div = document.createElement('div');
div.innerHTML = '<h1>User Info</h1>';

const infoWindow = new google.maps.InfoWindow({
  content: div
});
```

**Saat ini kita pakai plain string:**
```typescript
content: 'Hi there'  // Simple text
```

**Nanti akan di-upgrade ke HTML dengan info User/Company**

## 4. Bedah Kode & Implementasi

### File: CustomMap.ts - Update addMarker()

```typescript
/// <reference types="@types/google.maps" />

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

  addMarker(mappable: Mappable): void {
    // STEP 1: Buat Marker dan simpan di variable
    const marker = new google.maps.Marker({
      map: this.googleMap,
      position: {
        lat: mappable.location.latitude,
        lng: mappable.location.longitude
      }
    });

    // STEP 2: Tambah Event Listener untuk click event
    marker.addListener('click', () => {
      // STEP 3: Buat InfoWindow di dalam event handler
      const infoWindow = new google.maps.InfoWindow({
        content: 'Hi there'  // Content sederhana untuk saat ini
      });

      // STEP 4: Buka InfoWindow di atas marker
      infoWindow.open(this.googleMap, marker);
      //             ^^^^^^^^^^^^^^  ^^^^^^
      //             Map untuk         Marker untuk
      //             menampilkan      anchor (posisi)
    });
  }
}
```

### File: index.ts - Tidak Berubah

```typescript
/// <reference types="@types/google.maps" />

import { User } from './User';
import { Company } from './Company';
import { CustomMap } from './CustomMap';

const user = new User();
const company = new Company();

const map = new CustomMap('map');

// Add markers
map.addMarker(user);
map.addMarker(company);

// Hasil:
// - Dua marker muncul di peta
// - Klik marker → InfoWindow muncul dengan "Hi there"
```

### Breakdown Kode

```typescript
// Bagian 1: Marker creation dengan variable
const marker = new google.maps.Marker({
  map: this.googleMap,
  position: {
    lat: mappable.location.latitude,
    lng: mappable.location.longitude
  }
});
// ^^^^
// Simpan reference ke marker untuk dipakai di event listener

// Bagian 2: Event Listener
marker.addListener('click', () => {
  //                    ^^^^^
  //                    Event yang didengarkan
  //
  //                  () => { }
  //                  Arrow function yang dijalankan saat klik
});

// Bagian 3: InfoWindow creation
const infoWindow = new google.maps.InfoWindow({
  content: 'Hi there'
  // ^^^^^^^^^^^^^^
  // String yang ditampilkan di popup
});

// Bagian 4: Open InfoWindow
infoWindow.open(this.googleMap, marker);
//             ^^^^^^^^^^^^^^  ^^^^^^
//             Parameter 1:     Parameter 2:
//             Map tempat       Marker anchor
//             InfoWindow       (posisi popup)
//             ditampilkan
```

## 5. Testing - Verifikasi di Browser

```
Buka Browser → Developer Tools → Refresh Halaman

Pengujian:
1. Peta Google Maps muncul ✅
2. Dua marker muncul (User dan Company) ✅
3. Klik marker User → Popup "Hi there" muncul ✅
4. Klik marker Company → Popup "Hi there" muncul ✅
5. Tutup popup → Bisa klik lagi untuk munculkan lagi ✅

Expected Behavior:
┌─────────────────────────────────────────────┐
│          🗺️ Google Map                     │
│                                             │
│      📍 (klik marker ini)                  │
│          ↓                                  │
│      ┌──────────┐                           │
│      │ Hi there!│ ← InfoWindow muncul!     │
│      └──────────┘                           │
└─────────────────────────────────────────────┘

Current Limitation:
- InfoWindow SAMA untuk User dan Company
- Tidak ada informasi spesifik
- Kita tidak tahu marker mana untuk User/Company
```

## 6. Ringkasan API yang Dipelajari

| Google Maps API | Keterangan | Contoh |
|-----------------|------------|--------|
| `google.maps.InfoWindow` | Class untuk membuat popup | `new google.maps.InfoWindow(...)` |
| `InfoWindowOptions` | Interface options untuk InfoWindow | `{ content: 'Hi there' }` |
| `content` | Property untuk teks/HTML popup | `content: '<h1>Hello</h1>'` |
| `open()` | Method untuk membuka InfoWindow | `infoWindow.open(map, marker)` |
| `addListener()` | Method untuk tambah event listener | `marker.addListener('click', fn)` |
| `'click'` | Event type untuk klik mouse | `'click'`, `'dblclick'`, dll |

## 7. Progress Feature

```
STATUS FITUR SAAT INI:

✅ Google Map berhasil ditampilkan
✅ Marker User dan Company muncul
✅ InfoWindow muncul saat marker diklik
✅ Event listener berfungsi dengan baik

❌ InfoWindow belum menampilkan informasi spesifik
❌ Content masih generik ("Hi there")
❌ Tidak ada perbedaan antara User dan Company

NEXT VIDEO:
  - Upgrade InfoWindow dengan info spesifik
  - Menampilkan nama User/Company
  - Menambah informasi location
```

## Kesimpulan

1. **InfoWindow** adalah popup untuk menampilkan informasi marker
2. **Event Listener** memungkinkan interaksi - mendengarkan klik pada marker
3. **Type Definition File** membantu memahami API tanpa perlu dokumentasi online
4. **InfoWindowOptions** interface memiliki banyak optional properties untuk customisasi
5. **Method open()** membutuhkan dua parameter: map dan anchor marker
6. **Content property** bisa berupa string, HTML, atau DOM node

**Poin Utama:** Ini adalah **foundation** untuk fitur InfoWindow yang lebih kompleks. Saat ini InfoWindow berhasil muncul dengan teks generik. Di video berikutnya, kita akan **upgrade** InfoWindow untuk menampilkan informasi spesifik tentang User (nama) atau Company (companyName dan catchPhrase) - sehingga setiap popup akan unik dan informatif!

**Progress Project:** Interaktifitas peta meningkat! User sekarang bisa klik marker untuk melihat informasi (meskipun masih generik). Alur kerja **Marker → Event Listener → InfoWindow → Open** sudah berfungsi dengan sempurna!
