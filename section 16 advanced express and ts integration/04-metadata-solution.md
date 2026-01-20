# Solusi Metadata untuk Decorator Communication

## 1. Inti Pembahasan (TL;DR)

Solusi untuk masalah decorator communication adalah menggunakan **Reflect Metadata API**. Setiap decorator akan menyimpan konfigurasi (route, middleware, validator) ke dalam **metadata**, kemudian decorator `@Controller` (yang terakhir dieksekusi) akan membaca semua metadata tersebut dan mendaftarkan routes ke Express secara sekaligus. Ini adalah pattern yang digunakan oleh framework seperti NestJS dan routing-controllers.

---

## 2. Visualisasi Konsep (Metadata Flow)

### 🔄 Alur Eksekusi Decorator dengan Metadata

```
┌─────────────────────────────────────────────────────────────────────┐
│                 DECORATOR EXECUTION FLOW                            │
│                 (Dengan Metadata Storage Pattern)                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Node.js Execute Code                                               │
│       ↓                                                             │
│  Class Definition Read                                              │
│       ↓                                                             │
│  ┌────────────────────────────────────────────────────────────┐    │
│  │  STEP 1: Method Decorators Execute (Bottom → Top)          │    │
│  │                                                              │    │
│  │  @Post('/login')                                             │    │
│  │    → Store metadata: { method: 'post', path: '/login' }     │    │
│  │                                                              │    │
│  │  @Use(requireAuth)                                           │    │
│  │    → Read metadata, add: { middleware: requireAuth }        │    │
│  │                                                              │    │
│  │  @ValidateBody(['email', 'password'])                        │    │
│  │    → Read metadata, add: { validation: ['email', 'pwd'] }   │    │
│  │                                                              │    │
│  │  postLogin(req, res) { ... }                                 │    │
│  └────────────────────────────────────────────────────────────┘    │
│       ↓                                                             │
│  ┌────────────────────────────────────────────────────────────┐    │
│  │  STEP 2: Class Decorator Executes (LAST!)                  │    │
│  │                                                              │    │
│  │  @Controller('auth')                                         │    │
│  │    → Read ALL metadata from class prototype                 │    │
│  │    → Build complete route definitions                       │    │
│  │    → Register ALL routes to Express router at once! ✅      │    │
│  │                                                              │    │
│  │  router.post('/auth/login',                                  │    │
│  │    requireAuth,           ← from metadata                   │    │
│  │    validateBodyMiddleware, ← from metadata                   │    │
│  │    postLoginHandler         ← from metadata                  │    │
│  │  )                                                           │    │
│  └────────────────────────────────────────────────────────────┘    │
│       ↓                                                             │
│  Routes Registered to Express ✅                                     │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 📦 Metadata Structure Visualization

```
METADATA STORAGE (Conceptual)
──────────────────────────────────────────────────────────────────────

Target: LoginController.prototype

Metadata Key: 'design:routes'
Metadata Value:
[
  {
    methodName: 'getLogin',
    httpMethod: 'get',
    path: '/login',
    middlewares: [],
    validators: [],
    handler: [Function: getLogin]
  },
  {
    methodName: 'postLogin',
    httpMethod: 'post',
    path: '/login',
    middlewares: [requireAuth],
    validators: ['email', 'password'],
    handler: [Function: postLogin]
  },
  {
    methodName: 'getDashboard',
    httpMethod: 'get',
    path: '/dashboard',
    middlewares: [requireAuth, checkPermission],
    validators: [],
    handler: [Function: getDashboard]
  }
]

┌─────────────────────────────────────────────────────────────────────┐
│  KEY INSIGHT:                                                       │
│                                                                     │
│  Setiap decorator menambahkan informasi ke metadata array ini:      │
│                                                                     │
│  @Post('/login')       → Buat entry baru                            │
│  @Use(requireAuth)     → Tambah ke middlewares[]                    │
│  @ValidateBody([...])  → Tambah ke validators[]                     │
│  @Controller('auth')   → Baca semua, register ke router!            │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 🎯 Perbandingan: Tanpa vs Dengan Metadata

| Aspek | Tanpa Metadata | Dengan Metadata |
|-------|----------------|-----------------|
| **Direct Registration** | ❌ `@Post` langsung register ke router | ✅ `@Post` simpan metadata dulu |
| **Decorator Communication** | ❌ Tidak bisa komunikasi antar decorator | ✅ Semua decorator akses metadata yang sama |
| **Order Dependency** | ❌ Bergantung urutan eksekusi | ✅ Bebas dari urutan (terkumpul di metadata) |
| **Middleware Injection** | ❌ Sulit inject ke handler yang sudah terdaftar | ✅ Mudah, tinggal tambah ke array middlewares |
| **Framework Agnostic** | ❌ Terikat Express internal | ✅ Bisa dipakai di framework lain |
| **Type Information** | ❌ Hilang saat compile | ✅ Bisa dipreserve via `emitDecoratorMetadata` |

---

## 3. Penjelasan Detail (Step-by-Step)

### 🎯 **Solusi yang Kita Akan Gunakan**

Instruktur menjelaskan bahwa solusi kita **sangat mirip** dengan yang dipakai oleh:
- TypeScript Express Decorators library
- NestJS framework
- routing-controllers (TypeStack)

**Pattern yang sama, implementasi sedikit berbeda** (lebih simple karena kita buat dengan cepat).

### 📝 **Langkah-langkah Solusi:**

#### 1️⃣ **Node.js Menjalankan Kode**

```typescript
// file.ts
import 'reflect-metadata'; // Import polyfill dulu!

@Controller('auth')
class LoginController {
  @Get('/login')
  getLogin(req: any, res: any) {
    res.send('Login form');
  }

  @Post('/login')
  @Use(requireAuth)
  @ValidateBody(['email', 'password'])
  postLogin(req: any, res: any) {
    res.send('Login successful');
  }
}

// Node.js execute kode ini dari atas ke bawah...
```

#### 2️⃣ **Decorators Dieksekusi (Bottom → Top)**

```typescript
// Urutan eksekusi SEBENARNYA:

// 1. Method decorators execute dulu (dari paling bawah ke atas)
@ValidateBody(['email', 'password'])  // Eksekusi ke-1
  → Simpan metadata: validators = ['email', 'password']

@Use(requireAuth)                     // Eksekusi ke-2
  → Baca metadata, tambahkan: middlewares = [requireAuth]

@Post('/login')                       // Eksekusi ke-3
  → Baca metadata, simpan: { method: 'post', path: '/login', ... }

@Get('/login')                        // Eksekusi ke-4 (method lain)
  → Simpan metadata: { method: 'get', path: '/login', ... }

// 2. Class decorator execute TERAKHIR (selalu!)
@Controller('auth')                   // Eksekusi ke-5 (TERAKHIR)
  → Baca SEMUA metadata dari class prototype
  → Gabungkan dengan prefix 'auth'
  → Register semua routes ke Express router
```

#### 3️⃣ **@Controller Membaca Semua Metadata**

```typescript
function Controller(prefix: string) {
  return function<T extends { new (): any }>(constructor: T) {
    // Ambil semua metadata dari class prototype
    const routes = Reflect.getMetadata('routes', constructor.prototype) || [];

    // Register setiap route ke Express router
    routes.forEach(route => {
      const fullPath = prefix + route.path;
      const handlers = [
        ...route.middlewares,           // Middleware dulu
        createValidator(route.validators), // Validator middleware
        route.handler                    // Handler utama
      ];

      // Register ke Express router
      router[route.httpMethod](fullPath, ...handlers);
    });

    return constructor;
  };
}
```

### 🔑 **Kunci Keberhasilan: @Controller Selalu Terakhir**

```
┌─────────────────────────────────────────────────────────────────────┐
│                    GUARANTEE EKSEKUSI DECORATOR                     │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Rule TypeScript:                                                    │
│  "Class decorators SELALU dieksekusi SETELAH method decorators"     │
│                                                                      │
│  Urutan Eksekusi (Bottom → Top):                                    │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                                                              │   │
│  │  postLogin(req, res) {    ← Method definition                │   │
│  │                                                              │   │
│  │  @ValidateBody()         ← Method decorator (execute 1st)    │   │
│  │                                                              │   │
│  │  @Use()                  ← Method decorator (execute 2nd)    │   │
│  │                                                              │   │
│  │  @Post()                 ← Method decorator (execute 3rd)    │   │
│  │                                                              │   │
│  │  @Controller()           ← Class decorator (execute LAST!)   │   │
│  │                                                              │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  ✅ Ini menjamin @Controller punya akses ke SEMUA metadata!         │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 📚 **Apa itu Metadata?**

#### Definisi Metadata

> **Metadata** adalah informasi tambahan yang bisa dikaitkan dengan:
> - Method pada class
> - Property pada class
> - Class definition itu sendiri
> - Pada dasarnya, **object apapun** bisa memiliki metadata

#### Sifat Metadata:

1. **Experimental Feature**
   - Ini adalah **proposed feature** untuk JavaScript (bukan TypeScript saja)
   - Bisa berubah/break di masa depan
   - Tapi sudah cukup stabil dan dipakai luas

2. **TypeScript Integration**
   - TypeScript punya integrasi dekat dengan metadata system
   - Bisa **preserve type information** ke JavaScript (biasanya hilang)
   - Menggunakan setting `emitDecoratorMetadata` di `tsconfig.json`

3. **Custom Use Cases**
   - Sering dipakai untuk custom behavior seperti yang kita lakukan
   - Contoh: Dependency Injection, Validation, ORM, Routing

4. **reflect-metadata Package**
   - Polyfill untuk Reflect Metadata API
   - Install via: `npm install reflect-metadata`
   - Import di atas file: `import 'reflect-metadata';`

### 🎯 **Type Information Preservation**

Biasanya, type information hilang saat compile:

```typescript
// TypeScript Code
class User {
  name: string;
  age: number;
}

// Compiled JavaScript (tanpa emitDecoratorMetadata)
class User {
  constructor() {
    this.name = undefined;  // ❌ Type info hilang!
    this.age = undefined;
  }
}
```

Dengan `emitDecoratorMetadata`:

```typescript
// TypeScript Code
class User {
  @Reflect.metadata('design:type', String)
  name: string;

  @Reflect.metadata('design:type', Number)
  age: number;
}

// Compiled JavaScript (dengan emitDecoratorMetadata)
// Type information TETAP ada sebagai metadata! ✅
Reflect.defineMetadata('design:type', String, User.prototype, 'name');
Reflect.defineMetadata('design:type', Number, User.prototype, 'age');
```

---

## 4. Bedah Kode & Metadata API

### 🛠️ **reflect-metadata Package**

#### Installation

```bash
npm install reflect-metadata
```

#### Basic Usage

```typescript
import 'reflect-metadata'; // Polyfill Reflect object

// 1. Define metadata (imperative)
class MyClass {
  myMethod() {}
}

// Simpan metadata ke method 'myMethod'
Reflect.defineMetadata(
  'custom:key',           // Metadata key
  { value: 123 },         // Metadata value
  MyClass.prototype,      // Target object
  'myMethod'             // Property key (optional)
);

// 2. Get metadata
const metadata = Reflect.getMetadata(
  'custom:key',
  MyClass.prototype,
  'myMethod'
);

console.log(metadata); // { value: 123 }
```

#### Decorator Syntax

```typescript
// Menggunakan decorator @Reflect.metadata
class MyClass {
  @Reflect.metadata('custom:key', 'metadata value')
  myMethod() {}
}

// Get metadata
const value = Reflect.getMetadata('custom:key', MyClass.prototype, 'myMethod');
console.log(value); // 'metadata value'
```

### 📋 **API Methods yang Akan Kita Gunakan**

```typescript
// Define metadata
Reflect.defineMetadata(
  metadataKey: string,      // Key untuk metadata
  metadataValue: any,       // Value yang disimpan
  target: Object,           // Target (class prototype atau method)
  propertyKey?: string      // Optional: property name
): void;

// Get metadata
Reflect.getMetadata(
  metadataKey: string,
  target: Object,
  propertyKey?: string
): any;

// Check if metadata exists
Reflect.hasMetadata(
  metadataKey: string,
  target: Object,
  propertyKey?: string
): boolean;

// Get own metadata (hanya yang define di target ini, bukan inherited)
Reflect.getOwnMetadata(
  metadataKey: string,
  target: Object,
  propertyKey?: string
): any;

// Delete metadata
Reflect.deleteMetadata(
  metadataKey: string,
  target: Object,
  propertyKey?: string
): boolean;
```

### 🎯 **Contoh Praktis untuk Kita**

```typescript
import 'reflect-metadata';

// Metadata keys constants
const ROUTES_KEY = 'custom:routes';
const MIDDLEWARES_KEY = 'custom:middlewares';
const VALIDATORS_KEY = 'custom:validators';

// @Post decorator implementation
function Post(path: string) {
  return function (target: any, key: string, descriptor: PropertyDescriptor) {
    // Ambil routes metadata yang sudah ada (atau buat array baru)
    const routes = Reflect.getMetadata(ROUTES_KEY, target) || [];

    // Tambah route ini ke array
    routes.push({
      methodName: key,
      httpMethod: 'post',
      path: path,
      handler: target[key]
    });

    // Simpan kembali ke metadata
    Reflect.defineMetadata(ROUTES_KEY, routes, target);
  };
}

// @Use decorator implementation
function Use(middleware: Function) {
  return function (target: any, key: string, descriptor: PropertyDescriptor) {
    // Ambil routes metadata
    const routes = Reflect.getMetadata(ROUTES_KEY, target) || [];

    // Cari route yang sesuai dengan method ini
    const route = routes.find((r: any) => r.methodName === key);

    if (route) {
      // Tambah middleware ke route ini
      if (!route.middlewares) {
        route.middlewares = [];
      }
      route.middlewares.push(middleware);

      // Simpan kembali
      Reflect.defineMetadata(ROUTES_KEY, routes, target);
    }
  };
}

// @Controller decorator implementation
function Controller(prefix: string) {
  return function<T extends { new (): any }>(constructor: T) {
    // Ambil semua routes metadata dari class prototype
    const routes = Reflect.getMetadata(ROUTES_KEY, constructor.prototype) || [];

    // Register setiap route ke Express router
    routes.forEach((route: any) => {
      const fullPath = prefix + route.path;
      const handlers = [
        ...(route.middlewares || []),
        route.handler
      ];

      router[route.httpMethod](fullPath, ...handlers);
    });

    return constructor;
  };
}
```

---

## 5. Referensi dari Context7 & NPM

### 📦 **reflect-metadata Package Info**

Dari hasil web search, `reflect-metadata` adalah:

- **Package:** NPM package untuk Metadata Reflection API
- **Purpose:** Menambah metadata ke classes dan members
- **Install:** `npm install reflect-metadata`
- **Import:** `import 'reflect-metadata';` (modifies global Reflect object)
- **Size:** ~50KB (ada alternatif @abraham/reflection yang ~3KB)

### 🔑 **Key Features:**

1. **Decorator Syntax Support**
```typescript
class C {
  @Reflect.metadata(metadataKey, metadataValue)
  method() {}
}
```

2. **Imperative Syntax**
```typescript
Reflect.defineMetadata(metadataKey, metadataValue, C.prototype, "method");
```

### 📚 **Use Cases:**

- Dependency Injection (Angular, NestJS)
- Runtime type assertions
- ORM/Database mapping
- Validation
- **Routing (yang sedang kita bangun!)**

---

## 6. TypeScript Configuration untuk Metadata

### ⚙️ **tsconfig.json**

Untuk enable metadata fully, butuh settings ini:

```json
{
  "compilerOptions": {
    // Enable decorators
    "experimentalDecorators": true,

    // Enable type metadata emission
    "emitDecoratorMetadata": true,

    // TypeScript akan inject metadata types
    // 'design:type', 'design:paramtypes', 'design:returntype'
  }
}
```

### 🎯 **Built-in Metadata Keys**

Dengan `emitDecoratorMetadata: true`, TypeScript otomatis membuat metadata:

```typescript
class MyClass {
  myMethod(@Param('id') id: string, @Body() body: any) {
    return 'result';
  }
}

// TypeScript otomatis membuat:
Reflect.defineMetadata('design:type', Function, MyClass.prototype, 'myMethod');
Reflect.defineMetadata('design:paramtypes', [String, Object], MyClass.prototype, 'myMethod');
Reflect.defineMetadata('design:returntype', String, MyClass.prototype, 'myMethod');
```

---

## 7. Roadmap Implementation

### 📌 **Apa yang Akan Kita Lakukan di Video Berikutnya:**

1. **Setup Environment**
   - Install `reflect-metadata`
   - Configure `tsconfig.json`
   - Import polyfill

2. **Test Metadata**
   - Create test code di features project
   - Experiment dengan `defineMetadata` dan `getMetadata`
   - Pahami cara kerjanya

3. **Implement Decorators**
   - `@Get`, `@Post` decorators
   - `@Use` decorator
   - `@ValidateBody` decorator
   - `@Controller` decorator

4. **Router Builder**
   - Function yang membaca metadata
   - Register ke Express router
   - Testing complete flow

---

## 8. Kesimpulan

### ✅ **Solusi Metadata Pattern:**

```
┌─────────────────────────────────────────────────────────────────────┐
│                    METADATA PATTERN SUMMARY                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Problem: Decorator perlu berkomunikasi antar satu sama             │
│  Solution: Gunakan metadata sebagai shared storage                  │
│                                                                      │
│  Flow:                                                               │
│  1. Method decorators store metadata                                │
│  2. Class decorator (@Controller) reads ALL metadata                │
│  3. @Controller registers routes to Express router at once          │
│                                                                      │
│  Benefits:                                                           │
│  ✅ Tidak bergantung urutan eksekusi decorator                      │
│  ✅ Framework agnostic                                              │
│  ✅ Flexible dan extendable                                         │
│  ✅ Mirip dengan production libraries (NestJS, routing-controllers)  │
│                                                                      │
│  Tool: reflect-metadata NPM package                                 │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 🚀 **Ready untuk Implementation!**

Di video berikutnya, kita akan mulai coding dengan `reflect-metadata` untuk melihat bagaimana metadata bekerja secara praktis sebelum mengimplementasikan decorator system lengkap kita!

**Next:** Testing metadata dengan code examples di features project! 🎯
