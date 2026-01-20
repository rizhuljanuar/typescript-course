# Setup Environment untuk Metadata Testing

## 1. Inti Pembahasan (TL;DR)

Sebelum kita mulai bereksperimen dengan **reflect-metadata**, ada satu konfigurasi penting yang perlu dilakukan di `tsconfig.json`: ubah **target** dari `es2016` ke `es5`. Ini penting agar kode yang dihasilkan kompatibel dengan lebih banyak environment dan sesuai dengan yang digunakan di video.

---

## 2. Visualisasi Konsep (TypeScript Target)

### 🎯 Perbedaan ES5 vs ES2016

```
┌─────────────────────────────────────────────────────────────────────┐
│              TYPESCRIPT TARGET COMPARISON                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ES5 (ECMAScript 5)                                                 │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ • JavaScript tahun 2009                                      │   │
│  │ • Support: SEMUA browser modern + IE11+                     │   │
│  │ • Output: Lebih verbose (function, var)                     │   │
│  │ • Decorators: Transpiled ke helper functions                │   │
│  │ • Metadata: Compatible dengan reflect-metadata              │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  ES2016 (ECMAScript 2016)                                           │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ • JavaScript tahun 2016                                      │   │
│  │ • Support: Browser modern saja                              │   │
│  │ • Output: Lebih clean (arrow functions, const/let)           │   │
│  │ • Decorators: Native syntax (experimental)                   │   │
│  │ • Metadata: Compatible tapi butuh polyfill                  │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  💡 REKOMENDASI INSTRUKTUR:                                        │
│     Gunakan ES5 untuk compatibility maksimal!                      │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 📊 Contoh Output Kode: ES5 vs ES2016

```typescript
// INPUT (TypeScript)
class MyClass {
  myMethod(param: string) {
    return param;
  }
}

// OUTPUT - ES5
var MyClass = /** @class */ (function () {
  function MyClass() {
  }
  MyClass.prototype.myMethod = function (param) {
    return param;
  };
  return MyClass;
}());

// OUTPUT - ES2016
class MyClass {
  myMethod(param) {
    return param;
  }
}
```

---

## 3. Penjelasan Detail (Step-by-Step)

### ⚙️ **Mengapa Ubah Target ke ES5?**

#### 1️⃣ **Compatibility yang Lebih Luas**

ES5 adalah standar JavaScript yang didukung oleh:
- ✅ Semua browser modern (Chrome, Firefox, Safari, Edge)
- ✅ Internet Explorer 11+
- ✅ Node.js (semua versi)
- ✅ Older browsers
- ✅ Mobile browsers

**ES2016 hanya didukung oleh:**
- ⚠️ Browser modern saja (Chrome 51+, Firefox 54+, Safari 10.1+)
- ❌ Tidak support IE11
- ⚠️ Butuh Node.js 6+ untuk beberapa fitur

#### 2️⃣ **Decorators Transpilation**

Dengan target ES5:
- TypeScript akan **transpile decorators** menjadi helper functions
- Hasilnya lebih compatible dengan berbagai environment
- Bekerja baik dengan `reflect-metadata` polyfill

```typescript
// DECORATOR DENGAN ES5
var __decorate = (this && this.__decorate) || function (decorators, target, key, desc) {
  // Helper function yang di-generate oleh TypeScript
};

var MyClass = /** @class */ (function () {
  function MyClass() {
  }
  MyClass = __decorate([
    myDecorator
  ], MyClass);
  return MyClass;
}());
```

#### 3️⃣ **Consistency dengan Video**

Instruktur menggunakan **ES5** di videonya, jadi untuk mengikuti tutorial dengan baik:
- Output kode akan sama persis
- Error messages akan konsisten
- Tidak ada perbedaan perilaku yang unexpected

### 🔧 **Cara Mengubah tsconfig.json**

#### Lokasi File

`tsconfig.json` biasanya ada di:
- Root project TypeScript
- Atau di root workspace folder

#### Konfigurasi yang Perlu Diubah

```json
{
  "compilerOptions": {
    /* Language and Environment */
    "target": "es5", /* ← UBAH DARI es2016 KE es5 */
    
    /* Other options... */
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    "module": "commonjs",
    "lib": ["es6"],
    "outDir": "./dist",
    "rootDir": "./src"
  }
}
```

#### Before vs After

```json
// ❌ SEBELUM (es2016)
{
  "compilerOptions": {
    "target": "es2016",
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}

// ✅ SESUDAH (es5)
{
  "compilerOptions": {
    "target": "es5",
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
```

### 📝 **Jika Tidak Ada tsconfig.json**

Jika project kamu belum punya `tsconfig.json`, buat file baru:

```bash
# Di root project
touch tsconfig.json
```

Isi dengan:

```json
{
  "compilerOptions": {
    /* Language and Environment */
    "target": "es5",
    "module": "commonjs",
    "lib": ["es6"],
    
    /* Emit */
    "declaration": true,
    "outDir": "./dist",
    "rootDir": "./",
    
    /* Interop Constraints */
    "esModuleInterop": true,
    
    /* Decorators - PENTING untuk metadata! */
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    
    /* Type Checking */
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    
    /* Skip Lib Check */
    "skipLibCheck": true
  },
  "include": [
    "**/*.ts"
  ],
  "exclude": [
    "node_modules"
  ]
}
```

---

## 4. Konfigurasi Lengkap untuk Project Kita

### 🎯 **tsconfig.json untuk Section 16**

```json
{
  "compilerOptions": {
    /* Language and Environment */
    "target": "es5",
    "lib": ["es6"],
    
    /* Modules */
    "module": "commonjs",
    "moduleResolution": "node",
    
    /* Emit */
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "outDir": "./dist",
    "removeComments": true,
    
    /* Interop Constraints */
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    
    /* Decorators - WAJIB untuk section ini! */
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    
    /* Type Checking */
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "strictBindCallApply": true,
    "strictPropertyInitialization": true,
    "noImplicitThis": true,
    "alwaysStrict": true,
    
    /* Additional Checks */
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    
    /* Completeness */
    "skipLibCheck": true
  },
  "include": [
    "**/*.ts"
  ],
  "exclude": [
    "node_modules",
    "dist"
  ]
}
```

### 📋 **Penjelasan Setiap Opsi Penting:**

#### Opsi Decorators (CRITICAL untuk section ini):

```json
"experimentalDecorators": true,
"emitDecoratorMetadata": true
```

| Opsi | Fungsi | Kenapa Diperlukan? |
|------|--------|-------------------|
| `experimentalDecorators` | Enable TypeScript decorator support | Decorator masih experimental fitur |
| `emitDecoratorMetadata` | Emit type information sebagai metadata | Diperlukan untuk reflect-metadata API |

#### Opsi Target:

```json
"target": "es5"
```

- Menghasilkan JavaScript ES5
- Maximum compatibility
- Decorators di-transpile ke helper functions
- Compatible dengan `reflect-metadata` polyfill

#### Opsi Lib:

```json
"lib": ["es6"]
```

- Include library definitions untuk ES6
- Meskipun target ES5, kita butuh ES6 type definitions
- Untuk fitur seperti Promise, Map, Set, dll

---

## 5. Verifikasi Konfigurasi

### ✅ **Cek Apakah Konfigurasi Benar**

#### 1. Buat File Test

Buat file `test.ts`:

```typescript
// test.ts
import 'reflect-metadata';

function MyDecorator(target: any, key: string, descriptor: PropertyDescriptor) {
  console.log('Decorator executed!');
}

class TestClass {
  @MyDecorator
  myMethod() {
    return 'Hello';
  }
}

console.log('Class defined!');
```

#### 2. Compile dan Run

```bash
# Compile
tsc test.ts

# Cek output
node test.js
```

#### 3. Expected Output

Jika konfigurasi benar, harusnya tidak ada error dan output:

```
Decorator executed!
Class defined!
```

### 🔍 **Cek Generated JavaScript**

Lihat file `test.js` yang dihasilkan:

```javascript
// test.js - dengan target es5
var __decorate = (this && this.__decorate) || function (decorators, target, key, desc) {
    var c = arguments.length, r = c < 3 ? target : desc === null ? desc = Object.getOwnPropertyDescriptor(target, key) : desc, d;
    if (typeof Reflect === "object" && typeof Reflect.decorate === "function") r = Reflect.decorate(decorators, target, key, desc);
    else for (var i = decorators.length - 1; i >= 0; i--) if (d = decorators[i]) r = (c < 3 ? d(r) : c > 3 ? d(target, key, r) : d(target, key)) || r;
    return c > 3 && r && Object.defineProperty(target, key, r), r;
};
require('reflect-metadata');
var TestClass = /** @class */ (function () {
    function TestClass() {
    }
    TestClass.prototype.myMethod = function () {
        return 'Hello';
    };
    __decorate([
        MyDecorator
    ], TestClass.prototype, "myMethod", null);
    return TestClass;
}());
console.log('Class defined!');
```

**Perhatikan:**
- ✅ Ada helper function `__decorate`
- ✅ Class di-transpile ke function prototype pattern
- ✅ Decorator di-apply menggunakan `__decorate`

---

## 6. Masalah yang Mungkin Terjadi

### ⚠️ **Common Issues & Solutions**

#### Issue 1: Decorator Not Working

**Error:**
```
Support for the experimental syntax 'decorators' isn't currently enabled
```

**Solution:**
```json
{
  "compilerOptions": {
    "experimentalDecorators": true  // ← Pastikan ini true
  }
}
```

#### Issue 2: Metadata Not Found

**Error:**
```
Reflect.getMetadata is not a function
```

**Solution:**
```typescript
// Import polyfill di paling atas file!
import 'reflect-metadata';
```

#### Issue 3: Type Information Missing

**Problem:** Type metadata tidak tersedia

**Solution:**
```json
{
  "compilerOptions": {
    "emitDecoratorMetadata": true  // ← Pastikan ini true
  }
}
```

#### Issue 4: ES6 Features Not Available

**Error:**
```
Promise is not defined
```

**Solution:**
```json
{
  "compilerOptions": {
    "target": "es5",
    "lib": ["es6"]  // ← Include ES6 library definitions
  }
}
```

---

## 7. Referensi Tambahan

### 📚 **TypeScript Compiler Options**

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `target` | string | ES3 | ECMAScript version untuk output |
| `lib` | string[] | - | Library files untuk include |
| `experimentalDecorators` | boolean | false | Enable experimental decorator support |
| `emitDecoratorMetadata` | boolean | false | Emit design-type metadata |

### 🔗 **Useful Resources**

- [TypeScript Compiler Options](https://www.typescriptlang.org/tsconfig)
- [reflect-metadata NPM](https://www.npmjs.com/package/reflect-metadata)
- [ECMAScript Compatibility Table](https://kangax.github.io/compat-table/es5/)

---

## 8. Checklist Sebelum Lanjut

Sebelum lanjut ke video berikutnya (testing metadata), pastikan:

- [ ] `tsconfig.json` sudah ada di project
- [ ] `target` sudah diubah ke `"es5"`
- [ ] `experimentalDecorators` sudah set ke `true`
- [ ] `emitDecoratorMetadata` sudah set ke `true`
- [ ] `lib` sudah include `["es6"]`
- [ ] Sudah coba compile test file dan berhasil
- [ ] Sudah install `reflect-metadata` via npm

---

## 9. Summary

### ✅ **Yang Harus Dilakukan:**

```
┌─────────────────────────────────────────────────────────────────────┐
│                    ACTION ITEM                                     │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  1. Buka atau buat tsconfig.json                                   │
│  2. Ubah "target" dari "es2016" ke "es5"                           │
│  3. Pastikan "experimentalDecorators": true                        │
│  4. Pastikan "emitDecoratorMetadata": true                         │
│  5. Save file                                                      │
│  6. (Optional) Test dengan compile file sederhana                  │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 🚀 **Siap untuk Langkah Berikutnya!**

Setelah konfigurasi ini selesai, kita siap untuk:
- Membuat file `metadata.ts` di features directory
- Eksperimen dengan `Reflect.defineMetadata()` dan `Reflect.getMetadata()`
- Memahami cara kerja metadata secara praktis
- Mengimplementasikan decorator system untuk Express!

**Next Video:** Testing reflect-metadata dengan practical examples! 🎯
