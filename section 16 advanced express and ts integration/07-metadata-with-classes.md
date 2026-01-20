# Metadata dengan TypeScript Classes dan Decorators

## 1. Inti Pembahasan (TL;DR)

Di video ini, instruktur menunjukkan cara menggunakan **metadata dengan TypeScript classes dan decorators**. Ini adalah foundation untuk decorator system yang akan kita bangun! Kita belajar:
- Menambahkan metadata ke method dengan decorator
- Membuat decorator factory untuk custom information
- Class decorator yang membaca semua metadata dari prototype
- Pattern ini adalah **blueprint** untuk `@Get`, `@Post`, `@Controller` yang akan kita implementasikan!

---

## 2. Visualisasi Konsep (Class Decorator Pattern)

### 🎯 Alur Kerja Decorator + Metadata di Class

```
┌─────────────────────────────────────────────────────────────────────┐
│              CLASS DECORATOR + METADATA FLOW                        │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  1. CLASS DEFINITION                                                │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  @PrintMetadata          ← Class decorator (last executed)  │   │
│  │  class Plane {                                             │   │
│  │    color: string = 'red';                                  │   │
│  │                                                              │   │
│  │    @MarkFunction('hi there')  ← Method decorator            │   │
│  │    fly() {                                                  │   │
│  │      console.log('vrrrr');                                  │   │
│  │    }                                                         │   │
│  │  }                                                            │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                         ↓                                           │
│  2. METHOD DECORATORS EXECUTE (first)                              │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  @MarkFunction dijalankan                                   │   │
│  │    → Reflect.defineMetadata(                               │   │
│  │        'secret',                                            │   │
│  │        'hi there',                                          │   │
│  │        Plane.prototype,                                     │   │
│  │        'fly'                                                │   │
│  │      )                                                       │   │
│  │                                                              │   │
│  │  Metadata tersimpan di Plane.prototype.fly:                 │   │
│  │  ┌────────────────────────────────────────────────────────┐  │   │
│  │  │ Plane.prototype.fly [metadata]:                        │  │   │
│  │  │   └── secret: 'hi there'                               │  │   │
│  │  └────────────────────────────────────────────────────────┘  │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                         ↓                                           │
│  3. CLASS DECORATOR EXECUTES (last)                                │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  @PrintMetadata dijalankan                                  │   │
│  │    → Loop through semua keys di Plane.prototype            │   │
│  │    → Cari 'fly'                                             │   │
│  │    → Reflect.getMetadata('secret', Plane.prototype, 'fly') │   │
│  │    → Output: 'hi there'                                     │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 🔄 Perbedaan Method vs Class Decorator

```
┌─────────────────────────────────────────────────────────────────────┐
│            METHOD DECORATOR vs CLASS DECORATOR                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  METHOD DECORATOR                                                    │
│  ─────────────────────────────────────────────────────────────────  │
│                                                                      │
│  @MarkFunction('hi there')                                          │
│  fly() { }                                                           │
│                                                                      │
│  Arguments:                                                         │
│  • target: Plane.prototype        ← Class prototype                │
│  • key: 'fly'                       ← Method name                   │
│  • descriptor: PropertyDescriptor   ← Method descriptor             │
│                                                                      │
│  Eksekusi: ✅ PERTAMA (sebelum class decorator)                     │
│  Fungsi: Store metadata ke method                                  │
│                                                                      │
│  ─────────────────────────────────────────────────────────────────  │
│                                                                      │
│  CLASS DECORATOR                                                     │
│  ─────────────────────────────────────────────────────────────────  │
│                                                                      │
│  @PrintMetadata                                                     │
│  class Plane { }                                                     │
│                                                                      │
│  Arguments:                                                         │
│  • target: typeof Plane          ← Constructor function             │
│                                                                      │
│  Eksekusi: ✅ TERAKHIR (setelah semua method decorators)            │
│  Fungsi: Baca semua metadata dari prototype                         │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 🎯 Pattern Mapping: Contoh → Express Router

```
┌─────────────────────────────────────────────────────────────────────┐
│            CONTOH → EXPRESS ROUTER PATTERN                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  CONTOH SEDERHANA:                                                  │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  @PrintMetadata                → @Controller('auth')         │   │
│  │  class Plane {                  → class AuthController {     │   │
│  │    @MarkFunction('/login')     →   @Get('/login')           │   │
│  │    fly() { }                    →   login() { }              │   │
│  │  }                              → }                          │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  Alur:                                                               │
│  1. @MarkFunction('/login')       → @Get('/login')                  │
│     Store: path = '/login'         Store: { method:'get',           │
│                                      path:'/login' }                │
│                                                                      │
│  2. @PrintMetadata                  → @Controller('auth')           │
│     Loop all prototype methods      Loop semua methods              │
│     Get metadata 'secret'           Get metadata 'path'             │
│     Console.log('hi there')         Register ke router:             │
│                                      router.get('/auth/login',      │
│                                        loginHandler)                │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 📝 **Step 1: Method Decorator Sederhana**

#### Decorator untuk Menambah Metadata ke Method

```typescript
import 'reflect-metadata';

// Plain decorator (bukan factory)
function MarkFunction(
  target: any,              // Plane.prototype
  key: string,              // 'fly'
  descriptor: PropertyDescriptor
) {
  // Attach metadata ke method
  Reflect.defineMetadata(
    'secret',               // Metadata key
    '123',                  // Metadata value
    target,                 // Plane.prototype
    key                     // 'fly'
  );
}

class Plane {
  color: string = 'red';

  @MarkFunction
  fly() {
    console.log('vrrrr');
  }
}

// Retrieve metadata
const secret = Reflect.getMetadata('secret', Plane.prototype, 'fly');
console.log(secret);
// Output: '123'
```

**Analisis:**
- `@MarkFunction` dieksekusi saat class definition
- Metadata disimpan di `Plane.prototype.fly`
- Key = 'secret', Value = '123'

### 📝 **Step 2: Decorator Factory (Custom Information)**

#### Menambah Parameter ke Decorator

```typescript
import 'reflect-metadata';

// Decorator factory
function MarkFunction(secretInfo: string) {
  // Return decorator function
  return function (
    target: any,
    key: string,
    descriptor: PropertyDescriptor
  ) {
    Reflect.defineMetadata(
      'secret',
      secretInfo,             // Gunakan parameter yang dilewat
      target,
      key
    );
  };
}

class Plane {
  color: string = 'red';

  @MarkFunction('hi there')  // Pass custom value
  fly() {
    console.log('vrrrr');
  }
}

const secret = Reflect.getMetadata('secret', Plane.prototype, 'fly');
console.log(secret);
// Output: 'hi there'
```

**Keuntungan Factory:**
- Bisa pass custom values ke setiap method
- Lebih flexible dan reusable

### 📝 **Step 3: Class Decorator untuk Print Metadata**

#### Membaca Semua Metadata dari Prototype

```typescript
import 'reflect-metadata';

function MarkFunction(secretInfo: string) {
  return function (
    target: any,
    key: string,
    descriptor: PropertyDescriptor
  ) {
    Reflect.defineMetadata('secret', secretInfo, target, key);
  };
}

// Class decorator - loop semua properties
function PrintMetadata(target: any) {
  // target = typeof Plane (constructor function)
  for (let key in target.prototype) {
    // key akan iterate: 'fly', dll

    const secret = Reflect.getMetadata(
      'secret',           // Metadata key yang dicari
      target.prototype,   // Plane.prototype
      key                 // 'fly'
    );

    console.log(`Metadata for ${key}:`, secret);
  }
}

@PrintMetadata
class Plane {
  color: string = 'red';

  @MarkFunction('hi there')
  fly() {
    console.log('vrrrr');
  }
}

// Output saat file di-run:
// Metadata for fly: hi there
```

**Cara Kerja:**
1. Method decorator `@MarkFunction` jalan dulu → store metadata
2. Class decorator `@PrintMetadata` jalan terakhir → baca semua metadata
3. Loop through semua keys di prototype
4. Print metadata untuk setiap key

### 🎯 **Transform ke Express Router Pattern**

#### Ubah Nama untuk Express Context

```typescript
import 'reflect-metadata';

// Dari MarkFunction → Get (route decorator)
function Get(path: string) {
  return function (
    target: any,
    key: string,
    descriptor: PropertyDescriptor
  ) {
    Reflect.defineMetadata(
      'path',              // Metadata key
      path,                // Path value
      target,
      key
    );
  };
}

// Dari PrintMetadata → Controller (class decorator)
function Controller(target: any) {
  for (let key in target.prototype) {
    const path = Reflect.getMetadata('path', target.prototype, key);

    if (path) {
      // Jika ada path metadata, register ke router
      console.log(`Registering route: GET ${path} → ${key}`);

      // Di real implementation:
      // router.get(path, target.prototype[key]);
    }
  }
}

@Controller
class AuthController {
  @Get('/login')
  login() {
    console.log('Login handler');
  }

  @Get('/register')
  register() {
    console.log('Register handler');
  }
}

// Output:
// Registering route: GET /login → login
// Registering route: GET /register → register
```

---

## 4. Blueprint untuk Implementation

### 🏗️ **Complete Pattern untuk Express**

```typescript
import 'reflect-metadata';
import { Router } from 'express';

// ====== ROUTE DECORATORS ======

function Get(path: string) {
  return function (target: any, key: string, descriptor: PropertyDescriptor) {
    // Ambil existing routes array atau buat baru
    const routes = Reflect.getMetadata('routes', target) || [];

    // Tambah route ini ke array
    routes.push({
      method: 'get',
      path: path,
      handlerName: key,
      handler: target[key]
    });

    // Simpan kembali ke metadata
    Reflect.defineMetadata('routes', routes, target);
  };
}

function Post(path: string) {
  return function (target: any, key: string, descriptor: PropertyDescriptor) {
    const routes = Reflect.getMetadata('routes', target) || [];
    routes.push({
      method: 'post',
      path: path,
      handlerName: key,
      handler: target[key]
    });
    Reflect.defineMetadata('routes', routes, target);
  };
}

// ====== MIDDLEWARE DECORATOR ======

function Use(middleware: Function) {
  return function (target: any, key: string, descriptor: PropertyDescriptor) {
    // Ambil routes metadata
    const routes = Reflect.getMetadata('routes', target) || [];

    // Cari route yang sesuai dengan method ini
    const route = routes.find((r: any) => r.handlerName === key);

    if (route) {
      // Tambah middleware ke route ini
      if (!route.middlewares) {
        route.middlewares = [];
      }
      route.middlewares.push(middleware);

      // Simpan kembali
      Reflect.defineMetadata('routes', routes, target);
    }
  };
}

// ====== CONTROLLER DECORATOR ======

const router = Router();

function Controller(prefix: string) {
  return function<T extends { new (): any }>(constructor: T) {
    // Ambil semua routes metadata dari class prototype
    const routes = Reflect.getMetadata('routes', constructor.prototype) || [];

    // Register setiap route ke Express router
    routes.forEach((route: any) => {
      const fullPath = prefix + route.path;
      const handlers = [
        ...(route.middlewares || []),  // Middleware dulu
        route.handler                   // Handler utama
      ];

      // Register ke router
      router[route.method](fullPath, ...handlers);

      console.log(`✅ Registered: ${route.method.toUpperCase()} ${fullPath}`);
    });

    return constructor;
  };
}

// ====== USAGE ======

// Mock middleware
const requireAuth = (req: any, res: any, next: any) => {
  console.log('  → Middleware: requireAuth');
  next();
};

@Controller('/api')
class AuthController {
  @Get('/login')
  getLogin() {
    console.log('  → Handler: getLogin');
  }

  @Post('/login')
  @Use(requireAuth)
  postLogin() {
    console.log('  → Handler: postLogin');
  }
}

// Output saat di-run:
// ✅ Registered: GET /api/login
// ✅ Registered: POST /api/login
```

---

## 5. Bedah Kode dari Video

### 📝 **Evolution dari Simple ke Complex**

#### Versi 1: Method Decorator Sederhana
```typescript
function MarkFunction(target: any, key: string, descriptor: PropertyDescriptor) {
  Reflect.defineMetadata('secret', '123', target, key);
}

class Plane {
  @MarkFunction
  fly() {
    console.log('vrrrr');
  }
}

const secret = Reflect.getMetadata('secret', Plane.prototype, 'fly');
console.log(secret); // '123'
```

#### Versi 2: Factory Decorator
```typescript
function MarkFunction(secretInfo: string) {
  return function (target: any, key: string, descriptor: PropertyDescriptor) {
    Reflect.defineMetadata('secret', secretInfo, target, key);
  };
}

class Plane {
  @MarkFunction('hi there')
  fly() {
    console.log('vrrrr');
  }
}
```

#### Versi 3: Class Decorator untuk Print Metadata
```typescript
function PrintMetadata(target: any) {
  // target = typeof Plane (constructor function)
  for (let key in target.prototype) {
    const secret = Reflect.getMetadata('secret', target.prototype, key);
    console.log(secret);
  }
}

@PrintMetadata
class Plane {
  @MarkFunction('hi there')
  fly() {
    console.log('vrrrr');
  }
}

// Output: hi there
```

#### Versi 4: Transform ke Router Pattern
```typescript
function Get(path: string) {
  return function (target: any, key: string, descriptor: PropertyDescriptor) {
    Reflect.defineMetadata('path', path, target, key);
  };
}

function Controller(target: any) {
  for (let key in target.prototype) {
    const path = Reflect.getMetadata('path', target.prototype, key);

    if (path) {
      // Register ke router
      // router.get(path, target.prototype[key]);
      console.log(`Route: GET ${path} → ${key}`);
    }
  }
}

@Controller
class AuthController {
  @Get('/login')
  login() {
    console.log('Login page');
  }
}

// Output: Route: GET /login → login
```

---

## 6. Referensi dari Context7

### 📚 **routing-controllers Implementation**

Dari TypeStack routing-controllers documentation:

#### Type Decorator Arguments
```typescript
// Class decorator receives constructor function
function Controller(prefix: string) {
  return function<T extends { new (): any }>(constructor: T) {
    // constructor adalah function yang bisa di-instantiate
    // constructor.prototype adalah prototype object
  };
}

// Method decorator receives prototype, key, descriptor
function Get(path: string) {
  return function (
    target: any,              // Class prototype
    key: string,              // Method name
    descriptor: PropertyDescriptor  // Method descriptor
  ) {
    // Store metadata di prototype
  };
}
```

#### Metadata Access Pattern
```typescript
// Dari routing-controllers source code pattern
function Controller(prefix: string) {
  return function(target: any) {
    // Get all metadata from prototype
    const routes = Reflect.getMetadata('routes', target.prototype) || [];

    routes.forEach((route: any) => {
      // Register each route
      router[route.method](prefix + route.path, route.handler);
    });
  };
}
```

---

## 7. Important Concepts

### 🔑 **Key Points:**

1. **Decorator Execution Order**
   - Method decorators: PERTAMA (bottom → top)
   - Class decorator: TERAKHIR
   - Class decorator bisa melihat semua metadata dari method decorators

2. **Prototype Access**
   - `target` di method decorator = `ClassName.prototype`
   - `target` di class decorator = `typeof ClassName` (constructor function)
   - `target.prototype` di class decorator = `ClassName.prototype`

3. **Metadata Storage Location**
   - Metadata di method: `Reflect.defineMetadata(key, value, prototype, methodName)`
   - Metadata di class: `Reflect.defineMetadata(key, value, constructor)`

4. **Loop Pattern**
   ```typescript
   for (let key in target.prototype) {
     // Skip constructor jika perlu
     if (key === 'constructor') continue;

     // Get metadata untuk property ini
     const metadata = Reflect.getMetadata('key', target.prototype, key);
   }
   ```

---

## 8. Roadmap ke Implementation

### 📌 **Dari Demo ke Real Implementation**

```
┌─────────────────────────────────────────────────────────────────────┐
│                    IMPLEMENTATION ROADMAP                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Video Ini (DEMO):                                                  │
│  ✅ MarkFunction decorator → metadata ke method                     │
│  ✅ PrintMetadata decorator → baca semua metadata                   │
│  ✅ Loop through prototype properties                               │
│                                                                      │
│  Next (REAL IMPLEMENTATION):                                        │
│  🎯 Get/Post/Put/Delete decorators → route metadata                 │
│  🎯 Use decorator → middleware metadata                             │
│  🎯 ValidateBody decorator → validation metadata                    │
│  🎯 Controller decorator → register ke Express router                │
│                                                                      │
│  Pattern yang SAMA, implementasi yang LEBIH KOMPLEKS!                │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 9. Summary

### ✅ **Yang Sudah Kita Pelajari:**

1. **Method Decorator with Metadata**
   - Attach metadata ke method menggunakan `Reflect.defineMetadata`
   - Gunakan decorator factory untuk custom values
   - Access metadata via `Reflect.getMetadata(target, key)`

2. **Class Decorator for Reading Metadata**
   - Loop through semua keys di `target.prototype`
   - Retrieve metadata dari setiap method
   - Perfect untuk decorator yang jalan terakhir

3. **Execution Order Guarantee**
   - Method decorators selalu jalan dulu
   - Class decorator jalan terakhir
   - Class decorator punya akses ke SEMUA metadata

4. **Pattern Blueprint**
   - Ini adalah blueprint untuk `@Get`, `@Post`, `@Controller`
   - Sama persis dengan yang akan kita implementasikan
   - Hanya beda nama dan kompleksitas

### 🚀 **Ready untuk Implementation!**

Di video berikutnya, kita akan mulai **implementasi nyata** untuk Express router dengan decorator system yang kita pelajari ini!

**Next:** Implementasi `@Get`, `@Post`, `@Use`, dan `@Controller` decorators! 🎯
