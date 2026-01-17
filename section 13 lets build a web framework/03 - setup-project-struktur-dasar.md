# Setup Project: Struktur Dasar Web Framework

## 1. Inti Pembahasan (TL;DR)

Kita akan melakukan **setup awal project** untuk web framework kita. Langkahnya: buat folder baru bernama "Web", buat file `index.html` di root, buat folder `src` dengan file `index.ts` di dalamnya, lalu jalankan development server dengan Parcel. Tujuan akhirnya: melihat pesan "hi there" di console browser sebagai tanda semua setup berjalan dengan benar.

## 2. Visualisasi Konsep (Project Structure)

### Struktur Folder Project

```
workspace/
├── (project sebelumnya)
└── Web/                          ← Folder project baru yang akan kita buat
    ├── index.html                ← Entry point HTML
    └── src/                      ← Folder untuk semua kode TypeScript
        └── index.ts              ← Entry point TypeScript
```

### Setup Flow Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    PROJECT SETUP FLOW                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. Buat folder "Web" di workspace                          │
│     └──> mkdir Web && cd Web                                │
│                                                             │
│  2. Buat file index.html                                    │
│     └──> HTML + Script tag ke src/index.ts                  │
│                                                             │
│  3. Buat folder src + file index.ts                         │
│     └──> console.log("hi there")                            │
│                                                             │
│  4. Jalankan Parcel                                          │
│     └──> parcel index.html                                  │
│                                                             │
│  5. Verifikasi di Browser                                    │
│     └──> localhost:1234 → Console → "hi there"              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Perbandingan: Project Lama vs Project Baru

| Aspek | Project Sebelumnya | Project Baru (Web) |
|-------|-------------------|-------------------|
| **Lokasi** | `setstats/` directory | `workspace/Web/` |
| **Tool** | Parcel | Parcel (sama) |
| **Struktur** | index.html + src/index.ts | index.html + src/index.ts (sama) |

## 3. Penjelasan Detail (Step-by-Step)

### 📂 **Langkah 1: Membuat Folder Project Baru**

Instruktur berada di `setstats/` directory (project sebelumnya).

**Navigasi:**
```bash
# Dari project sebelumnya, naik satu level
cd ..

# Masuk ke workspace folder
cd workspace

# Buat folder baru untuk project web framework
mkdir Web

# Masuk ke folder project baru
cd Web
```

**Kenapa folder bernama "Web"?**
- Nama simple untuk project web framework kita
- Mudah diingat dan jelas lokasinya

### 💻 **Langkah 2: Membuka Code Editor**

Setelah berada di dalam folder `Web/`, instruktur membuka code editor (kemungkinan VS Code).

```bash
# Buka code editor di current directory
# (Command tergantung editor yang digunakan)
code .
```

### 📦 **Langkah 3: Parcel Installation Check**

Instruktur mengingatkan bahwa kita akan menggunakan Parcel lagi.

**Sudah pernah install Parcel sebelumnya?**
- **Jika BELUM:** Jalankan command install
- **Jika SUDAH:** Tidak perlu install lagi

**Command Install (jika belum pernah):**
```bash
npm install -g parcel-bundler
```

⚠️ **Note:** Di video sebelumnya disebutkan tentang npx, tapi di transkrip ini instruktur masih menyebutkan instalasi global. Kita ikuti yang ada di transkrip ini.

### 📄 **Langkah 4: Membuat File index.html**

Di dalam root project directory (`Web/`), buat file `index.html`.

**Struktur HTML yang dibuat:**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Web Framework</title>
</head>
<body>
    <script src="./src/index.ts"></script>
</body>
</html>
```

**Penjelasan elemen penting:**
- `<script>` tag dengan `src` property
- Path: `./src/index.ts` (pointing ke folder src dan file index.ts)
- **Perhatikan:** Di transkrip ini instruktur TIDAK menyebutkan `type="module"`, berbeda dengan video sebelumnya

### 📁 **Langkah 5: Membuat Folder src dan File index.ts**

Setelah membuat HTML, sekarang buat struktur untuk TypeScript:

```bash
# Buat folder src
mkdir src

# Buat file index.ts di dalam src
# (Ini dilakukan lewat code editor)
```

**Isi awal file `src/index.ts`:**

```typescript
console.log("hi there");
```

**Kenapa "hi there"?**
- Test sederhana untuk memastikan setup berjalan
- Pesan ini akan muncul di console browser

### 🚀 **Langkah 6: Menjalankan Parcel**

Kembali ke terminal, di dalam project directory (`Web/`):

```bash
parcel index.html
```

**Output yang diharapkan:**
```
Server running at http://localhost:1234
✨ Built in XXXms
```

**Yang terjadi saat command dijalankan:**
1. Parcel membaca file `index.html`
2. Parcel melihat script tag yang mengarah ke `src/index.ts`
3. Parcel menginstal TypeScript dependencies (muncul pesan "installing TypeScript")
4. Parcel memulai development server
5. File dibundle dan di-serve di `localhost:1234`

### 🔍 **Langkah 7: Verifikasi di Browser**

**Buka browser:**
1. Navigasi ke `http://localhost:1234`
2. Buka Developer Tools (F12 atau Right Click → Inspect)
3. Buka tab Console
4. Cari pesan: **"hi there"**

**Jika pesan muncul:**
✅ Setup berhasil! Semua bekerja dengan benar.

**Jika pesan TIDAK muncul:**
❌ Ada masalah dengan setup. Cek:
- Apakah file `index.ts` benar-benar ada?
- Apakah path di script tag benar?
- Apakah Parcel berjalan tanpa error?

## 4. Bedah Kode & File

### File 1: `index.html`

```html
<!DOCTYPE html>
<html>
<head>
    <title>Web Framework</title>
</head>
<body>
    <!-- Script tag mengarah ke entry point TypeScript -->
    <script src="./src/index.ts"></script>
</body>
</html>
```

**Poin penting:**
- `./src/index.ts` adalah **relative path** dari file `index.html`
- Parcel akan otomatis mencari file ini
- `index.html` adalah file yang kita serve ke Parcel

### File 2: `src/index.ts`

```typescript
// Test sederhana untuk verifikasi setup
console.log("hi there");
```

**Fungsi:**
- Verifikasi bahwa TypeScript berjalan
- Verifikasi bahwa Parcel membaca file dengan benar
- Test awal sebelum kita mulai coding framework yang sebenarnya

### Terminal Commands Recap

```bash
# 1. Navigasi ke workspace
cd ../workspace

# 2. Buat folder project
mkdir Web
cd Web

# 3. Install Parcel (jika belum pernah)
npm install -g parcel-bundler

# 4. Jalankan development server
parcel index.html
```

## ⚠️ Troubleshooting Common Issues

### Issue #1: Port Already in Use

**Error Message:**
```
Error: Port 1234 is already in use
```

**Penyebab:**
- Parcel server dari project sebelumnya masih berjalan

**Solusi:**
```bash
# 1. Cari process yang menggunakan port
# 2. Stop server sebelumnya dengan Ctrl+C
# 3. Jalankan lagi
parcel index.html
```

### Issue #2: TypeScript Not Found

**Error Message:**
```
Cannot find module 'typescript'
```

**Solusi:**
- Parcel seharusnya otomatis menginstall TypeScript
- Tunggu pesan "installing TypeScript" selesai
- Jika masih error, install manual:
  ```bash
  npm install -g typescript
  ```

### Issue #3: File Not Found

**Error Message:**
```
Cannot find file './src/index.ts'
```

**Solusi:**
- Cek apakah folder `src` sudah dibuat
- Cek apakah file `index.ts` ada di dalam folder `src`
- Cek apakah path di script tag benar (case-sensitive!)

## ✅ Checklist Setup Completion

Setelah mengikuti langkah-langkah di atas, pastikan:

- [ ] Folder project `Web/` sudah dibuat
- [ ] File `index.html` sudah dibuat di root
- [ ] Folder `src/` sudah dibuat
- [ ] File `src/index.ts` sudah dibuat dengan `console.log("hi there")`
- [ ] Parcel sudah berjalan di `http://localhost:1234`
- [ ] Browser menampilkan "hi there" di console
- [ ] Tidak ada error di console

---

## 🎯 Next Steps

Setelah setup selesai dan terverifikasi:
1. ✅ Base project siap
2. ✅ Development environment berjalan
3. ✅ Siap untuk mulai coding framework yang sebenarnya

**Selamat!** Anda sekarang memiliki base project yang siap untuk membangun web framework! 🚀

**Next Up:** Kita akan mulai menulis kode untuk framework kita sendiri! ⚡
