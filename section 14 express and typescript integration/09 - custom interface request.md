# Custom Interface: RequestWithBody - Real Solution

## 1. Inti Pembahasan (TL;DR)

Solusi **real** untuk type definition issue: **Buat custom interface** `RequestWithBody` yang **extends** `Request` dan **override** `body` property dengan tipe yang lebih akurat (`Record<string, string | undefined>`). Ini adalah **low-friction solution** yang tidak perlu modify type definitions di `node_modules`.

---

## 2. Visualisasi Konsep (Type System)

### 🔄 Interface Extension Pattern

```
┌─────────────────────────────────────────────────────────────┐
│         INTERFACE EXTENSION SOLUTION                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ORIGINAL Request Interface (@types/express)                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ interface Request {                                  │   │
│  │   method: string;                                    │   │
│  │   url: string;                                       │   │
│  │   headers: any;                                      │   │
│  │   body: any;  ← ❌ Too broad!                       │   │
│  │   // ... many other properties ...                   │   │
│  │ }                                                    │   │
│  └─────────────────────────────────────────────────────┘   │
│                          │                                  │
│                          │ extends                         │
│                          ▼                                  │
│  CUSTOM RequestWithBody Interface (Our Solution!)           │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ interface RequestWithBody extends Request {          │   │
│  │   // Inherits ALL properties from Request           │   │
│  │   method: string;                                    │   │
│  │   url: string;                                       │   │
│  │   headers: any;                                      │ │
│  │                                                      │   │
│  │   // ✅ OVERRIDE body with better type              │   │
│  │   body: Record<string, string | undefined>;         │   │
│  │ }                                                    │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📊 Before vs After

| **BEFORE (Using Request)** | **AFTER (Using RequestWithBody)** |
|---------------------------|----------------------------------|
| ```typescript```<br>```router.post('/login',```<br>```  (req: Request, res: Response) => {```<br>```  const { email } = req.body;```<br>```  res.send(email.toUpperCase());```<br>```  // ❌ No TypeScript error!```<br>```  // ❌ Runtime error if undefined!```<br>```});``` | ```typescript```<br>```router.post('/login',```<br>```  (req: RequestWithBody, res: Response) => {```<br>```  const { email } = req.body;```<br>```  ```<br>```  // ⚠️ TypeScript error!```<br>```  if (email) {```<br>```    // ✅ Type narrowed to string```<br>```    res.send(email.toUpperCase());```<br>```  } else {```<br>```    res.status(422).send('Email required');```<br>```  }```<br>```});``` |

### 🎯 Type Narrowing Flow

```
┌─────────────────────────────────────────────────────────────┐
│           TYPE NARROWING WITH TYPE GUARD                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  BEFORE Type Guard:                                         │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ const email = req.body.email;                       │   │
│  │ // Type: string | undefined                         │   │
│  │                                                      │   │
│  │ email.toUpperCase();  ❌ Error! might be undefined  │   │
│  └─────────────────────────────────────────────────────┘   │
│                          │                                  │
│                          ▼                                  │
│  Type Guard Check:                                          │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ if (email) {  // Truthiness check                    │   │
│  │   // Type: string  ← Narrowed!                      │   │
│  │   email.toUpperCase();  ✅ Safe!                    │   │
│  │ }                                                   │   │
│  │                                                      │   │
│  │ else {                                              │   │
│  │   // Type: undefined                                 │   │
│  │   // Handle undefined case                          │   │
│  │ }                                                   │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 💡 Solusi: Custom Interface

Instruktur's solution:

> *"We're going to create a new interface that is going to extend type Request. We're just going to override that one body property and give it a more appropriate type."*

**Kenapa ini solusi yang baik?**
- ✅ Tidak modify type definitions di `node_modules`
- ✅ Reuse semua existing type definitions dari `Request`
- ✅ Override hanya property yang bermasalah (`body`)
- ✅ Bisa digunakan di seluruh project

---

### 📝 Langkah 1: Define Custom Interface

#### A. Create Interface at Top of File

```typescript
// src/routes/loginRoutes.ts

import { Router, Request, Response } from 'express';
import { Record } from 'typescript';

// Define custom interface
interface RequestWithBody extends Request {
  body: Record<string, string | undefined>;
}

const router = Router();
```

**Penjelasan:**

```typescript
interface RequestWithBody extends Request {
//     ^^^^^^^^^^^^^^^    ^^^^^^^  ^
//     |                   |       |
//     |                   |       Extends original Request
//     |                   interface
//     Our custom interface name
```

**Apa yang terjadi?**

1. **Extends Request:**
   - Mewarisi SEMUA properties dari `Request`
   - `method`, `url`, `headers`, `params`, `query`, dll
   - Tidak perlu redefine semua properties

2. **Override `body` Property:**
   - Ganti tipe `body` dari `any` ke `Record<string, string | undefined>`
   - Property lain tetap sama

---

### 📋 Langkah 2: Use Custom Interface in Route Handler

#### A. Update Route Handler

```typescript
// src/routes/loginRoutes.ts

// BEFORE:
router.post('/login', (req: Request, res: Response) => {
  const { email } = req.body;
  res.send(email.toUpperCase());  // ❌ Unsafe!
});

// AFTER:
router.post('/login', (req: RequestWithBody, res: Response) => {
  const { email } = req.body;
  // ✅ TypeScript now knows email might be undefined!
  // ⚠️ TypeScript error: 'email' is possibly 'undefined'
  res.send(email.toUpperCase());
});
```

#### B. TypeScript Error Appears!

Sekarang TypeScript memberi warning:

```
TS2532: Object is possibly 'undefined'.
```

**Ini bagus!** TypeScript membantu kita catch potential error!

---

### 🛡️ Langkah 3: Add Type Guard

#### A. Implement Type Guard

```typescript
router.post('/login', (req: RequestWithBody, res: Response) => {
  const { email } = req.body;

  // Type guard: Check if email is defined
  if (email) {
    // TypeScript narrows type: email is string
    res.send(email.toUpperCase());  // ✅ Safe!
  } else {
    // Handle undefined case
    res.status(422).send('You must provide an email');
  }
});
```

#### B. Type Narrowing Explanation

```typescript
const { email } = req.body;
// Type: string | undefined

if (email) {
  // Type guard checks truthiness
  // Inside this block:
  // Type: string  ← Narrowed!

  email.toUpperCase();  // ✅ Safe
} else {
  // Inside this block:
  // Type: undefined

  email.toUpperCase();  // ❌ TypeScript error!
}
```

---

### 🧪 Langkah 4: Test dengan Invalid Form

#### A. Form dengan Wrong Names (Masih Salah)

```html
<!-- Masih salah dari demo sebelumnya -->
<form method="POST" action="/login">
  <input name="m" />      ← Bukan 'email'!
  <input name="p" />      ← Bukan 'password'!
  <button>Submit</button>
</form>
```

**Submit form:**
```
Response: "You must provide an email"
Status: 422 (Unprocessable Entity)
```

✅ **Perfect!** Kita handle invalid input dengan proper error message!

---

### 🧪 Langkah 5: Test dengan Valid Form

#### A. Fix Form Names

```html
<!-- Sekarang diperbaiki -->
<form method="POST" action="/login">
  <input name="email" />     ✅ Correct!
  <input name="password" />  ✅ Correct!
  <button>Submit</button>
</form>
```

**Submit form:**
```
Response: "TEST@TEST.COM"  ← Email dalam uppercase!
Status: 200
```

✅ **Success!** Code berjalan dengan benar!

---

### 📦 Langkah 6: Organize Interface untuk Reusability

#### A. Di File yang Sama (Current)

```typescript
// src/routes/loginRoutes.ts

import { Router, Request, Response } from 'express';

interface RequestWithBody extends Request {
  body: Record<string, string | undefined>;
}

const router = Router();

// Use interface multiple times in this file
router.post('/login', (req: RequestWithBody, res: Response) => {
  // ...
});

router.post('/register', (req: RequestWithBody, res: Response) => {
  // ...
});
```

#### B. Di Centralized File (Better untuk Multiple Files)

```typescript
// src/types/express.ts

import { Request } from 'express';

export interface RequestWithBody extends Request {
  body: Record<string, string | undefined>;
}

// Export untuk digunakan di file lain
export interface RequestWithSession extends Request {
  session?: {
    userId?: string;
    email?: string;
  };
}
```

**Usage di route files:**

```typescript
// src/routes/loginRoutes.ts

import { Router, Response } from 'express';
import { RequestWithBody } from '../types/express';

const router = Router();

router.post('/login', (req: RequestWithBody, res: Response) => {
  // ...
});

// src/routes/users.ts

import { Router, Response } from 'express';
import { RequestWithBody } from '../types/express';

const router = Router();

router.post('/users', (req: RequestWithBody, res: Response) => {
  // ...
});
```

---

## 4. Bedah Kode: Complete Implementation

### 📄 Complete `src/routes/loginRoutes.ts`

```typescript
import { Router, Request, Response } from 'express';

// Custom interface untuk request dengan body
interface RequestWithBody extends Request {
  body: Record<string, string | undefined>;
}

const router = Router();

// GET /login - Tampilkan form
router.get('/login', (req: Request, res: Response) => {
  res.send(`
    <form method="POST" action="/login">
      <div>
        <label>Email</label>
        <input name="email" />
      </div>
      <div>
        <label>Password</label>
        <input name="password" type="password" />
      </div>
      <button>Submit</button>
    </form>
  `);
});

// POST /login - Handle form submission
router.post('/login', (req: RequestWithBody, res: Response) => {
  const { email, password } = req.body;

  // Validate email
  if (!email) {
    return res.status(422).send('You must provide an email');
  }

  // Validate password
  if (!password) {
    return res.status(422).send('You must provide a password');
  }

  // Type narrowed: email & password are strings
  const upperEmail = email.toUpperCase();
  const maskedPassword = '*'.repeat(password.length);

  res.send(`Email: ${upperEmail}, Password: ${maskedPassword}`);
});

export { router };
```

### 📄 Centralized Types: `src/types/express.ts`

```typescript
// src/types/express.ts

import { Request } from 'express';

// Custom Request dengan proper body typing
export interface RequestWithBody extends Request {
  body: Record<string, string | undefined>;
}

// Custom Request dengan session
export interface RequestWithSession extends Request {
  session?: {
    userId?: string;
    email?: string;
    loggedIn?: boolean;
  };
}

// Custom Request dengan user (untuk authenticated requests)
export interface AuthenticatedRequest extends Request {
  user?: {
    id: number;
    email: string;
    name: string;
  };
}
```

---

## 5. Referensi dari Context7

### 📚 TypeScript Interface Extension

Berdasarkan dokumentasi TypeScript (pengetahuan umum):

#### **Extending Interfaces**

```typescript
// Base interface
interface Animal {
  name: string;
  age: number;
}

// Extended interface
interface Dog extends Animal {
  breed: string;
  bark(): void;
}

// Usage
const myDog: Dog = {
  name: 'Buddy',
  age: 3,
  breed: 'Golden Retriever',
  bark() {
    console.log('Woof!');
  }
};
```

#### **Overriding Properties**

```typescript
// Base interface
interface Shape {
  color: string;
  area: number;
}

// Override area property
interface Circle extends Shape {
  area: number;  // Same type
  radius: number;
}

// Override with different type
interface ReadonlyShape extends Shape {
  readonly color: string;  // Add readonly modifier
  area: number;  // Override with same type
}
```

#### **Multiple Inheritance**

```typescript
interface Flyable {
  fly(): void;
}

interface Swimmable {
  swim(): void;
}

// Multiple inheritance
interface Duck extends Flyable, Swimmable {
  quack(): void;
}

const duck: Duck = {
  fly() { console.log('Flying!'); },
  swim() { console.log('Swimming!'); },
  quack() { console.log('Quack!'); }
};
```

---

### 🎓 Best Practices: Custom Request Interfaces

#### 1. **Semantic Naming**

```typescript
// ❌ BAD: Tidak jelas
interface MyRequest extends Request {
  body: any;
}

// ✅ GOOD: Descriptive
interface RequestWithBody extends Request {
  body: Record<string, string | undefined>;
}

interface RequestWithSession extends Request {
  session?: { userId: string };
}

interface AuthenticatedRequest extends Request {
  user: { id: number; email: string };
}
```

#### 2. **Specific Types per Use Case**

```typescript
// Generic request dengan body
interface RequestWithBody extends Request {
  body: Record<string, any>;
}

// Specific request untuk login
interface LoginRequest extends Request {
  body: {
    email: string;
    password: string;
  };
}

// Specific request untuk user creation
interface CreateUserRequest extends Request {
  body: {
    name: string;
    email: string;
    age?: number;
  };
}
```

#### 3. **Export untuk Reusability**

```typescript
// src/types/express.ts
export interface RequestWithBody extends Request {
  body: Record<string, string | undefined>;
}

// src/routes/login.ts
import { RequestWithBody } from '../types/express';

router.post('/login', (req: RequestWithBody, res: Response) => {
  // ...
});

// src/routes/users.ts
import { RequestWithBody } from '../types/express';

router.post('/users', (req: RequestWithBody, res: Response) => {
  // ...
});
```

---

## 6. Kesimpulan

### ✅ Solusi: Custom Interface

**Kelebihan:**
- ✅ Tidak modify type definitions di `node_modules`
- ✅ Reuse existing `Request` interface
- ✅ Override hanya property yang bermasalah
- ✅ Bisa digunakan di seluruh project
- ✅ TypeScript membantu catch errors
- ✅ Type narrowing dengan type guards
- ✅ **Low-friction solution**

**Kekurangan:**
- ⚠️ Harus remember untuk pakai `RequestWithBody` bukan `Request`
- ⚠️ Manual process setiap kali define route handler
- ⚠️ Bukan solusi "perfect" (masih butuh discipline)

### 🎯 Key Takeaways

1. **Interface Extension:**
   - `extends Request` untuk inherit semua properties
   - Override `body` dengan tipe yang lebih akurat
   - `Record<string, string | undefined>` express optional strings

2. **Type Guards:**
   - `if (email)` untuk narrow dari `string | undefined` ke `string`
   - Handle `undefined` case dengan proper error response
   - Status 422 untuk invalid input

3. **Reusability:**
   - Define interface di centralized location untuk multiple files
   - Export interfaces untuk use across project
   - Semantic naming: `RequestWithBody`, `RequestWithSession`, etc.

4. **This is "Low-Friction Solution":**
   - Tidak terlalu twist Express
   - Minimal code changes
   - Basic type annotations
   - "Bare minimum" TypeScript

### 🔮 Preview: Ideal Solution

Instructor bilang:

> *"This is definitely a solution, but perhaps it's not the most ideal one because we have to remember to write that out."*

**Next:** Kita akan implement "ideal solution" yang lebih sophisticated! 🚀

### 📝 Status Checklist

- [x] Define custom interface `RequestWithBody`
- [x] Extend `Request` dan override `body` property
- [x] Update route handler untuk gunakan `RequestWithBody`
- [x] Add type guards untuk handle `undefined`
- [x] Test dengan invalid & valid form
- [x] Implement proper error handling (422 status)

**Next:** Implement sisa aplikasi auth, kemudian refactor ke "ideal solution"! 🛠️
