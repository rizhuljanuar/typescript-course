# Implementasi @Get Decorator

## 1. Inti Pembahasan (TL;DR)

Di video ini, instruktur mulai **implementasi @Get decorator** yang sesungguhnya. Langkah-langkahnya:
1. Membuat file `routes.ts` di folder `decorators/` untuk semua HTTP method decorators
2. Install `reflect-metadata` package di Express project
3. Enable `experimentalDecorators` dan `emitDecoratorMetadata` di `tsconfig.json`
4. Implement `@Get` decorator factory yang menyimpan path metadata ke method

---

## 2. Visualisasi Konsep (Decorator Implementation)

### 🎯 Alur Kerja @Get Decorator

```
┌─────────────────────────────────────────────────────────────────────┐
│              @GET DECORATOR IMPLEMENTATION                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  1. CODE:                                                          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  @Get('/login')                                            │   │
│  │  getLogin(req, res) { ... }                                 │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                          ↓                                          │
│  2. DECORATOR EXECUTION:                                          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  function Get(path: string) {                               │   │
│  │    return function (                                         │   │
│  │      target: any,          // LoginController.prototype     │   │
│  │      key: string,          // 'getLogin'                    │   │
│  │      descriptor: PropertyDescriptor                         │   │
│  │    ) {                                                       │   │
│  │      Reflect.defineMetadata(                                │   │
│  │        'path',             // Metadata key                  │   │
│  │        '/login',           // Path value                    │   │
│  │        target,             // LoginController.prototype     │   │
│  │        key                 // 'getLogin'                    │   │
│  │      );                                                    │   │
│  │    }                                                        │   │
│  │  }                                                          │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                          ↓                                          │
│  3. METADATA STORED:                                               │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  LoginController.prototype.getLogin [metadata]:            │   │
│  │   └── path: '/login'                                        │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                          ↓                                          │
│  4. CONTROLLER DECORATOR (nanti):                                 │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  @Controller('auth')                                         │   │
│  │  → Baca metadata dari semua methods                          │   │
│  │  → Register ke router: router.get('/auth/login', handler)   │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 📁 Struktur File Decorators

```
┌─────────────────────────────────────────────────────────────────────┐
│              DECORATORS FILE ORGANIZATION                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  src/controllers/decorators/                                        │
│  ├── routes.ts              ← HTTP Method Decorators                │
│  │   ├─ @Get()                                               │   │
│  │   ├─ @Post()                                              │   │
│  │   ├─ @Put()                                               │   │
│  │   └─ @Delete()                                            │   │
│  │                                                              │   │
│  ├── controller.ts          ← Class Decorator                     │
│  │   └─ @Controller()                                       │   │
│  │                                                              │   │
│  ├── use.ts                ← Middleware Decorator                  │
│  │   └─ @Use()                                               │   │
│  │                                                              │   │
│  └── validateBody.ts        ← Validation Decorator                 │
│      └─ @ValidateBody()                                      │   │
│                                                                      │
│  File ini akan di-import di controllers:                            │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  import { Get, Post } from './decorators/routes';           │   │
│  │  import { Controller } from './decorators/controller';       │   │
│  │  import { Use } from './decorators/use';                     │   │
│  │  import { ValidateBody } from './decorators/validateBody';   │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 📦 **Step 1: Install reflect-metadata**

```bash
# Stop server (jika running)
# Ctrl+C

# Install reflect-metadata package
npm install reflect-metadata

# Restart server
npm start
# atau
npm run dev
```

**Kenapa perlu install?**
- `reflect-metadata` bukan built-in package
- Polyfill untuk Reflect Metadata API
- Wajib untuk decorator metadata system

### ⚙️ **Step 2: Configure tsconfig.json**

Pastikan settings ini aktif:

```json
{
  "compilerOptions": {
    /* Language and Environment */
    "target": "es5",
    
    /* Decorators - WAJIB! */
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    
    /* Other options... */
    "module": "commonjs",
    "lib": ["es6"],
    "outDir": "./dist",
    "rootDir": "./src"
  }
}
```

**Penjelasan:**
- `experimentalDecorators`: Enable decorator syntax
- `emitDecoratorMetadata`: Emit type information sebagai metadata
- Keduanya WAJIB untuk decorator system kita!

### 📝 **Step 3: Create routes.ts File**

#### File: `src/controllers/decorators/routes.ts`

```typescript
import 'reflect-metadata';

// Metadata key constants
const PATH_METADATA_KEY = 'path';
const METHOD_METADATA_KEY = 'method';

// Factory decorator untuk GET requests
export function Get(path: string) {
  // Return decorator function
  return function (
    target: any,              // Class prototype (Controller.prototype)
    key: string,              // Method name ('getLogin', 'postLogin', dll)
    descriptor: PropertyDescriptor  // Method descriptor (tidak dipakai sekarang)
  ) {
    // Define metadata: HTTP method = 'get'
    Reflect.defineMetadata(
      METHOD_METADATA_KEY,
      'get',
      target,
      key
    );

    // Define metadata: path
    Reflect.defineMetadata(
      PATH_METADATA_KEY,
      path,
      target,
      key
    );
  };
}

// Factory decorator untuk POST requests
export function Post(path: string) {
  return function (
    target: any,
    key: string,
    descriptor: PropertyDescriptor
  ) {
    Reflect.defineMetadata(METHOD_METADATA_KEY, 'post', target, key);
    Reflect.defineMetadata(PATH_METADATA_KEY, path, target, key);
  };
}

// Factory decorator untuk PUT requests
export function Put(path: string) {
  return function (
    target: any,
    key: string,
    descriptor: PropertyDescriptor
  ) {
    Reflect.defineMetadata(METHOD_METADATA_KEY, 'put', target, key);
    Reflect.defineMetadata(PATH_METADATA_KEY, path, target, key);
  };
}

// Factory decorator untuk DELETE requests
export function Delete(path: string) {
  return function (
    target: any,
    key: string,
    descriptor: PropertyDescriptor
  ) {
    Reflect.defineMetadata(METHOD_METADATA_KEY, 'delete', target, key);
    Reflect.defineMetadata(PATH_METADATA_KEY, path, target, key);
  };
}
```

### 📋 **Step 4: Update LoginController**

#### File: `src/controllers/loginController.ts`

```typescript
import { Request, Response } from 'express';
import { Get } from './decorators/routes'; // Import @Get decorator
// import { Controller } from './decorators/controller'; // Akan diimplementasikan nanti

// @Controller('') // Stub untuk now
class LoginController {
  @Get('/login') // Decorator: GET /login
  getLogin(req: Request, res: Response): void {
    res.send(`
      <!DOCTYPE html>
      <html>
      <head>
        <title>Login</title>
        <style>
          body { font-family: Arial; padding: 20px; }
          input { display: block; margin: 10px 0; padding: 8px; }
          button { padding: 10px 20px; }
        </style>
      </head>
      <body>
        <h1>Login Page</h1>
        <form method="POST" action="/login">
          <div>
            <label for="email">Email:</label>
            <input 
              type="email" 
              id="email" 
              name="email" 
              required 
              placeholder="test@test.com"
            />
          </div>
          <div>
            <label for="password">Password:</label>
            <input 
              type="password" 
              id="password" 
              name="password" 
              required 
              placeholder="password"
            />
          </div>
          <button type="submit">Login</button>
        </form>
        <p>Use: test@test.com / password</p>
      </body>
      </html>
    `);
  }
}

export { LoginController };
```

---

## 4. Bedah Kode & Implementasi

### 🎯 **Anatomi @Get Decorator**

```typescript
export function Get(path: string) {
  // ─────────────────────────────────────────────────────────
  // 1. FACTORY FUNCTION (Outer Function)
  //    - Menerima path sebagai argument
  //    - Return decorator function
  // ─────────────────────────────────────────────────────────
  
  return function (
    // ─────────────────────────────────────────────────────────
    // 2. DECORATOR FUNCTION (Inner Function)
    //    - Dipanggil otomatis oleh TypeScript
    //    - Menerima 3 arguments dari decorator system
    // ─────────────────────────────────────────────────────────
    
    target: any,
    // ─────────────────────────────────────────────────────────
    // • target: Class prototype
    //   - Untung @Get('/login'), ini = LoginController.prototype
    //   - Bukan instance, tapi prototype object
    // ─────────────────────────────────────────────────────────
    
    key: string,
    // ─────────────────────────────────────────────────────────
    // • key: Method name
    //   - Untung @Get('/login'), ini = 'getLogin'
    //   - Nama method yang didekorasi
    // ─────────────────────────────────────────────────────────
    
    descriptor: PropertyDescriptor
    // ─────────────────────────────────────────────────────────
    // • descriptor: Method property descriptor
    //   - Berisi: value, writable, enumerable, configurable
    //   - Tidak dipakai di implementasi ini, tapi required
    // ─────────────────────────────────────────────────────────
  ) {
    // ─────────────────────────────────────────────────────────
    // 3. METADATA STORAGE
    //    - Simpan informasi route ke metadata
    // ─────────────────────────────────────────────────────────
    
    Reflect.defineMetadata(
      'path',              // Metadata key
      path,                // Metadata value (='/login')
      target,              // Target object (LoginController.prototype)
      key                  // Property key ('getLogin')
    );
  };
}
```

### 🔄 **Proses Eksekusi @Get('/login')**

```typescript
// CODE:
@Controller('')
class LoginController {
  @Get('/login')
  getLogin(req: Request, res: Response): void {
    res.send('...');
  }
}

// EXECUTION FLOW:
// ─────────────────────────────────────────────────────────────────────

// 1. Class definition di-parse
//    TypeScript melihat decorator @Get('/login')

// 2. Get('/login') dijalankan (Factory Function)
//    → Return decorator function dengan path = '/login' tertutup

// 3. Decorator function dijalankan
//    Arguments:
//    - target = LoginController.prototype
//    - key = 'getLogin'
//    - descriptor = { value: [Function: getLogin], ... }

// 4. Reflect.defineMetadata dipanggil
//    Reflect.defineMetadata(
//      'path',
//      '/login',
//      LoginController.prototype,
//      'getLogin'
//    );

// 5. Metadata tersimpan
//    LoginController.prototype.getLogin [metadata]:
//      └── path: '/login'

// 6. Method definition selesai
//    getLogin() adalah method normal dengan metadata tersembunyi
```

---

## 5. Referensi dari Context7

### 📚 **routing-controllers Implementation**

Dari TypeStack routing-controllers source:

```typescript
// Simplified pattern dari routing-controllers
export function Get(path: string) {
  return function (object: Object, methodName: string, descriptor: PropertyDescriptor) {
    // Simpan route metadata
    Reflect.defineMetadata(
      ROUTE_METADATA_KEY,           // Key khusus routing-controllers
      {
        type: 'get',                // HTTP method
        target: object,             // Target prototype
        methodName: methodName,     // Method name
        path: path                  // Route path
      },
      object.constructor,           // Constructor function
      methodName                    // Method name
    );
  };
}
```

**Perbedaan Implementasi:**
- **routing-controllers:** Simpan object kompleks dengan type, target, methodName, path
- **Kita:** Simpan simple key-value pairs (method: 'get', path: '/login')
- **Routing-controllers:** More robust, kita: simpler untuk learning

### 💡 **Best Practice dari Context7:**

1. **Use Constant Keys**
   ```typescript
   // GOOD
   const ROUTES_KEY = 'custom:routes';
   const PATH_KEY = 'custom:path';
   
   // AVOID
   Reflect.defineMetadata('path', ...); // Bisa conflict
   ```

2. **Namespace Custom Keys**
   ```typescript
   // GOOD - prefixed dengan 'custom:'
   Reflect.defineMetadata('custom:path', path, target, key);
   
   // AVOID - generic key
   Reflect.defineMetadata('path', path, target, key);
   ```

3. **Type Safety untuk Decorator Arguments**
   ```typescript
   // GOOD
   export function Get(path: string) {
     return function (
       target: any,
       key: string,
       descriptor: PropertyDescriptor
     ) { ... };
   }
   
   // AVOID - tanpa types
   export function Get(path) {
     return function (target, key, descriptor) { ... };
   }
   ```

---

## 6. Penggunaan di LoginController

### 📝 **Complete Example dengan Type Annotations**

```typescript
// src/controllers/loginController.ts

import { Request, Response } from 'express';
import { Get } from './decorators/routes';

// Stub @Controller (akan diimplementasikan nanti)
function Controller(prefix: string) {
  return function (target: any) {
    console.log(`Controller prefix: ${prefix}`);
  };
}

@Controller('') // Prefix kosong untuk root routes
class LoginController {
  // GET /login - Tampilkan login form
  @Get('/login')
  getLogin(req: Request, res: Response): void {
    const form = `
      <!DOCTYPE html>
      <html lang="en">
      <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Login</title>
        <style>
          * { box-sizing: border-box; margin: 0; padding: 0; }
          body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
          }
          .login-card {
            background: white;
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.2);
            width: 100%;
            max-width: 400px;
          }
          h1 {
            text-align: center;
            color: #333;
            margin-bottom: 1.5rem;
          }
          .form-group {
            margin-bottom: 1rem;
          }
          label {
            display: block;
            margin-bottom: 0.5rem;
            color: #555;
            font-weight: 500;
          }
          input {
            width: 100%;
            padding: 0.75rem;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 1rem;
          }
          input:focus {
            outline: none;
            border-color: #667eea;
          }
          button {
            width: 100%;
            padding: 0.75rem;
            background: #667eea;
            color: white;
            border: none;
            border-radius: 5px;
            font-size: 1rem;
            cursor: pointer;
            margin-top: 1rem;
          }
          button:hover {
            background: #5568d3;
          }
          .hint {
            text-align: center;
            margin-top: 1rem;
            color: #666;
            font-size: 0.875rem;
          }
        </style>
      </head>
      <body>
        <div class="login-card">
          <h1>Login</h1>
          <form method="POST" action="/login">
            <div class="form-group">
              <label for="email">Email:</label>
              <input 
                type="email" 
                id="email" 
                name="email" 
                required 
                autocomplete="email"
                placeholder="test@test.com"
              />
            </div>
            <div class="form-group">
              <label for="password">Password:</label>
              <input 
                type="password" 
                id="password" 
                name="password" 
                required 
                autocomplete="current-password"
                placeholder="password"
              />
            </div>
            <button type="submit">Sign In</button>
          </form>
          <p class="hint">
            💡 Use: <strong>test@test.com</strong> / <strong>password</strong>
          </p>
        </div>
      </body>
      </html>
    `;
    
    res.send(form);
  }
}

export { LoginController };
```

---

## 7. Troubleshooting

### ⚠️ **Common Issues & Solutions**

#### Issue 1: "Cannot find name 'Reflect'"

```typescript
// Error:
// Cannot find name 'Reflect'. Do you need to install type definitions for reflect-metadata?

// ❌ WRONG - Lupa import
// export function Get(path: string) { ... }

// ✅ CORRECT - Import reflect-metadata
import 'reflect-metadata';

export function Get(path: string) { ... }
```

#### Issue 2: Decorator Not Executing

```typescript
// Problem: Metadata tidak tersimpan

// Checklist:
// 1. ✅ Apakah sudah import 'reflect-metadata'?
import 'reflect-metadata';

// 2. ✅ Apakah experimentalDecorators enabled di tsconfig.json?
// "experimentalDecorators": true

// 3. ✅ Apakah emitDecoratorMetadata enabled?
// "emitDecoratorMetadata": true

// 4. ✅ Apakah decorator di-import dengan benar?
import { Get } from './decorators/routes';

// 5. ✅ Apakah syntax decorator benar?
@Get('/login') // ← Sebelum method definition
getLogin() { ... }
```

#### Issue 3: TypeScript Errors pada PropertyDescriptor

```typescript
// Error:
// Parameter 'descriptor' implicitly has an 'any' type.

// ❌ WRONG
export function Get(path: string) {
  return function (target: any, key: string, descriptor) { // No type!
    ...
  };
}

// ✅ CORRECT - Import dari TypeScript
import 'reflect-metadata';

export function Get(path: string) {
  return function (
    target: any,
    key: string,
    descriptor: PropertyDescriptor  // ← TypeScript built-in type
  ) {
    ...
  };
}
```

---

## 8. Summary

### ✅ **Yang Sudah Dilakukan:**

1. **✅ Install Dependencies**
   - `npm install reflect-metadata`
   - Setup complete untuk metadata system

2. **✅ Configure TypeScript**
   - `experimentalDecorators: true`
   - `emitDecoratorMetadata: true`
   - Ready untuk decorator support

3. **✅ Create routes.ts**
   - Implement `@Get(path)` decorator
   - Store metadata: HTTP method + path
   - Foundation untuk @Post, @Put, @Delete

4. **✅ Update LoginController**
   - Import @Get decorator
   - Apply to getLogin method
   - Error-free compilation

5. **✅ Metadata Storage**
   - Path disimpan: `LoginController.prototype.getLogin [metadata].path = '/login'`
   - Method disimpan: `LoginController.prototype.getLogin [metadata].method = 'get'`
   - Siap dibaca oleh @Controller decorator nanti

### 🎯 **Next Steps:**

- Implementasi `@Post`, `@Put`, `@Delete` decorators
- Implementasi `@Controller` decorator untuk baca metadata
- Connect ke Express router
- Test complete flow

### 🚀 **Progress:**

```
[███████████████░░░░░░░] 60% Complete

✅ Cleanup & Setup
✅ LoginController Structure
✅ @Get Implementation
⏳ @Post, @Put, @Delete
⏳ @Controller Implementation
⏳ Connect to Router
⏳ Test Complete Flow
```

---

## 9. Preview Next Steps

### 📌 **Apa yang Akan Datang:**

```typescript
// Rencana implementation lengkap:

// 1. HTTP Method Decorators (routes.ts)
export function Get(path: string) { ... }
export function Post(path: string) { ... }
export function Put(path: string) { ... }
export function Delete(path: string) { ... }

// 2. Controller Decorator (controller.ts)
export function Controller(prefix: string) {
  return function(target: any) {
    // Baca semua metadata
    // Register ke Express router
  };
}

// 3. Usage di Controller
@Controller('/auth')
class LoginController {
  @Get('/login')
  getLogin(req: Request, res: Response): void {
    res.send('Login Form');
  }

  @Post('/login')
  postLogin(req: Request, res: Response): void {
    res.send('Process Login');
  }
}
```

**Next:** Implementasi @Controller decorator yang membaca metadata dan register ke router! 🎯
