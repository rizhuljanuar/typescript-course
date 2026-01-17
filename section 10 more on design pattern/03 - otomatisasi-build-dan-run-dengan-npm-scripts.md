# Otomatisasi Build & Run dengan NPM Scripts

## 1. Inti Pembahasan (TL;DR)

Setelah setup TypeScript compiler di video sebelumnya, kita sekarang akan mengotomatisasi **seluruh proses development** agar lebih efisien. Masalahnya: kita harus menjalankan `node build/index.js` secara manual setiap kali ada perubahan kode. Solusinya: menggunakan dua tools yaitu **nodemon** (untuk auto-restart Node.js) dan **concurrently** (untuk menjalankan multiple command sekaligus). Kita akan mengkonfigurasi NPM scripts agar dengan satu perintah `npm start`, TypeScript compiler dan Node.js berjalan otomatis dalam mode watch.

## 2. Visualisasi Konsep (Workflow Otomatisasi)

### 🔄 Perbandingan Manual vs Otomatis

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                     PROSES MANUAL (Tanpa Otomatisasi)                          │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  1. Edit kode di src/index.ts                                                   │
│  2. Simpan file                                                                 │
│  3. TypeScript compiler otomatis compile (karena watch mode)                    │
│  4. Buka terminal baru                                                          │
│  5. Jalankan: node build/index.js                                               │
│  6. Lihat output                                                                │
│  7. Ulangi dari langkah 1-5 setiap kali ada perubahan ❌❌❌                      │
│                                                                                  │
│  ❌ RIBET! Harus buka 2 terminal, jalankan command berulang kali                │
└─────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────┐
│                     PROSES OTOMATIS (Dengan NPM Scripts)                        │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  1. Jalankan: npm start (sekali di awal)                                         │
│     ├── Process 1: tsc --watch (TypeScript compiler)                            │
│     └── Process 2: nodemon build/index.js (Node.js auto-restart)                │
│                                                                                  │
│  2. Edit kode di src/index.ts                                                   │
│  3. Simpan file                                                                 │
│  4. ✅ OTOMATIS:                                                                │
│     ├── TypeScript compile → build/index.js di-update                           │
│     └── Nodemon restart → kode langsung dijalankan                              │
│  5. Lihat output langsung di terminal yang sama                                 │
│                                                                                  │
│  ✅ EFISIEN! Cukup satu terminal, satu command, edit-save langsung jalan        │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 🔧 Arsitektur Otomatisasi dengan Concurrently

```
┌─────────────────────────────────────────────────────────────────────┐
│                    npm start                                        │
│              (Jalankan di terminal)                                  │
└─────────────────────────────┬───────────────────────────────────────┘
                              │
                              ▼
                 ┌────────────────────────────┐
                 │      CONCURRENTLY          │
                 │   (Process Manager)        │
                 └───────────┬────────────────┘
                             │
              ┌──────────────┴───────────────┐
              │                              │
              ▼                              ▼
    ┌─────────────────────┐      ┌─────────────────────┐
    │   Process 1         │      │   Process 2         │
    │                     │      │                     │
    │  tsc --watch        │      │  nodemon            │
    │                     │      │  build/index.js     │
    │  Compile TS → JS    │      │                     │
    │  saat file berubah  │      │  Restart Node.js     │
    └─────────────────────┘      │  saat file berubah  │
                                 └─────────────────────┘
```

### 📦 Dependencies yang Dibutuhkan

| Package | Fungsi | Peran dalam Proyek |
|---------|--------|-------------------|
| **nodemon** | Auto-restart Node.js | Menjalankan `build/index.js` dan restart otomatis saat file berubah |
| **concurrently** | Run multiple commands | Menjalankan `tsc --watch` dan `nodemon` secara bersamaan |

## 3. Penjelasan Detail (Step-by-Step)

### 🎌 **Masalah dengan Setup Sebelumnya**

Di video sebelumnya kita sudah setup:
- ✅ TypeScript compiler dengan watch mode (`tsc --watch`)
- ✅ File otomatis di-compile ke folder `build/`

**Tapi ada MASALAH:**
```bash
# Kita masih harus melakukan ini secara manual:
node build/index.js

# Dan mengulanginya setiap kali ada perubahan kode ❌
```

Instruktur menjelaskan:
- Setiap kali kita edit `src/index.ts` dan simpan
- File `build/index.js` akan ter-update (otomatis dari watch mode)
- Tapi kita harus **restart Node.js secara manual** untuk melihat perubahan
- Ini sangat **tidak efisien** untuk development

### 📌 **Langkah 1: Inisialisasi package.json**

Pertama, kita perlu membuat file `package.json` jika belum ada:

```bash
npm init --yes
```

Atau singkatnya:
```bash
npm init -y
```

**Apa yang terjadi:**
- Membuat file `package.json` dengan konfigurasi default
- File ini akan menyimpan:
  - Informasi proyek (nama, versi, dll)
  - Dependencies (nodemon, concurrently)
  - Scripts (perintah-perintah kustom)

### 📌 **Langkah 2: Install Dependencies**

Kita akan menginstall dua package:

```bash
npm install nodemon concurrently
```

**Penjelasan masing-masing package:**

#### 1️⃣ **nodemon**
- Fungsi: Monitor file changes dan auto-restart Node.js application
- Tanpa nodemon: Kita harus stop dan restart Node.js manual setiap kali kode berubah
- Dengan nodemon: Node.js otomatis restart ketika file JavaScript berubah
- Kita gunakan untuk: `nodemon build/index.js`

#### 2️⃣ **concurrently**
- Fungsi: Menjalankan multiple command secara bersamaan (parallel)
- Kita butuh ini karena:
  - Process 1: `tsc --watch` (TypeScript compiler)
  - Process 2: `nodemon build/index.js` (Node.js runner)
- Dengan concurrently: Kedua process berjalan dalam satu terminal
- Tanpa concurrently: Harus buka 2 terminal terpisah ❌

### 📌 **Langkah 3: Konfigurasi NPM Scripts**

Setelah dependencies terinstall, buka file `package.json` dan edit bagian `scripts`:

**Sebelum (default):**
```json
{
  "name": "sort",
  "version": "1.0.0",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  }
}
```

**Sesudah (dikonfigurasi):**
```json
{
  "name": "sort",
  "version": "1.0.0",
  "scripts": {
    "start:build": "tsc --watch",
    "start:run": "nodemon build/index.js",
    "start": "concurrently npm:start:*"
  }
}
```

**Penjelasan Scripts:**

#### 📜 **Script 1: `start:build`**
```json
"start:build": "tsc --watch"
```
- Menjalankan TypeScript compiler dalam watch mode
- Setiap kali file `.ts` di folder `src/` berubah → otomatis compile ke `build/`
- Prefix `start:` bukan keharusan, tapi konvensi untuk grouping scripts

#### 📜 **Script 2: `start:run`**
```json
"start:run": "nodemon build/index.js"
```
- Menjalankan file JavaScript hasil compile dengan nodemon
- Setiap kali file `build/index.js` berubah → nodemon otomatis restart Node.js
- Kita bisa langsung melihat output dari kode kita

#### 📜 **Script 3: `start`**
```json
"start": "concurrently npm:start:*"
```
- Ini adalah **MASTER SCRIPT** yang menjalankan semuanya
- `concurrently` = package yang kita install
- `npm:start:*` = pattern matching untuk menjalankan semua script yang:
  - Dimulai dengan `npm:start:`
  - Diikuti oleh apa saja (`*`)

**Pattern matching `npm:start:*` akan mencocokkan:**
- ✅ `start:build` → DICOCOKKAN
- ✅ `start:run` → DICOCOKKAN
- ❌ `test` → TIDAK dicocokkan (tidak ada prefix `start:`)

### 📌 **Langkah 4: Menjalankan Proyek**

Sekarang kita bisa menjalankan seluruh development environment dengan **satu command**:

```bash
npm start
```

**Apa yang terjadi:**

1. NPM membaca script `start`
2. Concurrently dijalankan dengan parameter `npm:start:*`
3. Concurrently mencari semua script yang cocok dengan pattern:
   - `start:build`
   - `start:run`
4. Kedua script dijalankan secara **parallel** dalam satu terminal:
   - Process 1: `tsc --watch` → memonitor file TypeScript
   - Process 2: `nodemon build/index.js` → menjalankan dan memonitor file JavaScript

**Output di terminal:**
```
[0] [start:build]
[0] Starting compilation in watch mode...
[0] File change detected. Starting compilation...
[0] Build complete!

[1] [start:run]
[1] [nodemon] starting `node build/index.js`
[1] [nodemon] watching `build/index.js`
[1] hi there
[1] [nodemon] clean exit - waiting for changes before restart
```

**Penjelasan output:**
- `[0]` = Output dari process 1 (`start:build` - TypeScript compiler)
- `[1]` = Output dari process 2 (`start:run` - nodemon)

### 📌 **Langkah 5: Testing Workflow**

Sekarang kita bisa test workflow otomatisasi ini:

**Kode di `src/index.ts`:**
```typescript
console.log("hi there");

function logSomething() {
  console.log("something");
}

logSomething();
```

**Langkah testing:**
1. Simpan file `src/index.ts`
2. Lihat terminal (process `[0]` akan menampilkan "File change detected")
3. TypeScript otomatis compile
4. Process `[1]` akan menampilkan output terbaru
5. Edit lagi kode, simpan, dan lihat perubahannya langsung!

**Contoh perubahan:**
```typescript
// Edit menjadi:
console.log("one, two, three");

function logSomething() {
  console.log("something else");
}

logSomething();
```

**Output otomatis di terminal:**
```
[0] File change detected. Starting compilation...
[0] Build complete!

[1] [nodemon] restarting due to changes...
[1] one, two, three
[1] something else
```

### 📌 **Keuntungan Setup Ini**

✅ **Satu terminal untuk semua**
- Tidak perlu buka multiple terminal windows
- Semua process berjalan di satu tempat

✅ **Otomatis penuh**
- Edit kode → simpan → otomatis compile → otomatis run
- Tidak ada command manual yang perlu diulang

✅ **Feedback cepat**
- Perubahan langsung terlihat di terminal
- Development jauh lebih cepat

✅ **Reusable**
- Setup ini bisa digunakan untuk proyek Node.js + TypeScript lainnya

## 4. Bedah Kode & Error

### 📝 **Struktur Lengkap package.json**

```json
{
  "name": "sort",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "start:build": "tsc --watch",
    "start:run": "nodemon build/index.js",
    "start": "concurrently npm:start:*"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "dependencies": {
    "concurrently": "^8.2.2",
    "nodemon": "^3.0.3"
  }
}
```

**Penjelasan:**
- `scripts` → Perintah-perintah kustom yang bisa dijalankan dengan `npm run <script-name>`
- `dependencies` → Package yang diinstall untuk proyek ini

### 📝 **Cara Menjalankan Scripts**

| Command | Keterangan |
|---------|-----------|
| `npm start` | Menjalankan script `start` (master script yang menjalankan semuanya) |
| `npm run start:build` | Menjalankan TypeScript compiler watch mode saja |
| `npm run start:run` | Menjalankan nodemon saja (asumsi file sudah dicompile) |
| `npm run <script-name>` | Pattern umum untuk menjalankan script kustom |

**Catatan:** Script bernama `start` adalah special script yang bisa dijalankan dengan `npm start` (tanpa `run`).

### 🔴 **Error & Masalah yang Mungkin Terjadi**

| Masalah | Penyebab | Solusi |
|---------|----------|--------|
| `concurrently` tidak dikenali | Package belum terinstall | Jalankan `npm install nodemon concurrently` |
| `tsc` tidak dikenali | TypeScript belum terinstall secara global | Install global: `npm install -g typescript` atau gunakan npx |
| Pattern `npm:start:*` tidak bekerja | Salah penulisan pattern | Pastikan formatnya: `concurrently npm:start:*` (perhatikan titik dua) |
| Hanya satu process yang berjalan | Concurrently tidak menemukan script yang match | Pastikan script yang dimulai dengan `start:` ada di package.json |
| Output tidak muncul | Nodemon tidak watching file yang benar | Cek path di `start:run` script: `nodemon build/index.js` |
| TypeScript tidak auto-compile | File tsconfig.json salah konfigurasi | Pastikan `rootDir` dan `outDir` sudah di-set dengan benar |

### 🔴 **Troubleshooting Spesifik dari Instruktur**

Instruktur memberikan warning khusus:
> "Check your spelling there end PM Colon start Colon star"

Yang maksudnya:
> "Check your spelling there: **npm:start:***"

**Yang sering salah:**
- ❌ `npm:start` (tanpa bintang) → Hanya akan mencari script bernama persis `start`
- ❌ `npm start:*` (tanpa titik dua pertama) → Format pattern salah
- ✅ `npm:start:*` → BENAR! Mencari semua script yang dimulai dengan `start:`

### 💡 **Tips Tambahan**

1. **Menghentikan semua process**
   - Tekan `Ctrl+C` di terminal
   - Ini akan menghentikan concurrently dan semua child process-nya

2. **Memeriksa apa yang sedang berjalan**
   - Concurrently akan menampilkan output dengan prefix `[0]`, `[1]`, dll
   - Ini memudahkan kita tahu output dari process mana

3. **Menambahkan lebih banyak script**
   - Jika perlu process tambahan, cukup tambahkan script baru dengan prefix `start:`
   - Contoh: `start:test`, `start:lint`
   - Concurrently otomatis akan menjalankannya juga

4. **Setup ini untuk development**
   - Untuk production, mungkin perlu script terpisah
   - Misalnya: `npm run build` (tanpa watch) untuk build sekali

---

**📌 Status:** Setup development environment selesai! Kita sekarang memiliki workflow yang fully automated untuk proyek Node.js + TypeScript.

**🎯 Konsep Kunci yang Dipelajari:**
- **nodemon** → Auto-restart Node.js saat file berubah
- **concurrently** → Run multiple commands sekaligus
- **NPM Scripts** → Membuat command kustom untuk workflow development
- **Pattern matching** → `npm:start:*` untuk menjalankan multiple scripts dengan satu perintah

**🚀 Siap untuk melanjutkan ke video berikutnya!** Di sana kita akan mulai implementasi proyek sorting yang sebenarnya.
