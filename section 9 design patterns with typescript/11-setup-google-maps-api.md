# Setup Google Maps API untuk Project TypeScript

## 1. Inti Pembahasan (TL;DR)

Video ini menjelaskan cara **setup Google Maps API** yang diperlukan untuk menampilkan peta di aplikasi kita. Prosesnya meliputi: membuat project di Google Developers Console, mengaktifkan Maps JavaScript API, membuat API Key, dan mengintegrasikan Google Maps SDK ke file HTML menggunakan script tag. Tujuan akhirnya adalah kita bisa menampilkan user dan company sebagai marker di peta.

## 2. Visualisasi Konsep

### Alur Lengkap Setup Google Maps API

```
┌─────────────────────────────────────────────────────────────────┐
│            STEP 1: Google Developers Console                    │
├─────────────────────────────────────────────────────────────────┤
│  1. Buka: console.cloud.google.com                             │
│  2. Login dengan Google Account                                 │
│  3. Buat Project Baru:                                          │
│     - Klik dropdown di kiri atas                                │
│     - Pilih "New Project"                                       │
│     - Beri nama (opsional)                                      │
│     - Klik "Create"                                             │
│     - TUNGGU spinner selesai (penting!)                         │
└─────────────────────────────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────────────────────────────┐
│            STEP 2: Enable Maps JavaScript API                  │
├─────────────────────────────────────────────────────────────────┤
│  1. Navigation menu (kiri atas) → APIs & Services              │
│  2. Pilih "Library"                                             │
│  3. Cari: "Maps JavaScript API" (HARUS persis!)                │
│  4. Klik "Maps JavaScript API"                                  │
│  5. Klik tombol "Enable"                                        │
│                                                                 │
│  ⚠️ Hati-hati: Ada 15 jenis Maps API, jangan salah pilih!      │
│     - Maps JavaScript API ✅ (yang kita butuh)                 │
│     - Maps Embed API ❌                                         │
│     - Maps Static API ❌                                        │
└─────────────────────────────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────────────────────────────┐
│            STEP 3: Generate API Key                            │
├─────────────────────────────────────────────────────────────────┤
│  1. Navigation menu → APIs & Services → Credentials           │
│  2. Klik "Create Credentials" (tengah layar)                   │
│  3. Pilih "API key"                                             │
│  4. API Key akan muncul! Copy dan simpan                        │
│                                                                 │
│  Contoh API Key:                                                │
│  AIzaSyBdSaG12x45E8hF9kL3mN6oP7qR8sT9uV0w                       │
└─────────────────────────────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────────────────────────────┐
│            STEP 4: Integrate ke HTML                           │
├─────────────────────────────────────────────────────────────────┤
│  Tambahkan script tag di index.html:                            │
│                                                                 │
│  <script src="https://maps.googleapis.com/maps/api/js           │
│   ?key=AIzaSyBdSaG12x45E8hF9kL3mN6oP7qR8sT9uV0w">              │
│  </script>                                                       │
│  <!-- Letakkan DI ATAS script tag yang sudah ada -->            │
│                                                                 │
│  ⚠️ URL harus PERSIS sama dengan format di atas!               │
└─────────────────────────────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────────────────────────────┐
│            STEP 5: Verifikasi di Browser                       │
├─────────────────────────────────────────────────────────────────┤
│  1. Buka aplikasi di browser                                     │
│  2. Buka Chrome Console (F12)                                   │
│  3. Cek error:                                                  │
│     - Jika ada error "API key not added" → Ada masalah key      │
│     - Jika ada 404 → Salah URL script                           │
│  4. Buka Network Tab → JS → Cari request "js?key=..."          │
│  5. Pastikan status: 200 OK                                     │
└─────────────────────────────────────────────────────────────────┘
```

### Perbedaan Integrasi: NPM vs Script Tag

```
┌─────────────────────────────────────────────────────────────────┐
│           METODE 1: NPM Module                                 │
│           (tidak digunakan untuk Google Maps)                  │
├─────────────────────────────────────────────────────────────────┤
│  $ npm install @types/google-maps                              │
│  import maps from '@types/google-maps';                        │
│                                                                 │
│  ✅ Pro: Type definition otomatis                              │
│  ❌ Kontra: Lebih kompleks setup-nya                           │
│  ❌ Kontra: Google Maps tidak terlalu cocok dengan npm         │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│           METODE 2: Script Tag                                 │
│           (yang kita gunakan)                                  │
├─────────────────────────────────────────────────────────────────┤
│  <script src="https://maps.googleapis.com/maps/api/js          │
│   ?key=YOUR_API_KEY"></script>                                 │
│                                                                 │
│  ✅ Pro: Jauh lebih mudah                                      │
│  ✅ Pro: Cara resmi dari Google                                │
│  ✅ Pro: Belajar tentang global variable di TypeScript         │
│  ❌ Kontra: Perlu setup type definition manual (nanti)        │
└─────────────────────────────────────────────────────────────────┘
```

### Struktur URL Google Maps SDK

```
https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY
│       │                           │          │
│       │                           │          └─ Parameter: API Key
│       │                           └───────────── File: JavaScript SDK
│       └───────────────────────────────────────── Domain: Google Maps API
└───────────────────────────────────────────────── Protocol: HTTPS
```

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Mengapa Perlu Google Maps API?

**Tujuan Project:**
- Menampilkan lokasi User dan Company sebagai marker di peta
- Google Maps adalah solusi standar untuk mapping
- Butuh API Key untuk akses ke Google Maps service

**API Key itu apa?**
- Seperti "password" atau "kunci akses" ke Google Maps
- Mengidentifikasi project kita ke Google
- Memungkinkan Google memonitor usage (quota, billing)
- Gratis untuk penggunaan basic (tanpa billing untuk project ini)

### Konsep B: Google Developers Console

**Apa itu Google Developers Console?**
- Dashboard untuk mengelola semua Google services
- Banyak sekali services: Maps, YouTube, Gmail, Drive, dll
- Kita perlu membuat "project" untuk mengelola API yang kita pakai

**Mengapa harus buat project baru?**
- Isolasi configuration
- Mudah dimonitor (hanya Maps API yang aktif)
- Tidak interfere dengan project lain yang mungkin sudah ada

**Best practice dari video:**
- Buat project baru untuk setiap aplikasi
- Lebih clean dan mudah diorganize
- Tidak wajib, tapi sangat disarankan

### Konsep C: Maps JavaScript API vs Lainnya

**Ada 15 jenis Maps API!** Berikut beberapa yang penting:

| API Name | Fungsi | Kita Butuh? |
|----------|--------|-------------|
| **Maps JavaScript API** | Interactive maps di website | ✅ YA |
| Maps Embed API | Embed peta tanpa coding | ❌ Tidak |
| Maps Static API | Gambar peta statis (image) | ❌ Tidak |
| Places API | Search lokasi/business | ❌ Tidak |
| Directions API | Route/navigation | ❌ Tidak |
| Geocoding API | Convert address ↔ koordinat | ❌ Tidak |
| Distance Matrix API | Hitung jarak antar lokasi | ❌ Tidak |

**PENTING:** Kita butuh "Maps JavaScript API" karena kita akan:
- Menampilkan peta interactive
- Menambah marker untuk user dan company
- Mengontrol peta dengan JavaScript (TypeScript)

### Konsep D: Membuat API Key

**Apa itu API Key?**
- String unik yang mengidentifikasi project kita
- Format: `AIzaSy...` (diikuti banyak karakter acak)
- Disertakan di URL saat load Google Maps SDK

**Security considerations (dasar):**
- API Key ini sebaiknya TIDAK di-commit ke repository publik
- Untuk production, perlu restriction (domain, IP, etc.)
- Untuk development/tutorial, boleh digunakan apa adanya

### Konsep E: Script Tag Integration

**Mengapa pakai script tag, bukan NPM?**
- Google Maps secara resmi direkomendasikan via script tag
- Jauh lebih simple untuk setup awal
- Mengajarkan kita tentang global variables di TypeScript
- Tidak perlu ribet dengan bundler configuration

**Posisi script tag:**
```html
<!-- index.html -->
<script src="https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY"></script>
<!-- ↑ Script Google Maps harus DI ATAS script kita -->

<script src="./src/index.ts"></script>
<!-- ↓ Script aplikasi kita -->
```

**Urutan PENTING:**
- Google Maps SDK harus di-load DULU
- Baru setelah itu script kita bisa menggunakan Google Maps

### Konsep F: Global Variables di TypeScript

**Konsep bonus yang diajarkan:**
- Saat script Google Maps di-load, dia membuat global variable bernama `google`
- Variable ini bisa diakses dari mana saja di aplikasi kita
- Ini adalah pola umum untuk library yang di-load via script tag

**Contoh konsep:**
```typescript
// Setelah script Google Maps di-load
// Global variable 'google' tersedia
const map = new google.maps.Map(...);
//           ^^^^^^ global variable dari script tag
```

**Nanti kita akan:**
- Belajar cara memberi tahu TypeScript tentang global variable ini
- Membuat type definition untuk global `google` object

## 4. Bedah Kode & Implementasi

### Langkah 1: Membuat Project di Console

```bash
# 1. Buka browser dan kunjungi:
https://console.cloud.google.com

# 2. Login dengan Google Account
#    (Jika belum punya, buat account baru - gratis untuk ini)

# 3. Klik dropdown di kiri atas → "New Project"

# 4. Isi nama (opsional) → "Create"

# 5. TUNGGU spinner di kanan atas HILANG
#    (Project tidak langsung jadi!)
```

### Langkah 2: Enable Maps JavaScript API

```
Navigation Menu (kiri atas)
  ↓
APIs & Services
  ↓
Library
  ↓
Search: "Maps JavaScript API"
  ↓
Klik "Maps JavaScript API" (pilih yang PERSIS ini!)
  ↓
Tombol "Enable"
  ↓
Selesai!
```

### Langkah 3: Generate API Key

```
Navigation Menu (kiri atas)
  ↓
APIs & Services
  ↓
Credentials
  ↓
Tombol "Create Credentials" (tengah layar)
  ↓
Pilih "API key"
  ↓
API Key muncul! Copy dan simpan
```

**Contoh API Key (dummy, bukan asli):**
```
AIzaSyBdSaG12x45E8hF9kL3mN6oP7qR8sT9uV0w
```

### Langkah 4: Edit index.html

**File: index.html (sebelum):**
```html
<!DOCTYPE html>
<html>
<head>
  <title>My Map App</title>
</head>
<body>
  <div id="map"></div>

  <script src="./src/index.ts"></script>
</body>
</html>
```

**File: index.html (sesudah):**
```html
<!DOCTYPE html>
<html>
<head>
  <title>My Map App</title>
</head>
<body>
  <div id="map"></div>

  <!-- Google Maps SDK - PENTING: Di ATAS script kita -->
  <script src="https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY"></script>

  <!-- Script aplikasi kita -->
  <script src="./src/index.ts"></script>
</body>
</html>
```

**PENTING - Checklist:**
- ✅ Pakai `https://` (bukan `http://`)
- ✅ Ada dua slash setelah colon: `https://`
- ✅ URL persis: `maps.googleapis.com/maps/api/js`
- ✅ Parameter `?key=` setelah js
- ✅ API key di-INSERT setelah `key=`
- ✅ Script tag DI ATAS script aplikasi kita

### Langkah 5: Verifikasi di Browser

**Cara 1: Cek Console**
```javascript
// Buka Chrome DevTools (F12) → Console
// Lihat apakah ada error seperti:
// - "API key not added" → API key salah
// - "Invalid API key" → API key tidak valid
// - "404 Not Found" → URL script salah
```

**Cara 2: Cek Network Tab**
```
Chrome DevTools (F12)
  ↓
Network Tab
  ↓
Filter: "JS" (klik tombol JS)
  ↓
Cari request: "js?key=..."
  ↓
Cek Status: 200 (berhasil) atau 404 (gagal)
```

**Sukses = Status 200!**

## 5. Troubleshooting Common Issues

### Issue 1: "API key not added" atau "Invalid API key"

**Penyebab:**
- API key salah ketik
- API key belum di-enable untuk project
- Maps JavaScript API belum di-enable

**Solusi:**
- Copy-paste API key langsung dari Google Console
- Pastikan Maps JavaScript API sudah di-enable
- Coba buat API key baru

### Issue 2: "404 Not Found" pada script Google Maps

**Penyebab:**
- URL salah ketik
- Lupa `https://` atau `/` slash
- Salah domain atau path

**Solusi:**
- Cek URL persis seperti di dokumentasi
- Pastikan ada `https://` DUA slash
- Pastikan path: `/maps/api/js`

### Issue 3: Script tidak bekerja, tapi tidak ada error

**Penyebab:**
- Script Google Maps DI BAWAH script kita
- Kita mencoba menggunakan `google` sebelum di-load

**Solusi:**
- Pindahkan script Google Maps ke ATAS
- Atau gunakan `defer` atau `async` attribute

## 6. Ringkuman URL dan Link Penting

| Resource | URL/Link |
|----------|----------|
| Google Console | `https://console.cloud.google.com` |
| Maps JavaScript API Documentation | `https://developers.google.com/maps/documentation/javascript` |
| Google Maps SDK URL | `https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY` |
| API Key Format | `AIzaSy...` (diikuti ~40 karakter) |

## Kesimpulan

1. **Google Developers Console** adalah tempat membuat project dan mengelola API
2. **Maps JavaScript API** adalah salah satu dari 15 Maps API, harus pilih yang tepat
3. **API Key** diperlukan untuk mengakses Google Maps service
4. **Script tag** adalah cara termudah untuk mengintegrasikan Google Maps
5. **Urutan script** PENTING: Google Maps dulu, baru script aplikasi kita
6. **Verifikasi** dengan Network Tab untuk memastikan status 200

**Progress Project:** Google Maps API sudah siap digunakan! Di sesi berikutnya, kita akan membuat map dan menampilkan marker untuk User dan Company.

**Poin Utama:** Setup Google Maps API mungkin terlihat tedious, tapi ini adalah sekali setup untuk seluruh project. Patuhi URL format dengan teliti dan verifikasi dengan Network Tab!
