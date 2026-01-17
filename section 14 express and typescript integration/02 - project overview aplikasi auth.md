# Project Overview: Aplikasi Authentication dengan Express + TypeScript

## 1. Inti Pembahasan (TL;DR)

Kita akan membangun **aplikasi authentication sederhana** dengan Express & TypeScript. Ada **2 versi implementasi**:
1. **Versi Simple** → Express biasa + type annotation minimal
2. **Versi Complex** → Refactor ke class-based OOP (goal utama kita)

Aplikasi ini tentang login/logout tanpa database, cuma hardcoded credentials untuk fokus ke integrasi TypeScript.

---

## 2. Visualisasi Konsep (Type System)

### 🎯 Alur Aplikasi Authentication

```
┌─────────────────────────────────────────────────────────────┐
│                    EXPRESS + TYPESCRIPT                     │
│                  Simple Auth Application                    │
└─────────────────────────────────────────────────────────────┘

┌──────────────┐
│  BROWSER     │
└──────┬───────┘
       │
       ▼
┌─────────────────────────────────────────────────────────────┐
│                     ROUTE HANDLERS                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  GET  /           →  Cek status login                       │
│                     │                                        │
│                     ├─ Tidak login → Tampilkan tombol Login  │
│                     └─ Sudah login → Tampilkan "Welcome"    │
│                                                             │
│  GET  /login      →  Form login (email + password)          │
│                                                             │
│  POST /login      →  Proses submit form                     │
│                     │                                        │
│                     ├─ Sukses → Redirect ke /                │
│                     └─ Gagal → Tampilkan error              │
│                                                             │
│  GET  /protected  →  Halaman khusus user yang login         │
│                     │                                        │
│                     ├─ Login → Tampilkan "Authorized"        │
│                     └─ Belum → Tampilkan "Denied" ❌        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📊 Struktur Project: 2 Versi Implementasi

| **Versi 1 (Simple)** | **Versi 2 (OOP Refactor)** |
|----------------------|---------------------------|
| ```typescript```<br>```// Type annotation minimal```<br>```app.get('/', (req, res) => {```<br>```  res.send('<h1>Hello</h1>')```<br>```})``` | ```typescript```<br>```// Full OOP dengan classes```<br>```class AuthController {```<br>```  showLogin(req: Request, res: Response) {```<br>```    res.send(this.renderForm())```<br>```  }```<br>```}``` |
| Express style biasa | Class-based architecture |
| Type annotations saja | Interfaces + Classes |
| Quick implementation | Refactor dari versi 1 |

---

## 3. Penjelasan Detail (Step-by-Step)

### 📌 Prasyarat Pengetahuan

Instruktur mengasumsikan kamu sudah paham:
- ✅ **Route handlers** → Menangani HTTP requests (GET, POST, etc.)
- ✅ **Middleware** → Functions yang proses request sebelum reach route handler
- ✅ **Express basic concepts** → app.get(), app.post(), app.use(), dll

**Belum paham Express?** 
→ Disarankan belajar Express dulu sebelum lanjut, karena ini kursus TypeScript, bukan kursus Express.

---

### 🎯 Apa yang Kita Bangun?

Aplikasi authentication **SUPER SEDERHANA** dengan fitur:

#### 1. **Route Utama (`GET /`)**
- Cek apakah user sudah login
- Jika **belum** → Tampilkan tombol/link ke halaman login
- Jika **sudah** → Tampilkan pesan "Welcome, you are logged in!"

#### 2. **Route Login (`GET /login`)**
- Tampilkan form HTML basic
- Input: Email + Password
- Tidak pakai view engine (EJS, Pug, dll)
- Cuma **plain HTML** dari Express server

```html
<!-- Contoh form login yang akan kita kirim -->
<form action="/login" method="POST">
  <input type="email" name="email" placeholder="Email">
  <input type="password" name="password" placeholder="Password">
  <button type="submit">Login</button>
</form>
```

#### 3. **Process Login (`POST /login`)**
- **Hardcoded credentials** (tidak ada database!)
- Misalnya: `email: test@test.com`, `password: 123456`
- Jika cocok → Set session/cookie, redirect ke `/`
- Jika salah → Tampilkan error message

#### 4. **Protected Route (`GET /protected`)**
- Hanya bisa diakses jika user SUDAH login
- Jika login → Tampilkan "You are authorized to see this"
- Jika belom → Tampilkan "Access Denied" ❌

---

### 🚫 Tidak Ada Fitur Kompleks!

Yang **TIDAK** kita buat:
- ❌ Database (MySQL, PostgreSQL, MongoDB)
- ❌ Sign up / Registrasi user baru
- ❌ Password hashing (bcrypt)
- ❌ JWT tokens
- ❌ Password reset via email
- ❌ View engine (EJS, Handlebars)

**Kenapa?** Karena fokus kita adalah **integrasi TypeScript**, bukan membuat auth system lengkap!

---

### 🔄 2 Pendekatan Implementasi

#### 🔵 **Versi 1: Simple Implementation (Speed Run)**

```typescript
import express from 'express';

const app = express();

// Type annotation minimal
app.get('/', (req: express.Request, res: express.Response) => {
  // Check login status from session/cookie
  const isLoggedIn = checkLogin(req);
  
  if (isLoggedIn) {
    res.send('<h1>Welcome! You are logged in.</h1>');
  } else {
    res.send(`
      <h1>Please Login</h1>
      <a href="/login">Go to Login</a>
    `);
  }
});

app.get('/login', (req: express.Request, res: express.Response) => {
  res.send(`
    <form method="POST" action="/login">
      <input type="email" name="email" required>
      <input type="password" name="password" required>
      <button>Login</button>
    </form>
  `);
});

app.post('/login', express.urlencoded({ extended: true }), 
  (req: express.Request, res: express.Response) => {
    const { email, password } = req.body;
    
    // Hardcoded check
    if (email === 'test@test.com' && password === '123456') {
      // Set session/cookie
      res.redirect('/');
    } else {
      res.send('Invalid credentials!');
    }
  }
);

app.get('/protected', (req: express.Request, res: express.Response) => {
  const isLoggedIn = checkLogin(req);
  
  if (isLoggedIn) {
    res.send('<h1>Authorized: You can see this!</h1>');
  } else {
    res.send('<h1>Access Denied!</h1>');
  }
});

app.listen(3000);
```

**Ciri-ciri Versi 1:**
- ✅ Express biasa (functional style)
- ✅ Type annotations hanya untuk `req` & `res`
- ✅ Cepat di-implementasi
- ❌ Tidak OOP, tidak reusable

---

#### 🟡 **Versi 2: OOP Refactor (Goal Kita!)**

Setelah versi 1 selesai, kita akan **refactor** menjadi:

```typescript
// Interface untuk request dengan session
interface AuthRequest extends express.Request {
  session?: { userId: string };
}

// Controller class untuk handle auth logic
class AuthController {
  private validCredentials = {
    email: 'test@test.com',
    password: '123456'
  };

  showHome(req: AuthRequest, res: express.Response) {
    if (this.isLoggedIn(req)) {
      res.send('<h1>Welcome! You are logged in.</h1>');
    } else {
      res.send(this.renderLoginPage());
    }
  }

  showLoginForm(req: AuthRequest, res: express.Response) {
    res.send(this.renderLoginForm());
  }

  processLogin(req: AuthRequest, res: express.Response) {
    const { email, password } = req.body;
    
    if (this.validateCredentials(email, password)) {
      this.setSession(req, email);
      res.redirect('/');
    } else {
      res.send('Invalid credentials!');
    }
  }

  showProtected(req: AuthRequest, res: express.Response) {
    if (this.isLoggedIn(req)) {
      res.send('<h1>Authorized: Secret content!</h1>');
    } else {
      res.status(401).send('<h1>Access Denied!</h1>');
    }
  }

  // Helper methods
  private isLoggedIn(req: AuthRequest): boolean {
    return req.session?.userId !== undefined;
  }

  private validateCredentials(email: string, password: string): boolean {
    return email === this.validCredentials.email && 
           password === this.validCredentials.password;
  }

  private setSession(req: AuthRequest, email: string): void {
    req.session = { userId: email };
  }

  private renderLoginPage(): string {
    return `<h1>Please Login</h1><a href="/login">Go to Login</a>`;
  }

  private renderLoginForm(): string {
    return `
      <form method="POST" action="/login">
        <input type="email" name="email" required>
        <input type="password" name="password" required>
        <button>Login</button>
      </form>
    `;
  }
}

// Application setup dengan class
class Application {
  private app: express.Application;
  private authController: AuthController;

  constructor() {
    this.app = express();
    this.authController = new AuthController();
    this.setupMiddleware();
    this.setupRoutes();
  }

  private setupMiddleware() {
    this.app.use(express.urlencoded({ extended: true }));
    this.app.use(express.json());
  }

  private setupRoutes() {
    this.app.get('/', (req, res) => this.authController.showHome(req, res));
    this.app.get('/login', (req, res) => this.authController.showLoginForm(req, res));
    this.app.post('/login', (req, res) => this.authController.processLogin(req, res));
    this.app.get('/protected', (req, res) => this.authController.showProtected(req, res));
  }

  listen(port: number) {
    this.app.listen(port, () => {
      console.log(`Server running on port ${port}`);
    });
  }
}

// Start application
const app = new Application();
app.listen(3000);
```

**Ciri-ciri Versi 2:**
- ✅ Full OOP dengan classes
- ✅ Interfaces untuk type safety
- ✅ Methods yang reusable & testable
- ✅ Separation of concerns (Controller vs App setup)
- ✅ Lebih kompleks tapi lebih maintainable

---

### 📋 Roadmap Implementasi

```
┌──────────────────────────────────────────────────────────┐
│            IMPLEMENTATION ROADMAP                        │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  STEP 1: Project Setup                                  │
│  ├── Initialize npm project                             │
│  ├── Install Express & TypeScript                       │
│  └── Setup tsconfig.json                                │
│                                                          │
│  STEP 2: Versi 1 (Simple) ⚡                             │
│  ├── Route: GET / (home)                                │
│  ├── Route: GET /login                                  │
│  ├── Route: POST /login                                 │
│  └── Route: GET /protected                              │
│                                                          │
│  STEP 3: Versi 2 (OOP Refactor) 🔄                      │
│  ├── Create AuthController class                        │
│  ├── Create Application class                           │
│  ├── Define interfaces (AuthRequest)                    │
│  └── Refactor semua routes ke class methods             │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 4. Bedah Kode & Konsep dari Context7

### 📚 Referensi: Express Route Handlers (Context7)

Berdasarkan dokumentasi Express resmi:

#### Basic Routing Pattern
```typescript
import express from 'express';
const app = express();

// Simple route handler
app.get('/', (req, res) => {
  res.send('Hello World');
});

// Route with parameters
app.get('/users/:id', (req, res) => {
  const userId = req.params.id;
  res.send(`User ID: ${userId}`);
});

// Multiple HTTP methods
app.route('/login')
  .get((req, res) => {
    res.send('<form>Login form</form>');
  })
  .post((req, res) => {
    // Process login
    res.redirect('/');
  });
```

#### Middleware Pattern untuk Auth
```typescript
// Authentication middleware
function requireAuth(req: express.Request, res: express.Response, next: express.NextFunction) {
  if (req.session?.userId) {
    next(); // User authenticated, proceed
  } else {
    res.status(401).send('Access Denied');
  }
}

// Protected route with middleware
app.get('/protected', requireAuth, (req, res) => {
  res.send('Secret content');
});
```

#### Router Modular (Context7 Best Practice)
```typescript
// Terpisah dalam file terpisah (misal: routes/auth.ts)
const express = require('express');
const router = express.Router();

router.get('/login', (req, res) => {
  res.send('Login page');
});

router.post('/login', (req, res) => {
  // Process login
});

module.exports = router;

// Di main app
const authRoutes = require('./routes/auth');
app.use('/', authRoutes);
```

---

### 🎓 Type Annotations untuk Express

Dari Context7, Express 5 punya **improved TypeScript compatibility**:

```typescript
import express, { Request, Response, NextFunction } from 'express';

const app = express();

// Type annotations untuk route handlers
app.get('/', (req: Request, res: Response) => {
  res.send('Hello');
});

// Middleware dengan proper typing
const logger = (req: Request, res: Response, next: NextFunction) => {
  console.log(`${req.method} ${req.path}`);
  next();
};

app.use(logger);
```

**Interface Extension untuk Custom Properties:**
```typescript
// Extend Express Request interface
declare global {
  namespace Express {
    interface Request {
      session?: {
        userId?: string;
        email?: string;
      };
    }
  }
}

// Sekarang session property ter-type dengan aman
app.get('/', (req: Request, res: Response) => {
  if (req.session?.userId) {
    res.send(`Welcome ${req.session.email}`);
  }
});
```

---

## 5. Kesimpulan

### 🎯 Target Pembelajaran

1. **Versi 1 (Simple):**
   - Express biasa + type annotations
   - Fokus routing & middleware
   - Quick implementation

2. **Versi 2 (OOP):**
   - Refactor ke classes & interfaces
   - Memahami challenge integrasi TypeScript dengan library JS
   - Pattern yang reusable untuk project lain

### 💡 Key Takeaways

- ✅ Aplikasi auth sederhana tanpa database (hardcoded credentials)
- ✅ 4 route utama: `/`, `/login` (GET & POST), `/protected`
- ✅ 2 pendekatan: simple (functional) vs complex (OOP)
- ✅ Focus ke integrasi TypeScript, bukan Express features

**Next video:** Project setup dengan npm & TypeScript configuration! 🚀
