# Error Object.assign dengan Generic Type - Constraint `extends object`

## 1. Inti Pembahasan (TL;DR)

Error ini muncul saat menggunakan `Object.assign()` dengan generic type `T` yang tidak memiliki constraint. TypeScript memberikan error: **"No overload matches this call"** karena `T` bisa berupa **primitive type** (seperti `number`, `string`, `boolean`) yang tidak bisa menjadi target `Object.assign()`. Solusinya adalah menambahkan constraint `extends object` pada generic type parameter, sehingga `T` hanya bisa berupa **object types**, bukan primitives.

---

## 2. Visualisasi Konsep (Masalah Object.assign)

### Masalah: Generic Type Tanpa Constraint

```
┌─────────────────────────────────────────────────────────────────┐
│        MASALAH: OBJECT.ASSIGN DENGAN GENERIC TYPE TANPA CONSTRAINT   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  CODE YANG MENIMBULKAN ERROR:                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  export class Attributes<T> {  ← T tanpa constraint    │   │
│  │    constructor(private data: T) {}                     │   │
│  │                                                          │   │
│  │    set(update: T): void {                              │   │
│  │      Object.assign(this.data, update);  ❌ ERROR!      │   │
│  │      //           ^^^^^^^^ Argument of type 'T'        │   │
│  │      //           is not assignable to parameter        │   │
│  │    }                                                    │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ERROR MESSAGE:                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  No overload matches this call.                         │   │
│  │                                                          │   │
│  │  Overload 1 of 4:                                        │   │
│  │  '(target: {}, source: T): {} & T'                      │   │
│  │  Error: Argument of type 'T' is not assignable to       │   │
│  │         parameter of type '{}'                           │   │
│  │                                                          │   │
│  │  Overload 2 of 4:                                        │   │
│  │  '(target: object, ...sources: any[]): any'             │   │
│  │  Error: Argument of type 'T' is not assignable to       │   │
│  │         parameter of type 'object'                       │   │
│  │                                                          │   │
│  │  TypeScript Suggestion:                                  │   │
│  │  "This type parameter might need an                     │   │
│  │   `extends {}` constraint"                              │   │
│  │  "This type parameter might need an                     │   │
│   `extends object` constraint"                             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Solusi: Tambahkan Constraint `extends object`

```
┌─────────────────────────────────────────────────────────────────┐
│              SOLUSI: CONSTRAINT EXTENDS OBJECT                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  SEBELUM (Error):                                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  export class Attributes<T> {  ← Bisa type APA SAJA     │   │
│  │    set(update: T): void {                              │   │
│  │      Object.assign(this.data, update);  ❌ ERROR        │   │
│  │    }                                                    │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  SESUDAH (Fixed):                                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  export class Attributes<T extends object> {            │   │
│  │  //                        ^^^^^^^^^^ CONSTRAINT         │   │
│  │                                                          │   │
│  │    set(update: T): void {                              │   │
│  │      Object.assign(this.data, update);  ✅ SUCCESS!    │   │
│  │    }                                                    │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  APA YANG BERUBAH?                                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  SEBELUM: T bisa type APA SAJA                          │   │
│  │  • T = number     → Object.assign(target, number) ❌   │   │
│  │  • T = string     → Object.assign(target, string) ❌   │   │
│  │  • T = boolean    → Object.assign(target, boolean) ❌  │   │
│  │  • T = object     → Object.assign(target, object) ✅   │   │
│  │                                                          │   │
│  │  SESUDAH: T hanya bisa object types                    │   │
│  │  • T = { id: number } → Object.assign ✅              │   │
│  │  • T = UserProps      → Object.assign ✅              │   │
│  │  • T = number         → COMPILE ERROR! ❌             │   │
│  │  • T = string         → COMPILE ERROR! ❌             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Object.assign Signature dan Constraint

```
┌─────────────────────────────────────────────────────────────────┐
│           OBJECT.ASSIGN SIGNATURE DAN CONSTRAINT                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  OBJECT.ASSIGN SIGNATURES:                                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  // Overload 1: Untuk object types                     │   │
│  │  Object.assign(target: {}, source: T): {} & T           │   │
│  │  //                      ^^^^ Harus object              │   │
│  │                                                          │   │
│  │  // Overload 2: Untuk object types (multiple sources)  │   │
│  │  Object.assign(target: object, ...sources: any[]): any  │   │
│  │  //                ^^^^^^ Harus object                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  KENAPA T BUTUH CONSTRAINT?                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Tanpa extends object:                                  │   │
│  │  class Attributes<T> {                                  │   │
│  │    T bisa number, string, boolean, null, undefined     │   │
│  │    → Tidak aman untuk Object.assign                    │   │
│  │  }                                                      │   │
│  │                                                          │   │
│  │  Dengan extends object:                                 │   │
│  │  class Attributes<T extends object> {                   │   │
│  │    T HANYA bisa object types                            │   │
│  │    → Aman untuk Object.assign                          │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  OBJECT TYPES vs PRIMITIVE TYPES:                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ✅ OBJECT TYPES (bisa untuk Object.assign):            │   │
│  │  • { id: number }                                      │   │
│  │  • { name: string, age: number }                        │   │
│  │  • interface UserProps { ... }                          │   │
│  │  • type Data = { ... }                                  │   │
│  │  • Arrays (technically objects)                         │   │
│  │  • Functions (technically objects)                      │   │
│  │                                                          │   │
│  │  ❌ PRIMITIVE TYPES (TIDAK BISA untuk Object.assign):   │   │
│  │  • number                                               │   │
│  │  • string                                               │   │
│  │  • boolean                                              │   │
│  │  • null                                                 │   │
│  │  • undefined                                            │   │
│  │  • symbol                                               │   │
│  │  • bigint                                               │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### **Masalah Utama: Generic Type Terlalu Luas**

**Masalah:**
```typescript
export class Attributes<T> {
  constructor(private data: T) {}

  set(update: T): void {
    Object.assign(this.data, update);
    //           ^^^^^^^^ ERROR!
  }
}
```

**Kenapa Error Muncul?**

TypeScript melihat bahwa `T` bisa berupa **type apa saja**, termasuk:

1. **Primitive types** yang TIDAK BISA menjadi target `Object.assign()`:
   - `T = number` → `Object.assign(target, 5)` ❌
   - `T = string` → `Object.assign(target, "hello")` ❌
   - `T = boolean` → `Object.assign(target, true)` ❌

2. **Object types** yang BISA menjadi target `Object.assign()`:
   - `T = { id: number }` → `Object.assign(target, { id: 1 })` ✅
   - `T = UserProps` → `Object.assign(target, userProps)` ✅

Karena TypeScript tidak tahu `T` adalah object type atau primitive type, TypeScript **menganggap tidak aman** dan memberikan error.

---

### **Solusi: Tambahkan Constraint `extends object`**

**Constraint membatasi `T` hanya untuk object types:**

```typescript
// SEBELUM (Error):
export class Attributes<T> {
  // T bisa type APA SAJA
}

// SESUDAH (Fixed):
export class Attributes<T extends object> {
  //                    ^^^^^^^^^^^^^ HANYA object types
}
```

**Apa yang `extends object` Lakukan?**

```typescript
<T extends object>
//    ^^^^^^^^ Constraint

// Artinya:
// "T bisa type APA SAJA, asalkan itu adalah object type"
// "T tidak boleh primitive type"
```

---

### **Type yang Diperbolehkan vs Ditolak**

**Dengan `extends object`:**

✅ **DIPERBOLEHKAN (Object Types):**
```typescript
// Interface
interface UserProps {
  id: number;
  name?: string;
}
const attr1 = new Attributes<UserProps>();  ✅

// Type alias
type Data = { id: number };
const attr2 = new Attributes<Data>();  ✅

// Object literal type
const attr3 = new Attributes<{ id: number }>();  ✅

// Array (technically object)
const attr4 = new Attributes<number[]>();  ✅

// Empty object
const attr5 = new Attributes<{}>();  ✅
```

❌ **DITOLAK (Primitive Types):**
```typescript
// Number
const attr1 = new Attributes<number>();  ❌
// Error: Type 'number' does not satisfy the constraint 'object'

// String
const attr2 = new Attributes<string>();  ❌
// Error: Type 'string' does not satisfy the constraint 'object'

// Boolean
const attr3 = new Attributes<boolean>();  ❌
// Error: Type 'boolean' does not satisfy the constraint 'object'

// Null
const attr4 = new Attributes<null>();  ❌
// Error: Type 'null' does not satisfy the constraint 'object'

// Undefined
const attr5 = new Attributes<undefined>();  ❌
// Error: Type 'undefined' does not satisfy the constraint 'object'
```

---

### **Object.assign Behavior**

**Apa itu Object.assign?**

`Object.assign()` menyalin properties dari source object ke target object:

```typescript
const target = { a: 1, b: 2 };
const source = { b: 3, c: 4 };

Object.assign(target, source);
// Result: { a: 1, b: 3, c: 4 }
//          ^^^  ^^^  ^^^  ^^^
//          target a  (b di-overwrite oleh source b)  c dari source
```

**Signature Object.assign:**

```typescript
// Signature 1:
Object.assign(target: {}, source: T): {} & T

// Signature 2 (multiple sources):
Object.assign(target: object, ...sources: any[]): any
```

**Kenapa Butuh Object Type?**

```typescript
// ❌ TIDAK BISA dengan primitive:
Object.assign(5, { a: 1 });  // Error! 5 adalah primitive
// Tidak bisa assign properties ke number

// ✅ BISA dengan object:
Object.assign({ id: 1 }, { name: 'Budi' });  // Success!
// Bisa assign properties ke object
```

---

## 4. Bedah Kode & Implementasi

### **File: Attributes.ts (Error)**

```typescript
// ❌ ERROR - T tanpa constraint
export class Attributes<T> {
  constructor(private data: T) {}

  set(update: T): void {
    Object.assign(this.data, update);
    //           ^^^^^^^^ Error!
    // Argument of type 'T' is not assignable to parameter of type 'object'
  }

  get<K extends keyof T>(key: K): T[K] {
    return this.data[key];
  }

  getAll(): T {
    return this.data;
  }
}
```

### **File: Attributes.ts (Fixed)**

```typescript
// ✅ FIXED - T dengan constraint extends object
export class Attributes<T extends object> {
  //                    ^^^^^^^^^^^^^ Constraint
  constructor(private data: T) {}

  set(update: T): void {
    Object.assign(this.data, update);
    //           ^^^^^^^^ Success!
    // TypeScript sekarang tahu this.data adalah object
    // dan update juga object
  }

  get<K extends keyof T>(key: K): T[K] {
    return this.data[key];
  }

  getAll(): T {
    return this.data;
  }
}
```

### **Perbandingan Penggunaan**

```typescript
// === TANPA CONSTRAINT (Bahaya!) ===
class Attributes<T> {
  set(update: T): void {
    Object.assign(this.data, update);
    // Bisa error runtime jika T = primitive
  }
}

// Bisa dipanggil dengan primitive (TIDAK AMAN!)
const numberAttr = new Attributes<number>();
numberAttr.set(5);  // Tidak compile error, tapi runtime error!
// Object.assign mencoba assign ke number, tidak bisa!

// === DENGAN CONSTRAINT (Aman!) ===
class Attributes<T extends object> {
  set(update: T): void {
    Object.assign(this.data, update);  // Aman!
  }
}

// Tidak bisa dipanggil dengan primitive (AMAN!)
const numberAttr = new Attributes<number>();  // ❌ Compile error!
// Type 'number' does not satisfy the constraint 'object'

// Hanya bisa dipanggil dengan object (AMAN!)
const userAttr = new Attributes<UserProps>();  // ✅ Success!
userAttr.set({ id: 1, name: 'Budi' });  // ✅ Success!
```

### **Contoh Implementasi Lengkap**

```typescript
// Interface untuk User
interface UserProps {
  id?: number;
  name?: string;
  age?: number;
}

// Attributes class dengan constraint
export class Attributes<T extends object> {
  constructor(private data: T) {}

  set(update: T): void {
    // Object.assign sekarang type-safe!
    Object.assign(this.data, update);
    // Semua properties dari update di-copy ke this.data

    // Contoh:
    // this.data = { id: 1 }
    // update = { name: 'Budi', age: 25 }
    // Result: this.data = { id: 1, name: 'Budi', age: 25 }
  }

  get<K extends keyof T>(key: K): T[K] {
    return this.data[key];
  }

  getAll(): T {
    return this.data;
  }
}

// Penggunaan
const userAttrs = new Attributes<UserProps>({ id: 1 });

// set - mengupdate data
userAttrs.set({ name: 'Budi', age: 25 });
// userAttrs.data sekarang: { id: 1, name: 'Budi', age: 25 }

// get - mengambil property spesifik
const name = userAttrs.get('name');  // Type: string | undefined
console.log(name);  // 'Budi'

// getAll - mengambil semua data
const userData = userAttrs.getAll();  // Type: UserProps
console.log(userData);  // { id: 1, name: 'Budi', age: 25 }
```

---

## 5. Referensi TypeScript (via MCP)

**Dari dokumentasi TypeScript (source: typescriptlang.org):**

`Object.assign()` mengharuskan target parameter adalah object type. Generic type tanpa constraint bisa berupa primitive type, sehingga TypeScript memberikan error untuk mencegah runtime error.

**Constraint `extends object`:**
- Memastikan `T` adalah object type
- Mencegah primitive types (`number`, `string`, `boolean`, `null`, `undefined`)
- Membuat `Object.assign()` type-safe

---

## 6. Kesimpulan & Lanjutan

**Solusi:**
```typescript
// SEBELUM:
export class Attributes<T> { }

// SESUDAH:
export class Attributes<T extends object> { }
```

**Kenapa Perlu Constraint:**
- `Object.assign()` hanya bisa menerima object type sebagai target
- Generic `T` tanpa constraint bisa berupa primitive type
- Primitive type tidak bisa menjadi target `Object.assign()`
- TypeScript memberikan error untuk mencegah runtime error

**Manfaat `extends object`:**
- ✅ Type safety untuk `Object.assign()`
- ✅ Mencegah penggunaan primitive types
- ✅ Compile-time error checking
- ✅ Lebih aman dan robust

**Catatan Penting:**
- `object` (lowercase) adalah type TypeScript untuk semua non-primitive types
- Bedakan dengan `Object` (uppercase) yang adalah global object
- Gunakan `extends object` bukan `extends {}` atau `extends Object`

---

## Ringkasan Singkat

Error ini muncul saat menggunakan `Object.assign(this.data, update)` dengan generic type `T` yang tidak memiliki constraint. TypeScript memberikan error karena `T` bisa berupa primitive type (`number`, `string`, `boolean`) yang tidak bisa menjadi target `Object.assign()`. Solusinya adalah menambahkan constraint `extends object` pada generic type parameter: `class Attributes<T extends object>`. Constraint ini memastikan bahwa `T` hanya bisa berupa object types, sehingga `Object.assign()` menjadi type-safe dan mencegah runtime error.
