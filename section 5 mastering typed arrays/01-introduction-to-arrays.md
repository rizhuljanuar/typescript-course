# Pengenalan Array di TypeScript

## 1. Inti Pembahasan (TL;DR)

Array di TypeScript pada dasarnya adalah **JavaScript array biasa** dengan semua fitur yang sudah dikenal (push, pop, map, forEach, dll). Perbedaan utamanya adalah TypeScript memaksa kita untuk **konsisten dengan tipe data** - jika array dibuat untuk string, maka hanya string yang boleh dimasukkan. Ini mencegah error akibat mencampur tipe data yang berbeda.

## 2. Visualisasi Konsep (JavaScript vs TypeScript)

### Perbandingan Array JavaScript vs TypeScript

| JavaScript (Tanpa Type) | TypeScript (Dengan Type) |
|-------------------------|--------------------------|
| `const cars = ['Ford', 150, true]` ✅ *Boleh mencampur tipe* | `const cars: string[] = ['Ford', 'Toyota']` ✅ *Hanya string* |
| `cars.push(100)` ✅ *Tidak ada error* | `cars.push(100)` ❌ *Error! Hanya string yang boleh* |
| Error muncul saat **runtime** | Error muncul saat **compile-time** |

### Visualisasi Struktur Array TypeScript

```
┌─────────────────────────────────────────┐
│  TypeScript Array (Typed Array)         │
├─────────────────────────────────────────┤
│  string[] = ["Ford", "Toyota", "Chevy"] │
│  ┌──────┬─────────┬─────────┬─────────┐ │
│  │ Index│   0     │    1    │    2    │ │
│  ├──────┼─────────┼─────────┼─────────┤ │
│  │ Value│ "Ford"  │ "Toyota"│ "Chevy" │ │
│  │ Type │ string  │ string  │ string  │ │
│  └──────┴─────────┴─────────┴─────────┘ │
│                                         │
│  ⚠️ Hanya boleh masukkan string!        │
│     cars.push(100) ❌ ERROR!             │
└─────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Konsep Dasar Array TypeScript

* **Sama seperti JavaScript Array:** Semua method JavaScript tetap bisa digunakan (push, pop, map, forEach, for loop, dll)

* **Konsistensi Tipe:** Secara umum, array TypeScript berisi elemen dengan tipe yang SAMA. Jika array dibuat untuk string, hanya string yang boleh dimasukkan.

* **Error Detection:** Jika mencoba memasukkan tipe yang berbeda (misal: number ke array string), TypeScript akan langsung memberikan error.

* **Multi-Type Array:** Secara teknis BISA memasukkan tipe berbeda, tapi harus eksplisit dengan type annotation khusus (akan dibahas nanti).

### Type Inference pada Array

TypeScript bisa **mendeteksi otomatis** tipe data dalam array:

```typescript
const carMakers = ['Ford', 'Toyota', 'Chevy'];
// TypeScript otomatis infer: string[]
```

### Kapan Perlu Type Annotation?

**WAJIB pakai annotation** saat array kosong:

```typescript
const carMakers = []; // ❌ TypeScript bingung → any[]
const carMakers: string[] = []; // ✅ Jelas → string[]
```

**TIDAK perlu annotation** saat array sudah ada isi:

```typescript
const carMakers = ['Ford', 'Toyota']; // ✅ Sudah jelas string[]
```

### Array dengan Objek Kompleks

Bisa menyimpan objek, bukan hanya primitive types:

```typescript
const dates = [new Date(), new Date(), new Date()];
// Type: Date[]
```

### Two-Dimensional Array (Array 2D)

Array dalam array dengan double bracket syntax:

```typescript
const carsByMake = [
  ['F-150'],      // Ford models
  ['Corolla'],    // Toyota models
  ['Camaro']      // Chevy models
];
// Type: string[][]
```

**Type annotation untuk array 2D:**
- `string[][]` = array yang berisi array of strings
- Bracket pertama = array luar
- Bracket kedua = array dalam

## 4. Bedah Kode & Error

### Contoh 1: Type Inference Otomatis

```typescript
const carMakers = ['Ford', 'Toyota', 'Chevy'];
// TypeScript otomatis infer: string[]
// ✅ Tidak perlu annotation karena sudah ada isi
```

**Penjelasan:** TypeScript melihat semua elemen adalah string, maka otomatis menentukan tipe array sebagai `string[]`.

### Contoh 2: Type Annotation untuk Array Kosong

```typescript
const carMakers = [];
// ❌ TypeScript infer sebagai: any[]
// ⚠️ Bahaya! Bisa masukkan apa saja

const carMakers: string[] = [];
// ✅ TypeScript tahu: string[]
// Hanya string yang boleh dimasukkan
```

**Penjelasan:** Saat array kosong, TypeScript tidak punya cukup informasi. Harus tambahkan annotation `: string[]` untuk menghindari `any[]`.

### Contoh 3: Array dengan Objek Date

```typescript
const dates = [new Date(), new Date(), new Date()];
// Type: Date[]
// ✅ TypeScript mengenali ini array of Date objects
```

**Penjelasan:** TypeScript bisa mendeteksi tipe objek yang lebih kompleks, bukan hanya primitive types.

### Contoh 4: Two-Dimensional Array

```typescript
const carsByMake = [
  ['F-150'],
  ['Corolla'],
  ['Camaro']
];
// Type: string[][]

// Dengan annotation (jika array kosong):
const carsByMake: string[][] = [];
```

**Penjelasan:** 
- `string[][]` berarti "array yang berisi array of strings"
- Bracket pertama untuk array luar, bracket kedua untuk array dalam
- Seperti tabel/matriks dengan baris dan kolom

### Contoh 5: Array dengan Type Annotation Eksplisit

```typescript
// Saat array sudah ada isi, annotation opsional
const carMakers = ['Ford', 'Toyota', 'Chevy'];
// atau
const carMakers: string[] = ['Ford', 'Toyota', 'Chevy'];
// ✅ Keduanya valid
```

**Penjelasan:** Annotation tidak wajib saat array sudah ada isinya, tapi bisa ditambah untuk kejelasan.

---

**Ringkasan Penting:**
- ✅ Array TypeScript = JavaScript array + type safety
- ✅ Type inference otomatis bekerja saat array ada isi
- ✅ WAJIB annotation saat array kosong
- ✅ Bisa pakai objek kompleks dan multi-dimensional arrays
- ⚠️ Error muncul saat compile-time, bukan runtime!
