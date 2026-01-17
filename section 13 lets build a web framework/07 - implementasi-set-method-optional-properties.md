# Implementasi Set Method dan Optional Properties

## 1. Inti Pembahasan (TL;DR)

Kita mengimplementasikan method `set(update: UserProps)` untuk mengubah data user. Method ini menggunakan `Object.assign()` untuk meng-copy properties dari `update` object ke `this.data`. Namun ada masalah: ketika ingin update SATU property saja, TypeScript error karena interface mengharuskan SEMUA properties ada. Solusinya: tambahkan tanda tanya `?` pada setiap property di interface untuk membuatnya **optional**. Ini juga memungkinkan pembuatan user object kosong untuk use case seperti signup form.

## 2. Visualisasi Konsep (Set Method & Optional Properties)

### Object.assign Mechanism

```
┌─────────────────────────────────────────────────────────────────┐
│              OBJECT.ASSIGN() MECHANISM                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Object.assign(target, source)                                   │
│                  │        │                                      │
│                  │        └─ Properties di-copy dari sini       │
│                  │                                               │
│                  └─ Properties di-paste ke sini                  │
│                                                                  │
│  CONCRETE EXAMPLE:                                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  BEFORE:                                                │   │
│  │  this.data = { name: 'John', age: 25 }                  │   │
│  │  update    = { name: 'Jane', age: 30 }                  │   │
│  │                                                          │   │
│  │  Object.assign(this.data, update);                       │   │
│  │                                                          │   │
│  │  AFTER:                                                 │   │
│  │  this.data = { name: 'Jane', age: 30 }                  │   │
│  │             └───────┬───────────┘                       │   │
│  │                     └─ Semua properties overwritten!    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Problem: Required vs Optional Properties

```
┌─────────────────────────────────────────────────────────────────┐
│            REQUIRED PROPERTIES (PROBLEM)                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  interface UserProps {                                           │
│    name: string;   ← WAJIB ada                                   │
│    age: number;    ← WAJIB ada                                   │
│  }                                                               │
│                                                                  │
│  ❌ user.set({ name: 'New Name' });                              │
│     ERROR: Property 'age' is missing!                            │
│                                                                  │
│  ❌ user.set({ age: 30 });                                       │
│     ERROR: Property 'name' is missing!                           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│            OPTIONAL PROPERTIES (SOLUTION)                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  interface UserProps {                                           │
│    name?: string;   ← OPSIONAL (pakai ?)                         │
│    age?: number;    ← OPSIONAL (pakai ?)                         │
│  }                                                               │
│                                                                  │
│  ✅ user.set({ name: 'New Name' });  ← Hanya update name        │
│  ✅ user.set({ age: 30 });           ← Hanya update age         │
│  ✅ user.set({ name: 'Jane', age: 30 });  ← Update keduanya     │
│  ✅ user.set({ });                    ← Update tidak ada (valid) │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Use Case: Empty User Object

```
┌─────────────────────────────────────────────────────────────────┐
│              EMPTY USER OBJECT USE CASE                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  SCENARIO: Signup Form                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  1. Create empty user model                              │   │
│  │     const user = new User({ });  ← Valid!                │   │
│  │                                                          │   │
│  │  2. User fills form                                      │   │
│  │     ┌───────────────────────┐                            │   │
│  │     │ Email: [_______]      │                            │   │
│  │     │ Pass:  [_______]      │                            │   │
│  │     └───────────────────────┘                            │   │
│  │                                                          │   │
│  │  3. Update user dengan data dari form                    │   │
│  │     user.set({                                          │   │
│  │       email: 'user@example.com',                        │   │
│  │       password: 'secret123'                             │   │
│  │     });                                                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Update Flow Comparison

| Scenario | Sebelum Optional | Sesudah Optional |
|----------|-----------------|------------------|
| Update name saja | ❌ Error | ✅ `user.set({ name: 'Jane' })` |
| Update age saja | ❌ Error | ✅ `user.set({ age: 30 })` |
| Update keduanya | ✅ Works | ✅ `user.set({ name: 'Jane', age: 30 })` |
| Update kosong | ❌ Error | ✅ `user.set({ })` (valid tapi weird) |
| Create user kosong | ❌ Error | ✅ `new User({ })` (useful!) |

## 3. Penjelasan Detail (Step-by-Step)

### 📤 **Langkah 1: Implement Method set()**

Instruktur mulai mengimplementasikan method `set()`:

```typescript
// src/models/User.ts

export class User {
  constructor(private data: UserProps) {}

  get(propName: string): string | number {
    return this.data[propName];
  }

  // Method baru
  set(update: UserProps): void {
    // Implementation
  }
}
```

**Signature:**
- Return type: `void` - tidak mengembalikan apa-apa
- Parameter: `update` - object berisi update yang ingin dilakukan
- Type: `UserProps` - menggunakan interface yang sudah ada

### 🔧 **Langkah 2: Implement Update Logic dengan Object.assign**

Instruktur menggunakan `Object.assign()` untuk update:

```typescript
set(update: UserProps): void {
  Object.assign(this.data, update);
}
```

**Penjelasan Object.assign():**
```typescript
// Syntax:
Object.assign(target, source);

// Cara kerja:
// 1. Ambil semua properties dari 'source'
// 2. Copy-paste ke 'target'
// 3. Override properties yang sudah ada

// Dalam konteks kita:
Object.assign(this.data, update);
//                 │        │
//           ──────┴────────┘
//                  │
// Copy semua properties dari 'update'
// Paste ke 'this.data'
// Override properties yang sama namanya
```

**Contoh Konkret:**
```typescript
// Sebelum update:
this.data = { name: 'John', age: 25 };

// Panggil set:
this.set({ name: 'Jane', age: 30 });

// Setelah Object.assign:
this.data = { name: 'Jane', age: 30 };
//             └───────┬───────────┘
//                     └─ Semua di-overwrite!
```

### 🧪 **Langkah 3: Test Set Method di index.ts**

Instruktur test method yang baru dibuat:

```typescript
// src/index.ts

import { User } from './models/User';

const user = new User({
  name: 'My Name',
  age: 20
});

// Update kedua properties
user.set({
  name: 'new name',
  age: 999
});

console.log(user.get('name'));  // "new name"
console.log(user.get('age'));   // 999
```

**Hasil di Browser Console:**
```
new name
999
```

✅ **Berhasil!** Data berhasil di-update.

### ⚠️ **Langkah 4: Masalah Muncul - Partial Update**

Instruktur mencoba update SATU property saja:

```typescript
// Hanya update name
user.set({ name: 'Only Name' });
```

**Hasil:** ❌ **TypeScript Error!**

**Error Message:**
```
Type '{ name: string; }' is not assignable to type 'UserProps'.
  Property 'age' is missing...
```

**Masalah:**
- Interface `UserProps` mengharuskan SEMUA properties ada
- Tapi kita sering ingin update SATU property saja
- Ini tidak fleksibel untuk penggunaan nyata

### ✅ **Langkah 5: Solusi - Optional Properties**

Instruktur mengubah interface dengan menambahkan tanda tanya `?`:

```typescript
// SEBELUM (Required)
interface UserProps {
  name: string;   ← Required
  age: number;    ← Required
}

// SESUDAH (Optional)
interface UserProps {
  name?: string;  ← Optional (perhatikan tanda ?)
  age?: number;   ← Optional (perhatikan tanda ?)
}
```

**Syntax Optional Property:**
```typescript
propertyName?: type
           ↑
           └─ Tanda tanda tanya membuat property optional
```

**Sekarang Semua Jadi Valid:**
```typescript
// ✅ Update hanya name
user.set({ name: 'Only Name' });

// ✅ Update hanya age
user.set({ age: 30 });

// ✅ Update keduanya
user.set({ name: 'Jane', age: 30 });

// ✅ Update kosong (valid tapi weird)
user.set({ });
```

### 💡 **Langkah 6: Manfaat Tambahan - Empty User Object**

Instruktur menyoroti manfaat lain dari optional properties:

```typescript
// ✅ BISA create user tanpa initial data
const user = new User({ });
```

**Use Case Nyata: Signup Form**
```typescript
// 1. Create empty user model untuk signup form
const newUser = new User({ });

// 2. User mengisi form
// (di HTML form)
// Email: user@example.com
// Password: secret123

// 3. Setelah submit, update user dengan data form
newUser.set({
  email: 'user@example.com',
  password: 'secret123'
});

// 4. Sekarang user punya data!
console.log(newUser.get('email'));     // "user@example.com"
console.log(newUser.get('password'));  // "secret123"
```

**Kenapa Useful?**
- Kadang kita butuh create object dulu, isi data nanti
- Contoh: Form signup, profile setup, dll
- Lebih flexible daripada require semua properties dari awal

### ⚠️ **Langkah 7: Catatan tentang Update Kosong**

Instruktur mengakui:
> "It's actually kind of weird behavior, but it's not strictly forbidden"

**Update Kosong:**
```typescript
user.set({ });  ← Valid tapi tidak melakukan apa-apa
```

**Instruktur berkata:**
- Weird tapi tidak break anything
- Tidak ada masalah teknis
- Mungkin bukan best practice, tapi tidak dilarang

## 4. Bedah Kode & Type System

### Complete User.ts (Updated)

```typescript
// src/models/User.ts

// Interface dengan OPTIONAL properties
interface UserProps {
  name?: string;  // ← Perhatikan tanda ?
  age?: number;   // ← Perhatikan tanda ?
}

export class User {
  constructor(private data: UserProps) {}

  get(propName: string): string | number | undefined {
    return this.data[propName];
  }

  set(update: UserProps): void {
    Object.assign(this.data, update);
  }
}
```

**Perhatikan Perubahan Return Type:**
```typescript
// SEBELUM (required)
get(propName: string): string | number

// SESUDAH (optional)
get(propName: string): string | number | undefined
//                                         └── Tambah undefined!
```

**Kenapa undefined?**
- Karena properties sekarang optional
- `user.get('name')` bisa mengembalikan `undefined` jika name belum di-set

### Optional Property Syntax Deep Dive

```typescript
interface UserProps {
  name?: string;
  age?: number;
}

// Equivalent to:
interface UserProps {
  name?: string | undefined;  // Bisa string ATAU undefined
  age?: number | undefined;   // Bisa number ATAU undefined
}

// Usage:
const props1: UserProps = { name: 'John' };        // ✅ age omitted
const props2: UserProps = { age: 25 };            // ✅ name omitted
const props3: UserProps = { };                    // ✅ both omitted
const props4: UserProps = { name: 'John', age: 25 }; // ✅ both provided
```

### Object.assign() Deep Dive

```typescript
// Syntax:
Object.assign(target, ...sources);

// Simple example:
const target = { a: 1, b: 2 };
const source = { b: 3, c: 4 };

Object.assign(target, source);
// Result: { a: 1, b: 3, c: 4 }
//                  └─ b di-overwrite oleh source!

// Dalam User class:
this.data = { name: 'John', age: 25 };
const update = { name: 'Jane' };

Object.assign(this.data, update);
// Result: { name: 'Jane', age: 25 }
//                  └─ hanya name di-overwrite
//                     age tetap 25
```

### Complete Test Code

```typescript
// src/index.ts

import { User } from './models/User';

console.log('=== Test 1: Create & Update ===');
const user = new User({
  name: 'My Name',
  age: 20
});
console.log('Initial:', user.get('name'), user.get('age'));

user.set({
  name: 'new name',
  age: 999
});
console.log('After update:', user.get('name'), user.get('age'));

console.log('\n=== Test 2: Partial Update ===');
user.set({ name: 'Only Name Updated' });
console.log('After name update:', user.get('name'), user.get('age'));

user.set({ age: 888 });
console.log('After age update:', user.get('name'), user.get('age'));

console.log('\n=== Test 3: Empty User ===');
const emptyUser = new User({ });
console.log('Empty user:', emptyUser.get('name'), emptyUser.get('age'));

emptyUser.set({
  name: 'Filled Later',
  age: 100
});
console.log('After fill:', emptyUser.get('name'), emptyUser.get('age'));
```

**Expected Output:**
```
=== Test 1: Create & Update ===
Initial: My Name 20
After update: new name 999

=== Test 2: Partial Update ===
After name update: Only Name Updated 999
After age update: Only Name Updated 888

=== Test 3: Empty User ===
Empty user: undefined undefined
After fill: Filled Later 100
```

---

## 📋 Summary: Key Changes

1. ✅ **Set Method Implemented:**
   - Menggunakan `Object.assign(this.data, update)`
   - Override semua properties yang sama

2. ✅ **Optional Properties:**
   - Tambahkan `?` setelah nama property
   - Membuat properties menjadi optional
   - Lebih flexible untuk partial update

3. ✅ **Empty User Object:**
   - Bisa create user tanpa initial data
   - Useful untuk use case seperti signup form

4. ✅ **Return Type Update:**
   - `get()` sekarang return `string | number | undefined`
   - Karena properties bisa undefined

---

## 🎯 Current Implementation Status

✅ **Function 1: Data Management - COMPLETE**
- Store data ✅
- Retrieve data (get) ✅
- Update data (set) ✅
- Optional properties ✅

**Next Up:** Function 2 - Change Notification! ⚡
