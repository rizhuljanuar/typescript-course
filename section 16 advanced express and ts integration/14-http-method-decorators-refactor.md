# Refactor HTTP Method Decorators dengan Factory Pattern

## 1. Inti Pembahasan (TL;DR)

Di video ini, instruktur menyelesaikan masalah terakhir: hanya ada decorator `@Get` tapi perlu decorator untuk semua HTTP methods (POST, PUT, DELETE, PATCH, dll). Solusinya:

1. **Tambahkan method metadata** - Selain path, simpan juga HTTP method (get, post, dll)
2. **Buat RouteBinder factory** - Higher-order function untuk generate decorators
3. **Generate semua decorators** - Get, Post, Put, Delete, Patch dengan satu fungsi
4. **Update controller decorator** - Baca method metadata untuk register ke router

**Hasil:** Semua HTTP method decorators available tanpa duplikasi kode! ✨

---

## 2. Visualisasi Konsep (Factory Pattern)

### 🎯 Masalah: Hanya Ada @Get Decorator

```
┌──────────────────────────────────────────────────────────────────────────┐
│              MASALAH: HANYA @GET, BUTUH @POST, @PUT, @DELETE            │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  SEBELUMNYA (Incomplete):                                                │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  routes.ts                                                         │  │
│  │                                                                     │  │
│  │  export function Get(path: string) {                              │  │
│  │    return function (target, key, descriptor) {                     │  │
│  │      Reflect.defineMetadata('path', path, target, key);           │  │
│  │      // Hanya simpan path!                                         │  │
│  │      // Tidak simpen method info!                                  │  │
│  │    };                                                              │  │
│  │  }                                                                  │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                          ↓                                               │
│  controller.ts:                                                         │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  const method = Reflect.getMetadata('method', target, key);        │  │
│  │  // method = undefined! Tidak ada metadata 'method'!               │  │
│  │                                                                     │  │
│  │  router.get(fullPath, handler);  // HARDCODED ke 'get'!            │  │
│  │  // Bagaimana dengan POST, PUT, DELETE?                           │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                          ↓                                               │
│  Masalah:                                                                 │
│  • Hanya bisa handle GET requests                                      │
│  • Harus hardcode 'get' di controller decorator                         │
│  • Tidak scalable untuk POST, PUT, DELETE, PATCH                       │
│  • Duplikasi jika copy-paste untuk setiap method                       │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### ✅ Solusi: RouteBinder Factory Pattern

```
┌──────────────────────────────────────────────────────────────────────────┐
│              SOLUSI: ROUTE BINDER FACTORY PATTERN                       │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  SESUDAHNYA (Complete & DRY):                                            │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  routes.ts                                                         │  │
│  │                                                                     │  │
│  │  // FACTORY FUNCTION                                               │  │
│  │  function routeBinder(method: string) {                           │  │
│  │    // method = 'get', 'post', 'put', 'delete', dll                 │  │
│  │    return function (path: string) {                               │  │
│  │      return function (target, key, descriptor) {                  │  │
│  │        Reflect.defineMetadata('path', path, target, key);         │  │
│  │        Reflect.defineMetadata('method', method, target, key);     │  │
│  │        // Simpan DUA metadata: path & method!                     │  │
│  │      };                                                            │  │
│  │    };                                                              │  │
│  │  }                                                                  │  │
│  │                                                                     │  │
│  │  // GENERATE ALL DECORATORS                                        │  │
│  │  export const Get = routeBinder('get');                            │  │
│  │  export const Post = routeBinder('post');                          │  │
│  │  export const Put = routeBinder('put');                            │  │
│  │  export const Delete = routeBinder('delete');                      │  │
│  │  export const Patch = routeBinder('patch');                        │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                          ↓                                               │
│  controller.ts:                                                         │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  const path = Reflect.getMetadata('path', target, key);           │  │
│  │  const method = Reflect.getMetadata('method', target, key);       │  │
│  │  // method = 'get', 'post', 'put', 'delete', 'patch'!             │  │
│  │                                                                     │  │
│  │  router[method](fullPath, handler);                               │  │
│  │  // Dynamic: router.get(), router.post(), dll!                    │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                          ↓                                               │
│  Keuntungan:                                                             │
│  • Satu fungsi generate SEMUA HTTP method decorators                    │
│  • Tidak ada duplikasi kode (DRY principle)                             │
│  • Mudah tambah method baru: tinggal tambah satu baris!                 │
│  • Metadata lengkap: path + method                                      │
│  • Dynamic router registration                                          │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### 🔄 Factory Function Execution Flow

```
┌──────────────────────────────────────────────────────────────────────────┐
│           ROUTE BINDER FACTORY EXECUTION FLOW                           │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  1. CODE DECORATION                                                     │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  @Get('/login')                                                    │  │
│  │  getLogin() { }                                                    │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                          ↓                                               │
│  2. DECORATOR RESOLUTION                                               │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  @Get adalah alias untuk routeBinder('get')                        │  │
│  │                                                                     │  │
│  │  export const Get = routeBinder('get');                            │  │
│  │  // routeBinder('get') dipanggil                                  │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                          ↓                                               │
│  3. FACTORY FUNCTION (routeBinder)                                     │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  function routeBinder(method: string) {                           │  │
│  │    // method = 'get' (ditutup dalam closure)                      │  │
│  │    return function (path: string) {                               │  │
│  │      // path = '/login' (ditutup dalam closure)                   │  │
│  │      return function (target, key, descriptor) {                  │  │
│  │        // Decorator function                                      │  │
│  │        Reflect.defineMetadata('path', path, target, key);         │  │
│  │        Reflect.defineMetadata('method', method, target, key);     │  │
│  │      };                                                            │  │
│  │    };                                                              │  │
│  │  }                                                                  │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                          ↓                                               │
│  4. FIRST RETURN: FACTORY DECORATOR                                    │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  routeBinder('get') returns:                                      │  │
│  │  function (path: string) { ... }                                   │  │
│  │                                                                     │  │
│  │  // Ini adalah @Get (decorator factory)                           │  │
│  │  // method = 'get' tertutup dalam closure                         │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                          ↓                                               │
│  5. SECOND RETURN: ACTUAL DECORATOR                                    │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  @Get('/login') means:                                            │  │
│  │  routeBinder('get')('/login') dipanggil                           │  │
│  │                                                                     │  │
│  │  Returns:                                                          │  │
│  │  function (target, key, descriptor) { ... }                        │  │
│  │                                                                     │  │
│  │  // Ini adalah actual decorator                                   │  │
│  │  // method = 'get' tertutup                                       │  │
│  │  // path = '/login' tertutup                                      │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                          ↓                                               │
│  6. METADATA SAVED                                                     │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  LoginController.prototype.getLogin [metadata]:                   │  │
│  │  ├─ path: '/login'                                                │  │
│  │  └─ method: 'get'                                                 │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                          ↓                                               │
│  7. CONTROLLER DECORATOR READS METADATA                                │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  const path = Reflect.getMetadata('path', target, key);           │  │
│  │  // '/login'                                                       │  │
│  │                                                                     │  │
│  │  const method = Reflect.getMetadata('method', target, key);       │  │
│  │  // 'get'                                                          │  │
│  │                                                                     │  │
│  │  router[method](fullPath, handler);                               │  │
│  │  // router.get('/auth/login', getLogin);                          │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### 📊 Perbandingan: Duplikasi vs Factory Pattern

```
┌──────────────────────────────────────────────────────────────────────────┐
│         DUPLIKASI (BAD) vs FACTORY PATTERN (GOOD)                       │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  BAD: Duplication untuk Setiap Method                                    │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  export function Get(path: string) {                              │  │
│  │    return function (target, key, descriptor) {                     │  │
│  │      Reflect.defineMetadata('path', path, target, key);           │  │
│  │      Reflect.defineMetadata('method', 'get', target, key);        │  │
│  │    };                                                              │  │
│  │  }                                                                  │  │
│  │                                                                     │  │
│  │  export function Post(path: string) {                             │  │
│  │    return function (target, key, descriptor) {                     │  │
│  │      Reflect.defineMetadata('path', path, target, key);           │  │
│  │      Reflect.defineMetadata('method', 'post', target, key);       │  │
│  │    };                                                              │  │
│  │  }                                                                  │  │
│  │                                                                     │  │
│  │  export function Put(path: string) {                              │  │
│  │    return function (target, key, descriptor) {                     │  │
│  │      Reflect.defineMetadata('path', path, target, key);           │  │
│  │      Reflect.defineMetadata('method', 'put', target, key);        │  │
│  │    };                                                              │  │
│  │  }                                                                  │  │
│  │                                                                     │  │
│  │  // ... ULANGI UNTUK DELETE, PATCH, OPTIONS, HEAD, DLL             │  │
│  │  // Total: ~50+ baris kode duplikat!                               │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                          ↓                                               │
│  GOOD: Factory Pattern (DRY)                                            │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  function routeBinder(method: string) {                           │  │
│  │    return function (path: string) {                               │  │
│  │      return function (target, key, descriptor) {                  │  │
│  │        Reflect.defineMetadata('path', path, target, key);         │  │
│  │        Reflect.defineMetadata('method', method, target, key);     │  │
│  │      };                                                            │  │
│  │    };                                                              │  │
│  │  }                                                                  │  │
│  │                                                                     │  │
│  │  export const Get = routeBinder('get');                            │  │
│  │  export const Post = routeBinder('post');                          │  │
│  │  export const Put = routeBinder('put');                            │  │
│  │  export const Delete = routeBinder('delete');                      │  │
│  │  export const Patch = routeBinder('patch');                        │  │
│  │  // ... Bisa tambah lebih banyak dengan 1 baris each               │  │
│  │  // Total: ~15 baris kode, maintainable!                          │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 📝 **Step 1: Tambahkan Method Metadata**

Instruktur mulai dengan menambahkan metadata untuk HTTP method:

#### File: `src/controllers/decorators/routes.ts` (Before)

```typescript
import 'reflect-metadata';

export function Get(path: string) {
  return function (
    target: any,
    key: string,
    descriptor: PropertyDescriptor
  ) {
    // Hanya simpan PATH metadata
    Reflect.defineMetadata('path', path, target, key);
    // ❌ Tidak simpen METHOD metadata!
  };
}
```

#### File: `src/controllers/decorators/routes.ts` (After - Manual Duplication)

```typescript
import 'reflect-metadata';

export function Get(path: string) {
  return function (
    target: any,
    key: string,
    descriptor: PropertyDescriptor
  ) {
    Reflect.defineMetadata('path', path, target, key);
    // ✅ Simpan METHOD metadata juga
    Reflect.defineMetadata('method', 'get', target, key);
  };
}

export function Post(path: string) {
  return function (
    target: any,
    key: string,
    descriptor: PropertyDescriptor
  ) {
    Reflect.defineMetadata('path', path, target, key);
    Reflect.defineMetadata('method', 'post', target, key);
  };
}

// ❌ MASALAH: Banyak duplikasi kode!
```

### 🏗️ **Step 2: Buat RouteBinder Factory Function**

Untuk menghindari duplikasi, instruktur membuat factory function:

#### File: `src/controllers/decorators/routes.ts` (Refactored)

```typescript
import 'reflect-metadata';

/**
 * RouteBinder Factory Function
 * 
 * Higher-order function yang menghasilkan decorator factories
 * untuk setiap HTTP method (get, post, put, delete, dll)
 * 
 * @param method - HTTP method name (get, post, put, delete, patch)
 * @returns Decorator factory function
 * 
 * Pattern: Factory Function → Decorator Factory → Decorator Function
 */
function routeBinder(method: string) {
  // ─────────────────────────────────────────────────────────
  // LEVEL 1: FACTORY FUNCTION
  //    Menerima method name sebagai argument
  //    Return decorator factory
  // ─────────────────────────────────────────────────────────
  
  return function (path: string) {
    // ─────────────────────────────────────────────────────────
    // LEVEL 2: DECORATOR FACTORY
    //    Menerima path sebagai argument
    //    Return actual decorator
    // ─────────────────────────────────────────────────────────
    
    return function (
      target: any,
      key: string,
      descriptor: PropertyDescriptor
    ) {
      // ─────────────────────────────────────────────────────────
      // LEVEL 3: ACTUAL DECORATOR
      //    Disimpan oleh metadata pada method
      // ─────────────────────────────────────────────────────────
      
      Reflect.defineMetadata('path', path, target, key);
      Reflect.defineMetadata('method', method, target, key);
      // ↑ 'method' diambil dari closure (routeBinder argument)
    };
  };
}

/**
 * CLOSURE EXPLANATION:
 * 
 * routeBinder('get') dipanggil:
 *  → method = 'get' tertutup dalam closure
 *  → Return decorator factory dengan method = 'get'
 * 
 * Decorator factory('/login') dipanggil:
 *  → path = '/login' tertutup dalam closure
 *  → Return decorator dengan:
 *     - method = 'get' (dari outer closure)
 *     - path = '/login' (dari inner closure)
 */
```

### 🎨 **Step 3: Generate Semua HTTP Method Decorators**

Setelah factory function dibuat, generate semua decorators:

#### File: `src/controllers/decorators/routes.ts` (Complete)

```typescript
import 'reflect-metadata';

// ─────────────────────────────────────────────────────────
// ROUTE BINDER FACTORY FUNCTION
//─────────────────────────────────────────────────────────

function routeBinder(method: string) {
  return function (path: string) {
    return function (
      target: any,
      key: string,
      descriptor: PropertyDescriptor
    ) {
      Reflect.defineMetadata('path', path, target, key);
      Reflect.defineMetadata('method', method, target, key);
    };
  };
}

// ─────────────────────────────────────────────────────────
// GENERATE ALL HTTP METHOD DECORATORS
//─────────────────────────────────────────────────────────

export const Get = routeBinder('get');
export const Post = routeBinder('post');
export const Put = routeBinder('put');
export const Delete = routeBinder('delete');
export const Patch = routeBinder('patch');

// Note: 'delete' is a reserved keyword in JavaScript
// So we use 'Delete' (capital D) for the export name

/**
 * PENJELASAN:
 * 
 * routeBinder('get') dipanggil:
 *  → Return decorator factory untuk GET requests
 *  → Simpan ke const Get
 * 
 * routeBinder('post') dipanggil:
 *  → Return decorator factory untuk POST requests
 *  → Simpan ke const Post
 * 
 * Dan seterusnya untuk setiap HTTP method...
 * 
 * Penggunaan:
 * @Get('/login')  → routeBinder('get')('/login')
 * @Post('/login') → routeBinder('post')('/login')
 */
```

### 🔄 **Step 4: Update Index File**

Tambahkan export ke decorators/index.ts:

#### File: `src/controllers/decorators/index.ts`

```typescript
// Export semua decorators dari controller.ts
export * from './controller';

// Export semua HTTP method decorators dari routes.ts
export * from './routes';

// Sekarang bisa:
// import { Get, Post, Put, Delete, Patch, Controller } from './decorators';
```

### ⚙️ **Step 5: Update Controller Decorator**

Controller decorator perlu membaca method metadata:

#### File: `src/controllers/decorators/controller.ts`

```typescript
import 'reflect-metadata';
import { AppRouter } from '../../AppRouter';

const PATH_METADATA_KEY = 'path';
const METHOD_METADATA_KEY = 'method';  // ← Tambahkan ini

export function Controller(routePrefix: string) {
  return function (target: Function) {
    const router = AppRouter.getInstance();
    
    for (let key in target.prototype) {
      const routeHandler = target.prototype[key];
      
      const path = Reflect.getMetadata(
        PATH_METADATA_KEY,
        target.prototype,
        key
      );
      
      if (!path) {
        continue;
      }
      
      // ─────────────────────────────────────────────────────────
      // BACA METHOD METADATA
      // ─────────────────────────────────────────────────────────
      
      const method = Reflect.getMetadata(
        METHOD_METADATA_KEY,
        target.prototype,
        key
      );
      // method = 'get', 'post', 'put', 'delete', 'patch'
      
      const fullPath = `${routePrefix}${path}`;
      
      // ─────────────────────────────────────────────────────────
      // DYNAMIC ROUTER REGISTRATION
      // ─────────────────────────────────────────────────────────
      
      router[method](fullPath, routeHandler);
      // Sebelumnya: router.get(fullPath, routeHandler);  ← HARDCODED
      // Sekarang: router[method](fullPath, routeHandler);  ← DYNAMIC
    }
  };
}
```

### 🧪 **Step 6: Testing dengan Berbagai HTTP Methods**

Buat test routes dengan berbagai methods:

#### File: `src/controllers/loginController.ts` (Extended)

```typescript
import { Request, Response } from 'express';
import { Controller, Get, Post, Put, Delete, Patch } from './decorators';

@Controller('auth')
class LoginController {
  
  // GET /auth/login - Tampilkan form
  @Get('/login')
  getLogin(req: Request, res: Response): void {
    res.send(`
      <!DOCTYPE html>
      <html>
      <head>
        <title>Login</title>
      </head>
      <body>
        <h1>Login Form</h1>
        <form method="POST" action="/auth/login">
          <input type="email" name="email" placeholder="Email" required />
          <input type="password" name="password" placeholder="Password" required />
          <button type="submit">Login</button>
        </form>
      </body>
      </html>
    `);
  }
  
  // POST /auth/login - Process login
  @Post('/login')
  postLogin(req: Request, res: Response): void {
    const { email, password } = req.body;
    res.send(`Login attempt for: ${email}`);
  }
  
  // PUT /auth/users - Update user
  @Put('/users/:id')
  putUser(req: Request, res: Response): void {
    const { id } = req.params;
    res.send(`Update user ${id}`);
  }
  
  // DELETE /auth/users/:id - Delete user
  @Delete('/users/:id')
  deleteUser(req: Request, res: Response): void {
    const { id } = req.params;
    res.send(`Delete user ${id}`);
  }
  
  // PATCH /auth/users/:id - Partial update
  @Patch('/users/:id')
  patchUser(req: Request, res: Response): void {
    const { id } = req.params;
    res.send(`Patch user ${id}`);
  }
}

export { LoginController };
```

### 🚀 **Step 7: Test Results**

Instruktur melakukan testing:

```bash
# Terminal
npm run dev
# Server starts successfully
```

**Test routes:**
- `GET http://localhost:3000/auth/login` ✅ Form displayed
- `POST http://localhost:3000/auth/login` ✅ Works
- `PUT http://localhost:3000/auth/users/1` ✅ Works
- `DELETE http://localhost:3000/auth/users/1` ✅ Works
- `PATCH http://localhost:3000/auth/users/1` ✅ Works

Semua HTTP methods berfungsi dengan satu factory function! 🎉

---

## 4. Bedah Kode & Pattern

### 🎯 **Anatomi RouteBinder Factory Function**

```typescript
function routeBinder(method: string) {
  // ─────────────────────────────────────────────────────────
  // LEVEL 1: FACTORY FUNCTION (HIGHER-ORDER FUNCTION #1)
  //    Purpose: Generate decorator factories
  //    Input: HTTP method name ('get', 'post', dll)
  //    Output: Decorator factory function
  // ─────────────────────────────────────────────────────────
  
  return function (path: string) {
    // ─────────────────────────────────────────────────────────
    // LEVEL 2: DECORATOR FACTORY (HIGHER-ORDER FUNCTION #2)
    //    Purpose: Generate actual decorators
    //    Input: Route path ('/login', '/users', dll)
    //    Output: Decorator function
    // ─────────────────────────────────────────────────────────
    
    return function (
      target: any,
      key: string,
      descriptor: PropertyDescriptor
    ) {
      // ─────────────────────────────────────────────────────────
      // LEVEL 3: ACTUAL DECORATOR
      //    Purpose: Store metadata on method
      //    Input: Method info (target, key, descriptor)
      //    Output: void (side effect: metadata storage)
      // ─────────────────────────────────────────────────────────
      
      Reflect.defineMetadata('path', path, target, key);
      Reflect.defineMetadata('method', method, target, key);
    };
  };
}

/**
 * THREE LEVELS OF FUNCTIONS:
 * 
 * Level 1: routeBinder('get')
 *   → Returns decorator factory specific to GET
 *   → Closes over: method = 'get'
 * 
 * Level 2: decoratorFactory('/login')
 *   → Returns actual decorator
 *   → Closes over: method = 'get', path = '/login'
 * 
 * Level 3: decorator(target, key, descriptor)
 *   → Stores metadata using closed-over values
 *   → No return value (side effect)
 */
```

### 🔍 **Memahami Closure dalam Factory Pattern**

```typescript
// ─────────────────────────────────────────────────────────
// CLOSURE CHAIN: SETIAP LEVEL TUTUP VARIABLES
//─────────────────────────────────────────────────────────

// STEP 1: routeBinder('get') dipanggil
const GetFactory = routeBinder('get');
// method = 'get' tertutup dalam closure GetFactory

// STEP 2: GetFactory('/login') dipanggil
const GetDecorator = GetFactory('/login');
// method = 'get' (dari outer closure)
// path = '/login' (ditutup dalam closure GetDecorator)

// STEP 3: GetDecorator(target, 'getLogin', descriptor) dipanggil
GetDecorator(LoginController.prototype, 'getLogin', descriptor);
// method = 'get' (dari closure chain)
// path = '/login' (dari closure chain)
// Metadata tersimpan:
// Reflect.defineMetadata('path', '/login', ...)
// Reflect.defineMetadata('method', 'get', ...)

// ─────────────────────────────────────────────────────────
// VISUALISASI CLOSURE
//─────────────────────────────────────────────────────────

routeBinder('get')(''/login')(target, 'getLogin', descriptor)
│                │         │
│                │         └─ Level 3: Decorator (closes over method, path)
│                └──────────── Level 2: Factory (closes over method)
└──────────────────────────── Level 1: Binder (creates method)
```

### 📊 **Perbandingan: Reserved Keywords**

```typescript
// ─────────────────────────────────────────────────────────
// RESERVED KEYWORDS DI JAVASCRIPT/TYPESCRIPT
//─────────────────────────────────────────────────────────

// ❌ ERROR: Tidak bisa gunakan 'delete' sebagai identifier
export const delete = routeBinder('delete');
// SyntaxError: Unexpected token 'delete'

// ✅ SOLUTION 1: Gunakan nama berbeda
export const Delete = routeBinder('delete');
// Capital 'D' - bukan reserved keyword

// ✅ SOLUTION 2: Escape dengan quotes (rare)
export const 'delete' = routeBinder('delete');
// Tidak disarankan - confusing syntax

// Reserved keywords yang perlu dihindari:
// - delete
// - class
// - return
// - if
// - for
// - while
// - dll

// HTTP methods yang safe:
const Get = routeBinder('get');       // ✅ Safe
const Post = routeBinder('post');     // ✅ Safe
const Put = routeBinder('put');       // ✅ Safe
const Patch = routeBinder('patch');   // ✅ Safe
const Delete = routeBinder('delete'); // ✅ Safe (capital D)
```

---

## 5. Referensi dari Context7

### 📚 **Decorator Factory dari TypeScript Docs**

Dari dokumentasi TypeScript resmi:

```typescript
// Decorator Factory Pattern
function color(value: string) {
  // Factory function - returns actual decorator
  return function (target) {
    // Actual decorator
    // do something with 'target' and 'value'...
  };
}

// Usage:
@class color('red')
class MyClass { }
```

**Poin penting:**
- Factory function returns decorator function
- Factory menerima arguments untuk configure decorator
- Decororator function diapply ke declaration
- Closure digunakan untuk capture factory arguments

### 💡 **Best Practice dari Context7:**

1. **Use Factory Functions for Configurability**
   ```typescript
   // GOOD - Factory dengan parameter
   function routeBinder(method: string) {
     return function (path: string) {
       return function (target, key, descriptor) {
         Reflect.defineMetadata('method', method, target, key);
       };
     };
   }
   
   // AVOID - Hardcoded values
   function Get(path: string) {
     return function (target, key, descriptor) {
       Reflect.defineMetadata('method', 'get', target, key);
       // Tidak reusable untuk POST, PUT, dll
     };
   }
   ```

2. **Higher-Order Functions untuk Reusability**
   ```typescript
   // GOOD - Single function generate multiple decorators
   const Get = routeBinder('get');
   const Post = routeBinder('post');
   const Put = routeBinder('put');
   
   // AVOID - Duplication
   function Get(path) { /* ... */ }
   function Post(path) { /* ... */ }
   function Put(path) { /* ... */ }
   ```

3. **Closure untuk State Preservation**
   ```typescript
   // GOOD - Closure preserve method
   function routeBinder(method: string) {
     return function (path: string) {
       return function (target, key, descriptor) {
         // method available from outer closure
         Reflect.defineMetadata('method', method, target, key);
       };
     };
   }
   ```

### 🏗️ **Decorator Factory Pattern**

Dari TypeScript Handbook tentang decorator factories:

```typescript
// Configurable decorator factory
function enumerable(value: boolean) {
  return function (target: any, propertyKey: string, descriptor: PropertyDescriptor) {
    descriptor.enumerable = value;
  };
}

class Greeter {
  @enumerable(false)
  greet() {
    return "Hello";
  }
}

// Pattern sama dengan routeBinder:
// - Factory function menerima config (value, method)
// - Returns decorator function
// - Decorator uses config value
```

---

## 6. Troubleshooting

### ⚠️ **Common Issues & Solutions**

#### Issue 1: Method Metadata Undefined

```typescript
// Problem:
// const method = Reflect.getMetadata('method', target, key);
// method = undefined

// Cause:
// Lupa define method metadata di decorator

// ❌ WRONG
export function Get(path: string) {
  return function (target, key, descriptor) {
    Reflect.defineMetadata('path', path, target, key);
    // Lupa method metadata!
  };
}

// ✅ CORRECT
export const Get = routeBinder('get');
// routeBinder defines both path AND method
```

#### Issue 2: Router[method] is Not a Function

```typescript
// Problem:
// router[method](fullPath, handler);
// TypeError: router[method] is not a function

// Cause:
// method value tidak valid atau router tidak punya method tersebut

// Checklist:
// 1. ✅ Apakah method value lowercase?
// 'get' ✅
// 'GET' ❌ (Express expects lowercase)

// 2. ✅ Apakah router object valid?
const router = AppRouter.getInstance();
// Should be Express Router

// 3. ✅ Apakah method exists di Express Router?
router.get   ✅
router.post  ✅
router.put   ✅
router.delete ✅
router.patch ✅
```

#### Issue 3: Reserved Keyword Error

```typescript
// Error:
// SyntaxError: Unexpected token 'delete'

// Problem:
// Menggunakan reserved keyword sebagai identifier

// ❌ WRONG
export const delete = routeBinder('delete');

// ✅ CORRECT
export const Delete = routeBinder('delete');
// Gunakan capital letter

// Other reserved keywords to avoid:
// export const class = ...  ❌
// export const return = ... ❌
// export const if = ...     ❌

// Safe alternatives:
// export const Class = ...
// export const Return = ...
// export const If = ...
```

#### Issue 4: Import Errors untuk Decorators

```typescript
// Error:
// Cannot find name 'Get'
// Cannot find name 'Post'

// Problem:
// Lupa export decorators dari routes.ts atau index.ts

// Checklist:
// 1. ✅ Apakah decorators di-export?
// routes.ts:
export const Get = routeBinder('get');
export const Post = routeBinder('post');

// 2. ✅ Apakah routes di-export di index.ts?
// decorators/index.ts:
export * from './routes';

// 3. ✅ Apakah import path benar?
import { Get, Post } from './decorators';
// Bukan:
import { Get, Post } from './decorators/routes';
```

#### Issue 5: Closure Variable Capturing

```typescript
// Problem:
// Semua decorators capture method value yang SAMA

// ❌ WRONG - Loop closure issue
const methods = ['get', 'post', 'put'];
for (const method of methods) {
  exports[method] = function(path) {
    return function(target, key, descriptor) {
      Reflect.defineMetadata('method', method, target, key);
      // 'method' mungkin 'put' untuk semua! (closure bug)
    };
  };
}

// ✅ CORRECT - Gunakan factory function
const Get = routeBinder('get');
const Post = routeBinder('post');
const Put = routeBinder('put');
// Setiap call capture method value yang unik
```

---

## 7. Status Implementasi

### ✅ **Yang Sudah Dilakukan di Video:**

1. **✅ Tambahkan Method Metadata**
   - Selain path, simpan juga HTTP method
   - `Reflect.defineMetadata('method', method, target, key)`

2. **✅ Buat RouteBinder Factory Function**
   - Higher-order function: 3 levels of functions
   - Closure untuk capture method dan path
   - Reusable untuk semua HTTP methods

3. **✅ Generate All HTTP Method Decorators**
   - Get, Post, Put, Delete, Patch
   - Export dari routes.ts
   - Add ke decorators/index.ts

4. **✅ Update Controller Decorator**
   - Baca method metadata
   - Dynamic router registration: `router[method]()`
   - Tidak hardcoded ke 'get'

5. **✅ Test Semua HTTP Methods**
   - GET, POST, PUT, DELETE, PATCH
   - Semua berfungsi dengan satu factory function

### 📊 **Progress:**

```
[████████████████████████████████] 95% Complete

✅ Cleanup & Setup
✅ LoginController Structure
✅ @Get Implementation (path only)
✅ @Controller Decorator Implementation
✅ Router Creation & Registration
✅ Singleton Pattern (AppRouter)
✅ Code Cleanup
✅ Barrel Export (index file)
✅ HTTP Method Metadata
✅ RouteBinder Factory Pattern
✅ All HTTP Methods (Get, Post, Put, Delete, Patch)
⏳ Final Testing & Validation
⏳ POST Request Testing (form submission)
⏳ Additional Features (middleware, validation)
```

---

## 8. Summary

### ✅ **Yang Sudah Dipelajari:**

1. **Factory Pattern untuk Decorators**
   - Higher-order functions untuk generate decorators
   - 3 levels: Factory → Decorator Factory → Decorator
   - Avoid code duplication (DRY principle)

2. **Closure dalam Factory Functions**
   - Setiap level tutup variables dari outer scope
   - method dan path captured dalam closure chain
   - Actual decorator gunakan closed-over values

3. **Method Metadata**
   - Simpan HTTP method metadata selain path
   - Dynamic router registration
   - Support semua HTTP methods (get, post, put, delete, patch)

4. **RouteBinder Implementation**
   - Single function generate semua decorators
   - `routeBinder(method)` → decorator factory
   - `@Get`, `@Post`, `@Put`, `@Delete`, `@Patch` exported

5. **Reserved Keywords**
   - `delete` adalah reserved keyword
   - Gunakan `Delete` (capital D)
   - Avoid other reserved keywords

### 🎯 **Konsep Kunci:**

- **Higher-Order Functions** - Functions that return functions
- **Factory Pattern** - Generate functions dynamically
- **Closure** - Variables captured from outer scope
- **DRY Principle** - Don't Repeat Yourself
- **Metadata** - Path + Method for complete routing info

### 🚀 **Next Steps:**

- Final testing dengan POST request (form submission)
- Tambahkan middleware decorators (@Use)
- Validation decorators (@ValidateBody)
- Error handling untuk decorators
- Complete documentation

**Progress hingga ini:** 95% complete - hampir selesai! 🎉

Sekarang kita punya complete decorator system untuk semua HTTP methods dengan kode yang clean dan maintainable! ✨
