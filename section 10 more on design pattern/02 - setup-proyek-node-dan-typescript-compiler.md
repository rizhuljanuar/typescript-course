# Setup Proyek dengan Node.js & TypeScript Compiler

## 1. Inti Pembahasan (TL;DR)

Di video ini kita belajar **cara setup proyek TypeScript dengan Node.js** (bukan browser seperti proyek sebelumnya yang menggunakan Parcel). Kita akan mengorganisir proyek dengan struktur folder yang rapi: **src/** untuk kode TypeScript dan **build/** untuk hasil kompilasi JavaScript. Kunci utamanya adalah menggunakan file **tsconfig.json** untuk mengatur bagaimana TypeScript compiler bekerja, serta menggunakan mode **watch** untuk kompilasi otomatis setiap kali kita menyimpan file.

## 2. Visualisasi Konsep (Struktur Proyek)

### 📁 Perbandingan Struktur Proyek

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                   PROYEK SEBELUMNYA (dengan Parcel)                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  📂 Project Root                                                             │
│  ├── 📄 index.html                                                           │
│  ├── 📄 script.ts          → Parcel otomatis compile → script.js            │
│  └── 📄 package.json                                                              │
│                                                                              │
│  ✅ Kelebihan: Mudah, otomatis                                               │
│  ❌ Kekurangan: Tidak belajar bagaimana compiler bekerja                     │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                   PROYEK SEKARANG (dengan Node.js + TSC)                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  📂 Project Root                                                             │
│  ├── 📂 src/                  → Kode TypeScript (YANG KITA EDIT)            │
│  │   └── 📄 index.ts                                                                │
│  │                                                                                │
│  ├── 📂 build/               → Kode JavaScript hasil compile (JANGAN DIUBAH)  │
│  │   └── 📄 index.js                                                                │
│  │                                                                                │
│  └── 📄 tsconfig.json        → Konfigurasi TypeScript compiler                   │
│                                                                              │
│  ✅ Kelebihan: Belajar cara compiler bekerja, lebih fleksibel                │
│  ✅ Organisasi kode lebih rapi dan profesional                                │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 🔧 Alur Kerja TypeScript Compiler

```
┌─────────────────┐      tsconfig.json      ┌───────────────────────────────┐
│   Kode TypeScript  │  ◄──────────────────►  │  Konfigurasi Compiler          │
│   (src/index.ts)  │                         │  - rootDir: "./src"           │
└────────┬─────────┘                         │  - outDir: "./build"          │
         │                                    └───────────────┬───────────────┘
         │                                                    │
         │                                                    │
         ▼                                                    ▼
    ┌──────────────────────────────────────────────────────────────┐
    │            TypeScript Compiler (tsc)                         │
    │                                                              │
    │   Perintah:                                                  │
    │   - tsc              → Compile sekali                        │
    │   - tsc --watch      → Compile otomatis saat file berubah    │
    └──────────────────────────────┬───────────────────────────────┘
                                   │
                                   ▼
                         ┌─────────────────┐
                         │   Kode JavaScript  │
                         │ (build/index.js)  │
                         └─────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### 🎌 **Perubahan Pendekatan: Browser vs Node.js**

Di proyek sebelumnya:
- ✅ Menggunakan **Parcel** - bundler yang otomatis meng-compile TypeScript
- ✅ Kode berjalan di **browser** (dengan HTML dan script tag)
- ✅ Parcel mendeteksi file TypeScript dan otomatis meng-compile-nya

Di proyek ini:
- ✅ Menggunakan **Node.js** untuk menjalankan kode (tanpa browser)
- ✅ Menggunakan **TypeScript Compiler (tsc)** secara langsung
- ✅ Tujuannya: **belajar cara kerja compiler** yang lebih mendalam

### 📌 **Langkah 1: Membuat Struktur Proyek Dasar**

Instruktur menjelaskan langkah-langkah setup:

1. **Stop parcel server** yang sedang berjalan
   ```bash
   # Tekan Ctrl+C untuk menghentikan parcel
   ```

2. **Buat direktori proyek baru** bernama "sort"
   ```bash
   mkdir sort
   cd sort
   ```

3. **Buka code editor** di dalam direktori tersebut
   ```bash
   # Buka VS Code atau editor lainnya
   code .
   ```

4. **Buat file TypeScript** pertama
   - Buat file: `index.ts` di root direktori
   - Tambahkan kode sederhana:
   ```typescript
   console.log("hi there");
   ```

### 📌 **Langkah 2: Memahami Cara Kerja TypeScript Compiler**

**Cara Basic Compile (Tanpa Konfigurasi):**

```bash
tsc index.ts
```

Apa yang terjadi:
- TypeScript membaca file `index.ts`
- Meng-compile kode TypeScript menjadi JavaScript
- Membuat file baru bernama `index.js` di direktori yang sama
- Isi file `index.js` sama dengan `index.ts` (karena belum ada TypeScript-specific syntax)

**Masalah dengan cara basic ini:**
❌ File `.ts` dan `.js` bercampur di satu direktori
❌ Akan berantakan jika proyek membesar
❌ Sulit membedakan mana kode sumber dan mana hasil compile

### 📌 **Langkah 3: Mengorganisir Proyek dengan Struktur Folder**

Untuk mengatasi masalah di atas, kita buat struktur folder yang rapi:

```
📂 sort/                          ← Root project
├── 📂 src/                       ← SEMUA file TypeScript di sini
│   └── 📄 index.ts
│
├── 📂 build/                     ← SEMUA hasil compile di sini
│   └── 📄 index.js              (JANGAN diedit manual)
│
└── 📄 tsconfig.json             ← Konfigurasi compiler
```

**Penting:**
- 📂 **src** = Source code (kode yang kita EDIT)
- 📂 **build** = Hasil compile (JANGAN diedit, akan ditimpa setiap kali compile)

> ⚠️ **Peringatan dari Instruktur:** Saat membuat folder `build` di VS Code, pastikan Anda TIDAK berada di dalam folder `src`. VS Code kadang "menempelkan" folder baru ke folder yang sedang aktif/terpilih.

### 📌 **Langkah 4: Membuat File tsconfig.json**

File `tsconfig.json` adalah konfigurasi untuk TypeScript compiler.

**Cara membuat:**
```bash
tsc --init
```

Setelah menjalankan perintah ini, akan muncul file `tsconfig.json` dengan BANYAK opsi konfigurasi (sebagian besar di-comment dengan `//`).

**Dua pengaturan kunci yang perlu kita ubah:**

1. **rootDir** - Direktori tempat kode TypeScript berada
   ```json
   "rootDir": "./src"
   ```
   - Artinya: "Ambil semua kode TypeScript dari folder `src`"

2. **outDir** - Direktori tempat hasil compile disimpan
   ```json
   "outDir": "./build"
   ```
   - Artinya: "Simpan semua hasil compile di folder `build`"

**Contoh konfigurasi lengkap:**
```json
{
  "compilerOptions": {
    "rootDir": "./src",
    "outDir": "./build",
    // ... opsi lainnya ...
  }
}
```

### 📌 **Langkah 5: Compile dengan Konfigurasi**

Setelah `tsconfig.json` dibuat dan dikonfigurasi:

```bash
# Cukup jalankan perintah ini tanpa parameter file
tsc
```

Apa yang terjadi:
1. TypeScript compiler mencari file `tsconfig.json`
2. Membaca pengaturan `rootDir` dan `outDir`
3. Mengambil SEMUA file `.ts` dari folder `src`
4. Meng-compile semuanya
5. Menaruh hasil compile di folder `build`

### 📌 **Langkah 6: Mode Watch (Kompilasi Otomatis)**

**Masalah dengan cara manual:**
❌ Harus menjalankan `tsc` berulang kali setiap kali ada perubahan kode
❌ Tidak efisien untuk development

**Solusi: Mode Watch**

```bash
tsc --watch
```

Atau singkatnya:
```bash
tsc -w
```

Apa yang terjadi:
- TypeScript compiler akan terus berjalan di background
- Setiap kali ada file di folder `src` berubah (disimpan), compiler OTOMATIS:
  - Mendeteksi perubahan ("File change detected")
  - Meng-compile ulang
  - Mengupdate file di folder `build`

**Keuntungan:**
✅ Tidak perlu menjalankan `tsc` berulang kali
✅ Workflow lebih smooth untuk development
✅ Hasil compile selalu up-to-date

### 📌 **Ringkasan Alur Setup**

1. ✅ Buat folder proyek: `sort`
2. ✅ Buat file `index.ts` di dalam `src/`
3. ✅ Jalankan `tsc --init` untuk membuat `tsconfig.json`
4. ✅ Edit `tsconfig.json`: set `rootDir: "./src"` dan `outDir: "./build"`
5. ✅ Jalankan `tsc --watch` untuk kompilasi otomatis
6. ✅ Edit kode di `src/`, hasil otomatis muncul di `build/`

## 4. Bedah Kode & Error

### 📝 **Kode awal di index.ts**

```typescript
// File: src/index.ts
console.log("hi there");
```

**Penjelasan:**
- Ini adalah kode TypeScript sederhana untuk testing
- Fungsinya hanya menampilkan teks "hi there" ke console
- Saat di-compile, hasilnya akan sama persis di JavaScript (karena belum ada TypeScript-specific syntax)

### 📝 **Hasil Compile di index.js**

```javascript
// File: build/index.js (hasil compile)
console.log("hi there");
```

**Penjelasan:**
- Hasil compile dari `index.ts`
- Isinya sama karena kode awalnya hanya menggunakan JavaScript standard syntax
- Nanti akan berbeda jika kita menggunakan TypeScript features (types, interfaces, etc.)

### 📝 **Menambahkan Fungsi Baru (Testing Watch Mode)**

Instruktur menambahkan fungsi baru untuk testing:

```typescript
// File: src/index.ts (setelah ditambahkan)
console.log("hi there");

function logSomething() {
  console.log("something");
}
```

**Apa yang terjadi dengan Watch Mode:**

1. Simpan file `index.ts`
2. Compiler mendeteksi perubahan
3. Terminal menampilkan: "File change detected"
4. File `build/index.js` otomatis di-update:

```javascript
// File: build/index.js (setelah re-compile)
console.log("hi there");

function logSomething() {
  console.log("something");
}
```

**Keuntungan Watch Mode:**
✅ Tidak perlu menjalankan `tsc` manual
✅ Perubahan langsung terlihat di folder `build`
✅ Workflow development lebih efisien

### 🔴 **Error & Masalah yang Mungkin Terjadi**

| Masalah | Penyebab | Solusi |
|---------|----------|--------|
| Folder `build` masuk ke dalam `src` | VS Code menaruh folder baru ke direktori yang sedang aktif | Pastikan TIDAK memilih folder `src` saat membuat `build` |
| Hasil compile tidak muncul di `build` | `tsconfig.json` belum dikonfigurasi dengan benar | Cek lagi `rootDir` dan `outDir` |
| Harus compile manual berulang kali | Belum menggunakan mode watch | Gunakan `tsc --watch` atau `tsc -w` |
| File lama di `build` tidak ter-update | Watch mode belum berjalan | Jalankan `tsc --watch` dan biarkan terminal terbuka |

### 💡 **Tips Best Practices dari Instruktur**

1. **JANGAN edit file di folder `build`**
   - Folder `build` hanya untuk hasil compile
   - Edit file di folder `src` saja
   - Setiap compile akan menimpa file di `build`

2. **Selalu gunakan mode watch saat development**
   - Lebih efisien
   - Tidak perlu menjalankan `tsc` berulang kali
   - Hasil compile selalu up-to-date

3. **Pisahkan source code dan compiled code**
   - `src/` untuk kode yang diedit
   - `build/` untuk hasil compile
   - Proyek lebih rapi dan profesional

---

**📌 Status:** Setup proyek selesai! Kita siap untuk mulai menulis kode sorting di video berikutnya. 

**🎯 Konsep Kunci yang Dipelajari:**
- TypeScript Compiler (`tsc`)
- Konfigurasi dengan `tsconfig.json`
- Mode watch untuk development yang efisien
- Organisasi proyek yang rapi dengan `src/` dan `build/`
