# Setup Starter TypeScript Project

## 1. Inti Pembahasan (TL;DR)
Video ini menjelaskan cara menyiapkan **starter project TypeScript** yang sudah berisi file konfigurasi dan dependensi yang dibutuhkan untuk materi di Section 1. Prosesnya meliputi download file zip, ekstrak, masuk ke folder project, dan instalasi dependensi dengan npm.

---

## 2. Visualisasi Konsep (Struktur Project)

### Alur Setup Starter Project
```
┌─────────────────┐      Download Zip File       ┌──────────────────┐
│  Website Kursus │ ───────────────────────────► │   fetchjson.zip   │
└─────────────────┘                              └──────────────────┘
                                                          │
                                                          ▼
                                                  ┌──────────────────┐
                                                  │ Extract/Unzip    │
                                                  └──────────────────┘
                                                          │
                                                          ▼
                                                  ┌──────────────────┐
                                                  │ fetchjson/       │
                                                  │  ├── package.json │
                                                  │  ├── tsconfig.json│
                                                  │  └── node_modules/│
                                                  └──────────────────┘
                                                          │
                                                          ▼
                                                  ┌──────────────────┐
                                                  │ npm install      │
                                                  └──────────────────┘
```

### Struktur Folder Project
```
fetchjson/
├── 📄 package.json          # Konfigurasi project & dependensi
├── 📄 tsconfig.json         # Konfigurasi TypeScript compiler
├── 📁 node_modules/         # Dependensi yang diinstall via npm
└── 📝 (file TypeScript lain)
```

---

## 3. Penjelasan Detail (Step-by-Step)

### A. Download Starter Project
1. **Lokasi File:** Ada di lecture ini (attachment berupa `.zip`).
2. **Isi Zip:**
   - File konfigurasi TypeScript (`tsconfig.json`).
   - File konfigurasi npm (`package.json`).
   - Semua dependensi yang dibutuhkan untuk Section 1.

### B. Ekstrak File Zip
- Ekstrak file zip ke environment development Anda.
- Pastikan file diekstrak dengan benar dan bisa diakses.

### C. Masuk ke Folder Project
```bash
cd fetchjson
```
- **Penjelasan:** Perintah `cd` (change directory) untuk berpindah ke folder `fetchjson`.
- **Penting:** Semua perintah selanjutnya harus dijalankan **di dalam folder ini**.

### D. Instalasi Dependensi
```bash
npm install
```
- **Fungsi:** Mendownload semua library yang didefinisikan di `package.json`.
- **Hasil:** Folder `node_modules/` akan dibuat otomatis.
- **Waktu:** Tergantung koneksi internet dan jumlah dependensi.

### E. Versi Node.js yang Direkomendasikan
- **Gunakan:** Node.js **LTS** (Long Term Support).
- **Hindari:**
  - ❌ Versi yang sudah **outdated** (terlalu tua).
  - ❌ Versi **terbaru** (might have bugs/incompatible).
- **Alasan:** LTS adalah versi stabil dan paling aman untuk development.

---

## 4. Bedah Kode & Error

### Perintah cd (Change Directory)
```bash
cd fetchjson
```
- **Error yang Mungkin Terjadi:**
  ```
  bash: cd: fetchjson: No such file or directory
  ```
  **Penyebab:** Anda tidak berada di folder yang benar atau nama folder berbeda.
  **Solusi:** Cek dengan `ls` atau `dir` untuk memastikan folder `fetchjson` ada.

### Perintah npm install
```bash
npm install
```
- **Error yang Mungkin Terjadi:**
  ```
  npm: command not found
  ```
  **Penyebab:** npm tidak terinstal atau tidak ada di PATH.
  **Solusi:** Install Node.js (npm otomatis terinstal bersama Node.js).

  ```
  EACCES: permission denied
  ```
  **Penyebab:** Tidak punya akses write di folder.
  **Solusi:** Gunakan `sudo npm install` (Linux/Mac) atau pastikan punya akses folder.

### Cek Versi Node.js
```bash
node --version
# Output yang diharapkan: v20.x.x (LTS)
```
- **Jika bukan LTS:**
  - Kunjungi [nodejs.org](https://nodejs.org/)
  - Download versi LTS (bukan Current).

---

## 5. Ringkasan
Setelah mengikuti langkah-langkah ini, Anda sudah siap untuk:
✅ Menggunakan starter project yang sudah terkonfigurasi.
✅ Menjalankan kode TypeScript tanpa konfigurasi manual.
✅ Mengembangkan project dengan dependensi yang lengkap.

**Langkah Selanjutnya:** Kita akan mulai menulis kode TypeScript menggunakan project ini! 🚀
