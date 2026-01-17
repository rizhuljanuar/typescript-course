# Setup Awal Project dengan Parcel - Getting Started

## 1. Inti Pembahasan (TL;DR)
Kita akan mulai **setup project Maps** dari nol menggunakan Parcel. Parcel adalah tool yang ajaib - ia otomatis mengenali file TypeScript (`.ts`) dan meng-compile-nya menjadi JavaScript saat kita menjalankan project. Cukup buat file `index.html` yang mengimport file `.ts`, lalu jalankan `npx parcel index.html`, dan Parcel akan melakukan **semua setup TypeScript secara otomatis** untuk kita!

---

## 2. Visualisasi Konsep (Cara Kerja Parcel)

### Diagram Alur Kerja Parcel

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    CARA KERJA PARCEL BUNDLER                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. DEVELOPER MEMBUAT FILE                                              │
│     ┌─────────────────┐        ┌─────────────────┐                     │
│     │  index.html     │        │   src/          │                     │
│     │                 │        │   index.ts      │                     │
│     │  <script src=   │───────│   console.log   │                     │
│     │   "src/index.ts"│        │   ("hi there")  │                     │
│     │  </script>      │        │                 │                     │
│     └─────────────────┘        └─────────────────┘                     │
│                                                                         │
│           │                                                            │
│           │ 2. JALANKAN COMMAND                                         │
│           ▼                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │     npx parcel index.html                                       │  │
│  └─────────────────────────────────────────────────────────────────┘  │
│           │                                                            │
│           │                                                            │
│           ▼                                                            │
│  3. PARCEL MAGIC BEGINS                                               │
│     ┌──────────────────────────────────────────────────────┐         │
│     │  Parcel Melihat index.html                           │         │
│     │  ↓                                                    │         │
│     │  Parcel Mendeteksi: <script src="src/index.ts">      │         │
│     │  ↓                                                    │         │
│     │  Parcel Berpikir: "Oh! File TypeScript!"             │         │
│     │  ↓                                                    │         │
│     │  Parcel Otomatis:                                     │         │
│     │  - Download dependencies TypeScript                   │         │
│     │  - Compile index.ts → index.js                        │         │
│     │  - Update script tag di HTML                          │         │
│     └──────────────────────────────────────────────────────┘         │
│           │                                                            │
│           ▼                                                            │
│  4. BROWSER MEMUAT HASIL                                              │
│     ┌─────────────────┐        ┌─────────────────┐                     │
│     │  index.html     │        │   index.js      │                     │
│     │  (MODIFIED)     │        │   (GENERATED)   │                     │
│     │                 │        │                 │                     │
│     │  <script src=   │        │   console.log   │                     │
│     │   parcel-bundle │───────│   ("hi there")  │                     │
│     │   .js>          │        │   (JavaScript)  │                     │
│     └─────────────────┘        └─────────────────┘                     │
│                                                                         │
│  5. RESULT: Browser menjalankan JavaScript!                             │
│     → Open Console → Lihat "hi there"                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Tabel Perbandingan: Manual Setup vs Parcel

| Aspek | Manual Setup | dengan Parcel |
|-------|-------------|---------------|
| **Complexity** | Rumit - banyak konfigurasi | Mudah - otomatis |
| **Files to Create** | `tsconfig.json`, `webpack.config.js`, `package.json` scripts, dll | Cukup `index.html` + file `.ts` |
| **Dependencies** | Manual install TypeScript, loaders, bundlers | Otomatis terinstall saat pertama kali jalan |
| **Compile Process** | Manual: `tsc` command + setup build system | Otomatis saat development server jalan |
| **Script Tag Update** | Manual update dari `.ts` ke `.js` | Otomatis diubah oleh Parcel |
| **Time to Start** | 15-30 menit setup | < 2 menit siap coding! |

### Struktur Folder Project

```
maps/                          ← Root project folder
│
├── index.html                 ← Entry point HTML (satu-satunya file di root)
├── package.json               ← Dependencies (akan dibuat nanti)
│
└── src/                       ← Folder untuk semua source code TypeScript
    └── index.ts              ← File TypeScript utama
        └─ console.log("hi there")
```

---

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Navigasi & Pembuatan Folder

**Konteks:**
- Instruktur saat ini di folder `features` dari project sebelumnya
- Perlu naik satu level ke workspace directory

**Commands:**
```bash
# 1. Naik satu folder ke workspace
cd ..

# 2. Buat folder project baru
mkdir maps

# 3. Masuk ke folder project
cd maps

# 4. Buka code editor
code .
```

**Penjelasan:**
- Project bernama **"maps"** - sederhana dan deskriptif
- `maps` adalah nama aplikasi yang akan dibangun
- `code .` membuka VS Code di folder tersebut (atau editor lain yang dikonfigurasi)

### Langkah 2: Konsep Cara Kerja Parcel

**Keajaiban Parcel:**
Parcel memiliki fitur "magic" yang sangat powerful:

1. **Auto-Detection TypeScript:**
   - Parcel membaca `index.html`
   - Melihat script tag dengan `.ts` extension
   - Otomatis mengenali: "Ini TypeScript!"

2. **Auto-Compilation:**
   - Parse kode TypeScript
   - Compile menjadi JavaScript
   - Bundle menjadi satu file

3. **Auto-Update HTML:**
   - Mengubah `src="src/index.ts"` menjadi `src="/parcel-bundle.js"`
   - Tidak perlu manual edit

4. **Auto-Dependencies:**
   - Install TypeScript & dependencies secara otomatis
   - Tidak perlu `npm install` manual

**Kenapa Ini Mengherankan?**
- Biasanya setup TypeScript butuh banyak konfigurasi
- Parcel menghilangkan semua complexity tersebut
- Semua jalan di belakang layar tanpa campur tangan kita

### Langkah 3: Membuat index.html

**File: `index.html`**
```html
<!DOCTYPE html>
<html>
<body>
    <script src="src/index.ts"></script>
</body>
</html>
```

**Penjelasan Detail:**
- HTML sangat minimal - hanya struktur dasar
- Script tag menunjuk ke `src/index.ts` (bukan `.js`!)
- Browser tidak bisa menjalankan TypeScript langsung
- Parcel akan memproses ini di belakang layar

**Kenapa Script Tag .ts?**
- Ini adalah konvensi Parcel
- Kita tulis `.ts` untuk development
- Parcel akan mengubahnya ke `.js` untuk browser

### Langkah 4: Membuat Folder `src` dan `index.ts`

**Struktur:**
```bash
src/
└── index.ts
```

**File: `src/index.ts`**
```typescript
console.log("hi there");
```

**Penjelasan:**
- Folder `src` = "source code" - konvensi umum
- `index.ts` adalah entry point TypeScript
- Dimulai dengan simple console.log untuk testing

### Langkah 5: Menjalankan Parcel

**Command:**
```bash
npx parcel index.html
```

**Output yang Diharapkan:**
```
Server running at http://localhost:1234
Built in 1.23s
```

**Proses yang Terjadi:**
1. Parcel membaca `index.html`
2. Melihat `<script src="src/index.ts">`
3. Mendeteksi `.ts` extension
4. Menginstall TypeScript dependencies otomatis
5. Meng-compile `index.ts` → `index.js`
6. Mengupdate script tag di HTML
7. Menjalankan development server

### Langkah 6: Verifikasi di Browser

**Steps:**
1. Buka browser
2. Navigate ke `http://localhost:1234`
3. Buka Developer Console (F12 atau Ctrl+Shift+I)
4. Lihat output: `"hi there"`

**Pengecekan Tambahan:**
- Buka tab "Elements" di DevTools
- Expand `<body>` tag
- Lihat script tag sudah diupdate:
  ```html
  <script src="http://localhost:1234/parcel-bundle.js"></script>
  ```
  (Bukan `src/index.ts` lagi!)

### Troubleshooting: Port 1234 Already in Use

**Error:**
```
Error: Port 1234 is already in use
```

**Penyebab:**
- Proses lain sudah pakai port 1234
- Bisa jadi Parcel server lain masih jalan

**Solusi:**
1. **Stop server yang lama:**
   ```bash
   Ctrl + C  # Di terminal yang menjalankan Parcel
   ```

2. **Atau gunakan port berbeda:**
   ```bash
   npx parcel index.html --port 1235
   ```

3. **Kill process di port (Linux/Mac):**
   ```bash
   lsof -ti:1234 | xargs kill -9
   ```

### Fitur Auto-Reload

**Konsep:**
- Setiap kali save file TypeScript
- Parcel otomatis re-compile
- Browser otomatis refresh
- Tidak perlu restart server

**Workflow:**
```
Edit code → Save → Auto-compile → Auto-refresh browser
```

---

## 4. Bedah Kode & Implementation

### Struktur Project Lengkap

```
maps/
│
├── index.html                 # Entry HTML
│   └── <script src="src/index.ts"></script>
│
└── src/
    └── index.ts              # Entry TypeScript
        └── console.log("hi there")
```

### File 1: index.html (Original - Sebelum Parcel Run)

```html
<!DOCTYPE html>
<html>
<body>
    <!-- Script tag ORIGINAL menunjuk ke TypeScript file -->
    <script src="src/index.ts"></script>
</body>
</html>
```

**Catatan Penting:**
- Kita TULIS `.ts` di script tag
- Ini bukan valid untuk browser (browser tidak mengerti TypeScript)
- Parcel akan memperbaiki ini

### File 2: src/index.ts

```typescript
// Simple test untuk memastikan setup berjalan
console.log("hi there");
```

### File 3: index.html (Setelah Parcel Run - Modified)

Setelah menjalankan `npx parcel index.html`, Parcel mengubah HTML menjadi:

```html
<!DOCTYPE html>
<html>
<body>
    <!-- Script tag DIUBAH oleh Parcel menunjuk ke bundled JavaScript -->
    <script src="http://localhost:1234/parcel-bundle.js"></script>
</body>
</html>
```

**Apa yang Terjadi:**
1. Parcel meng-compile `src/index.ts` → JavaScript
2. Meng bundle semua code ke dalam satu file
3. Mengupdate script tag untuk menunjuk ke bundled file
4. Browser sekarang bisa menjalankan kode

### Parcel Auto-Dependency Installation

**Pertama kali menjalankan Parcel:**
```
Installing TypeScript...
+ typescript@4.9.5
```

**Yang Parcel Lakukan:**
1. Mendeteksi kebutuhan TypeScript
2. Otomatis install:
   - `typescript` package
   - `@parcel/transformer-typescript` (compiler)
   - Dependencies lain yang diperlukan

**Hasil:**
- `node_modules/` folder dibuat otomatis
- `package.json` dan `package-lock.json` dibuat otomatis
- Semua dependencies terinstall

### Output Terminal Lengkap

```bash
$ npx parcel index.html

> Server running at http://localhost:1234
✓ Built in 234ms

# Output saat file berubah (auto-reload)
> File change detected. Starting rebuild...
✓ Built in 123ms
```

### Testing di Browser Console

**Buka Console (F12):**

```
> hi there
```

**Verifikasi:**
- ✓ TypeScript berhasil di-compile
- ✓ Console.log berjalan
- ✓ Setup Parcel berhasil

### Common Mistakes & Fixes

| Mistake | Error | Fix |
|---------|-------|-----|
| Lupa `npx` | `parcel: command not found` | Gunakan `npx parcel index.html` |
| Salah path di script tag | File not found | Pastikan `src/index.ts` ada |
| Port 1234 dipakai | `EADDRINUSE` | Stop server lain atau ganti port |
| Browser refresh manual | Lihat perubahan | Tunggu auto-reload dari Parcel |

### Commands Reference

```bash
# Setup folder
mkdir maps
cd maps
code .

# Buat file
touch index.html
mkdir src
touch src/index.ts

# Jalankan development server
npx parcel index.html

# Stop server
Ctrl + C

# Build untuk production (nanti)
npx parcel build index.html
```

---

## Catatan Penting

🎯 **KEY TAKEAWAY:**
Parcel adalah tool "zero-config" yang membuat setup TypeScript sangat mudah. Cukup:
1. Buat `index.html` dengan script tag `.ts`
2. Jalankan `npx parcel index.html`
3. Parcel melakukan sisanya secara otomatis!

🪄 **MAGIC OF PARCEL:**
- Auto-detect TypeScript files
- Auto-install dependencies
- Auto-compile TS → JS
- Auto-update HTML
- Auto-reload development server

⚡ **QUICK START:**
```bash
mkdir maps && cd maps
echo '<script src="src/index.ts"></script>' > index.html
mkdir src
echo 'console.log("hi there")' > src/index.ts
npx parcel index.html
```

🔍 **VERIFICATION:**
Jika melihat `"hi there"` di browser console, berarti:
- ✓ Parcel berhasil meng-compile TypeScript
- ✓ Development server berjalan
- ✓ Project siap untuk development

📁 **PROJECT STRUCTURE:**
```
maps/
├── index.html      # Satu-satunya file di root
└── src/           # Semua TypeScript code di sini
    └── index.ts
```

🎓 **LEARNING GOALS:**
- Memahami cara kerja Parcel bundler
- Setup TypeScript project dengan minimal configuration
- Melihat bagaimana browser menjalankan hasil compile TypeScript

🔜 **NEXT STEPS:**
Sekarang setup beres, selanjutnya kita akan mulai coding aplikasi Maps yang sebenarnya dengan classes dan interfaces!

💡 **REMINDER:**
Selalu gunakan `npx` sebelum command Parcel:
- ✅ `npx parcel index.html`
- ❌ `parcel index.html`
