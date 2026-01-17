# Setup Express Server dengan TypeScript

## 1. Inti Pembahasan (TL;DR)

Install Express & middleware (body-parser, cookie-session), setup type definitions (@types/express, @types/body-parser, @types/cookie-session), dan buat simple Express server dengan type annotations untuk Request & Response objects.

---

## 2. Visualisasi Konsep (Type System)

### 📦 Dependencies yang Akan Di-install

```
┌─────────────────────────────────────────────────────────────┐
│                  DEPENDENCIES STRUCTURE                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  RUNTIME LIBRARIES (JavaScript)                             │
│  ├─ express              ← Core framework                   │
│  ├─ body-parser          ← Parse form data                  │
│  └─ cookie-session       ← Manage user sessions (cookies)   │
│                                                             │
│  TYPE DEFINITIONS (TypeScript)                              │
│  ├─ @types/express       ← Types untuk Express              │
│  ├─ @types/body-parser   ← Types untuk body-parser          │
│  └─ @types/cookie-session ← Types untuk cookie-session      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 🔄 Flow Request dengan Type Annotations

```
┌─────────────────────────────────────────────────────────────┐
│              EXPRESS SERVER WITH TYPESCRIPT                 │
└─────────────────────────────────────────────────────────────┘

     BROWSER REQUEST
          ↓
     http://localhost:3000/
          ↓
┌─────────────────────────────────────────────────────────────┐
│  ROUTE HANDLER                                               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ app.get('/', (req: Request, res: Response) => {     │   │
│  │   req  → Interface Request (typed!) ✅              │   │
│  │   res  → Interface Response (typed!) ✅             │   │
│  │   res.send('<div><h1>Hi there</h1></div>');         │   │
│  │ });                                                  │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
          ↓
     HTML RESPONSE
          ↓
     <div><h1>Hi there</h1></div>
```

### 📋 Type Annotations Request & Response

| **JavaScript (Tanpa Types)** | **TypeScript (Dengan Type Annotations)** |
|------------------------------|-----------------------------------------|
| ```javascript```<br>```app.get('/', (req, res) => {```<br>```  res.send('Hi')```<br>```})``` | ```typescript```<br>```import { Request, Response } from 'express';```<br>```app.get('/', (req: Request, res: Response) => {```<br>```  res.send('Hi')```<br>```})``` |
| Tidak ada type checking | Type safety & autocomplete ✅ |
| Error bisa terjadi di runtime | Error terdeteksi di compile-time ❌→✅ |

---

## 3. Penjelasan Detail (Step-by-Step)

### 📦 Langkah 1: Install Express & Middleware

#### A. Stop Server yang Sedang Running

```bash
# Stop server yang sedang berjalan
Ctrl+C
```

#### B. Install Dependencies

```bash
npm install express body-parser cookie-session
```

**Penjelasan masing-masing package:**

| Package | Fungsi | Kenapa Dibutuhkan? |
|---------|--------|-------------------|
| **express** | Web framework | Core untuk bikin server |
| **body-parser** | Parse request body | Untuk baca data dari form (login) |
| **cookie-session** | Session management | Untuk track user login state |

**Apa itu body-parser?**
```javascript
// TANPA body-parser:
app.post('/login', (req, res) => {
  console.log(req.body);  // undefined! ❌
});

// DENGAN body-parser:
app.use(bodyParser.urlencoded({ extended: true }));
app.post('/login', (req, res) => {
  console.log(req.body);  // { email: '...', password: '...' } ✅
});
```

**Apa itu cookie-session?**
```javascript
// Untuk track apakah user sudah login
app.use(cookieSession({
  name: 'session',
  keys: ['secret-key']
}));

// Set session saat login
req.session.user = { email: 'test@test.com' };

// Cek session di route berikutnya
if (req.session.user) {
  // User sudah login
}
```

---

### 📝 Langkah 2: Import Express & Setup Error

#### A. Edit `src/index.ts`

```typescript
// Hapus console.log
// console.log("Hi there");

// Import Express
import express from 'express';
```

#### B. Error yang Muncul! ❌

Saat kita import Express, TypeScript akan menampilkan error:

```
Could not find a declaration file for module 'express'.
'my-project/node_modules/express/lib/express.js' implicitly has an 'any' type.
```

**Kenapa error ini muncul?**
- Express adalah **JavaScript library** (bukan TypeScript)
- TypeScript tidak tahu tipe data dari Express objects
- Kita butuh **type definition file** (`.d.ts`)

---

### 🔧 Langkah 3: Install Type Definitions

#### A. Stop Server (Lagi)

```bash
Ctrl+C
```

#### B. Install @types Packages

```bash
npm install @types/express @types/body-parser @types/cookie-session
```

**Apa itu @types packages?**
- File dengan extension `.d.ts`
- Berisi **type definitions** untuk JavaScript libraries
- Disediakan oleh community di DefinitelyTyped repository

**Struktur Type Definitions:**
```
node_modules/
├── express/
│   └── lib/express.js          ← JavaScript runtime
├── @types/express/
│   └── index.d.ts              ← TypeScript definitions!
│
├── body-parser/
│   └── lib/body-parser.js      ← JavaScript runtime
├── @types/body-parser/
│   └── index.d.ts              ← TypeScript definitions!
│
└── cookie-session/
    └── index.js                ← JavaScript runtime
    └── @types/cookie-session/
        └── index.d.ts          ← TypeScript definitions!
```

#### C. Restart Server

```bash
npm start
```

✅ Error hilang! TypeScript sekarang mengerti tipe data dari Express.

---

### 💻 Langkah 4: Buat Express App dengan Type Annotations

#### A. Import Types dari Express

```typescript
import express, { Request, Response } from 'express';
```

**Cara menemukan types yang available:**

Instruktur menyarankan:
1. Command + Click (atau Ctrl + Click) pada `express`
2. Buka file type definition (`node_modules/@types/express/index.d.ts`)
3. Cari interface yang kita butuhkan

**Di dalam type definition file:**
```typescript
// @types/express/index.d.ts

export interface Request {
  // Properties
  body: any;
  params: any;
  query: any;
  headers: any;
  cookies: { [key: string]: string };
  session?: any;
  // ... many more properties
}

export interface Response {
  // Methods
  send(body: any): Response;
  json(body: any): Response;
  status(code: number): Response;
  redirect(url: string): Response;
  // ... many more methods
}
```

#### B. Setup Express App

```typescript
import express, { Request, Response } from 'express';

// Create Express app
const app = express();
```

#### C. Add Route Handler dengan Type Annotations

```typescript
// Route handler untuk root path
app.get('/', (req: Request, res: Response) => {
  res.send(`
    <div>
      <h1>Hi there</h1>
    </div>
  `);
});
```

**Kenapa penting add type annotations?**

**✅ KELEBIHAN:**
- Type safety: TypeScript akan check jika kita salah pakai properties/methods
- Autocomplete: IDE akan suggest properties & methods yang available
- Documentation: Types berfungsi sebagai dokumentasi
- Catch bugs di compile-time, bukan runtime

**Contoh Autocomplete:**
```typescript
req.  // TypeScript akan show:
      // - .body
      // - .params
      // - .query
      // - .headers
      // - .cookies
      // - .session
      // ... dll

res.  // TypeScript akan show:
      // - .send()
      // - .json()
      // - .status()
      // - .redirect()
      // ... dll
```

**⚠️ OPSIONAL:**
- Instruktur bilang: *"It's not strictly required"*
- Tergantung seberapa "deep" kita mau pakai TypeScript
- Untuk kursus ini, instruktur mau show **maximum TypeScript** usage

#### D. Start Server

```typescript
// Listen on port 3000
app.listen(3000, () => {
  console.log('Listening on port 3000');
});
```

---

### 🧪 Langkah 5: Test Server

#### A. Compile & Run

```bash
$ npm start
```

**Output yang diharapkan:**
```
[0]
[0] > tsc -w
[0]
[1]
[1] > nodemon build/index.js
[1]
[1] [nodemon] starting `node build/index.js`
[1] Listening on port 3000
[0]
```

#### B. Handle Port Conflict

Jika muncul error:
```
Error: listen EADDRINUSE: address already in use :::3000
```

**Solusi:**
1. Stop proses yang pakai port 3000
   ```bash
   # Cari proses
   $ lsof -i :3000
   
   # Kill proses
   $ kill -9 <PID>
   ```

2. **ATAU** ganti port ke yang lain
   ```typescript
   app.listen(3001, () => {
     console.log('Listening on port 3001');
   });
   ```

#### C. Test di Browser

Buka browser dan visit:
```
http://localhost:3000
```

**Output yang diharapkan:**
```html
<div>
  <h1>Hi there</h1>
</div>
```

---

## 4. Bedah Kode Final

### 📄 Complete `src/index.ts`

```typescript
import express, { Request, Response } from 'express';

// Create Express application
const app = express();

// Route handler for root path
app.get('/', (req: Request, res: Response) => {
  res.send(`
    <div>
      <h1>Hi there</h1>
    </div>
  `);
});

// Start server on port 3000
app.listen(3000, () => {
  console.log('Listening on port 3000');
});
```

### 📊 Dependencies Structure

**`package.json` (Dependencies Section):**
```json
{
  "dependencies": {
    "express": "^4.18.2",
    "body-parser": "^1.20.2",
    "cookie-session": "^2.0.0",
    "concurrently": "^8.2.0",
    "nodemon": "^3.0.1"
  },
  "devDependencies": {
    "@types/express": "^4.17.17",
    "@types/body-parser": "^1.19.2",
    "@types/cookie-session": "^2.0.44"
  }
}
```

---

## 5. Referensi dari Context7: Express Types

### 📚 Express Request & Response Interfaces

Berdasarkan dokumentasi Express & TypeScript definitions:

#### **Request Interface Properties**

```typescript
interface Request {
  // Request information
  url: string;
  method: string;
  httpVersion: string;
  headers: IncomingHttpHeaders;

  // Route parameters
  params: { [key: string]: string };
  query: { [key: string]: any };

  // Request body (setelah di-parsing middleware)
  body: any;

  // Cookies (setelah cookie-parser middleware)
  cookies: { [key: string]: string };
  signedCookies: { [key: string]: string };

  // Session (setelah session middleware)
  session?: any;

  // IP & Protocol
  ip: string;
  protocol: string;
  secure: boolean;

  // Utilities
  get(name: string): string;
  accepts(type: string): boolean;
}
```

#### **Response Interface Methods**

```typescript
interface Response {
  // Send response
  send(body: any): Response;
  json(body: any): Response;
  status(code: number): Response;

  // Redirects
  redirect(url: string): Response;
  redirect(status: number, url: string): Response;

  // Headers & Cookies
  set(name: string, value: string): Response;
  cookie(name: string, value: string): Response;
  clearCookie(name: string): Response;

  // Rendering (jika pakai view engine)
  render(view: string, options?: any): Response;

  // Utilities
  type(type: string): Response;
  format(formats: object): Response;
}
```

---

### 🎓 Type Annotations Best Practices

#### 1. **Named Parameters dengan Types**

```typescript
// ✅ GOOD: Clear type annotations
app.get('/users/:id', (req: Request, res: Response) => {
  const userId = req.params.id;
  res.json({ userId });
});

// ❌ BAD: Tanpa types (tetap jalan, tapi kurang safe)
app.get('/users/:id', (req, res) => {
  const userId = req.params.id;
  res.json({ userId });
});
```

#### 2. **Custom Request Interface**

Nanti kita akan extend `Request` interface untuk menambah custom properties seperti `session`:

```typescript
// Custom interface untuk user session
interface AuthRequest extends Request {
  session?: {
    userId?: string;
    email?: string;
    loggedIn?: boolean;
  };
}

// Gunakan custom interface
app.get('/protected', (req: AuthRequest, res: Response) => {
  if (req.session?.loggedIn) {
    res.send('Authorized');
  } else {
    res.send('Access Denied');
  }
});
```

#### 3. **Type Guards untuk Request**

```typescript
// Type guard function
function isAuthenticated(req: Request): req is AuthRequest {
  return (req as AuthRequest).session?.loggedIn === true;
}

// Gunakan di route handler
app.get('/protected', (req: Request, res: Response) => {
  if (isAuthenticated(req)) {
    // req sekarang ter-type sebagai AuthRequest
    res.send(`Welcome ${req.session.email}`);
  } else {
    res.status(401).send('Unauthorized');
  }
});
```

---

## 6. Kesimpulan

### ✅ Setup Checklist

- [x] Install Express & middleware (body-parser, cookie-session)
- [x] Install type definitions (@types/express, @types/body-parser, @types/cookie-session)
- [x] Import Express dengan types: `import { Request, Response } from 'express'`
- [x] Create Express app dengan `const app = express()`
- [x] Add route handler dengan type annotations: `(req: Request, res: Response) => {}`
- [x] Setup server dengan `app.listen(3000, ...)`
- [x] Test di browser: `http://localhost:3000`

### 🎯 Key Concepts

1. **Type Definitions**: @types packages wajib untuk JavaScript libraries
2. **Request & Response Interfaces**: Core types untuk Express route handlers
3. **Type Annotations**: Optional tapi recommended untuk type safety
4. **Middleware**: body-parser & cookie-session untuk handle form data & sessions

### 🚀 Next Step

Server Express sudah running! Di video selanjutnya kita akan:
- Implement authentication flow
- Setup route `/login` dengan form
- Implement session management dengan cookie-session
- Setup protected route yang cek login state

**Ready to build auth system! 🔐**
