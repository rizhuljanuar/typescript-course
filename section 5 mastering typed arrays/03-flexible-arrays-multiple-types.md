# Array dengan Multiple Types (Flexible Arrays)

## 1. Inti Pembahasan (TL;DR)

TypeScript mengizinkan array berisi **multiple tipe data** berbeda menggunakan **Union Type** dengan operator pipe `|`. Contoh: `(string | Date)[]` berarti array boleh berisi string ATAU Date object. Ini berguna saat data tidak seragam tapi tetap ingin type safety, bukan pakai `any[]`.

## 2. Visualisasi Konsep (Union Type Array)

### Visualisasi Array dengan Multiple Types

```
┌─────────────────────────────────────────────────────────────┐
│  Array dengan Union Type (string | Date)[]                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  const importantDates = [new Date(), '2030-10-10'];        │
│                                                             │
│  ┌──────────┬────────────────────────┬──────────────────┐  │
│  │  Index   │          0             │        1         │  │
│  ├──────────┼────────────────────────┼──────────────────┤  │
│  │  Value   │    [Date Object]       │  '2030-10-10'    │  │
│  │  Type    │         Date           │     string       │  │
│  └──────────┴────────────────────────┴──────────────────┘  │
│                                                             │
│  ⚠️ Hanya boleh: string ATAU Date                          │
│     importantDates.push(100)  ❌ ERROR! (bukan string/Date) │
│     importantDates.push('test') ✅ OK                       │
│     importantDates.push(new Date()) ✅ OK                   │
└─────────────────────────────────────────────────────────────┘
```

### Perbandingan: Single Type vs Union Type vs Any Type

| Jenis Array | Syntax | Contoh Value | Kelebihan | Kekurangan |
|-------------|--------|--------------|-----------|-----------|
| **Single Type** | `string[]` | `['a', 'b']` | ✅ Type safety penuh | ❌ Hanya satu tipe |
| **Union Type** | `(string\|Date)[]` | `['a', new Date()]` | ✅ Fleksibel + aman | ⚠️ Harus handle multiple types |
| **Any Type** | `any[]` | `['a', 1, true]` | ✅ Bebas total | ❌ Tidak ada type safety |

### Visualisasi Operator Pipe (Union Type)

```
Type Inference untuk Mixed Array:

const importantDates = [new Date(), '2030-10-10'];
// TypeScript infer: (string | Date)[]

Penjelasan:
- (string | Date)  = "string ATAU Date"
- []               = Array
- Gabungan: "Array yang berisi string atau Date"

          ┌──────────────────────┐
          │  (string | Date)[]   │
          └──────────────────────┘
                   │
        ┌──────────┴──────────┐
        │                     │
    ┌───▼────┐          ┌────▼───┐
    │ string │          │  Date  │
    └────────┘          └────────┘
        │                     │
  '2030-10-10'        [Date Object]
```

## 3. Penjelasan Detail (Step-by-Step)

### Konsep Union Type (Operator Pipe `|`)

**Apa itu?** Union type memungkinkan variabel atau array memiliki lebih dari satu tipe data.

**Syntax:** `Type1 | Type2` dibaca sebagai "Type1 ATAU Type2"

**Contoh sederhana:**
```typescript
let value: string | number;
value = 'hello';  // ✅ OK (string)
value = 100;      // ✅ OK (number)
value = true;     // ❌ ERROR (bukan string atau number)
```

### Array dengan Union Type

**Saat TypeScript Infer Otomatis:**
Jika array diinisialisasi dengan multiple types, TypeScript otomatis infer union type:

```typescript
const importantDates = [new Date(), '2030-10-10'];
// TypeScript infer: (string | Date)[]
```

**Penjelasan:**
- `new Date()` adalah Date object
- `'2030-10-10'` adalah string
- TypeScript lihat ada 2 tipe berbeda
- Maka dibuat union type: `(string | Date)[]`

### Kapan Perlu Manual Annotation?

**Kasus 1: Inisialisasi Hanya dengan Satu Tipe**

```typescript
const importantDates = [new Date(), new Date()];
// TypeScript infer: Date[] (hanya Date)

// Tapi kita mau bisa masukkan string juga:
const importantDates: (Date | string)[] = [new Date(), new Date()];
// Sekarang bisa: importantDates.push('2030-10-10');
```

**Kasus 2: Array Kosong**

```typescript
const importantDates = [];
// TypeScript infer: any[] ❌ Bahaya!

const importantDates: (Date | string)[] = [];
// ✅ Jelas: bisa Date atau string
```

### Aturan Penting untuk Union Type Array

**1. Harus Eksplisit saat Kosong atau Single Type:**
```typescript
// ❌ Salah:
const dates = [];
dates.push(100); // Tidak ada error!

// ✅ Benar:
const dates: (Date | string)[] = [];
dates.push(100); // Error! 100 bukan Date/string
```

**2. Bisa Menambah Tipe Lebih dari Dua:**
```typescript
const mixed: (string | number | boolean)[] = [1, 'hello', true];
// ✅ Bisa 3 tipe sekaligus
```

**3. Hanya Tipe yang Terdaftar yang Boleh:**
```typescript
const dates: (Date | string)[] = [];
dates.push(new Date());  // ✅ OK
dates.push('2030-10-10'); // ✅ OK
dates.push(100);         // ❌ ERROR: 100 bukan Date/string
```

### Best Practice untuk Flexible Arrays

**Gunakan Union Type ketika:**
- Data bisa dalam format berbeda (misal: Date object atau date string)
- Integrasi dengan API yang return format tidak konsisten
- Parsing data yang bisa berupa multiple types

**Hindari Union Type jika:**
- Data seharusnya konsisten (gunakan single type)
- Bisa di-refactor menjadi lebih spesifik
- Membuat kode terlalu kompleks

## 4. Bedah Kode & Error

### Contoh 1: Type Inference Otomatis untuk Mixed Array

```typescript
const importantDates = [new Date(), '2030-10-10'];
// TypeScript otomatis infer: (string | Date)[]

// ✅ Kedua operasi ini valid:
importantDates.push(new Date());      // Menambah Date object
importantDates.push('2040-05-20');    // Menambah string
```

**Penjelasan:**
- Array diinisialisasi dengan `new Date()` dan string
- TypeScript otomatis mendeteksi ada 2 tipe berbeda
- Membuat union type: `(string | Date)[]`
- Tidak perlu annotation manual

### Contoh 2: Override Type Inference

```typescript
// Hanya Date di awal:
const importantDates = [new Date(), new Date()];
// TypeScript infer: Date[] (hanya Date)

// Tapi kita mau fleksibel, jadi override:
const importantDates: (Date | string)[] = [new Date(), new Date()];
// Sekarang array bisa berisi Date ATAU string ✅
```

**Penjelasan:**
- Awalnya hanya ada Date, jadi TypeScript infer `Date[]`
- Kita mau array lebih fleksibel, bisa terima string juga
- Manual annotation: `(Date | string)[]` mengubah inferensi
- Sekarang bisa menambah string ke array

### Contoh 3: Array Kosong dengan Union Type

```typescript
// ❌ TANPA annotation:
const importantDates = [];
// TypeScript infer: any[]
// Bahaya! Bisa masukkan apa saja:
importantDates.push(100);        // Tidak error!
importantDates.push(true);      // Tidak error!

// ✅ DENGAN annotation:
const importantDates: (Date | string)[] = [];
// TypeScript tahu: hanya Date atau string
importantDates.push(new Date());  // ✅ OK
importantDates.push('2030-10-10'); // ✅ OK
importantDates.push(100);         // ❌ ERROR!
```

**Penjelasan:**
- Array kosong TANPA annotation → `any[]` (sangat berbahaya)
- Array kosong DENGAN annotation → `(Date | string)[]` (aman)
- Selalu gunakan annotation untuk array kosong!

### Contoh 4: Error Handling untuk Tipe Salah

```typescript
const importantDates: (Date | string)[] = [new Date(), '2030-10-10'];

// ✅ Valid operations:
importantDates.push(new Date());      // OK - Date
importantDates.push('2040-05-20');    // OK - string
importantDates.push(String(new Date())); // OK - string dari Date

// ❌ Invalid operations:
importantDates.push(100);
// ERROR: Argument of type 'number' is not assignable
// to parameter of type 'string | Date'

importantDates.push(true);
// ERROR: Argument of type 'boolean' is not assignable
// to parameter of type 'string | Date'

importantDates.push({ date: '2030-10-10' });
// ERROR: Argument of type '{ date: string; }' is not assignable
// to parameter of type 'string | Date'
```

**Penjelasan:**
- TypeScript memvalidasi setiap nilai yang dimasukkan
- Hanya Date atau string yang diizinkan
- Error jelas muncul dengan pesan yang spesifik
- Mencegah bug akibat tipe yang tidak sesuai

### Contoh 5: Push dengan Date dan String

```typescript
const importantDates: (Date | string)[] = [new Date(), '2030-10-10'];

// Menambah Date object baru:
importantDates.push(new Date(2025, 0, 1)); // ✅ 1 Januari 2025

// Menambah date string:
importantDates.push('2025-12-31'); // ✅ 31 Desember 2025

// Array sekarang berisi:
// [
//   [Date object],
//   '2030-10-10',
//   [Date object 2025-01-01],
//   '2025-12-31'
// ]
```

**Penjelasan:**
- Array fleksibel menerima dua format tanggal
- Bisa Date object untuk operasi date
- Bisa string untuk storage atau display
- Type safety tetap terjaga

### Contoh 6: Multiple Types Lebih dari Dua

```typescript
// Bisa lebih dari 2 tipe:
const flexible: (string | number | boolean | null)[] = [
  'hello',
  100,
  true,
  null
];

// ✅ Semua valid:
flexible.push('world');   // string
flexible.push(200);       // number
flexible.push(false);     // boolean
flexible.push(null);      // null

// ❌ Error:
flexible.push(undefined);
// ERROR: undefined tidak ada di union type!
```

**Penjelasan:**
- Union type tidak terbatas pada 2 tipe
- Bisa gabungkan banyak tipe sekaligus
- Hanya tipe yang terdaftar yang boleh dimasukkan
- Tetap aman dengan type checking

---

**Ringkasan Penting:**
- ✅ **Union Type:** Operator `|` untuk multiple types dalam array
- ✅ **Syntax:** `(Type1 | Type2)[]` untuk array fleksibel
- ✅ **Type Inference:** Otomatis terdeteksi jika array punya multiple types di awal
- ✅ **Manual Annotation:** WAJIB untuk array kosong atau saat ingin override inference
- ✅ **Type Safety:** Tetap aman, hanya tipe yang terdaftar yang boleh masuk
- ❌ **Hindari any[]:** Selalu gunakan union type daripada any untuk type safety

**Kapan Gunakan Union Type Array:**
- ✅ Data bisa dalam format berbeda (Date object atau date string)
- ✅ Integrasi API dengan format tidak konsisten
- ✅ Parse data dari berbagai sumber dengan format berbeda
- ✅ Saat refactor dari any[] menjadi typed array

**Kapan Hindari Union Type:**
- ❌ Jika data seharusnya konsisten satu tipe
- ❌ Jika membuat kode terlalu kompleks
- ❌ Jika bisa di-refactor menjadi lebih spesifik
