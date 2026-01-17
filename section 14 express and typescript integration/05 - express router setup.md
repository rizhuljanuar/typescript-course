# Express Router Setup - Modular Routes

## 1. Inti Pembahasan (TL;DR)

Kita akan reorganize route handlers dengan **Express Router** untuk menjaga kode tetap modular. Alih-alih menaruh semua routes di `index.ts`, kita buat file `routes/loginRoutes.ts` yang export router object. Ini pendekatan **typical Express style** (tanpa classes).

---

## 2. Visualisasi Konsep (Type System)

### 📁 Struktur File Baru

```
server/
├── src/
│   ├── index.ts                 ← Main entry point
│   │   └── Import & mount router
│   │
│   └── routes/                  ← NEW: Modular routes
│       └── loginRoutes.ts       ← Router untuk auth-related routes
│           └── Export { router }
│
└── build/
    ├── index.js
    └── routes/
        └── loginRoutes.js
```

### 🔄 Flow Request dengan Router

```
┌─────────────────────────────────────────────────────────────┐
│                    EXPRESS APPLICATION                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  index.ts (Main App)                                        │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ import express from 'express';                       │   │
│  │ const app = express();                               │   │
│  │                                                      │   │
│  │ import { router } from './routes/loginRoutes';      │   │
│  │ app.use(router);  ← Mount router ke app             │   │
│  └─────────────────────────────────────────────────────┘   │
│                          │                                  │
│                          ▼                                  │
│  routes/loginRoutes.ts (Modular Router)                     │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ import { Router } from 'express';                   │   │
│  │ const router = Router();                            │   │
│  │                                                      │   │
│  │ router.get('/', (req, res) => { ... });  ← Route 1  │   │
│  │ router.get('/login', (req, res) => { ... });        │   │
│  │ router.post('/login', (req, res) => { ... });       │   │
│  │ router.get('/logout', (req, res) => { ... });       │   │
│  │ router.get('/protected', (req, res) => { ... });    │   │
│  │                                                      │   │
│  │ export { router };  ← Export router object          │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 📊 Perbandingan: Tanpa Router vs Dengan Router

| **Tanpa Router (Semua di index.ts)** | **Dengan Router (Modular)** |
|-------------------------------------|----------------------------|
| ```typescript```<br>```// index.ts```<br>```const app = express();```<br>```app.get('/', ...);```<br>```app.get('/login', ...);```<br>```app.post('/login', ...);```<br>```app.get('/logout', ...);```<br>```app.get('/protected', ...);```<br>```// 100+ baris code...``` | ```typescript```<br>```// index.ts```<br>```const app = express();```<br>```import { router } from './routes/loginRoutes';```<br>```app.use(router);```<br>```// Clean & simple!``` |
| Semua routes di satu file | Routes terorganisir di file terpisah |
| File cepat besar & sulit maintain | Modular & mudah dikelola |
| Sulit untuk scale up | Mudah tambah router baru |

---

## 3. Penjelasan Detail (Step-by-Step)

### 📌 Kenapa Perlu Router?

Instruktur menjelaskan:

> *"We could toss all those [route handlers] directly into this index file, but well, this file would probably get really large really quickly."*

**Masalah tanpa Router:**
- Kita butuh **5-7 route handlers** untuk aplikasi auth ini
- Semua di satu file → `index.ts` jadi sangat besar
- Sulit untuk maintain & navigasi code

**Solusi dengan Router:**
- Organize routes by feature (auth, users, products, etc.)
- Setiap router di file terpisah
- Main app (`index.ts`) tinggal mount routers

---

### 📁 Langkah 1: Buat Folder & File Router

#### A. Buat Folder `routes`

```bash
# Di dalam src/ folder
mkdir src/routes
```

**Struktur folder:**
```
src/
├── index.ts
└── routes/
    └── loginRoutes.ts  ← Akan kita buat
```

#### B. Buat File `loginRoutes.ts`

```typescript
// src/routes/loginRoutes.ts
```

**⚠️ Penting: Nama File Convention**

Instruktur menggunakan **lowercase** untuk nama file:
- ✅ `loginRoutes.ts` (bukan `LoginRoutes.ts`)
- Kenapa? Karena **tidak export class**

**Convention:**
| File Naming | Export | Artinya |
|-------------|--------|---------|
| `LoginRoutes.ts` | `export class LoginRoutes` | Export class |
| `loginRoutes.ts` | `export { router }` | Export router/function |

Ingat dari pelajaran sebelumnya:
- **Capital letter** = Exporting a **class**
- **lowercase letter** = Exporting functions/objects lain

---

### 🔧 Langkah 2: Setup Router di `loginRoutes.ts`

#### A. Import Router dari Express

```typescript
// src/routes/loginRoutes.ts
import { Router } from 'express';
```

**Apa itu `Router` dari Express?**

Instruktur menjelaskan:

> *"If you've never used the router before from Express, it's essentially just like the app object we were looking at."*

**Persamaan Router vs App:**

| Property | `app` (Express Application) | `router` (Express Router) |
|----------|----------------------------|--------------------------|
| Type | Express Application | Router (sub-app) |
| Method | `app.get()`, `app.post()` | `router.get()`, `router.post()` |
| Usage | Main application | Modular routes |
| Mounting | Top-level | Mounted ke app |

#### B. Create Router Instance

```typescript
// src/routes/loginRoutes.ts
import { Router } from 'express';

const router = Router();
```

**⚠️ TANPA `new` keyword!**

```typescript
// ❌ WRONG: Tidak pakai 'new'
const router = new Router();

// ✅ CORRECT: Langgil call function
const router = Router();
```

Kenapa? Karena `Router()` adalah **factory function**, bukan class constructor.

---

### 🛣️ Langkah 3: Add Route Handler ke Router

#### A. Tambah Root Route

```typescript
// src/routes/loginRoutes.ts
import { Router, Request, Response } from 'express';

const router = Router();

router.get('/', (req: Request, res: Response) => {
  res.send('<h1>Hi there</h1>');
});
```

**Persamaan dengan `app.get()`:**

```typescript
// Di index.ts (pakai app)
app.get('/', (req: Request, res: Response) => {
  res.send('<h1>Hi there</h1>');
});

// Di loginRoutes.ts (pakai router)
router.get('/', (req: Request, res: Response) => {
  res.send('<h1>Hi there</h1>');
});
```

**Sama persis!** Hanya beda objeknya (`app` vs `router`).

---

### 📤 Langkah 4: Export Router

#### A. Export Router Object

```typescript
// src/routes/loginRoutes.ts
import { Router, Request, Response } from 'express';

const router = Router();

router.get('/', (req: Request, res: Response) => {
  res.send('<h1>Hi there</h1>');
});

// Export router yang sudah dibuat
export { router };
```

**⚠️ Perhatikan Syntax Export!**

Instruktur menjelaskan:

> *"Notice how we are using curly braces here because we are not doing a declaration of router and export on the same line."*

**Dua cara export:**

**1. Export saat declaration (TANPA curly braces):**
```typescript
export const router = Router();  // ← Inline export
```

**2. Export setelah declaration (DENGAN curly braces):**
```typescript
const router = Router();
// ... code lain ...
export { router };  // ← Named export
```

Instruktur pakai cara **#2** karena:
- Lebih jelas: Deklarasi dulu, export belakangan
- Fleksibel: Bisa tambah code antara deklarasi & export
- Konsisten dengan best practice untuk export object yang sudah ada

---

### 🔗 Langkah 5: Import & Mount Router di `index.ts`

#### A. Import Router

```typescript
// src/index.ts
import express, { Request, Response } from 'express';
import { router } from './routes/loginRoutes';  // ← Import router

const app = express();

// ... code lain ...
```

**Import path:**
```typescript
import { router } from './routes/loginRoutes';
//                    ^^^^^^^^^^^^^^^^^^^^^^^
//                    Relative path dari index.ts
```

#### B. Hapus Route Handler Lama

```typescript
// src/index.ts
import express, { Request, Response } from 'express';
import { router } from './routes/loginRoutes';

const app = express();

// ❌ DELETE route handler lama
// app.get('/', (req: Request, res: Response) => {
//   res.send('<h1>Hi there</h1>');
// });

// Mount router
app.use(router);

app.listen(3000, () => {
  console.log('Listening on port 3000');
});
```

#### C. Mount Router ke App

```typescript
// src/index.ts
app.use(router);
```

**Apa yang terjadi saat `app.use(router)`?**

Semua routes yang didefinisikan di `loginRoutes.ts` sekarang **ter-attach** ke main app:

```
Request: GET http://localhost:3000/
    ↓
Express app
    ↓
app.use(router)  ← Cek: ada route yang match?
    ↓
router.get('/', ...)  ← Match! Eksekusi handler
    ↓
Response: <h1>Hi there</h1>
```

---

### 🧪 Langkah 6: Test Router

#### A. Compile & Run

```bash
$ npm start
```

#### B. Test di Browser

Visit `http://localhost:3000/`

**Expected output:**
```html
<h1>Hi there</h1>
```

✅ **Success!** Router bekerja sama seperti sebelumnya!

---

## 4. Bedah Kode Final

### 📄 Complete `src/routes/loginRoutes.ts`

```typescript
import { Router, Request, Response } from 'express';

// Create router instance (tanpa 'new' keyword!)
const router = Router();

// Define route handler
router.get('/', (req: Request, res: Response) => {
  res.send('<h1>Hi there</h1>');
});

// Export router object (pakai curly braces)
export { router };
```

### 📄 Updated `src/index.ts`

```typescript
import express, { Request, Response } from 'express';
import { router } from './routes/loginRoutes';

// Create Express app
const app = express();

// Mount router
app.use(router);

// Start server
app.listen(3000, () => {
  console.log('Listening on port 3000');
});
```

---

## 5. Referensi dari Context7: Express Router

### 📚 Modular Routes dengan Express Router (Context7)

Berdasarkan dokumentasi Express resmi:

#### **Create & Use Router**

```typescript
import express from 'express';

// Create router instance
const router = express.Router();

// Define routes pada router
router.get('/', (req, res) => {
  res.send('Router Home');
});

router.get('/about', (req, res) => {
  res.send('About Page');
});

// Mount router ke app
const app = express();
app.use(router);
```

#### **Router sebagai Modular Module**

```typescript
// routes/users.ts
const express = require('express');
const router = express.Router();

// All routes di sini akan diprefix dengan /users
router.get('/', (req, res) => {
  res.json([
    { id: 1, name: 'Alice' },
    { id: 2, name: 'Bob' }
  ]);
});

router.get('/:id', (req, res) => {
  res.json({ id: req.params.id, name: 'User' });
});

router.post('/', (req, res) => {
  res.status(201).json({ id: 3, name: req.body.name });
});

module.exports = router;

// app.js
const usersRouter = require('./routes/users');
app.use('/api/users', usersRouter);
```

#### **Router-Level Middleware**

```typescript
// Middleware untuk router ini saja
router.use((req, res, next) => {
  console.log('User router middleware');
  next();
});

// Middleware untuk specific route
router.get('/admin', (req, res, next) => {
  if (req.user?.isAdmin) {
    next();
  } else {
    res.status(403).send('Forbidden');
  }
}, (req, res) => {
  res.send('Admin Dashboard');
});
```

---

### 🎓 Best Practices: Router Structure

#### 1. **Organize Routes by Feature**

```
routes/
├── auth/
│   ├── index.ts          ← Auth router mounter
│   ├── loginRoutes.ts    ← Login routes
│   └── logoutRoutes.ts   ← Logout routes
├── users/
│   ├── index.ts
│   ├── userRoutes.ts
│   └── profileRoutes.ts
└── products/
    ├── index.ts
    └── productRoutes.ts
```

#### 2. **Centralize Route Mounting**

```typescript
// routes/index.ts
import authRouter from './auth';
import userRouter from './users';
import productRouter from './products';

export default (app: express.Application) => {
  app.use('/auth', authRouter);
  app.use('/users', userRouter);
  app.use('/products', productRouter);
};

// app.ts
import express from 'express';
import routes from './routes';

const app = express();
routes(app);
```

#### 3. **Typed Router untuk TypeScript**

```typescript
// Base router dengan types
import { Router, Request, Response, NextFunction } from 'express';

const router = Router();

// Route handler dengan proper types
type AsyncHandler = (
  req: Request,
  res: Response,
  next: NextFunction
) => Promise<void>;

const asyncHandler = (fn: AsyncHandler) => {
  return (req: Request, res: Response, next: NextFunction) => {
    Promise.resolve(fn(req, res, next)).catch(next);
  };
};

// Gunakan async handler
router.get('/users', asyncHandler(async (req, res) => {
  const users = await User.find();
  res.json(users);
}));
```

---

## 6. Kesimpulan

### ✅ Setup Checklist

- [x] Buat folder `src/routes/`
- [x] Buat file `src/routes/loginRoutes.ts` (lowercase, bukan class)
- [x] Import `Router` dari Express
- [x] Create router instance: `const router = Router()` (tanpa `new`)
- [x] Add route handler ke router: `router.get('/', ...)`
- [x] Export router dengan `export { router }` (pakai curly braces)
- [x] Import router di `index.ts`: `import { router } from './routes/loginRoutes'`
- [x] Mount router ke app: `app.use(router)`
- [x] Test router di browser

### 🎯 Key Concepts

1. **Express Router**: Mini-app untuk modular routes
2. **Router vs App**: Sama API-nya, beda usage
3. **File Naming Convention**: Lowercase untuk non-class exports
4. **Export Syntax**: `export { router }` untuk export existing object
5. **Modular Structure**: Organize routes by feature

### 🔑 Penting: Pendekatan Ini

Instruktur menekankan:

> *"Remember, right now we are trying to figure out how we can implement this application using just a very normal JavaScript style approach, just sprinkling in a little bit of typescript here and there."*

**Artinya:**
- Kita **BELUM** pakai classes
- Kita pakai **typical Express style** (functional)
- TypeScript hanya untuk **type annotations**
- Ini adalah **Versi 1 (Simple)** sebelum refactor ke OOP

### 🚀 Next Step

Router sudah setup! Di video selanjutnya kita akan:
- Tambah semua route handlers untuk auth flow
- Implement `/login` (GET & POST)
- Implement `/logout`
- Implement `/protected` dengan auth check
- Setup session management

**Ready to add more routes! 🛣️**
