# Membaca File CSV dengan Node.js

## 1. Inti Pembahasan (TL;DR)
Untuk membaca file `football.csv`, kita menggunakan **File System (fs) module** dari Node.js Standard Library dengan fungsi `fs.readFileSync()`. Namun, TypeScript membutuhkan **type definition file** `@types/node` agar bisa mengenali module Node.js. Setelah menginstall `@types/node`, error "cannot find module 'fs'" akan hilang dan kita bisa membaca isi file CSV sebagai string.

---

## 2. Visualisasi Konsep (Alur Membaca File)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                   ALUR MEMBACA FILE CSV                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌──────────────┐     ┌──────────────────────┐     ┌──────────────────┐  │
│   │              │     │                      │     │                  │  │
│   │ football.csv │────▶│ fs.readFileSync()   │────▶│  String Besar    │  │
│   │              │     │                      │     │                  │  │
│   │  (File Fisik)│     │  (Node.js Module)   │     │  (Isi File)      │  │
│   └──────────────┘     └──────────────────────┘     └──────────────────┘  │
│                                                             │              │
│                                                             ▼              │
│                                                   ┌──────────────────┐     │
│                                                   │ "Date,HomeTeam,  │     │
│                                                   │  AwayTeam,..."   │     │
│                                                   │  (Semua data     │     │
│                                                   │   menjadi satu   │     │
│                                                   │   string panjang)│     │
│                                                   └──────────────────┘     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Masalah Type Definition File

```
┌─────────────────────────────────────────────────────────────────────────────┐
│              MASALAH TYPE DEFINITION FILE                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   KODE:                              ERROR SEBELUM INSTALL:                 │
│   ┌─────────────────────────┐       ┌─────────────────────────┐           │
│   │ import fs from 'fs';    │       │ ❌ Cannot find module   │           │
│   │                         │       │    'fs'                 │           │
│   └─────────────────────────┘       └─────────────────────────┘           │
│                                                                             │
│   SOLUSI:                                                                   │
│   ┌─────────────────────────────────────────────────────────────────┐     │
│   │ npm install @types/node                                        │     │
│   └─────────────────────────────────────────────────────────────────┘     │
│                                  │                                         │
│                                  ▼                                         │
│                    ┌─────────────────────────┐                             │
│                    │ ✅ Error Hilang!        │                             │
│                    │ TypeScript sekarang     │                             │
│                    │ mengenali module 'fs'   │                             │
│                    └─────────────────────────┘                             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Perbandingan: Library Biasa vs Node.js

| Jenis Library | Type Definition | Contoh Install |
|---------------|----------------|----------------|
| **Third-party Library** | `@types/<library-name>` | `npm install @types/lodash` |
| **Node.js Standard Library** | `@types/node` (SATU untuk semua) | `npm install @types/node` |

---

## 3. Penjelasan Detail (Step-by-Step)

### 📁 **Langkah 1 - Pastikan Lokasi File Benar**

File `football.csv` harus ada di **root directory** proyek:

```
stats/                          ← Root project
├── 📄 football.csv            ← Di sini! ✅
├── 📄 package.json
├── 📄 tsconfig.json
├── 📂 src/
│   └── 📄 index.ts
└── 📂 build/
```

❌ **Salah:**
```
stats/
└── src/
    └── football.csv    ← Jangan taruh di sini!
```

### 📚 **Langkah 2 - Dokumentasi Node.js**

Instructor menunjukkan dokumentasi Node.js:
- URL: `https://nodejs.org/docs/` (atau dokumentasi resmi Node.js)
- Module yang dibutuhkan: **File System (fs)**
- Fungsi yang digunakan: **fs.readFileSync()**

**Fungsi `fs.readFileSync()`:**
- Mengambil isi file sebagai **string**
- Bersifat **synchronous** (blocking)
- Return value: Seluruh konten file dalam bentuk satu string panjang

### 💻 **Langkah 3 - Import FS Module**

Di file `src/index.ts`, tambahkan:

```typescript
import fs from 'fs';
```

**Yang Terjadi Setelah Import:**

| Error | Penyebab | Solusi |
|-------|----------|--------|
| `'fs' is declared but its value is never read` | Kita import tapi belum pakai | Normal, akan hilang setelah dipakai |
| **`Cannot find module 'fs'`** | TypeScript tidak punya type definition untuk Node.js | Install `@types/node` |

### 🔍 **Memahami Masalah Type Definition**

**Apa itu Type Definition File?**
- File yang memberi tahu TypeScript tentang struktur library JavaScript
- Berisi informasi tentang: objects, properties, functions, arguments, return types
- Extension: `.d.ts`

**Kenapa Error Ini Muncul?**
- TypeScript tidak mengenali module Node.js secara default
- Error yang muncul **menyesatkan**: "Cannot find module 'fs'"
- Seharusnya errornya: "Install type definition for Node.js"

### 📦 **Langkah 4 - Install Type Definition**

```bash
# Stop development server (jika sedang berjalan)
# Tekan Ctrl+C

# Install type definition untuk Node.js
npm install @types/node

# Restart development server
npm start
```

**Penting:**
- Untuk **semua** Node.js standard library module, kita install **satu package**: `@types/node`
- Bukan `@types/fs`, `@types/path`, dll - cukup `@types/node` saja!

### ✅ **Langkah 5 - Verifikasi Error Hilang**

Setelah install `@types/node`:
- Error "Cannot find module 'fs'" akan hilang
- TypeScript sekarang mengenali `fs` module
- Auto-complete dan type checking akan berfungsi

### 📝 **Langkah 6 - Membaca File (Preview)**

Di video berikutnya, kita akan menggunakan:

```typescript
import fs from 'fs';

// Membaca file CSV
const contents = fs.readFileSync('football.csv', 'utf-8');
// Return type: string
console.log(contents);
```

---

## 4. Bedah Kode & Error

### A. Import FS Module - Sebelum vs Sesudah

#### ❌ **SEBELUM Install @types/node**

```typescript
// File: src/index.ts
import fs from 'fs';  // ❌ Error: Cannot find module 'fs'

const contents = fs.readFileSync('football.csv', 'utf-8');
console.log(contents);
```

**Error yang Muncul:**
```
❌ Cannot find module 'fs' or its corresponding type declarations.
⚠️ 'fs' is declared but its value is never read.
```

**Penyebab:**
- TypeScript tidak punya informasi tentang Node.js standard library
- Perlu type definition file

#### ✅ **SESUDAH Install @types/node**

```bash
npm install @types/node
```

```typescript
// File: src/index.ts
import fs from 'fs';  // ✅ Tidak ada error!

const contents = fs.readFileSync('football.csv', 'utf-8');
console.log(contents);
```

**Hasil:**
```
Date,HomeTeam,AwayTeam,HomeGoals,AwayGoals,Winner,Referee
2018-08-11,Arsenal,Man City,0,2,A,M Oliver
2018-08-11,Bournemouth,Cardiff,2,0,H,M Dean
...
```

### B. Penjelasan Fungsi `fs.readFileSync()`

```typescript
fs.readFileSync(path, options)
```

| Parameter | Tipe | Deskripsi | Contoh |
|-----------|------|-----------|--------|
| **path** | `string` | Path ke file yang akan dibaca | `'football.csv'` |
| **options** | `string` \| `object` | Encoding atau options | `'utf-8'` |

**Return Value:**
- Tipe: `string`
- Isi: Seluruh konten file sebagai satu string

**Contoh Penggunaan:**
```typescript
const contents = fs.readFileSync('football.csv', 'utf-8');
console.log(contents);  // String besar berisi semua data

console.log(typeof contents);  // "string"
console.log(contents.length);  // Panjang string (karakter)
```

### C. Perbedaan Error Message

#### Error 1: Library Biasa (misal: lodash)

Sebelumnya, saat kita menggunakan library tanpa type definition:

```
✅ Clear error message:
"Could not find a declaration file for module 'lodash'.
Try `npm install @types/lodash` if it exists..."
```

Ini **mudah dipahami** - TypeScript langsung memberi tahu solusinya!

#### Error 2: Node.js Module

```
❌ Confusing error message:
"Cannot find module 'fs' or its corresponding type declarations."
```

Ini **membingungkan** karena error-nya tidak jelas - seolah-olah module-nya tidak ada, padahal masalahnya adalah type definition!

**Solusi:** Kita harus tahu bahwa untuk Node.js standard library, selalu install `@types/node`.

### D. Struktur String Hasil Pembacaan

Setelah membaca file CSV, kita mendapat satu string panjang:

```typescript
const contents = fs.readFileSync('football.csv', 'utf-8');

// Ini yang kita dapatkan (satu string panjang dengan \n newline):
const stringContoh = `Date,HomeTeam,AwayTeam,HomeGoals,AwayGoals,Winner,Referee
2018-08-11,Arsenal,Man City,0,2,A,M Oliver
2018-08-11,Bournemouth,Cardiff,2,0,H,M Dean
2018-08-11,Fulham,Crystal Palace,0,2,A,M Dean`;
```

**Masalah:**
- Data sulit diproses dalam bentuk string
- Perlu **parsing** untuk mengubah menjadi struktur data yang usable

**Solusi (di video berikutnya):**
- Parse string menjadi array of objects
- Split berdasarkan baris (`\n`)
- Split setiap baris berdasarkan koma (`,`)

### E. Common Errors

#### Error 1: File Path Salah

```typescript
// File tidak ada di root
const contents = fs.readFileSync('football.csv', 'utf-8');
// Error: ENOENT: no such file or directory, open 'football.csv'
```

**Penyebab:** File tidak ada di lokasi yang diharapkan
**Solusi:** Pastikan `football.csv` ada di root directory proyek

#### Error 2: Salah Nama Type Definition

```bash
# ❌ Salah - tidak perlu install per module
npm install @types/fs
npm install @types/path
npm install @types/readline

# ✅ Benar - satu package untuk semua
npm install @types/node
```

**Penjelasan:**
- `@types/node` mencakup SEMUA Node.js standard library modules
- Tidak perlu install type definition per module

#### Error 3: Lupa Restart Dev Server

```bash
# Install @types/node
npm install @types/node

# Tapi error masih muncul?
# Solusi: Restart dev server!
npm start
```

**Penyebab:** TypeScript tidak reload type definition secara otomatis
**Solusi:** Stop dan restart `npm start`

---

## 5. Persiapan untuk Langkah Berikutnya

Setelah berhasil membaca file CSV sebagai string, langkah berikutnya adalah:

1. **Parsing string CSV** → Memecah string menjadi baris-baris data
2. **Split baris berdasarkan koma** → Mendapatkan nilai per kolom
3. **Buat interface/data structure** → Mendefinisikan tipe data Match
4. **Transform ke array of objects** → Mengubah string mentah menjadi struktur data yang bisa dianalisis

**Status:** ✅ Type definition terinstall - siap untuk membaca dan memproses file CSV!
