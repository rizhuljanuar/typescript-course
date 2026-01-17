# Membuat Interface Pertama - Solusi Masalah Repetition

## 1. Inti Pembahasan (TL;DR)

**Interface** dibuat dengan keyword `interface` diikuti nama (huruf kapital) dan curly braces berisi property definitions. Interface bekerja sebagai **custom type reusable**. TypeScript akan otomatis **check structure matching** - memastikan object memenuhi semua property names dan types yang didefinisikan di interface. Error muncul jika property kurang, salah nama, atau salah tipe.

## 2. Visualisasi Konsep (Dari Inline Type ke Interface)

### Transformasi: Inline Type → Interface

```
┌─────────────────────────────────────────────────────────────────┐
│  SEBELUM: Inline Object Type (Repetitive)                       │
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
│  function repairVehicle(vehicle: {                              │
│    name: string;      ← SAME ANNOTATION AGAIN                   │
│    year: number;      ← SAME ANNOTATION AGAIN                   │
│    broken: boolean;   ← SAME ANNOTATION AGAIN                   │
│  }): void {                                                     │
│    vehicle.broken = false;                                      │
│  }                                                              │
│                                                                 │
│  ❌ Type annotation ditulis 2x!                                  │
│  ❌ Jika 10 functions → 10x tulis annotation!                   │
└─────────────────────────────────────────────────────────────────┘

⬇️  REFACTOR dengan Interface

┌─────────────────────────────────────────────────────────────────┐
│  SESUDAH: Dengan Interface (Clean & Reusable)                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  interface Vehicle {                                            │
│    name: string;                                                │
│    year: number;                                                │
│    broken: boolean;                                             │
│  }                                                              │
│                                                                 │
│  function printVehicle(vehicle: Vehicle): void {                │
│    console.log(vehicle.name);                                   │
│  }                                                              │
│                                                                 │
│  function repairVehicle(vehicle: Vehicle): void {               │
│    vehicle.broken = false;                                      │
│  }                                                              │
│                                                                 │
│  ✅ Singkat, jelas, reusable!                                   │
│  ✅ 10 functions? Tetap satu definisi interface!                │
└─────────────────────────────────────────────────────────────────┘
```

### Visualisasi TypeScript Structure Checking

```
┌─────────────────────────────────────────────────────────────────┐
│  TYPE BEHIND THE SCENES - TypeScript Checking Process           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  interface Vehicle {                                            │
│    name: string;                                                │
│    year: number;                                                │
│    broken: boolean;                                             │
│  }                                                              │
│                                                                 │
│  const oldCivic = {                                             │
│    name: 'Civic',       ← string ✅                             │
│    year: 2000,          ← number ✅                             │
│    broken: true         ← boolean ✅                            │
│  };                                                            │
│                                                                 │
│  TypeScript Process:                                            │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  CHECK: oldCivic vs Vehicle Interface                    │   │
│  ├─────────────────────────────────────────────────────────┤   │
│  │  1. Loop setiap property di interface                    │   │
│  │  2. Cek apakah oldCivic punya property tersebut          │   │
│  │  3. Cek apakah tipe data cocok                           │   │
│  │  4. Jika semua cocok → PASS ✅                           │   │
│  │  5. Jika ada yang tidak cocok → ERROR ❌                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Result: oldCivic MATCHES Vehicle interface ✅                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Visualisasi Error Scenarios

```
┌─────────────────────────────────────────────────────────────────┐
│  ERROR SCENARIO 1: Wrong Type                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  const oldCivic = {                                             │
│    name: 'Civic',       ← string ✅                             │
│    year: 2000,          ← number ✅                             │
│    broken: 1           ← number ❌ (harus boolean!)             │
│  };                                                            │
│                                                                 │
│  ❌ ERROR: Type 'number' is not assignable to type 'boolean'.   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  ERROR SCENARIO 2: Missing Property                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  const oldCivic = {                                             │
│    name: 'Civic',       ← string ✅                             │
│    year: 2000          ← number ✅                              │
│    // ❌ Missing: broken property                              │
│  };                                                            │
│                                                                 │
│  ❌ ERROR: Property 'broken' is missing but required in type    │
│             'Vehicle'.                                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  ERROR SCENARIO 3: Wrong Property Name                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  const oldCivic = {                                             │
│    name: 'Civic',       ← string ✅                             │
│    year: 2000,          ← number ✅                             │
│    isBroken: true       ← boolean tapi nama property salah! ❌  │
│  };                                                            │
│                                                                 │
│  ❌ ERROR: Property 'broken' is missing but required in type    │
│             'Vehicle'.                                          │
│                                                                 │
│  Note: isBroken ≠ broken (property names harus EXACT match)    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Step 1: Membuat Interface

**Syntax Dasar Interface:**

```typescript
interface Vehicle {
  name: string;
  year: number;
  broken: boolean;
}
```

**Penjelasan Syntax:**
1. `interface` - Keyword untuk buat interface
2. `Vehicle` - Nama interface (HURUF KAPITAL di awal)
3. `{ ... }` - Curly braces berisi property definitions
4. `name: string;` - Property name dan tipe (dipisah dengan colon)
5. Semicolon `;` - Pemisah antar properties

**Naming Convention:**
- Gunakan **PascalCase** (huruf kapital di awal)
- Nama **generic**, bukan specific instance
- ✅ `Vehicle`, `User`, `Product` (generic)
- ❌ `Civic`, `OldCivic`, `ToyotaCivic` (terlalu specific)

**Kenapa Generic Name?**
```typescript
// ✅ GOOD - Generic interface:
interface Vehicle {
  name: string;
  year: number;
  broken: boolean;
}

// Bisa dipakai untuk banyak vehicles:
const civic: Vehicle = { name: 'Civic', year: 2000, broken: true };
const corolla: Vehicle = { name: 'Corolla', year: 2010, broken: false };
const camry: Vehicle = { name: 'Camry', year: 2015, broken: false };

// ❌ BAD - Terlalu specific:
interface Civic {
  name: string;
  year: number;
  broken: boolean;
}
// Hanya cocok untuk Civic, tidak reusable
```

### Step 2: Interface sebagai Custom Type

**Interface = New Type:**

```typescript
// Built-in types:
const str: string = 'hello';
const num: number = 42;
const bool: boolean = true;

// Custom type dengan interface:
const car: Vehicle = { name: 'Civic', year: 2000, broken: true };
//              ↑
//         Vehicle adalah custom type yang kita buat!
```

**Interface sebagai "Variable" untuk Type:**
```typescript
// Vehicle bisa dianggap sebagai "variable" yang menyimpan type definition:

const Vehicle = {
  name: string;
  year: number;
  broken: boolean;
}
// (Ini hanya analogi, bukan syntax valid)

// Jadi bisa dipakai di mana saja seperti type lainnya:
function printVehicle(vehicle: Vehicle): void { }
const myCar: Vehicle = { name: 'Camry', year: 2025, broken: false };
```

### Step 3: Menggunakan Interface di Function

**Mengganti Inline Type dengan Interface:**

**SEBELUM (Inline Type):**
```typescript
function printVehicle(vehicle: {
  name: string;
  year: number;
  broken: boolean;
}): void {
  console.log(vehicle.name);
}
```

**SESUDAH (Dengan Interface):**
```typescript
interface Vehicle {
  name: string;
  year: number;
  broken: boolean;
}

function printVehicle(vehicle: Vehicle): void {
  console.log(vehicle.name);
}
```

**Yang Terjadi:**
- Type annotation menjadi SINGKAT: `: Vehicle`
- Function signature lebih clean dan readable
- Type definition reusable di functions lain

### Step 4: TypeScript Structure Checking

**Behind the Scenes Process:**

```typescript
interface Vehicle {
  name: string;
  year: number;
  broken: boolean;
}

const oldCivic = {
  name: 'Civic',
  year: 2000,
  broken: true
};

function printVehicle(vehicle: Vehicle): void {
  console.log(vehicle.name);
}

printVehicle(oldCivic); // TypeScript check ini!
```

**TypeScript Checking Process:**
1. **Extract interface requirements:**
   - Property `name` harus `string`
   - Property `year` harus `number`
   - Property `broken` harus `boolean`

2. **Check object structure:**
   - `oldCivic.name` = 'Civic' (string) ✅
   - `oldCivic.year` = 2000 (number) ✅
   - `oldCivic.broken` = true (boolean) ✅

3. **Result:** PASS ✅
   - Semua requirements terpenuhi
   - Function call valid

**Jika ada yang tidak cocok → ERROR ❌**

### Step 5: Error Handling - Wrong Type

**Contoh Error 1: Tipe Salah**

```typescript
const oldCivic = {
  name: 'Civic',
  year: 2000,
  broken: 1  // ❌ number, bukan boolean!
};

printVehicle(oldCivic);
// ❌ ERROR: Type 'number' is not assignable to type 'boolean'.
//    Property 'broken' harus boolean
```

**Penjelasan:**
- TypeScript cek tipe setiap property
- `broken` harus `boolean`, tapi dapat `number`
- Error muncul dengan pesan jelas
- Compile-time error, bukan runtime

### Step 6: Error Handling - Missing Property

**Contoh Error 2: Property Kurang**

```typescript
const oldCivic = {
  name: 'Civic',
  year: 2000
  // ❌ Missing: broken property
};

printVehicle(oldCivic);
// ❌ ERROR: Property 'broken' is missing in type
//    '{ name: string; year: number; }' but required
//    in type 'Vehicle'.
```

**Penjelasan:**
- Interface Vehicle BUTUH 3 properties
- Object hanya punya 2 properties
- Property `broken` missing
- TypeScript tolak object ini

### Step 7: Error Handling - Wrong Property Name

**Contoh Error 3: Nama Property Salah**

```typescript
const oldCivic = {
  name: 'Civic',
  year: 2000,
  isBroken: true  // ❌ 'isBroken', bukan 'broken'!
};

printVehicle(oldCivic);
// ❌ ERROR: Property 'broken' is missing but required
//    in type 'Vehicle'.
```

**Penjelasan:**
- Property name harus **EXACT match**
- `isBroken` ≠ `broken`
- Case-sensitive juga: `Broken` ≠ `broken`
- TypeScript strict tentang property names

### Step 8: Interface Reusability

**Satu Interface, Banyak Functions:**

```typescript
interface Vehicle {
  name: string;
  year: number;
  broken: boolean;
}

// Dipakai di banyak functions:
function printVehicle(vehicle: Vehicle): void {
  console.log(vehicle.name);
}

function repairVehicle(vehicle: Vehicle): void {
  vehicle.broken = false;
}

function sellVehicle(vehicle: Vehicle): void {
  console.log(`Selling ${vehicle.name}`);
}

// ✅ Satu definisi, unlimited usage
// ✅ Consistent type across functions
// ✅ Single source of truth
```

**Benefits:**
- DRY (Don't Repeat Yourself)
- Consistency terjaga
- Mudah maintain
- Single source of truth

## 4. Bedah Kode & Examples

### Contoh 1: Membuat Interface Vehicle

```typescript
// Membuat interface Vehicle:
interface Vehicle {
  name: string;      // Property: name, Type: string
  year: number;      // Property: year, Type: number
  broken: boolean;   // Property: broken, Type: boolean
}

// Object yang memenuhi interface:
const oldCivic: Vehicle = {
  name: 'Civic',
  year: 2000,
  broken: true
};

// ✅ oldCivic cocok dengan interface Vehicle
// TypeScript tidak complain
```

**Penjelasan:**
- Keyword `interface` untuk buat custom type
- PascalCase untuk nama interface
- Generic name `Vehicle` (bukan `Civic`)
- Object harus punya semua properties dengan tipe yang cocok

### Contoh 2: Menggunakan Interface di Function Parameter

```typescript
interface Vehicle {
  name: string;
  year: number;
  broken: boolean;
}

// Function dengan interface sebagai parameter type:
function printVehicle(vehicle: Vehicle): void {
  console.log(`Name: ${vehicle.name}`);
  console.log(`Year: ${vehicle.year}`);
  console.log(`Broken: ${vehicle.broken}`);
}

const oldCivic = {
  name: 'Civic',
  year: 2000,
  broken: true
};

printVehicle(oldCivic);
// ✅ Works! oldCivic memenuhi interface Vehicle

// TypeScript tahu vehicle punya name, year, broken
// Autocomplete aktif untuk vehicle properties
```

**Penjelasan:**
- Interface membuat function signature singkat
- `vehicle: Vehicle` lebih clean dari inline type
- TypeScript tahu structure vehicle
- Autocomplete dan type safety aktif

### Contoh 3: Error - Wrong Type

```typescript
interface Vehicle {
  name: string;
  year: number;
  broken: boolean;
}

const civicWrongType: Vehicle = {
  name: 'Civic',
  year: 2000,
  broken: 1  // ❌ number, bukan boolean!
};

// ❌ ERROR: Type 'number' is not assignable to type 'boolean'.

// Fix:
const civicCorrect: Vehicle = {
  name: 'Civic',
  year: 2000,
  broken: true  // ✅ boolean
};
```

**Penjelasan:**
- TypeScript cek tipe data setiap property
- Error jika tipe tidak cocok dengan interface
- Error message jelas dan spesifik
- Mencegah bug akibat tipe yang salah

### Contoh 4: Error - Missing Property

```typescript
interface Vehicle {
  name: string;
  year: number;
  broken: boolean;
}

const civicMissingProp = {
  name: 'Civic',
  year: 2000
  // ❌ Missing: broken
};

function printVehicle(vehicle: Vehicle): void {
  console.log(vehicle.name);
}

printVehicle(civicMissingProp);
// ❌ ERROR: Property 'broken' is missing but required
//    in type 'Vehicle'.

// Fix:
const civicComplete = {
  name: 'Civic',
  year: 2000,
  broken: true  // ✅ Add missing property
};
```

**Penjelasan:**
- Interface BUTUH semua properties ada
- Missing property = error
- TypeScript cek exhaustively
- Tidak bisa "partial" object

### Contoh 5: Error - Wrong Property Name

```typescript
interface Vehicle {
  name: string;
  year: number;
  broken: boolean;
}

const civicWrongName = {
  name: 'Civic',
  year: 2000,
  isBroken: true  // ❌ 'isBroken', bukan 'broken'!
};

printVehicle(civicWrongName);
// ❌ ERROR: Property 'broken' is missing but required
//    in type 'Vehicle'.

// Property name harus EXACT match:
const civicCorrectName = {
  name: 'Civic',
  year: 2000,
  broken: true  // ✅ Correct property name
};
```

**Penjelasan:**
- Property name harus persis sama
- Case-sensitive: `Broken` ≠ `broken`
- `isBroken` ≠ `broken` (different property)
- TypeScript very strict tentang names

### Contoh 6: Multiple Objects dengan Satu Interface

```typescript
interface Vehicle {
  name: string;
  year: number;
  broken: boolean;
}

// Banyak objects, satu interface:
const civic: Vehicle = {
  name: 'Civic',
  year: 2000,
  broken: true
};

const corolla: Vehicle = {
  name: 'Corolla',
  year: 2010,
  broken: false
};

const camry: Vehicle = {
  name: 'Camry',
  year: 2015,
  broken: false
};

// Semua valid! ✅
// Satu interface untuk semua vehicles
// Consistent structure across application

function printVehicle(vehicle: Vehicle): void {
  console.log(`${vehicle.name} (${vehicle.year})`);
}

printVehicle(civic);    // Works!
printVehicle(corolla);  // Works!
printVehicle(camry);    // Works!
```

**Penjelasan:**
- Satu interface bisa dipakai untuk banyak objects
- Semua objects memiliki structure yang konsisten
- Type safety terjama di seluruh application
- Easy to maintain dan extend

---

**Ringkasan Penting:**
- ✅ **Interface Syntax:** `interface Name { prop: type; }`
- ✅ **Naming:** PascalCase, generic name (Vehicle, User, Product)
- ✅ **Custom Type:** Interface membuat new type di TypeScript
- ✅ **Type Checking:** TypeScript otomatis cek structure matching
- ✅ **Reusable:** Satu interface dipakai di banyak places
- ❌ **Error Conditions:** Wrong type, missing property, wrong name

**Quick Reference:**
```typescript
// BASIC SYNTAX:
interface InterfaceName {
  propertyName: propertyType;
}

// EXAMPLE:
interface Vehicle {
  name: string;
  year: number;
  broken: boolean;
}

// USAGE:
const car: Vehicle = { name: 'Civic', year: 2000, broken: true };

function printVehicle(vehicle: Vehicle): void {
  console.log(vehicle.name);
}
```

**Coming Up Next:**
- Interface dengan optional properties
- Interface dengan readonly properties
- Interface methods
- Interface extension (inheritance)
- Multiple interfaces
- Real-world examples
