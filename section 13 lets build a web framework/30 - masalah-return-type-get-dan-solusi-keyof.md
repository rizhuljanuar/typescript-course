# Masalah Return Type get() - Union Type vs Keyof Solution

## 1. Inti Pembahasan (TL;DR)

Video ini menjelaskan **masalah besar** dengan return type `string | number | boolean` pada method `get()`. Dengan union type, setiap kali mengakses property melalui `get()`, kita harus menggunakan **type guard** (`typeof id === 'number'`) sebelum bisa menggunakan method spesifik dari type tersebut. Alternatif seperti **type assertion** (`as number`) berbahaya karena bisa menyebabkan runtime error jika salah. Instruktur menunjukkan bahwa solusi yang dibutuhkan adalah menggunakan **keyof operator** dengan generics, sehingga TypeScript bisa **otomatis infer** return type yang benar berdasarkan key yang diakses.

---

## 2. Visualisasi Konsep (Masalah Union Type)

### Masalah: Union Type Return Type

```
┌─────────────────────────────────────────────────────────────────┐
│           MASALAH: UNION TYPE RETURN TYPE PADA GET()               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  KODE SAAT INI:                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  class Attributes<T> {                                  │   │
│  │    get(key: string): string | number | boolean {       │   │
│  │      return this.data[key];                             │   │
│  │    }                                                     │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  PENGGUNAAN:                                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  const attrs = new Attributes<UserProps>({              │   │
│  │    id: 5,                                               │   │
│  │    name: 'Budi',                                         │   │
│  │    age: 20,                                             │   │
│  │    active: true                                         │   │
│  │  });                                                    │   │
│  │                                                          │   │
│  │  const id = attrs.get('id');  ← Type: string | number | │   │
│  │                                        boolean ❌      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  PROBLEM:                                                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • TypeScript tidak tahu ID adalah number              │   │
│  │  • Hanya bisa akses properties common ke semua type     │   │
│  │  • Tidak bisa akses method number seperti toFixed()     │   │
│  │  • Perlu type guard manual setiap kali                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  CONTOH ERROR:                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  const id = attrs.get('id');                            │   │
│  │                                                          │   │
│  │  console.log(id.toFixed(2));  ❌ ERROR!                 │   │
│  │  //             ^^^^^^^^ Property 'toFixed' does not    │   │
│  │  //                        exist on type 'string'        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Solusi 1: Type Guard (Berat)

```
┌─────────────────────────────────────────────────────────────────┐
│            SOLUSI 1: TYPE GUARD (BERAT & BERULANG)                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  PENDEKATAN:                                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Gunakan typeof check untuk narrow type                 │   │
│  │                                                          │   │
│  │  const id = attrs.get('id');                            │   │
│  │                                                          │   │
│  │  if (typeof id === 'number') {  ← Type guard            │   │
│  │    // Di sini: Type id = number only                    │   │
│  │    console.log(id.toFixed(2));  ✅ SUCCESS              │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  MASALAH DENGAN TYPE GUARD:                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  1. Harus diulang SETIAP kali akses property            │   │
│  │  2. Code menjadi verbose dan berulang                  │   │
│  │  3. Mudah lupa menambahkan type guard                 │   │
│  │  4. Tidak scalable untuk code besar                    │   │
│  │                                                          │   │
│  │  Contoh pengulangan:                                    │   │
│  │  ┌───────────────────────────────────────────────────┐ │   │
│  │  │ const id = attrs.get('id');                        │ │   │
│  │  │ if (typeof id === 'number') { ... }                │ │   │
│  │  │                                                   │ │   │
│  │  │ const age = attrs.get('age');                      │ │   │
│  │  │ if (typeof age === 'number') { ... }               │ │   │
│  │  │                                                   │ │   │
│  │  │ const name = attrs.get('name');                    │ │   │
│  │  │ if (typeof name === 'string') { ... }              │ │   │
│  │  │                                                   │ │   │
│  │  │ const active = attrs.get('active');                │ │   │
│  │  │ if (typeof active === 'boolean') { ... }           │ │   │
│  │  └───────────────────────────────────────────────────┘ │   │
│  │                                                          │   │
│  │  → BANYAK PENGULANGAN! ❌                               │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Solusi 2: Type Assertion (Berbahaya)

```
┌─────────────────────────────────────────────────────────────────┐
│         SOLUSI 2: TYPE ASSERTION (BAHAYA - RUNTIME ERROR)         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  PENDEKATAN:                                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Paksa TypeScript untuk percaya type tertentu           │   │
│  │                                                          │   │
│  │  const id = attrs.get('id') as number;  ← Type assertion│   │
│  │  //                          ^^^^^^ Paksa jadi number    │   │
│  │                                                          │   │
│  │  console.log(id.toFixed(2));  ✅ SUCCESS (compile time) │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  BAHAYA: Jika key SALAH!                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  // Kita ganti key jadi 'name' (string)                │   │
│  │  const name = attrs.get('id') as number;  ← SALAH!     │   │
│  │  //                    ^^^^ Salah key                   │   │
│  │                                                          │   │
│  │  // TypeScript pikir ini number (padahal string!)      │   │
│  │  console.log(name.toFixed(2));  ❌ RUNTIME ERROR!      │   │
│  │  //             ^^^^^^^^ name.toFixed is not a         │   │
│  │  //                        function                    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  MASALAH DENGAN TYPE ASSERTION:                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ❌ TypeScript tidak bisa cek kebenaran                │   │
│  │  ❌ Runtime error jika assertion salah                 │   │
│  │  ❌ No type safety - "trust me bro"                    │   │
│  │  ❌ Defeats purpose of TypeScript                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Solusi Ideal: Keyof Operator (Magic!)

```
┌─────────────────────────────────────────────────────────────────┐
│           SOLUSI IDEAL: KEYOF OPERATOR (TYPE SAFE!)              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  IMPLEMENTATION:                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  class Attributes<T> {                                  │   │
│  │    get<K extends keyof T>(key: K): T[K] {  ← KEYOF!     │   │
│  │  //   ^^^^^^^^^^^^^^^^     ^^^^  ^^^^                   │   │
│  │  //   Generic key        Key   Return type             │   │
│  │  //   constraint               otomatis!                │   │
│  │                                                          │   │
│  │      return this.data[key];                             │   │
│  │    }                                                     │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  PENGGUNAAN (SANGAT SEDERHANA!):                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  const attrs = new Attributes<UserProps>({              │   │
│  │    id: 5,                                               │   │
│  │    name: 'Budi',                                         │   │
│  │    age: 20,                                             │   │
│  │    active: true                                         │   │
│  │  });                                                    │   │
│  │                                                          │   │
│  │  // TypeScript OTOMATIS infer type!                     │   │
│  │  const id = attrs.get('id');    // Type: number ✅      │   │
│  │  const name = attrs.get('name'); // Type: string ✅     │   │
│  │  const age = attrs.get('age');   // Type: number ✅     │   │
│  │  const active = attrs.get('active'); // Type: boolean ✅│   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  AUTOCOMPLETE WORKS:                                             │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  const id = attrs.get('id');                            │   │
│  │  console.log(id.toFixed(2));  ✅ Method number muncul!  │   │
│  │                          ^^^^^^^^                        │   │
│  │                                                          │   │
│  │  const name = attrs.get('name');                        │   │
│  │  console.log(name.toUpperCase());  ✅ Method string     │   │
│  │                  ^^^^^^^^^^^^                            │   │
│  │                                                          │   │
│  │  const active = attrs.get('active');                    │   │
│  │  console.log(active.toString());  ✅ Method boolean     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  KEUNTUNGAN:                                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ✅ Type otomatis di-infer berdasarkan key              │   │
│  │  ✅ Type safety penuh tanpa type guard                 │   │
│  │  ✅ Autocomplete works perfectly                       │   │
│  │  ✅ Compile-time error jika key salah                  │   │
│  │  ✅ Runtime error impossible                           │   │
│  │  ✅ Code sangat simple dan clean                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### **Masalah Utama: Union Type Return Type**

**Kode dengan Masalah:**
```typescript
class Attributes<T> {
  get(key: string): string | number | boolean {
    return this.data[key];
  }
}
```

**Masalah:**
- Return type adalah `string | number | boolean`
- TypeScript tidak tahu type sebenarnya dari value yang diambil
- Hanya bisa akses properties yang **common** ke semua type tersebut

---

### **Apa yang Bisa Diakses dengan Union Type?**

**Hanya Properties Common ke Semua Types:**

```typescript
const id = attrs.get('id');  // Type: string | number | boolean

// ✅ Bisa akses (common ke string, number, boolean):
console.log(id.toString());     // Method toString() ada di semua
console.log(id.valueOf());      // Method valueOf() ada di semua

// ❌ TIDAK BISA akses (spesifik ke satu type):
console.log(id.toFixed(2));    // Error! Hanya ada di number
console.log(id.toUpperCase());  // Error! Hanya ada di string
console.log(id.valueOf());      // Error! Hanya ada di boolean
```

---

### **Solusi 1: Type Guard (Berat)**

**Cara Kerja Type Guard:**
```typescript
const id = attrs.get('id');  // Type: string | number | boolean

// Type guard dengan typeof
if (typeof id === 'number') {
  // Di dalam sini: TypeScript narrow type
  // Type id: number (hilang string dan boolean)
  console.log(id.toFixed(2));  ✅ SUCCESS
  console.log(id.toPrecision(4));  ✅ SUCCESS
}
```

**Instruktur Menunjukkan:**
> "So to treat ID truly as though it were a number, we'd have to set up a type type guard by writing out something like if typeof ID is number. Then inside of here we could treat it as though it were a number."

**Masalah Besar:**
- Harus menulis type guard **setiap kali** akses property
- Sangat verbose dan berulang
- Tidak scalable

---

### **Solusi 2: Type Annotation (Tidak Bisa)**

**Mencoba Type Annotation Langsung:**
```typescript
const id: number = attrs.get('id');  ❌ ERROR!
// Type 'string | number | boolean' is not assignable to type 'number'
```

**TypeScript Menolak:**
- Tidak bisa langsung assign union type ke single type
- TypeScript tidak mau "mengasumsikan"

---

### **Solusi 3: Type Assertion (Berbahaya)**

**Menggunakan Type Assertion `as`:**
```typescript
const id = attrs.get('id') as number;  // Type assertion
console.log(id.toFixed(2));  ✅ Works (compile time)
```

**Instruktur Menjelaskan:**
> "A type assertion is where we try to override TypeScript's behavior and just say, Look, TypeScript, we know what we are doing. Just believe us."

**BAHAYA - Jika Key Salah:**
```typescript
// Kita ganti key tapi LUPA ganti assertion
const name = attrs.get('name') as number;  // ❌ SALAH!
// name sebenarnya string, tapi kita paksa jadi number

console.log(name.toFixed(2));  ❌ RUNTIME ERROR!
// name.toFixed is not a function
```

**Instruktur:**
> "If we ever come back through our code and decide, Hey, you know what, instead of ID, we actually want to get our name. Well, name is definitely not a number. So chances are if we wrote out some code like this, TypeScript would think that everything is okay. But when we try to run it, chances are something would not be working as expected."

---

### **Solusi Ideal: Keyof Operator**

**Instruktur's Goal:**
> "It would be much better if we could somehow just call attrs.get and then have whatever value we get back be of the correct type. That would be super ideal."

**Dengan Keyof:**
```typescript
class Attributes<T> {
  get<K extends keyof T>(key: K): T[K] {
    return this.data[key];
  }
}
```

**Magic yang Terjadi:**
```typescript
const attrs = new Attributes<UserProps>({...});

// TypeScript OTOMATIS infer type berdasarkan key!
const id = attrs.get('id');
//              ^^^^^^^^^^^^^^
// Key: 'id' → Type: number ✅

const name = attrs.get('name');
//              ^^^^^^^^^^^^^^^^
// Key: 'name' → Type: string ✅

const active = attrs.get('active');
//              ^^^^^^^^^^^^^^^^^^^
// Key: 'active' → Type: boolean ✅
```

---

## 4. Bedah Kode & Implementasi

### **Contoh Lengkap: Type Guard Approach**

```typescript
// DENGAN UNION TYPE + TYPE GUARD (BERAT)
class Attributes<T> {
  get(key: string): string | number | boolean {
    return this.data[key];
  }
}

const attrs = new Attributes<UserProps>({
  id: 5,
  name: 'Budi',
  age: 20,
  active: true
});

// Harus pakai type guard SETIAP KALI
const id = attrs.get('id');
if (typeof id === 'number') {
  console.log(id.toFixed(2));  // 5.00
  console.log(id.toPrecision(4));  // 5.000
}

const age = attrs.get('age');
if (typeof age === 'number') {
  console.log(age.toFixed(0));  // 20
}

const name = attrs.get('name');
if (typeof name === 'string') {
  console.log(name.toUpperCase());  // 'BUDI'
  console.log(name.length);  // 4
}

const active = attrs.get('active');
if (typeof active === 'boolean') {
  console.log(active.toString());  // 'true'
}

// → BANYAK PENGULANGAN! ❌
```

### **Contoh Lengkap: Type Assertion Approach**

```typescript
// DENGAN TYPE ASSERTION (BAHAYA)
const id = attrs.get('id') as number;
console.log(id.toFixed(2));  // 5.00 ✅

const name = attrs.get('name') as string;
console.log(name.toUpperCase());  // 'BUDI' ✅

// TAPI JIKA SALAH:
const wrong = attrs.get('name') as number;  ❌!
console.log(wrong.toFixed(2));  // RUNTIME ERROR! ❌
// wrong.toFixed is not a function
```

### **Contoh Lengkap: Keyof Approach (SOLUSI IDEAL)**

```typescript
// DENGAN KEYOF (SOLUSI IDEAL)
class Attributes<T> {
  get<K extends keyof T>(key: K): T[K] {
    return this.data[key];
  }
}

const attrs = new Attributes<UserProps>({
  id: 5,
  name: 'Budi',
  age: 20,
  active: true
});

// Type OTOMATIS di-infer!
const id = attrs.get('id');  // Type: number ✅
console.log(id.toFixed(2));  // 5.00
console.log(id.toPrecision(4));  // 5.000

const name = attrs.get('name');  // Type: string ✅
console.log(name.toUpperCase());  // 'BUDI'
console.log(name.length);  // 4

const age = attrs.get('age');  // Type: number ✅
console.log(age.toFixed(0));  // 20

const active = attrs.get('active');  // Type: boolean ✅
console.log(active.toString());  // 'true'

// → SANGAT SIMPLE! ✅
// → TYPE SAFETY PENUH! ✅
// → TANPA TYPE GUARD! ✅
// → TANPA TYPE ASSERTION! ✅
```

---

## 5. Referensi TypeScript - Type Guards (via Context7)

**Dari dokumentasi TypeScript (source: microsoft/typescript):**

### **Type Guards dengan typeof**

TypeScript menggunakan type guards untuk narrow type:
- `typeof variable === 'type'` untuk primitive types
- `instanceof Class` untuk instance types
- Conditional statements melakukan **type narrowing**

### **Contoh Type Guard:**

```typescript
function process(value: string | number) {
  // Sebelum type guard: Type = string | number
  console.log(value.toFixed(2));  ❌ ERROR!

  if (typeof value === 'number') {
    // Di dalam if: Type = number only
    console.log(value.toFixed(2));  ✅ SUCCESS
    // Type narrowing terjadi!
  }
}
```

### **Type Narrowing Flow:**

```
Type: string | number
        ↓
   typeof check
        ↓
Type narrowed to: number (di dalam if block)
```

---

## 6. Kesimpulan & Lanjutan

**Masalah Saat Ini:**
- Return type `string | number | boolean` terlalu luas
- Harus pakai type guard manual setiap kali
- Atau pakai type assertion yang berbahaya

**Tiga Solusi:**
1. **Type Guard** - Berat, banyak pengulangan ❌
2. **Type Annotation** - Tidak bisa, TypeScript menolak ❌
3. **Type Assertion** - Berbahaya, runtime error possible ❌
4. **Keyof Operator** - SOLUSI IDEAL! ✅

**Instruktur:**
> "We need TypeScript to understand that name is 100% of time going to be a string. So that's the big goal here. That's what we are trying to do now. To make that happen, we're going to have to use some really complicated syntax around generics."

**Langkah Selanjutnya:**
Video berikutnya akan menjelaskan **dua fakta penting** tentang JavaScript dan TypeScript yang menjadi dasar untuk menggunakan keyof operator, kemudian implementasi syntax lengkap untuk method `get()` yang truly type-safe.

---

## Ringkasan Singkat

Video ini menjelaskan masalah dengan return type `string | number | boolean` pada method `get()`. Dengan union type ini, setiap kali mengakses property harus menggunakan **type guard** (`typeof id === 'number'`) yang sangat berat dan berulang. **Type assertion** (`as number`) juga berbahaya karena bisa menyebabkan runtime error jika salah. Instruktur menunjukkan bahwa solusi ideal adalah menggunakan **keyof operator** dengan generic constraints: `get<K extends keyof T>(key: K): T[K]`. Dengan ini, TypeScript bisa **otomatis infer** return type yang benar berdasarkan key yang diakses - `get('id')` return `number`, `get('name')` return `string`, tanpa type guard atau assertion sama sekali. Video berikutnya akan menjelaskan implementasi lengkap keyof operator.
