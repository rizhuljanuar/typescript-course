# Body Validator Decorator - Pendahuluan & Setup

## 1. Inti Pembahasan (TL;DR)

Di video ini, instruktur mulai membangun **@BodyValidator decorator** untuk validasi request body:
1. **Masalah** - Perlu validasi bahwa request body memiliki properti yang dibutuhkan (email, password)
2. **Solusi** - Buat decorator @BodyValidator yang otomatis check required properties
3. **Strategy** - Sama seperti decorator lain: metadata → controller → middleware

**Hasil:** Setup awal body validator decorator dengan metadata system ✨

---

## 2. Visualisasi Konsep (Body Validator)

### 🎯 **Target: @BodyValidator Decorator**

```
┌──────────────────────────────────────────────────────────────────────────┐
│              TARGET: @BODYVALIDATOR DECORATOR                            │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  CONTOH PENGGUNAAN:                                                       │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  @Controller('auth')                                               │  │
│  │  class LoginController {                                           │  │
│  │                                                                    │  │
│  │    @Post('/login')                                                 │  │
│  │    @BodyValidator('email', 'password')  // Required properties!    │  │
│  │    postLogin(req: Request, res: Response) {                      │  │
│  │      // Di sini, req.body SUDAH tervalidasi                       │  │
│  │      // email dan password PASTI ada                               │  │
│  │      const { email, password } = req.body;                        │  │
│  │      // Login logic...                                            │  │
│  │    }                                                              │  │
│  │  }                                                                 │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                          ↓                                               │
│  VALIDATION FLOW:                                                        │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  1. Request masuk ke POST /auth/login                             │  │
│  │  2. @BodyValidator middleware dijalankan                           │  │
│  │  3. Cek: req.body ada?                                             │  │
│  │  4. Cek: req.body.email ada?                                       │  │
│  │  5. Cek: req.body.password ada?                                    │  │
│  │  6. Jika semua OK → next() → lanjut ke handler                    │  │
│  │  7. Jika tidak OK → return 400 error                              │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### 📋 **Perbandingan: Manual vs Decorator Validation**

```
┌──────────────────────────────────────────────────────────────────────────┐
│      MANUAL VALIDATION vs DECORATOR VALIDATION                           │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  MANUAL VALIDATION (repetitive, error-prone):                             │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  @Post('/login')                                                   │  │
│  │  postLogin(req: Request, res: Response) {                         │  │
│  │    // Manual validation di setiap handler                          │  │
│  │    if (!req.body) {                                                │  │
│  │      return res.status(400).send('Body required');                 │  │
│  │    }                                                               │  │
│  │    if (!req.body.email) {                                          │  │
│  │      return res.status(400).send('Email required');                │  │
│  │    }                                                               │  │
│  │    if (!req.body.password) {                                       │  │
│  │      return res.status(400).send('Password required');             │  │
│  │    }                                                               │  │
│  │    // ... actual login logic ...                                   │  │
│  │  }                                                                 │  │
│  │                                                                    │  │
│  │  ❌ Repetitive di setiap endpoint                                   │  │
│  │  ❌ Mudah lupa check beberapa properties                            │  │
│  │  ❌ Code duplication                                               │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                          ↓                                               │
│  DECORATOR VALIDATION (clean, reusable):                                 │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  @Post('/login')                                                   │  │
│  │  @BodyValidator('email', 'password')                               │  │
│  │  postLogin(req: Request, res: Response) {                         │  │
│  │    // req.body SUDAH tervalidasi otomatis!                         │  │
│  │    const { email, password } = req.body;                          │  │
│  │    // ... actual login logic ...                                   │  │
│  │  }                                                                 │  │
│  │                                                                    │  │
│  │  @Post('/register')                                                │  │
│  │  @BodyValidator('email', 'password', 'name')                       │  │
│  │  postRegister(req: Request, res: Response) {                      │  │
│  │    // req.body SUDAH tervalidasi otomatis!                         │  │
│  │    const { email, password, name } = req.body;                    │  │
│  │    // ... actual register logic ...                                │  │
│  │  }                                                                 │  │
│  │                                                                    │  │
│  │  ✅ Declarative - jelas required properties                         │  │
│  │  ✅ Reusable - pakai di semua endpoint                              │  │
│  │  ✅ Clean - handler hanya business logic                           │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### 🏗️ **Architecture: Body Validator System**

```
┌──────────────────────────────────────────────────────────────────────────┐
│           BODY VALIDATOR ARCHITECTURE                                    │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  1. DECORATOR DEFINITION                                                  │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  File: src/controllers/decorators/bodyValidator.ts                 │  │
│  │                                                                     │  │
│  │  export function BodyValidator(...keys: string[]) {                │  │
│  │    return function(target, key, descriptor) {                     │  │
│  │      Reflect.defineMetadata(                                      │  │
│  │        MetadataKeys.validator,  // ← New metadata key!             │  │
│  │        keys,  // ['email', 'password']                             │  │
│  │        target,                                                     │  │
│  │        key                                                         │  │
│  │      );                                                             │  │
│  │    };                                                                │  │
│  │  }                                                                   │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                          ↓                                               │
│  2. METADATA STORAGE                                                     │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  @BodyValidator('email', 'password')                               │  │
│  │  postLogin(req, res) { }                                           │  │
│  │                                                                     │  │
│  │  Metadata yang disimpan:                                            │  │
│  │  {                                                                  │  │
│  │    validator: ['email', 'password']  // Array of required keys     │  │
│  │  }                                                                  │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                          ↓                                               │
│  3. CONTROLLER WIRE-UP                                                   │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  File: src/controllers/decorators/controller.ts                    │  │
│  │                                                                     │  │
│  │  // Ambil validator metadata                                        │  │
│  │  const validatorKeys = Reflect.getMetadata<string[]>(              │  │
│  │    MetadataKeys.validator,                                         │  │
│  │    target.prototype,                                              │  │
│  │    key                                                             │  │
│  │  );                                                                  │  │
│  │                                                                     │  │
│  │  // Buat validation middleware                                      │  │
│  │  const bodyValidators = bodyValidators(validatorKeys);             │  │
│  │  // Returns: middleware function yang check required keys           │  │
│  │                                                                     │  │
│  │  // Wire up ke router                                               │  │
│  │  router.post('/auth/login',                                        │  │
│  │    bodyValidators,  // Check email & password                      │  │
│  │    postLogin        // Handler                                     │  │
│  │  );                                                                  │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                          ↓                                               │
│  4. VALIDATION MIDDLEWARE                                                │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  function bodyValidators(keys: string[]): RequestHandler {         │  │
│  │    return (req: Request, res: Response, next: NextFunction) => {  │  │
│  │      // Check req.body ada                                          │  │
│  │      if (!req.body) {                                               │  │
│  │        return res.status(400).send('Body required');               │  │
│  │      }                                                              │  │
│  │                                                                     │  │
│  │      // Check setiap required key                                   │  │
│  │      for (const key of keys) {                                      │  │
│  │        if (!req.body[key]) {                                        │  │
│  │          return res.status(400).send(`${key} required`);           │  │
│  │        }                                                            │  │
│  │      }                                                              │  │
│  │                                                                     │  │
│  │      next();  // All valid, proceed to handler                      │  │
│  │    };                                                                │  │
│  │  }                                                                   │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 📝 **Step 1: Update MetadataKeys Enum**

Tambahkan 'validator' key untuk menyimpan required properties:

#### File: `src/controllers/decorators/metadataKeys.ts` (UPDATED)

```typescript
/**
 * MetadataKeys Enum
 * 
 * Define semua metadata keys yang digunakan di decorator system
 * 
 * Recent addition:
 * - validator: untuk menyimpan array of required body properties
 */
export enum MetadataKeys {
  path = 'path',
  method = 'method',
  middleware = 'middleware',
  validator = 'validator'  // ← NEW! Untuk @BodyValidator decorator
}

/**
 * PENJELASAN:
 * 
 * New enum member: validator
 * - Value: 'validator'
 * - Purpose: Metadata key untuk @BodyValidator decorator
 * - Type: string[] (array of required property names)
 * 
 * Usage di @BodyValidator decorator:
 * Reflect.defineMetadata(
 *   MetadataKeys.validator,  // Key
 *   ['email', 'password'],   // Value (array of strings)
 *   target,
 *   key
 * );
 * 
 * Usage di @Controller decorator:
 * const validatorKeys = Reflect.getMetadata<string[]>(
 *   MetadataKeys.validator,  // Key
 *   target.prototype,
 *   key
 * );  // Returns: ['email', 'password']
 */
```

### 🔧 **Step 2: Buat bodyValidator.ts Decorator**

Buat file baru untuk @BodyValidator decorator:

#### File: `src/controllers/decorators/bodyValidator.ts`

```typescript
import 'reflect-metadata';
import { MetadataKeys } from './metadataKeys';

/**
 * @BodyValidator Decorator Factory
 * 
 * Validasi bahwa request body memiliki properti yang dibutuhkan
 * 
 * Features:
 * - Factory decorator yang menerima list of property names
 * - Support multiple required properties
 * - Automatic validation middleware generation
 * 
 * @param keys - Nama-nama properti yang wajib ada di req.body
 * 
 * Example:
 * @Post('/login')
 * @BodyValidator('email', 'password')
 * postLogin(req: Request, res: Response) {
 *   // req.body.email dan req.body.password PASTI ada
 *   const { email, password } = req.body;
 * }
 * 
 * @Post('/register')
 * @BodyValidator('email', 'password', 'name', 'confirmPassword')
 * postRegister(req: Request, res: Response) {
 *   // Semua properties PASTI ada
 *   const { email, password, name, confirmPassword } = req.body;
 * }
 */
export function bodyValidator(...keys: string[]) {
  // ─────────────────────────────────────────────────────────
  // FACTORY FUNCTION
  //    Menerima multiple arguments dengan rest parameter (...keys)
  //    keys adalah array of strings
  // ─────────────────────────────────────────────────────────
  
  /**
   * REST PARAMETER EXPLAINED:
   * 
   * ...keys (rest parameter) collects all arguments into array
   * 
   * Call: @BodyValidator('email', 'password')
   * → keys = ['email', 'password']
   * 
   * Call: @BodyValidator('email', 'password', 'confirmPassword')
   * → keys = ['email', 'password', 'confirmPassword']
   * 
   * Call: @BodyValidator('name')
   * → keys = ['name']
   * 
   * Ini membuat decorator flexible untuk berbagai jumlah required props
   */
  
  return function (
    target: any,
    key: string,
    descriptor: PropertyDescriptor
  ) {
    // ─────────────────────────────────────────────────────────
    // DEFINE VALIDATOR METADATA
    //    Simpan array of required keys di metadata
    // ─────────────────────────────────────────────────────────
    
    Reflect.defineMetadata(
      MetadataKeys.validator,  // Key: 'validator'
      keys,                    // Value: ['email', 'password']
      target,
      key
    );
    
    /**
     * METADATA STORAGE EXAMPLE:
     * 
     * @BodyValidator('email', 'password')
     * postLogin(req, res) { }
     * 
     * Metadata yang disimpan:
     * Reflect.defineMetadata(
     *   MetadataKeys.validator,
     *   ['email', 'password'],
     *   LoginController.prototype,
     *   'postLogin'
     * );
     * 
     * Location:
     * LoginController.prototype.postLogin [validator metadata]
     * 
     * Value:
     * ['email', 'password']
     * 
     * Untuk diambil nanti di controller decorator:
     * const keys = Reflect.getMetadata<string[]>(
     *   MetadataKeys.validator,
     *   target.prototype,
     *   'postLogin'
     * );
     * // Returns: ['email', 'password']
     */
  };
}

// Export sebagai alias untuk uppercase convention
export const BodyValidator = bodyValidator;

/**
 * NAMING CONVENTION NOTES:
 * 
 * Instruktur menyebut beberapa nama yang pernah dipakai:
 * 
 * 1. "Validate Body" - Pertama kali disebut
 * 2. "Body Validator" - Dipakai di video ini
 * 3. "Required Props" / "Required Request Properties" - Iterasi lain
 * 4. "Body Validator" - Final choice di video ini
 * 
 * Alasan memilih "bodyValidator":
 * - Jelas describe fungsinya
 * - Singkat dan mudah diingat
 * - Consistent dengan convention lain (lowercase for function)
 * 
 * Export pattern:
 * - export function bodyValidator() - Implementation
 * - export const BodyValidator = bodyValidator - Alias (optional)
 * 
 * Penggunaan:
 * import { bodyValidator } from './bodyValidator';  // lowercase
 * import { BodyValidator } from './bodyValidator';  // uppercase (jika ada alias)
 * 
 * @BodyValidator('email', 'password')  // Lebih clean dengan uppercase
 */
```

### 📦 **Step 3: Setup bodyValidators Helper Function**

Sebelum mengimplementasi di controller, buat helper function:

#### File: `src/controllers/decorators/controller.ts` (PREPARING)

```typescript
import 'reflect-metadata';
import { AppRouter } from '../../AppRouter';
import { Methods } from './methods';
import { MetadataKeys } from './metadataKeys';
import { RequestHandler, Request, Response, NextFunction } from 'express';

/**
 * bodyValidators Helper Function
 * 
 * Buat middleware yang validasi required properties di request body
 * 
 * @param keys - Array of property names yang harus ada
 * @returns RequestHandler - Middleware function
 * 
 * Logic:
 * 1. Check req.body ada
 * 2. Check semua required keys ada di req.body
 * 3. Jika ada yang missing → return 400 error
 * 4. Jika semua ada → call next()
 */
function bodyValidators(keys: string[]): RequestHandler {
  /**
   * FACTORY PATTERN:
   * 
   * bodyValidators adalah factory function yang:
   * - Menerima array of keys
   * - Returns middleware function
   * 
   * Contoh:
   * const validator = bodyValidators(['email', 'password']);
   * 
   * validator adalah middleware:
   * (req, res, next) => {
   *   // Validation logic here
   * }
   * 
   * Ini memungkinkan kita membuat custom middleware untuk setiap endpoint
   * berdasarkan required keys yang berbeda-beda
   */
  
  return function (req: Request, res: Response, next: NextFunction) {
    /**
     * MIDDLEWARE FUNCTION:
     * 
     * Ini adalah actual middleware yang akan di-run pada request time
     * 
     * Parameters:
     * - req: Request object dengan body property
     * - res: Response object untuk sending error responses
     * - next: Function untuk proceed ke next middleware jika valid
     * 
     * Reference dari Context7 - Express Validator:
     * Similar dengan body() function dari express-validator:
     * body('email').notEmpty()
     * body('password').notEmpty()
     * 
     * Tapi kita buat custom implementation yang lebih simple
     */
    
    // ─────────────────────────────────────────────────────────
    // VALIDATION LOGIC (NEXT VIDEO)
    //─────────────────────────────────────────────────────────
    
    // TODO: Check req.body ada
    // TODO: Check semua keys ada di req.body
    // TODO: Return error jika missing
    // TODO: Call next() jika valid
    
    /**
     * PSEUDOCODE (untuk next video):
     * 
     * 1. Check req.body exists:
     *    if (!req.body) {
     *      return res.status(400).send('Request body is required');
     *    }
     * 
     * 2. Check each required key:
     *    for (const key of keys) {
     *      if (!(key in req.body)) {
     *        return res.status(400).send(`Property ${key} is required`);
     *      }
     *    }
     * 
     * 3. All valid, proceed:
     *    next();
     * 
     * Error Response:
     * - Status: 400 Bad Request
     * - Message: Clear error message
     * 
     * Reference dari Context7:
     * Express validator pattern:
     * const errors = validationResult(req);
     * if (!errors.isEmpty()) {
     *   return res.status(400).json({ errors: errors.array() });
     * }
     */
  };
}

/**
 * WHY SEPARATE FUNCTION?
 * 
 * Instruktur membuat bodyValidators sebagai separate function karena:
 * 
 * 1. Controller decorator sudah "pretty bloated"
 *    - Banyak logic di controller decorator
 *    - Perlu di-refactor untuk maintainability
 * 
 * 2. Separation of Concerns
 *    - bodyValidators: Validation logic
 *    - Controller: Routing logic
 * 
 * 3. Reusability
 *    - bodyValidators bisa dipakai di tempat lain
 *    - Easy to test
 * 
 * 4. Readability
 *    - Controller decorator lebih clean
 *    - Validation logic terisolasi
 * 
 * Next step: Integrasi bodyValidators ke controller decorator
 */
```

### 🎨 **Step 4: Penggunaan di Controller (Preview)**

Contoh bagaimana decorator akan digunakan:

#### File: `src/controllers/loginController.ts` (PREVIEW)

```typescript
import { Request, Response } from 'express';
import { Controller, Post, BodyValidator } from './decorators';

@Controller('auth')
class LoginController {
  
  /**
   * POST /auth/login
   * 
   * Validasi email dan password di request body
   */
  @Post('/login')
  @BodyValidator('email', 'password')  // ← Required properties
  postLogin(req: Request, res: Response): void {
    // Di sini, req.body SUDAH tervalidasi
    // email dan password PASTI ada
    
    const { email, password } = req.body;
    
    // Business logic untuk login
    // Check credentials, create session, dll
  }
  
  /**
   * POST /auth/register
   * 
   * Validasi email, password, name, dan confirmPassword
   */
  @Post('/register')
  @BodyValidator('email', 'password', 'name', 'confirmPassword')
  postRegister(req: Request, res: Response): void {
    // Semua properties PASTI ada
    const { email, password, name, confirmPassword } = req.body;
    
    // Business logic untuk register
  }
  
  /**
   * PENGGUNAAN ADVANCED:
   * 
   * Bisa combine dengan middleware lain:
   * 
   * @Post('/protected-action')
   * @Use(requireAuth)  // 1. Check auth
   * @BodyValidator('action', 'data')  // 2. Validate body
   * protectedAction(req, res) {
   *   // req.user ada (dari requireAuth)
   *   // req.body.action dan req.body.data ada (dari BodyValidator)
   * }
   */
}

export { LoginController };

/**
 * EXPECTED BEHAVIOR:
 * 
 * Request VALID:
 * POST /auth/login
 * Body: { "email": "test@example.com", "password": "secret" }
 * Response: 200 OK (handler executes)
 * 
 * Request INVALID - Missing Body:
 * POST /auth/login
 * Body: (empty)
 * Response: 400 Bad Request - "Request body is required"
 * 
 * Request INVALID - Missing Email:
 * POST /auth/login
 * Body: { "password": "secret" }
 * Response: 400 Bad Request - "Property email is required"
 * 
 * Request INVALID - Missing Password:
 * POST /auth/login
 * Body: { "email": "test@example.com" }
 * Response: 400 Bad Request - "Property password is required"
 */
```

---

## 4. Referensi dari Context7

### 📚 **Express Validator dari Context7**

Berdasarkan dokumentasi express-validator dari Context7:

```typescript
// Express Validator Pattern dari Context7
import { body, validationResult } from 'express-validator';

/**
 * body() Function
 * 
 * Shorthand untuk check() yang hanya mengecek req.body
 * 
 * @param fields - string | string[] - Nama field(s) yang divalidasi
 * @param message - string - Error message (optional)
 * @returns ValidationChain
 * 
 * Source: Context7 - express-validator documentation
 */

// Example 1: Single field validation
app.post('/login', [
  body('email').isEmail().withMessage('Invalid email'),
  body('password').notEmpty().withMessage('Password required')
], (req, res) => {
  const errors = validationResult(req);
  if (!errors.isEmpty()) {
    return res.status(400).json({ errors: errors.array() });
  }
  // Process login
});

// Example 2: Multiple fields with shorthand
app.post('/register', [
  body('name').notEmpty(),
  body('email').isEmail(),
  body('password').isLength({ min: 6 })
], (req, res) => {
  const errors = validationResult(req);
  if (!errors.isEmpty()) {
    return res.status(400).json({ errors: errors.array() });
  }
  // Process registration
});

/**
 * PERBANDINGAN:
 * 
 * Express Validator (Context7):
 * - Sophisticated validation dengan chaining
 * - Banyak built-in validators (isEmail, isLength, dll)
 * - Error handling otomatis
 * 
 * Custom Body Validator (Kita):
 * - Simple validation (required fields only)
 * - Custom implementation untuk belajar
 * - Full control atas behavior
 * 
 * Similarities:
 * - Sama-sama menggunakan middleware
 * - Sama-sama validate req.body
 * - Sama-sama return 400 jika invalid
 */
```

### 💡 **Best Practices dari Context7**

1. **Validate Early**
   ```typescript
   // GOOD - Validate di middleware
   app.post('/data',
     validateBody,
     processData  // Handler tidak perlu validate lagi
   );
   
   // AVOID - Validate di handler
   app.post('/data', (req, res) => {
     if (!req.body.email) { return res.status(400)... }
     // Validation logic bercampur dengan business logic
   });
   ```

2. **Clear Error Messages**
   ```typescript
   // GOOD - Specific error messages
   if (!req.body.email) {
     return res.status(400)
       .send('Property email is required');
   }
   
   // AVOID - Generic error messages
   if (!req.body.email) {
     return res.status(400).send('Invalid data');
     // Tidak jelas apa yang missing
   }
   ```

3. **Type Safety**
   ```typescript
   // GOOD - Type-safe validation
   interface LoginBody {
     email: string;
     password: string;
   }
   
   function validateLoginBody(body: any): body is LoginBody {
     return typeof body.email === 'string' &&
            typeof body.password === 'string';
   }
   
   // AVOID - No type safety
   function validateBody(body: any) {
     return body.email && body.password;
     // Tidak mengecek types
   }
   ```

---

## 5. TypeScript Types untuk Body Validator

### 🎯 **Type Definitions**

```typescript
// ─────────────────────────────────────────────────────────
// BODY VALIDATOR TYPES
//─────────────────────────────────────────────────────────

import { Request } from 'express';

/**
 * Validator Keys Type
 * 
 * Array of property names yang required di request body
 * 
 * Type: string[]
 * 
 * Example:
 * ['email', 'password']
 * ['name', 'email', 'password', 'confirmPassword']
 */
type ValidatorKeys = string[];

/**
 * Request Body Interface
 * 
 * Generic interface untuk typed request body
 * 
 * Example:
 * interface LoginBody {
 *   email: string;
 *   password: string;
 * }
 * 
 * interface RegisterBody extends LoginBody {
 *   name: string;
 *   confirmPassword: string;
 * }
 */
interface RequestBody {
  [key: string]: any;
}

/**
 * Body Validator Metadata Type
 * 
 * Type dari metadata yang disimpan oleh @BodyValidator
 * 
 * Stored at: MetadataKeys.validator
 * Type: ValidatorKeys (string[])
 */
type BodyValidatorMetadata = ValidatorKeys;

/**
 * PENGGUNAAN DI PROJECT:
 * 
 * Di @BodyValidator decorator:
 * export function bodyValidator(...keys: string[]) {
 *   // keys: string[]
 *   // Example: ['email', 'password']
 *   
 *   Reflect.defineMetadata<ValidatorKeys>(
 *     MetadataKeys.validator,
 *     keys,
 *     target,
 *     key
 *   );
 * }
 * 
 * Di controller decorator:
 * const validatorKeys = Reflect.getMetadata<ValidatorKeys>(
 *   MetadataKeys.validator,
 *   target.prototype,
 *   key
 * );
 * // validatorKeys: string[]
 * // Example: ['email', 'password']
 */

// ─────────────────────────────────────────────────────────
// GENERIC BODY VALIDATOR TYPE
//─────────────────────────────────────────────────────────

/**
 * Typed Body Validator
 * 
 * Generic type untuk body validator dengan typed body
 * 
 * @param T - Type dari request body yang diharapkan
 * 
 * Example:
 * type LoginBody = {
 *   email: string;
 *   password: string;
 * };
 * 
 * @BodyValidator<LoginBody>('email', 'password')
 * postLogin(req: Request, res: Response) {
 *   // req.body typed as LoginBody
 *   const { email, password } = req.body;
 * }
 */
type TypedBodyValidator<T extends RequestBody> = (
  ...keys: (keyof T)[]
) => ClassDecorator;

/**
 * PENGGUNAAN GENERIC TYPE:
 * 
 * Ini adalah advanced type untuk future enhancement
 * 
 * Saat ini kita pakai simple string array:
 * @BodyValidator('email', 'password')
 * 
* Potensial upgrade dengan generics:
 * @BodyValidator<LoginBody>('email', 'password')
 * 
 * Type safety benefit:
 * - TypeScript akan check bahwa keys valid untuk T
 * - Auto-complete untuk key names
 * - Compile-time error jika typo
 */
```

---

## 6. Status Implementasi

### ✅ **Yang Sudah Dilakukan di Video:**

1. **✅ Update MetadataKeys Enum**
   - Tambahkan 'validator' key
   - Type: string[] (array of required property names)

2. **✅ Create bodyValidator.ts File**
   - Factory decorator dengan rest parameter (...keys)
   - Define validator metadata
   - Export bodyValidator function

3. **✅ Import Express Types**
   - Request, Response, NextFunction
   - RequestHandler type

4. **✅ Setup bodyValidators Helper**
   - Function signature
   - Factory pattern
   - Preparation untuk validation logic

5. **✅ Preparation for Controller Integration**
   - Siap integrasi ke controller decorator
   - Plan untuk refactor controller yang sudah "bloated"

### ⏳ **Yang Akan Dilakukan (Next Video):**

1. ⏳ Implement validation logic di bodyValidators
2. ⏳ Integrasikan ke controller decorator
3. ⏳ Wire up validation middleware ke router
4. ⏳ Test dengan real requests

### 📊 **Progress:**

```
[████████████████░░░░░░░░░░░░] 50% Complete

✅ MetadataKeys.enum updated
✅ bodyValidator.ts file created
✅ bodyValidators helper function signature
⏳ Validation logic implementation (NEXT)
⏳ Controller integration (NEXT)
⏳ Router wire-up (NEXT)
⏳ Testing (NEXT)
```

---

## 7. Summary

### ✅ **Yang Sudah Dipelajari:**

1. **Body Validator Concept**
   - Validasi required properties di request body
   - Automatic validation sebelum handler
   - Declarative approach dengan decorator

2. **Decorator Factory Pattern**
   - Rest parameter (...keys) untuk multiple arguments
   - Collect arguments into array
   - Store array di metadata

3. **Metadata System Extension**
   - New metadata key: validator
   - Store string[] array
   - Retrieve di controller decorator

4. **Factory Function for Middleware**
   - bodyValidators(keys) returns middleware
   - Custom middleware per endpoint
   - Based on different required keys

5. **Separation of Concerns**
   - bodyValidators: Validation logic
   - Controller: Routing logic
   - Prepare untuk refactor

### 🎯 **Konsep Kunci:**

- **Rest Parameter** - Collect multiple arguments into array
- **Factory Pattern** - Function yang returns function
- **Metadata Storage** - Save required keys untuk later use
- **Validation Middleware** - Automatic check sebelum handler
- **Separation of Concerns** - Isolate validation logic

### 🚀 **Next Steps:**

- Implement validation logic (check req.body, check keys)
- Integrasikan ke controller decorator
- Wire up ke router
- Test dengan real requests

**Progress hingga ini:** 50% dari body validator implementation! 🎯

Foundation sudah siap, tinggal implement validation logic di next video! ✨
