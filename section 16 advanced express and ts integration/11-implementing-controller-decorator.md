# Implementasi Controller Decorator

## 1. Inti Pembahasan (TL;DR)

Di video ini, instruktur mulai **implementasi @Controller decorator** yang akan:
1. Menerima **route prefix** sebagai argument (contoh: `'/auth'`)
2. Iterate over semua properties di class prototype
3. Cek metadata yang disimpan oleh decorators lain (@Get, @Post, dll)
4. Associate route handlers dengan Express router

**Catatan penting:** Video berhenti di tengah implementasi - router belum dibuat dan belum di-export. Ini akan dilanjutkan di video berikutnya.

---

## 2. Visualisasi Konsep (Controller Decorator)

### 🎯 Alur Kerja @Controller Decorator

```
┌─────────────────────────────────────────────────────────────────────┐
│              @CONTROLLER DECORATOR FLOW                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  1. CODE:                                                          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  @Controller('auth')   ← Route Prefix                       │   │
│  │  class LoginController {                                     │   │
│  │    @Get('/login')       ← Method Route                      │   │
│  │    getLogin() { ... }                                       │   │
│  │                                                              │   │
│  │    @Post('/login')      ← Method Route                      │   │
│  │    postLogin() { ... }                                      │   │
│  │  }                                                           │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                          ↓                                          │
│  2. DECORATOR EXECUTION:                                          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  function Controller(routePrefix: string) {                 │   │
│  │    return function (target: Function) {                     │   │
│  │      // target = LoginController constructor                │   │
│  │      // routePrefix = 'auth'                                │   │
│  │      // Iterate over prototype properties                   │   │
│  │      for (let key in target.prototype) {                    │   │
│  │        // key = 'getLogin', 'postLogin'                    │   │
│  │        const routeHandler = target.prototype[key];          │   │
│  │        const path = Reflect.getMetadata('path',             │   │
│  │          target.prototype, key);  // '/login'               │   │
│  │        // Combine: prefix + path                            │   │
│  │        // '/auth' + '/login' = '/auth/login'                │   │
│  │      }                                                       │   │
│  │    }                                                          │   │
│  │  }                                                            │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                          ↓                                          │
│  3. ROUTER REGISTRATION (Next Video):                             │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  router.get('/auth/login', getLogin)                       │   │
│  │  router.post('/auth/login', postLogin)                     │   │
│  │  export router;                                             │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 📊 Perbandingan: Method Decorator vs Class Decorator

```
┌──────────────────────────────────────────────────────────────────────────┐
│                   METHOD vs CLASS DECORATOR                              │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  METHOD DECORATOR (e.g., @Get('/login'))                                 │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  Arguments:                                                         │  │
│  │  • target: Class Prototype (LoginController.prototype)             │  │
│  │  • key: Method Name ('getLogin')                                   │  │
│  │  • descriptor: PropertyDescriptor                                   │  │
│  │                                                                     │  │
│  │  Tugas: Store metadata pada method                                  │  │
│  │  Reflect.defineMetadata('path', '/login', target, key)             │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
│  CLASS DECORATOR (e.g., @Controller('auth'))                              │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  Arguments:                                                         │  │
│  │  • target: Constructor Function (LoginController)                  │  │
│  │                                                                     │  │
│  │  Tugas: Read metadata dari semua methods, register ke router        │  │
│  │  for (let key in target.prototype) {                                │  │
│  │    const path = Reflect.getMetadata('path', target.prototype, key)  │  │
│  │  }                                                                   │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### 🗂️ Struktur Prototype dan Constructor

```
┌──────────────────────────────────────────────────────────────────────────┐
│              CLASS PROTOTYPE vs CONSTRUCTOR                               │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  class LoginController {                                                  │
│    @Get('/login')                                                        │
│    getLogin() { }                                                        │
│  }                                                                        │
│                                                                           │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │  LoginController (Constructor Function)                            │  │
│  │  ← @Controller decorator menerima ini sebagai 'target'             │  │
│  │                                                                     │  │
│  │  Properties:                                                        │  │
│  │  • prototype: { ... }  ← Reference ke prototype object             │  │
│  │  • name: 'LoginController'                                         │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                              ↓                                            │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │  LoginController.prototype (Prototype Object)                     │  │
│  │  ← @Get decorator menerima ini sebagai 'target'                   │  │
│  │                                                                     │  │
│  │  Properties:                                                        │  │
│  │  • getLogin(): [Function]          ← Method definition             │  │
│  │  • getLogin [metadata]: {          ← Metadata disimpan di sini     │  │
│  │      path: '/login',                                              │  │
│  │      method: 'get'                                                │  │
│  │    }                                                               │  │
│  │                                                                     │  │
│  │  • postLogin(): [Function]                                        │  │
│  │  • postLogin [metadata]: {                                        │  │
│  │      path: '/login',                                              │  │
│  │      method: 'post'                                               │  │
│  │    }                                                               │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 📁 **Step 1: Buat File controller.ts**

Instruktur membuat file baru di folder `decorators/`:

```bash
src/controllers/decorators/
├── routes.ts         ← HTTP Method decorators (@Get, @Post, dll)
├── controller.ts     ← Class decorator (@Controller)  ← BARU!
└── ...
```

### 📝 **Step 2: Implementasi Dasar Controller Decorator**

#### File: `src/controllers/decorators/controller.ts`

```typescript
import 'reflect-metadata';
import { Router, RequestHandler } from 'express';

// Metadata key constants (harus sama dengan routes.ts)
const PATH_METADATA_KEY = 'path';
const METHOD_METADATA_KEY = 'method';

/**
 * Controller Decorator Factory
 * 
 * @param routePrefix - Prefix untuk semua routes di class ini
 * 
 * Contoh:
 * @Controller('auth')
 * class AuthController {
 *   @Get('/login')
 *   getLogin() { }  // Final route: /auth/login
 * }
 */
export function Controller(routePrefix: string) {
  // ─────────────────────────────────────────────────────────
  // 1. FACTORY FUNCTION (Outer Function)
  //    - Menerima routePrefix sebagai argument
  //    - Return decorator function
  // ─────────────────────────────────────────────────────────
  
  return function (target: Function) {
    // ─────────────────────────────────────────────────────────
    // 2. DECORATOR FUNCTION (Inner Function)
    //    - Dipanggil otomatis oleh TypeScript
    //    - Menerima constructor function
    // ─────────────────────────────────────────────────────────
    
    // target adalah constructor function (LoginController)
    // BUKAN prototype, tapi constructor itu sendiri!
    
    // ─────────────────────────────────────────────────────────
    // 3. ITERATE OVER PROTOTYPE PROPERTIES
    //    - Loop semua methods di class
    // ─────────────────────────────────────────────────────────
    
    for (let key in target.prototype) {
      // ─────────────────────────────────────────────────────────
      // key = nama method ('getLogin', 'postLogin', dll)
      // target.prototype[key] = method function itu sendiri
      // ─────────────────────────────────────────────────────────
      
      const routeHandler = target.prototype[key];
      
      // ─────────────────────────────────────────────────────────
      // 4. CHECK IF METHOD HAS METADATA
      //    - Cek apakah method ini punya 'path' metadata
      // ─────────────────────────────────────────────────────────
      
      const path = Reflect.getMetadata(
        PATH_METADATA_KEY,     // 'path'
        target.prototype,      // LoginController.prototype
        key                    // 'getLogin'
      );
      
      // Jika path undefined, skip method ini
      if (!path) {
        continue;
      }
      
      // ─────────────────────────────────────────────────────────
      // 5. GET HTTP METHOD METADATA
      //    - Baca HTTP method (get, post, put, delete)
      // ─────────────────────────────────────────────────────────
      
      const method = Reflect.getMetadata(
        METHOD_METADATA_KEY,   // 'method'
        target.prototype,      // LoginController.prototype
        key                    // 'getLogin'
      );
      
      // ─────────────────────────────────────────────────────────
      // 6. COMBINE PREFIX + PATH
      //    - routePrefix = 'auth'
      //    - path = '/login'
      //    - fullPath = '/auth/login'
      // ─────────────────────────────────────────────────────────
      
      const fullPath = routePrefix + path;
      
      // ─────────────────────────────────────────────────────────
      // 7. REGISTER TO ROUTER (Next Video!)
      //    - Belum diimplementasikan di video ini
      // ─────────────────────────────────────────────────────────
      
      // router[method](fullPath, routeHandler);
      // Contoh:
      // router.get('/auth/login', getLogin);
      // router.post('/auth/login', postLogin);
    }
  };
}
```

### 🔍 **Step 3: Memahami Constructor vs Prototype**

Ini adalah konsep **KRUSIAL** yang sering membingungkan:

```typescript
// CODE:
@Controller('auth')
class LoginController {
  @Get('/login')
  getLogin() { }
}

// APA YANG DITERIMA OLEH @CONTROLLER?
// ─────────────────────────────────────────────────────────────────────

// ❌ BUKAN prototype
// @Controller TIDAK menerima:
// target = LoginController.prototype

// ✅ BENAR: constructor function
// @Controller menerima:
// target = LoginController  (constructor function itu sendiri)

// KENAPA?
// ─────────────────────────────────────────────────────────────────────
// Decorator pada CLASS menerima constructor function
// Decorator pada METHOD menerima prototype
//
// @Controller('auth')
// class LoginController { }     ← target = LoginController (constructor)
//
// @Get('/login')
// getLogin() { }                ← target = LoginController.prototype
```

### 📊 **Perbandingan Target Argument**

```
┌──────────────────────────────────────────────────────────────────────────┐
│           APA YANG DITERIMA OLEH DECORATOR?                              │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  @Get('/login')                                                          │
│  getLogin() { }                                                          │
│                                                                           │
│  Decorator receives:                                                     │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  target: LoginController.prototype  ← OBJECT (prototype)           │  │
│  │  key: 'getLogin'                   ← STRING (method name)         │  │
│  │  descriptor: PropertyDescriptor     ← OBJECT                       │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
│  vs                                                                       │
│                                                                           │
│  @Controller('auth')                                                      │
│  class LoginController { }                                                │
│                                                                           │
│  Decorator receives:                                                     │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  target: LoginController            ← FUNCTION (constructor)       │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
│  💡 KEY INSIGHT:                                                          │
│  • Method decorator: menerima PROTOTYPE (tempat methods hidup)           │
│  • Class decorator: menerima CONSTRUCTOR (function yang membuat objek)   │
│  • Untuk access methods dari constructor: gunakan target.prototype       │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### 🔧 **Step 4: Import reflect-metadata**

Instruktur menunjukkan bahwa `reflect-metadata` perlu di-import di setiap file yang menggunakannya:

```typescript
// ❌ WRONG - Lupa import
export function Controller(prefix: string) {
  return function (target: Function) {
    const path = Reflect.getMetadata(...);  // Error!
  };
}

// ✅ CORRECT - Import reflect-metadata
import 'reflect-metadata';

export function Controller(prefix: string) {
  return function (target: Function) {
    const path = Reflect.getMetadata(...);  // Works!
  };
}
```

**Catatan dari instruktur:**
> "TypeScript mendeteksi bahwa kita meng-import reflect di file lain. Jika kita menghapus import tersebut, error akan muncul. Jadi, lebih baik import reflect di setiap file yang membutuhkannya."

---

## 4. Bedah Kode & Error

### 🎯 **Anatomi Controller Decorator**

```typescript
export function Controller(routePrefix: string) {
  // ─────────────────────────────────────────────────────────
  // 1. FACTORY FUNCTION
  //    routePrefix = 'auth' (contoh)
  // ─────────────────────────────────────────────────────────
  
  return function (target: Function) {
    // ─────────────────────────────────────────────────────────
    // 2. DECORATOR FUNCTION
    //    target = LoginController (constructor function)
    // ─────────────────────────────────────────────────────────
    
    for (let key in target.prototype) {
      // ─────────────────────────────────────────────────────────
      // 3. ITERATE PROTOTYPE
      //    Loop: 'getLogin', 'postLogin', dll
      // ─────────────────────────────────────────────────────────
      
      const routeHandler = target.prototype[key];
      // ─────────────────────────────────────────────────────────
      // routeHandler = function getLogin() { }
      // Ini adalah actual method yang akan di-register ke router
      // ─────────────────────────────────────────────────────────
      
      const path = Reflect.getMetadata(
        'path',
        target.prototype,
        key
      );
      // ─────────────────────────────────────────────────────────
      // Untuk method dengan @Get('/login'):
      // path = '/login'
      // 
      // Untuk method TANPA @Get decorator:
      // path = undefined
      // ─────────────────────────────────────────────────────────
      
      if (!path) {
        // Skip method tanpa metadata
        continue;
      }
      
      // --- NEXT VIDEO: Register ke Router ---
      // const fullPath = routePrefix + path;
      // router.get(fullPath, routeHandler);
    }
  };
}
```

### ⚠️ **Masalah di Video: Router Belum Dibuat**

Instruktur menyadari bahwa router belum ada:

> "The only question is what router we don't actually have like a router inside this file. So we need to make sure that we import express, create a router, associate all these different routes with it, and then eventually export it and associate it with our index.ts app."

**Status implementasi di video:**
- ✅ Iterate over prototype properties
- ✅ Read metadata from methods
- ❌ Create Express router
- ❌ Register routes to router
- ❌ Export router
- ❌ Connect to app in index.ts

**Next steps (untuk video berikutnya):**
1. Import Express dan create router
2. Register each route dengan method yang sesuai
3. Export router
4. Import di index.ts
5. Connect router ke app

### 🔍 **Contoh Penggunaan (Masa Depan)**

```typescript
// src/controllers/loginController.ts

import { Controller } from './decorators/controller';
import { Get, Post } from './decorators/routes';

@Controller('auth')  // Route prefix: /auth
class LoginController {
  
  @Get('/login')    // Method route: /login
  getLogin(req: Request, res: Response): void {
    res.send('Login Form');
  }
  // Final route: /auth/login
  
  @Post('/login')   // Method route: /login
  postLogin(req: Request, res: Response): void {
    res.send('Process Login');
  }
  // Final route: /auth/login
}

export { LoginController };
```

### 📋 **Flow Lengkap Implementation**

```typescript
// STEP 1: Apply decorators
@Controller('auth')
class LoginController {
  @Get('/login')
  getLogin() { }
}

// STEP 2: TypeScript executes decorators
// ─────────────────────────────────────────────────────────────────────

// 2a. @Get('/login') executes first
// Reflect.defineMetadata('path', '/login', LoginController.prototype, 'getLogin');
// Reflect.defineMetadata('method', 'get', LoginController.prototype, 'getLogin');

// 2b. @Controller('auth') executes next
// target = LoginController (constructor function)
// routePrefix = 'auth'

// STEP 3: Controller decorator iterates prototype
// ─────────────────────────────────────────────────────────────────────

for (let key in LoginController.prototype) {
  // key = 'getLogin'
  
  const routeHandler = LoginController.prototype.getLogin;
  // routeHandler = function getLogin() { }
  
  const path = Reflect.getMetadata('path', LoginController.prototype, 'getLogin');
  // path = '/login'
  
  const method = Reflect.getMetadata('method', LoginController.prototype, 'getLogin');
  // method = 'get'
  
  const fullPath = 'auth' + '/login';
  // fullPath = '/auth/login'
  
  // NEXT VIDEO:
  // router.get('/auth/login', getLogin);
}
```

---

## 5. Referensi dari Context7

### 📚 **Class Decorator Pattern dari TypeScript Docs**

Dari dokumentasi TypeScript resmi tentang class decorators:

```typescript
// Class decorator signature
function ClassDecorator<T extends Function>(target: T): T | void {
  // target: Constructor function
  // Return: Augmented constructor atau void
}

// Example: Logger decorator
function Logged(constructor: Function) {
  console.log(`Class ${constructor.name} was created`);
}

@Logged
class MyClass {
  // Output: "Class MyClass was created"
}
```

**Perbedaan dengan implementasi kita:**
- **TypeScript docs:** Decorator menerima constructor, tidak return apa-apa (void)
- **Kita:** Factory function yang return decorator function
- **Kita:** Perlu iterate over prototype untuk baca metadata methods

### 💡 **Best Practice dari Context7:**

1. **Type Annotation untuk Constructor**
   ```typescript
   // GOOD
   export function Controller(prefix: string) {
     return function (target: Function) { ... };
   }
   
   // BETTER - Generic constraint
   export function Controller(prefix: string) {
     return function <T extends Function>(target: T) { ... };
   }
   ```

2. **Use Constructor Prototype Property**
   ```typescript
   // GOOD
   for (let key in target.prototype) {
     const method = target.prototype[key];
   }
   
   // AVOID - tidak perlu new instance
   const instance = new target();
   for (let key in instance) { ... }
   ```

3. **Metadata Key Constants**
   ```typescript
   // GOOD - Centralized constants
   const PATH_KEY = 'custom:path';
   const METHOD_KEY = 'custom:method';
   
   // AVOID - hardcoded strings
   Reflect.getMetadata('path', ...);  // Bisa conflict
   ```

### 🏗️ **Pattern dari routing-controllers**

Dari source code TypeStack routing-controllers:

```typescript
// Simplified pattern dari routing-controllers
export function Controller(baseRoute: string) {
  return function (target: any) {
    // Dapatkan semua methods
    const methods = Object.getOwnPropertyNames(target.prototype);
    
    for (const method of methods) {
      // Baca metadata
      const routeMetadata = Reflect.getMetadata(
        ROUTE_METADATA_KEY,
        target.prototype,
        method
      );
      
      if (routeMetadata) {
        // Register ke router
        const fullPath = baseRoute + routeMetadata.path;
        router[routeMetadata.type](fullPath, target.prototype[method]);
      }
    }
  };
}
```

**Perbandingan:**
- **routing-controllers:** Use `Object.getOwnPropertyNames()` untuk methods
- **Kita:** Use `for...in loop` untuk properties
- **routing-controllers:** Lebih explicit tentang methods saja
- **Kita:** Lebih simple, tapi perlu filter untuk skip non-methods

---

## 6. Troubleshooting

### ⚠️ **Common Issues & Solutions**

#### Issue 1: "Cannot read property 'prototype' of undefined"

```typescript
// Error:
// Cannot read property 'prototype' of undefined

// Problem:
// Constructor function undefined (mungkin karena import/export issues)

// Checklist:
// 1. ✅ Apakah class di-export dengan benar?
class LoginController { }
export { LoginController };

// 2. ✅ Apakah decorator di-import dengan benar?
import { Controller } from './decorators/controller';

// 3. ✅ Apakah class di-decorate dengan benar?
@Controller('auth')
class LoginController { }  // ← Decorator sebelum class definition
```

#### Issue 2: Metadata Tidak Ditemukan

```typescript
// Problem:
// Reflect.getMetadata returns undefined

// Checklist:
// 1. ✅ Apakah reflect-metadata di-import?
import 'reflect-metadata';

// 2. ✅ Apakah metadata keys sama antar files?
// routes.ts:
const PATH_KEY = 'path';
Reflect.defineMetadata(PATH_KEY, path, target, key);

// controller.ts:
const PATH_KEY = 'path';  // ← Harus sama!
const path = Reflect.getMetadata(PATH_KEY, target.prototype, key);

// 3. ✅ Apakah @Get decorator dijalankan SEBELUM @Controller?
// Yes! TypeScript menjamin urutan ini:
// 1. @Get('/login') executes
// 2. @Controller('auth') executes
```

#### Issue 3: TypeScript Error pada Function Type

```typescript
// Error:
// Parameter 'target' implicitly has an 'any' type.

// ❌ WRONG
export function Controller(prefix: string) {
  return function (target) { // No type!
    ...
  };
}

// ✅ CORRECT
export function Controller(prefix: string) {
  return function (target: Function) { // Explicit type
    ...
  };
}

// ✅ BETTER - Generic dengan constraint
export function Controller(prefix: string) {
  return function <T extends Function>(target: T): T | void {
    // Return augmented constructor atau void
    ...
  };
}
```

#### Issue 4: Loop Iterating Over Inherited Properties

```typescript
// Problem:
// for...in loop akan iterate inherited properties juga

// Example:
class BaseController {
  log() { }  // Inherited method
}

@Controller('auth')
class LoginController extends BaseController {
  @Get('/login')
  getLogin() { }
}

// Loop akan menghasilkan:
// - 'getLogin' ← punya metadata
// - 'log' ← TIDAK punya metadata (inherited)

// Solution:
// Check untuk skip non-own properties:
for (let key in target.prototype) {
  if (!target.prototype.hasOwnProperty(key)) {
    continue;  // Skip inherited
  }
  
  // Atau check apakah metadata exists:
  const path = Reflect.getMetadata('path', target.prototype, key);
  if (!path) {
    continue;  // Skip methods tanpa @Get/@Post decorator
  }
  
  // Process route...
}
```

---

## 7. Status Implementasi

### ✅ **Yang Sudah Dilakukan di Video:**

1. **✅ Buat controller.ts File**
   - Location: `src/controllers/decorators/controller.ts`
   - Export `Controller` factory function

2. **✅ Implementasi Decorator Signature**
   ```typescript
   export function Controller(routePrefix: string) {
     return function (target: Function) { ... };
   }
   ```

3. **✅ Iterate Over Prototype Properties**
   ```typescript
   for (let key in target.prototype) {
     const routeHandler = target.prototype[key];
     ...
   }
   ```

4. **✅ Read Metadata from Methods**
   ```typescript
   const path = Reflect.getMetadata('path', target.prototype, key);
   const method = Reflect.getMetadata('method', target.prototype, key);
   ```

5. **✅ Filter Methods Without Metadata**
   ```typescript
   if (!path) {
     continue;  // Skip methods without @Get/@Post decorators
   }
   ```

### ❌ **Yang Belum Dilakukan (Next Video):**

1. **❌ Import Express and Create Router**
   ```typescript
   import express, { Router } from 'express';
   const router = Router();
   ```

2. **❌ Register Routes to Router**
   ```typescript
   router[method](fullPath, routeHandler);
   // router.get('/auth/login', getLogin);
   ```

3. **❌ Export Router**
   ```typescript
   export { router };
   ```

4. **❌ Connect to App in index.ts**
   ```typescript
   import { router as loginRouter } from './controllers/loginController';
   app.use(loginRouter);
   ```

### 📊 **Progress:**

```
[████████████████████████░░░░] 75% Complete

✅ Cleanup & Setup
✅ LoginController Structure
✅ @Get, @Post, @Put, @Delete Implementation
✅ @Controller Decorator Signature
✅ Iterate Prototype Properties
✅ Read Metadata from Methods
⏳ Create Express Router (NEXT VIDEO)
⏳ Register Routes to Router (NEXT VIDEO)
⏳ Export Router (NEXT VIDEO)
⏳ Connect to App (NEXT VIDEO)
⏳ Test Complete Flow
```

---

## 8. Preview Next Steps

### 📌 **Apa yang Akan Datang di Video Berikutnya:**

Instruktur menyimpulkan video ini dengan mengatakan:

> "So let's take a quick pause right here. We'll come back the next video and create that router inside of here. So I'll see you in just a minute."

**Implementasi selanjutnya:**

```typescript
// src/controllers/decorators/controller.ts (Next Video)

import 'reflect-metadata';
import express, { Router, RequestHandler } from 'express';

const PATH_METADATA_KEY = 'path';
const METHOD_METADATA_KEY = 'method';

export function Controller(routePrefix: string) {
  return function (target: Function) {
    // ─────────────────────────────────────────────────────────
    // CREATE ROUTER
    // ─────────────────────────────────────────────────────────
    
    const router = Router();
    
    for (let key in target.prototype) {
      const routeHandler: RequestHandler = target.prototype[key];
      
      const path = Reflect.getMetadata(
        PATH_METADATA_KEY,
        target.prototype,
        key
      );
      
      if (!path) {
        continue;
      }
      
      const method = Reflect.getMetadata(
        METHOD_METADATA_KEY,
        target.prototype,
        key
      );
      
      // ─────────────────────────────────────────────────────────
      // COMBINE PREFIX + PATH
      // ─────────────────────────────────────────────────────────
      
      const fullPath = routePrefix + path;
      
      // ─────────────────────────────────────────────────────────
      // REGISTER TO ROUTER
      // ─────────────────────────────────────────────────────────
      
      router[method](fullPath, routeHandler);
      // router.get('/auth/login', getLogin);
    }
    
    // ─────────────────────────────────────────────────────────
    // EXPORT ROUTER
    // ─────────────────────────────────────────────────────────
    
    return router;
  };
}
```

**Lalu di index.ts:**

```typescript
// src/index.ts

import express from 'express';
import { LoginController } from './controllers/loginController';

const app = express();

// ─────────────────────────────────────────────────────────
// CONNECT CONTROLLER ROUTER TO APP
// ─────────────────────────────────────────────────────────

const loginRouter = new LoginController();  // Trigger @Controller decorator
app.use(loginRouter);  // Connect router ke app

app.listen(3000, () => {
  console.log('Server running on port 3000');
});
```

**Flow lengkap:**
1. `new LoginController()` triggers @Controller decorator
2. @Controller creates Express router
3. @Controller registers all routes from metadata
4. @Controller returns router
5. `app.use(router)` connects router ke app
6. Routes now accessible: GET /auth/login, POST /auth/login, dll

---

## 9. Summary

### ✅ **Yang Sudah Dipelajari:**

1. **Controller Decorator Pattern**
   - Factory function yang menerima route prefix
   - Return decorator function yang menerima constructor
   - Iterate prototype properties untuk baca metadata

2. **Constructor vs Prototype**
   - Class decorator menerima constructor function
   - Method decorator menerima prototype
   - Access methods via `target.prototype[key]`

3. **Metadata Reading**
   - `Reflect.getMetadata(key, target, propertyKey)`
   - Filter methods tanpa metadata
   - Combine prefix dengan path untuk full route

4. **reflect-metadata Import**
   - Wajib di-import di setiap file yang membutuhkan
   - TypeScript tidak otomatis share imports antar files

### 🎯 **Konsep Kunci:**

- **@Controller decorator** adalah "metadata consumer"
- **@Get/@Post decorators** adalah "metadata producers"
- **Decorator execution order:** Methods → Class
- **Prototype iteration:** Filter methods dengan metadata

### 🚀 **Next Steps:**

- Create Express router dalam controller decorator
- Register routes dengan dynamic method calls
- Export router dari controller decorator
- Connect router ke Express app di index.ts
- Test complete routing system

**Progress hingga ini:** 75% complete - hampir selesai! 🎉
