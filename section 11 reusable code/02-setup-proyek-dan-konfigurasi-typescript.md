# Setup Proyek dan Konfigurasi TypeScript

## 1. Inti Pembahasan (TL;DR)
Kita akan menyiapkan environment proyek analisis data sepak bola dengan struktur yang sama seperti proyek sorting sebelumnya: `package.json` dengan 3 script (build, run, start), `tsconfig.json` untuk direktori src/build, dan instalasi `nodemon` + `concurrently`. Tujuannya agar kita bisa mengompilasi dan menjalankan kode TypeScript dengan satu perintah `npm start`.

---

## 2. Visualisasi Konsep (Struktur Proyek)

```
📦 stats/                          ← Root project
├── 📄 package.json                ← Konfigurasi script & dependencies
├── 📄 tsconfig.json               ← Konfigurasi TypeScript compiler
├── 📄 football.csv                ← Data pertandingan (akan ditambahkan)
├── 📂 src/                        ← Source code (TypeScript)
│   └── 📄 index.ts                ← Entry point aplikasi
└── 📂 build/                      ← Compiled code (JavaScript)
    └── 📄 index.js                ← Hasil kompilasi dari index.ts
```

### Alur Kompilasi & Eksekusi

```
┌─────────────────────────────────────────────────────────────────────┐
│                    NPM START COMMAND                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   ┌──────────────────┐    ┌──────────────────┐                     │
│   │                  │    │                  │                     │
│   │  start:build     │    │   start:run      │                     │
│   │                  │    │                  │                     │
│   │  tsc -w          │    │  nodemon build/  │                     │
│   │  (Compiler)      │    │  (Runner)        │                     │
│   │                  │    │                  │                     │
│   └────────┬─────────┘    └────────┬─────────┘                     │
│            │                       │                               │
│            │    concurrently        │                               │
│            └───────────┬───────────┘                               │
│                        │                                           │
│                        ▼                                           │
│              ┌─────────────────┐                                   │
│              │   src/index.ts  │──[tsc]──▶ build/index.js          │
│              └─────────────────┘           │                       │
│                                            ▼                       │
│                                      [nodemon]                      │
│                                            │                       │
│                                            ▼                       │
│                                      Console Output                 │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Konfigurasi `tsconfig.json`

| Setting | Nilai | Fungsi |
|---------|-------|--------|
| **rootDir** | `"./src"` | Lokasi source code TypeScript |
| **outDir** | `"./build"` | Lokasi output JavaScript hasil kompilasi |

---

## 3. Penjelasan Detail (Step-by-Step)

### 🔄 **Recall: Struktur Proyek Sorting**
Sebelumnya, kita sudah membuat proyek sorting dengan:
- 3 scripts di `package.json`: build, run, start (simultan)
- Dependencies: `nodemon` (auto-restart), `concurrently` (run multiple scripts)
- Direktori: `src/` untuk source, `build/` untuk compiled code

### 📁 **Langkah 1 - Buat Direktori Proyek**
```bash
# Masuk ke workspace directory
cd workspace

# Buat folder proyek baru bernama "stats"
mkdir stats

# Masuk ke folder stats
cd stats
```

### 📦 **Langkah 2 - Inisialisasi Package & Config**
```bash
# Generate package.json (default values)
npm init -y

# Generate tsconfig.json
tsc --init
```

**Penjelasan:**
- `npm init -y` → Membuat `package.json` dengan konfigurasi default (tanpa interaktif)
- `tsc --init` → Membuat `tsconfig.json` dengan semua setting compiler TypeScript

### 📥 **Langkah 3 - Install Dependencies**
```bash
npm install nodemon concurrently
```

**Dependencies yang diinstal:**
| Package | Fungsi |
|---------|--------|
| **nodemon** | Restart otomatis aplikasi setiap kali kode dikompilasi ulang |
| **concurrently** | Menjalankan multiple script secara simultan dengan satu command |

**Catatan:** Instructor mengecek spelling `concurrently` - pastikan ada **dua R**!

### 📂 **Langkah 4 - Buat Struktur Direktori**
Buka code editor di dalam folder `stats/`, lalu buat:
1. Folder `src/` (untuk source code)
2. Folder `build/` (untuk compiled code)

⚠️ **PENTING:** Pastikan `build/` dibuat di root level, BUKAN di dalam `src/`

### 📝 **Langkah 5 - Buat File Entry Point**
Buat file `src/index.ts` dengan kode awal:
```typescript
console.log("Hello from the stats project!");
```

### ⚙️ **Langkah 6 - Konfigurasi TypeScript**

Edit `tsconfig.json`, uncomment dan atur dua setting berikut:

```json
{
  "compilerOptions": {
    "rootDir": "./src",      // Source code ada di folder src
    "outDir": "./build",     // Output compiled code ke folder build
    // ... setting lainnya
  }
}
```

**Penjelasan:**
- **rootDir** → TypeScript tahu di mana mencari file `.ts`
- **outDir** → TypeScript tahu di mana menaruh hasil `.js` yang dikompilasi

### 🚀 **Langkah 7 - Setup Scripts di package.json**

Edit bagian `scripts` di `package.json`:

```json
{
  "scripts": {
    "start:build": "tsc -w",
    "start:run": "nodemon build/index.js",
    "start": "concurrently npm:start:*"
  }
}
```

**Penjelasan Scripts:**

| Script | Command | Fungsi |
|--------|---------|--------|
| **start:build** | `tsc -w` | TypeScript compiler dalam watch mode (kompilasi otomatis saat file berubah) |
| **start:run** | `nodemon build/index.js` | Jalankan aplikasi dan restart otomatis jika file berubah |
| **start** | `concurrently npm:start:*` | Jalankan kedua script di atas secara simultan |

**Cara kerja `concurrently npm:start:*`:**
- Mencari semua script yang berpola `start:` di `package.json`
- Menjalankannya secara paralel
- `*` adalah wildcard yang cocok dengan `build` dan `run`

### 🎯 **Langkah 8 - Test Konfigurasi**
```bash
npm start
```

**Yang terjadi:**
1. `concurrently` menjalankan `tsc -w` dan `nodemon` secara bersamaan
2. TypeScript mengompilasi `src/index.ts` → `build/index.js`
3. Nodemon menjalankan `build/index.js`
4. Console log muncul di terminal

⚠️ **Error di First Run:**
Kemungkinan muncul error saat pertama kali dijalankan:
```
Error: Cannot find module 'build/index.js'
```

Ini **NORMAL** karena:
- Nodemon mencoba menjalankan `build/index.js` sebelum TypeScript selesai mengompilasi
- Solusi: Tekan `Ctrl+C` untuk stop, lalu jalankan `npm start` lagi

Setelah run kedua, seharusnya berhasil dan muncul:
```
Hello from the stats project!
```

---

## 4. Bedah Kode & Error

### A. File: `tsconfig.json` (Sebelum & Sesudah)

```json
// BEFORE (Setting di-comment):
{
  "compilerOptions": {
    // "rootDir": "./",           ← Di-comment
    // "outDir": "./",            ← Di-comment
  }
}

// AFTER (Setting diaktifkan):
{
  "compilerOptions": {
    "rootDir": "./src",          ✅ Di-uncomment & diubah
    "outDir": "./build",         ✅ Di-uncomment & diubah
  }
}
```

### B. File: `package.json` (Scripts)

```json
{
  "name": "stats",
  "version": "1.0.0",
  "scripts": {
    // Hapus default script, ganti dengan:

    "start:build": "tsc -w",           // Compiler mode watch
    "start:run": "nodemon build/index.js",  // Auto-restart runner
    "start": "concurrently npm:start:*"     // Run both simultaneously
  },
  "devDependencies": {
    "concurrently": "^8.2.2",
    "nodemon": "^3.0.2",
    "typescript": "^5.3.3"
  }
}
```

### C. File: `src/index.ts` (Entry Point)

```typescript
// File awal untuk testing setup
console.log("Hello from the stats project!");
```

### D. Error yang Mungkin Muncul

#### Error 1: First Run Error
```
[nodemon] starting `node build/index.js`
internal/modules/cjs/loader.js:928
  throw err;
  ^

Error: Cannot find module 'build/index.js'
```

**Penyebab:** Nodemon mencoba menjalankan file sebelum TypeScript selesai mengompilasi

**Solusi:**
```bash
# Stop dengan Ctrl+C, lalu jalankan lagi
npm start
```

Setelah run kedua, error hilang dan aplikasi jalan normal ✅

#### Error 2: Salah Eja "concurrently"
```bash
npm install concurrently  ✅ BENAR (dua R)
npm install concurrently  ❌ SALAH (salah eja)
```

**Catatan:** Instructor mengingatkan untuk cek spelling - harus ada **dua R**!

#### Error 3: Folder Build di Lokasi Salah

```
stats/
└── src/
    └── build/          ❌ SALAH - build di dalam src!
```

**Yang Benar:**
```
stats/
├── src/                ✅ Source code di sini
└── build/              ✅ Compiled code di sini
```

---

## 5. Persiapan Data untuk Video Selanjutnya

Di akhir video, instructor memberi tahu bahwa:
- Video berikutnya akan berisi **CSV file** dengan data pertandingan sepak bola
- File tersebut harus **di-copy ke root project directory** (`stats/`)

```
stats/
├── src/
├── build/
├── package.json
├── tsconfig.json
└── football.csv    ← File ini akan ditambahkan di video berikutnya
```

**Status:** ✅ Environment setup selesai - siap untuk mulai coding aplikasi analisis data!
