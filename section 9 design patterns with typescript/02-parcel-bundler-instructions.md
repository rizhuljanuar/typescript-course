# Instruksi Parcel Bundler - Updated Command

## 1. Inti Pembahasan (TL;DR)
Di versi terbaru Parcel, ada perubahan **CARA menjalankan command**. Sebelumnya cukup ketik `parcel index.html`, sekarang **WAJIB** menambahkan `npx` di depannya. Jadi command yang benar adalah: `npx parcel index.html`. Ini berlaku untuk **SEMUA** command Parcel di kursus ini ke depan!

---

## 2. Visualisasi Konsep (Command Change)

### Tabel Perbandingan Command: Lama vs Baru

| Versi | Command | Status | Keterangan |
|-------|---------|--------|------------|
| **Versi Lama** | `parcel index.html` | ❌ **TIDAK BERLAKU** | Command ini tidak akan jalan di versi Parcel terbaru |
| **Versi Baru** | `npx parcel index.html` | ✅ **WAJIB DIPAKAI** | Harus pakai `npx` di depan semua command Parcel |

### Flow Diagram Menjalankan Project

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    FLOW MENJALANKAN PROJECT                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. PASTIKAN PARCEL TERINSTALL                                          │
│     └─> npm install parcel                                              │
│                                                                         │
│  2. JALANKAN DENGAN COMMAND BARU (WAJIB PAKAI NPX!)                    │
│     └─> npx parcel index.html                                          │
│                                                                         │
│  3. PARCEL AKAN:                                                        │
│     ✓ Membaca file index.html                                           │
│     ✓ Menemukan script TypeScript yang di-import                        │
│     ✓ Meng-compile TypeScript ke JavaScript secara otomatis             │
│     ✓ Membuka server development (biasanya di http://localhost:1234)    │
│                                                                         │
│  4. BUKA BROWSER                                                        │
│     └─> Akses URL yang diberikan Parcel                                 │
│                                                                         │
│  5. EDIT CODE → AUTO RELOAD                                             │
│     └─> Setiap save file, browser akan auto-refresh                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Apa itu `npx`? (Penjelasan Singkat)

```
┌────────────────────────────────────────────────────────────┐
│                   APA ITU NPX?                             │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  npx = "Node Package eXecute"                              │
│                                                            │
│  Fungsi:                                                   │
│  - Menjalankan package yang terinstall di node_modules     │
│  - Tanpa perlu setup global script                         │
│  - Memastikan versi package yang sesuai dengan project     │
│                                                            │
│  Kenapa WAJIB dipakai?                                     │
│  - Parcel versi terbaru mengharuskan penggunaan npx       │
│  - Command langsung "parcel" tanpa npx tidak akan jalan    │
│  - Ini adalah standar baru dalam ekosistem npm            │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### Apa yang Berubah?
Instruktur memberikan **update penting** untuk lecture yang akan datang:
- **Sebelumnya**: Parcel bisa dijalankan dengan command langsung
- **Sekarang**: Di versi Parcel yang lebih baru, **HARUS** pakai `npx`
- **Reminder**: Ada edit reminder di video untuk menekankan hal ini

### Kenapa Perubahan Ini Penting?
1. **Compatibility**: Versi Parcel terbaru mengubah cara execution
2. **Error Prevention**: Tanpa `npx`, command akan **FAIL** dan error
3. **Future-Proof**: Ini adalah standar baru untuk menjalankan CLI tools

### Aturan Emas untuk Course Ini
> **"Going forward, you will need to use npx anytime it is shown to run Parcel in the course."**

Artinya:
- **SETIAP KALI** lihat command Parcel di video/tutorial
- **TAMBAHKAN** `npx` di depannya
- Contoh: Jika video tulis `parcel index.html`, Anda jalankan `npx parcel index.html`

### Contoh Penerapan dalam Project

Berikut contoh command yang akan dipakai sepanjang course:

| Task | Command di Video (Lama) | Command yang Harus Anda Pakai (Baru) |
|------|------------------------|-------------------------------------|
| Jalankan dev server | `parcel index.html` | `npx parcel index.html` |
| Build untuk production | `parcel build index.html` | `npx parcel build index.html` |

### Tips Praktis
1. **Buat Habit**: Selalu ketik `npx` dulu, baru ketik command Parcel
2. **Copy-Paste**: Jangan asal copy dari video, pastikan tambahkan `npx`
3. **Error Handling**: Jika lupa pakai `npx`, error yang muncul biasanya:
   ```
   parcel: command not found
   ```
   Solusi: Tambah `npx` di depan!

---

## 4. Bedah Kode & Command

### Command yang BENAR

```bash
# ✅ BENAR - Dengan npx (WAJIB)
npx parcel index.html
```

**Output yang diharapkan:**
```
Server running at http://localhost:1234
Built in 1.23s
```

### Command yang SALAH

```bash
# ❌ SALAH - Tanpa npx (TIDAK AKAN JALAN)
parcel index.html
```

**Error yang mungkin muncul:**
```
bash: parcel: command not found
```

### Setup Package.json (Reference)

```json
{
  "name": "typescript-map-app",
  "version": "1.0.0",
  "description": "TypeScript Google Map Application",
  "scripts": {
    "start": "npx parcel index.html",
    "build": "npx parcel build index.html"
  },
  "devDependencies": {
    "parcel": "^2.x.x",
    "typescript": "^5.x.x"
  }
}
```

### Flow Setup Project Lengkap

```bash
# 1. Inisialisasi project
npm init -y

# 2. Install dependencies
npm install parcel typescript --save-dev

# 3. Jalankan dengan command BARU (WAJIB npx)
npx parcel index.html

# 4. Browser akan auto-open ke localhost
# Bisa juga akses manual ke URL yang ditampilkan Parcel
```

### Checklist Sebelum Menjalankan Parcel

Sebelum menjalankan `npx parcel index.html`, pastikan:

- [ ] `package.json` sudah ada
- [ ] `parcel` sudah terinstall di `node_modules`
- [ ] `index.html` sudah ada di root folder
- [ ] TypeScript files sudah siap di folder `src/`
- [ ] Command menggunakan `npx` (bukan `parcel` langsung)

### Troubleshooting

| Masalah | Penyebab | Solusi |
|---------|----------|--------|
| `parcel: command not found` | Lupa pakai `npx` | Gunakan `npx parcel index.html` |
| `Cannot find module 'typescript'` | TypeScript belum terinstall | Jalankan `npm install typescript --save-dev` |
| `Error: Cannot find file 'index.html'` | File tidak ada di lokasi | Pastikan `index.html` ada di root directory |
| Port sudah dipakai | Proses Parcel masih jalan | Kill process atau gunakan port berbeda |

---

## Catatan Penting

🚨 **PERINGATAN PENTING:**
- **JANGAN** menjalankan `parcel` tanpa `npx`
- **SELALU** gunakan `npx parcel` untuk command Parcel apapun
- Perubahan ini berlaku untuk **SELURUH** course ke depan

📝 **KEY TAKEAWAY:**
Command dasar yang harus diingat:
```bash
npx parcel index.html
```

🎯 **BEST PRACTICE:**
Untuk mempermudah, bisa tambahkan script di `package.json`:
```json
"scripts": {
  "dev": "npx parcel index.html"
}
```
Lalu cukup jalankan: `npm run dev`

📚 **CONTEKS KURSUS:**
Ini adalah persiapan sebelum mulai building project di lecture berikutnya. Pastikan sudah paham command ini sebelum lanjut ke coding!

🔄 **REFERENSI:**
Update ini diberikan oleh instruktur karena adanya perubahan di Parcel versi terbaru. Ini adalah bagian dari **reminder edit** yang ada di video.
