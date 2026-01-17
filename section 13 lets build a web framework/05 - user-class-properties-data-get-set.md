# User Class: Properties - Data, Get, dan Set

## 1. Inti Pembahasan (TL;DR)

Kita mulai mengimplementasikan User class dengan fokus pada **data management**. User class akan memiliki satu private property bernama `data` yang menyimpan semua informasi user (name, age, dll). Untuk mengakses dan mengubah data, kita TIDAK akan menggunakan TypeScript's built-in getters/setters, melainkan methods `get()` dan `set()` kustom. Method `get(propName)` mengambil nilai property, sedangkan `set(updateObj)` mengubah data. Return type `get()` adalah `string | number` untuk sementara (akan diimprove nanti).

## 2. Visualisasi Konsep (User Class Structure)

### User Class: Data Management

```
┌─────────────────────────────────────────────────────────────────┐
│                      USER CLASS                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  PRIVATE PROPERTY                                        │   │
│  │  ┌──────────────────────────────────────────────────┐   │   │
│  │  │  data: {                                         │   │   │
│  │  │    name: string;   // misal: "John Doe"          │   │   │
│  │  │    age: number;    // misal: 25                   │   │   │
│  │  │  }                                               │   │   │
│  │  └──────────────────────────────────────────────────┘   │   │
│  │                                                          │   │
│  │  🔒 Private = TIDAK bisa diakses langsung dari luar      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  PUBLIC METHODS                                          │   │
│  │                                                          │   │
│  │  get(propName: string): string | number                 │   │
│  │  ┌──────────────────────────────────────────────────┐   │   │
│  │  │ Usage:                                           │   │   │
│  │  │   user.get('name') → "John Doe"                 │   │   │
│  │  │   user.get('age')  → 25                         │   │   │
│  │  └──────────────────────────────────────────────────┘   │   │
│  │                                                          │   │
│  │  set(update: object): void                               │   │
│  │  ┌──────────────────────────────────────────────────┐   │   │
│  │  │ Usage:                                           │   │   │
│  │  │   user.set({ name: 'Jane' })                     │   │   │
│  │  │   user.set({ age: 30 })                          │   │   │
│  │  └──────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Access Flow: Encapsulation Pattern

```
┌─────────────────────────────────────────────────────────────────┐
│                   ENCAPSULATION PATTERN                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Developer Code                                                  │
│       │                                                          │
│       │  ❌ user.data.name = "New Name"  ← TIDAK BOLEH!        │
│       │     (data adalah PRIVATE)                               │
│       │                                                          │
│       │  ✅ user.get('name')  ← BOLEH (public method)           │
│       │                                                          │
│       │  ✅ user.set({ name: "New Name" })  ← BOLEH            │
│       │                                                          │
│       ▼                                                          │
│  ┌─────────────────────┐                                        │
│  │   User Class        │                                        │
│  ├─────────────────────┤                                        │
│  │  private data       │ ← Terlindungi dari akses langsung      │
│  │  public get()       │ ← Controlled access                   │
│  │  public set()       │ ← Controlled modification              │
│  └─────────────────────┘                                        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Get vs Set Usage Comparison

| Operation | Method | Input | Output | Example |
|-----------|--------|-------|--------|---------|
| **Retrieve Data** | `get()` | Property name (string) | Value (string \| number) | `user.get('name')` → "John" |
| **Update Data** | `set()` | Update object (object) | void | `user.set({ age: 30 })` |

### Data Object Structure

```typescript
// Internal structure (inside User class)
private data: {
  name: string;   // User's name
  age: number;    // User's age
  // Bisa ditambah properties lain di masa depan
}

// External access (via methods)
user.get('name')  // → string
user.get('age')   // → number
```

## 3. Penjelasan Detail (Step-by-Step)

### 🔒 **Property 1: `data` (Private)**

Instruktur memperkenalkan property pertama dari User class:

```typescript
class User {
  private data: {
    name: string;
    age: number;
  };
}
```

**Apa itu `data`?**
- Object yang menyimpan SEMUA properties yang describe a user
- Contoh properties: name, age, dll
- Central storage untuk semua data user

**Kenapa PRIVATE?**
- Modifier `private` berarti property TIDAK bisa diakses dari luar class
- Mencegah developer melakukan:
  ```typescript
  // ❌ TIDAK BOLEH - data adalah private
  user.data.name = "New Name";
  ```
- Tujuan: Mencegah "messing around with its data manually"
- Developer harus menggunakan methods yang disediakan, bukan direct access

### 📥 **Method 2: `get()` (Retrieve Data)**

Untuk mengambil data, kita gunakan method `get()`:

```typescript
get(propName: string): string | number {
  // Implementation akan di video selanjutnya
}
```

**Signature Method:**
- Parameter: `propName` (string) - nama property yang ingin diambil
- Return type: `string | number` - bisa mengembalikan string ATAU number

**Usage Examples:**
```typescript
const user = new User({ name: 'John', age: 25 });

// Mengambil name
const name = user.get('name');
// Returns: "John" (string)

// Mengambil age
const age = user.get('age');
// Returns: 25 (number)
```

**Kenapa return type `string | number`?**
- Karena `get` bisa mengembalikan tipe yang berbeda
- `name` adalah string
- `age` adalah number
- Instruktur mengakui ini **bukan long-term solution**
- Akan ada diskusi lebih lanjut tentang cara improve return type ini

### 📤 **Method 3: `set()` (Update Data)**

Untuk mengubah data, kita gunakan method `set()`:

```typescript
set(update: object): void {
  // Implementation akan di video selanjutnya
}
```

**Signature Method:**
- Parameter: `update` (object) - object yang describe update yang ingin dilakukan
- Return type: `void` - tidak mengembalikan nilai

**Usage Examples:**
```typescript
const user = new User({ name: 'John', age: 25 });

// Update name
user.set({ name: 'My New Name' });
// name sekarang: "My New Name"

// Update age
user.set({ age: 30 });
// age sekarang: 30
```

**Pattern Update Object:**
```typescript
// Format umum:
user.set({
  propertyName: newValue
});

// Contoh konkret:
user.set({ name: 'Jane' });
user.set({ age: 26 });
```

### 🚫 **Kenapa TIDAK Pakai Getters/Setters Bawaan TypeScript?**

Instruktur secara eksplisit menyebutkan:
> "We are not going to use TypeScript's built-in getters and setters"

**Alasan:**
- Ada "very good reason" untuk ini
- Akan dibahas "later on through the implementation"
- Untuk sekarang: cukup understand bahwa kita menggunakan custom methods

**Perbedaan:**
```typescript
// ❌ BUKAN ini (TypeScript built-in)
class User {
  get name(): string { ... }
  set name(value: string) { ... }
}

// ✅ TAPI ini (Custom methods)
class User {
  get(propName: string): string | number { ... }
  set(update: object): void { ... }
}
```

### 🎯 **Tiga Fokus Implementasi Pertama**

Instruktur merangkum goals untuk tahap ini:

1. ✅ **Create User Instance**
   - Bisa membuat instance dari User class

2. ✅ **Store Data**
   - User memiliki data terikat pada dirinya

3. ✅ **Get Data**
   - Bisa mengambil pieces of data yang berbeda

4. ✅ **Change Data**
   - Bisa mengubah data seiring waktu

**Ini adalah fondasi** sebelum kita tambahkan:
- Change notification (function 2)
- Data persistence (function 3)

## 4. Bedah Kode & Type Annotations

### User Class Structure (Skeleton)

```typescript
class User {
  // PRIVATE PROPERTY - Central data storage
  private data: {
    name: string;
    age: number;
  };

  constructor(data: { name: string; age: number }) {
    // Implementation di video selanjutnya
  }

  // PUBLIC METHOD - Retrieve data
  get(propName: string): string | number {
    // Implementation di video selanjutnya
    // propName: 'name' → returns string
    // propName: 'age'  → returns number
  }

  // PUBLIC METHOD - Update data
  set(update: object): void {
    // Implementation di video selanjutnya
    // update: { name: 'New Name' }
    // update: { age: 30 }
  }
}
```

### Return Type `string | number`

```typescript
// Union type return
get(propName: string): string | number {
  // Bisa return string ATAU number
  // Tergantung propertyName yang diminta
}

// Usage:
const name: string = user.get('name');  // ✅ string
const age: number = user.get('age');    // ✅ number

// ⚠️ Problem dengan union type:
const value = user.get('name');
// TypeScript tahu ini string | number
// Tidak langsung tahu ini string
```

**Future Improvement Preview:**
Instruktur menyebutkan akan ada "long discussion" tentang:
- Cara improve return type ini
- Bagaimana membuatnya lebih type-safe
- Solusi jangka panjang yang lebih baik

### Usage Pattern Examples

```typescript
// 1. Create user instance
const user = new User({
  name: 'John Doe',
  age: 25
});

// 2. Get data - Retrieve name
const userName = user.get('name');
console.log(userName);  // Output: "John Doe"

// 3. Get data - Retrieve age
const userAge = user.get('age');
console.log(userAge);   // Output: 25

// 4. Set data - Update name
user.set({ name: 'Jane Doe' });
console.log(user.get('name'));  // Output: "Jane Doe"

// 5. Set data - Update age
user.set({ age: 30 });
console.log(user.get('age'));   // Output: 30

// 6. Error case - Tidak bisa akses langsung
// user.data.name = 'Hack';  ❌ ERROR: data is private!
```

### Encapsulation Benefit

```typescript
// ❌ TANPA Encapsulation (TIDAK aman)
class User {
  public data: { name: string; age: number; };
}

const user = new User();
user.data.name = "Any Value";  // Bisa dimodifikasi sembarangan
user.data.age = -100;          // Tidak ada validasi!

// ✅ DENGAN Encapsulation (AMAN)
class User {
  private data: { name: string; age: number; };

  get(propName: string): string | number {
    // Bisa tambahkan logic di sini
    // Bisa validate request
  }

  set(update: object): void {
    // Bisa tambahkan validation
    // Bisa trigger events saat data berubah
  }
}

const user = new User();
user.set({ name: 'Valid Name' });  // Controlled access
```

---

## 📋 Summary: Key Points

1. **Private Data Property:**
   - `private data` menyimpan semua user info
   - Tidak bisa diakses langsung dari luar class
   - Mencegah manual manipulation

2. **Get Method:**
   - `get(propName: string): string | number`
   - Mengambil value dari property tertentu
   - Return type union (akan diimprove nanti)

3. **Set Method:**
   - `set(update: object): void`
   - Mengupdate data dengan object
   - Pattern: `user.set({ propertyName: newValue })`

4. **Custom vs Built-in:**
   - TIDAK gunakan TypeScript's built-in getters/setters
   - Gunakan custom methods `get()` dan `set()`
   - Alasan akan dijelaskan nanti

5. **First Implementation Goals:**
   - Create user instance
   - Store data in user
   - Get pieces of data
   - Change data over time

---

## 🎯 Next Steps

Kita sudah memahami struktur data management untuk User class. Selanjutnya:
- Implement constructor untuk initialize data
- Implement method `get()`
- Implement method `set()`
- Test functionality dengan real code

**Next Up:** Implementasi User Class - Coding Time! ⚡
