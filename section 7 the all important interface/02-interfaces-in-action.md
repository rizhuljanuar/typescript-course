# Interfaces in Action - Masalah dengan Inline Object Type

## 1. Inti Pembahasan (TL;DR)

Saat memberikan **type annotation untuk object parameter** di function, kita bisa menulisnya secara **inline** dengan curly braces `{ name: string; year: number; broken: boolean }`. Tapi ini jadi **repetitif dan sulit dibaca** jika type annotation panjang atau dipakai di banyak tempat. **Solusinya:** Gunakan **Interface** untuk reusable type definitions.

## 2. Visualisasi Konsep (Inline Type vs Interface)

### Perbandingan: Inline Object Type vs Interface

| Aspect | Inline Object Type | Interface |
|--------|-------------------|-----------|
| **Syntax** | `{ name: string; year: number }` | `interface Vehicle { name: string; year: number }` |
| **Readability** | ❌ Susah dibaca jika panjang | ✅ Lebih jelas dan terstruktur |
| **Reusability** | ❌ Harus tulis ulang di setiap function | ✅ Definisi sekali, pakai berkali-kali |
| **Maintenance** | ❌ Update di banyak tempat jika berubah | ✅ Update di satu tempat saja |
| **Best Practice** | ⚠️ Hanya untuk simple types | ✅ Untuk object types yang sering dipakai |

### Visualisasi Masalah Inline Type Annotation

```
┌─────────────────────────────────────────────────────────────────┐
│  PROBLEM: Inline Object Type Annotation                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  function printVehicle(vehicle: {                               │
│    name: string;                                                │
│    year: number;                                                │
│    broken: boolean;                                             │
│  }): void {                                                     │
│    console.log(vehicle.name);                                   │
│  }                                                              │
│                                                                 │
│  ❌ MASALAH:                                                    │
│  1. Type annotation sangat PANJANG                              │
│  2. Sulit dibaca (hard to read)                                │
│  3. Jika ada 10 functions yang pakai Vehicle →                  │
│     tulis annotation ini 10x! 😰                                 │
│  4. Jika structure berubah → update di 10 tempat! 😱           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

⬇️

┌─────────────────────────────────────────────────────────────────┐
│  SOLUSI: Interface (Reusable Type)                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  interface Vehicle {                                            │
│    name: string;                                                │
│    year: number;                                                │
│    broken: boolean;                                             │
│  }                                                              │
│                                                                 │
│  function printVehicle(vehicle: Vehicle): void {               │
│    console.log(vehicle.name);                                   │
│  }                                                              │
│                                                                 │
│  ✅ KELEBIHAN:                                                  │
│  1. Type annotation SINGKAT (`: Vehicle`)                       │
│  2. Mudah dibaca (easy to read)                                │
│  3. Satu definisi, dipakai di unlimited functions               │
│  4. Jika berubah → cukup update di interface saja! ✨          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Visualisasi Repetition Problem

```
┌─────────────────────────────────────────────────────────────────┐
│  TANPA INTERFACE - Repetitive Code 😫                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  function printVehicle(vehicle: {                               │
│    name: string;                                                │
│    year: number;                                                │
│    broken: boolean;                                             │
│  }): void { /* ... */ }                                         │
│                                                                 │
│  function repairVehicle(vehicle: {                              │
│    name: string;           ← DUPLICATE!                         │
│    year: number;           ← DUPLICATE!                         │
│    broken: boolean;        ← DUPLICATE!                         │
│  }): void { /* ... */ }                                         │
│                                                                 │
│  function sellVehicle(vehicle: {                                │
│    name: string;           ← DUPLICATE!                         │
│    year: number;           ← DUPLICATE!                         │
│    broken: boolean;        ← DUPLICATE!                         │
│  }): void { /* ... */ }                                         │
│                                                                 │
│  ❌ Same annotation repeated 3x!                                 │
│  ❌ If Vehicle structure changes → update 3 places!             │
│  ❌ Violates DRY (Don't Repeat Yourself)                        │
└─────────────────────────────────────────────────────────────────┘

⬇️

┌─────────────────────────────────────────────────────────────────┐
│  DENGAN INTERFACE - Clean Code 😊                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  interface Vehicle {                                            │
│    name: string;                                                │
│    year: number;                                                │
│    broken: boolean;                                             │
│  }                                                              │
│                                                                 │
│  function printVehicle(vehicle: Vehicle): void { /* ... */ }   │
│                                                                 │
│  function repairVehicle(vehicle: Vehicle): void { /* ... */ }  │
│                                                                 │
│  function sellVehicle(vehicle: Vehicle): void { /* ... */ }    │
│                                                                 │
│  ✅ Clean, singkat, dan jelas!                                  │
│  ✅ If structure changes → update only interface!              │
│  ✅ Follows DRY principle                                       │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Step 1: Membuat Object Vehicle

**Pertama, buat object yang merepresentasikan vehicle:**

```typescript
const oldCivic = {
  name: 'Civic',
  year: 2000,
  broken: true
};
```

**Penjelasan:**
- Object `oldCivic` merepresentasikan Honda Civic tahun 2000
- Punya 3 properties: `name`, `year`, `broken`
- TypeScript akan infer type secara otomatis
- Type: `{ name: string; year: number; broken: boolean }`

### Step 2: Function dengan Inline Object Type Annotation

**Membuat function yang menerima vehicle object:**

```typescript
function printVehicle(vehicle: {
  name: string;
  year: number;
  broken: boolean;
}): void {
  console.log(`Name: ${vehicle.name}`);
  console.log(`Year: ${vehicle.year}`);
  console.log(`Broken: ${vehicle.broken}`);
}
```

**Penjelasan:**
- Function `printVehicle` menerima parameter `vehicle`
- Type annotation ditulis secara inline dengan curly braces
- Struktur: `{ property1: type1; property2: type2; }`
- Return type `void` (tidak return apa-apa)

**Memanggil function:**
```typescript
printVehicle(oldCivic);
// ✅ Works karena oldCivic structure cocok dengan annotation
```

### Step 3: Masalah dengan Inline Type Annotation

**Masalah 1: Hard to Read (Sulit Dibaca)**

```typescript
// Inline type yang PANJANG:
function printVehicle(vehicle: {
  name: string;
  year: number;
  broken: boolean;
  // Jika ada 10 properties lagi...
  // make: string;
  // model: string;
  // color: string;
  // price: number;
  // etc...
}): void {
  // ...
}

// 😫 Susah dibaca! Signature function jadi sangat panjang
```

**Masalah 2: Repetitive (Repetitif)**

```typescript
// Jika ada 3 functions yang pakai Vehicle:

function printVehicle(vehicle: {
  name: string;
  year: number;
  broken: boolean;
}): void { /* ... */ }

function repairVehicle(vehicle: {
  name: string;        // ← DUPLICATE
  year: number;        // ← DUPLICATE
  broken: boolean;     // ← DUPLICATE
}): void { /* ... */ }

function sellVehicle(vehicle: {
  name: string;        // ← DUPLICATE
  year: number;        // ← DUPLICATE
  broken: boolean;     // ← DUPLICATE
}): void { /* ... */ }

// 😫 Same annotation ditulis 3x!
// Violates DRY principle
```

**Masalah 3: Maintenance Nightmare**

```typescript
// Misal kita mau tambah property 'color' ke Vehicle:
// Harus update 3 functions! 😱

function printVehicle(vehicle: {
  name: string;
  year: number;
  broken: boolean;
  color: string;       // ← ADD THIS
}): void { /* ... */ }

function repairVehicle(vehicle: {
  name: string;
  year: number;
  broken: boolean;
  color: string;       // ← ADD THIS
}): void { /* ... */ }

function sellVehicle(vehicle: {
  name: string;
  year: number;
  broken: boolean;
  color: string;       // ← ADD THIS
}): void { /* ... */ }

// 😱 Update di 3 tempat!
// Risky: bisa lupa update salah satu
```

### Step 4: Template Strings di Function Body

**Menggunakan ES6 template strings:**

```typescript
function printVehicle(vehicle: {
  name: string;
  year: number;
  broken: boolean;
}): void {
  console.log(`Name: ${vehicle.name}`);
  console.log(`Year: ${vehicle.year}`);
  console.log(`Broken: ${vehicle.broken}`);
}

// Output:
// Name: Civic
// Year: 2000
// Broken: true
```

**Penjelasan:**
- Template strings pakai backticks `` ` ``
- Interpolation dengan `${expression}`
- Lebih clean daripada string concatenation
- Modern JavaScript syntax

### Step 5: Type Inference vs Explicit Annotation

**Type Inference untuk object:**
```typescript
const oldCivic = {
  name: 'Civic',
  year: 2000,
  broken: true
};
// TypeScript otomatis infer tipe:
// { name: string; year: number; broken: boolean; }
```

**Explicit annotation untuk function parameter:**
```typescript
// Karena 'any' tidak diinginkan, kita tambahkan annotation:
function printVehicle(vehicle: {
  name: string;
  year: number;
  broken: boolean;
}): void {
  // ...
}

// ❌ TANPA annotation:
function printVehicle(vehicle: any): void {
  // vehicle bisa apa saja - tidak type safe!
}

// ✅ DENGAN annotation:
function printVehicle(vehicle: {
  name: string;
  year: number;
  broken: boolean;
}): void {
  // TypeScript tahu persis struktur vehicle
  // Autocomplete untuk vehicle.name, vehicle.year, etc.
}
```

### Step 6: Void Return Type

**Void function = tidak return apa-apa:**

```typescript
function printVehicle(vehicle: {
  name: string;
  year: number;
  broken: boolean;
}): void {  // ← void = no return value
  console.log(vehicle.name);
  console.log(vehicle.year);
  // Tidak ada return statement
}
```

**Penjelasan:**
- `void` berarti function tidak return value
- Biasanya untuk function yang hanya side-effect (console.log, dll)
- TypeScript cek bahwa function tidak return value

## 4. Bedah Kode & Examples

### Contoh 1: Object dan Function Dasar

```typescript
// Membuat object vehicle:
const oldCivic = {
  name: 'Civic',
  year: 2000,
  broken: true
};

// Function dengan inline object type annotation:
function printVehicle(vehicle: {
  name: string;
  year: number;
  broken: boolean;
}): void {
  console.log(`Name: ${vehicle.name}`);
  console.log(`Year: ${vehicle.year}`);
  console.log(`Broken: ${vehicle.broken}`);
}

// Memanggil function:
printVehicle(oldCivic);
// Output:
// Name: Civic
// Year: 2000
// Broken: true
```

**Penjelasan:**
- Object `oldCivic` cocok dengan type annotation
- TypeScript cek structure saat compile-time
- Function bisa mengakses vehicle properties dengan type safety
- Autocomplete aktif untuk `vehicle.`

### Contoh 2: Inline Type Annotation - The Problem

```typescript
// Multiple functions dengan sama annotation:

function printVehicle(vehicle: {
  name: string;
  year: number;
  broken: boolean;
}): void {
  console.log(`Name: ${vehicle.name}`);
}

function repairVehicle(vehicle: {
  name: string;
  year: number;
  broken: boolean;
}): void {
  vehicle.broken = false;
}

function sellVehicle(vehicle: {
  name: string;
  year: number;
  broken: boolean;
}): void {
  console.log(`Selling ${vehicle.name}`);
}

// 😫 Same annotation ditulis 3x!
// Repetitive dan tidak maintainable
```

**Penjelasan:**
- Setiap function punya annotation yang sama
- Code menjadi repetitive
- Jika Vehicle structure berubah, harus update 3 tempat
- Melanggar DRY principle

### Contoh 3: Masalah Readability

```typescript
// Inline type yang PANJANG dan susah dibaca:

function processVehicle(vehicle: {
  name: string;
  year: number;
  broken: boolean;
  make: string;
  model: string;
  color: string;
  price: number;
  mileage: number;
  vin: string;
}): void {
  // function body...
}

// 😫 Signature function sangat panjang
// 😫 Sulit melihat function name dan parameters
// 😫 Reduce code readability
```

**Penjelasan:**
- Semakin banyak properties, semakin panjang annotation
- Function signature jadi tidak jelas
- Developer harus scroll untuk melihat function body
- Mengurangi readability

### Contoh 4: Masalah Maintenance

```typescript
// Scenario: Kita mau tambah property 'owner' ke Vehicle

// ❌ HARUS UPDATE semua functions:

function printVehicle(vehicle: {
  name: string;
  year: number;
  broken: boolean;
  owner: string;       // ← ADD THIS
}): void { /* ... */ }

function repairVehicle(vehicle: {
  name: string;
  year: number;
  broken: boolean;
  owner: string;       // ← ADD THIS
}): void { /* ... */ }

function sellVehicle(vehicle: {
  name: string;
  year: number;
  broken: boolean;
  owner: string;       // ← ADD THIS
}): void { /* ... */ }

// 😱 Update di 3 tempat!
// 😱 Risky: bisa lupa update salah satu
// 😱 Error-prone
```

**Penjelasan:**
- Setiap perubahan structure butuh update di banyak tempat
- Mudah lupa update salah satu function
- Bisa menyebabkan inconsistent types
- Maintenance nightmare di project besar

### Contoh 5: Type Safety dengan Inline Annotation

```typescript
const oldCivic = {
  name: 'Civic',
  year: 2000,
  broken: true
};

function printVehicle(vehicle: {
  name: string;
  year: number;
  broken: boolean;
}): void {
  // TypeScript tahu persis tipe setiap property:
  console.log(vehicle.name.toUpperCase());   // ✅ OK - string method
  console.log(vehicle.year.toFixed());       // ✅ OK - number method
  console.log(vehicle.broken.toString());    // ✅ OK - boolean method

  // Error jika salah:
  // console.log(vehicle.name.toFixed());    // ❌ ERROR
  // console.log(vehicle.year.toUpperCase()); // ❌ ERROR
}

// Type safety aktif di dalam function body
```

**Penjelasan:**
- TypeScript tahu tipe setiap property
- Autocomplete untuk methods yang sesuai tipe
- Error jika memanggil method yang tidak cocok
- Type safety di seluruh function body

### Contoh 6: Object Structure Matching

```typescript
// Type annotation expects structure:
function printVehicle(vehicle: {
  name: string;
  year: number;
  broken: boolean;
}): void {
  console.log(vehicle.name);
}

// Object yang COCOK (exact match):
const civic1 = {
  name: 'Civic',
  year: 2000,
  broken: true
};
printVehicle(civic1); // ✅ OK

// Object dengan EXTRA properties (masih OK):
const civic2 = {
  name: 'Civic',
  year: 2000,
  broken: true,
  color: 'red'  // Extra property
};
printVehicle(civic2); // ✅ Masih OK - TypeScript cek minimal

// Object dengan KURANG properties (ERROR):
const civic3 = {
  name: 'Civic',
  year: 2000
  // Missing: broken
};
printVehicle(civic3); // ❌ ERROR - Property 'broken' is missing

// Object dengan WRONG types (ERROR):
const civic4 = {
  name: 'Civic',
  year: '2000',   // String, bukan number
  broken: true
};
printVehicle(civic4); // ❌ ERROR - year harus number
```

**Penjelasan:**
- TypeScript pakai structural typing
- Cek structure object, bukan nama type
- Extra properties diperbolehkan
- Missing atau wrong types = error

---

**Ringkasan Penting:**
- ✅ **Inline Object Type:** `{ name: string; year: number }` untuk function parameters
- ✅ **Bisa Dipakai:** Untuk simple, one-off type annotations
- ❌ **Masalah 1:** Susah dibaca jika panjang
- ❌ **Masalah 2:** Repetitive jika dipakai di banyak tempat
- ❌ **Masalah 3:** Maintenance nightmare jika berubah
- ⚠️ **Solusi:** Gunakan **Interface** untuk reusable type definitions

**Quick Reference:**
```typescript
// INLINE OBJECT TYPE ANNOTATION SYNTAX:
function functionName(param: {
  prop1: type1;
  prop2: type2;
  prop3: type3;
}): returnType {
  // function body
}

// EXAMPLE:
function printVehicle(vehicle: {
  name: string;
  year: number;
  broken: boolean;
}): void {
  console.log(vehicle.name);
}
```

**Coming Up Next:**
- Interface syntax dan declaration
- Mengganti inline type dengan interface
- Reusable type definitions
- Clean, maintainable code
- Multiple functions dengan satu interface
