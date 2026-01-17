# Generics dengan Functions - Satu Fungsi untuk Semua Tipe Array

## 1. Inti Pembahasan (TL;DR)

Video ini menunjukkan bagaimana **generics juga bisa diterapkan pada functions**, bukan hanya classes! Masalah yang diselesaikan: Kita punya dua fungsi hampir identical (`printStrings` dan `printNumbers`) yang hanya beda di tipe parameter array-nya. Dengan generics, kita bisa buat satu fungsi `printAnything<T>` yang bisa menerima array dengan tipe apapun. Instruktur juga memberikan **best practice**: Meskipun TypeScript bisa menebak tipe (type inference), disarankan tetap menulis type annotation secara eksplisit untuk menangkap error lebih awal.

---

## 2. Visualisasi Konsep (Type System)

### Tabel: Duplikasi Kode vs Generics pada Functions

| **Fungsi Terpisah (Duplikasi)** | **Fungsi Generics (Satu untuk Semua)** |
|--------------------------------|----------------------------------------|
| `printStrings(arr: string[])` | `printAnything<T>(arr: T[])` |
| `printNumbers(arr: number[])` | Sama! Hanya beda pemanggilan |
| Logika for loop di-copy 2x | Logika for loop hanya ditulis 1x |
| ❌ Melanggar DRY (Don't Repeat Yourself) | ✅ Mengikuti prinsip DRY |

### Visualisasi Struktur Generic Function

```
┌─────────────────────────────────────────────────────────────────────────┐
│  FUNCTION DEFINISION                                                    │
│                                                                         │
│  function printAnything<T>(arr: T[]): void { ... }                      │
│                                                                         │
│  Saat dipanggil:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  printAnything<string>(['a', 'b'])  → T = string                │   │
│  │  printAnything<number>([1, 2, 3])   → T = number                │   │
│  │  printAnything<boolean>([true, false]) → T = boolean            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: Kesalahan Umum dalam Menulis Generic Type

```
❌ SALAH:                      ✅ BENAR:
printAnything<string[]>(['a'])  printAnything<string>(['a'])
     │                                │
     ▼                                ▼
Akan menjadi:                  Akan menjadi:
arr: string[][]                arr: string[]
(Array 2 dimensi!)             (Array biasa)

Penjelasan:                    Penjelasan:
T diganti dengan string[],     T diganti dengan string,
jadi arr: (string[])[]         jadi arr: string[]
```

---

## 3. Penjelasan Detail (Step-by-Step)

### **Konsep A: Masalah Duplikasi Kode pada Functions**

Instructor mulai dengan menunjukkan masalah klasik:

1. **Fungsi pertama - `printStrings`:**
   ```typescript
   function printStrings(arr: string[]): void {
     for (let i = 0; i < arr.length; i++) {
       console.log(arr[i]);
     }
   }
   ```
   - Menerima array of strings
   - Loop dan print setiap elemen

2. **Fungsi kedua - `printNumbers`:**
   ```typescript
   function printNumbers(arr: number[]): void {
     for (let i = 0; i < arr.length; i++) {
       console.log(arr[i]);
     }
   }
   ```
   - Menerima array of numbers
   - Loop dan print setiap elemen

**Masalahnya:** Implementasinya **100% identical**! Hanya beda di tipe parameter. Ini melanggar prinsip DRY (Don't Repeat Yourself).

---

### **Konsep B: Membuat Generic Function**

Instruktur menunjukkan cara menggabungkan kedua fungsi di atas:

1. **Definisi Generic Function:**
   ```typescript
   function printAnything<T>(arr: T[]): void {
     for (let i = 0; i < arr.length; i++) {
       console.log(arr[i]);
     }
   }
   ```

2. **Anatomi Generic Function:**
   - `printAnything` - nama fungsi
   - `<T>` - **generic type parameter** (seperti variabel untuk tipe)
   - `arr: T[]` - parameter array dengan tipe generik
   - `: void` - return type (tidak mengembalikan apa-apa)

3. **Cara Memanggil:**
   ```typescript
   // Explicit type annotation
   printAnything<string>(['a', 'b', 'c']);

   // Atau dengan type inference
   printAnything(['a', 'b', 'c']); // TypeScript tahu T = string
   ```

---

### **Konsep C: Kesalahan Umum - Array dalam Array** ⚠️

Instruktur menyoroti kesalahan yang sangat mudah dibuat:

```typescript
// ❌ SALAH!
printAnything<string[]>(['a', 'b', 'c']);
// Ini akan membuat arr: string[][] (array 2 dimensi!)

// ✅ BENAR!
printAnything<string>(['a', 'b', 'c']);
// Ini akan membuat arr: string[] (array biasa)
```

**Penjelasan:**
- Ketika kita tulis `<T>` dan memanggil dengan `<string[]>`
- TypeScript mengganti `T` dengan `string[]` di SELURUH fungsi
- Jadi `arr: T[]` menjadi `arr: (string[])[]` atau `arr: string[][]`
- Itu bukan yang kita mau!

**Analogi:**
Bayangkan `T` adalah kotak kosong. Jika kita isi kotak dengan "array of string", maka parameter `arr: T[]` akan menjadi "array dari array of string"!

---

### **Konsep D: Type Inference pada Functions**

Instructor menjelaskan bahwa type inference juga berlaku pada functions:

1. **Dengan Type Annotation (Explicit):**
   ```typescript
   printAnything<string>(['a', 'b', 'c']);
   ```

2. **Tanpa Type Annotation (Inferred):**
   ```typescript
   printAnything(['a', 'b', 'c']);
   // TypeScript otomatis tahu T = string
   // Karena argumennya adalah array of strings
   ```

3. **Proses Inference:**
   - TypeScript melihat argumen `['a', 'b', 'c']`
   - Menganalisis: "Ini `string[]`"
   - Melihat parameter `arr: T[]`
   - Menyimpulkan: "Jika `arr` adalah `string[]` dan `arr` adalah `T[]`, maka `T` pasti `string`"

---

### **Konsep E: Best Practice - Selalu Tulis Type Annotation!** 🎯

Ini adalah **poin paling penting** dari video ini!

Instructor merekomendasikan: **Selalu tulis type annotation untuk generics**, meskipun type inference bisa bekerja.

**Alasannya:**

1. **Menangkap Error Lebih Awal:**
   ```typescript
   // Dengan annotation:
   printAnything<string>(['a', 'b', 'c']);

   // Jika kita salah:
   printAnything<string>([1, 2, 3]); // ❌ ERROR!
   // TypeScript akan bilang: "Hey, ini number bukan string!"

   // Tanpa annotation:
   printAnything([1, 2, 3]); // ✅ Tidak error
   // Tapi mungkin bukan yang kita mau!
   ```

2. **Analogi dengan Return Type:**
   - Saat menulis fungsi, kita tidak wajib menulis return type
   - Tapi sangat disarankan untuk menangkap error
   - Sama halnya dengan generics!

3. **Contoh Nyata Manfaat Annotation:**
   ```typescript
   // Kita bilang mau string, tapi salah kirim number:
   printAnything<string>([1, 2, 3]);
   // TypeScript: ❌ Type 'number' is not assignable to type 'string'

   // Tanpa annotation:
   printAnything([1, 2, 3]);
   // TypeScript: ✅ OK (T di-infer sebagai number)
   // Tapi jika kita ingin string, ini error logika yang tidak ketangkap!
   ```

**Kesimpulan Instruktur:**
> "I still recommend you add in a type annotation for generics with classes and functions, even though strictly it can sometimes be ignored."

---

## 4. Bedah Kode & Error

### Kode Lengkap dari Transkrip:

```typescript
// ============================================
// MASALAH: Dua fungsi dengan kode duplikat
// ============================================

function printStrings(arr: string[]): void {
  for (let i = 0; i < arr.length; i++) {
    console.log(arr[i]);
  }
}

function printNumbers(arr: number[]): void {
  for (let i = 0; i < arr.length; i++) {
    console.log(arr[i]);
  }
}

// ============================================
// SOLUSI: Satu fungsi generik
// ============================================

function printAnything<T>(arr: T[]): void {
  for (let i = 0; i < arr.length; i++) {
    console.log(arr[i]);
  }
}

// ============================================
// CONTOH PENGGUNAAN
// ============================================

// ✅ BENAR - Dengan Type Annotation (Disarankan!)
printAnything<string>(['a', 'b', 'c']);
printAnything<number>([1, 2, 3]);
printAnything<boolean>([true, false, true]);

// ✅ JUGA BENAR - Dengan Type Inference
printAnything(['a', 'b', 'c']); // TypeScript tahu T = string
printAnything([1, 2, 3]);      // TypeScript tahu T = number

// ❌ SALAH - Jangan tambahkan kurung siku di generic!
printAnything<string[]>(['a', 'b', 'c']);
// Akan menjadi arr: string[][] (array 2 dimensi!)

// ============================================
// CONTOH ERROR YANG BISA DITANGKAP
// ============================================

// Dengan annotation, error ketangkap:
printAnything<string>([1, 2, 3]);
// ❌ ERROR: Type 'number' is not assignable to type 'string'

// Tanpa annotation, error TIDAK ketangkap:
printAnything([1, 2, 3]);
// ✅ No error (tapi mungkin bukan yang kita mau jika ingin string!)
```

### Penjelasan Error yang Mungkin Muncul:

1. **Error Tidak Cocok (Type Mismatch):**
   ```typescript
   printAnything<string>([1, 2, 3]);
   // ERROR: Argument of type 'number[]' is not assignable to parameter of type 'string[]'
   ```
   - **Penyebab:** Kita bilang mau `<string>` tapi kirim array of numbers
   - **Solusi:** Ganti menjadi `<number>` atau kirim array of strings

2. **Error Array 2 Dimensi (Umum!):**
   ```typescript
   printAnything<string[]>(['a', 'b']);
   // ERROR: String literals seperti 'a' tidak bisa di-assign ke string[]
   // Karena arr menjadi string[][], bukan string[]
   ```
   - **Penyebab:** Salah paham konsep generics
   - **Solusi:** Tulis `<string>` bukan `<string[]>`

3. **Error untuk Type Inference yang Gagal:**
   ```typescript
   printAnything([]);
   // ERROR: TypeScript tidak bisa menebak T apa
   // Solusi: printAnything<string>([])
   ```

---

## Catatan Penting dari Transkrip:

- ✅ **Generics pada Functions:** Sintaksnya `<T>` setelah nama fungsi
- ✅ **Hindari Duplikasi:** Satu fungsi generik > banyak fungsi identikal
- ✅ **Perhatikan Bracket:** `<string>` bukan `<string[]>` untuk array biasa!
- ✅ **Type Inference Berlaku:** Bisa tidak menulis tipe, TypeScript akan menebak
- ✅ **Best Practice:** TETAP tulis type annotation untuk menangkap error lebih awal
- ✅ **Analogi Return Type:** Sama seperti return type annotation, generic annotation membantu validasi
- ⏸️ **Transkrip Berhenti Di Sini:** Instruktur akan memberikan "one last quick thing" di video berikutnya

---

**Ringkasan Best Practice dari Instruktur:**
> "For the most part, recommend you add in a type annotation for generics with classes and functions, even though strictly it can sometimes be ignored."

**Artinya:** Lebih baik tulis `printAnything<string>(arr)` daripada `printAnything(arr)`, meskipun dua-duanya benar. Yang pertama lebih aman! 🛡️
