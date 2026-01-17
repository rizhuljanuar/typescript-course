# Setup Environment & Visual Studio Code

## 1. Inti Pembahasan (TL;DR)
Video ini menjelaskan cara menginstal **TypeScript Compiler** menggunakan npm dan mengonfigurasi **Visual Studio Code** sebagai editor kode utama. Tujuannya adalah menyiapkan lingkungan kerja lokal agar siap untuk menulis dan mengompilasi kode TypeScript menjadi JavaScript.

---

## 2. Visualisasi Konsep (Alur Setup)

### Alur Instalasi TypeScript
```
┌─────────────────┐      npm install -g typescript      ┌──────────────────┐
│  Komputer Anda  │ ──────────────────────────────────► │ TypeScript Compiler (TSC) │
└─────────────────┘                                      └──────────────────┘
                                                                  │
                                                                  ▼
                                                    ┌─────────────────────────┐
                                                    │ Kode TypeScript (.ts)   │
                                                    │         ↓               │
                                                    │ Kode JavaScript (.js)   │
                                                    └─────────────────────────┘
```

### Perbandingan: TypeScript vs JavaScript
| Aspek | TypeScript | JavaScript |
|-------|-----------|------------|
| Ekstensi File | `.ts` | `.js` |
| Perlu Kompilasi? | **YA** (TSC → JS) | TIDAK (langsung jalan) |
| Type Checking | ✅ Ada | ❌ Tidak ada |
| Browser Bisa Baca? | Tidak (harus di-compile dulu) | Ya |

---

## 3. Penjelasan Detail (Step-by-Step)

### A. Instalasi TypeScript Compiler
1. **Prasyarat:** Node.js dan npm sudah terinstal di komputer Anda.
2. **Perintah Instalasi:**
   ```bash
   npm install -g typescript
   ```
   - Flag `-g` berarti instalasi secara **global** (bisa diakses dari mana saja di terminal).

3. **Verifikasi Instalasi:**
   ```bash
   tsc --help
   ```
   - Jika muncul pesan bantuan, berarti instalasi berhasil.
   - Jika muncul error, ada masalah dengan instalasi npm Anda.

4. **Apa itu TSC?**
   - `TSC` = **TypeScript Compiler**
   - Fungsinya: Mengubah kode TypeScript → JavaScript agar bisa dijalankan di browser atau Node.js.

---

### B. Instalasi Visual Studio Code (VSCode)
- **Rekomendasi:** VSCode adalah editor terbaik untuk TypeScript menurut instruktur.
- **Cara Instal:**
  1. Buka browser dan cari "Visual Studio Code download".
  2. Klik tombol **Download** hijau di sebelah kiri.
  3. **Mac:** Drag & drop aplikasi ke folder Applications.
  4. **Windows:** Jalankan installer (klik Next beberapa kali).

---

### C. Konfigurasi VSCode

#### 1. Tambahkan `code` ke PATH
- **Tujuan:** Bisa membuka VSCode langsung dari terminal.
- **Langkah:**
  1. Di VSCode, tekan `Ctrl+Shift+P` (atau `Cmd+Shift+P` di Mac).
  2. Cari: **"Install 'code' command in PATH"**.
  3. Klik untuk mengaktifkan.
- **Cara Pakai:**
  ```bash
  code .
  ```
  → Membuka VSCode di direktori aktif.

#### 2. Instal Ekstensi **Prettier**
- **Apa itu Prettier?**
  - Code formatter otomatis.
  - Setiap kali Anda save, kode akan rapi dan konsisten.
- **Cara Instal:**
  1. Di VSCode, klik ikon **Extensions** di sidebar kiri.
  2. Cari: **"Prettier - Code formatter"** (oleh Prettier).
  3. Klik **Install**.

#### 3. Konfigurasi Prettier
- **Format on Save:**
  1. Buka Settings (`Ctrl+,` atau `Cmd+,`).
  2. Cari: **"Format on Save"**.
  3. Centang opsi ini.
- **Gunakan Single Quote:**
  1. Di Settings, cari: **"Prettier: Single Quote"**.
  2. Centang untuk menggunakan tanda kutip satu (`'`).
- **Indentasi 2 Spasi:**
  1. Di Settings, cari: **"Tab Size"**.
  2. Ubah dari 4 menjadi **2**.

#### 4. Ganti Tema Menjadi **Solarized Light**
- **Langkah:**
  1. Buka Command Palette (`Ctrl+Shift+P`).
  2. Cari: **"Preferences: Color Theme"**.
  3. Pilih: **Solarized Light**.

#### 5. Sembunyikan Activity Bar
- **Langkah:**
  1. Di Settings, cari: **"Activity Bar: Visible"**.
  2. Hapus centang untuk menyembunyikan sidebar kiri.

---

## 4. Bedah Kode & Error

### Perintah Instalasi TypeScript
```bash
npm install -g typescript
```
- **Jika Error:** Cek apakah npm sudah terinstal dengan benar.

### Verifikasi TSC
```bash
tsc --help
```
- **Output yang Diharapkan:** Daftar perintah yang tersedia di TSC.
- **Jika Error:** Instalasi TypeScript mungkin gagal atau PATH belum dikonfigurasi.

### Membuka VSCode dari Terminal
```bash
code .
```
- **Catatan:** Pastikan Anda membuka **terminal baru** setelah menginstal "code in PATH". Jika tidak, perintah ini mungkin tidak dikenali.

---

## 5. Ringkasan
Setelah mengikuti langkah-langkah ini, Anda sudah siap untuk:
✅ Menulis kode TypeScript.
✅ Mengompilasinya menggunakan `tsc`.
✅ Menggunakan VSCode dengan Prettier untuk formatting otomatis.
