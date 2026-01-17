# Type Guards & Input Validation - Issue #3

## 1. Inti Pembahasan (TL;DR)

Masalah ketiga: **Input validation**. Type definitions mengatakan `req.body` adalah `any`, tapi sebenarnya bisa tidak memiliki properties yang kita expect (email, password). TypeScript tidak membantu kita validate input. Solusi: **Type guards** & **proper type definitions** (record type) untuk handle `undefined` values.

---

## 2. Visualisasi Konsep (Type System)

### ⚠️ ISSUE #3: Invalid Input Problem

```
┌─────────────────────────────────────────────────────────────┐
│              INVALID INPUT SCENARIO                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  FORM (Correct Names)                                        │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ <input name="email" />                              │   │
│  │ <input name="password" />                           │   │
│  └─────────────────────────────────────────────────────┘   │
│           ↓ Submit                                           │
│     req.body = { email: "...", password: "..." }             │
│                                                             │
│  FORM (Wrong Names - typo atau manual request!)              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ <input name="m" />         ← Changed!               │   │
│  │ <input name="p" />         ← Changed!               │   │
│  └─────────────────────────────────────────────────────┘   │
│           ↓ Submit                                           │
│     req.body = { m: "...", p: "..." }  ← No email/password! │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 🚨 Type Definition Failure

```
┌─────────────────────────────────────────────────────────────┐
│         TYPE DEFINITION vs REALITY                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  @types/express SAYS:                                       │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ interface Request {                                  │   │
│  │   body: any;  ← "Apa saja bisa!"                   │   │
│  │ }                                                    │   │
│  └─────────────────────────────────────────────────────┘   │
│           ↓                                                  │
│  TypeScript THINKS:                                         │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ "req.body itu 'any', jadi semua property aman!"     │   │
│  │ "req.body.email? Pasti ada!" ✅                     │   │
│  │ "req.body.password? Pasti ada!" ✅                  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  REALITY:                                                   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ req.body = { m: "...", p: "..." }  ← No email!     │   │
│  │ req.body.email = undefined  ❌                     │   │
│  │ req.body.password = undefined  ❌                  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 💡 Solution: Better Type Definition

```
┌─────────────────────────────────────────────────────────────┐
│         BETTER TYPE DEFINITION                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ❌ BEFORE (Type definition "berbohong"):                   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ interface Request {                                  │   │
│  │   body: any;  ← Tidak membantu!                     │   │
│  │ }                                                    │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ✅ AFTER (Type definition jujur):                         │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ interface Request {                                  │   │
│  │   body: Record<string, string | undefined>;         │   │
│  │        ^^^^^^  ^^^^^^^^^^^^^^^^^^^^^^^^             │   │
│  │        │  Keys are strings                          │   │
│  │        │  Values are string OR undefined            │   │
│  │ }                                                    │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  TypeScript SEKARANG:                                       │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ "req.body.email mungkin undefined!" ⚠️              │   │
│  │ "Kamu harus handle case undefined!"                 │   │
│  │ "Use type guard untuk check!"                       │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 🛡️ Type Guard Pattern

```
┌─────────────────────────────────────────────────────────────┐
│            TYPE GUARD PATTERN                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  WITHOUT Type Guard (UNSAFE):                               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ const { email } = req.body;                         │   │
│  │ res.send(email.toUpperCase());  ← 💥 Error if undefined!│  │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  WITH Type Guard (SAFE):                                   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ const email = req.body.email;                       │   │
│  │                                                      │   │
│  │ // Type guard narrows type                          │   │
│  │ if (email) {  // Checks for undefined/null          │   │
│  │   // TypeScript tahu email pasti string di sini!    │   │
│  │   res.send(email.toUpperCase());  ✅ Safe!          │   │
│  │ } else {                                            │   │
│  │   // Handle undefined case                          │   │
│  │   res.status(400).send('Email required');           │   │
│  │ }                                                    │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 📌 Recap: Issues 1 & 2

Instruktur recap 2 masalah sebelumnya:

#### **Issue #1: Middleware Runtime Modifications**

- Middleware (JavaScript) adds/removes/modifies properties di runtime
- TypeScript tidak tahu apa yang terjadi di dalam JavaScript functions
- TypeScript tidak bisa predict runtime behavior

#### **Issue #2: Type Definition "Lies"**

- `@types/express` mengatakan `req.body` selalu ada
- Kenyataannya: `req.body` hanya ada jika body-parser middleware digunakan
- Type definitions bukan "source of truth"

---

### 🎯 ISSUE #3: Invalid Input / Type Safety

#### **Masalah Utama:**

Instruktur menjelaskan:

> *"The third reason is the fact that whenever we have some outside source of information being provided to our server, we don't know that that information is correctly formed."*

**Translation:**
- Input dari luar (form submission, API request) tidak bisa dipercaya
- Bisa jadi properties yang kita expect tidak ada
- Atau properties ada tapi dengan nilai yang salah

#### **Ini Masalah Umum di Semua Server:**

Instruktur承认:

> *"That's true of any program or any server"*

**TAPI:**
- Masalah ini **diperburuk** oleh type definition file yang jelek
- TypeScript tidak memberi warning tentang potential issues
- Kita kehilangan benefit utama TypeScript

---

### 🔍 Demonstrasi: Invalid Form Submission

#### A. Normal Form (Correct)

```html
<!-- Form dengan nama properties yang benar -->
<form method="POST" action="/login">
  <input name="email" />      ← 'email' property
  <input name="password" />   ← 'password' property
  <button>Submit</button>
</form>
```

**Request body:**
```http
email=test@test.com&password=123456
```

**Setelah di-parse:**
```javascript
req.body = {
  email: "test@test.com",
  password: "123456"
}
```

#### B. Modified Form (Wrong Names)

Instruktur modify form names:

```html
<!-- Form dengan nama properties yang SALAH -->
<form method="POST" action="/login">
  <input name="m" />         ← 'm' property (bukan 'email'!)
  <input name="p" />         ← 'p' property (bukan 'password'!)
  <button>Submit</button>
</form>
```

**Request body:**
```http
m=test@test.com&p=123456
```

**Setelah di-parse:**
```javascript
req.body = {
  m: "test@test.com",
  p: "123456"
  // email: undefined  ❌
  // password: undefined  ❌
}
```

---

### 💥 Runtime Error

#### A. Code Tanpa Validation

```typescript
// src/routes/loginRoutes.ts

router.post('/login', (req: Request, res: Response) => {
  const { email, password } = req.body;

  // ❌ ASSUMES email is string, but could be undefined!
  res.send(email.toUpperCase());  // 💥 CRASH!
});
```

#### B. Submit Form dengan Wrong Names

**Result:**
```
TypeError: Cannot read property 'toUpperCase' of undefined
```

**Stack Trace:**
```
at router.post (/path/to/routes/loginRoutes.ts)
  res.send(email.toUpperCase());
             ^
TypeError: Cannot read properties of undefined (reading 'toUpperCase')
```

**Kenapa?**
```typescript
const { email, password } = req.body;
// email = undefined (tidak ada di req.body)
res.send(email.toUpperCase());
//        ^^^^^ undefined.toUpperCase() → CRASH!
```

---

### 🤔 TypeScript No Help!

**Masalah Besar:**

```typescript
// TypeScript: "✅ No errors! Everything looks great!"
router.post('/login', (req: Request, res: Response) => {
  const { email, password } = req.body;  // ✅ TypeScript OK
  res.send(email.toUpperCase());  // ✅ TypeScript OK
});
```

**Kenapa TypeScript Tidak Warning?**

```typescript
// @types/express mengatakan:
interface Request {
  body: any;  // "Apa saja bisa!"
}

// TypeScript berpikir:
// "req.body adalah 'any', jadi bisa sembarang property!"
// "req.body.email pasti ada!"
// "Dan pasti string!"
```

**Realita:**
- `req.body.email` bisa `undefined`
- `req.body.password` bisa `undefined`
- TypeScript tidak memberi warning sama sekali!

---

### 💡 Solution: Better Type Definition

Instruktur menunjukkan bagaimana memperbaiki type definition:

#### A. Current Type Definition (Problematic)

```typescript
// @types/express-serve-static-core/index.d.ts

export interface Request {
  // ...
  body: any;  // ❌ Tidak helpful!
  // ...
}
```

**Problem:**
- `any` berarti "apa saja"
- TypeScript tidak bisa detect errors
- No type safety

#### B. Better Type Definition (Record Type)

Instruktur modify type definition:

```typescript
// @types/express-serve-static-core/index.d.ts

export interface Request {
  // ...
  body: Record<string, string | undefined>;  // ✅ Better!
  //      ^^^^^^  ^^^^^^^^^^^^^^^^^^^^^^^^
  //      |  Keys: strings (tidak diketahui namanya)
  //      |  Values: string ATAU undefined
  // ...
}
```

**Penjelasan `Record<string, string | undefined>`:**

```typescript
Record<string, string | undefined>
// ^^^^^^  ^^^^^^  ^^^^^^^^^^^^^^^^^^^^
//   |      |              |
//   |      |              Values bisa string atau undefined
//   |      Keys adalah strings (tidak diketahui)
//   Object type
```

**Artinya:**
- `req.body` adalah object
- Keys-nya strings (tapi kita tidak tahu nama keys-nya)
- Values-nya bisa `string` ATAU `undefined`
- TypeScript sekarang tahu bahwa properties bisa `undefined`!

---

### 🛡️ Type Guard Pattern

#### A. Without Type Guard (Unsafe)

```typescript
router.post('/login', (req: Request, res: Response) => {
  const { email, password } = req.body;

  // ❌ TypeScript tidak warning (jika body: any)
  // ❌ Runtime error jika email undefined
  res.send(email.toUpperCase());
});
```

#### B. With Type Guard (Safe)

Dengan better type definition:

```typescript
router.post('/login', (req: Request, res: Response) => {
  const email = req.body.email;  // TypeScript tipe: string | undefined

  // ✅ Type guard checks if email is defined
  if (email) {
    // TypeScript narrows type di sini:
    // email: string (bukan lagi string | undefined)
    res.send(email.toUpperCase());  // ✅ Safe!
  } else {
    // Handle undefined case
    res.status(400).send('Email property is required');
  }
});
```

**Type Narrowing:**

```typescript
const email = req.body.email;  // Type: string | undefined

if (email) {
  // Type guard narrows type:
  // email: string  ← TypeScript tahu pasti string di sini!
  email.toUpperCase();  // ✅ Safe
} else {
  // email: undefined  ← TypeScript tahu undefined di sini
  // email.toUpperCase();  // ❌ TypeScript error!
}
```

---

### 📋 Complete Solution: Proper Validation

#### A. Type Guard dengan Validation

```typescript
router.post('/login', (req: Request, res: Response) => {
  const { email, password } = req.body;

  // Validate email
  if (!email) {
    return res.status(400).send('Email property is required');
  }

  // Validate password
  if (!password) {
    return res.status(400).send('Password property is required');
  }

  // TypeScript tahu email & password pasti string di sini
  const upperEmail = email.toUpperCase();
  const maskedPassword = '*'.repeat(password.length);

  res.send(`Email: ${upperEmail}, Password: ${maskedPassword}`);
});
```

#### B. Early Return Pattern

```typescript
router.post('/login', (req: Request, res: Response) => {
  const { email, password } = req.body;

  // Early returns untuk validation
  if (!email) {
    return res.status(400).send('Email is required');
  }

  if (!password) {
    return res.status(400).send('Password is required');
  }

  // Semua validation passed
  // TypeScript tahu email & password pasti defined
  res.send(`Login attempt: ${email}`);
});
```

---

### ⚠️ WARNING: Don't Modify Type Definitions!

Instruktur menjelaskan:

> *"Normally, we never make a change manually to a type definition file because this is technically a dependency."*

**Kenapa TIDAK BOLEH modify type definitions?**

1. **Dependencies:** Type definitions adalah npm dependencies
2. **Updates:** Setiap `npm install` akan overwrite changes
3. **Team collaboration:** Other developers tidak akan punya changes
4. **Best practice:** Modify files dalam `node_modules` adalah bad practice

**Instruktur hanya modify untuk demonstrasi!**

Setelah selesai, instrUTOR mengembalikan ke original:

```typescript
// KEMBALI ke original (jangan pakai Record type!)
body: any;
```

---

## 4. Bedah Kode: Type Guards

### 📄 Type Guard Examples

#### 1. **Basic Type Guard (Truthy Check)**

```typescript
function processValue(value: string | undefined) {
  if (value) {
    // Type narrowed to: string
    return value.toUpperCase();
  }
  return 'Default value';
}

// Usage
processValue('hello');  // "HELLO"
processValue(undefined);  // "Default value"
```

#### 2. **Type Guard with `typeof`**

```typescript
function processValue(value: string | number) {
  if (typeof value === 'string') {
    // Type narrowed to: string
    return value.toUpperCase();
  }
  // Type narrowed to: number
  return value.toFixed(2);
}

// Usage
processValue('hello');  // "HELLO"
processValue(3.14159);  // "3.14"
```

#### 3. **Type Guard with `in` Operator**

```typescript
interface User {
  name: string;
  email?: string;
}

function getUserInfo(user: User) {
  if ('email' in user) {
    // Type narrowed: User with email property
    return `${user.name} (${user.email})`;
  }
  return user.name;
}
```

#### 4. **Type Guard Function**

```typescript
// Custom type guard function
function isString(value: unknown): value is string {
  return typeof value === 'string';
}

// Usage
function processValue(value: unknown) {
  if (isString(value)) {
    // TypeScript tahu value is string
    return value.toUpperCase();
  }
  return 'Not a string';
}
```

---

## 5. Referensi dari Context7

### 📚 Type Guards in TypeScript

Berdasarkan dokumentasi TypeScript (pengetahuan umum):

#### **Type Guard Forms**

1. **`typeof` Type Guard**

```typescript
function padLeft(value: string, padding: string | number) {
  if (typeof padding === 'number') {
    // padding is number
    return Array(padding + 1).join(' ') + value;
  }
  // padding is string
  return padding + value;
}
```

2. **`instanceof` Type Guard**

```typescript
function logValue(value: Date | string) {
  if (value instanceof Date) {
    // value is Date
    console.log(value.toISOString());
  } else {
    // value is string
    console.log(value.toUpperCase());
  }
}
```

3. **Truthiness Check**

```typescript
function printLength(str: string | null | undefined) {
  if (str) {
    // str is string (not null/undefined)
    console.log(str.length);
  } else {
    console.log('No value');
  }
}
```

4. **Equality Check**

```typescript
function processValue(value: 'success' | 'error' | 'pending') {
  if (value === 'success') {
    // value is 'success'
    return 'Operation succeeded';
  }
  // value is 'error' | 'pending'
  return 'Operation not succeeded';
}
```

---

### 🎓 Input Validation Best Practices

#### 1. **Validate All External Input**

```typescript
router.post('/login', (req: Request, res: Response) => {
  const { email, password } = req.body;

  // Check if properties exist
  if (!email || !password) {
    return res.status(400).json({
      error: 'Email and password are required'
    });
  }

  // Check if values are strings
  if (typeof email !== 'string' || typeof password !== 'string') {
    return res.status(400).json({
      error: 'Invalid input types'
    });
  }

  // Check if strings are not empty
  if (email.trim() === '' || password.trim() === '') {
    return res.status(400).json({
      error: 'Email and password cannot be empty'
    });
  }

  // All validation passed
  res.send('Login successful');
});
```

#### 2. **Use Validation Libraries**

```typescript
import { body, validationResult } from 'express-validator';

router.post('/login',
  // Validation middleware
  [
    body('email').isEmail().withMessage('Invalid email'),
    body('password').isLength({ min: 6 }).withMessage('Password too short')
  ],
  (req: Request, res: Response) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({ errors: errors.array() });
    }

    // Validation passed
    res.send('Login successful');
  }
);
```

---

## 6. Kesimpulan

### ✅ 3 Masalah TypeScript + Express (Complete)

1. **Middleware Runtime Modifications**
   - Middleware modifikasi objects di runtime
   - TypeScript tidak tahu apa yang terjadi di JavaScript functions

2. **Type Definition "Lies"**
   - `@types/express` tidak selalu akurat
   - Assumptions yang mungkin tidak sesuai dengan kenyataan

3. **Invalid Input / Type Safety**
   - External input tidak bisa dipercaya
   - Type definitions tidak membantu validate input
   - Butuh type guards & proper validation

### 🎯 Key Takeaways

1. **Type Guards Are Essential:**
   - Narrow types dari `string | undefined` ke `string`
   - Handle semua potential `undefined` cases
   - Use truthiness checks, `typeof`, custom guards

2. **Record Type untuk Unknown Shapes:**
   - `Record<string, string | undefined>` lebih baik dari `any`
   - Express bahwa properties bisa undefined
   - TypeScript bisa memberi warnings

3. **NEVER Modify Type Definitions:**
   - Type definitions di `node_modules` tidak boleh diubah
   - Will be overwritten on updates
   - Bad practice untuk team collaboration

4. **TypeScript Benefit Lost:**
   - Dengan type definitions yang jelek, kita kehilakan type safety
   - TypeScript tidak memberi warnings untuk potential errors
   - Butuh manual validation & type guards

### 🔮 Next Steps

Instruktur bilang:

> *"Let's come back in the next video, and I'm going to show you a real solution that we can use if our type definition file is basically just like not up to par."*

**Next video:** Real solution tanpa modify type definitions! 🛠️
