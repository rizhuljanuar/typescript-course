# Setup Development Environment: Parcel dengan npx

## 1. Inti Pembahasan (TL;DR)

Sebelum mulai coding framework, kita perlu setup development environment. **Parcel bundler** adalah tool yang akan kita gunakan. Kabar baiknya: kita **TIDAK perlu menginstall** Parcel secara global di sistem. Cukup gunakan **npx** untuk menjalankan Parcel langsung tanpa instalasi. Satu-satunya yang perlu dilakukan: menambahkan atribut `type="module"` pada script tag di HTML.

## 2. Visualisasi Konsep (Development Workflow)

### Cara Lama vs Cara Baru

| Aspek | Cara Lama (Global Install) | Cara Baru (npx) |
|-------|---------------------------|-----------------|
| **Install** | `npm install -g parcel-bundler` | ❌ Tidak perlu install! |
| **Run** | `parcel index.html` | `npx parcel index.html` |
| **Keuntungan** | - | ✅ Tanpa instalasi global, ✅ Selalu versi terbaru |

### Development Workflow Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    DEVELOPMENT WORKFLOW                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. Buat file index.html dengan type="module"               │
│     └──> <script type="module" src="./src/index.ts"></script>│
│                                                             │
│  2. Jalankan development server                              │
│     └──> npx parcel index.html                              │
│                                                             │
│  3. Parcel otomatis:                                        │
│     ├── Bundle TypeScript → JavaScript                      │
│     ├── Start development server                            │
│     └── Hot reload (auto-refresh saat code berubah)         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Struktur File Project

```
project-folder/
├── index.html          ← Entry point HTML
├── src/
│   └── index.ts       ← Entry point TypeScript
└── package.json       ← (Opsional untuk dependencies lain)
```

## 3. Penjelasan Detail (Step-by-Step)

### 📦 **Apa itu Parcel?**

**Parcel** adalah bundler tool yang akan kita gunakan untuk proyek web framework ini. Fungsinya:
- Meng-compile TypeScript menjadi JavaScript
- Bundle semua file menjadi satu
- Menjalankan development server
- Hot reload otomatis

### 🔄 **Perubahan Cara Penggunaan (Important Reminder)**

Instruktur mengingatkan bahwa di lecture sebelumnya di course ini, mungkin ada instruksi untuk menginstall Parcel secara global:

**Cara Lama (Tidak perlu lagi):**
```bash
npm install -g parcel-bundler
```

**Kenapa tidak perlu lagi?**
- Parcel versi baru bisa dijalankan langsung dengan **npx**
- Tidak perlu menginstall apa pun secara global
- Lebih simple dan lebih bersih

### 🚀 **Cara Menggunakan npx**

**npx** adalah package runner yang datang bersama npm (versi 5.2+)

**Keuntungan menggunakan npx:**
1. ✅ Tidak perlu install global
2. ✅ Otomatis menggunakan versi terbaru
3. ✅ Tidak memenuhi disk space
4. ✅ Tidak ada konflik versi

### 📝 **Konfigurasi HTML yang Benar**

Ini adalah bagian **PALING PENTING** dan sering lupa!

**Script Tag WAJIB memiliki `type="module"`:**

```html
<!-- ❌ SALAH - Tanpa type="module" -->
<script src="./src/index.ts"></script>

<!-- ✅ BENAR - Dengan type="module" -->
<script type="module" src="./src/index.ts"></script>
```

**Kenapa `type="module"` wajib?**
- Mengaktifkan ES6 modules
- Memungkinkan import/export statements
- Diperlukan oleh Parcel untuk proper bundling
- Scope isolation untuk variabel

## 4. Bedah Kode & Konfigurasi

### 1. File `index.html` - Entry Point

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TypeScript Web Framework</title>
</head>
<body>
    <div id="app"></div>

    <!-- ⚠️ JANGAN LUPA: type="module" -->
    <script type="module" src="./src/index.ts"></script>
</body>
</html>
```

### 2. File `src/index.ts` - Entry Point TypeScript

```typescript
// Ini adalah entry point untuk aplikasi kita
// Nanti kita akan isi dengan kode framework

console.log('Web Framework is starting...');

// Import akan bekerja karena type="module"
// import { SomeClass } from './some-file';
```

### 3. Menjalankan Development Server

**Single Command untuk semuanya:**

```bash
# Jalankan di terminal
npx parcel index.html
```

**Apa yang akan terjadi:**
```
Server running at http://localhost:1234
✨ Built in 1.23s
```

### 4. Output Terminal Expectation

```
$ npx parcel index.html

> parcel@x.x.x
> Building...

✨ Built in 234ms

Server running at http://localhost:1234      ← Buka ini di browser
√ Built in 456ms                             ← Hot reload saat code berubah
```

## 📋 Quick Reference Command

| Command | Keterangan |
|---------|-----------|
| `npx parcel index.html` | Jalankan development server |
| `npx parcel build index.html` | Build untuk production |
| `Ctrl + C` | Stop development server |

## ⚠️ Common Mistakes yang Harus Dihindari

### Mistake #1: Lupa `type="module"`

```html
<!-- ❌ INI SALAH -->
<script src="./src/index.ts"></script>

<!-- Error yang mungkin muncul: -->
<!-- - Cannot use import statement outside a module -->
<!-- - Unexpected token 'export' -->
```

### Mistake #2: Masih Install Global

```bash
# ❌ Tidak perlu ini lagi!
npm install -g parcel-bundler

# ✅ Cukup gunakan npx saja
npx parcel index.html
```

### Mistake #3: Path File Salah

```bash
# ❌ Salah - file tidak ada
npx parcel src/index.html

# ✅ Benar - file index.html ada di root
npx parcel index.html
```

---

## ✅ Checklist Setup Development Environment

Sebelum lanjut ke coding framework, pastikan:

- [ ] Folder project sudah dibuat
- [ ] File `index.html` sudah dibuat dengan `<script type="module">`
- [ ] File `src/index.ts` sudah dibuat
- [ ] Bisa menjalankan `npx parcel index.html` tanpa error
- [ ] Browser bisa membuka `http://localhost:1234`
- [ ] Console browser menunjukkan log dari TypeScript

---

## 🎯 Ready to Build!

Setelah environment siap, kita sudah siap untuk mulai membangun web framework kita sendiri! Langkah berikutnya: kita akan mulai coding struktur framework.

**Next Up:** Struktur dasar Web Framework ⚡
