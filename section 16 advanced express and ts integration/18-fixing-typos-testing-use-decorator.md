# Fixing Typo & Testing @Use Decorator

## 1. Inti Pembahasan (TL;DR)

Di video ini, instruktur melakukan dua hal penting:
1. **Fix Critical Typo** - Bug di controller decorator: menggunakan `target` alih-alih `target.prototype`
2. **Test @Use Decorator** - Buat middleware logger dan test @Use decorator bekerja dengan benar

**Hasil:** @Use decorator berfungsi sempurna! Middleware di-run sebelum handler ✅

---

## 2. Visualisasi Masalah (The Bug)

### 🐛 **Bug: Wrong Target Reference**

```
┌──────────────────────────────────────────────────────────────────────────┐
│              THE BUG: WRONG TARGET REFERENCE                             │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  LOKASI: Controller Decorator                                             │
│  FILE: src/controllers/decorators/controller.ts                          │
│                                                                           │
│  ❌ WRONG CODE (BUG):                                                    │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  export function Controller(routePrefix: string) {                 │  │
│  │    return function (target: Function) {                           │  │
│  │      const router = AppRouter.getInstance();                      │  │
│  │                                                                   │  │
│  │      for (let key in target.prototype) {  // ← Iterate prototype  │  │
│  │        const routeHandler = target.prototype[key];               │  │
│  │                                                                   │  │
│  │        // ... path & method metadata ...                          │  │
│  │                                                                   │  │
│  │        const middlewares = Reflect.getMetadata<RequestHandler[]>(  │  │
│  │          MetadataKeys.middleware,                                 │  │
│  │          target,        // ❌ BUG! Wrong reference!              │  │
│  │          key                                                         │  │
│  │        );                                                            │  │
│  │        // ❌ Problem: 'target' adalah constructor function,        │  │
│  │        //           bukan prototype!                               │  │
│  │    }                                                                  │  │
│  │  }                                                                    │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                          ↓                                               │
│  ✅ CORRECT CODE (FIXED):                                              │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  export function Controller(routePrefix: string) {                 │  │
│  │    return function (target: Function) {                           │  │
│  │      const router = AppRouter.getInstance();                      │  │
│  │                                                                   │  │
│  │      for (let key in target.prototype) {  // ← Iterate prototype  │  │
│  │        const routeHandler = target.prototype[key];               │  │
│  │                                                                   │  │
│  │        // ... path & method metadata ...                          │  │
│  │                                                                   │  │
│  │        const middlewares = Reflect.getMetadata<RequestHandler[]>(  │  │
│  │          MetadataKeys.middleware,                                 │  │
│  │          target.prototype,  // ✅ CORRECT! Use prototype!         │  │
│  │          key                                                         │  │
│  │        );                                                            │  │
│  │    }                                                                  │  │
│  │  }                                                                    │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### 🎯 **Penjelasan Masalah**

```
┌──────────────────────────────────────────────────────────────────────────┐
│           WHY target vs target.prototype MATTERS                          │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  CLASS & PROTOTYPE RELATIONSHIP:                                           │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │                                                                      │  │
│  │  class LoginController {                                            │  │
│  │    @Get('/login')                                                   │  │
│  │    @Use(logger)                                                     │  │
│  │    getLogin(req: Request, res: Response) {                         │  │
│  │      res.send('Login Form');                                       │  │
│  │    }                                                                │  │
│  │  }                                                                  │  │
│  │                                                                      │  │
│  │  ↓ COMPILATION                                                       │  │
│  │                                                                      │  │
│  │  function LoginController() {}  // ← Constructor (target)           │  │
│  │                                                                      │  │
│  │  LoginController.prototype = {                                      │  │
│  │    getLogin: function(req, res) {  // ← Method di prototype          │  │
│  │      res.send('Login Form');                                       │  │
│  │    }                                                                │  │
│  │  };                                                                  │  │
│  │                                                                      │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                          ↓                                               │
│  METADATA STORAGE LOCATION:                                              │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │                                                                      │  │
│  │  @Use decorator menyimpan metadata di:                               │  │
│  │  Reflect.defineMetadata(                                           │  │
│  │    MetadataKeys.middleware,                                        │  │
│  │    [logger],                                                        │  │
│  │    LoginController.prototype,  // ← Di prototype!                   │  │
│  │    'getLogin'                                                       │  │
│  │  );                                                                  │  │
│  │                                                                      │  │
│  │  Metadata di-attach ke:                                              │  │
│  │  LoginController.prototype.getLogin                                 │  │
│  │                                                                      │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                          ↓                                               │
│  THE BUG:                                                                │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │                                                                      │  │
│  │  ❌ Mengambil metadata dari 'target' (constructor):                 │  │
│  │  Reflect.getMetadata(                                              │  │
│  │    MetadataKeys.middleware,                                        │  │
│  │    target,           // ← Constructor function!                     │  │
│  │    'getLogin'                                                      │  │
│  │  );                                                                  │  │
│  │  // Returns: undefined (tidak ada metadata di constructor!)         │  │
│  │                                                                      │  │
│  │  ✅ Mengambil metadata dari 'target.prototype':                     │  │
│  │  Reflect.getMetadata(                                              │  │
│  │    MetadataKeys.middleware,                                        │  │
│  │    target.prototype,  // ← Prototype!                               │  │
│  │    'getLogin'                                                      │  │
│  │  );                                                                  │  │
│  │  // Returns: [logger] (metadata ditemukan!)                         │  │
│  │                                                                      │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 🔧 **Step 1: Fix the Typo in Controller Decorator**

#### File: `src/controllers/decorators/controller.ts` (FIXED)

```typescript
import 'reflect-metadata';
import { AppRouter } from '../../AppRouter';
import { Methods } from './methods';
import { MetadataKeys } from './metadataKeys';
import { RequestHandler } from 'express';  // ← Import type

export function Controller(routePrefix: string) {
  return function (target: Function) {
    const router = AppRouter.getInstance();
    
    for (let key in target.prototype) {
      const routeHandler = target.prototype[key];
      
      // Get path metadata
      const path = Reflect.getMetadata(
        MetadataKeys.path,
        target.prototype,
        key
      );
      
      if (!path) {
        continue;
      }
      
      // Get method metadata
      const method = Reflect.getMetadata(
        MetadataKeys.method,
        target.prototype,
        key
      );
      
      const httpMethod: Methods = method;
      
      // ─────────────────────────────────────────────────────────
      // 🔧 FIX: Use target.prototype INSTEAD of target
      //─────────────────────────────────────────────────────────
      
      // ❌ WRONG - Mengambil dari constructor
      // const middlewares = Reflect.getMetadata<RequestHandler[]>(
      //   MetadataKeys.middleware,
      //   target,        // ← BUG! Constructor function
      //   key
      // );
      
      // ✅ CORRECT - Mengambil dari prototype
      const middlewares = Reflect.getMetadata<RequestHandler[]>(
        MetadataKeys.middleware,
        target.prototype,  // ← FIXED! Prototype
        key
      ) || [];
      
      /**
       * PENJELASAN FIX:
       * 
       * Di @Use decorator:
       * Reflect.defineMetadata(
       *   MetadataKeys.middleware,
       *   [logger],
       *   target,        // ← Ini 'target' di decorator context
       *   key
       * );
       * 
       * Di method decorator, 'target' = prototype
       * Tapi di class decorator, 'target' = constructor!
       * 
       * Jadi di class decorator (Controller):
       * - Harus gunakan target.prototype
       * - Karena metadata di-attach ke prototype methods
       * 
       * Visual:
       * Constructor (target)         Prototype (target.prototype)
       *    LoginController                    getLogin()
       *          ↓                                  ↓
       *    [Tidak ada metadata]           [Ada metadata: middleware]
       */
      
      // Register route dengan middlewares
      const fullPath = `${routePrefix}${path}`;
      router[httpMethod](fullPath, ...middlewares, routeHandler);
    }
  };
}

/**
 * PERBANDINGAN target vs target.prototype:
 * 
 * Di METHOD DECORATOR (@Get, @Use, dll):
 * - target = instance object / prototype
 * - Metadata langsung di-attach ke target
 * 
 * Di CLASS DECORATOR (@Controller):
 * - target = constructor function
 * - Methods ada di target.prototype
 * - Metadata ada di target.prototype
 * 
 * Contoh:
 * class LoginController {
 *   @Get('/login')
 *   @Use(logger)
 *   getLogin() { }
 * }
 * 
 * Di @Use decorator:
 * - target = LoginController.prototype
 * - key = 'getLogin'
 * - Metadata di-attach ke: LoginController.prototype.getLogin
 * 
 * Di @Controller decorator:
 * - target = LoginController (constructor)
 * - Loop target.prototype methods
 * - Get metadata dari: target.prototype (bukan target!)
 */
```

### 📦 **Step 2: Update decorators/index.ts**

Export @Use decorator:

#### File: `src/controllers/decorators/index.ts` (UPDATED)

```typescript
// Export dari controller.ts
export * from './controller';

// Export dari routes.ts (HTTP method decorators)
export * from './routes';

// Export enums
export * from './methods';
export * from './metadataKeys';

// Export @Use decorator
export * from './use';

// Sekarang bisa import:
// import { Controller, Get, Post, Use, Methods, MetadataKeys } from './decorators';
```

### 🧪 **Step 3: Create Test Middleware**

Buat middleware logger untuk testing:

#### File: `src/controllers/loginController.ts` (TEST CODE)

```typescript
import { Request, Response, NextFunction } from 'express';
import { Controller, Get, Use } from './decorators';

// ─────────────────────────────────────────────────────────
// TEST MIDDLEWARE: Logger
//─────────────────────────────────────────────────────────

/**
 * Logger Middleware
 * 
 * Log semua request yang melewati middleware ini
 * 
 * @param req - Express Request object
 * @param res - Express Response object
 * @param next - Function untuk lanjut ke next middleware/handler
 */
const logger = (req: Request, res: Response, next: NextFunction) => {
  console.log('📝 Request was made!');
  console.log(`   Method: ${req.method}`);
  console.log(`   Path: ${req.path}`);
  console.log(`   Time: ${new Date().toISOString()}`);
  
  // Penting! Call next() untuk lanjut ke handler berikutnya
  next();
  
  /**
   * PENJELASAN NEXT FUNCTION:
   * 
   * Reference dari Context7 - Express.js Middleware:
   * 
   * Middleware functions have access to:
   * - req: Request object dengan method, url, headers, body
   * - res: Response object untuk sending responses
   * - next: Function untuk call next middleware in chain
   * 
   * Pattern:
   * 1. Do something (log, validate, modify req/res)
   * 2. Call next() untuk proceed
   * 3. Atau send response dan stop chain (untuk auth errors, dll)
   * 
   * Example dari Context7:
   * app.use((req, res, next) => {
   *   console.log(`${req.method} ${req.url} - ${new Date().toISOString()}`);
   *   next();
   * });
   */
};

// ─────────────────────────────────────────────────────────
// CONTROLLER
//─────────────────────────────────────────────────────────

@Controller('auth')
class LoginController {
  
  /**
   * GET /auth/login
   * 
   * Test @Use decorator dengan logger middleware
   */
  @Get('/login')
  @Use(logger)  // ← Attach logger middleware
  getLogin(req: Request, res: Response): void {
    res.send(`
      <!DOCTYPE html>
      <html>
      <head>
        <title>Login</title>
      </head>
      <body>
        <h1>Login Form</h1>
        <p>If you see this, the @Use decorator is working!</p>
      </body>
      </html>
    `);
  }
}

export { LoginController };

/**
 * EXPECTED BEHAVIOR:
 * 
 * 1. User access http://localhost:3000/auth/login
 * 2. Request melewati router
 * 3. Middleware logger dijalankan:
 *    - Console: "📝 Request was made!"
 *    - Console: "   Method: GET"
 *    - Console: "   Path: /auth/login"
 *    - Console: "   Time: 2026-01-20..."
 * 4. next() dipanggil
 * 5. getLogin handler dijalankan
 * 6. Response: Login form HTML
 */
```

### 🧪 **Step 4: Test the Implementation**

#### Terminal Commands:

```bash
# 1. Compile TypeScript
npm run build

# 2. Start server
npm run start

# 3. Buka browser
# http://localhost:3000/auth/login

# 4. Check terminal output
# Expected: "📝 Request was made!"

# 5. Refresh page beberapa kali
# Expected: Log muncul setiap refresh
```

#### Expected Terminal Output:

```
📝 Request was made!
   Method: GET
   Path: /auth/login
   Time: 2026-01-20T10:30:00.000Z

📝 Request was made!
   Method: GET
   Path: /auth/login
   Time: 2026-01-20T10:30:05.234Z

📝 Request was made!
   Method: GET
   Path: /auth/login
   Time: 2026-01-20T10:30:10.567Z
```

### 🧹 **Step 5: Cleanup Test Code**

Setelah testing berhasil, instruktur membersihkan test code:

#### File: `src/controllers/loginController.ts` (CLEANED)

```typescript
import { Request, Response, NextFunction } from 'express';
import { Controller, Get, Use } from './decorators';

@Controller('auth')
class LoginController {
  
  // Remove logger middleware
  // Remove @Use decorator
  // Remove unused imports
  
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
      </body>
      </html>
    `);
  }
}

export { LoginController };

/**
 * INSTRUKTUR NOTE:
 * 
 * "I'm going to delete that middleware.
 *  I'm going to delete the at use statement
 *  and then remove use from that import list."
 * 
 * Test code sudah tidak diperlukan karena:
 * - Sudah terbukti @Use decorator bekerja
 * - Logger middleware hanya untuk testing
 * - Akan diganti dengan real middleware nanti
 */
```

---

## 4. Referensi dari Context7

### 📚 **Express Middleware dari Context7**

Berdasarkan dokumentasi Express.js dari Context7:

```javascript
// Middleware Functions Signature dari Context7
/**
 * Middleware functions in Express are functions that have access to:
 * - The request object (req)
 * - The response object (res)
 * - The next middleware function in the request-response cycle (next)
 * 
 * Built-in middleware:
 * - express.json() - Parses incoming JSON request bodies
 * - express.urlencoded() - Parses URL-encoded request bodies
 * 
 * Custom middleware can perform:
 * - Logging
 * - Authentication
 * - Validation
 * - Data transformation
 */

// Example dari Context7: Custom Logging Middleware
app.use((req, res, next) => {
  console.log(`${req.method} ${req.url} - ${new Date().toISOString()}`);
  next();
});

// Example dari Context7: Authentication Middleware
const authenticate = (req, res, next) => {
  const token = req.headers.authorization;
  if (token === 'Bearer valid-token') {
    req.user = { id: 1, name: 'John' };
    next();
  } else {
    res.status(401).json({ error: 'Unauthorized' });
  }
};

// Route-specific middleware usage
app.get('/protected', authenticate, (req, res) => {
  res.json({ message: 'Secret data', user: req.user });
});
```

### 💡 **Best Practices dari Context7**

1. **Always Call next()**
   ```javascript
   // GOOD - Call next()
   const logger = (req, res, next) => {
     console.log(req.url);
     next();  // ✅ Proceed to next middleware
   };
   
   // BAD - Lupa call next()
   const logger = (req, res, next) => {
     console.log(req.url);
     // ❌ Request hangs! Tidak lanjut ke handler
   };
   ```

2. **Middleware Order Matters**
   ```javascript
   // GOOD - Logger first, auth second
   app.use(logger);        // Log all requests
   app.use(authenticate);  // Then authenticate
   
   // AVOID - Auth first, logger second
   app.use(authenticate);  // Auth fails → logger never runs
   app.use(logger);
   ```

3. **Error Handling Middleware**
   ```javascript
   // Error middleware punya 4 parameters (err, req, res, next)
   app.use((err, req, res, next) => {
     console.error(err.stack);
     res.status(500).json({ error: 'Something broke!' });
   });
   ```

---

## 5. TypeScript Types untuk Middleware

### 🎯 **Type Definitions**

```typescript
// ─────────────────────────────────────────────────────────
// EXPRESS MIDDLEWARE TYPES
//─────────────────────────────────────────────────────────

import { Request, Response, NextFunction } from 'express';

/**
 * NextFunction Type
 * 
 * Function untuk proceed ke next middleware
 * 
 * Signature:
 * () => void
 * 
 * Usage:
 * next() - Proceed ke next middleware
 * next(err) - Pass error ke error handler
 */
type NextFunction = (err?: any) => void;

/**
 * RequestHandler Type
 * 
 * Standard middleware function signature
 * 
 * Signature:
 * (req: Request, res: Response, next: NextFunction) => void | Promise<void>
 * 
 * Parameters:
 * - req: Request object dengan method, url, headers, body, query, params
 * - res: Response object untuk sending responses
 * - next: Function untuk call next middleware
 * 
 * Returns:
 * - void untuk sync middleware
 * - Promise<void> untuk async middleware
 */
type RequestHandler = (
  req: Request,
  res: Response,
  next: NextFunction
) => void | Promise<void>;

/**
 * ErrorRequestHandler Type
 * 
 * Error handling middleware dengan 4 parameters
 * 
 * Signature:
 * (err: Error, req: Request, res: Response, next: NextFunction) => void
 * 
 * Parameters:
 * - err: Error object
 * - req: Request object
 * - res: Response object
 * - next: NextFunction
 * 
 * Note: Error middleware HARUS punya 4 parameters!
 */
type ErrorRequestHandler = (
  err: Error,
  req: Request,
  res: Response,
  next: NextFunction
) => void;

/**
 * PENGGUNAAN DI PROJECT:
 * 
 * Di @Use decorator:
 * export function use(middleware: RequestHandler) {
 *   // Middleware harus implement RequestHandler interface
 * }
 * 
 * Di controller:
 * const logger: RequestHandler = (req, res, next) => {
 *   console.log(req.method, req.path);
 *   next();
 * };
 * 
 * @Use(logger)  // ✅ Type-safe!
 * @Get('/login')
 * getLogin(req: Request, res: Response) { }
 */
```

### 📝 **Contoh Middleware dengan Types**

```typescript
import { Request, Response, NextFunction } from 'express';

// ─────────────────────────────────────────────────────────
// MIDDLEWARE 1: Logger (Sync)
//─────────────────────────────────────────────────────────

const logger = (req: Request, res: Response, next: NextFunction): void => {
  console.log(`${req.method} ${req.path} - ${new Date().toISOString()}`);
  next();
};

// ─────────────────────────────────────────────────────────
// MIDDLEWARE 2: Async Logger
//─────────────────────────────────────────────────────────

const asyncLogger = async (
  req: Request,
  res: Response,
  next: NextFunction
): Promise<void> => {
  // Simulasi async operation
  await new Promise(resolve => setTimeout(resolve, 100));
  
  console.log(`[ASYNC] ${req.method} ${req.path}`);
  next();
};

// ─────────────────────────────────────────────────────────
// MIDDLEWARE 3: Auth Required
//─────────────────────────────────────────────────────────

const requireAuth = (
  req: Request,
  res: Response,
  next: NextFunction
): void => {
  if (!req.session?.isLoggedIn) {
    return res.status(401).json({ error: 'Unauthorized' });
  }
  next();
};

// ─────────────────────────────────────────────────────────
// MIDDLEWARE 4: Request Timer
//─────────────────────────────────────────────────────────

const requestTimer = (
  req: Request,
  res: Response,
  next: NextFunction
): void => {
  const start = Date.now();
  
  // Override res.json untuk measure response time
  const originalJson = res.json.bind(res);
  res.json = function(data) {
    const duration = Date.now() - start;
    console.log(`Response time: ${duration}ms`);
    return originalJson(data);
  };
  
  next();
};

// ─────────────────────────────────────────────────────────
// PENGGUNAAN DI CONTROLLER
//─────────────────────────────────────────────────────────

@Controller('api')
class ApiController {
  
  @Get('/data')
  @Use(logger)
  @Use(asyncLogger)
  @Use(requestTimer)
  @Use(requireAuth)
  getData(req: Request, res: Response): void {
    res.json({ data: [1, 2, 3] });
  }
  
  /**
   * EXECUTION ORDER:
   * 1. logger - Log request
   * 2. asyncLogger - Async log (wait 100ms)
   * 3. requestTimer - Start timer
   * 4. requireAuth - Check auth
   * 5. getData - Send response
   * 6. requestTimer - Log response time
   * 
   * CONSOLE OUTPUT:
   * GET /api/data - 2026-01-20T10:30:00.000Z
   * [ASYNC] GET /api/data
   * Response time: 150ms
   */
}
```

---

## 6. Troubleshooting

### ⚠️ **Common Issues & Solutions**

#### Issue 1: target vs target.prototype

```typescript
// Problem:
// Middleware tidak di-run, metadata tidak ditemukan

// Cause:
// Salah referensi di controller decorator

// ❌ WRONG
const middlewares = Reflect.getMetadata<RequestHandler[]>(
  MetadataKeys.middleware,
  target,        // ← Constructor, bukan prototype
  key
);

// ✅ CORRECT
const middlewares = Reflect.getMetadata<RequestHandler[]>(
  MetadataKeys.middleware,
  target.prototype,  // ← Prototype!
  key
);
```

#### Issue 2: Lupa Import NextFunction

```typescript
// Error:
// Cannot find name 'NextFunction'

// Cause:
// Lupa import NextFunction dari Express

// ❌ WRONG
import { Request, Response } from 'express';

const logger = (req: Request, res: Response, next: NextFunction) => {
  // Error: NextFunction not found!
};

// ✅ CORRECT
import { Request, Response, NextFunction } from 'express';

const logger = (req: Request, res: Response, next: NextFunction) => {
  console.log(req.url);
  next();
};
```

#### Issue 3: Lupa Call next()

```typescript
// Problem:
// Request hangs, browser loading forever

// Cause:
// Lupa call next() di middleware

// ❌ WRONG
const logger = (req: Request, res: Response, next: NextFunction) => {
  console.log(req.url);
  // Lupa next()! Request akan hang!
};

// ✅ CORRECT
const logger = (req: Request, res: Response, next: NextFunction) => {
  console.log(req.url);
  next();  // ✅ Penting!
};
```

#### Issue 4: Spread Syntax Lupa

```typescript
// Problem:
// Middleware tidak di-run

// Cause:
// Lupa spread syntax di router registration

// ❌ WRONG
router[httpMethod](fullPath, middlewares, routeHandler);
// middlewares adalah array, perlu di-spread!

// ✅ CORRECT
router[httpMethod](fullPath, ...middlewares, routeHandler);
// ...middlewares = spread semua elements
```

---

## 7. Status Implementasi

### ✅ **Yang Sudah Dilakukan di Video:**

1. **✅ Fix Critical Bug**
   - Ubah `target` → `target.prototype`
   - Di controller decorator
   - Untuk get middleware metadata

2. **✅ Export @Use Decorator**
   - Update decorators/index.ts
   - Export use.ts

3. **✅ Create Test Middleware**
   - Logger middleware
   - TypeScript types: Request, Response, NextFunction
   - Console.log untuk debugging

4. **✅ Test @Use Decorator**
   - Attach @Use(logger) ke route
   - Refresh browser
   - Verify console output

5. **✅ Cleanup Test Code**
   - Remove logger middleware
   - Remove @Use decorator
   - Clean imports

### 📊 **Progress:**

```
[████████████████████████████████] 100% Complete

✅ Fix target vs target.prototype bug
✅ Test @Use decorator
✅ Verify middleware execution
✅ Cleanup test code
✅ Understand middleware types
✅ Understand execution order
```

---

## 8. Summary

### ✅ **Yang Sudah Dipelajari:**

1. **Bug Fix: target vs target.prototype**
   - Constructor function vs prototype
   - Metadata location
   - Why reference matters

2. **@Use Decorator Testing**
   - Create logger middleware
   - Test with @Use decorator
   - Verify execution order

3. **Express Middleware Types**
   - RequestHandler type
   - NextFunction type
   - Type safety in decorators

4. **Middleware Execution**
   - Console.log verification
   - Multiple refreshes
   - Each refresh triggers middleware

5. **Cleanup Process**
   - Remove test code
   - Keep production code clean
   - Prepare for real middleware

### 🎯 **Konsep Kunci:**

- **target vs target.prototype** - Constructor vs methods location
- **Metadata Location** - Di prototype methods, bukan constructor
- **NextFunction** - Type untuk proceed ke next middleware
- **Testing Strategy** - Simple logger untuk verify behavior
- **Cleanup** - Remove test code setelah verified

### 🚀 **Next Steps:**

- Implement real-world middleware (auth, validation)
- Error handling middleware
- Body validation decorators
- Complete framework implementation

**Progress hingga ini:** 100% dari video ini! 🎉

Sekarang @Use decorator sudah **fully tested dan verified**! ✨
