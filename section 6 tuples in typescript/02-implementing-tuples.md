# Implementasi Tuple di TypeScript

## 1. Inti Pembahasan (TL;DR)

Tuple dibuat dengan **type annotation spesial menggunakan square brackets** `: [Type1, Type2, Type3]`. Syntax ini membedakan tuple dari array biasa. TypeScript akan **enforce order** - jika mencoba mengubah posisi/urutan elemen, error akan muncul. Bisa juga pakai **Type Alias** untuk reusable tuple structure.

## 2. Visualisasi Konsep (Array vs Tuple Syntax)

### Perbedaan Syntax Array vs Tuple

| Aspect | Array Syntax | Tuple Syntax |
|--------|-------------|--------------|
| **Type Annotation** | `: string[]` atau `: (string\|number\|boolean)[]` | `: [string, boolean, number]` |
| **Meaning** | Array of string ATAU number ATAU boolean (urutan bebas) | Harus string lalu boolean lalu number (urutan fix) |
| **Urutan** | ❌ Boleh sembarang | ✅ HARUS sesuai definisi |
| **Example** | `[true, 'brown', 40]` ✅ Valid | `['brown', true, 40]` ✅ Valid |

### Visualisasi Type Annotation

```
┌─────────────────────────────────────────────────────────────┐
│  ARRAY (Union Type - Order Bebas)                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  const pepsi: (string | number | boolean)[] =              │
│    ['brown', true, 40];                                     │
│                                                             │
│  TypeScript mengerti:                                        │
│  - Array berisi string OR number OR boolean                 │
│  - Urutan TIDAK penting                                     │
│  - Bisa [true, 'brown', 40] ✅                              │
│  - Bisa [40, 'brown', true] ✅                              │
│                                                             │
└─────────────────────────────────────────────────────────────┘

⬇️

┌─────────────────────────────────────────────────────────────┐
│  TUPLE (Fixed Order - Harus Sesuai)                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  const pepsi: [string, boolean, number] =                  │
│    ['brown', true, 40];                                     │
│              ↑      ↑       ↑                             │
│            pos0   pos1    pos2                            │
│           string boolean number                            │
│                                                             │
│  TypeScript mengerti:                                        │
│  - Posisi 0: HARUS string                                  │
│  - Posisi 1: HARUS boolean                                 │
│  - Posisi 2: HARUS number                                  │
│  - Urutan SANGAT penting!                                  │
│  - [40, 'brown', true] ❌ ERROR!                            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Visualisasi Type Alias untuk Tuple

```
┌─────────────────────────────────────────────────────────────┐
│  TANPA Type Alias (Repetitif)                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  const pepsi: [string, boolean, number] = ['brown', T, 40];│
│  const sprite: [string, boolean, number] = ['clear', T, 50];│
│  const tea: [string, boolean, number] = ['brown', F, 0];   │
│                                                             │
│  ❌ Repetitive - tulis type berkali-kali                    │
└─────────────────────────────────────────────────────────────┘

⬇️

┌─────────────────────────────────────────────────────────────┐
│  DENGAN Type Alias (Reusable)                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  type Drink = [string, boolean, number];                   │
│  //           ↑      ↑       ↑                            │
│  //         color  carbonated sugar                        │
│                                                             │
│  const pepsi: Drink = ['brown', true, 40];                 │
│  const sprite: Drink = ['clear', true, 50];                │
│  const tea: Drink = ['brown', false, 0];                   │
│                                                             │
│  ✅ DRY (Don't Repeat Yourself)                             │
│  ✅ Satu definisi, dipakai berkali-kali                     │
│  ✅ Mudah modify - cukup ubah di satu tempat                │
└─────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Masalah dengan Array Biasa

**Jika pakai array biasa tanpa tuple annotation:**

```typescript
const pepsi = ['brown', true, 40];
// TypeScript infer: (string | number | boolean)[]
// Artinya: array dengan campuran string/number/boolean
// URUTAN BEBAS!
```

**Masalahnya:**
- TypeScript TIDAK enforce urutan
- Bisa swap posisi tanpa error
- Data model bisa rusak tanpa detect

**Contoh masalah:**
```typescript
const pepsi = ['brown', true, 40];

// ❌ Bisa swap tanpa error:
pepsi[0] = 40;         // Number di posisi string - TIDAK ERROR!
pepsi[2] = 'brown';    // String di posisi number - TIDAK ERROR!

// Data sekarang: [40, true, 'brown']
// Color = 40 ❌
// Carbonated = true ✅
// Sugar = 'brown' ❌
// 💥 DATA RUSAK tapi TypeScript tidak larang!
```

### Solusi: Tuple Type Annotation

**Syntax Tuple:**
```typescript
const pepsi: [string, boolean, number] = ['brown', true, 40];
//           ↑────────────────────────↑
//           Tuple Type Annotation
//
//          [string, boolean, number]
//             ↑       ↑        ↑
//           pos0    pos1     pos2
//           color  carbonated sugar
```

**Apa yang terjadi:**
1. TypeScript tahu ini TUPLE, bukan array biasa
2. Setiap posisi punya tipe FIX
3. Tidak boleh swap urutan
4. Error jika melanggar

**Enforce Order:**
```typescript
const pepsi: [string, boolean, number] = ['brown', true, 40];

// ✅ Valid - sesuai definisi:
pepsi[0] = 'clear';  // String di posisi string ✅
pepsi[1] = false;    // Boolean di posisi boolean ✅
pepsi[2] = 50;       // Number di posisi number ✅

// ❌ INVALID - melanggar definisi:
pepsi[0] = 40;
// ERROR: Type 'number' is not assignable to type 'string'

pepsi[2] = 'brown';
// ERROR: Type 'string' is not assignable to type 'number'
```

### Type Alias untuk Tuple

**Apa itu Type Alias?**
Cara memberi nama pada type definition agar bisa dipakai ulang.

**Tanpa Type Alias (Repetitif):**
```typescript
// Repetitive - tulis sama berkali-kali
const pepsi: [string, boolean, number] = ['brown', true, 40];
const sprite: [string, boolean, number] = ['clear', true, 50];
const tea: [string, boolean, number] = ['brown', false, 0];
```

**Dengan Type Alias (Clean):**
```typescript
// Buat alias dulu:
type Drink = [string, boolean, number];
// Ini bukan array, hanya definisi type

// Sekarang pakai alias:
const pepsi: Drink = ['brown', true, 40];
const sprite: Drink = ['clear', true, 50];
const tea: Drink = ['brown', false, 0];
```

**Keuntungan Type Alias:**
- ✅ DRY (Don't Repeat Yourself)
- ✅ Single source of truth
- ✅ Mudah modify - cukup ubah di satu tempat
- ✅ Lebih readable
- ✅ Self-documenting

### Object vs Tuple: Trade-off

**Object (Label Jelas):**
```typescript
const pepsi = {
  color: 'brown',
  carbonated: true,
  sugar: 40
};
```

**Tuple (Compact tapi Perlu Ingat Urutan):**
```typescript
type Drink = [string, boolean, number];
const pepsi: Drink = ['brown', true, 40];
//          ↑      ↑    ↑
//        color  carb. sugar
```

**Pilih Object jika:**
- Perlu clarity dan readability
- Properties banyak (>3)
- Sering berubah struktur
- Tim baru yang belum tahu kontrak

**Pilih Tuple jika:**
- Data sangat simple (2-3 properties)
- Struktur fixed dan jarang berubah
- Mau representation yang compact
- Performance critical (sedikit lebih ringan)

## 4. Bedah Kode & Error

### Contoh 1: Object vs Tuple Representation

```typescript
// OBJECT - Clear labels:
const drink = {
  color: 'brown',
  carbonated: true,
  sugar: 40
};
// ✅ Very clear
// ✅ Self-documenting
// ✅ No need to remember order

// TUPLE - Compact but needs order knowledge:
type Drink = [string, boolean, number];
const pepsi: Drink = ['brown', true, 40];
//          color  carbonated sugar

// ⚠️ Must remember:
// - Index 0 = color (string)
// - Index 1 = carbonated (boolean)
// - Index 2 = sugar (number)
```

**Penjelasan:**
- Object punya label untuk setiap property
- Tuple mengandalkan posisi/urutan
- Tuple lebih ringkas tapi kurang explicit
- Developer harus ingat kontrak posisi

### Contoh 2: Array Biasa vs Tuple Annotation

```typescript
// ARRAY BIASA - Union type, order bebas:
const pepsi = ['brown', true, 40];
// Type: (string | number | boolean)[]

// ❌ BISA swap tanpa error (bahaya!):
pepsi[0] = 40;         // ❌ Tidak error!
pepsi[2] = 'brown';    // ❌ Tidak error!
// Data sekarang rusak: [40, true, 'brown']

// TUPLE - Fixed order:
const pepsiFixed: [string, boolean, number] = ['brown', true, 40];

// ✅ Tidak bisa swap sembarangan:
pepsiFixed[0] = 40;
// ERROR: Type 'number' is not assignable to type 'string'

pepsiFixed[2] = 'brown';
// ERROR: Type 'string' is not assignable to type 'number'

// ✅ Hanya bisa assign tipe yang sesuai posisi:
pepsiFixed[0] = 'clear';   // ✅ OK - string di string position
pepsiFixed[1] = false;     // ✅ OK - boolean di boolean position
pepsiFixed[2] = 50;        // ✅ OK - number di number position
```

**Penjelasan:**
- Array biasa: union type, order bebas, berbahaya
- Tuple: fixed order, type safety per posisi
- Tuple mencegah data corruption
- Error jelas muncul saat compile-time

### Contoh 3: Membuat Tuple dengan Type Annotation

```typescript
// Manual type annotation (inline):
const pepsi: [string, boolean, number] = ['brown', true, 40];

// TypeScript verify:
// - Posisi 0: 'brown' adalah string ✅
// - Posisi 1: true adalah boolean ✅
// - Posisi 2: 40 adalah number ✅

// Jika salah:
const pepsiWrong: [string, boolean, number] = [40, 'brown', true];
// ERROR: Type 'number' is not assignable to type 'string' at pos 0
// ERROR: Type 'string' is not assignable to type 'boolean' at pos 1
// ERROR: Type 'boolean' is not assignable to type 'number' at pos 2
```

**Penjelasan:**
- Tuple annotation MUST match dengan values
- TypeScript cek setiap posisi
- Error jelas dengan pesan spesifik
- Mencegah salah urutan sejak awal

### Contoh 4: Type Alias untuk Reusable Tuple

```typescript
// ❌ TANPA Type Alias (repetitive):
const pepsi: [string, boolean, number] = ['brown', true, 40];
const sprite: [string, boolean, number] = ['clear', true, 50];
const tea: [string, boolean, number] = ['brown', false, 0];

// ✅ DENGAN Type Alias (clean):
type Drink = [string, boolean, number];

const pepsi: Drink = ['brown', true, 40];
const sprite: Drink = ['clear', true, 50];
const tea: Drink = ['brown', false, 0];

// Benefits:
// 1. Single source of truth
// 2. Easy to modify (change in one place)
// 3. More readable
// 4. Self-documenting (Drink type)
```

**Penjelasan:**
- Type alias bukan array, hanya definisi type
- Bisa dipakai berkali-kali
- Modify di satu tempat, efek ke semua
- Lebih maintainable untuk project besar

### Contoh 5: Error Handling - Salah Tipe di Posisi

```typescript
type Drink = [string, boolean, number];

const pepsi: Drink = ['brown', true, 40];

// ✅ Valid operations:
pepsi[0] = 'clear';   // String di posisi 0 ✅
pepsi[1] = false;     // Boolean di posisi 1 ✅
pepsi[2] = 50;        // Number di posisi 2 ✅

// ❌ Invalid operations:
pepsi[0] = 100;
// ERROR: Type 'number' is not assignable to type 'string'.
// Posisi 0 HARUS string!

pepsi[1] = 'yes';
// ERROR: Type 'string' is not assignable to type 'boolean'.
// Posisi 1 HARUS boolean!

pepsi[2] = true;
// ERROR: Type 'boolean' is not assignable to type 'number'.
// Posisi 2 HARUS number!

// TypeScript enforce ketat setiap posisi!
```

**Penjelasan:**
- Setiap posisi punya tipe FIX
- Tidak bisa melanggar tipe per posisi
- Error message jelas dan spesifik
- Type safety sangat kuat di tuple

### Contoh 6: Real-World Examples dengan Type Alias

```typescript
// Geographic coordinates
type Coordinate = [number, number]; // [latitude, longitude]

const jakarta: Coordinate = [-6.2088, 106.8456];
const bandung: Coordinate = [-6.9175, 107.6191];
const surabaya: Coordinate = [-7.2575, 112.7521];

// ✅ Type safety per posisi:
jakarta[0] = -6.5; // ✅ OK - number di posisi 0
jakarta[1] = 107.0; // ✅ OK - number di posisi 1

// RGB Color
type RGB = [number, number, number]; // [red, green, blue]

const red: RGB = [255, 0, 0];
const green: RGB = [0, 255, 0];
const blue: RGB = [0, 0, 255];

// User Status
type UserStatus = [string, string, number]; // [status, plan, daysActive]

const user1: UserStatus = ['active', 'premium', 365];
const user2: UserStatus = ['inactive', 'free', 30];
```

**Penjelasan:**
- Tuple sangat cocok untuk structured data sederhana
- Type alias membuat kode lebih readable
- Real-world use cases: coordinates, colors, status
- Compact tapi tetap type-safe

---

**Ringkasan Penting:**
- ✅ **Tuple Syntax:** `[Type1, Type2, Type3]` - square brackets dengan tipe per posisi
- ✅ **Type Annotation:** Wajib untuk enforce fixed order
- ✅ **Type Alias:** `type Drink = [string, boolean, number]` untuk reusable
- ✅ **Enforce Order:** TypeScript cegah swap posisi dengan error
- ❌ **Array Biasa:** Tidak enforce order, berbahaya untuk structured data
- ⚠️ **Usage:** Tuple jarang dipakai - prefer object kecuali sangat specific use case

**Syntax Comparison:**
```typescript
// Array (order bebas):
const arr: (string | number | boolean)[] = ['a', 1, true];

// Tuple (order fix):
const tuple: [string, number, boolean] = ['a', 1, true];

// Type Alias untuk Tuple:
type MyTuple = [string, number, boolean];
const t: MyTuple = ['a', 1, true];
```

**Coming Up Next:**
- Kenapa tuple tidak sering dipakai
- Kapan sebaiknya PAKAI tuple
- Kapan sebaiknya HINDARI tuple
- Real-world scenarios
- Tuple vs Object best practices
