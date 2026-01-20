# Dasar-dasar Reflect Metadata

## 1. Inti Pembahasan (TL;DR)

Di video ini, instruktur menunjukkan cara menggunakan **reflect-metadata API** secara praktis. Kita belajar cara:
- Menginstall package `reflect-metadata`
- Menggunakan `Reflect.defineMetadata()` untuk menyimpan informasi tersembunyi
- Menggunakan `Reflect.getMetadata()` untuk mengambil informasi tersebut
- Metadata bisa diattach ke object atau property secara terpisah

---

## 2. Visualisasi Konsep (Metadata Structure)

### 🎯 Metadata sebagai "Hidden Property"

```
┌─────────────────────────────────────────────────────────────────────┐
│                  METADATA VS REGULAR PROPERTY                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  REGULAR OBJECT (Visible)                                           │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  const plane = {                                             │   │
│  │    color: 'red'  ← Visible property                          │   │
│  │  }                                                            │   │
│  │                                                                │   │
│  │  console.log(plane);  // { color: 'red' }                    │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  OBJECT WITH METADATA (Hidden)                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  const plane = { color: 'red' }                              │   │
│  │                                                                │   │
│  │  Reflect.defineMetadata('note', 'hi there', plane);          │   │
│  │                                                                │   │
│  │  Metadata structure (INVISIBLE):                             │   │
│  │  ┌────────────────────────────────────────────────────────┐  │   │
│  │  │ plane (object)                                          │  │   │
│  │  │   ├── color: 'red'        ← Visible property            │  │   │
│  │  │   └── [metadata]:        ← HIDDEN!                       │  │   │
│  │  │        └── note: 'hi there'  ← Metadata value           │  │   │
│  │  └────────────────────────────────────────────────────────┘  │   │
│  │                                                                │   │
│  │  console.log(plane);           // { color: 'red' }           │   │
│  │  console.log(plane.note);       // undefined!                │   │
│  │  Reflect.getMetadata('note', plane); // 'hi there' ✅       │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 📦 Metadata Storage Visualization

```
┌─────────────────────────────────────────────────────────────────────┐
│              HOW METADATA IS STORED (Conceptual)                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Scenario 1: Metadata on Object                                     │
│  ─────────────────────────────────────────────────────────────────  │
│                                                                      │
│  const plane = { color: 'red' };                                    │
│                                                                      │
│  Reflect.defineMetadata('note', 'hi there', plane);                 │
│  Reflect.defineMetadata('height', 10, plane);                       │
│                                                                      │
│  Internal Structure:                                                │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  plane object                                               │   │
│  │  ├── color: 'red' (visible)                                │   │
│  │  └── [Metadata Store] (invisible)                          │   │
│  │      ├── note: 'hi there'                                  │   │
│  │      └── height: 10                                         │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  Scenario 2: Metadata on Property                                   │
│  ─────────────────────────────────────────────────────────────────  │
│                                                                      │
│  Reflect.defineMetadata('note', 'color info', plane, 'color');     │
│                                                                      │
│  Internal Structure:                                                │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  plane object                                               │   │
│  │  └── color: 'red' (visible)                                │   │
│  │      └── [Metadata Store] (invisible)                      │   │
│  │          └── note: 'color info'                            │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  💡 KEY INSIGHT:                                                    │
│     Metadata TIDAK pernah muncul di console.log atau debugger!      │
│     Hanya bisa diakses lewat Reflect.getMetadata()                 │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 🔍 Analogy: Metadata seperti __proto__

```
┌─────────────────────────────────────────────────────────────────────┐
│                  METADATA VS PROTOTYPE                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Prototype Chain (Visible di debugger):                             │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  const obj = {};                                             │   │
│  │  console.log(obj.__proto__);  // Object.prototype            │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  Metadata (Completely invisible):                                   │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  const obj = {};                                             │   │
│  │  Reflect.defineMetadata('key', 'value', obj);               │   │
│  │  console.log(obj.metadata);  // undefined!                  │   │
│  │  console.log(obj.__proto__.metadata); // undefined!         │   │
│  │  Reflect.getMetadata('key', obj); // 'value' ✅            │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  Perbedaan:                                                         │
│  • __proto__: Visible di browser debugger                          │
│  • Metadata: Totally invisible, hanya via Reflect API             │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 🔧 **Setup Awal**

#### 1️⃣ **Install reflect-metadata**

```bash
# Generate package.json (jika belum ada)
npm init -y

# Install reflect-metadata package
npm install reflect-metadata
```

#### 2️⃣ **Configure tsconfig.json**

Pastikan options ini aktif:

```json
{
  "compilerOptions": {
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
```

#### 3️⃣ **Import di File TypeScript**

```typescript
// metadata.ts
import 'reflect-metadata';

// Import ini menambahkan 'Reflect' ke global scope
// Tidak perlu assign ke variable!
```

### 📝 **Reflected API Methods**

Setelah import, kita punya akses ke:

```typescript
import 'reflect-metadata';

// Reflect sekarang available di global scope
Reflect.defineMetadata();  // Simpan metadata
Reflect.getMetadata();     // Ambil metadata
Reflect.hasMetadata();     // Cek metadata ada
Reflect.deleteMetadata();  // Hapus metadata
// ... dan banyak lagi
```

### 🎯 **Contoh 1: Metadata pada Object**

#### Define Metadata

```typescript
import 'reflect-metadata';

// Buat object sederhana
const plane = {
  color: 'red'
};

// Attach metadata ke object plane
// Reflect.defineMetadata(key, value, target)
Reflect.defineMetadata('note', 'hi there', plane);

// Metadata TIDAK akan muncul di console.log
console.log(plane);
// Output: { color: 'red' }
// Tidak ada 'note' atau 'hi there'!
```

#### Get Metadata

```typescript
// Retrieve metadata
// Reflect.getMetadata(key, target)
const note = Reflect.getMetadata('note', plane);

console.log(note);
// Output: 'hi there'
```

#### Multiple Metadata Properties

```typescript
// Attach multiple metadata ke object yang sama
Reflect.defineMetadata('note', 'hi there', plane);
Reflect.defineMetadata('height', 10, plane);
Reflect.defineMetadata('speed', 500, plane);

// Retrieve masing-masing
const note = Reflect.getMetadata('note', plane);
const height = Reflect.getMetadata('height', plane);
const speed = Reflect.getMetadata('speed', plane);

console.log(note);   // 'hi there'
console.log(height); // 10
console.log(speed);  // 500

// Object plane tetap bersih!
console.log(plane);
// Output: { color: 'red' }
// Metadata tetap invisible!
```

### 🎯 **Contoh 2: Metadata pada Property**

```typescript
import 'reflect-metadata';

const plane = {
  color: 'red'
};

// Attach metadata ke PROPERTY 'color'
// Reflect.defineMetadata(key, value, target, propertyKey)
Reflect.defineMetadata('note', 'color info', plane, 'color');

// Retrieve metadata dari property 'color'
const note = Reflect.getMetadata('note', plane, 'color');

console.log(note);
// Output: 'color info'

// Property color tetap bernilai 'red'
console.log(plane.color);
// Output: 'red'
```

### 🔍 **Perbedaan: Object vs Property Metadata**

```typescript
import 'reflect-metadata';

const plane = {
  color: 'red'
};

// Metadata pada OBJECT
Reflect.defineMetadata('objNote', 'object level', plane);

// Metadata pada PROPERTY 'color'
Reflect.defineMetadata('propNote', 'property level', plane, 'color');

// Retrieve
const objNote = Reflect.getMetadata('objNote', plane);
const propNote = Reflect.getMetadata('propNote', plane, 'color');

console.log(objNote);   // 'object level'
console.log(propNote);  // 'property level'

// Property metadata tidak conflict dengan object metadata!
// Mereka disimpan terpisah
```

---

## 4. Bedah Kode & Testing

### 📝 **Complete Code dari Video**

```typescript
// metadata.ts

// Step 1: Import reflect-metadata (REQUIRED!)
import 'reflect-metadata';

// Step 2: Buat object sederhana
const plane = {
  color: 'red'
};

// Step 3: Attach metadata ke object
Reflect.defineMetadata('note', 'hi there', plane);

// Step 4: Console log object - metadata tidak muncul!
console.log(plane);
// Output: { color: 'red' }

// Step 5: Retrieve metadata
const note = Reflect.getMetadata('note', plane);
console.log(note);
// Output: 'hi there'

// Step 6: Attach multiple metadata
Reflect.defineMetadata('height', 10, plane);

const height = Reflect.getMetadata('height', plane);
console.log(height);
// Output: 10

// Step 7: Attach metadata ke property
Reflect.defineMetadata('note', 'color info', plane, 'color');

const colorNote = Reflect.getMetadata('note', plane, 'color');
console.log(colorNote);
// Output: 'color info'
```

### 🚀 **Cara Menjalankan**

```bash
# Compile TypeScript (jika perlu)
tsc metadata.ts

# Atau langsung run dengan ts-node
ts-node metadata.ts

# Atau compile & run
tsc metadata.ts && node metadata.js
```

### ✅ **Expected Output**

```
{ color: 'red' }
hi there
10
color info
```

---

## 5. API Reference Lengkap

### 📋 **Reflect Metadata Methods**

```typescript
// 1. Define Metadata
Reflect.defineMetadata(
  metadataKey: string,     // Key untuk identifier metadata
  metadataValue: any,      // Value yang disimpan
  target: Object,          // Target object
  propertyKey?: string     // Optional: target property
): void;

// 2. Get Metadata
Reflect.getMetadata(
  metadataKey: string,
  target: Object,
  propertyKey?: string
): any;

// 3. Has Metadata
Reflect.hasMetadata(
  metadataKey: string,
  target: Object,
  propertyKey?: string
): boolean;

// 4. Delete Metadata
Reflect.deleteMetadata(
  metadataKey: string,
  target: Object,
  propertyKey?: string
): boolean;

// 5. Get Own Metadata (hanya metadata di target ini, bukan inherited)
Reflect.getOwnMetadata(
  metadataKey: string,
  target: Object,
  propertyKey?: string
): any;

// 6. Get Metadata Keys (semua keys di target/property)
Reflect.getMetadataKeys(
  target: Object,
  propertyKey?: string
): string[];

// 7. Get Own Metadata Keys
Reflect.getOwnMetadataKeys(
  target: Object,
  propertyKey?: string
): string[];
```

### 🎯 **Contoh Penggunaan Berbagai Methods**

```typescript
import 'reflect-metadata';

class MyClass {
  myMethod() {}
}

// Define metadata
Reflect.defineMetadata('customKey', 'customValue', MyClass.prototype, 'myMethod');

// Check if metadata exists
const hasMetadata = Reflect.hasMetadata('customKey', MyClass.prototype, 'myMethod');
console.log(hasMetadata); // true

// Get metadata
const value = Reflect.getMetadata('customKey', MyClass.prototype, 'myMethod');
console.log(value); // 'customValue'

// Get all metadata keys
const keys = Reflect.getMetadataKeys(MyClass.prototype, 'myMethod');
console.log(keys); // ['customKey', 'design:type', ...]

// Delete metadata
Reflect.deleteMetadata('customKey', MyClass.prototype, 'myMethod');

// Verify deleted
const stillHas = Reflect.hasMetadata('customKey', MyClass.prototype, 'myMethod');
console.log(stillHas); // false
```

---

## 6. Use Cases untuk Metadata

### 💡 **Kapan Menggunakan Metadata?**

#### 1️⃣ **Decorators & Frameworks** (Kita akan pakai ini!)
```typescript
@Controller('users')
class UserController {
  @Get('/')
  getAll() {
    return [];
  }
}

// Metadata menyimpan:
// - Route information (path: '/', method: 'GET')
// - Controller prefix ('users')
// - Handler reference (getAll method)
```

#### 2️⃣ **Dependency Injection**
```typescript
class UserService {
  @Inject('DatabaseConnection')
  private db: any;
}

// Metadata menyimpan:
// - Dependency information (key: 'DatabaseConnection')
// - Property name (db)
// - Target class (UserService)
```

#### 3️⃣ **Validation**
```typescript
class User {
  @Required()
  @Email()
  email: string;
}

// Metadata menyimpan:
// - Validation rules (Required, Email)
// - Property name (email)
// - Type information (String)
```

#### 4️⃣ **ORM/Database Mapping**
```typescript
class User {
  @PrimaryKey()
  id: number;

  @Column({ name: 'user_name' })
  name: string;
}

// Metadata menyimpan:
// - Primary key information
// - Column mapping
// - Type information untuk database
```

#### 5️⃣ **Serialization/Deserialization**
```typescript
class User {
  @Exclude()
  password: string;

  @Name('user_name')
  name: string;
}

// Metadata menyimpan:
// - Exclusion rules (password)
// - Name mapping (name → user_name)
```

---

## 7. Referensi dari MDN & Web Search

### 📚 **Reflect API (Built-in JavaScript)**

Dari MDN Web Docs:

- **Reflect** adalah object dengan static methods
- Bukan constructor, tidak bisa di-instantiate
- Digunakan untuk interceptable JavaScript operations
- Sering dipakai dengan Proxy objects

### 🔗 **reflect-metadata vs Built-in Reflect**

| Fitur | Built-in Reflect | reflect-metadata (polyfill) |
|-------|------------------|----------------------------|
| `Reflect.get()` | ✅ Ada | ✅ Ada |
| `Reflect.set()` | ✅ Ada | ✅ Ada |
| `Reflect.getMetadata()` | ❌ Tidak ada | ✅ ADA (polyfill) |
| `Reflect.defineMetadata()` | ❌ Tidak ada | ✅ ADA (polyfill) |
| `Decorator support` | ❌ Tidak ada | ✅ ADA (polyfill) |

### 💡 **Key Point dari MDN**

> **Important:** `reflect-metadata` adalah **separate library** yang extends built-in Reflect API dengan metadata capabilities. Ini bukan bagian dari ECMAScript standard (masih proposal), tapi banyak dipakai di framework seperti Angular, NestJS, dll.

---

## 8. Common Mistakes & Tips

### ⚠️ **Mistakes to Avoid**

#### 1. Lupa Import reflect-metadata
```typescript
// ❌ WRONG
// @MyDecorator
// class MyClass {}

// ✅ CORRECT
import 'reflect-metadata';
@MyDecorator
class MyClass {}
```

#### 2. Import ke Variable
```typescript
// ❌ WRONG
import reflect from 'reflect-metadata';

// ✅ CORRECT
import 'reflect-metadata';
// Reflect sekarang di global scope
```

#### 3. Expecting Metadata Visible
```typescript
const obj = {};
Reflect.defineMetadata('key', 'value', obj);

// ❌ WRONG - tidak akan pernah muncul
console.log(obj.key);       // undefined
console.log(obj.metadata);  // undefined
console.dir(obj);           // Tidak ada metadata!

// ✅ CORRECT
console.log(Reflect.getMetadata('key', obj)); // 'value'
```

### 💡 **Best Practices**

1. **Selalu import di paling atas file**
```typescript
import 'reflect-metadata';
// Import lainnya...
```

2. **Gunakan constants untuk metadata keys**
```typescript
const ROUTES_METADATA_KEY = 'custom:routes';
const MIDDLEWARES_METADATA_KEY = 'custom:middlewares';

Reflect.defineMetadata(ROUTES_METADATA_KEY, routes, target);
```

3. **Namespace metadata keys untuk avoid conflicts**
```typescript
// Bad practice
Reflect.defineMetadata('routes', ...);  // Bisa conflict dengan library lain

// Good practice
Reflect.defineMetadata('myapp:routes', ...);
Reflect.defineMetadata('myapp:middlewares', ...);
```

---

## 9. Roadmap ke Application

### 📌 **Dari Metadata ke Decorator System**

```
┌─────────────────────────────────────────────────────────────────────┐
│                    LEARNING PATH                                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Video Ini:                                                         │
│  ✅ Understand Reflect.defineMetadata()                             │
│  ✅ Understand Reflect.getMetadata()                                │
│  ✅ Metadata pada object & property                                 │
│                                                                      │
│  Next Video (Classes):                                              │
│  🎯 Metadata pada TypeScript classes                                │
│  🎯 Metadata pada methods                                           │
│  🎯 Metadata di prototype chain                                     │
│                                                                      │
│  Implementation:                                                    │
│  🚀 Buat @Post, @Get decorators (store route metadata)              │
│  🚀 Buat @Use decorator (store middleware metadata)                  │
│  🚀 Buat @Controller decorator (read all metadata & register)       │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 10. Summary

### ✅ **Yang Sudah Kita Pelajari:**

1. **Setup:**
   - Install `reflect-metadata` via npm
   - Configure `tsconfig.json` dengan `emitDecoratorMetadata`

2. **Import:**
   - `import 'reflect-metadata';` di paling atas file
   - Reflect sekarang available di global scope

3. **API Methods:**
   - `Reflect.defineMetadata(key, value, target, propertyKey?)`
   - `Reflect.getMetadata(key, target, propertyKey?)`

4. **Concepts:**
   - Metadata adalah "hidden information"
   - Tidak pernah muncul di console.log atau debugger
   - Bisa di-attach ke object atau property
   - Independent dari regular properties

### 🚀 **Ready untuk Classes!**

Di video berikutnya, kita akan belajar menggunakan metadata dengan **TypeScript classes** yang akan menjadi foundation untuk decorator system kita!

**Next:** Metadata dengan TypeScript Classes! 🎯
