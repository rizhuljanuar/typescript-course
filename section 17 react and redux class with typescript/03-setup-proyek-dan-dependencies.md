# Setup Proyek dan Dependencies

## 1. Inti Pembahasan (TL;DR)

Video ini membahas persiapan proyek React + Redux + TypeScript menggunakan **boilerplate yang sudah disediakan**. Ada file zip berisi project starter yang dibuat dengan Create React App. Setelah download dan extract, kita tinggal menjalankan `npm install` untuk menginstall semua dependencies. **Penting:** Ada warning dari React 18 tentang `ReactDOM.render` yang sudah deprecated, dan solusinya adalah menggunakan `createRoot` API yang baru.

---

## 2. Visualisasi Konsep

### Perbandingan ReactDOM API: Lama vs Baru

#### **Cara Lama (React 17) - DEPRECATED**
```typescript
// ❌ Cara lama - Tidak direkomendasikan di React 18
import ReactDOM from 'react-dom';
import App from './App';

ReactDOM.render(<App />, document.getElementById('root'));
```

**Masalah:**
- `ReactDOM.render` sudah tidak supported di React 18
- Aplikasi akan berjalan seolah-olah menggunakan React 17
- Muncul warning di console

#### **Cara Baru (React 18) - RECOMMENDED**
```typescript
// ✅ Cara baru - Menggunakan createRoot API
import ReactDOM from 'react-dom/client';
import App from './App';

const el = document.getElementById('root');
const root = ReactDOM.createRoot(el!); // Perlu ! operator
root.render(<App />);
```

**Keuntungan:**
- Menggunakan API terbaru React 18
- Tidak ada warning
- Support fitur-fitur baru React 18 (Concurrent features)

### Flow Setup Proyek

```
┌─────────────────────────────────────────────────────────────┐
│          1. DOWNLOAD BOILERPLATE ZIP FILE                   │
│    (Lampiran lecture - file rrts.zip)                       │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│          2. EXTRACT ZIP FILE                                │
│    Lokasi development biasa Anda                            │
│    Contoh: /Users/nama/Documents/react-projects/rrts       │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│          3. OPEN TERMINAL & NAVIGATE                        │
│    cd rrts                                                  │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│          4. INSTALL DEPENDENCIES                            │
│    npm install                                              │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│          5. READY TO CODE!                                  │
│    Semua dependencies sudah terinstall                      │
│    Tidak perlu install dependencies lainnya                 │
└─────────────────────────────────────────────────────────────┘
```

### Struktur Project Boilerplate

```
rrts/
├── node_modules/          # Setelah npm install
├── public/
│   ├── index.html         # HTML utama
│   └── ...
├── src/
│   ├── App.tsx            # Main App component
│   ├── App.css            # Styling
│   ├── index.tsx          # Entry point - 🔴 AKAN MUNCUL WARNING
│   ├── index.css          # Global styles
│   └── ...
├── package.json           # Dependencies dan scripts
├── tsconfig.json          # TypeScript configuration
├── README.md
└── yarn.lock              # Atau package-lock.json
```

### Perbedaan Render Flow

**ReactDOM.render (Lama):**
```
React Element → ReactDOM.render() → DOM (Sync)
                    ↓
             Langsung update DOM
```

**createRoot (Baru):**
```
React Element → createRoot() → Root Container
                    ↓
              root.render() → DOM (Concurrent/Scheduled)
                    ↓
             Optimized rendering
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 3.1 Boilerplate yang Disediakan

**Apa itu Boilerplate?**
- Project starter yang sudah digenerate dengan Create React App
- Sudah termasuk semua konfigurasi TypeScript
- Sudah termasuk basic React setup
- Tidak perlu setup dari awal

**Kenapa Menggunakan Boilerplate?**
- Hemat waktu - tidak perlu setup project dari nol
- Konsistensi - semua peserta course punya starting point yang sama
- Fokus pada pembelajaran TypeScript + Redux, bukan setup tools

**Lokasi File:**
- Lampiran (attachment) di lecture ini
- Filename: `rrts.zip`
- Berisi project React dengan TypeScript

### 3.2 Langkah-langkah Setup

#### **Step 1: Download dan Extract**
1. Download file `rrts.zip` dari lampiran lecture
2. Extract ke lokasi development biasa Anda
3. Pastikan folder bernama `rrts` terbentuk

#### **Step 2: Navigate ke Directory**
```bash
cd rrts
```
- Gunakan terminal application favorit Anda
- Pastikan Anda berada di dalam folder `rrts`

#### **Step 3: Install Dependencies**
```bash
npm install
```
- Command ini akan menginstall semua dependencies yang diperlukan
- Termasuk React, ReactDOM, TypeScript, dan lain-lain
- Proses ini mungkin memakan waktu beberapa menit

### 3.3 Penting: Tidak Perlu Install Dependencies Lain

**Note dari Instruktur:**
- Karena menggunakan boilerplate ini, **ANDA TIDAK PERLU** menginstall dependencies lain untuk project ini
- Semua package yang diperlukan sudah ada di `package.json`
- Cukup jalankan `npm install` sekali di awal

**Dependencies yang sudah termasuk:**
- ✅ React
- ✅ React-DOM
- ✅ TypeScript
- ✅ @types/react
- ✅ @types/react-dom
- ✅ Redux (akan ditambahkan nanti)
- ✅ React-Redux (akan ditambahkan nanti)

### 3.4 ReactDOM Warning di React 18

**Warning yang Akan Muncul:**

Setelah menjalankan project dan membuka browser, Anda akan melihat warning ini di console:

```
react-dom.development.js:86 Warning: ReactDOM.render is no longer supported in React 18.
Use createRoot instead. Until you switch to the new API, your app will behave as if it's running React 17.
```

**Penyebab:**
- Boilerplate menggunakan syntax lama `ReactDOM.render()`
- React 18 mengubah API rendering
- Syntax lama masih bekerja tapi tidak direkomendasikan

### 3.5 Dua Opsi untuk Menangani Warning

#### **Opsi 1: Ignore Warning (Abaikan Saja)**
- Warning ini tidak akan break aplikasi Anda
- Aplikasi akan tetap berjalan normal
- Behaves like React 17 (fitur React 18 tidak aktif)
- Cocok jika fokus Anda hanya belajar TypeScript + Redux

#### **Opsi 2: Update ke createRoot API (Direkomendasikan)**

Update `index.tsx` untuk menggunakan API baru:

```typescript
// index.tsx - Updated untuk React 18
import ReactDOM from "react-dom/client";

const el = document.getElementById("root");

// ⚠️ PENTING: Perlu tambahkan ! operator
const root = ReactDOM.createRoot(el!);

class App extends React.Component {
  render() {
    return <div>Hi there</div>;
  }
}

root.render(<App />);
```

### 3.6 Bug di DefinitelyTyped: Kenapa Perlu `!` Operator?

**Masalah:**
Ada bug di DefinitelyTyped (repository type definitions untuk TypeScript) untuk ReactDOM.

**Solusi:**
Tambahkan `!` (non-null assertion operator) setelah `getElementById`:

```typescript
// ❌ Tanpa ! - Mungkin error di TypeScript
const el = document.getElementById("root");
const root = ReactDOM.createRoot(el); // Error!

// ✅ Dengan ! - Fix untuk bug DefinitelyTyped
const el = document.getElementById("root");
const root = ReactDOM.createRoot(el!); // Works!
```

**Penjelasan `!` Operator:**
- Non-null assertion operator
- Memberitahu TypeScript: "Saya yakin ini tidak null"
| Biasanya `getElementById` bisa return `null` jika element tidak ditemukan
- Tapi di React app, kita tahu `div#root` pasti ada

**Kenapa Bug Ini Ada?**
- Type definitions untuk `createRoot` belum sempurna
- Expected parameter adalah `Element | DocumentFragment`
- Tapi TypeScript tidak mengerti bahwa `el!` sudah pasti ada

---

## 4. Bedah Kode & Implementasi

### 4.1 Kode Awal di index.tsx (Boilerplate)

**Sebelum Update (Deprecated):**
```typescript
// src/index.tsx - Cara lama
import React from 'react';
import ReactDOM from 'react-dom';
import './index.css';
import App from './App';

ReactDOM.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
  document.getElementById('root')
);
```

**Masalah dengan kode ini:**
- Menggunakan `ReactDOM.render()` yang deprecated
- Akan muncul warning di console
- Tidak mendapat benefit React 18 features

### 4.2 Kode Setelah Update (React 18 Compatible)

**Setelah Update (Recommended):**
```typescript
// src/index.tsx - Cara baru React 18
import React from 'react';
import ReactDOM from 'react-dom/client'; // Perhatikan path-nya!
import './index.css';
import App from './App';

// Get root element
const el = document.getElementById('root');

// Create root dengan ! operator untuk fix bug DefinitelyTyped
const root = ReactDOM.createRoot(el!);

// Render app
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

**Perubahan Kunci:**
1. ✅ Import path berubah: `'react-dom'` → `'react-dom/client'`
2. ✅ Method berubah: `ReactDOM.render()` → `ReactDOM.createRoot()`
3. ✅ Call pattern berubah: Sekali create, lalu `render()`

### 4.3 Perbandingan Lengkap

| Aspect | ReactDOM.render (Lama) | createRoot (Baru) |
|--------|------------------------|-------------------|
| **Import** | `import ReactDOM from 'react-dom'` | `import ReactDOM from 'react-dom/client'` |
| **Initialization** | Tidak ada | `createRoot(element)` |
| **Rendering** | `ReactDOM.render(<App />, element)` | `root.render(<App />)` |
| **React Version** | React 17 style | React 18 style |
| **Concurrent Features** | ❌ Tidak support | ✅ Support |
| **Warnings** | ⚠️ Deprecated warning | ✅ No warnings |

### 4.4 Alternative: Safe Approach tanpa `!` Operator

Jika Anda tidak nyaman menggunakan `!` operator, bisa gunakan approach ini:

```typescript
import ReactDOM from 'react-dom/client';
import App from './App';

const el = document.getElementById('root');

// Safe check - tapi verbose
if (!el) {
  throw new Error('Failed to find the root element');
}

const root = ReactDOM.createRoot(el);
root.render(<App />);
```

**Atau dengan type guard:**
```typescript
import ReactDOM from 'react-dom/client';
import App from './App';

function ensureRootExists(): HTMLElement {
  const el = document.getElementById('root');
  if (!el) {
    throw new Error('Root element not found');
  }
  return el;
}

const root = ReactDOM.createRoot(ensureRootExists());
root.render(<App />);
```

### 4.5 Package.json Dependencies

**Isi package.json (setelah npm install):**
```json
{
  "name": "rrts",
  "version": "0.1.0",
  "private": true,
  "dependencies": {
    "@testing-library/jest-dom": "^5.16.4",
    "@testing-library/react": "^13.1.1",
    "@testing-library/user-event": "^13.5.0",
    "@types/jest": "^27.4.1",
    "@types/node": "^16.11.27",
    "@types/react": "^18.0.5",
    "@types/react-dom": "^18.0.1",
    "react": "^18.0.0",
    "react-dom": "^18.0.0",
    "react-scripts": "5.0.1",
    "typescript": "^4.6.3",
    "web-vitals": "^2.1.4"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  },
  "eslintConfig": {
    "extends": [
      "react-app",
      "react-app/jest"
    ]
  },
  "browserslist": {
    "production": [
      ">0.2%",
      "not dead",
      "not op_mini all"
    ],
    "development": [
      "last 1 chrome version",
      "last 1 firefox version",
      "last 1 safari version"
    ]
  }
}
```

**Dependencies Penting untuk TypeScript + React:**
- ✅ `typescript`: Compiler TypeScript
- ✅ `@types/react`: Type definitions untuk React
- ✅ `@types/react-dom`: Type definitions untuk ReactDOM
- ✅ `@types/node`: Type definitions untuk Node.js
- ✅ `react-scripts`: Build tool dari Create React App

---

## 5. Troubleshooting Common Issues

### Issue 1: Warning Muncul di Browser Console

**Problem:**
```
Warning: ReactDOM.render is no longer supported in React 18.
```

**Solution:**
Update `src/index.tsx` ke use `createRoot` seperti dijelaskan di atas.

### Issue 2: TypeScript Error di `createRoot(el!)`

**Problem:**
```
TS2345: Argument of type 'HTMLElement | null' is not assignable to parameter of type 'Element'.
```

**Solution:**
Pastikan Anda menggunakan `!` operator:
```typescript
const root = ReactDOM.createRoot(el!); // Tambah !
```

### Issue 3: `npm install` Gagal

**Problem:**
```
npm ERR! code ERESOLVE
```

**Solution:**
Coba gunakan `--legacy-peer-deps` flag:
```bash
npm install --legacy-peer-deps
```

Atau delete `node_modules` dan `package-lock.json`, lalu coba lagi:
```bash
rm -rf node_modules package-lock.json
npm install
```

### Issue 4: Project Tidak Start

**Problem:**
`npm start` tidak berjalan atau error

**Solution:**
Pastikan Anda berada di directory yang benar:
```bash
pwd  # Cek current directory
ls   # Cek apakah package.json ada di directory ini
npm start
```

---

## 6. Next Steps: Persiapan Coding

Setelah setup selesai, di lecture berikutnya kita akan:

1. ✅ Setup Redux store dengan TypeScript
2. ✅ Create action types dan action creators
3. ✅ Implement reducers dengan type safety
4. ✅ Connect Redux ke React components
5. ✅ Implement todo fetching dan deletion features

**Project Structure yang Akan Dibangun:**
```
rrts/
├── src/
│   ├── components/       # React components
│   ├── redux/           # Redux setup
│   │   ├── actionTypes.ts
│   │   ├── actions.ts
│   │   ├── reducers.ts
│   │   └── store.ts
│   ├── types/           # TypeScript interfaces
│   └── index.tsx        # Entry point ✅ Sudah di-update
```

---

## 7. Checklist Setup

Sebelum lanjut ke lecture berikutnya, pastikan:

- [ ] ✅ File `rrts.zip` sudah didownload
- [ ] ✅ File sudah di-extract
- [ ] ✅ Sudah `cd rrts` di terminal
- [ ] ✅ Sudah menjalankan `npm install`
- [ ] ✅ `node_modules` folder sudah ada
- [ ] ✅ `index.tsx` sudah di-update untuk React 18 (opsional tapi direkomendasikan)
- [ ] ✅ Bisa menjalankan `npm start` tanpa error
- [ ] ✅ Browser menampilkan aplikasi React default

**Siap untuk mulai coding dengan Redux + TypeScript!** 🚀
