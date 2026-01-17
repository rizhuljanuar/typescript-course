# String sebagai Type dan Object Keys

## 1. Inti Pembahasan (TL;DR)

Dalam video ini, kita mempelajari dua konsep fundamental TypeScript yang akan digunakan untuk memperbaiki method JIT kita. Pertama, **string bisa menjadi tipe** - bukan hanya tipe `string` biasa, tapi string spesifik seperti `"Stephen"` bisa menjadi tipe itu sendiri. Kedua, **semua object keys di JavaScript sebenarnya adalah string**, meskipun terlihat seperti number. Gabungan dua konsep ini menghasilkan kesimpulan penting: keys dari sebuah object bisa menjadi tipe juga!

---

## 2. Visualisasi Konsep (Type System)

### Tabel Perbandingan: String sebagai Type

| Konsep | JavaScript (Biasa) | TypeScript (String Literal Type) |
|--------|-------------------|----------------------------------|
| **Deklarasi** | `let nama = "Stephen";` | `type BestName = "Stephen";` |
| **Isi Value** | Bisa diganti sembarang string | Hanya bisa "Stephen", tidak bisa string lain |
| **Penggunaan** | Variable biasa | Type annotation / constraint |
| **Error** | Tidak ada error | Error jika diberi value selain "Stephen" |

### Diagram: Object Keys Selalu String

```
┌─────────────────────────────────────────────────────┐
│  JAVASCRIPT OBJECT KEY BEHIND THE SCENES           │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Kode yang Tulis:     Kode yang Terjadi:           │
│  ────────────────     ─────────────────            │
│  colors[5] = "red"    colors["5"] = "red"          │
│       ↓                     ↓                      │
│  Terlihat number    Sebenarnya string!             │
│                                                     │
│  Bukti: colors["5"] → "red" ✓                      │
│        colors[5]   → "red" ✓ (auto-convert)       │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### Flow: Dua Konsep Penting Menuju Generics

```
┌──────────────────────────┐
│ KONSEP 1:               │
│ String bisa jadi Type   │
│ type BestName = "Budi"  │
└──────────┬───────────────┘
           │
           ▼
┌──────────────────────────┐
│ KONSEP 2:               │
│ Object Keys = String    │
│ colors[5] → colors["5"] │
└──────────┬───────────────┘
           │
           ▼
┌──────────────────────────┐
│ KESIMPULAN:             │
│ Object Keys Bisa Jadi   │
│ Type!                   │
│ (Penting untuk Generics)│
└──────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: String sebagai Type (String Literal Types)

Instruktur menunjukkan bahwa di TypeScript, kita bisa membuat type dari string spesifik, bukan hanya tipe `string` umum.

**Type Alias untuk Tuple (Recap):**
Sebelumnya, kita sudah menggunakan type alias untuk tuple:
```typescript
type MatchData = [string, number, number];
```

**Type Alias untuk String:**
Sekarang, kita bisa menggunakan syntax yang sama untuk membuat type dari string:
```typescript
type BestName = "Stephen";  // Bukan "Budi" seperti contoh instruktur!
```

Ini bukan variable declaration, melainkan **type declaration**!

**Penggunaan dalam Function:**
```typescript
function printName(name: BestName): void {
  // ...
}
```

Dengan type annotation ini:
- Jika pakai `string` biasa → bisa pass **sembarang string**
- Jika pakai `BestName` → HANYA bisa pass string `"Stephen"`

**Contoh Error:**
```typescript
printName("Stephen");  // ✓ Berhasil
printName("Budi");     // ✗ Error! "Budi" bukan type "Stephen"
printName("abc123");   // ✗ Error!
```

**Use Case Nyata:**
Instruktur menyebutkan Redux - actions punya property `type` yang biasanya string. Dengan string literal types, kita bisa membatasi type actions dengan sangat spesifik!

---

### Konsep B: Object Keys Selalu String

Instruktur membuktikan di browser console bahwa semua object keys di JavaScript sebenarnya string, meskipun terlihat seperti number.

**Demo 1: String Key**
```javascript
const colors = {};
colors["red"] = "#FF0000";
console.log(colors);  // { red: "#FF0000" }
```

**Demo 2: Number Key (Tampakan)**
```javascript
colors[5] = "red";
console.log(colors);  // { '5': 'red' } ← Perhatikan key-nya string "5"!
```

**Bukti bahwa Key adalah String:**
```javascript
colors[5];      // → "red" ✓
colors["5"];    // → "red" ✓ (Sama hasilnya!)
```

**Penjelasan Teknis:**
Setiap kali kamu menggunakan number sebagai key:
1. JavaScript otomatis convert number → string
2. String tersebut yang digunakan sebagai key
3. Proses ini terjadi saat set property dan saat access property

---

### Konsep C: Implikasi Gabungan (Mengarah ke Generics)

Mari gabungkan dua fakta ini:

1. **String bisa menjadi type** ✓
2. **Object keys selalu string** ✓

**Kesimpulan:**
> "Object keys bisa menjadi type juga!"

Ini mungkin terdengar aneh, tapi ini adalah pondasi penting untuk memahami generic syntax yang akan kita gunakan untuk memperbaiki method JIT.

Instruktur memberikan petunjuk:
- Kita akan menggunakan konsep ini untuk membuat generic syntax
- Generic syntax akan menyelesaikan masalah pada method JIT kita
- Ini adalah persiapan sebelum masuk ke bagian generics yang lebih kompleks

---

## 4. Bedah Kode & Error

### Contoh 1: String Literal Type

```typescript
// Membuat type dari string
type BestName = "Stephen";  // Instruktur menggunakan nama dirinya sendiri 😄

// Function dengan constraint string literal
function printName(name: BestName): void {
  console.log(name);
}

// ✓ BERHASIL - Value sama dengan type
printName("Stephen");

// ✗ ERROR - "Budi" bukan type "Stephen"
printName("Budi");
// Error: Argument of type '"Budi"' is not assignable to parameter of type '"Stephen"'

// ✗ ERROR - Random string tidak diperbolehkan
printName("asdfgh");
// Error: Argument of type '"asdfgh"' is not assignable to parameter of type '"Stephen"'
```

**Penjelasan Error:**
- TypeScript sangat ketat tentang string literal types
- Hanya string yang **persis sama** dengan definisi type yang diperbolehkan
- Ini berbeda dengan `string` biasa yang menerima sembarang string

### Contoh 2: Object Keys di JavaScript/TypeScript

```typescript
// Di JavaScript Console atau TypeScript
const colors = {};

// Menggunakan string sebagai key
colors["red"] = "#FF0000";

// Menggunakan number sebagai key (tampakan)
colors[5] = "red";

// MENGAPA kedua access ini bekerja?
console.log(colors[5]);    // → "red"
console.log(colors["5"]);  // → "red"

// Karena di belakang layar:
// colors[5] → colors["5"] (auto-convert number ke string)
```

### Visualisasi Error TypeScript:

```
┌─────────────────────────────────────────────────────┐
│  TYPESCRIPT ERROR VISUALIZATION                     │
├─────────────────────────────────────────────────────┤
│                                                     │
│  type BestName = "Stephen";                         │
│                                                     │
│  printName("Stephen");  ✓                           │
│  printName("Budi");     ✗                           │
│                      ┌─────────────────────────┐   │
│                      │ Type '"Budi"' is not    │   │
│                      │ assignable to type      │   │
│                      │ '"Stephen"'             │   │
│                      └─────────────────────────┘   │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 5. Catatan Penting untuk Materi Selanjutnya

### Apa yang Akan Datang?

Instruktur memberikan roadmap untuk materi berikutnya:

1. ✅ **String sebagai Type** - Sudah dipelajari
2. ✅ **Object Keys = String** - Sudah dipelajari
3. 🔄 **Implementasi ke JIT Method** - Akan dilakukan di video berikutnya
4. 🔄 **Generic Syntax** - Akan diterapkan untuk memperbaiki method JIT

### Mengapa Ini Penting?

Konsep ini adalah pondasi untuk:
- **Generic Types** dengan constraint yang lebih kompleks
- **Keyof Operator** - untuk memanipulasi object keys sebagai types
- **Type-safe Object Access** - memastikan kita mengakses property yang benar
- **Redux Actions** - typing actions dengan string literal types

### Pertanyaan Refleksi:

1. Apa bedanya `type Name = string` dengan `type Name = "Budi"`?
   - `string`: bisa sembarang string value
   - `"Budi"`: hanya bisa string "Budi" saja

2. Mengapa `colors[5]` dan `colors["5"]` hasilnya sama?
   - JavaScript otomatis convert number ke string untuk object keys

3. Apa implikasi "Object keys bisa menjadi type"?
   - Kita bisa membuat types yang merepresentasikan keys dari object
   - Ini berguna untuk generics dan type safety

---

## 6. Referensi Tambahan

### TypeScript Official Docs (Optional Reading):
- [String Literal Types](https://www.typescriptlang.org/docs/handbook/2/types-from-types.html#string-literal-types)
- [Keyof Type Operator](https://www.typescriptlang.org/docs/handbook/2/keyof-types.html) (Pratinjau untuk materi next!)

### Use Cases Nyata:
- **Redux Actions:** `type ADD_TODO = 'ADD_TODO'`
- **API Endpoints:** `type Endpoint = '/api/users' | '/api/posts'`
- **CSS Classes:** `type Color = 'red' | 'blue' | 'green'`

---

**Catatan:** Materi ini adalah persiapan penting sebelum masuk ke implementasi generics yang lebih kompleks pada method JIT kita. Pastikan kamu benar-benar paham kedua konsep ini sebelum lanjut ke video berikutnya! 🚀
