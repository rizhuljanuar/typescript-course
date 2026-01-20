# @Use Middleware Decorator Implementation

## 1. Inti Pembahasan (TL;DR)

Di video ini, instruktur mengimplementasikan **@Use decorator** untuk menyambungkan middleware ke request handler:
1. **Buat @Use Decorator** - Factory decorator yang menerima middleware sebagai argument
2. **Support Multiple Middleware** - Boleh call @Use multiple times, semua middleware disimpan dalam array
3. **Update MetadataKeys Enum** - Tambahkan 'middleware' key
4. **Update Controller Decorator** - Wire up middleware array ke router menggunakan spread syntax

**Hasil:** Bisa gunakan @Use decorator untuk attach middleware ke route handlers! ✨

---

## 2. Visualisasi Konsep (Middleware Decorator)

### 🎯 Target: @Use Decorator untuk Middleware

```
┌──────────────────────────────────────────────────────────────────────────┐
│              TARGET: @USE MIDDLEWARE DECORATOR                           │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  CONTOH PENGGUNAAN:                                                       │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  @Controller('auth')                                               │  │
│  │  class LoginController {                                           │  │
│  │                                                                    │  │
│  │    @Get('/login')                                                  │  │
│  │    @Use(logger)           // Middleware 1                          │  │
│  │    @Use(authRequired)     // Middleware 2                          │  │
│  │    getLogin(req: Request, res: Response) {                        │  │
│  │      // Method ini akan di-run setelah:                           │  │
│  │      // 1. logger middleware                                      │  │
│  │      // 2. authRequired middleware                                │  │
│  │      res.send('Login Form');                                      │  │
│  │    }                                                              │  │
│  │  }                                                                 │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                          ↓                                               │
│  ALUR MIDDLEWARE:                                                        │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  Request → logger → authRequired → getLogin → Response            │  │
│  │            (MW 1)      (MW 2)          (Handler)                  │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### ✅ Implementasi: Array-based Metadata Storage

```
┌──────────────────────────────────────────────────────────────────────────┐
│           IMPLEMENTASI: MIDDLEWARE ARRAY METADATA                        │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  1. @USE PERTAMA                                                          │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  @Use(logger)                                                      │  │
│  │                                                                    │  │
│  │  Metadata sebelumnya: undefined                                     │  │
│  │  Metadata setelah: [logger]                                        │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                          ↓                                               │
│  2. @Use KEDUA                                                           │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  @Use(authRequired)                                                │  │
│  │                                                                    │  │
│  │  Metadata sebelumnya: [logger]                                     │  │
│  │  Dari metadata: [logger]                                            │  │
│  │  Push authRequired                                                 │  │
│  │  Metadata setelah: [logger, authRequired]                          │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                          ↓                                               │
│  3. CONTROLLER DECORATOR WIRE UP                                        │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  const middlewares = Reflect.getMetadata(                         │  │
│  │    MetadataKeys.middleware, target, key                           │  │
│  │  );  // [logger, authRequired]                                     │  │
│  │                                                                    │  │
│  │  router.get('/auth/login',                                         │  │
│  │    ...middlewares,  // logger, authRequired                        │  │
│  │    getLogin        // handler                                     │  │
│  │  );                                                                 │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                          ↓                                               │
│  4. FINAL ROUTE                                                         │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  router.get('/auth/login', logger, authRequired, getLogin)         │  │
│  │  // Semua middlewares di-run sebelum handler!                     │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### 🔄 Perbandingan: Single vs Multiple Middleware

```
┌──────────────────────────────────────────────────────────────────────────┐
│      SINGLE MIDDLEWARE vs MULTIPLE MIDDLEWARE                           │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  SINGLE MIDDLEWARE (sederhana, tapi terbatas):                            │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  @Use(logger)                                                      │  │
│  │  getLogin() { }                                                   │  │
│  │                                                                    │  │
│  │  Metadata: {                                                       │  │
│  │    middleware: logger  // Single function                          │  │
│  │  }                                                                 │  │
│  │                                                                    │  │
│  │  router.get('/path', logger, getLogin);                            │  │
│  │  // ✅ Works, tapi hanya bisa 1 middleware                        │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                          ↓                                               │
│  MULTIPLE MIDDLEWARE (flexible, powerful):                               │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  @Use(logger)                                                      │  │
│  │  @Use(authRequired)                                                │  │
│  │  @Use(validateBody)                                                 │  │
│  │  getLogin() { }                                                   │  │
│  │                                                                    │  │
│  │  Metadata: {                                                       │  │
│  │    middleware: [logger, authRequired, validateBody]  // Array!     │  │
│  │  }                                                                 │  │
│  │                                                                    │  │
│  │  router.get('/path',                                               │  │
│  │    logger, authRequired, validateBody,  // spread dari array        │  │
│  │    getLogin                                                       │  │
│  │  );                                                                │  │
│  │  // ✅ Flexible, bisa n middleware sebanyak mungkin!              │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 📝 **Step 1: Update MetadataKeys Enum**

Tambahkan 'middleware' key ke enum:

#### File: `src/controllers/decorators/metadataKeys.ts` (Updated)

```typescript
/**
 * MetadataKeys Enum
 * 
 * Define semua metadata keys yang digunakan di decorator system
 * 
 * Recent addition:
 * - middleware: untuk menyimpan array of middlewares
 */
export enum MetadataKeys {
  path = 'path',
  method = 'method',
  middleware = 'middleware'  // ← NEW! Untuk @Use decorator
}

/**
 * PENJELASAN:
 * 
 * New enum member: middleware
 * - Value: 'middleware'
 * - Purpose: Metadata key untuk @Use decorator
 * - Type: RequestHandler[] (array of Express middleware functions)
 * 
 * Usage di @Use decorator:
 * Reflect.defineMetadata(
 *   MetadataKeys.middleware,  // Key
 *   [middleware1, middleware2, ...],  // Value (array)
 *   target,
 *   key
 * );
 * 
 * Usage di @Controller decorator:
 * const middlewares = Reflect.getMetadata(
 *   MetadataKeys.middleware,  // Key
 *   target,
 *   key
 * );  // Returns: RequestHandler[]
 */
```

### 🔧 **Step 2: Buat use.ts Decorator**

Buat file baru untuk @Use decorator:

#### File: `src/controllers/decorators/use.ts`

```typescript
import 'reflect-metadata';
import { RequestHandler } from 'express';
import { MetadataKeys } from './metadataKeys';

/**
 * @Use Decorator Factory
 * 
 * Attach middleware ke request handler
 * 
 * Features:
 * - Bisa dipanggil multiple times untuk multiple middleware
 * - Semua middleware disimpan dalam array
 * - Middleware di-run berurutan sebelum handler
 * 
 * @param middleware - Express RequestHandler function
 * 
 * Example:
 * @Use(logger)
 * @Use(authRequired)
 * @Get('/login')
 * getLogin(req, res) { }
 * 
 * Execution order:
 * 1. logger middleware
 * 2. authRequired middleware
 * 3. getLogin handler
 */
export function use(middleware: RequestHandler) {
  // ─────────────────────────────────────────────────────────
  // FACTORY FUNCTION (returns decorator)
  //    Menerima middleware sebagai argument
  //    Return actual decorator function
  // ─────────────────────────────────────────────────────────
  
  return function (
    target: any,
    key: string,
    descriptor: PropertyDescriptor
  ) {
    // ─────────────────────────────────────────────────────────
    // GET EXISTING MIDDLEWARE ARRAY
    //    Cek apakah sudah ada middleware yang disimpan sebelumnya
    // ─────────────────────────────────────────────────────────
    
    const middlewares = Reflect.getMetadata<RequestHandler[]>(
      MetadataKeys.middleware,
      target,
      key
    ) || [];  // Jika belum ada, gunakan empty array
    
    // ─────────────────────────────────────────────────────────
    // ADD NEW MIDDLEWARE TO ARRAY
    //    Push new middleware ke existing array
    // ─────────────────────────────────────────────────────────
    
    // Option 1: Manual push (verbose)
    // middlewares.push(middleware);
    // Reflect.defineMetadata(MetadataKeys.middleware, middlewares, target, key);
    
    // Option 2: Spread syntax (compact, preferred)
    Reflect.defineMetadata(
      MetadataKeys.middleware,
      [...middlewares, middleware],  // Create new array with existing + new
      target,
      key
    );
    
    /**
     * LOGIKA PENAMBAHAN MIDDLEWARE:
     * 
     * Panggilan 1: @Use(logger)
     * - middlewares = [] (belum ada)
     * - Result: [logger]
     * 
     * Panggilan 2: @Use(authRequired)
     * - middlewares = [logger] (sudah ada)
     * - Result: [logger, authRequired]
     * 
     * Panggilan 3: @Use(validateBody)
     * - middlewares = [logger, authRequired] (sudah ada)
     * - Result: [logger, authRequired, validateBody]
     * 
     * Final metadata:
     * {
     *   middleware: [logger, authRequired, validateBody]
     * }
     */
  };
}

// Export sebagai alias untuk uppercase convention
export const Use = use;

/**
 * PENJELASAN REQUESTHANDLER TYPE:
 * 
 * RequestHandler adalah type dari Express:
 * type RequestHandler = (
 *   req: Request,
 *   res: Response,
 *   next: NextFunction
 * ) => void | Promise<void>;
 * 
 * Middleware signature:
 * - req: Request object
 * - res: Response object
 * - next: Function untuk call next middleware
 * 
 * Example middleware:
 * const logger: RequestHandler = (req, res, next) => {
 *   console.log(`${req.method} ${req.path}`);
 *   next();  // Penting! Call next untuk lanjut ke middleware berikutnya
 * };
 */
```

### 📦 **Step 3: Update Index File**

Export @Use decorator:

#### File: `src/controllers/decorators/index.ts`

```typescript
// Export semua decorators dari controller.ts
export * from './controller';

// Export semua HTTP method decorators dari routes.ts
export * from './routes';

// Export Methods enum
export * from './methods';

// Export MetadataKeys enum
export * from './metadataKeys';

// Export @Use decorator
export * from './use';

// Sekarang bisa:
// import { Controller, Get, Use, Methods, MetadataKeys } from './decorators';
```

### ⚙️ **Step 4: Update Controller Decorator**

Update controller untuk wire up middleware:

#### File: `src/controllers/decorators/controller.ts` (Updated)

```typescript
import 'reflect-metadata';
import { AppRouter } from '../../AppRouter';
import { Methods } from './methods';
import { MetadataKeys } from './metadataKeys';

export function Controller(routePrefix: string) {
  return function (target: Function) {
    const router = AppRouter.getInstance();
    
    for (let key in target.prototype) {
      const routeHandler = target.prototype[key];
      
      const path = Reflect.getMetadata(
        MetadataKeys.path,
        target.prototype,
        key
      );
      
      if (!path) {
        continue;
      }
      
      const method = Reflect.getMetadata(
        MetadataKeys.method,
        target.prototype,
        key
      );
      
      const httpMethod: Methods = method;
      
      // ─────────────────────────────────────────────────────────
      // GET MIDDLEWARE ARRAY
      //    Ambil semua middleware yang terkait dengan handler ini
      // ─────────────────────────────────────────────────────────
      
      const middlewares = Reflect.getMetadata<RequestHandler[]>(
        MetadataKeys.middleware,
        target.prototype,
        key
      ) || [];  // Default ke empty array jika tidak ada middleware
      
      // ─────────────────────────────────────────────────────────
      // REGISTER ROUTE WITH MIDDLEWARES
      //    Wire up middleware array + handler ke router
      // ─────────────────────────────────────────────────────────
      
      const fullPath = `${routePrefix}${path}`;
      
      // ─────────────────────────────────────────────────────────
      // SPREAD SYNTAX FOR MIDDLEWARE ARRAY
      //    [...middlewares] = spread semua elements dari array
      // ─────────────────────────────────────────────────────────
      
      router[httpMethod](fullPath, ...middlewares, routeHandler);
      //                      ↑             ↑
      //                      │             └─ route handler (terakhir)
      //                      └─ spread middlewares: logger, authRequired, dll
      
      /**
       * EXPRESS ROUTER SIGNATURE:
       * 
       * router.get(path, ...middleware, handler)
       * 
       * Example:
       * router.get('/auth/login',
       *   logger,          // Middleware 1
       *   authRequired,    // Middleware 2
       *   validateBody,    // Middleware 3
       *   getLogin         // Handler
       * )
       * 
       * Execution flow:
       * Request → logger → authRequired → validateBody → getLogin → Response
       * 
       * Spread syntax:
       * ...middlewares  →  logger, authRequired, validateBody
       * 
       * Final route:
       * router.get('/auth/login', logger, authRequired, validateBody, getLogin)
       */
    }
  };
}
```

### 🎨 **Step 5: Contoh Penggunaan**

Buat contoh middleware dan gunakan di controller:

#### File: `src/controllers/loginController.ts` (Extended)

```typescript
import { Request, Response, NextFunction } from 'express';
import { Controller, Get, Use } from './decorators';

// ─────────────────────────────────────────────────────────
// MIDDLEWARE 1: Logger
//─────────────────────────────────────────────────────────

const logger = (req: Request, res: Response, next: NextFunction) => {
  console.log(`📝 ${req.method} ${req.path} - ${new Date().toISOString()}`);
  next();  // Penting! Call next untuk lanjut
};

// ─────────────────────────────────────────────────────────
// MIDDLEWARE 2: Auth Required
//─────────────────────────────────────────────────────────

const requireAuth = (req: Request, res: Response, next: NextFunction) => {
  if (!req.session || !req.session.isLoggedIn) {
    return res.status(401).send('Unauthorized - Please login');
  }
  next();  // User authenticated, lanjut ke handler
};

// ─────────────────────────────────────────────────────────
// CONTROLLER
//─────────────────────────────────────────────────────────

@Controller('auth')
class LoginController {
  
  // GET /auth/login - dengan middleware
  @Get('/login')
  @Use(logger)         // Middleware 1: log semua requests
  @Use(requireAuth)     // Middleware 2: require authentication
  getLogin(req: Request, res: Response): void {
    res.send(`
      <!DOCTYPE html>
      <html>
      <head>
        <title>Login</title>
      </head>
      <body>
        <h1>Login Form</h1>
        <p>Welcome! You are authenticated.</p>
      </body>
      </html>
    `);
  }
  
  // GET /auth/public - tanpa middleware
  @Get('/public')
  getPublic(req: Request, res: Response): void {
    res.send('<h1>Public Page - No Auth Required</h1>');
  }
}

export { LoginController };

/**
 * EXECUTION FLOW:
 * 
 * Request ke /auth/login:
 * 1. @Use(logger) executes
 *    - Log: "GET /auth/login - 2026-01-20..."
 *    - Call next()
 * 
 * 2. @Use(requireAuth) executes
 *    - Check req.session.isLoggedIn
 *    - If authenticated: call next()
 *    - If not: return 401
 * 
 * 3. getLogin handler executes
 *    - Send login form HTML
 * 
 * Request ke /auth/public:
 * - Tidak ada middleware
 * - Langsung ke getPublic handler
 */
```

### 🧪 **Step 6: Testing Middleware**

Instruktur menyebutkan akan test di video berikutnya:

```bash
# Test Scenario 1: Access /auth/login tanpa auth
# Expected: 401 Unauthorized

# Test Scenario 2: Access /auth/login dengan auth
# Expected: Login form displayed

# Test Scenario 3: Access /auth/public
# Expected: Public page displayed (no middleware)

# Console logs untuk middleware:
# 📝 GET /auth/login - 2026-01-20T10:30:00.000Z
# 📝 GET /auth/public - 2026-01-20T10:30:15.000Z
```

---

## 4. Bedah Kode & Middleware Pattern

### 🎯 **Anatomi @Use Decorator**

```typescript
export function use(middleware: RequestHandler) {
  return function (
    target: any,
    key: string,
    descriptor: PropertyDescriptor
  ) {
    // ─────────────────────────────────────────────────────────
    // ACCUMULATOR PATTERN
    //    Setiap call ke @Use menambah middleware ke array
    // ─────────────────────────────────────────────────────────
    
    const middlewares = Reflect.getMetadata<RequestHandler[]>(
      MetadataKeys.middleware,
      target,
      key
    ) || [];  // Initial: empty array
    
    // ─────────────────────────────────────────────────────────
    // IMMUTABLE UPDATE (Functional Programming Style)
    //    Create new array instead of mutating existing
    // ─────────────────────────────────────────────────────────
    
    Reflect.defineMetadata(
      MetadataKeys.middleware,
      [...middlewares, middleware],  // New array with old + new
      target,
      key
    );
    
    /**
     * ACCUMULATOR PATTERN EXPLAINED:
     * 
     * Initial state: middlewares = []
     * 
     * @Use(logger):
     * - middlewares = []
     * - Result: [...[], logger] = [logger]
     * 
     * @Use(authRequired):
     * - middlewares = [logger]
     * - Result: [...[logger], authRequired] = [logger, authRequired]
     * 
     * @Use(validateBody):
     * - middlewares = [logger, authRequired]
     * - Result: [...[logger, authRequired], validateBody]
     *           = [logger, authRequired, validateBody]
     * 
     * Final state: [logger, authRequired, validateBody]
     */
  };
}
```

### 🔍 **Middleware Execution Order**

```typescript
// ─────────────────────────────────────────────────────────
// MIDDLEWARE EXECUTION ORDER
//─────────────────────────────────────────────────────────

// Decorators diaplikasikan dari bottom ke top:
@Get('/login')     // 3. Route metadata
@Use(requireAuth)   // 2. Second middleware
@Use(logger)        // 1. First middleware
getLogin() { }      // 0. Method definition

// Metadata storage:
Reflect.defineMetadata('method', 'get', ...);      // @Get
Reflect.defineMetadata('path', '/login', ...);     // @Get
// middlewares = [logger]                            // @Use(logger)
// middlewares = [logger, requireAuth]               // @Use(requireAuth)

// Router registration:
router.get('/auth/login',
  logger,         // 1. First middleware executes
  requireAuth,    // 2. Second middleware executes
  getLogin        // 3. Handler executes
);

// Request flow:
// Request → logger → requireAuth → getLogin → Response

/**
 * DECORATOR EXECUTION ORDER:
 * 
 * decorators diaplikasikan dari BOTTOM ke TOP:
 * 1. Method definition dulu (getLogin)
 * 2. Lalu decorators di atasnya (bottom to top)
 * 
 * Visual:
 *   @Use(m3)  ← executes last (m3 added last to array)
 *   @Use(m2)  ← executes second (m2 added second)
 *   @Use(m1)  ← executes first (m1 added first)
 *   method()  ← base method
 * 
 * Array result: [m1, m2, m3]
 * 
 * Runtime execution: m1 → m2 → m3 → handler
 */
```

### 📊 **Spread Syntax di Express Router**

```typescript
// ─────────────────────────────────────────────────────────
// SPREAD SYNTAX VS MANUAL PASSING
//─────────────────────────────────────────────────────────

// WITHOUT SPREAD (hardcoded):
router.get('/auth/login',
  middlewares[0],  // logger
  middlewares[1],  // requireAuth
  middlewares[2],  // validateBody
  routeHandler
);
// ❌ Problem: Harus hardcode index, tidak flexible

// WITH SPREAD (dynamic):
router.get('/auth/login',
  ...middlewares,  // logger, requireAuth, validateBody
  routeHandler
);
// ✅ Flexible: array bisa 0, 1, 2, 3, ... elements

/**
 * SPREAD SYNTAX EXPLAINED:
 * 
 * Array: [logger, requireAuth, validateBody]
 * 
 * Spread: ...[logger, requireAuth, validateBody]
 *       = logger, requireAuth, validateBody
 * 
 * Equivalent to:
 * router.get('/auth/login', logger, requireAuth, validateBody, handler)
 * 
 * Benefits:
 * - Dynamic: Bisa handle 0 to N middlewares
 * - Clean: Tidak perlu manual indexing
 * - Type-safe: TypeScript tahu ini RequestHandler[]
 */
```

---

## 5. Referensi dari Context7

### 📚 **Express Middleware dari Dokumentasi**

Dari Express.js documentation:

```javascript
// Middleware function signature
function logger(req, res, next) {
  console.log('Request:', req.method, req.url);
  next();  // Call next to proceed to next middleware
}

app.use(logger);  // Apply to all routes

// Route-specific middleware
app.get('/user/profile',
  requireAuth,    // Middleware 1
  getUser,        // Middleware 2
  showProfile     // Handler
);
```

**Poin penting:**
- Middleware adalah functions dengan 3 args: req, res, next
- `next()` harus dipanggil untuk lanjut ke middleware berikutnya
- Middleware di-run berurutan
- Middleware bisa stop request chain (tidak call next)

### 💡 **Best Practice dari Context7:**

1. **Middleware Order Matters**
   ```typescript
   // GOOD - Logger first (selalu log)
   @Use(logger)
   @Use(requireAuth)
   @Get('/protected')
   handler() { }
   
   // AVOID - Auth first (unauthenticated requests tidak di-log)
   @Use(requireAuth)
   @Use(logger)
   @Get('/protected')
   handler() { }
   ```

2. **Always Call next()**
   ```typescript
   // GOOD - Call next()
   const logger = (req, res, next) => {
     console.log(req.url);
     next();  // ✅ Proceed
   };
   
   // BAD - Lupa call next()
   const logger = (req, res, next) => {
     console.log(req.url);
     // ❌ Request hangs! Tidak lanjut ke handler
   };
   ```

3. **Error Handling Middleware**
   ```typescript
   // Error middleware punya 4 args
   const errorHandler = (err, req, res, next) => {
     console.error(err);
     res.status(500).send('Something broke!');
   };
   
   app.use(errorHandler);
   ```

---

## 6. Troubleshooting

### ⚠️ **Common Issues & Solutions**

#### Issue 1: Request Hangs

```typescript
// Problem:
// Request tidak pernah selesai, browser loading forever

// Cause:
// Lupa call next() di middleware

// ❌ WRONG
const logger = (req: Request, res: Response, next: NextFunction) => {
  console.log(req.url);
  // Lupa next()!
}

// ✅ CORRECT
const logger = (req: Request, res: Response, next: NextFunction) => {
  console.log(req.url);
  next();  // ✅ Call next!
}
```

#### Issue 2: Middleware Not Executing

```typescript
// Problem:
// Middleware tidak di-run

// Cause:
// Lupa include di spread syntax

// ❌ WRONG
router[httpMethod](fullPath, routeHandler);
// Lupa ...middlewares!

// ✅ CORRECT
router[httpMethod](fullPath, ...middlewares, routeHandler);
// Include middlewares dengan spread!
```

#### Issue 3: Wrong Middleware Order

```typescript
// Problem:
// Middleware di-run dalam wrong order

// Cause:
// Decorator order determines execution order

// ❌ WRONG - Auth sebelum logger
@Get('/login')
@Use(requireAuth)  // Executes 2nd
@Use(logger)       // Executes 1st
getLogin() { }

// ✅ CORRECT - Logger sebelum auth
@Get('/login')
@Use(logger)       // Executes 1st
@Use(requireAuth)  // Executes 2nd
getLogin() { }
```

#### Issue 4: Middleware Array Type Error

```typescript
// Error:
// Type 'RequestHandler' is not assignable to type 'RequestHandler[]'

// Problem:
// Single middleware, bukan array

// ❌ WRONG
const middlewares: RequestHandler = Reflect.getMetadata(...);
// Middleware is single function, not array

// ✅ CORRECT
const middlewares: RequestHandler[] = Reflect.getMetadata(...);
// Middleware is array of functions
```

---

## 7. Status Implementasi

### ✅ **Yang Sudah Dilakukan di Video:**

1. **✅ Update MetadataKeys Enum**
   - Tambahkan 'middleware' key
   - Type: RequestHandler[]

2. **✅ Create use.ts Decorator**
   - Factory decorator dengan RequestHandler parameter
   - Support multiple @Use calls
   - Array accumulator pattern

3. **✅ Update Index File**
   - Export @Use decorator

4. **✅ Update Controller Decorator**
   - Get middleware array dari metadata
   - Wire up ke router dengan spread syntax
   - Default ke empty array jika tidak ada middleware

5. **✅ Example Usage**
   - Logger middleware example
   - RequireAuth middleware example
   - Show multiple @Use decorators

### 📊 **Progress:**

```
[████████████████████████████████░] 95% Complete

✅ Complete Decorator System
✅ @Get, @Post, @Put, @Delete, @Patch
✅ @Controller
✅ Methods Enum
✅ MetadataKeys Enum
✅ @Use Middleware Decorator
⏳ Testing @Use Decorator (NEXT VIDEO)
⏳ Real-world Middleware Examples
⏳ Error Handling
```

---

## 8. Summary

### ✅ **Yang Sudah Dipelajari:**

1. **@Use Decorator Implementation**
   - Factory decorator yang menerima middleware
   - Support multiple @Use calls
   - Array accumulator pattern

2. **Middleware Metadata Storage**
   - Simpan array of middlewares
   - Use MetadataKeys.middleware enum
   - Immutable update dengan spread syntax

3. **Middleware Wiring**
   - Get middlewares dari metadata
   - Spread ke router registration
   - Execution order: decorators bottom-to-top

4. **Express Middleware Pattern**
   - RequestHandler type dari Express
   - req, res, next signature
   - Call next() untuk proceed

5. **Spread Syntax Benefits**
   - Dynamic middleware array
   - Handle 0 to N middlewares
   - Clean, readable code

### 🎯 **Konsep Kunci:**

- **Middleware Decorator** - Attach middleware ke handlers
- **Accumulator Pattern** - Build array over multiple calls
- **Spread Syntax** - Dynamic array expansion
- **Execution Order** - Decorators bottom-to-top, runtime top-to-bottom
- **next() Function** - Proceed to next middleware

### 🚀 **Next Steps:**

- Test @Use decorator dengan real middleware
- Error handling middleware
- Body validation decorators
- Complete end-to-end testing

**Progress hingga ini:** 95% - hampir selesai! 🎉

Sekarang kita punya **complete middleware support** dengan @Use decorator! ✨
