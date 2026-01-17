# Apa itu TypeScript?

## 1. Inti Pembahasan (TL;DR)
TypeScript pada dasarnya adalah **JavaScript dengan tambahan syntax untuk Type System**. Tujuannya bukan untuk mengubah cara kode dieksekusi, tapi untuk **mendeteksi error saat development** sebelum kode dijalankan. Browser dan Node.js tidak mengerti TypeScript - mereka hanya menjalankan JavaScript yang sudah dikompilasi dari TypeScript.

## 2. Visualisasi Konsep (Type System)

### Perbandingan JavaScript vs TypeScript

| Aspek | JavaScript | TypeScript |
|-------|-----------|------------|
| **Kode yang ditulis** | Plain JavaScript | JavaScript + Type Annotations |
| **Deteksi Error** | Saat kode dieksekusi (runtime) | Saat menulis kode (development time) |
| **Bantuan Editor** | Terbatas | Error message langsung muncul di editor |
| **Yang dieksekusi Browser** | JavaScript langsung | JavaScript hasil kompilasi |
| **Performance Optimization** | N/A | Tidak ada (compiler tidak mengoptimasi) |

### Alur Kerja TypeScript

```
┌─────────────────────────────────────────────────────────────────┐
│                    DEVELOPMENT TIME                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. ANDA MENULIS KODE                                           │
│  ┌────────────────────────────────────┐                        │
│  │  TypeScript Code                   │                        │
│  │  (JavaScript + Type Annotations)   │                        │
│  └────────────────────────────────────┘                        │
│                  │                                              │
│                  ▼                                              │
│  2. TYPESCRIPT COMPILER (tsc)                                  │
│  ┌────────────────────────────────────┐                        │
│  │  • Menganalisa kode                │                        │
│  │  • Mengecek error                  │                        │
│  │  • Menghapus type annotations      │                        │
│  │  • Output: Plain JavaScript        │                        │
│  └────────────────────────────────────┘                        │
│                  │                                              │
│                  ▼                                              │
│  3. JAVASCRIPT CODE (Siap dieksekusi)                          │
└─────────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                    RUNTIME                                     │
├─────────────────────────────────────────────────────────────────┤
│  4. BROWSER / NODE.JS                                          │
│  ┌────────────────────────────────────┐                        │
│  │  Mengeksekusi JavaScript           │                        │
│  │  (Tidak tahu tentang TypeScript)   │                        │
│  └────────────────────────────────────┘                        │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### TypeScript itu Sebenarnya JavaScript
Poin paling penting: **Kita tetap menulis JavaScript**. Semua pengetahuan JavaScript yang sudah Anda kuasai tetap berlaku di TypeScript:
- Arrays
- Objects  
- Functions
- ES2015 syntax (destructuring, arrow functions, classes)

TypeScript hanya menambahkan **syntax tambahan** kecil untuk menangani sesuatu yang disebut **Type System**.

### Apa itu Type System?
Type System adalah fitur utama TypeScript yang akan kita pelajari sepanjang kursus ini. Tujuannya:

**Menangkap error saat development (saat menulis kode di editor), bukan saat runtime.**

Dengan JavaScript biasa, cara menemukan bug adalah:
1. Menulis kode
2. Mengeksekusi kode
3. Melihat error (jika ada)
4. Memperbaiki

Ini tidak efisien. TypeScript meningkatkan workflow ini dengan:
- Terus menganalisa kode saat Anda mengetik
- Memberikan error message langsung di editor jika ada potensi bug
- Memberi sinyal bahwa Anda perlu memperbaiki kode

### Type Annotations
Untuk mendeteksi error, TypeScript compiler menggunakan sesuatu yang disebut **Type Annotations**. 

Ini adalah tanggung jawab Anda sebagai developer untuk menambahkannya ke dalam kode. Bayangkan type annotations seperti **komentar kecil yang mendeskripsikan tujuan kode atau informasi yang mengalir melalui program Anda**.

### Type System Hanya Aktif Saat Development
Poin penting: Type System **TIDAK AKTIF** saat kode dieksekusi. Artinya:
- Browser tidak tahu apa itu TypeScript
- Node.js tidak tahu apa itu TypeScript
- Syntax tambahan tidak pernah masuk ke browser atau Node.js

Kita harus mengompilasi TypeScript dulu → dapat JavaScript → baru dieksekusi.

### TypeScript TIDAK Mengoptimasi Performance
Ini berbeda dari bahasa lain yang strongly typed. TypeScript compiler **TIDAK melakukan performance optimization sama sekali**. Di banyak bahasa lain, type system bisa digunakan untuk mengoptimasi kode, tapi tidak dengan TypeScript.

### Analogi Terbaik
Bayangkan TypeScript seperti **teman yang duduk di belakang Anda saat menulis kode**. Teman ini melihat setiap baris kode yang Anda tulis dan membantu menangkap error. TypeScript adalah helper untuk menangkap error, tidak ada impact pada final code yang di-output atau kode yang dijalankan di browser.

## 4. Bedah Kode & Error

Contoh praktis menggunakan TypeScript compiler di browser (TypeScript playground):

**Input (TypeScript - di kiri):**
```typescript
// Ini TypeScript dengan syntax tambahan
// (contoh: type annotations seperti 'string', 'number', dll)
function greet(name: string): string {
  return "Hello, " + name;
}

let user: string = "John";
console.log(greet(user));
```

**Output (JavaScript - di kanan setelah dikompilasi):**
```javascript
// Ini hasil kompilasi - plain JavaScript murni
function greet(name) {
  return "Hello, " + name;
}

var user = "John";
console.log(greet(user));
```

**Perhatikan:**
- Type annotations (`: string`, `: string`) hilang
- `let` berubah menjadi `var` (tergantung konfigurasi compiler target)
- Fungsi tetap sama
- Hasilnya adalah plain JavaScript yang bisa dieksekusi browser

### Ringkasan Perbedaan

```
TypeScript Code (Yang Anda Tulis)
├─ JavaScript syntax
├─ Type annotations ( Tambahan )
└─ Type checking saat development

         ↓ TypeScript Compiler

JavaScript Code (Yang Dieksekusi)
├─ Hanya JavaScript murni
├─ Type annotations hilang
└─ Siap dijalankan di browser/Node.js
```

## Kesimpulan

1. **TypeScript = JavaScript + Type System** (bukan bahasa baru yang sepenuhnya berbeda)
2. **Type System membantu menangkap error di development time**, bukan runtime
3. **Browser/Node.js hanya menjalankan JavaScript hasil kompilasi**
4. **Tidak ada performance optimization** dari TypeScript compiler
5. **TypeScript seperti teman yang membantu mengecek kode** saat Anda menulis

Di video berikutnya, kita akan melakukan environment setup untuk mulai praktik.
