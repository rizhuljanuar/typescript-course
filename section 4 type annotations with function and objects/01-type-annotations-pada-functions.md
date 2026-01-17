# Type Annotations pada Functions

## 1. Inti Pembahasan (TL;DR)

Video ini menjelaskan cara memberikan **type annotation pada function** itu sendiri, bukan pada variabel yang menyimpan function. Perbedaan utamanya adalah: annotation untuk **arguments** (input) dan **return value** (output) dari function. Type inference pada functions hanya bekerja untuk return value, TIDAK untuk arguments - jadi arguments SELALU perlu annotation manual.

---

## 2. Visualisasi Konsep (Type System)

### Tabel Perbedaan: Variable Annotation vs Function Annotation

| Fitur | Variable Annotation | Function Annotation |
|-------|---------------------|---------------------|
| **Lokasi** | Sebelum `=` (pada variabel) | Pada function definition |
| **Fokus** | Tipe dari variabel function | Tipe arguments dan return |
| **Contoh** | `let add: (a: number, b: number) => void` | `function add(a: number, b: number): number` |
| **Kapan Digunakan** | Saat menyimpan function di variabel | Saat mendefinisikan function |

### Diagram Perbedaan Lokasi Annotation

```
┌─────────────────────────────────────────────────────────────────────────┐
│         VARIABLE ANNOTATION vs FUNCTION ANNOTATION                       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  VARIABLE ANNOTATION (sebelumnya)                                       │
│  ────────────────────────────────────────                              │
│                                                                         │
│  let add: (a: number, b: number) => number = (a, b) => {               │
│    return a + b;                                                        │
│  };                                                                     │
│  ─────┬──────────────────────────────┬───────────┬───────────────      │
│       │                              │           │                      │
│   Variable                         Annotation   Function                │
│   Name                             untuk       Implementation          │
│                                     variable                           │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  FUNCTION ANNOTATION (sekarang)                                         │
│  ─────────────────────────────────────────                              │
│                                                                         │
│  function add(a: number, b: number): number {                           │
│    return a + b;                                                        │
│  }                                                                      │
│  ───────┬────┬─────────────┬───────┬───┬──────┐                         │
│         │    │             │       │   │      │                         │
│     Keyword  Argument 1  Argument 2   Return  Body                     │
│     function  Annotation   Annotation   Annotation                      │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  PERBEDAAN UTAMA:                                                       │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  Variable Annotation: Annotasi variabel yang menyimpan function        │
│  Function Annotation: Annotasi function itu sendiri                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram Type Inference pada Functions

```
┌─────────────────────────────────────────────────────────────────────────┐
│            TYPE INFERENCE: FUNCTIONS vs VARIABLES                       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  TYPE INFERENCE PADA VARIABLES:                                         │
│  ────────────────────────────────────────                              │
│                                                                         │
│  let x = 10;                                                            │
│  ─────┬──┬──┬──┘                                                        │
│       │  │  │                                                          │
│    Declaration  Initialization                                          │
│       sama baris                                                        │
│           │                                                            │
│           ▼                                                            │
│  TypeScript: "Oh, 10 adalah number"                                     │
│           │                                                            │
│           ▼                                                            │
│  Hasil: x: number ✅                                                    │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  TYPE INFERENCE PADA FUNCTIONS:                                         │
│  ────────────────────────────────────────                              │
│                                                                         │
│  function add(a, b) {                                                   │
│    return a + b;                                                        │
│  }                                                                      │
│  ────┬────┬──┬──┬───────────────────────────────                       │
│      │    │  │  │                                                         │
│   Arguments  Return statement                                           │
│               │                                                         │
│               ▼                                                         │
│  TypeScript menganalisis: "Oh, return a + b (number)"                   │
│               │                                                         │
│               ▼                                                         │
│  Return value: number ✅ (inference bekerja)                            │
│                                                                         │
│  ──── TAPI ────                                                        │
│                                                                         │
│  Arguments: a: any ❌, b: any ❌ (inference TIDAK bekerja)              │
│                                                                         │
│  ⚠️ MASALAH: TypeScript tidak bisa menebak tipe arguments!             │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  ATURAN EMAS:                                                           │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ✅ Return value: Bisa inference (opsional annotation)                 │
│  ❌ Arguments: SELALU butuh annotation manual (wajib!)                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### A. Perbedaan: Variable vs Function Annotation

**Variable Annotation (sudah dibahas):**
```typescript
let add: (a: number, b: number) => number = (a, b) => {
  return a + b;
};
// ─────┬──────────────────────────────┬───────────────────────
//       │                              │
//    Variable                      Function
//    Annotation                   Implementation
//    (untuk variabel)
```

**Function Annotation (yang dibahas sekarang):**
```typescript
function add(a: number, b: number): number {
  return a + b;
}
// ───────┬────┬─────────────┬───────┬───┬──────┐
//         │    │             │       │   │      │
//      Argument 1          Argument 2  Return  Body
//      Annotation         Annotation   Annotation
//      (untuk function)
```

**Perbedaan Utama:**
1. Variable annotation = Annotasi **variabel** yang menyimpan function
2. Function annotation = Annotasi **function** itu sendiri
3. Fokus sekarang: Arguments dan return value dari function

---

### B. Type Inference pada Functions

**Aturan Penting:**
> Type inference pada functions HANYA bekerja untuk **return value**, TIDAK untuk **arguments**.

**Kenapa?**
- **Return value**: TypeScript bisa melihat `return` statement dan menebak tipe-nya
- **Arguments**: TypeScript tidak tahu apa yang akan dilewatkan ke function nanti

**Contoh Inference:**
```typescript
function add(a, b) {
  return a + b;
}

// TypeScript bisa menebak:
// - Return value: number (karena a + b)
// - Arguments: a: any ❌, b: any ❌ (tidak bisa menebak)
```

**Masalah dengan `any` pada Arguments:**
- Tidak aman - bisa lewat tipe apa saja
- Tidak ada error checking
- Bisa menyebabkan bug di runtime

---

### C. Type Annotation untuk Arguments

**Syntax Dasar:**
```typescript
function namaFunction(arg1: tipe1, arg2: tipe2) {
  // body function
}
```

**Contoh Praktis:**
```typescript
function add(a: number, b: number) {
//            ──┬───┘ ──┬───┘
//              │      │
//         Annotation  Annotation
//         untuk arg a  untuk arg b

  return a + b;
}
```

**Penjelasan:**
- Setelah nama argument, tambahkan `: tipe`
- `a: number` = argument `a` harus berupa number
- `b: number` = argument `b` harus berupa number
- Sekarang TypeScript akan mengecek tipe arguments!

---

### D. Type Annotation untuk Return Value

**Syntax Dasar:**
```typescript
function namaFunction(arg: tipe): returnType {
  // body function
}
//                      ──────┬─────
//                            │
//                      Return type annotation
```

**Contoh Praktis:**
```typescript
function add(a: number, b: number): number {
//                                        ─────┬───
//                                             │
//                                      Return type annotation
//                                      Function akan return number

  return a + b;
}
```

**Penjelasan:**
- Setelah argument list (tutup kurung), tambahkan `: tipe`
- `: number` = function ini akan mengembalikan number
- TypeScript akan memastikan return statement sesuai

---

### E. Error yang Muncul Tanpa Annotation

**Contoh 1: Arguments tanpa Annotation**
```typescript
function add(a, b) {
  return a + b;
}

// TypeScript Warning:
// ⚠️ Parameter 'a' implicitly has an 'any' type.
// ⚠️ Parameter 'b' implicitly has an 'any' type.
```

**Penjelasan:**
- TypeScript tidak tahu tipe `a` dan `b`
- Default-nya menjadi `any` (bahaya)
- Harus tambahkan annotation manual

---

**Contoh 2: Return Annotation tapi Tidak Return**
```typescript
function add(a: number, b: number): number {
  // Tidak ada return statement!
}

// TypeScript Error:
// ❌ A function whose declared type is neither 'void' nor 'any' must return a value.
```

**Penjelasan:**
- Kita bilang akan return `number`
- Tapi tidak ada `return` statement
- TypeScript bingung: "Kamu janji return number, kok tidak return apa-apa?"

---

**Contoh 3: Return Type Salah**
```typescript
function add(a: number, b: number): string {
  return a + b;  // Error!
}

// TypeScript Error:
// ❌ Type 'number' is not assignable to type 'string'.
```

**Penjelasan:**
- Annotation bilang akan return `string`
- Tapi `a + b` menghasilkan `number`
- TypeScript mencegah kesalahan ini

---

## 4. Bedah Kode & Error

### Contoh 1: Function Lengkap dengan Annotation ✅

```typescript
function add(a: number, b: number): number {
// ───────┬────┬─────────────┬───────┬───┬──────┐
//         │    │             │       │   │      │
//      Keyword  Arg 1        Arg 2   Return Body
//              (number)      (number) (number)

  return a + b;
}

// ✅ Semua aman!
// Arguments harus number
// Return value akan number
```

**Penjelasan Lengkap:**
1. `function add` = Keyword + nama function
2. `(a: number, b: number)` = Arguments dengan annotation
3. `: number` = Return type annotation
4. `{ return a + b; }` = Function body
5. Semua konsisten: number input → number output

---

### Contoh 2: Memanggil Function dengan Tipe Salah ❌

```typescript
function add(a: number, b: number): number {
  return a + b;
}

// ✅ BENAR - Sesuai annotation
add(1, 2);        // number + number
add(10, 20);      // number + number

// ❌ SALAH - Tipe tidak sesuai
add("hello", "world");  // string tidak cocok dengan number!
add(1, "two");          // string tidak cocok dengan number!

// TypeScript Error:
// ❌ Argument of type 'string' is not assignable to parameter of type 'number'.
```

**Penjelasan:**
- TypeScript mengecek arguments saat function dipanggil
- Mencegah kesalahan tipe sebelum runtime
- Error ketahuan saat coding, bukan saat program jalan

---

### Contoh 3: Return Type Tidak Sesuai ❌

```typescript
function getMessage(success: boolean): string {
  if (success) {
    return "Success!";  // ✅ string - sesuai annotation
  } else {
    return 404;         // ❌ number - tidak sesuai!
  }
}

// TypeScript Error:
// ❌ Type 'number' is not assignable to type 'string'.
```

**Penjelasan:**
- Annotation bilang akan return `string`
- Tapi ada cabang yang return `number`
- TypeScript mencegah: "Tidak konsisten!"

**Solusi:**
```typescript
function getMessage(success: boolean): string | number {
  if (success) {
    return "Success!";
  } else {
    return 404;  // ✅ Sekarang OK karena return type berubah
  }
}
```

---

### Contoh 4: Tanpa Return Type Annotation (Inference)

```typescript
function add(a: number, b: number) {
// Tidak ada : number annotation untuk return
  return a + b;
}

// TypeScript tetap bisa menebak:
// Function return value: number ✅
// (inference bekerja untuk return value)

// TAPI arguments tetap butuh annotation!
```

**Penjelasan:**
- Return type annotation OPSIONAL (inference bisa menebak)
- Arguments annotation WAJIB (inference tidak bisa menebak)
- Best practice: Tambahkan return annotation untuk kejelasan

---

### Contoh 5: Function Tanpa Return Value (void)

```typescript
function log(message: string): void {
//                               ─────┬──
//                                    │
//                             void = tidak return apa-apa
  console.log(message);
  // Tidak ada return statement
}

// ✅ OK - void berarti tidak perlu return
```

**Penjelasan:**
- `void` = tipe khusus untuk "tidak return apa-apa"
- Cocok untuk function yang hanya melakukan side effect
- Contoh: logging, mengubah DOM, dll

---

## Ringkasan

| Konsep | Syntax | Keterangan |
|--------|--------|------------|
| **Argument Annotation** | `(arg: type)` | Wajib! Inference tidak bekerja |
| **Return Annotation** | `: returnType` | Opsional, tapi recommended |
| **Void** | `: void` | Untuk function yang tidak return value |
| **Inference pada Function** | Auto menebak return | Hanya untuk return value |

**Aturan Emas untuk Functions:**
1. ✅ **SELALU** beri annotation untuk arguments
2. ⚠️ **Recommended** beri annotation untuk return value
3. 🎯 **Inference** hanya bekerja untuk return value
4. ❌ **Hindari** `any` pada arguments

**Poin Penting:**
1. Function annotation berbeda dari variable annotation
2. Annotation diletakkan pada function definition
3. Arguments SELALU butuh annotation manual
4. Return value annotation opsional (inference bisa)
5. `void` untuk function yang tidak return value
6. TypeScript akan validasi arguments saat function dipanggil
