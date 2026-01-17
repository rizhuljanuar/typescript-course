# Protected Routes dengan Middleware requireAuth

## 1. Inti Pembahasan (TL;DR)

Di video ini kita belajar membuat **protected route** - route yang hanya bisa diakses oleh user yang sudah login. Alih-alih mengecek status login di setiap route handler, kita membuat **middleware** `requireAuth` yang lebih reusable dan mengikuti pola Express yang proper. Middleware ini mengecek session user, dan jika sudah login, memanggil `next()` untuk melanjutkan ke route handler, jika tidak, mengirim error 403 Forbidden.

## 2. Visualisasi Konsep (Type System)

### Diagram Alur Middleware requireAuth

```
Request GET /protected
         ↓
┌────────────────────────────────────────┐
│  Middleware: requireAuth               │
│  Cek: req.session &&                   │
│       req.session.loggedIn             │
└────────────────────────────────────────┘
         ↓                    ↓
      [TRUE]              [FALSE]
         ↓                    ↓
   next() dipanggil    res.status(403)
         ↓                 send("Not permitted")
┌────────────────────────────────────────┐
│  Route Handler: /protected             │
│  Hanya dijalankan jika next() dipanggil│
│  res.send("Welcome to protected route")│
└────────────────────────────────────────┘
```

### Visualisasi Middleware Chain

```
Request → [Middleware 1] → [Middleware 2] → [requireAuth] → [Route Handler]
            (bodyParser)      (logger)         (auth check)     (protected data)
               ↓                 ↓                  ↓                  ↓
             next()           next()          next() OR 403       res.send()
```

### Tabel Perbandingan: Tanpa vs Dengan Middleware

| Aspek | Tanpa Middleware (Inline Check) | Dengan Middleware requireAuth |
|-------|--------------------------------|-------------------------------|
| **Code Duplication** | Setiap route harus cek login | Satu middleware, dipakai berulang kali |
| **Maintainability** | Sulit mengubah logic login | Ubah di satu tempat saja |
| **Readability** | Route handler bercampur logic | Route handler fokus pada bisnis logic |
| **Reusability** | Tidak bisa reuse | Bisa dipakai di banyak route |
| **Express Pattern** | Tidak idiomatis | Mengikuti best practice Express |

### Visualisasi Tipe NextFunction

```typescript
// NextFunction adalah interface dari Express
interface NextFunction {
    // Dipanggil untuk melanjutkan ke middleware berikutnya
    (): void;
    // Bisa juga dipanggil dengan error
    (err: any): void;
}

// Dalam middleware kita:
const requireAuth = (
    req: Request,
    res: Response,
    next: NextFunction  // ← Tipe ini penting!
): void => {
    // Middleware tidak return value
    // Tapi memanggil next() untuk melanjutkan
};
```

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Middleware di Express

**Middleware** adalah function yang memiliki akses ke:
- **req** (Request object)
- **res** (Response object)
- **next** (Function untuk melanjutkan ke middleware berikutnya)

Middleware dieksekusi secara berurutan dalam request-response cycle. Setiap middleware bisa:
- Mengakhiri response dengan `res.send()`, `res.json()`, dll
- Memanggil `next()` untuk melanjutkan ke middleware/route handler berikutnya

### Konsep B: NextFunction Interface

`NextFunction` adalah interface TypeScript dari Express yang merepresentasikan fungsi `next`:

```typescript
interface NextFunction {
    (err?: any): void;
}
```

Penting untuk mengimpor ini saat membuat middleware dengan TypeScript agar type checking berjalan dengan benar.

### Konsep C: Route-Specific Middleware

Ada dua cara menggunakan middleware:

**1. Global Middleware (dengan `app.use()`):**
```typescript
// Dipanggil untuk SEMUA route
app.use(requireAuth);
```

**2. Route-Specific Middleware (sebagai argument):**
```typescript
// Hanya dipanggil untuk route ini
router.get('/protected', requireAuth, (req, res) => {
    // Handler ini hanya jalan jika requireAuth memanggil next()
});
```

Di video ini kita menggunakan **route-specific** karena hanya beberapa route yang butuh proteksi.

### Konsep D: Pattern `next()` lalu `return`

Video menunjukkan pattern penting:

```typescript
if (req.session && req.session.loggedIn) {
    next();   // Panggil next
    return;   // Lalu return (tidak return value)
}
```

Kenapa `return` di baris terpisah?
- Lebih jelas untuk engineer lain bahwa kita tidak return value
- `next()` tidak return apapun (void), jadi `return next()` technically valid tapi kurang explicit
- Mencegah kode di bawahnya dieksekusi (early return pattern)

### Konsep E: HTTP Status Code 403 Forbidden

Kita menggunakan `res.status(403)` untuk user yang tidak authorized:
- **401 Unauthorized**: User tidak identify dirinya (tidak ada token/session)
- **403 Forbidden**: User sudah identify, tapi tidak punya permission

Di kasus ini, 403 lebih tepat karena kita tahu user-nya (ada session), tapi tidak login.

## 4. Bedah Kode & Error

### Kode Middleware requireAuth

```typescript
// File: routes/loginRoutes.ts

import { Router, Request, Response, NextFunction } from 'express';

const router = Router();

// Middleware untuk mengecek autentikasi
const requireAuth = (
    req: Request,
    res: Response,
    next: NextFunction  // ← Penting: import NextFunction dari express
): void => {            // ← Anotasi return type void
    // Type guard untuk cek session
    if (req.session && req.session.loggedIn) {
        // User sudah login, lanjut ke next middleware/handler
        next();
        return;  // ← Early return pattern (lebih jelas)
    }

    // User tidak login atau tidak punya session
    res.status(403).send('Not permitted');
};

// Gunakan middleware di protected route
router.get('/protected', requireAuth, (req: Request, res: Response) => {
    // Kode ini hanya dijalankan jika requireAuth memanggil next()
    res.send('Welcome to protected route, logged in user');
});
```

### Penjelasan Tipe TypeScript

```typescript
// Import NextFunction dari express
import { NextFunction } from 'express';

// Middleware signature yang proper
const requireAuth = (
    req: Request,      // Object request dari Express
    res: Response,     // Object response dari Express
    next: NextFunction // Function untuk melanjutkan ke middleware berikutnya
): void => {           // Return type void (middleware tidak return value)

    // ... logic middleware
};
```

### Kode Lengkap dengan Semua Route

```typescript
// File: routes/loginRoutes.ts

import { Router, Request, Response, NextFunction } from 'express';

const router = Router();

// === MIDDLEWARE ===

// Middleware untuk mengecek apakah user sudah login
const requireAuth = (
    req: Request,
    res: Response,
    next: NextFunction
): void => {
    // Type guard: cek session exists dan user logged in
    if (req.session && req.session.loggedIn) {
        next();  // Lanjut ke route handler
        return;  // Early return (lebih jelas)
    }

    // User tidak punya akses
    res.status(403).send('Not permitted');
};

// === ROUTES ===

// Route: Halaman root (cek status login)
router.get('/root', (req: Request, res: Response) => {
    if (req.session && req.session.loggedIn) {
        res.send(`
            <div>
                <div>You are logged in</div>
                <a href="/logout">Logout</a>
            </div>
        `);
    } else {
        res.send(`
            <div>
                <div>You are NOT logged in</div>
                <a href="/login">Log in</a>
            </div>
        `);
    }
});

// Route: Login handler
router.post('/login', (req: Request, res: Response) => {
    const { email, password } = req.body;

    // Validasi input dengan type guard
    if (
        email &&
        typeof email === 'string' &&
        password &&
        typeof password === 'string' &&
        email.includes('@')
    ) {
        req.session = { loggedIn: true };
        res.redirect('/root');
    } else {
        res.send('Invalid email or password');
    }
});

// Route: Logout handler
router.get('/logout', (req: Request, res: Response) => {
    req.session = undefined;
    res.redirect('/root');
});

// Route: Protected route (hanya bisa diakses user yang login)
router.get('/protected', requireAuth, (req: Request, res: Response) => {
    // Kode di sini hanya dijalankan jika requireAuth memanggil next()
    // Kita bisa dengan aman mengasumsikan user sudah login
    res.send('Welcome to protected route, logged in user');
});

export default router;
```

### Referensi dari Context7

#### 1. Implement Middleware Functions di Express.js

```javascript
const express = require('express');
const app = express();

// Authentication middleware pattern
const authenticate = (req, res, next) => {
    const token = req.headers.authorization;
    if (token === 'Bearer valid-token') {
        req.user = { id: 1, name: 'John' };
        next();  // Lanjut ke route handler
    } else {
        res.status(401).json({ error: 'Unauthorized' });
    }
};

// Route-specific middleware
app.get('/protected', authenticate, (req, res) => {
    // Handler ini hanya jalan jika authenticate memanggil next()
    res.json({ message: 'Secret data', user: req.user });
});
```

#### 2. Middleware Functions Documentation

Menurut dokumentasi Express, middleware memiliki tiga parameter:
- **req** (object) - Request object dengan method, url, headers, body
- **res** (object) - Response object untuk sending responses
- **next** (function) - Calls next middleware in chain

**Authentication Middleware** harus:
- Mengecek kredensial (token, session, dll)
- Jika valid: panggil `next()` untuk lanjut
- Jika invalid: kirim error response (401/403)

#### 3. Chain Multiple Middleware

Kita bisa chain multiple middleware untuk satu route:

```javascript
// Multiple handlers on single route
const validate = (req, res, next) => {
    if (!req.body.title) {
        return res.status(400).json({ error: 'Title required' });
    }
    next();
};

const sanitize = (req, res, next) => {
    req.body.title = req.body.title.trim();
    next();
};

app.post('/articles',
    validate,      // Middleware 1
    sanitize,      // Middleware 2
    (req, res) => {
        // Route handler hanya jalan jika semua middleware memanggil next()
        res.status(201).json({
            id: Date.now(),
            title: req.body.title
        });
    }
);
```

#### 4. Error Handling Middleware vs Regular Middleware

Express membedakan middleware berdasarkan jumlah parameter:

```javascript
// Regular middleware (3 parameter)
app.use((req, res, next) => {
    console.log('Logging...');
    next();
});

// Error-handling middleware (4 parameter)
app.use((err, req, res, next) => {
    console.error(err.stack);
    res.status(500).json({ error: err.message });
});
```

## Ringkasan

1. **Middleware** adalah function yang punya akses ke req, res, dan next
2. **NextFunction** adalah interface TypeScript untuk fungsi `next()`
3. **Route-specific middleware** ditaruh sebagai argument sebelum route handler
4. **Pattern `next(); return;`** lebih jelas daripada `return next()`
5. **403 Forbidden** dipakai ketika user tidak punya permission (bukan 401)
6. **Reusability**: Middleware bisa dipakai di banyak route tanpa code duplication

## Catatan Penting

- Middleware harus mengimpor `NextFunction` dari `express`
- Return type middleware adalah `void` (tidak return value)
- Selalu gunakan type guard untuk optional properties seperti `req.session`
- Early return pattern (`next(); return;`) mencegah kode di bawah dieksekusi
- Video menutup dengan akan refleksi tentang bagaimana menulis kode ini dengan gaya TypeScript yang lebih proper

## Apa Selanjutnya?

Video ini menutup seri implementasi basic routes. Selanjutnya kita akan merefleksi dan memikirkan bagaimana menulis ulang kode ini dengan pola TypeScript yang lebih baik dan lebih type-safe.
