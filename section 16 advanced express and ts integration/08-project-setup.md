# Setup Project Structure untuk Decorator Implementation

## 1. Inti Pembahasan (TL;DR)

Di video ini, instruktur mulai **refactor project Express** untuk mengimplementasikan decorator system. Langkah-langkahnya:
1. Membersihkan kode "DO NOT WRITE" yang ditulis di video sebelumnya
2. Membuat struktur folder baru: `controllers/` dan `decorators/`
3. Memindahkan route handler dari file `loginRoutes.ts` ke class `LoginController`
4. Menyiapkan stub untuk decorator `@Get` dan `@Controller`

---

## 2. Visualisasi Konsep (Project Structure)

### 📁 Struktur Folder Baru

```
┌─────────────────────────────────────────────────────────────────────┐
│                 PROJECT STRUCTURE REFACTOR                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  SEBELUM (Sebelum Refactor):                                        │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  src/                                                       │   │
│  │  ├── index.ts                                               │   │
│  │  ├── loginRoutes.ts        ← Semua route handlers di sini   │   │
│  │  └── middlewares/                                            │   │
│  │      └── requireAuth.ts                                      │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  SESUDAH (Setelah Refactor):                                        │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  src/                                                       │   │
│  │  ├── index.ts                                               │   │
│  │  ├── loginRoutes.ts        ← Akan dihapus/deprecate         │   │
│  │  │                                                          │   │
│  │  ├── controllers/           ← NEW!                         │   │
│  │  │   ├── loginController.ts  ← Class-based route handlers   │   │
│  │  │   └── (other controllers)                                │   │
│  │  │                                                          │   │
│  │  └── decorators/             ← NEW!                         │   │
│  │      ├── get.ts              ← @Get decorator               │   │
│  │      ├── post.ts             ← @Post decorator              │   │
│  │      ├── use.ts              ← @Use decorator               │   │
│  │      ├── controller.ts       ← @Controller decorator        │   │
│  │      └── validateBody.ts     ← @ValidateBody decorator      │   │
│  │                                                              │   │
│  └── middlewares/                                            │   │
│      └── requireAuth.ts                                      │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 🎯 Mapping: Route Handler → Controller Method

```
┌─────────────────────────────────────────────────────────────────────┐
│              REFACTOR: FUNCTION → CLASS METHOD                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  SEBELUM (loginRoutes.ts):                                          │
│  ─────────────────────────────────────────────────────────────────  │
│                                                                      │
│  router.get('/login', (req: Request, res: Response) => {            │
│    res.send(`                                                       │
│      <form method="POST">                                           │
│        <input name="email" />                                       │
│        <input name="password" type="password" />                    │
│        <button>Submit</button>                                      │
│      </form>                                                        │
│    `);                                                              │
│  });                                                                 │
│                                                                      │
│  ─────────────────────────────────────────────────────────────────  │
│                                                                      │
│  SESUDAH (loginController.ts):                                      │
│  ─────────────────────────────────────────────────────────────────  │
│                                                                      │
│  @Controller('/auth')                                               │
│  class LoginController {                                             │
│    @Get('/login')                                                  │
│    getLogin(req: Request, res: Response): void {                    │
│      res.send(`                                                     │
│        <form method="POST">                                         │
│          <input name="email" />                                     │
│          <input name="password" type="password" />                  │
│          <button>Submit</button>                                    │
│        </form>                                                      │
│      `);                                                            │
│    }                                                                │
│  }                                                                  │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 🧹 **Step 1: Cleanup Kode "DO NOT WRITE"**

#### Di file `index.ts` dan `loginRoutes.ts`:

```typescript
// ❌ HAPUS semua kode sample yang ditulis di video sebelumnya
// Code yang di-comment atau ditandai "DO NOT WRITE" harus dihapus

// Contoh yang dihapus:
// @Get('/login')
// getLogin() { ... }

// @Post('/login')
// @ValidateBody(['email', 'password'])
// postLogin() { ... }

// ✅ Kembali ke kode asli sebelum eksperimen decorators
```

**Kenapa harus dihapus?**
- Kode tersebut hanya untuk eksperimen/preview
- Bukan kode production yang akan dipakai
- Bisa menyebabkan confusion saat refactor

#### Di `loginRoutes.ts`:

Hapus juga **auto-imports** yang tidak terpakai:

```typescript
// ❌ HAPUS imports ini (jika ada dan tidak dipakai)
import { Get, Post, Controller } from './decorators';
import { validateBody } from './middlewares';
// ... (imports lain yang muncul dari autocomplete)

// ✅ Simpan hanya imports yang benar-benar dipakai
import { Router, Request, Response } from 'express';
import { requireAuth } from './middlewares/requireAuth';
```

### 📁 **Step 2: Buat Struktur Folder Baru**

#### Create Folders:

```bash
# Di dalam src/
mkdir controllers
mkdir controllers/decorators

# Struktur hasil:
# src/
#   ├── controllers/
#   │   ├── loginController.ts
#   │   └── decorators/
#   │       ├── get.ts
#   │       ├── post.ts
#   │       ├── use.ts
#   │       ├── controller.ts
#   │       └── validateBody.ts
#   ├── index.ts
#   ├── loginRoutes.ts
#   └── middlewares/
```

### 📝 **Step 3: Create LoginController**

#### File: `src/controllers/loginController.ts`

```typescript
import { Request, Response } from 'express';
import { Get } from './decorators/get'; // Akan dibuat nanti
import { Controller } from './decorators/controller'; // Akan dibuat nanti

@Controller('') // Empty prefix for now
class LoginController {
  @Get('/login')
  getLogin(req: Request, res: Response): void {
    res.send(`
      <form method="POST" action="/login">
        <div>
          <label>Email:</label>
          <input name="email" type="email" required />
        </div>
        <div>
          <label>Password:</label>
          <input name="password" type="password" required />
        </div>
        <button type="submit">Login</button>
      </form>
    `);
  }
}

export { LoginController };
```

#### Transform Process:

```typescript
// 1. DARI loginRoutes.ts:
router.get('/login', (req: Request, res: Response) => {
  res.send(`
    <form method="POST" action="/login">
      ...
    </form>
  `);
});

// 2. KE LoginController class:
class LoginController {
  getLogin(req: Request, res: Response): void {
    res.send(`
      <form method="POST" action="/login">
        ...
      </form>
    `);
  }
}

// 3. TAMBAHKAN decorators:
@Controller('') // Prefix route
class LoginController {
  @Get('/login') // HTTP method + path
  getLogin(req: Request, res: Response): void {
    res.send(`...`);
  }
}
```

### 🔑 **Step 4: Pastikan Import yang Benar**

#### Import Express Types:

```typescript
// ❌ WRONG - Mengandalkan global types (fetch API)
// getLogin(req, res) { // req & res resolve ke global Request/Response!

// ✅ CORRECT - Import dari Express
import { Request, Response } from 'express';

getLogin(req: Request, res: Response): void {
  // req & res sekarang Express types!
}
```

**Kenapa penting?**
- Tanpa import, TypeScript akan menggunakan global `Request` dari Fetch API
- Dengan import, kita dapat Express `Request` & `Response` types yang benar

### 📋 **Step 5: Stub Decorators (Temporary)**

#### File: `src/controllers/decorators/controller.ts` (stub)

```typescript
// Stub untuk @Controller decorator
// Akan diimplementasikan di video berikutnya

export function Controller(path: string) {
  // Placeholder
  return function (target: any) {
    console.log(`Controller registered for path: ${path}`);
  };
}
```

#### File: `src/controllers/decorators/get.ts` (stub)

```typescript
// Stub untuk @Get decorator
// Akan diimplementasikan di video berikutnya

export function Get(path: string) {
  // Placeholder
  return function (target: any, key: string, descriptor: PropertyDescriptor) {
    console.log(`GET route registered: ${path}`);
  };
}
```

---

## 4. Bedah Kode & Struktur

### 📝 **Sebelum vs Sesudah Refactor**

#### loginRoutes.ts (SEBELUM):

```typescript
import { Router, Request, Response } from 'express';
import { requireAuth } from '../middlewares/requireAuth';

const router = Router();

// GET /login - Tampilkan form
router.get('/login', (req: Request, res: Response) => {
  res.send(`
    <form method="POST" action="/login">
      <input name="email" type="email" />
      <input name="password" type="password" />
      <button>Login</button>
    </form>
  `);
});

// POST /login - Proses login
router.post('/login', (req: Request, res: Response) => {
  const { email, password } = req.body;

  if (!email || !password) {
    return res.status(400).send('Email dan password wajib diisi');
  }

  // Hardcoded validation
  if (email === 'test@test.com' && password === 'password') {
    req.session = { loggedIn: true };
    res.redirect('/');
  } else {
    res.status(401).send('Email atau password salah');
  }
});

// GET /protected - Route dengan middleware
router.get('/protected', requireAuth, (req: Request, res: Response) => {
  res.send('Welcome to protected page!');
});

export { router };
```

#### loginController.ts (SESUDAH - In Progress):

```typescript
import { Request, Response } from 'express';
import { Get } from './decorators/get';
import { Controller } from './decorators/controller';

@Controller('') // Prefix (kosong untuk now)
class LoginController {
  // Method untuk GET /login
  @Get('/login')
  getLogin(req: Request, res: Response): void {
    res.send(`
      <form method="POST" action="/login">
        <input name="email" type="email" />
        <input name="password" type="password" />
        <button>Login</button>
      </form>
    `);
  }

  // TODO: Method untuk POST /login
  // @Post('/login')
  // @ValidateBody(['email', 'password'])
  // postLogin(req: Request, res: Response): void {
  //   ...
  // }

  // TODO: Method untuk GET /protected
  // @Use(requireAuth)
  // @Get('/protected')
  // getProtected(req: Request, res: Response): void {
  //   ...
  // }
}

export { LoginController };
```

---

## 5. Roadmap Implementation

### 📌 **Langkah-langkah Refactor:**

```
┌─────────────────────────────────────────────────────────────────────┐
│                    REFACTOR ROADMAP                                 │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ✅ STEP 1 (Video Ini):                                             │
│     • Cleanup kode "DO NOT WRITE"                                  │
│     • Buat folder controllers/ dan decorators/                      │
│     • Create LoginController class                                  │
│     • Move getLogin route → method                                  │
│     • Add stub decorators (@Get, @Controller)                       │
│                                                                      │
│  ⏳ STEP 2 (Next Videos):                                           │
│     • Implement @Get decorator                                      │
│     • Implement @Post decorator                                     │
│     • Implement @Controller decorator                               │
│     • Connect router to controller                                  │
│                                                                      │
│  ⏳ STEP 3 (Future):                                                │
│     • Implement @Use decorator                                      │
│     • Implement @ValidateBody decorator                             │
│     • Move semua routes ke controllers                              │
│     • Deprecate loginRoutes.ts                                      │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 6. Best Practices saat Refactor

### ✅ **Do's:**

1. **Incremental Refactor**
   - Pindahkan satu route dulu
   - Pastikan bekerja sebelum lanjut ke yang lain
   - Test setiap perubahan

2. **Keep Old Code Temporarily**
   - Jangan hapus `loginRoutes.ts` dulu
   - Keep sebagai reference
   - Hapus setelah semua berhasil dipindah

3. **Type Safety**
   - Selalu import `Request` & `Response` dari Express
   - Tambahkan return type annotations
   - Hindari andalkan global types

4. **Folder Organization**
   - Group related files together
   - Descriptive naming
   - Separation of concerns

### ❌ **Don'ts:**

1. **Jangan hapus semua lalu tulis ulang**
   - Terlalu risky
   - Susah debug
   - Bisa break existing functionality

2. **Jangan skip imports**
   - Akan kena error types
   - Autocomplete akan salah
   - Code completion tidak bekerja

3. **Jangan biarkan stub decorators terlalu lama**
   - Stub hanya temporary
   - Implement secepatnya
   - Else lupa apa yang mau diimplement

---

## 7. Troubleshooting

### ⚠️ **Common Issues:**

#### Issue 1: TypeScript Error pada req/res

```typescript
// Error:
// Parameter 'req' implicitly has an 'any' type.
// Parameter 'res' implicitly has an 'any' type.

// ❌ WRONG
getLogin(req, res) { ... }

// ✅ CORRECT
import { Request, Response } from 'express';

getLogin(req: Request, res: Response) { ... }
```

#### Issue 2: Auto-import yang Salah

```typescript
// TypeScript autocomplete kadang import yang salah:

// ❌ WRONG - Import dari decorators yang belum ada!
import { Get } from './decorators/get';

// ✅ CORRECT - Import hanya jika file sudah dibuat
// Atau comment out dulu sampai file dibuat
// import { Get } from './decorators/get';
```

#### Issue 3: Server Still Running Old Code

```bash
# Pastikan restart server setelah perubahan!

# Kill server (Ctrl+C)
# Lalu restart:
npm run dev
# atau
ts-node src/index.ts
```

---

## 8. Summary

### ✅ **Yang Sudah Dilakukan:**

1. **✅ Cleanup Code**
   - Hapus semua kode "DO NOT WRITE"
   - Hapus auto-imports yang tidak perlu
   - Bersihkan file dari eksperimen sebelumnya

2. **✅ Setup Folder Structure**
   - Buat `src/controllers/`
   - Buat `src/controllers/decorators/`
   - Siapkan file `loginController.ts`

3. **✅ Refactor First Route**
   - Pindah `GET /login` dari `loginRoutes.ts` ke `LoginController.getLogin()`
   - Convert function menjadi class method
   - Tambahkan proper type annotations

4. **✅ Stub Decorators**
   - Buat placeholder untuk `@Get` decorator
   - Buat placeholder untuk `@Controller` decorator
   - Siap untuk implementasi di video berikutnya

### 🎯 **Target Next Video:**

- Implementasi `@Get` decorator yang sesungguhnya
- Implementasi `@Controller` decorator
- Connect controller dengan Express router

### 🚀 **Progress:**

```
[████████░░░░░░░░░░░░] 40% Complete

✅ Cleanup & Setup
✅ LoginController Structure
⏳ @Get Implementation
⏳ @Controller Implementation
⏳ Other Routes (POST, protected)
⏳ @Use & @ValidateBody decorators
```

---

## 9. Referensi Project

### 📚 **Recap dari Section 14:**

Dari project overview di Section 14, aplikasi auth kita punya routes:
- `GET /` - Root route (cek status login)
- `GET /login` - Form login
- `POST /login` - Proses login
- `GET /protected` - Protected route dengan middleware

**Fokus sekarang:** Refactor `GET /login` dulu sebagai proof-of-concept untuk decorator system!

**Next:** Implementasi `@Get` decorator! 🎯
