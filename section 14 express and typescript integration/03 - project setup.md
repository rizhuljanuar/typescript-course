# Project Setup: Express + TypeScript

## 1. Inti Pembahasan (TL;DR)

Setup project untuk Express + TypeScript sama seperti sebelumnya: generate `package.json`, install dependencies (`nodemon`, `concurrently`), configure `tsconfig.json`, dan buat scripts untuk compile & run server. Kita juga buat struktur folder `src/` dan `build/`.

---

## 2. Visualisasi Konsep (Type System)

### 📁 Struktur Directory Project

```
server/                          ← Root project directory
│
├── 📦 package.json              ← Dependencies & scripts
├── ⚙️  tsconfig.json            ← TypeScript compiler config
│
├── 📂 src/                      ← Source TypeScript files
│   └── 📄 index.ts              ← Entry point
│       └── console.log("Hi there")
│
└── 📂 build/                    ← Compiled JavaScript files
    └── 📄 index.js              ← Generated from index.ts
```

### 🔄 Workflow Compile & Run

```
┌─────────────────────────────────────────────────────────────┐
│                    DEVELOPMENT WORKFLOW                     │
└─────────────────────────────────────────────────────────────┘

     1. WRITE CODE (TypeScript)
        ↓
     src/index.ts
        ↓
     console.log("Hi there")
        │
        ▼
     2. COMPILE (TypeScript Compiler)
        ↓
     $ npm run start:build
     ↓
     tsc -w (watch mode)
        │
        ▼
     3. OUTPUT (JavaScript)
        ↓
     build/index.js
        ↓
     console.log("Hi there")
        │
        ▼
     4. RUN (Node.js)
        ↓
     $ npm run start:run
     ↓
     nodemon build/index.js
        │
        ▼
     5. OUTPUT
        ↓
     Terminal: "Hi there"
```

### 🚀 Satu Command untuk Semua

```bash
$ npm start              # Run semua sekaligus!
├─ npm run start:build   # tsc -w (watch & compile)
└─ npm run start:run     # nodemon build/index.js

# Menggunakan concurrently untuk jalankan 2 proses paralel
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 📌 Langkah 1: Buat Directory Project

Instruktur mulai dengan membersihkan proses yang berjalan dari project sebelumnya:

```bash
# Stop proses yang running (dari project sebelumnya)
# Tekan Ctrl+C di terminal

# Pindah ke workspace directory
cd ~/workspace

# Buat directory baru untuk project Express
mkdir server
cd server
```

**Kenapa nama foldernya `server`?**
- Karena kita bikin Express server application
- Nama folder bisa apa saja, tapi `server` cukup deskriptif

---

### 📦 Langkah 2: Initialize Project dengan NPM

#### A. Generate `package.json`

```bash
npm init -y
```

**Apa yang terjadi?**
- NPM membuat file `package.json` dengan konfigurasi default
- Flag `-y` = otomatis jawab "yes" untuk semua prompt

**Output `package.json` (default):**
```json
{
  "name": "server",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC"
}
```

#### B. Generate `tsconfig.json`

```bash
tsc --init
```

**Apa yang terjadi?**
- TypeScript Compiler membuat file konfigurasi default `tsconfig.json`
- Berisi semua opsi compiler yang available (sebagian besar di-comment)

---

### 📥 Langkah 3: Install Dependencies

```bash
npm install nodemon concurrently
```

**Apa fungsi masing-masing package?**

| Package | Fungsi |
|---------|--------|
| **nodemon** | Auto-restart server saat file berubah (development only) |
| **concurrently** | Jalankan multiple commands npm secara paralel |

**Kenapa perlu `nodemon`?**
```bash
# TANPA nodemon → harus restart manual
$ node build/index.js
Server running...

# Kita edit file → harus stop & restart manual
Ctrl+C
$ node build/index.js

# DENGAN nodemon → auto-restart
$ nodemon build/index.js
Server running...
[nodemon] watching build/index.js
[nodemon] starting `node build/index.js`
# Edit file → nodemon otomatis detect & restart!
```

**Kenapa perlu `concurrently`?**
```bash
# Kita perlu jalankan 2 pros sekaligus:
# 1. tsc -w (TypeScript compiler watch mode)
# 2. nodemon build/index.js (run server)

# TANPA concurrently → butuh 2 terminal terpisah
Terminal 1: $ tsc -w
Terminal 2: $ nodemon build/index.js

# DENGAN concurrently → 1 terminal cukup!
$ concurrently "npm run start:build" "npm run start:run"
```

---

### 📁 Langkah 4: Buat Struktur Directory

#### A. Buat Folder `src` dan `build`

```bash
# Di root project directory
mkdir src
mkdir build
```

**⚠️ PENTING: Pastikan `build` di luar folder `src`!**

Instruktur warning ini karena:
- VS Code sering "nakal" buat folder di dalam `src` jika kita tidak hati-hati
- Struktur yang benar:

```
✅ BENAR:
server/
├── src/
└── build/

❌ SALAH:
server/
└── src/
    └── build/  ← JANGAN buat di sini!
```

#### B. Buat File Entry Point

Buat file `src/index.ts`:

```typescript
console.log("Hi there");
```

**Kenapa cuma console.log?**
- Ini cuma test untuk memastikan setup berhasil
- Nanti kita ganti dengan Express server code

---

### ⚙️ Langkah 5: Configure `tsconfig.json`

Buka `tsconfig.json` dan cari opsi `outDir` dan `rootDir`, lalu **uncomment**:

```json
{
  "compilerOptions": {
    // ... opsi lain ...

    // Output directory untuk compiled JavaScript
    "outDir": "./build",           // ← Dari comment jadi aktif

    // Root directory untuk source TypeScript
    "rootDir": "./src",            // ← Dari comment jadi aktif

    // ... opsi lain ...
  }
}
```

**Apa fungsi masing-masing opsi?**

| Opsi | Fungsi | Default Value |
|------|--------|---------------|
| **rootDir** | Folder tempat TypeScript files berada | (detect otomatis) |
| **outDir** | Folder untuk output JavaScript files | (same as rootDir) |

**Kenapa harus di-set?**

Tanpa konfigurasi ini:
```
src/index.ts → akan compile ke src/index.js (❌ overwrite TypeScript file!)
```

Dengan konfigurasi:
```
src/index.ts → akan compile ke build/index.js (✅ terpisah!)
```

---

### 📜 Langkah 6: Add Scripts di `package.json`

Hapus script `test` default, dan ganti dengan 3 scripts baru:

```json
{
  "name": "server",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "start:build": "tsc -w",
    "start:run": "nodemon build/index.js",
    "start": "concurrently npm:start:*"
  },
  "keywords": [],
  "author": "",
  "license": "ISC"
}
```

**Penjelasan tiap script:**

#### 1. `start:build` - Compile TypeScript

```bash
tsc -w
```

- `tsc` = TypeScript Compiler
- `-w` flag = **watch mode** (monitor perubahan file)

**Apa yang terjadi?**
```
$ npm run start:build

# TypeScript compiler mulai watch src/ folder
# Setiap kali ada perubahan di .ts file → auto-compile ke build/

[Output]
➜  ~ tsc -w
# (menunggu perubahan file...)
```

#### 2. `start:run` - Jalankan Server

```bash
nodemon build/index.js
```

- `nodemon` = Jalankan Node.js dengan auto-restart
- `build/index.js` = Entry point yang sudah di-compile

**Apa yang terjadi?**
```
$ npm run start:run

[nodemon] starting `node build/index.js`
Hi there
[nodemon] watching build/index.js
# (menunggu perubahan file untuk restart...)
```

#### 3. `start` - Jalankan Semua Sekaligus

```bash
concurrently npm:start:*
```

- `concurrently` = Jalankan multiple npm scripts paralel
- `npm:start:*` = Jalankan semua scripts yang prefix-nya `start:`

**Apa yang terjadi?**
```
$ npm start

[0]
[0] > tsc -w
[0]
[1]
[1] > nodemon build/index.js
[1]
[1] [nodemon] starting `node build/index.js`
[0] Hi there
[1] Hi there
```

**Kenapa pakai wildcard `*`?**
- Pattern `npm:start:*` akan match semua scripts yang diawali `start:`
- Jadi kita gak perlu tulis:
  ```bash
  # ❌ Manual (tidak fleksibel)
  concurrently "npm run start:build" "npm run start:run"

  # ✅ Dengan wildcard (otomatis detect semua start:* scripts)
  concurrently npm:start:*
  ```

---

### 🧪 Langkah 7: Test Setup

#### A. Run Pertama (Bisa Error)

```bash
$ npm start
```

**Instruktur bilang:** *"The first time we run this, we might see a nasty error message. That's totally fine."*

**Kenapa bisa error?**
- Build folder mungkin belum ada
- Atau ada race condition antara tsc dan nodemon

**Solusi:**
```bash
# Tekan Ctrl+C untuk stop
# Lalu run lagi
$ npm start
```

#### B. Run Kedua (Harus Success)

```
$ npm start

[0]
[0] > tsc -w
[0]
[1]
[1] > nodemon build/index.js
[1]
[1] [nodemon] 2.0.15
[1] [nodemon] to restart at any time, enter `rs`
[1] [nodemon] watching: build/index.js
[1] [nodemon] starting `node build/index.js`
[1] Hi there
[0]
```

**✅ Success!** Output "Hi there" muncul di terminal!

---

## 4. Bedah Kode & Konfigurasi

### 📄 Final `package.json`

```json
{
  "name": "server",
  "version": "1.0.0",
  "description": "Express + TypeScript Auth App",
  "main": "index.js",
  "scripts": {
    "start:build": "tsc -w",
    "start:run": "nodemon build/index.js",
    "start": "concurrently npm:start:*"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "dependencies": {
    "concurrently": "^8.2.0",
    "nodemon": "^3.0.1"
  }
}
```

### ⚙️ Final `tsconfig.json` (Relevant Parts)

```json
{
  "compilerOptions": {
    "target": "es2016",                          // JavaScript target version
    "module": "commonjs",                        // Module system
    "outDir": "./build",                         // ✅ Output directory
    "rootDir": "./src",                          // ✅ Source directory
    "strict": true,                              // Enable strict type checking
    "esModuleInterop": true,                     // Better import handling
    "skipLibCheck": true,                        // Skip .d.ts files check
    "forceConsistentCasingInFileNames": true
  }
}
```

---

## 5. Referensi Tambahan dari Context7

### 📚 TypeScript Compiler Options (Context7)

Berdasarkan dokumentasi TypeScript:

#### `tsconfig.json` Structure
```json
{
  "compilerOptions": {
    // Output structure
    "outDir": "./",                // Output directory for compiled files
    "rootDir": "./",               // Root directory of source files
    "declaration": true,           // Generate .d.ts files
    "declarationDir": "./types",   // Directory for .d.ts files

    // Module resolution
    "module": "commonjs",          // Module system: commonjs, es6, etc.
    "moduleResolution": "node",    // Strategy to resolve modules
    "baseUrl": "./",               // Base for module resolution
    "paths": {                     // Path aliases
      "@/*": ["src/*"]
    },

    // Type checking
    "strict": true,                // Enable all strict options
    "noImplicitAny": true,         // Error on implicit any type
    "strictNullChecks": true,      // Strict null checks

    // Emit
    "sourceMap": true,             // Generate .map files
    "removeComments": true,        // Remove comments in output
    "noEmitOnError": true          // Don't emit if errors
  },
  "include": ["src/**/*"],         // Files to include
  "exclude": ["node_modules"]      // Files to exclude
}
```

#### Watch Mode Compiler
```bash
# Run compiler in watch mode
$ tsc -w

# Watch specific file
$ tsc -w src/index.ts

# Watch with custom config
$ tsc -w --project tsconfig.build.json
```

---

### 📦 Best Practices: NPM Scripts (Context7)

#### Development vs Production Scripts

```json
{
  "scripts": {
    // Development
    "dev": "concurrently npm:start:*",
    "start:build": "tsc -w",
    "start:run": "nodemon build/index.js",

    // Production
    "build": "tsc",
    "start": "node build/index.js",

    // Utilities
    "clean": "rm -rf build",
    "prebuild": "npm run clean",
    "type-check": "tsc --noEmit"
  }
}
```

#### Script Execution Order
```bash
# Run single script
$ npm run dev

# Run multiple with concurrently
$ concurrently "npm run start:build" "npm run start:run"

# Run sequentially (one after another)
$ npm run clean && npm run build

# Run with prefix (all that match)
$ concurrently npm:start:*
```

---

## 6. Kesimpulan

### ✅ Setup Checklist

- [x] Buat directory `server/`
- [x] Initialize `package.json` dengan `npm init -y`
- [x] Generate `tsconfig.json` dengan `tsc --init`
- [x] Install dependencies: `nodemon`, `concurrently`
- [x] Buat folder `src/` dan `build/`
- [x] Configure `outDir` dan `rootDir` di `tsconfig.json`
- [x] Add 3 scripts: `start:build`, `start:run`, `start`
- [x] Buat file `src/index.ts` dengan test code
- [x] Run `npm start` dan verifikasi output

### 🎯 Next Step

Project setup sudah selesai! Di video selanjutnya kita akan:
- Mulai implement Express application
- Setup route handlers
- Implement authentication flow
- Mulai dengan **Versi 1 (Simple Implementation)**

**Ready to code! 🚀**
