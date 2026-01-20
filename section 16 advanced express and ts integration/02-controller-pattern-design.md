# Mendesain Pattern Controller dengan Decorators

## 1. Inti Pembahasan (TL;DR)

Di video ini, instruktur merancang **pattern Controller-based** menggunakan decorators untuk Express. Alih-alih mendefinisikan rute secara manual dengan `router.get()`, `router.post()`, kita akan menggunakan decorators seperti `@Get()`, `@Post()`, `@Use()`, dan `@Controller()` untuk membuat kode lebih **declarative** dan **terorganisir**. Ini mirip dengan framework seperti NestJS atau routing-controllers.

---

## 2. Visualisasi Konsep (Perbandingan Pattern)

### 📊 Perbandingan: Express Tradisional vs Express + Decorators

| Aspek | Express Tradisional | Express + Decorators |
|-------|---------------------|----------------------|
| **Definisi Route** | `router.get('/login', handler)` | `@Get('/login')` di atas method |
| **Struktur Kode** | Fungsi-fungsi terpisah | Class-based dengan methods |
| **Middleware** | Manual chaining | `@Use(middleware)` decorator |
| **Validasi** | Manual di dalam handler | `@ValidateBody()` decorator |
| **Type Safety** | Terbatas | ✅ Full TypeScript support |
| **Readability** | Perlu scroll banyak file | Self-documenting dengan decorators |

### 🎯 Arsitektur yang Akan Kita Bangun

```
┌─────────────────────────────────────────────────────────────────┐
│                    CONTROLLER PATTERN                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  @Controller('auth')  ← Prefix untuk semua routes di class ini  │
│  class LoginController {                                         │
│                                                                  │
│    @Get('/login')           │                                     │
│    getLogin() {             │  GET /auth/login                   │
│      // tampilkan form      │                                     │
│    }                        │                                     │
│                                                                  │
│    @Post('/login')          │                                     │
│    @ValidateBody(['email',  │  POST /auth/login                  │
│      'password'])           │  + Validasi body wajib              │
│    postLogin() {            │                                     │
│      // proses login        │                                     │
│    }                        │                                     │
│                                                                  │
│    @Use(requireAuth)        │                                     │
│    @Get('/dashboard')       │  GET /auth/dashboard               │
│    getDashboard() {         │  + Middleware auth jalan dulu       │
│      // protected route     │                                     │
│    }                        │                                     │
│  }                                                           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 🔍 Mapping Route ke Decorators

```
TRADISIONAL                           DENGAN DECORATORS
─────────────────────────────────────────────────────────────────────

router.get('/login', (req, res) => {    @Get('/login')
  res.send('form')                      getLogin(req, res) {
})                                        res.send('form')
                                        }

router.post('/login',                  @Post('/login')
  (req, res) => {                      @ValidateBody(['email', 'password'])
    if (!req.body.email) {             postLogin(req, res) {
      return res.status(400)             // email & password
        .send('Email required')           // terjamin ada!
    }                                   }
    // proses login
  })
─────────────────────────────────────────────────────────────────────
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 📚 **Referensi: routing-controllers Library**

Instruktur menunjukkan dokumentasi dari **Express Decorators** library (mirip dengan `routing-controllers` dari TypeStack). Pattern yang akan kita bangun sangat mirip dengan library tersebut.

Contoh dari `routing-controllers` (TypeStack):

```typescript
import { Controller, Get, Post, Put, Delete, Param, Body } from 'routing-controllers';

@Controller('/users')
export class UserController {
  @Get()
  getAll() {
    return 'This action returns all users';
  }

  @Get('/:id')
  getOne(@Param('id') id: number) {
    return 'This action returns user #' + id;
  }

  @Post()
  post(@Body() user: User) {
    return 'Saving user...';
  }
}
```

### 🎯 **Tujuan Kita: Transform Login Routes**

Instruktur membuka file `loginRoutes.ts` yang ada di project Express. File ini berisi definisi route tradisional:

```typescript
// ❌ CARA LAMA (Tradisional)
import { Router } from 'express';

const router = Router();

// GET /login - tampilkan form
router.get('/login', (req, res) => {
  res.send(`
    <form method="POST">
      <input name="email" />
      <input name="password" type="password" />
      <button>Submit</button>
    </form>
  `);
});

// POST /login - proses login dengan validasi manual
router.post('/login', (req, res) => {
  const { email, password } = req.body;

  // Validasi manual 😓
  if (!email || !password) {
    return res.status(400).send('Email dan password wajib diisi!');
  }

  // Logika login...
  res.send('Login berhasil!');
});

// GET /protected - dengan middleware manual
router.get('/protected', requireAuth, (req, res) => {
  res.send('Halaman protek');
});

export { router };
```

### ✨ **Cara Baru dengan Decorators**

Sekarang instruktur menunjukkan bagaimana kode di atas bisa ditulis ulang dengan decorators:

```typescript
// ✅ CARA BARU (Dengan Decorators - Tujuan Kita)
import { Get, Post, Use, ValidateBody, Controller } from './decorators';

@Controller('auth') // Prefix: semua route mulai dengan /auth
class LoginController {
  @Get('/login')
  getLogin(req: any, res: any) {
    res.send(`
      <form method="POST">
        <input name="email" />
        <input name="password" type="password" />
        <button>Submit</button>
      </form>
    `);
  }

  @Post('/login')
  @ValidateBody(['email', 'password']) // Otomatis validasi!
  postLogin(req: any, res: any) {
    // Di sini, req.body.email dan req.body.password
    // TERJAMIN ada! Tidak perlu validasi manual lagi 😍

    const { email, password } = req.body;
    res.send('Login berhasil!');
  }

  @Use(requireAuth) // Middleware otomatis jalan
  @Get('/protected')
  getProtected(req: any, res: any) {
    res.send('Halaman protek');
  }
}
```

### 🔧 **4 Tipe Decorator yang Akan Kita Buat**

Instruktur merinci 4 jenis decorator yang perlu diimplementasikan:

#### 1️⃣ **Method Decorators untuk Routing**
- `@Get(route)` 
- `@Post(route)`
- `@Put(route)`
- `@Delete(route)`

**Fungsi:** Meng-associatkan method class dengan route tertentu di Express router.

```typescript
@Get('/users')
getUsers() { ... } // Mapping ke: app.get('/users', getUsers)

@Post('/users')
createUser() { ... } // Mapping ke: app.post('/users', createUser)
```

#### 2️⃣ **Body Validator Decorator**
- `@ValidateBody(['email', 'password'])`

**Fungsi:** Otomatis memvalidasi bahwa request body memiliki properti yang diinginkan.

```typescript
@Post('/login')
@ValidateBody(['email', 'password'])
login(req, res) {
  // Di sini, req.body.email dan req.body.password
  // TERJAMIN ada dan ter-validasi!
}
```

**Keuntungan:**
- ✅ Tidak perlu menulis validasi manual berulang kali
- ✅ Error response otomatis jika body tidak valid
- ✅ Kode lebih clean dan fokus pada business logic

#### 3️⃣ **Middleware Decorator**
- `@Use(middlewareFunction)`

**Fungsi:** Menghubungkan middleware function ke method atau controller.

```typescript
// Definisi middleware
const requireAuth = (req, res, next) => {
  if (!req.isAuthenticated()) {
    return res.status(401).send('Unauthorized');
  }
  next();
};

// Penggunaan
@Use(requireAuth)
@Get('/dashboard')
getDashboard(req, res) {
  // requireAuth otomatis jalan sebelum method ini
  res.send('Dashboard');
}
```

**Referensi dari Context7 (routing-controllers):**
```typescript
@UseBefore(CompressionMiddleware)
@Get('/data')
getData() {
  // CompressionMiddleware jalan dulu, baru method ini
}
```

#### 4️⃣ **Class Decorator untuk Controller**
- `@Controller(prefix)`

**Fungsi:** Menandai class sebagai controller dan memberikan prefix untuk semua routes di dalamnya.

```typescript
@Controller('auth') // Prefix: /auth
class LoginController {
  @Get('/login')    // Full route: /auth/login
  getLogin() { ... }

  @Post('/login')   // Full route: /auth/login
  postLogin() { ... }

  @Get('/dashboard') // Full route: /auth/dashboard
  getDashboard() { ... }
}
```

**Tanpa prefix:**
```typescript
@Controller() // Tidak ada prefix
class HomeController {
  @Get('/')         // Full route: /
  index() { ... }

  @Get('/about')    // Full route: /about
  about() { ... }
}
```

### 🎨 **Complete Example: Semua Decorators Bersama**

```typescript
import { 
  Controller, 
  Get, 
  Post, 
  Use, 
  ValidateBody 
} from './decorators';

// Middleware yang sudah ada
const requireAuth = (req: any, res: any, next: any) => {
  if (!req.session?.userId) {
    return res.status(401).json({ error: 'Unauthorized' });
  }
  next();
};

@Controller('auth') // Semua route di /auth/*
export class LoginController {
  // Route: GET /auth/login
  @Get('/login')
  getLogin(req: any, res: any) {
    res.send(`
      <h1>Login Form</h1>
      <form method="POST" action="/auth/login">
        <input name="email" placeholder="Email" required />
        <input name="password" type="password" placeholder="Password" required />
        <button>Login</button>
      </form>
    `);
  }

  // Route: POST /auth/login
  // Body: { email: string, password: string }
  @Post('/login')
  @ValidateBody(['email', 'password']) // Auto-validate!
  postLogin(req: any, res: any) {
    // Tidak perlu validasi manual lagi! 😊
    const { email, password } = req.body;
    
    // Logika login...
    res.json({ message: 'Login successful', email });
  }

  // Route: GET /auth/dashboard
  // Middleware: requireAuth jalan dulu
  @Use(requireAuth)
  @Get('/dashboard')
  getDashboard(req: any, res: any) {
    // req.session.userId terjamin ada
    res.json({ message: 'Welcome to dashboard!' });
  }
}
```

---

## 4. Bedah Kode & Error

### 📝 **Kode Saat Ini (Login Routes Tradisional)**

Instruktur menunjukkan kode yang sudah ada:

```typescript
// loginRoutes.ts - Kode yang ada
import { Router, Request, Response } from 'express';
import { requireAuth } from './middlewares/requireAuth';

const router = Router();

// GET /login
router.get('/login', (req: Request, res: Response) => {
  res.send(`
    <form method="POST" action="/login">
      <input name="email" type="email" required />
      <input name="password" type="password" required />
      <button>Login</button>
    </form>
  `);
});

// POST /login
router.post('/login', (req: Request, res: Response) => {
  const { email, password } = req.body;

  // 😓 Manual validation yang repetitive
  if (!email) {
    return res.status(400).json({ error: 'Email is required' });
  }
  
  if (!password) {
    return res.status(400).json({ error: 'Password is required' });
  }

  // Logika login...
  res.json({ message: 'Login successful' });
});

// GET /protected - dengan middleware
router.get('/protected', requireAuth, (req: Request, res: Response) => {
  res.json({ message: 'Protected route' });
});

export { router };
```

### 🎯 **Target: Kode dengan Decorators**

Instruktur menulis kode contoh (pseudo-code) di editor:

```typescript
// loginRoutes.ts - Target yang ingin dicapai
import { 
  Controller, 
  Get, 
  Post, 
  Use, 
  ValidateBody 
} from './decorators';

@Controller('auth') // Prefix untuk semua routes
class LoginController {
  // GET /auth/login
  @Get('/login')
  getLogin(req: any, res: any) {
    res.send(`
      <form method="POST">
        <input name="email" />
        <input name="password" type="password" />
        <button>Submit</button>
      </form>
    `);
  }

  // POST /auth/login dengan validasi otomatis
  @Post('/login')
  @ValidateBody(['email', 'password']) // ✨ Magic di sini!
  postLogin(req: any, res: any) {
    // Email & password TERJAMIN ada
    // Tidak per if (!email) checks lagi! 🎉
    const { email, password } = req.body;
    
    // Logika login...
    res.json({ message: 'Login successful' });
  }

  // GET /auth/protected dengan middleware otomatis
  @Use(requireAuth) // ✨ Middleware otomatis!
  @Get('/protected')
  getProtected(req: any, res: any) {
    // User sudah ter-authenticate
    res.json({ message: 'Protected data' });
  }
}
```

### ⚠️ **Catatan Penting: Ini Hanya Contoh!**

Instruktur menekankan bahwa kode di atas **hanya contoh target** dan **bukan kode yang berfungsi** saat ini. Instruktur bahkan menulis komentar:

```typescript
// DO NOT WRITE - Ini hanya contoh!
// Saya akan hapus semua ini segera
```

**Ini adalah "Goal" atau "Target" yang akan kita capai** melalui implementasi decorator system di video-video berikutnya.

---

## 5. Tantangan Implementasi

### 🧠 **Kenapa Ini Sulit?**

Instruktur memberi warning bahwa implementasi decorator system ini akan:

1. **"Pretty darn crazy"** - Kode akan cukup kompleks
2. **"Put on your thinking cap"** - Perlu berpikir keras
3. **"Not walk through every tiny aspect"** - Tidak semua detail dijelaskan (karena akan terlalu panjang)

### 🔍 **Mystery Function yang Belum Dijelaskan**

Instruktur menyebut ada "mysterious" function yang akan dibutuhkan:

```typescript
@Controller('auth') // ← Bagaimana ini bekerja?
class LoginController {
  @Get('/login') // ← Bagaimana ini tahu harus register ke router?
  getLogin() { ... }
}
```

**Pertanyaan yang belum terjawab:**
- Bagaimana decorator tahu tentang Express router?
- Bagaimana decorator `@Controller` bisa melihat semua decorators di method-methodnya?
- Bagaimana metadata disimpan dan diakses?
- Bagaimana router benar-benar di-register ke Express app?

**Jawabannya:** Kita akan menggunakan **Reflect Metadata API** dan **TypeScript decorators** yang sudah kita pelajari di Section 15!

---

## 6. Roadmap Implementasi

### 📌 **Apa yang Akan Kita Pelajari di Video Berikutnya:**

1. **Implementasi `@Get`, `@Post`, `@Put`, `@Delete` decorators**
   - Method decorators yang menghubungkan method class ke Express router

2. **Implementasi `@ValidateBody` decorator**
   - Parameter decorator untuk validasi request body

3. **Implementasi `@Use` decorator**
   - Method decorator untuk applying middleware

4. **Implementasi `@Controller` decorator**
   - Class decorator untuk mengumpulkan semua routes dan register ke Express app

5. **Metadata Reflection System**
   - Menggunakan `Reflect.defineMetadata()` dan `Reflect.getMetadata()`
   - Menyimpan informasi routes, middleware, dan validators

6. **Router Builder**
   - Function yang membaca metadata dari class controller
   - Mendaftarkan routes ke Express app secara otomatis

---

## 7. Referensi dari Context7 (routing-controllers)

### 📚 **Pattern yang Kita Ikuti**

Dari dokumentasi `routing-controllers` (TypeStack), kita mengambil inspirasi:

```typescript
import 'reflect-metadata'; // Penting! Akan kita bahas
import { 
  Controller, 
  Get, 
  Post, 
  Param, 
  Body, 
  UseBefore 
} from 'routing-controllers';

@Controller('/users')
export class UserController {
  @Get()
  getAll() {
    return 'This action returns all users';
  }

  @Get('/:id')
  getOne(@Param('id') id: number) {
    return 'This action returns user #' + id;
  }

  @Post()
  @UseBefore(CompressionMiddleware) // Middleware
  post(@Body({ validate: true }) user: User) {
    return 'Saving user...';
  }
}
```

**Persamaan dengan yang akan kita bangun:**
- ✅ `@Controller` class decorator dengan prefix
- ✅ `@Get`, `@Post` method decorators
- ✅ `@UseBefore` untuk middleware (kita sebut `@Use`)
- ✅ `@Body` dengan validation (kita sebut `@ValidateBody`)
- ✅ Class-based controller structure

---

## 8. Checklist Persiapan

Sebelum lanjut ke implementasi, pastikan kamu paham:

- [ ] **TypeScript Decorators** (class, method, parameter decorators)
- [ ] **Express Router** dan **Middleware**
- [ ] **Request/Response pattern** di Express
- [ ] **Manual validation** yang repetitif (ini yang mau kita hilangkan!)

---

## 🚀 Ready untuk Implementasi?

Di video berikutnya, instruktur akan menunjukkan **masalah/issue** yang akan kita hadapi saat mengimplementasikan pattern ini. Ini akan membantu kita memahami kenapa implementasinya "crazy" dan memerlukan pemahaman yang mendalam tentang decorators dan metadata.

**Next:** Kita akan belajar tentang tantangan teknis dan bagaimana mengatasinya! 🎯
