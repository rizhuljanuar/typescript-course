# Update Setup: JSON Server dan Parcel Script

## 1. Inti Pembahasan (TL;DR)

Ada **dua update penting** untuk setup project kita. **Pertama:** JSON server sebaiknya di-install **secara local** (bukan global) menggunakan `npm install json-server@0`. Kita menggunakan versi `@0` (latest versi sebelum 1.0) karena versi 1.0+ saat ini masih broken. **Kedua:** Script di `package.json` perlu di-update karena sekarang kita menggunakan `npx` untuk menjalankan Parcel, jadi scriptnya berubah dari direct command menjadi menggunakan npx.

## 2. Visualisasi Konsep (Setup Changes)

### Instalasi JSON Server: Global vs Local

```
┌─────────────────────────────────────────────────────────────────┐
│         JSON SERVER INSTALLATION: GLOBAL vs LOCAL               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ❌ CARA LAMA (Global Installation)                             │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  npm install -g json-server                             │   │
│  │                                                          │   │
│  │  Problems:                                              │   │
│  │  - Menginstall ke seluruh sistem                        │   │
│  │  - Bisa konflik dengan project lain                     │   │
│  │  - Versi global bisa beda dengan kebutuhan project      │   │
│  │  - Sulit manage versi per project                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ✅ CARA BARU (Local Installation)                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  npm install json-server@0                              │   │
│  │                   ──┬──                                  │   │
│  │                     └─ Versi < 1.0 (stable)              │   │
│  │                                                          │   │
│  │  Benefits:                                              │   │
│  │  - Terisolasi di project ini saja                       │   │
│  │  - Versi spesifik untuk project ini                     │   │
│  │  - Tidak mempengaruhi project lain                      │   │
│  │  - Tercatat di package.json                             │   │
│  │  - Bisa di-commit ke git                                │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Version Tag: Kenapa @0?

```
┌─────────────────────────────────────────────────────────────────┐
│              VERSION TAG EXPLANATION                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  VERSION SYNTAX:                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  npm install json-server@0                              │   │
│  │                      ──┬──                               │   │
│  │                        └─ Version tag/semver range       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  APA ARTI @0?:                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  @0  → Install versi terbaru yang dimulai dengan 0.x.x  │   │
│  │        (yaitu versi terakhir sebelum 1.0.0)             │   │
│  │                                                          │   │
│  │  Contoh: Jika versi available adalah:                   │   │
│  │  - 0.17.4  ← Latest stable (ini yang akan diinstall)   │   │
│  │  - 1.0.0  ← Broken, tidak akan diinstall               │   │
│  │  - 1.1.0  ← Broken, tidak akan diinstall               │   │
│  │  - 2.0.0  ← Broken, tidak akan diinstall               │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  KENAPA VERSI 1.0+ BROKEN?:                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Instruktur menjelaskan:                                │   │
│  │  "all 1.0+ versions are currently very broken"          │   │
│  │                                                          │   │
│  │  Issues yang mungkin:                                   │   │
│  │  - Breaking changes yang tidak compatible               │   │
│  │  - Bugs yang belum di-fix                               │   │
│  │  - API changes yang drastis                             │   │
│  │  - Fitur yang tidak berfungsi dengan benar              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ALTERNATIF VERSION TAGS:                                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  json-server@0       → Latest 0.x.x (recommended) ✅    │   │
│  │  json-server@0.17.4   → Versi spesifik                  │   │
│  │  json-server@latest   → Versi terbaru (risiko broken ❌)│   │
│  │  json-server          → Sama dengan @latest             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Parcel Script Update

```
┌─────────────────────────────────────────────────────────────────┐
│            PARCEL SCRIPT UPDATE IN package.json                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ❌ SCRIPT LAMA (Direct Parcel Command)                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  {                                                      │   │
│  │    "scripts": {                                         │   │
│  │      "start:parcel": "parcel index.html"  ←❌ Asumsi   │   │
│  │    }                                                    │   │
│  │  }                                                      │   │
│  │                                                          │   │
│  │  Problem:                                               │   │
│  │  - Asumsi Parcel terinstall global                     │   │
│  │  - Tidak konsisten dengan npx approach                 │   │
│  │  - Bisa gagal jika Parcel tidak terinstall global      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ✅ SCRIPT BARU (Using npx)                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  {                                                      │   │
│  │    "scripts": {                                         │   │
│  │      "start:parcel": "npx parcel index.html" ←✅ Benar │   │
│  │    }                                                    │   │
│  │  }                                                      │   │
│  │                                                          │   │
│  │  Benefits:                                              │   │
│  │  - Konsisten dengan npx approach                        │   │
│  │  - Tidak perlu install global                          │   │
│  │  - Selalu gunakan versi Parcel dari project            │   │
│  │  - Lebih portable dan reproducible                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Project Dependencies Structure

```
┌─────────────────────────────────────────────────────────────────┐
│              PROJECT DEPENDENCIES STRUCTURE                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  package.json Structure:                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  {                                                      │   │
│  │    "name": "web-framework",                            │   │
│  │    "version": "1.0.0",                                 │   │
│  │    "scripts": {                                         │   │
│  │      "start:parcel": "npx parcel index.html"           │   │
│  │    },                                                    │   │
│  │    "dependencies": {                                    │   │
│  │      "json-server": "^0.17.4"  ← Local dependency       │   │
│  │    }                                                    │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  Folder Structure Setelah Install:                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  project-folder/                                        │   │
│  │  ├── node_modules/           ← Dependencies installed  │   │
│  │  │   ├── json-server/        ← Local installation      │   │
│  │  │   └── .bin/               ← Executables             │   │
│  │  ├── package.json            ← Dependencies list        │   │
│  │  ├── package-lock.json       ← Locked versions          │   │
│  │  ├── index.html                                        │   │
│  │  └── src/                                               │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  Usage Commands:                                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  # Install dependencies                                 │   │
│  │  npm install                                            │   │
│  │                                                         │   │
│  │  # Run Parcel development server                        │   │
│  │  npm run start:parcel                                   │   │
│  │                                                         │   │
│  │  # Run JSON Server (akan dijelaskan nanti)             │   │
│  │  npx json-server db.json                                │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### 📦 **Perubahan 1: Install JSON Server Secara Local**

**Update Penting dari Instruktur:**

Instruktur memberikan update bahwa di lecture selanjutnya kita akan meng-install JSON server. Awalnya mungkin akan diinstruksikan untuk install secara global, tapi ada **perbaikan**:

**Instruktur menjelaskan:**
> "In the upcoming lecture, we will be installing our JSON server globally"
> "It would actually be a better idea to install this locally to our web project"

**Kenapa Local Installation Lebih Baik?**

1. **Project Isolation:**
   - Dependencies ter-lock ke project ini
   - Tidak mempengaruhi project lain di komputer yang sama
   - Setiap developer punya setup yang sama

2. **Version Control:**
   - Versi tercatat di `package.json`
   - Bisa di-commit ke git
   - Reproducible builds

3. **No Global Pollution:**
   - Tidak menginstall ke sistem global
   - Menghindari konflik versi antar project
   - Lebih bersih dan terorganisir

**Command yang Benar:**
```bash
# Install json-server secara local
npm install json-server@0
```

### 🏷️ **Penjelasan Version Tag @0**

**Instruktur menjelaskan kenapa @0:**
> "Note - We are installing the latest version less than 1.0 as all 1.0+ versions are currently very broken"

**Apa artinya @0?**

Dalam semver (Semantic Versioning):
- `@0` berarti: "Install versi terbaru yang major version-nya 0"
- Ini akan meng-install versi seperti `0.17.4` (bukan `1.0.0` ke atas)

**Kenapa 1.0+ Broken?**

Instruktur menekankan:
> "all 1.0+ versions are currently very broken"

Ini bisa berarti:
- Breaking changes yang mengganggu
- Bugs critical
- API incompatibility
- Fitur yang tidak berfungsi

**Alternative Version Tags:**
```bash
# Recommended (stable pre-1.0)
npm install json-server@0

# Specific version
npm install json-server@0.17.4

# Risky (bisa dapat broken 1.0+)
npm install json-server@latest

# Same as latest
npm install json-server
```

### 🔄 **Perubahan 2: Update Script di package.json**

**Perubahan untuk Konsistensi dengan npx**

Karena sekarang kita menggunakan `npx` untuk menjalankan Parcel (seperti yang dijelaskan di lecture awal), script di `package.json` harus konsisten.

**Script Lama (Asumsi):**
```json
{
  "scripts": {
    "start:parcel": "parcel index.html"
  }
}
```

**Masalah dengan script lama:**
- Asumsi Parcel ter-install secara global
- Tidak konsisten dengan pendekatan npx yang kita gunakan
- Bisa gagal jika Parcel tidak ada di global

**Script Baru (Updated):**
```json
{
  "scripts": {
    "start:parcel": "npx parcel index.html"
  }
}
```

**Instruktur menjelaskan:**
> "Now that we are using npx to run Parcel, our command should instead be the following"

**Keuntungan script baru:**
1. ✅ Konsisten dengan cara kita menjalankan Parcel
2. ✅ Tidak perlu install global
3. ✅ Lebih portable antar machine
4. ✅ Sesuai dengan modern npm practices

### 📝 **Struktur package.json Lengkap**

Setelah update, `package.json` akan terlihat seperti ini:

```json
{
  "name": "typescript-web-framework",
  "version": "1.0.0",
  "description": "Building a web framework with TypeScript",
  "scripts": {
    "start:parcel": "npx parcel index.html"
  },
  "dependencies": {
    "json-server": "^0.17.4"
  }
}
```

**Breakdown:**
- **name:** Nama project
- **version:** Versi project
- **scripts:** Commands yang bisa di-run dengan `npm run`
- **dependencies:** Packages yang dibutuhkan project

### 🔧 **Cara Menggunakan Scripts**

**Menjalankan Parcel dengan script:**
```bash
# Cara 1: Menggunakan script (recommended)
npm run start:parcel

# Cara 2: Langsung dengan npx (tetap bisa)
npx parcel index.html
```

**Keduanya menghasilkan hasil yang sama**, tapi menggunakan script lebih konsisten dengan practice di course ini.

### 💾 **package-lock.json akan Dibuat**

Setelah menjalankan `npm install`, file `package-lock.json` akan otomatis dibuat:

```json
{
  "name": "typescript-web-framework",
  "lockfileVersion": 2,
  "requires": true,
  "dependencies": {
    "json-server": {
      "version": "0.17.4",
      "resolved": "https://registry.npmjs.org/json-server/-/json-server-0.17.4.tgz",
      "integrity": "sha512-..."
    }
  }
}
```

**Fungsi package-lock.json:**
- Lock exact versions dari semua dependencies
- Ensure reproducible installs
- Should be committed to git

## 4. Bedah Kode & Konfigurasi

### package.json Lengkap dengan Comments

```json
{
  "name": "typescript-web-framework",
  "version": "1.0.0",
  "description": "Custom web framework built with TypeScript",
  "main": "src/index.ts",
  "scripts": {
    "start:parcel": "npx parcel index.html",
    "start": "npm run start:parcel"
  },
  "keywords": ["typescript", "framework", "web"],
  "author": "",
  "license": "ISC",
  "dependencies": {
    "json-server": "^0.17.4"
  }
}
```

### npm Commands Reference

```bash
# Install json-server secara local
npm install json-server@0

# Install semua dependencies di package.json
npm install

# Menjalankan Parcel development server
npm run start:parcel

# Shortcut untuk start (jika ada "start" script)
npm start

# Menjalankan JSON Server (akan dijelaskan di video berikutnya)
npx json-server db.json

# Melihat installed packages
npm list --depth=0
```

### Folder Structure Setelah Installation

```
project-folder/
├── node_modules/              ← Created by npm install
│   ├── json-server/           ← Local installation
│   │   ├── lib/
│   │   ├── bin/
│   │   └── package.json
│   └── .bin/                  ← Executables
│       └── json-server
├── src/
│   ├── index.ts
│   └── models/
│       └── User.ts
├── index.html
├── package.json               ← Updated file
└── package-lock.json          ← Auto-generated
```

### Comparison: Global vs Local Installation

```bash
# ═══════════════════════════════════════════════════════════
# GLOBAL INSTALLATION (Tidak disarankan)
# ═══════════════════════════════════════════════════════════
npm install -g json-server

# Usage:
json-server db.json

# Problems:
# - Tidak tercatat di package.json
# - Bisa konflik dengan project lain
# - Versi bisa beda antar developer
# - Sulit di-reproduce

# ═══════════════════════════════════════════════════════════
# LOCAL INSTALLATION (Disarankan) ✅
# ═══════════════════════════════════════════════════════════
npm install json-server@0

# Usage:
npx json-server db.json

# Benefits:
# - Tercatat di package.json
# - Terisolasi per project
# - Versi konsisten antar developer
# - Reproducible builds
```

### Version Ranges Explained

```json
{
  "dependencies": {
    "json-server": "^0.17.4",
    "other-package": "~1.2.3",
    "exact-package": "2.0.0"
  }
}
```

**Caret (^) - Compatible with version:**
- `^0.17.4` = >=0.17.4 <0.18.0
- Akan update ke patch/minor versions, tapi bukan major
- Default untuk npm install

**Tilde (~) - Approximately equivalent to:**
- `~1.2.3` = >=1.2.3 <1.3.0
- Hanya akan update patch versions
- Lebih konservatif dari ^

**Exact version:**
- `2.0.0` = Hanya versi 2.0.0
- Paling strict, tidak akan update

### Alternative: Using npm Scripts for json-server

```json
{
  "scripts": {
    "start:parcel": "npx parcel index.html",
    "start:api": "npx json-server db.json",
    "start": "npm-run-all --parallel start:parcel start:api",
    "dev": "npm-run-all --parallel start:parcel start:api"
  },
  "dependencies": {
    "json-server": "^0.17.4",
    "npm-run-all": "^4.1.5"
  }
}
```

Dengan setup ini, kita bisa menjalankan keduanya sekaligus:
```bash
npm run dev  # Menjalankan Parcel dan json-server bersamaan
```

### Troubleshooting Common Issues

**Issue 1: "json-server command not found"**
```bash
# ❌ Problem
json-server db.json
# > Command not found

# ✅ Solution (gunakan npx)
npx json-server db.json
```

**Issue 2: "Wrong version installed"**
```bash
# Cek versi yang terinstall
npm list json-server

# Jika dapat versi 1.0+ (broken), uninstall dulu
npm uninstall json-server

# Install ulang dengan versi yang benar
npm install json-server@0
```

**Issue 3: "Parcel script not working"**
```bash
# Pastikan script menggunakan npx
# ❌ Wrong
"start:parcel": "parcel index.html"

# ✅ Correct
"start:parcel": "npx parcel index.html"
```

---

## 📋 Summary: Setup Updates

1. ✅ **JSON Server Local Installation:**
   - Gunakan `npm install json-server@0`
   - Version `@0` untuk menghindari broken 1.0+ versions
   - Terisolasi di project ini

2. ✅ **Parcel Script Update:**
   - Ubah script dari `parcel index.html` ke `npx parcel index.html`
   - Konsisten dengan npx approach
   - Lebih portable dan reproducible

3. ✅ **package.json Updated:**
   - Dependencies tercatat dengan benar
   - Scripts menggunakan npx
   - Siap untuk collaboration

---

## 🎯 Next Steps

Setelah setup updates, kita siap untuk:
- Menggunakan JSON Server untuk fake API
- Mengimplementasikan sync system (fetch/save data)
- Integrasi event system dengan data fetching

**Next Up:** JSON Server Setup dan Sync System Implementation! 🌐💾
