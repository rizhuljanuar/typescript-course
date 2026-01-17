# Type Guards untuk Narrowing Union Types

## 1. Inti Pembahasan (TL;DR)

Kita mempelajari **Type Guards** - teknik untuk mempersempit (narrow) tipe dari Union Type sehingga kita bisa mengakses properties/methods spesifik dari masing-masing tipe. Ada dua syntax utama: `typeof` untuk primitive types (string, number, boolean) dan `instanceof` untuk objects/arrays/classes. Dengan Type Guards, TypeScript bisa menginfer tipe yang lebih spesifik di dalam blok conditional, sehingga error "Index signature only permits reading" hilang dan kita bisa melakukan operasi yang spesifik untuk setiap tipe (array vs string).

## 2. Visualisasi Konsep (Type Guards & Type Narrowing)

### 📊 Cara Kerja Type Guards

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                    TYPE GUARDS: NARROWING UNION TYPES                           │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  SEBELUM TYPE GUARD:                                                             │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  collection: number[] | string                                          │   │
│  │                                                                         │   │
│  │  TypeScript melihat ini sebagai:                                        │   │
│  │  "Sesuatu yang BISA jadi number[] atau string"                          │   │
│  │                                                                          │   │
│  │  Hanya bisa akses properties yang COMMON ke keduanya:                   │   │
│  │  ✅ length, slice(), indexOf()                                          │   │
│  │  ❌ push(), [index] WRITE (karena string immutable)                     │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
│  SESUDAH TYPE GUARD:                                                             │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  if (Array.isArray(collection)) {                                       │   │
│  │    // TypeScript: "Oh! collection PASTI number[] di sini!"              │   │
│  │    // Tipe: number[] (sudah di-narrow)                                  │   │
│  │                                                                         │   │
│  │    ✅ Bisa akses SEMUA properties array:                                 │   │
│  │    ✅ push(), pop(), [index] WRITE, dll.                                │   │
│  │  }                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 🔍 Visualisasi Type Narrowing

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│              TYPE NARROWING: DARI UNION KE SPECIFIC TYPE                        │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  1. UNION TYPE (Awal)                                                            │
│     ┌──────────────────────────────────────────────────────────────────────┐  │
│     │  collection: number[] | string                                       │  │
│     │                                                                        │  │
│     │  Possibilities:                                                       │  │
│     │  ┌─────────────┐    ┌─────────────┐                                  │  │
│     │  │  number[]   │    │   string    │                                  │  │
│     │  │  [10, 3]    │    │   "hello"   │                                  │  │
│     │  └─────────────┘    └─────────────┘                                  │  │
│     └──────────────────────────────────────────────────────────────────────┘  │
│                                                                                  │
│  2. TYPE GUARD (Check)                                                           │
│     ┌──────────────────────────────────────────────────────────────────────┐  │
│     │  if (Array.isArray(collection)) {                                    │  │
│     │    // TypeScript menganalisis:                                       │  │
│     │    // "Jika masuk sini, collection PASTI number[]"                    │  │
│     └──────────────────────────────────────────────────────────────────────┘  │
│                                                                                  │
│  3. NARROWED TYPE (Setelah Guard)                                               │
│     ┌──────────────────────────────────────────────────────────────────────┐  │
│     │  if (Array.isArray(collection)) {                                    │  │
│     │    // collection: number[] (sudah spesifik!)                         │  │
│     │    //                                                                  │  │
│     │    // TypeScript sekarang TAHU ini array:                             │  │
│     │    collection.push(10);       ✅ Works!                               │  │
│     │    collection[0] = 200;       ✅ Works!                               │  │
│     │    collection.sort();         ✅ Works!                               │  │
│     │  }                                                                   │  │
│     └──────────────────────────────────────────────────────────────────────┘  │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 📋 Perbedaan Syntax Type Guards

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│              DUA JENIS TYPE GUARDS DI TYPESCRIPT                               │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  TYPE 1: typeof (Untuk Primitive Values)                                        │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  if (typeof value === 'string') {                                       │   │
│  │    // value: string (narrowed)                                          │   │
│  │  }                                                                      │   │
│  │                                                                         │   │
│  │  if (typeof value === 'number') {                                       │   │
│  │    // value: number (narrowed)                                          │   │
│  │  }                                                                      │   │
│  │                                                                         │   │
│  │  if (typeof value === 'boolean') {                                      │   │
│  │    // value: boolean (narrowed)                                         │   │
│  │  }                                                                      │   │
│  │                                                                         │   │
│  │  if (typeof value === 'symbol') {                                       │   │
│  │    // value: symbol (narrowed)                                          │   │
│  │  }                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
│  TYPE 2: instanceof (Untuk Objects/Arrays/Classes)                            │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │  if (value instanceof Array) {                                          │   │
│  │    // value: any[] (narrowed)                                           │   │
│  │  }                                                                      │   │
│  │                                                                         │   │
│  │  if (value instanceof Date) {                                           │   │
│  │    // value: Date (narrowed)                                            │   │
│  │  }                                                                      │   │
│  │                                                                         │   │
│  │  if (value instanceof MyClass) {                                        │   │
│  │    // value: MyClass (narrowed)                                         │   │
│  │  }                                                                      │   │
│  │                                                                         │   │
│  │  // ATAU gunakan helper function:                                       │   │
│  │  if (Array.isArray(value)) {                                            │   │
│  │    // value: any[] (narrowed)                                           │   │
│  │  }                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### 🎌 **Masalah yang Ingin Diselesaikan**

Instruktur menjelaskan:
> "Remember, inside of our for loop right here, we have some existing logic that is only going to work if we get to treat this collection as an array of numbers."

**Masalah:**
```typescript
class Sorter {
  constructor(public collection: number[] | string) {}

  sort(): void {
    const { length } = this.collection;

    for (let i = 0; i < length; i++) {
      for (let j = 0; j < length - 1 - i; j++) {

        // ❌ ERROR: Index signature only permits reading
        if (this.collection[j] > this.collection[j + 1]) {
          const leftHand = this.collection[j];
          this.collection[j] = this.collection[j + 1];      ❌ ERROR!
          this.collection[j + 1] = leftHand;               ❌ ERROR!
        }
      }
    }
  }
}
```

**Solusi:**
Kita harus meyakinkan TypeScript bahwa di dalam blok kode tertentu, `collection` adalah **array** (bukan string), sehingga index assignment menjadi valid.

### 📌 **Konsep 1: Type Guard untuk Array**

Instruktur menggunakan `Array.isArray()` sebagai type guard:

```typescript
class Sorter {
  constructor(public collection: number[] | string) {}

  sort(): void {
    const { length } = this.collection;

    for (let i = 0; i < length; i++) {
      for (let j = 0; j < length - 1 - i; j++) {

        // TYPE GUARD: Cek apakah collection adalah array
        if (Array.isArray(this.collection)) {
          // DI SINI: TypeScript TAHU collection adalah number[]
          // Union restriction diangkat!

          if (this.collection[j] > this.collection[j + 1]) {
            const leftHand = this.collection[j];
            this.collection[j] = this.collection[j + 1];      ✅ Works!
            this.collection[j + 1] = leftHand;               ✅ Works!
          }
        }

        // DI LUAR IF: TypeScript tetap melihat collection sebagai number[] | string
      }
    }
  }
}
```

**Penjelasan:**
1. **Di luar if block:** `collection` bertipe `number[] | string`
   - Hanya bisa akses properties common ke keduanya
   - Index assignment: ❌ Error

2. **Di dalam if block:** `collection` bertipe `number[]` (narrowed)
   - Bisa akses SEMUA properties array
   - Index assignment: ✅ Works!

### 📌 **Konsep 2: Type Guard untuk String**

Instruktur menunjukkan type guard untuk string menggunakan `typeof`:

```typescript
class Sorter {
  constructor(public collection: number[] | string) {}

  sort(): void {
    const { length } = this.collection;

    for (let i = 0; i < length; i++) {
      for (let j = 0; j < length - 1 - i; j++) {

        // Type guard untuk array
        if (Array.isArray(this.collection)) {
          // Logic untuk array...
        }

        // Type guard untuk string
        else if (typeof this.collection === 'string') {
          // DI SINI: TypeScript TAHU collection adalah string
          // Bisa akses SEMUA properties string!

          // Contoh akses string-specific methods:
          this.collection.toUpperCase();    ✅ Works!
          this.collection.toLowerCase();    ✅ Works!
          this.collection.charAt(0);        ✅ Works!

          // Logic untuk comparison dan swap string...
        }
      }
    }
  }
}
```

### 📌 **Konsep 3: TypeScript sangat Pintar**

Instruktur menekankan kecerdasan TypeScript:
> "TypeScript can read this statement right here and it understands what we are trying to do. TypeScript understands that if we get into this, if statement collection must be an array."

**Flow analysis TypeScript:**

```typescript
const collection: number[] | string = getValue();

// Step 1: TypeScript tahu collection bisa number[] ATAU string
console.log(collection.length); // ✅ (ada di keduanya)

// Step 2: Type guard check
if (Array.isArray(collection)) {
  // Step 3: TypeScript menganalisis:
  // "Jika masuk sini, berarti collection PASTI array"
  // "Kalau PASTI array, berarti tipe sekarang: number[]"

  // Step 4: Narrowing berhasil!
  collection.push(10);        ✅
  collection[0] = 200;        ✅
  collection.sort();          ✅
}

// Step 5: Di luar if, kembali ke union type
collection.push(10);          ❌ Error (kembali ke number[] | string)
```

### 📌 **Konsep 4: Dua Syntax Type Guard**

Instruktur menjelaskan dua syntax yang berbeda:

**SYNTAX 1: `typeof` (Untuk Primitives)**

```typescript
// ✅ Works untuk: string, number, boolean, symbol
if (typeof value === 'string') { /* ... */ }
if (typeof value === 'number') { /* ... */ }
if (typeof value === 'boolean') { /* ... */ }
if (typeof value === 'symbol') { /* ... */ }

// ❌ TIDAK berfungsi sebagai type guard untuk array/object
if (typeof value === 'object') { /* TIDAK narrow tipe! */ }
```

**Kenapa `typeof` tidak bekerja untuk array?**
```typescript
const arr = [1, 2, 3];
console.log(typeof arr); // "object" (di JavaScript)

// TAPI di TypeScript:
const value: number[] | string = arr;

if (typeof value === 'object') {
  // TypeScript TIDAK menganggap ini sebagai type guard yang valid
  // Tipe value tetap: number[] | string (tidak di-narrow)
  value.push(10);  ❌ Masih error!
}
```

**SYNTAX 2: `instanceof` atau helper functions (Untuk Objects/Arrays/Classes)**

```typescript
// ✅ Works untuk array, objects, classes
if (Array.isArray(value)) { /* value: any[] */ }
if (value instanceof Date) { /* value: Date */ }
if (value instanceof MyClass) { /* value: MyClass */ }
if (value instanceof Error) { /* value: Error */ }
```

### 📌 **Perbedaan `typeof` vs `instanceof`**

| Operator | Digunakan Untuk | Contoh | Hasil Narrowing |
|----------|-----------------|--------|-----------------|
| `typeof` | Primitives (string, number, boolean, symbol) | `typeof x === 'string'` | `x: string` |
| `instanceof` | Objects, Arrays, Classes | `x instanceof Array` | `x: any[]` |
| `Array.isArray()` | Arrays (preferred) | `Array.isArray(x)` | `x: any[]` |

### 📌 **Konsep 5: Contoh Lengkap Type Guards**

```typescript
class Sorter {
  constructor(public collection: number[] | string) {}

  sort(): void {
    const { length } = this.collection;

    for (let i = 0; i < length; i++) {
      for (let j = 0; j < length - 1 - i; j++) {

        // TYPE GUARD 1: Array
        if (Array.isArray(this.collection)) {
          // Tipe: number[] (narrowed)

          // Comparison
          if (this.collection[j] > this.collection[j + 1]) {
            // Swap logic untuk array
            const leftHand = this.collection[j];
            this.collection[j] = this.collection[j + 1];
            this.collection[j + 1] = leftHand;
          }
        }

        // TYPE GUARD 2: String
        else if (typeof this.collection === 'string') {
          // Tipe: string (narrowed)

          // Di sini kita akan implementasikan:
          // - Comparison logic untuk string
          // - Swap logic untuk string
          // (akan diimplementasikan di video berikutnya)
        }
      }
    }
  }
}
```

### 📌 **Konsep 6: Masalah dengan Pendekatan Ini**

Meskipun type guards bekerja, instruktur menunjukkan bahwa ini bukan pendekatan terbaik:

**Masalah:**
1. Kode menjadi kompleks dengan banyak nested if-else
2. Logic sorting harus di-duplikasi untuk setiap tipe
3. Sulit untuk menambah tipe data baru (linked list)
4. Melanggar prinsip DRY (Don't Repeat Yourself)

**Instruktur menandai ini sebagai pendekatan yang "off topic" dari goal awal:**
> "we've gone a little bit off topic here from our original goal"

**Solusi yang lebih baik akan datang di video berikutnya!**

## 4. Bedah Kode & Error

### 📝 **Kode Lengkap dengan Type Guards**

```typescript
// File: src/index.ts

class Sorter {
  constructor(public collection: number[] | string) {}

  sort(): void {
    // length ada di number[] dan string, jadi aman
    const { length } = this.collection;

    for (let i = 0; i < length; i++) {
      for (let j = 0; j < length - 1 - i; j++) {

        // TYPE GUARD: Cek jika collection adalah array
        if (Array.isArray(this.collection)) {
          // DI SINI: TypeScript tahu collection adalah number[]

          // Comparison (works untuk numbers)
          if (this.collection[j] > this.collection[j + 1]) {
            // Swap (works karena array mutable)
            const leftHand = this.collection[j];
            this.collection[j] = this.collection[j + 1];
            this.collection[j + 1] = leftHand;
          }
        }

        // TYPE GUARD: Cek jika collection adalah string
        else if (typeof this.collection === 'string') {
          // DI SINI: TypeScript tahu collection adalah string

          // String-specific methods now work:
          // this.collection.toUpperCase();  ✅
          // this.collection.toLowerCase();  ✅
          // this.collection.charAt(0);      ✅

          // TODO: Implement comparison & swap logic untuk string
        }
      }
    }
  }
}

// Test
const sorter1 = new Sorter([10, 3, -5, 0]);
sorter1.sort();
console.log(sorter1.collection); // [-5, 0, 3, 10]

const sorter2 = new Sorter("Xaa");
sorter2.sort();
// TODO: Implement logic untuk string
```

### 📝 **Demonstrasi Type Narrowing**

```typescript
// Demo 1: typeof untuk string
function process(value: string | number) {
  console.log(value.toString()); // ✅ (ada di keduanya)

  if (typeof value === 'string') {
    // value: string (narrowed)
    console.log(value.toUpperCase());     ✅
    console.log(value.toLowerCase());     ✅
    console.log(value.length);            ✅
    console.log(value.charAt(0));         ✅
  }

  if (typeof value === 'number') {
    // value: number (narrowed)
    console.log(value.toFixed(2));        ✅
    console.log(value.toPrecision(3));    ✅
  }
}

// Demo 2: instanceof untuk array
function processArrayOrString(value: string | string[]) {
  console.log(value.length); // ✅ (ada di keduanya)

  if (Array.isArray(value)) {
    // value: string[] (narrowed)
    console.log(value.push("hello"));     ✅
    console.log(value.pop());             ✅
    console.log(value.join(", "));        ✅
  }

  if (typeof value === 'string') {
    // value: string (narrowed)
    console.log(value.toUpperCase());     ✅
    console.log(value.split(""));         ✅
  }
}

// Demo 3: instanceof untuk classes
class Dog {
  bark() { console.log("Woof!"); }
}

class Cat {
  meow() { console.log("Meow!"); }
}

function processAnimal(animal: Dog | Cat) {
  if (animal instanceof Dog) {
    // animal: Dog (narrowed)
    animal.bark();                        ✅
  }

  if (animal instanceof Cat) {
    // animal: Cat (narrowed)
    animal.meow();                        ✅
  }
}
```

### 📝 **Perbandingan: Sebelum vs Sesudah Type Guard**

```typescript
const collection: number[] | string = [10, 3, -5];

// SEBELUM TYPE GUARD:
collection.push(10);           ❌ Error
collection[0] = 200;           ❌ Error
collection.map(x => x * 2);    ❌ Error

// SESUDAH TYPE GUARD:
if (Array.isArray(collection)) {
  collection.push(10);         ✅ Works!
  collection[0] = 200;         ✅ Works!
  collection.map(x => x * 2);  ✅ Works!
}

// Di luar if block:
collection.push(10);           ❌ Error (kembali ke union type)
```

### 🔴 **Error & Masalah yang Mungkin Terjadi**

| Error | Penyebab | Solusi |
|-------|----------|--------|
| Type guard tidak narrow tipe | Menggunakan `typeof` untuk array/object | Gunakan `instanceof` atau `Array.isArray()` |
| Masih error setelah type guard | Type guard syntax salah | Pastikan menggunakan syntax yang benar |
| `typeof array === 'array'` | Array adalah 'object' di JavaScript | Gunakan `Array.isArray()` |
| Type guard hanya bekerja untuk primitives | Menggunakan `typeof` untuk non-primitives | Gunakan `instanceof` untuk objects/classes |

### 🔴 **Kesalahan Umum dengan Type Guards**

**❌ Kesalahan 1: Menggunakan `typeof` untuk Array**
```typescript
// SALAH: typeof tidak narrow tipe array
const value: number[] | string = [1, 2, 3];

if (typeof value === 'object') {
  // TypeScript TIDAK narrow tipe di sini
  value.push(10);  ❌ Masih error!
}

// BENAR: Gunakan Array.isArray()
if (Array.isArray(value)) {
  value.push(10);  ✅ Works!
}
```

**❌ Kesalahan 2: Lupa bahwa narrowing hanya di dalam blok**
```typescript
// SALAH: Mengira narrowing bertahan lama
const value: string | number = "hello";

if (typeof value === 'string') {
  value.toUpperCase();  ✅ Works di sini
}

value.toUpperCase();  ❌ Error di luar blok!
// Tipe kembali ke string | number

// BENAR: Paham scope narrowing
if (typeof value === 'string') {
  value.toUpperCase();  ✅
  // Simpan ke variable baru jika perlu
  const str = value;
}
// str masih tersedia, tapi tipe masih string | number
```

**❌ Kesalahan 3: Menggunakan `instanceof` untuk primitives**
```typescript
// SALAH: instanceof tidak bekerja untuk primitives
const value: string | number = "hello";

if (value instanceof String) {  // ❌ Jangan gunakan ini!
  console.log(value.toUpperCase());
}

// BENAR: Gunakan typeof untuk primitives
if (typeof value === 'string') {  ✅
  console.log(value.toUpperCase());
}
```

### 💡 **Tips Menggunakan Type Guards**

**1. Pilih syntax yang tepat:**
```typescript
// Untuk primitives: typeof
string, number, boolean, symbol → typeof x === 'type'

// Untuk objects/arrays/classes: instanceof atau helper
Array, Date, CustomClass → x instanceof Class atau Array.isArray(x)
```

**2. Paham scope narrowing:**
```typescript
// Narrowing hanya di dalam blok conditional
function process(value: string | number) {
  if (typeof value === 'string') {
    // value: string (hanya di sini)
  }

  // value: string | number (kembali ke union)
}
```

**3. Gunakan type guards yang spesifik:**
```typescript
// Lebih spesifik = lebih aman
if (typeof value === 'string') {
  // TypeScript tahu pasti ini string
}

// Kurang spesifik = masih bisa error
if (typeof value === 'object' && value !== null) {
  // Masih bisa berupa array, object, dll
}
```

**4. Kombinasikan dengan assertion functions (TypeScript 3.7+):**
```typescript
function assertIsString(value: unknown): asserts value is string {
  if (typeof value !== 'string') {
    throw new Error('Value is not a string');
  }
}

function process(value: unknown) {
  assertIsString(value);
  // value: string (narrowed)
  value.toUpperCase();  ✅
}
```

---

**📌 Status:** Kita sekarang memahami bagaimana Type Guards bekerja untuk mempersempit union types! Meskipun ini menyelesaikan masalah error, pendekatan ini masih membuat kode rumit dengan banyak conditional logic.

**🎯 Konsep Kunci yang Dipelajari:**
- **Type Guards** → Conditional checks yang mempersempit tipe
- **Type Narrowing** → TypeScript menginfer tipe yang lebih spesifik di dalam blok
- **`typeof`** → Untuk primitive types (string, number, boolean, symbol)
- **`instanceof`** → Untuk objects, arrays, classes
- **`Array.isArray()`** → Helper function khusus untuk array
- **Scope Narrowing** → Tipe hanya di-narrow di dalam blok conditional

**🚀 Langkah Berikutnya!** Di video berikutnya, kita akan melihat pendekatan yang LEBIH BAIK menggunakan **Interface** dan **Polymorphism** untuk menghindari type guards dan membuat kode yang真正 reusable!
