# Implementasi User Class: Constructor dan Get Method

## 1. Inti Pembahasan (TL;DR)

Kita mulai **coding** User class yang sebenarnya! Dibuat folder `src/models/` dan file `User.ts`. Di dalamnya, kita buat interface `UserProps` untuk type definition yang clean, lalu implementasi constructor dengan parameter `private data: UserProps` dan method `get(propName: string)` yang mengembalikan `string | number`. Setelah selesai, kita test kode di browser dengan membuat instance User dan mengambil data-nya.

## 2. Visualisasi Konsep (Project Structure)

### Project File Structure

```
src/
├── index.ts                    ← Entry point untuk testing
└── models/                     ← Folder baru untuk semua model classes
    └── User.ts                 ← File User class yang baru dibuat
        ├── Interface UserProps
        ├── Class User
        │   ├── Constructor
        │   └── Method get()
```

### User Class Implementation Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                  IMPLEMENTATION FLOW                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  STEP 1: Create Interface UserProps                             │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  interface UserProps {                                   │   │
│  │    name: string;                                         │   │
│  │    age: number;                                          │   │
│  │  }                                                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 2: Define Constructor                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  constructor(private data: UserProps) { }                │   │
│  │                                                          │   │
│  │  ✅ private modifier = auto create property              │   │
│  │  ✅ UserProps type = clean type annotation               │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 3: Implement get Method                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  get(propName: string): string | number {               │   │
│  │    return this.data[propName];                          │   │
│  │  }                                                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 4: Test in index.ts                                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  const user = new User({ name: 'My Name', age: 20 });   │   │
│  │  console.log(user.get('name'));  // "My Name"           │   │
│  │  console.log(user.get('age'));   // 20                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Type Annotation: Inline vs Interface

| Approach | Code | Kelebihan | Kekurangan |
|----------|------|-----------|------------|
| **Inline** | `constructor(private data: { name: string; age: number; })` | Singkat untuk simple cases | Line makin panjang saat properties bertambah |
| **Interface** | `constructor(private data: UserProps)` | Reusable, clean, mudah maintain | Butuh definisi interface terpisah |

### Constructor Parameter Shorthand

```
┌─────────────────────────────────────────────────────────────────┐
│        CONSTRUCTOR PARAMETER MODIFIER MAGIC                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ❌ TANPA Shorthand (Verbose)                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  class User {                                            │   │
│  │    private data: UserProps;                              │   │
│  │                                                          │   │
│  │    constructor(data: UserProps) {                        │   │
│  │      this.data = data;  ← Manual assignment              │   │
│  │    }                                                     │   │
│  │  }                                                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ✅ DENGAN Shorthand (Clean)                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  class User {                                            │   │
│  │    constructor(private data: UserProps) { }              │   │
│  │    ↑                                                      │   │
│  │    │─ private modifier = otomatis buat property          │   │
│  │    │─ otomatis assign parameter ke property              │   │
│  │    │─ TANPA perlu "this.data = data"                     │   │
│  │  }                                                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### 📁 **Langkah 1: Buat Folder dan File**

Instruktur mulai dengan setup struktur folder:

```bash
# Di dalam src/
mkdir models

# File baru untuk User class
# src/models/User.ts
```

**Kenapa folder `models/`?**
- Akan menampung SEMUA model classes
- Tempat untuk classes yang represent data
- Terorganisir untuk scaling (nanti ada BlogPost, Comment, dll)

### 📝 **Langkah 2: Buat Interface UserProps**

Instruktur membuat interface di bagian atas file:

```typescript
// src/models/User.ts

export class User {
  // ... implementation
}

// Interface dibuat di atas
interface UserProps {
  name: string;
  age: number;
}
```

**Kenapa butuh interface?**
- Type annotation untuk object literal yang panjang
- Reusable di seluruh aplikasi
- Lebih clean daripada inline type

**Perbandingan:**

```typescript
// ❌ INLINE (buruk untuk scalability)
constructor(private data: { name: string; age: number; }) { }

// ✅ DENGAN INTERFACE (clean dan reusable)
interface UserProps {
  name: string;
  age: number;
}

constructor(private data: UserProps) { }
```

**Instruktur menekankan:**
- Jika properties bertambah, inline annotation akan makin panjang
- Interface lebih maintainable
- Interface bisa digunakan di tempat lain

### 🏗️ **Langkah 3: Implement Constructor**

Constructor dibuat dengan parameter modifier shorthand:

```typescript
export class User {
  constructor(private data: UserProps) {}
}
```

**Breakdown:**
- `private data` - parameter dengan access modifier
- `: UserProps` - type annotation menggunakan interface
- `{ }` - empty body (tidak perlu code tambahan!)

**Magic TypeScript Feature:**
```typescript
// Ini:
constructor(private data: UserProps) {}

// Setara dengan ini:
class User {
  private data: UserProps;

  constructor(data: UserProps) {
    this.data = data;
  }
}
```

### 📥 **Langkah 4: Implement Method get()**

Method get ditambahkan untuk retrieve data:

```typescript
export class User {
  constructor(private data: UserProps) {}

  get(propName: string): string | number {
    return this.data[propName];
  }
}
```

**Signature Analysis:**
- Parameter `propName: string` - nama property yang ingin diambil
- Return type `string | number` - union type karena bisa return string ATAU number
- Body `return this.data[propName]` - lookup property di data object

**Union Type Syntax:**
```typescript
// Union type dengan parentheses
: (string | number)

// Bisa juga tanpa parentheses
: string | number
```

**Instruktur mengingatkan:**
- Union type ini bukan long-term solution
- Akan diimprove nanti
- Untuk sekarang, cukup understand konsepnya

### 🧪 **Langkah 5: Test di index.ts**

Instruktur test kode yang baru dibuat:

```typescript
// src/index.ts

import { User } from './models/User';

// Create instance
const user = new User({
  name: 'My Name',
  age: 20
});

// Test get method
console.log(user.get('name'));  // "My Name"
console.log(user.get('age'));   // 20
```

**Testing Steps:**
1. Import User class
2. Create instance dengan initial data
3. Call `get('name')` dan log hasilnya
4. Call `get('age')` dan log hasilnya

**Hasil di Browser Console:**
```
My Name
20
```

✅ **Berhasil!** Kode bekerja sesuai ekspektasi.

## 4. Bedah Kode & Implementation

### Complete User.ts File

```typescript
// src/models/User.ts

// Interface untuk type definition
interface UserProps {
  name: string;
  age: number;
}

// User class dengan constructor dan get method
export class User {
  constructor(private data: UserProps) {}

  get(propName: string): string | number {
    return this.data[propName];
  }
}
```

### Complete index.ts File

```typescript
// src/index.ts

import { User } from './models/User';

const user = new User({
  name: 'My Name',
  age: 20
});

console.log(user.get('name'));
console.log(user.get('age'));
```

### Type Safety Analysis

```typescript
// ✅ Type-safe instantiation
const user = new User({
  name: 'John',
  age: 25,
  // height: 180  ← Error: Property 'height' not in UserProps
});

// ✅ Type-safe get calls
const name = user.get('name');  // Type: string | number
const age = user.get('age');    // Type: string | number

// ⚠️ Union type limitation
// TypeScript tidak tahu bahwa get('name') pasti string
// Karena return type adalah string | number
```

### Property Access Mechanism

```typescript
// Di dalam method get():
return this.data[propName];
//         │       │
//         │       └─ Dynamic property lookup dengan bracket notation
//         └── Access private data property (valid karena di dalam class)

// Equivalent to:
const propName = 'name';
return this.data[propName];  // this.data['name']
```

### Why Private Data?

Instruktur menyebutkan:
> "We don't want other developers reaching in directly to our class and modifying data"

```typescript
// ❌ TIDAK BOLEH - Data adalah private
const user = new User({ name: 'John', age: 25 });
user.data = { name: 'Hacked', age: 999 };  // ERROR!

// ✅ BOLEH - Lewat method
user.get('name');  // Controlled access
```

**Good Reason untuk ini:**
- Akan dijelaskan nanti saat functionality bertambah
- Berhubungan dengan change notification
- Berhubungan dengan fitur lain yang akan datang

---

## 📋 Summary: Implementation Progress

1. ✅ **Project Structure:**
   - Created `src/models/` folder
   - Created `src/models/User.ts` file

2. ✅ **Interface UserProps:**
   - Clean type definition
   - Reusable dan maintainable

3. ✅ **Constructor:**
   - Parameter modifier shorthand
   - Private data property
   - Auto-assignment

4. ✅ **Get Method:**
   - Retrieve data by property name
   - Union type return
   - Bracket notation lookup

5. ✅ **Testing:**
   - Import dan create instance
   - Test get method
   - Verify di browser console

---

## 🎯 Next Steps

Kita sudah berhasil:
- Create User class
- Store data in user
- Retrieve data dengan get method

**Yang belum:**
- Update data dengan set method (next video!)

**Next Up:** Implementasi Set Method untuk mengubah data! ⚡
