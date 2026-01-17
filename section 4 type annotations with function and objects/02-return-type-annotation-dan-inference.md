# Return Type Annotation dan Type Inference pada Functions

## 1. Inti Pembahasan (TL;DR)

Video ini menjelaskan secara detail bagaimana TypeScript memvalidasi **return type annotation** dan kenapa kita **SELALU harus menambahkan return annotation** secara manual, meskipun type inference bisa menebaknya. Alasannya: TypeScript tidak tahu apakah kita **lupa return statement** atau melakukan **kesalahan logika**. Dengan annotation, TypeScript akan memberi error jika return value tidak sesuai, sehingga kita bisa menangkap bug lebih awal.

---

## 2. Visualisasi Konsep (Type System)

### Tabel: TypeScript Validasi Return Value

| Skenario | Dengan Return Annotation | Tanpa Return Annotation |
|----------|-------------------------|-------------------------|
| **Return sesuai** | ✅ Valid | ✅ Valid (inference benar) |
| **Return tipe salah** | ❌ Error (ketahuan!) | ✅ Valid (inference salah!) |
| **Lupa return** | ❌ Error (ketahuan!) | ✅ Valid (inference: void) |
| **Logika salah** | ✅ Valid (tapi logika salah) | ✅ Valid (tapi logika salah) |

### Diagram Validasi TypeScript pada Functions

```
┌─────────────────────────────────────────────────────────────────────────┐
│              BAGAIMANA TYPESCRIPT MEMVALIDASI FUNCTIONS                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  KODE:                                                                 │
│  ─────                                                                 │
│  function add(a: number, b: number): number {                          │
│    return a + b;                                                       │
│  }                                                                      │
│  ───────┬────┬─────────────┬───────┬───┬──────┐                         │
│         │    │             │       │   │      │                         │
│      Keyword  Arguments   Return   Return  Body                       │
│              (number)   Annotation  (number)                          │
│                                                                         │
│  PROSES VALIDASI TYPESCRIPT:                                           │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. TYPESCRIPT BACA ANNOTATION                                          │
│     ──────────────────────────────────                                  │
│     "Function ini akan menerima 2 arguments bertipe number"             │
│     "Function ini akan mengembalikan nilai bertipe number"             │
│                    │                                                    │
│                    ▼                                                    │
│                                                                         │
│  2. TYPESCRIPT ANALISA BODY FUNCTION                                    │
│     ────────────────────────────────────                                │
│     Membaca baris: return a + b;                                        │
│     • a adalah number (dari annotation)                                │
│     • b adalah number (dari annotation)                                │
│     • a + b = number (number + number)                                 │
│     • return a + b = return number                                     │
│                    │                                                    │
│                    ▼                                                    │
│                                                                         │
│  3. TYPESCRIPT BANDINGKAN                                              │
│     ──────────────────────────                                          │
│     Annotation bilang: return number                                    │
│     Body mengembalikan: number                                          │
│                    │                                                    │
│                    ▼                                                    │
│     HASIL: ✅ COCOK! Function valid                                    │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  SCENARIO 2: RETURN TIPE SALAH                                          │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  function add(a: number, b: number): number {                          │
│    return "hello";  // ❌ String, bukan number!                        │
│  }                                                                      │
│                                                                         │
│  TypeScript analisa:                                                    │
│  • Annotation: return number                                           │
│  • Body: return "hello" (string)                                       │
│  • TIDAK COCOK! ❌                                                      │
│                                                                         │
│  Error: Type 'string' is not assignable to type 'number'.              │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  SCENARIO 3: LOGIKA SALAH (TAPI TIPE BENAR)                            │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  function add(a: number, b: number): number {                          │
│    return a - b;  // ✅ Bukan tambah, tapi kurang!                     │
│  }                                                                      │
│                                                                         │
│  TypeScript analisa:                                                    │
│  • Annotation: return number                                           │
│  • Body: return a - b (number)                                         │
│  • COCOK secara TIPE ✅                                                 │
│  • TAPI SALAH secara LOGIKA!                                           │
│                                                                         │
│  ⚠️ TypeScript TIDAK BISA menangkap kesalahan logika!                  │
│     "Tipe-nya benar (number), jadi aku anggap OK!"                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: Kenapa Selalu Gunakan Return Annotation?

```
┌─────────────────────────────────────────────────────────────────────────┐
│         TANPA vs DENGAN RETURN TYPE ANNOTATION                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  CONTOH KASUS: FUNCTION SUBTRACT                                       │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  function subtract(a: number, b: number): number {                     │
│    // Kita LUPA tambah return!                                         │
│    a - b;  // Tidak ada return                                         │
│  }                                                                      │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  DENGAN RETURN ANNOTATION (function di atas)                           │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TypeScript membaca:                                                    │
│  1. Annotation: ": number" → Function harus return number              │
│  2. Body: Tidak ada return statement                                    │
│  3. TypeScript: "Kamu janji return number, tapi tidak return apa-apa!" │
│                                                                         │
│  HASIL: ❌ ERROR!                                                       │
│  ────────────────────────────────────────────────────────────────────  │
│  "A function whose declared type is neither 'void' nor 'any'           │
│   must return a value."                                                 │
│                                                                         │
│  ✅ Kita TAHU ada kesalahan!                                           │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  TANPA RETURN ANNOTATION (sama tapi tanpa : number)                    │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  function subtract(a: number, b: number) {                             │
│    a - b;  // Lupa return                                               │
│  }                                                                      │
│                                                                         │
│  TypeScript membaca:                                                    │
│  1. Tidak ada annotation untuk return                                  │
│  2. Body: Tidak ada return statement                                   │
│  3. TypeScript: "Oh, tidak ada return, berarti void ya?"               │
│                                                                         │
│  HASIL: ✅ TIDAK ADA ERROR!                                             │
│  ────────────────────────────────────────────────────────────────────  │
│  TypeScript mengira: subtract: (a: number, b: number) => void          │
│                                                                         │
│  ❌ Kita TIDAK TAHU ada kesalahan!                                      │
│     Error muncul nanti di runtime!                                     │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  KESIMPULAN:                                                            │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ✅ DENGAN annotation → TypeScript TEGUR jika lupa return              │
│  ❌ TANPA annotation → TypeScript DIAM saja (mengira void)              │
│                                                                         │
│  MAKA SELALU GUNAKAN RETURN ANNOTATION!                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### A. Cara TypeScript Memvalidasi Return Value

**Proses Validasi:**
1. TypeScript membaca annotation return type
2. TypeScript menganalisis semua `return` statement di body
3. TypeScript membandingkan tipe dari return dengan annotation
4. Jika cocok → ✅ Valid
5. Jika tidak cocok → ❌ Error

**Contoh Validasi Berhasil:**
```typescript
function add(a: number, b: number): number {
  return a + b;
}

// Proses TypeScript:
// 1. Annotation bilang: return number
// 2. Body: return a + b
// 3. a = number, b = number
// 4. a + b = number
// 5. return (number) = number
// 6. ✅ Cocok! Function valid
```

---

### B. Return Tipe Salah → Error Ketahuan

**Contoh Error:**
```typescript
function add(a: number, b: number): number {
  return "hello";  // ❌ String, bukan number!
}

// TypeScript Error:
// ❌ Type 'string' is not assignable to type 'number'.
```

**Penjelasan:**
- Annotation: function akan return `number`
- Body: mengembalikan `"hello"` (string)
- TypeScript: "Tidak cocok! Kamu janji number, kok return string?"
- Error muncul sebelum runtime

---

### C. Logika Salah Tapi Tipe Benar → Tidak Ketahuan

**Contoh:**
```typescript
function add(a: number, b: number): number {
  return a - b;  // ✅ Bukan tambah, tapi kurang!
}

// TypeScript: ✅ Tidak ada error!
```

**Penjelasan Penting:**
- TypeScript HANYA memeriksa **tipe**, bukan **logika**
- `a - b` menghasilkan `number` → tipe benar ✅
- Tapi logikanya salah (harusnya tambah, bukan kurang)
- TypeScript TIDAK BISA menangkap ini

**Batasan Type System:**
> TypeScript tahu "tipe benar", tapi tidak tahu "logika benar"

**Contoh Lain:**
```typescript
function calculateArea(length: number, width: number): number {
  return length + width;  // ✅ Tipe benar (number)
  // ❌ Tapi seharusnya: length * width
}

// TypeScript: ✅ Valid (tapi rumus salah!)
```

---

### D. Kenapa SELALU Gunakan Return Annotation?

**Masalah: Inference Bisa Salah**

**Contoh 1: Lupa Return Statement**
```typescript
function subtract(a: number, b: number) {
  // Lupa return!
  a - b;
}

// TypeScript inference: "Tidak ada return, berarti void"
// subtract: (a: number, b: number) => void

// ❌ Tidak ada error! Tapi seharusnya return number!
```

**Dengan Annotation:**
```typescript
function subtract(a: number, b: number): number {
  a - b;  // Lupa return
}

// TypeScript Error:
// ❌ A function whose declared type is neither 'void' nor 'any'
//    must return a value.

// ✅ Kita TAHU ada kesalahan!
```

---

**Contoh 2: Inference Mengira Void**
```typescript
function logMessage(message: string) {
  console.log(message);
  // Lupa return
}

// TypeScript inference: void
// logMessage: (message: string) => void

// Mungkin benar, mungkin salah (kita lupa return)
```

**Dengan Annotation:**
```typescript
function logMessage(message: string): string {
  console.log(message);
  // Lupa return
}

// TypeScript Error: ❌ Must return a string

// ✅ Kita langsung tahu ada yang salah!
```

---

### E. Aturan untuk Functions di Kursus Ini

**Untuk Arguments:**
```typescript
function add(a: number, b: number) { }
//         ──┬───┘ ──┬───
//           │      │
//     SELALU annotate semua arguments!
//     Tidak ada pengecualian (untuk sekarang)
```

**Untuk Return Value:**
```typescript
function add(a: number, b: number): number {
  return a + b;
}
//                               ─────┬───
//                                    │
//     SELALU annotate return type!
//     Meskipun inference bisa menebak
```

**Alasannya:**
1. Menangkap kesalahan "lupa return"
2. Dokumentasi yang jelas untuk developer lain
3. TypeScript bisa memvalidasi konsistensi
4. Menghindari inference yang salah/mbingungkan

---

## 4. Bedah Kode & Error

### Contoh 1: Return Tipe Berbeda-beda ❌

```typescript
function getValue(condition: boolean): number {
  if (condition) {
    return 100;  // ✅ number
  } else {
    return "error";  // ❌ string!
  }
}

// TypeScript Error:
// ❌ Type 'string' is not assignable to type 'number'.
```

**Penjelasan:**
- Return annotation bilang `number`
- Tapi ada cabang yang return `string`
- TypeScript mencegah inkonsistensi

**Solusi:**
```typescript
function getValue(condition: boolean): number | string {
  if (condition) {
    return 100;
  } else {
    return "error";  // ✅ Sekarang OK
  }
}
```

---

### Contoh 2: Lupa Return (Tanpa Annotation) ❌

```typescript
function multiply(a: number, b: number) {
  const result = a * b;
  // Lupa return result!
}

// TypeScript: ✅ Tidak error
// TypeScript mengira: multiply: (a: number, b: number) => void

// KESALAHAN: Kita tidak tahu kalau ada yang salah!
```

**Dengan Annotation:**
```typescript
function multiply(a: number, b: number): number {
  const result = a * b;
  // Lupa return
}

// TypeScript Error:
// ❌ A function whose declared type is neither 'void' nor 'any'
//    must return a value.

// ✅ Kita TAHU ada yang salah!
```

---

### Contoh 3: Multiple Return (Semua Benar) ✅

```typescript
function getAbsoluteValue(x: number): number {
  if (x < 0) {
    return -x;  // ✅ return number
  } else {
    return x;   // ✅ return number
  }
}

// TypeScript: ✅ Valid
// Semua path mengembalikan number
```

**Penjelasan:**
- TypeScript mengecek SEMUA return path
- Semua harus konsisten dengan annotation
- Jika ada satu path yang berbeda → Error

---

### Contoh 4: Multiple Return (Satu Salah) ❌

```typescript
function getStatus(code: number): string {
  if (code === 200) {
    return "OK";      // ✅ string
  } else if (code === 404) {
    return "Not Found"; // ✅ string
  } else {
    return 500;       // ❌ number!
  }
}

// TypeScript Error:
// ❌ Type 'number' is not assignable to type 'string'.
```

**Penjelasan:**
- Tiga return path, dua sudah benar
- Satu path salah (number bukan string)
- TypeScript tetap menolak

---

### Contoh 5: Early Return (Valid) ✅

```typescript
function divide(a: number, b: number): number {
  if (b === 0) {
    throw new Error("Cannot divide by zero");
    // throw tidak sama dengan return
  }
  return a / b;  // ✅ number
}

// TypeScript: ✅ Valid
// Throw statement tidak dianggap return
```

---

### Contoh 6: Inference vs Annotation (Perbandingan)

```typescript
// TANPA annotation (inference)
function add1(a: number, b: number) {
  return a + b;
}
// TypeScript inference: return number ✅
// Tapi tidak validasi jika kita lupa return

// DENGAN annotation
function add2(a: number, b: number): number {
  return a + b;
}
// TypeScript: return number ✅
// DAN validasi jika kita lupa return!

// Keduanya valid, tapi add2 lebih aman!
```

---

## Ringkasan

| Konsep | Aturan | Alasan |
|--------|--------|--------|
| **Arguments Annotation** | SELALU wajib | Inference tidak bekerja untuk arguments |
| **Return Annotation** | SELALU gunakan | Menangkap kesalahan lupa return |
| **Type Inference pada Return** | Ada tapi jangan digunakan | Bisa salah/mbingungkan |
| **Validasi Logika** | TypeScript TIDAK bisa | Hanya validasi tipe, bukan logika |

**Aturan Emas Kursus Ini:**
1. ✅ **SELALU** annotate semua arguments: `(arg: type)`
2. ✅ **SELALU** annotate return type: `: returnType`
3. 🎯 Tujuan: Menangkap error seawal mungkin
4. ⚠️ Batasan: TypeScript tidak bisa validasi logika

**Poin Penting:**
1. TypeScript membaca annotation dan membandingkan dengan body function
2. TypeScript hanya validasi **tipe**, bukan **logika**
3. Return annotation membantu menangkap kesalahan "lupa return"
4. Tanpa return annotation, inference bisa mengira void (padahal salah)
5. Selalu gunakan return annotation meskipun inference bisa menebak
6. Type system concern dengan types, bukan logic correctness
