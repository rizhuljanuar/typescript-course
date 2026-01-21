# Membuat Komponen Pertama dengan TSX

## 1. Inti Pembahasan (TL;DR)

Video ini memulai pembangunan aplikasi dari nol dengan menghapus semua file di folder `src` dan membuat komponen React pertama menggunakan TypeScript. Instruktur menjelaskan perbedaan file extension `.tsx` vs `.ts`, membuat class-based component sederhana yang menampilkan "Hi there", dan me-render-nya ke DOM. Poin penting: TypeScript bekerja di belakang layar tanpa perlu menulis type annotation secara eksplisit di mana-mana - TypeScript bisa menginfer types secara otomatis.

---

## 2. Visualisasi Konsep

### Perbedaan File Extension: `.ts` vs `.tsx`

| Extension | Kapan Digunakan | Contoh |
|-----------|----------------|--------|
| **`.ts`** | File TypeScript murni **tanpa** JSX/React syntax | `types.ts`, `utils.ts`, `api.ts` |
| **`.tsx`** | File TypeScript **dengan** JSX/React syntax | `App.tsx`, `Component.tsx`, `Header.tsx` |

**Analogi Sederhana:**
- `.ts` = File TypeScript biasa (hanya logika)
- `.tsx` = File TypeScript untuk React (ada JSX/HTML)

### Struktur Project Setelah Cleanup

```
rrts/
├── public/
│   └── index.html          # HTML dengan <div id="root"></div>
├── src/
│   └── index.tsx           # ✅ File baru yang akan kita buat
├── package.json
└── tsconfig.json
```

### Flow Rendering Component ke DOM

```
┌─────────────────────────────────────────────────────────┐
│                    index.tsx                            │
│  1. Import React & ReactDOM                             │
│  2. Define Component (Class-based)                      │
│  3. Call ReactDOM.render()                              │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│              ReactDOM.render() Call                     │
│                                                         │
│  ReactDOM.render(                                       │
│    <App />,                    # Component              │
│    document.querySelector('#root') # DOM Element        │
│  )                                                     │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│                   public/index.html                     │
│                                                         │
│  <div id="root"></div>  ← React mount di sini          │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│                    Browser Display                      │
│                                                         │
│           Hi there                                      │
│    (Hasil render component App)                        │
└─────────────────────────────────────────────────────────┘
```

### Class-Based Component Structure

```typescript
// Struktur dasar Class Component di React + TypeScript

┌─────────────────────────────────────────────┐
│  1. Import                                  │
│     import React from 'react';              │
│     import ReactDOM from 'react-dom';       │
└─────────────────────────────────────────────┘
                  ↓
┌─────────────────────────────────────────────┐
│  2. Define Class Component                  │
│     class App extends React.Component {     │
│       render() {                            │
│         return <div>Hi there</div>;         │
│       }                                     │
│     }                                       │
└─────────────────────────────────────────────┘
                  ↓
┌─────────────────────────────────────────────┐
│  3. Render to DOM                           │
│     ReactDOM.render(                        │
│       <App />,                              │
│       document.querySelector('#root')       │
│     );                                      │
└─────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 3.1 Memulai Proyek Baru

**Masuk ke Directory Proyek:**
```bash
cd rrts
# Start code editor di dalam directory ini
```

**Observasi Awal:**
- Project terlihat seperti normal React project
- Ada folder `src` dengan beberapa file
- File-file memiliki extension `.tsx` (ada JSX di dalam)

### 3.2 Apa itu File `.tsx`?

**Definisi:**
- File `.tsx` = TypeScript file yang juga mengandung JSX
- JSX = JavaScript XML (syntax extension untuk React)
- Setiap kali kita membuat React component, gunakan extension `.tsx`

**Kapan Menggunakan `.ts` vs `.tsx`:**

| Situation | Extension |
|-----------|-----------|
| Membuat React component | `.tsx` |
| File utility functions | `.ts` |
| File type definitions/interfaces | `.ts` |
| File dengan JSX syntax | `.tsx` |
| File tanpa JSX syntax | `.ts` |

**Contoh:**
```typescript
// ✅ utils.ts - Tidak ada JSX
export const formatDate = (date: Date): string => {
  return date.toLocaleDateString();
};

// ✅ App.tsx - Ada JSX
import React from 'react';

export const App = () => {
  return <div>Hello</div>; // JSX = butuh .tsx
};
```

### 3.3 Cleanup: Mulai Dari Scratch

**Instruktur memilih untuk:**
1. ✅ Menghapus **seluruh folder `src`**
2. ✅ Membuat folder `src` baru yang kosong
3. ✅ Mulai 100% dari awal

**Kenapa?**
- Lebih mudah memahami setiap bagian
- Tidak ada kode yang tidak dimengerti
- Full control atas setiap file

### 3.4 Membuat File `src/index.tsx`

**Step 1: Buat folder `src` dan file `index.tsx`**
```
src/
└── index.tsx  ← File baru yang kita buat
```

**Step 2: Import Dependencies**
```typescript
import React from 'react';
import ReactDOM from 'react-dom';
```

**Penjelasan:**
- `React`: Library utama React
- `ReactDOM`: Library untuk rendering ke DOM

### 3.5 Membuat Class-Based Component

**Kode Pertama:**
```typescript
class App extends React.Component {
  render() {
    return <div>Hi there</div>;
  }
}
```

**Penjelasan Setiap Bagian:**

1. **`class App`**
   - Mendefinisikan class bernama `App`
   - Ini adalah nama komponen kita

2. **`extends React.Component`**
   - `App` mewarisi dari `React.Component`
   - Memberikan akses ke fitur-fitur React component

3. **`render()` method**
   - Method wajib di class component
   - Mengembalikan JSX (HTML-like syntax)

4. **`return <div>Hi there</div>`**
   - Mengembalikan elemen React
   - Akan ditampilkan di browser

### 3.6 Me-Render Component ke DOM

**Kode untuk Rendering:**
```typescript
ReactDOM.render(
  <App />,
  document.querySelector('#root')
);
```

**Penjelasan `ReactDOM.render()`:**

| Parameter | Deskripsi | Contoh |
|-----------|-----------|--------|
| **Pertama** | Component yang ingin dirender | `<App />` |
| **Kedua** | DOM element target | `document.querySelector('#root')` |

**Bagaimana Cara Kerjanya:**

1. **`<App />`**
   - Menggunakan component yang baru dibuat
   - Self-closing tag (seperti HTML tag)

2. **`document.querySelector('#root')`**
   - Mencari element dengan `id="root"`
   - Element ini ada di `public/index.html`
   - React akan me-render app di dalam div ini

### 3.7 Melihat `public/index.html`

**Isi file (ringkas):**
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>React App</title>
  </head>
  <body>
    <div id="root"></div>
    <!-- React akan me-mount di sini -->
  </body>
</html>
```

**Poin Penting:**
- Ada `<div id="root"></div>` di dalam body
- Ini adalah mounting point untuk React
- Semua React app akan dirender di dalam div ini

### 3.8 TypeScript bekerja di Belakang Layar

**Poin Penting dari Instruktur:**

> "Do you see anything inside of here that looks typescript specific? No, not really at all."

**Observasi:**
- Kode yang kita tulis **TIDAK** ada type annotation
- Tidak ada `: string`, `: number`, dll
- Tapi TypeScript **tetap bekerja**!

**Bagaimana Bisa?**
- TypeScript menginfer types secara otomatis
- Type definitions dari `@types/react` sudah termasuk
- TypeScript tahu:
  - `React.Component` adalah class dengan type tertentu
  - `render()` harus mengembalikan `React.ReactNode`
  - `ReactDOM.render()` butuh parameter dengan type tertentu

**Contoh Type Inference:**
```typescript
// ❌ Kita TIDAK menulis ini:
class App extends React.Component<any, any> {
  render(): React.ReactNode {
    return <div>Hi there</div>;
  }
}

// ✅ Tapi TypeScript TAHU semua types ini secara otomatis!
class App extends React.Component {
  render() {
    return <div>Hi there</div>;
  }
}
```

### 3.9 Menjalankan Development Server

**Command:**
```bash
npm start
```

**Yang Terjadi:**
1. React development server starts
2. Default port: `localhost:3000`
3. Browser opens automatically

**Issue: Port 3000 Already in Use**

**Problem:**
```
Something is already running on port 3000
```

**Penyebab:**
- Express application masih running (dari section sebelumnya)
- Port 3000 sudah dipakai

**Solusi:**
1. Stop Express server (Ctrl+C)
2. Restart React app
3. Atau biarkan Create React App pakai port lain (3001, 3002, dll)

### 3.10 Verifikasi di Browser

**Expected Result:**
```
Hi there
```

**Jika berhasil:**
- Browser menampilkan "Hi there"
- Tidak ada error di console
- Development server running dengan baik

---

## 4. Bedah Kode Lengkap

### 4.1 File Lengkap: `src/index.tsx`

```typescript
// src/index.tsx

// Import React dan ReactDOM
import React from 'react';
import ReactDOM from 'react-dom';

// 1. Define Class Component
class App extends React.Component {
  render() {
    // Return JSX yang akan dirender
    return <div>Hi there</div>;
  }
}

// 2. Render component ke DOM
ReactDOM.render(
  <App />,
  document.querySelector('#root')
);
```

### 4.2 Analisis Type Safety (Invisible tapi Aktif)

**Meskipun tidak ada type annotation, TypeScript tetap melindungi:**

#### **1. Component Return Type**
```typescript
class App extends React.Component {
  render() {
    // TypeScript tahu ini harus mengembalikan React.ReactNode
    return <div>Hi there</div>; // ✅ Valid
    return "string";            // ✅ Valid (string adalah ReactNode)
    return null;                // ✅ Valid (null adalah ReactNode)
    return undefined;           // ❌ Invalid (undefined bukan ReactNode)
  }
}
```

#### **2. ReactDOM.render Parameters**
```typescript
// Parameter 1: Component
ReactDOM.render(
  <App />,              // ✅ Valid - React element
  123,                  // ❌ Invalid - bukan React element
  document.querySelector('#root')
);

// Parameter 2: DOM Element
ReactDOM.render(
  <App />,
  document.querySelector('#root'), // ✅ Valid - Element | null
  null,                            // ❌ Invalid
  '#root'                          // ❌ Invalid - string, bukan Element
);
```

### 4.3 Alternative: Functional Component

**Instruktur menggunakan class component, tapi bisa juga functional:**

```typescript
// Functional component dengan TypeScript
const App = () => {
  return <div>Hi there</div>;
};

ReactDOM.render(
  <App />,
  document.querySelector('#root')
);
```

**Perbedaan:**
- Class component: `class App extends React.Component`
- Functional component: `const App = () => ...`

### 4.4 Kode dengan Explicit Types (Opsional)

**Jika ingin eksplisit dengan types:**

```typescript
import React from 'react';
import ReactDOM from 'react-dom';

// Interface untuk Props (kosong untuk saat ini)
interface AppProps {}

// Interface untuk State (kosong untuk saat ini)
interface AppState {}

// Class component dengan explicit types
class App extends React.Component<AppProps, AppState> {
  render(): React.ReactNode {
    return <div>Hi there</div>;
  }
}

ReactDOM.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
  document.querySelector('#root')!
);
```

**Tapi instruktur menekankan:**
- Tidak perlu selalu eksplisit
- TypeScript bisa menginfer otomatis
- Less is more!

---

## 5. Perbandingan: JavaScript vs TypeScript

### 5.1 React Component di JavaScript

```javascript
// JavaScript (tanpa TypeScript)
import React from 'react';
import ReactDOM from 'react-dom';

class App extends React.Component {
  render() {
    return <div>Hi there</div>;
  }
}

ReactDOM.render(
  <App />,
  document.querySelector('#root')
);
```

### 5.2 React Component di TypeScript

```typescript
// TypeScript (kode KURANG LEBIH SAMA!)
import React from 'react';
import ReactDOM from 'react-dom';

class App extends React.Component {
  render() {
    return <div>Hi there</div>;
  }
}

ReactDOM.render(
  <App />,
  document.querySelector('#root')
);
```

**Perbedaan:**
- **Kode:** Sama persis!
- **File extension:** `.js` → `.tsx`
- **Safety:** TypeScript memberikan type checking di belakang layar
- **Tooling:** Better IntelliSense, error detection, dll

### 5.3 TypeScript Benefits yang "Invisible"

Meskipun kode terlihat sama, TypeScript memberikan:

| Benefit | JavaScript | TypeScript |
|---------|-----------|------------|
| **Type Checking** | ❌ Runtime error | ✅ Compile-time error |
| **IntelliSense** | ⚠️ Terbatas | ✅ Lengkap |
| **Refactoring** | ❌ Manual | ✅ Otomatis |
| **Documentation** | ⚠️ Perlu docs | ✅ Self-documenting |
| **Error Prevention** | ❌ Minim | ✅ Maksimal |

---

## 6. Troubleshooting Common Issues

### Issue 1: "React is not defined"

**Problem:**
```
ReferenceError: React is not defined
```

**Solution:**
```typescript
// ❌ Lupa import React
class App extends React.Component {
  render() {
    return <div>Hi there</div>;
  }
}

// ✅ Import React
import React from 'react';
class App extends React.Component {
  render() {
    return <div>Hi there</div>;
  }
}
```

### Issue 2: "Cannot read property 'querySelector' of null"

**Problem:**
`document.querySelector('#root')` mengembalikan `null`

**Solution:**
```typescript
// ❌ Tidak ada error checking
ReactDOM.render(
  <App />,
  document.querySelector('#root') // Bisa null!
);

// ✅ Dengan null check
const root = document.querySelector('#root');
if (!root) {
  throw new Error('Failed to find the root element');
}
ReactDOM.render(<App />, root);
```

### Issue 3: Port 3000 Already in Use

**Problem:**
```
Port 3000 is already in use
```

**Solution:**
```bash
# Option 1: Stop process lain di port 3000
# Cari dan kill process

# Option 2: Biarkan React pakai port lain
# Create React App akan otomatis pakai 3001, 3002, dll
```

### Issue 4: File Not Found

**Problem:**
```
Module not found: Can't resolve './src/index'
```

**Solution:**
- Pastikan file `src/index.tsx` ada
- Pastikan tidak typo di nama file
- Restart development server

---

## 7. Best Practices dari Instruktur

### ✅ DO's (Lakukan)

1. **Gunakan `.tsx` untuk React components**
   ```typescript
   // ✅ Correct
   App.tsx
   Header.tsx
   Button.tsx
   ```

2. **Percayai Type Inference**
   - TypeScript bisa menginfer types otomatis
   - Tidak perlu selalu eksplisit

3. **Mulai Sederhana**
   - Seperti instruktur: mulai dari "Hi there"
   - Tambah kompleksitas gradually

### ❌ DON'Ts (Hindari)

1. **Jangan gunakan `.ts` untuk React components**
   ```typescript
   // ❌ Wrong
   App.ts  // Akan error jika ada JSX
   ```

2. **Jangan over-annotate**
   ```typescript
   // ❌ Too much
   class App extends React.Component<AppProps, AppState, any> {
     render(): React.ReactNode {
       return <div>Hi there</div> as React.ReactElement<any>;
     }
   }
   ```

3. **Jangan lupa import React**
   ```typescript
   // ❌ Missing import
   class App extends React.Component { } // Error!

   // ✅ With import
   import React from 'react';
   class App extends React.Component { } // Works!
   ```

---

## 8. Summary Checklist

Setelah video ini, Anda harus bisa:

- [ ] ✅ Memahami perbedaan `.ts` vs `.tsx`
- [ ] ✅ Membuat class component sederhana
- [ ] ✅ Menggunakan `ReactDOM.render()`
- [ ] ✅ Menjalankan development server (`npm start`)
- [ ] ✅ Melihat hasil di browser
- [ ] ✅ Memahami bahwa TypeScript bekerja di belakang layar
- [ ] ✅ Mengetahui bahwa tidak perlu type annotation di mana-mana

**Next Steps:**
Di video berikutnya, kita akan melanjutkan setup dan mulai membangun struktur Redux! 🚀
