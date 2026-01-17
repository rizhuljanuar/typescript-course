# Session Management & Cookie-Session Middleware

## 1. Inti Pembahasan (TL;DR)

Implement login logic dengan **hardcoded credentials** (`hi@hi.com` / `password`). Setup **cookie-session middleware** untuk manage user sessions. `req.session` property digunakan untuk mark user sebagai logged in. Berbeda dengan body-parser, **cookie-session punya type definitions yang bagus** - otomatis extends `Request` interface dengan `session` property.

---

## 2. Visualisasi Konsep (Type System)

### 🔄 Session Flow with Cookie-Session

```
┌─────────────────────────────────────────────────────────────┐
│              SESSION MANAGEMENT FLOW                         │
└─────────────────────────────────────────────────────────────┘

     1. USER SUBMITS LOGIN FORM
        ↓
     POST /login
        ↓
┌─────────────────────────────────────────────────────────────┐
│  VALIDATE CREDENTIALS                                       │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ const { email, password } = req.body;              │   │
│  │                                                      │   │
│  │ if (email && password &&                             │   │
│  │     email === 'hi@hi.com' &&                        │   │
│  │     password === 'password') {                      │   │
│  │   // ✅ Valid credentials                           │   │
│  │ } else {                                            │   │
│  │   // ❌ Invalid credentials                         │   │
│  │ }                                                   │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
        ↓
     2. SET SESSION (If Valid)
        ↓
┌─────────────────────────────────────────────────────────────┐
│  COOKIE-SESSION MIDDLEWARE                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ app.use(cookieSession({                             │   │
│  │   keys: ['secret-key']  // Encrypt session          │   │
│  │ }));                                                │   │
│  │                                                      │   │
│  │ req.session = {                                     │   │
│  │   loggedIn: true,  ← Mark user as logged in         │   │
│  │   // ... custom data ...                            │   │
│  │ }                                                    │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
        ↓
     3. ENCRYPT & STORE IN COOKIE
        ↓
┌─────────────────────────────────────────────────────────────┐
│  BROWSER COOKIE                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Cookie: session=eyJsb2dnZWRJbiI6dHJ1ZX0...          │   │
│  │         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^              │   │
│  │         Encrypted session data                        │   │
│  │                                                      │   │
│  │ - Stored in browser                                  │   │
│  │ - Sent with every request                           │   │
│  │ - Server can decrypt & read                         │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
        ↓
     4. REDIRECT TO ROOT
        ↓
     res.redirect('/')
```

### 📋 Body-Parser vs Cookie-Session Type Definitions

```
┌─────────────────────────────────────────────────────────────┐
│    TYPE DEFINITION COMPARISON                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  BODY-PARSER (Bad Type Definitions) ❌                      │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ // @types/express (WRONG!)                          │   │
│  │ interface Request {                                  │   │
│  │   body: any;  ← Always exists? NO!                  │   │
│  │ }                                                    │   │
│  │                                                      │   │
│  │ Reality: req.body ONLY exists if middleware used    │   │
│  │ Solution: Manual custom interface RequestWithBody   │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  COOKIE-SESSION (Good Type Definitions) ✅                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ // @types/cookie-session (CORRECT!)                 │   │
│  │                                                      │   │
│  │ // 1. Extends Express Request automatically!        │   │
│  │ import * as express from 'express';                 │   │
│  │ declare module 'express' {                          │   │
│  │   interface Request extends CookieSessionInterfaces │   │
│  │ }                                                    │   │
│  │                                                      │   │
│  │ // 2. Adds optional session property                │   │
│  │ interface Request {                                  │   │
│  │   session?: {  ← Optional! Properly typed!         │   │
│  │     [key: string]: any;                              │   │
│  │   };                                                 │   │
│  │ }                                                    │   │
│  │                                                      │   │
│  │ Reality: req.session handled perfectly! ✅          │   │
│  │ No manual work needed!                              │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 🔑 Session Properties

```
┌─────────────────────────────────────────────────────────────┐
│          REQUEST SESSION OBJECT                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  req.session = {                                            │
│    loggedIn: true,     ← Custom property (our flag)         │
│    userId: '123',      ← Optional: User ID                 │
│    email: 'hi@hi.com', ← Optional: User email              │
│    loginTime: Date,    ← Optional: When logged in          │
│    // ... any custom data we want to store ...             │
│  }                                                          │
│                                                             │
│  Type: CookieSession | undefined                            │
│  - req.session exists if cookie-session middleware used     │
│  - Properties: { [key: string]: any }                       │
│  - Automatically persisted to browser cookie                │
│  - Sent with every HTTP request                            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 📌 Login Logic Requirements

Instruktur menjelaskan requirements:

1. **Hardcoded Credentials:**
   - Hanya SATU valid email & password combination
   - Tidak ada sign up / registration
   - Email: `hi@hi.com`, Password: `password`

2. **Session Management:**
   - Set flag di session saat login success
   - Redirect ke root (`/`) setelah login
   - Error message jika credentials invalid

3. **Session Persistence:**
   - Session data stored di browser cookie
   - Automatically sent dengan setiap request
   - Server dapat decrypt & read session data

---

### 🔧 Langkah 1: Implement Login Logic

#### A. Update POST /login Handler

```typescript
// src/routes/loginRoutes.ts

router.post('/login', (req: RequestWithBody, res: Response) => {
  const { email, password } = req.body;

  // Type guard: Pastikan email & password defined
  if (email && password) {
    // Hardcoded credentials check
    if (email === 'hi@hi.com' && password === 'password') {
      // ✅ Valid credentials
      // TODO: Set session & redirect
    } else {
      // ❌ Invalid credentials
      return res.send('Invalid email or password');
    }
  } else {
    // ❌ Missing email or password
    return res.status(422).send('Email and password are required');
  }
});
```

---

### 🔑 Langkah 2: Setup Cookie-Session Middleware

#### A. Import & Configure Middleware

```typescript
// src/index.ts

import express, { Request, Response } from 'express';
import bodyParser from 'body-parser';
import cookieSession from 'cookie-session';  // ← Import
import { router } from './routes/loginRoutes';

const app = express();

// ⚠️ PENTING: Middleware sebelum routes!
app.use(bodyParser.urlencoded({ extended: true }));

// Cookie-session middleware
app.use(cookieSession({
  keys: ['secret-key']  // Untuk encrypt session
}));

app.use(router);

app.listen(3000, () => {
  console.log('Listening on port 3000');
});
```

**Penjelasan `cookieSession` options:**

```typescript
cookieSession({
  keys: ['secret-key']  // Array of strings untuk encryption
})
```

- `keys`: Array of strings used untuk sign & encrypt session cookies
- Key bisa apa saja (hanya string)
- Multiple keys bisa digunakan untuk key rotation

**Kenapa array?**

```typescript
keys: ['old-key', 'current-key', 'future-key']
//   ^^^^^^^^^
//   First key untuk sign (current)
//   Other keys untuk verification (old/future)
```

---

### 📝 Langkah 3: Set Session on Successful Login

#### A. Implement Session Logic

```typescript
// src/routes/loginRoutes.ts

router.post('/login', (req: RequestWithBody, res: Response) => {
  const { email, password } = req.body;

  if (email && password) {
    if (email === 'hi@hi.com' && password === 'password') {
      // ✅ Valid credentials - Mark user as logged in
      req.session = {
        loggedIn: true
      };

      // Redirect ke root
      return res.redirect('/');
    } else {
      // ❌ Invalid credentials
      return res.send('Invalid email or password');
    }
  } else {
    // ❌ Missing email or password
    return res.status(422).send('Email and password are required');
  }
});
```

**Penjelasan `req.session`:**

```typescript
req.session = {
  loggedIn: true
}
```

- Set custom property `loggedIn` ke `true`
- Ini akan disimpan di browser cookie
- Otomatis dikirim dengan setiap subsequent request

---

### 🎯 Bagusnya Cookie-Session Type Definitions

Instruktur sangat impressed dengan cookie-session type definitions:

#### A. How Cookie-Session Extends Request

Instruktur menunjukkan dengan Command+Click:

```typescript
// @types/cookie-session/index.d.ts

import * as express from 'express';

// Module augmentation - extends Express Request!
declare module 'express' {
  export interface Request extends expressSession.Request {
    // Cookie-session adds properties to Request!
  }
}

interface CookieSessionInterfaces {
  // Optional session property
  session?: {
    [key: string]: any;  // Magic ticket! ✅
  };
}
```

**What's Happening:**

1. **Module Augmentation:**
   - Cookie-session modifies `express.Request` interface
   - Tambahkan `session` property secara otomatis
   - Tidak perlu manual custom interface!

2. **Optional Property:**
   ```typescript
   session?: { [key: string]: any }
   //        ^  ^^^^^^^^^^^^^^^^^^^^
   //        |  Can store any data
   //        Optional (might not exist)
   ```

3. **Properly Typed:**
   - TypeScript tahu `req.session` mungkin undefined
   - TypeScript tahu session itu object dengan string keys
   - No manual work needed!

---

### 📊 Comparison: Body-Parser vs Cookie-Session

| Aspect | Body-Parser | Cookie-Session |
|--------|-------------|----------------|
| **Type Definitions** | ❌ Poor | ✅ Excellent |
| **Extends Request** | ❌ Manual | ✅ Automatic |
| **Property Added** | `body: any` | `session?: { [key: string]: any }` |
| **Type Safety** | ❌ No (any type) | ✅ Yes (optional, proper typing) |
| **Manual Interface Needed** | ✅ Yes (`RequestWithBody`) | ❌ No |
| **Module Augmentation** | ❌ No | ✅ Yes |

**Instruktur's Comment:**

> *"Cookie session's type definition file is much, much better handled."*
>
> *"They did not really do a super great job with the type definition file [for body-parser], but cookie session took care of all this stuff for us."*

---

### 🧪 Langkah 4: Test Login Flow

#### A. Login dengan Correct Credentials

1. Visit `http://localhost:3000/login`
2. Enter email: `hi@hi.com`
3. Enter password: `password`
4. Click Submit

**Expected Result:**
- Redirect ke `http://localhost:3000/`
- Cookie `session` disimpan di browser

#### B. Login dengan Wrong Credentials

1. Enter email: `wrong@email.com`
2. Enter password: `wrongpass`
3. Click Submit

**Expected Result:**
- Stay di `/login`
- Show error: "Invalid email or password"

#### C. Login dengan Missing Fields

1. Leave fields empty
2. Click Submit

**Expected Result:**
- Status 422
- Show error: "Email and password are required"

---

### 🔍 Inspect Session Cookie

#### A. View Cookie in Browser DevTools

```javascript
// Browser Console
document.cookie
// "session=eyJsb2dnZWRJbiI6dHJ1ZX0..."

// Decode (for inspection)
atob("eyJsb2dnZWRJbiI6dHJ1ZX0...")
// "{"loggedIn":true}"
```

#### B. Check Session in Request Handler

```typescript
router.get('/', (req: Request, res: Response) => {
  // req.session sekarang available!
  if (req.session?.loggedIn) {
    res.send('Welcome! You are logged in.');
  } else {
    res.send('Please login.');
  }
});
```

---

## 4. Bedah Kode: Complete Implementation

### 📄 Updated `src/index.ts`

```typescript
import express, { Request, Response } from 'express';
import bodyParser from 'body-parser';
import cookieSession from 'cookie-session';
import { router } from './routes/loginRoutes';

const app = express();

// Body-parser middleware (parse form data)
app.use(bodyParser.urlencoded({ extended: true }));

// Cookie-session middleware (manage sessions)
app.use(cookieSession({
  keys: ['secret-key']  // Encrypt session
}));

// Mount routes
app.use(router);

app.listen(3000, () => {
  console.log('Listening on port 3000');
});
```

### 📄 Updated `src/routes/loginRoutes.ts`

```typescript
import { Router, Request, Response } from 'express';

interface RequestWithBody extends Request {
  body: Record<string, string | undefined>;
}

const router = Router();

// GET /login - Show login form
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

// POST /login - Handle login
router.post('/login', (req: RequestWithBody, res: Response) => {
  const { email, password } = req.body;

  // Validate credentials
  if (email && password && email === 'hi@hi.com' && password === 'password') {
    // Set session - mark user as logged in
    req.session = {
      loggedIn: true
    };

    // Redirect to root
    return res.redirect('/');
  }

  // Invalid credentials or missing fields
  return res.send('Invalid email or password');
});

export { router };
```

---

## 5. Referensi dari Context7

### 📚 Session Management Best Practices

Berdasarkan dokumentasi Express & cookie-session:

#### **Session Security**

```typescript
// Use environment variables for keys
app.use(cookieSession({
  keys: [
    process.env.SESSION_KEY_1 || 'fallback-key-1',
    process.env.SESSION_KEY_2 || 'fallback-key-2'
  ],
  name: 'session',  // Cookie name
  maxAge: 24 * 60 * 60 * 1000,  // 24 hours
  secure: process.env.NODE_ENV === 'production',  // HTTPS only in prod
  httpOnly: true,  // Prevent JavaScript access
  signed: true  // Sign cookies
}));
```

#### **Session Data Structure**

```typescript
// Define session interface
interface SessionData {
  loggedIn: boolean;
  userId?: string;
  email?: string;
  loginTime?: Date;
}

// Use session
router.post('/login', (req: Request, res: Response) => {
  const sessionData: SessionData = {
    loggedIn: true,
    userId: '123',
    email: 'user@example.com',
    loginTime: new Date()
  };

  req.session = sessionData;
  res.redirect('/');
});
```

#### **Check Session in Routes**

```typescript
// Middleware to check if user is logged in
function requireAuth(req: Request, res: Response, next: express.NextFunction) {
  if (req.session?.loggedIn) {
    next();  // User is authenticated
  } else {
    res.redirect('/login');  // Not authenticated
  }
}

// Protect routes
router.get('/protected', requireAuth, (req: Request, res: Response) => {
  res.send('Secret content');
});
```

---

## 6. Kesimpulan

### ✅ Implementation Checklist

- [x] Import `cookie-session` middleware
- [x] Configure `cookieSession({ keys: ['secret-key'] })`
- [x] Implement login logic dengan hardcoded credentials
- [x] Set `req.session.loggedIn = true` pada successful login
- [x] Redirect ke `/` setelah login
- [x] Handle invalid credentials dengan error message
- [x] Understand cookie-session type definitions (excellent!)

### 🎯 Key Takeaways

1. **Cookie-Session Middleware:**
   - Manages sessions menggunakan browser cookies
   - `keys` option untuk encrypt/decrypt session data
   - Automatically sent dengan setiap request

2. **Session Management:**
   - `req.session` object untuk store user data
   - Set custom properties (`loggedIn`, `userId`, etc.)
   - Persisted across requests (via cookie)

3. **Type Definitions Excellence:**
   - Cookie-session **properly extends** Express Request
   - Uses **module augmentation** (best practice!)
   - `session?: { [key: string]: any }` - properly typed!
   - No manual custom interface needed!

4. **Login Flow:**
   - Validate credentials (hardcoded)
   - Set session property pada success
   - Redirect ke root
   - Error message pada failure

### 🔑 Type Definition Quality

**Body-Parser:** ❌ Poor
- `body: any` - tidak helpful
- Manual custom interface needed

**Cookie-Session:** ✅ Excellent
- `session?: { [key: string]: any }` - properly typed
- Module augmentation works perfectly
- No manual work needed!

### 🚀 Next Step

Login flow sudah working! Di video selanjutnya kita akan:
- Implement root route `/` untuk check login status
- Tampilkan login/logout links berdasarkan session
- Implement logout functionality

**Ready to build the home route! 🏠**
