# Login Form & Body Parser - Parse Form Data

## 1. Inti Pembahasan (TL;DR)

Implement route `GET /login` untuk tampilkan form HTML, dan route `POST /login` untuk handle form submission. Install & configure **body-parser middleware** untuk parse form data menjadi `req.body` object.

---

## 2. Visualisasi Konsep (Type System)

### 🔄 Flow Form Submission

```
┌─────────────────────────────────────────────────────────────┐
│                    LOGIN FLOW                               │
└─────────────────────────────────────────────────────────────┘

     1. USER VISIT LOGIN PAGE
        ↓
     GET http://localhost:3000/login
        ↓
┌─────────────────────────────────────────────────────────────┐
│  ROUTE HANDLER                                               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ router.get('/login', (req: Request, res: Response) => {│  │
│  │   res.send(`                                         │  │
│  │     <form method="POST" action="/login">             │  │
│  │       <input name="email">                           │  │
│  │       <input name="password" type="password">        │  │
│  │       <button>Submit</button>                        │  │
│  │     </form>                                          │  │
│  │   `);                                                │  │
│  │ });                                                  │  │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
        ↓
     BROWSER DISPLAYS FORM
        ↓
     USER FILLS & SUBMITS FORM
        ↓
     2. FORM SUBMISSION (POST)
        ↓
     POST http://localhost:3000/login
        Content-Type: application/x-www-form-urlencoded
        Body: email=test@test.com&password=123456
        ↓
┌─────────────────────────────────────────────────────────────┐
│  BODY-PARSER MIDDLEWARE (index.ts)                          │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ app.use(bodyParser.urlencoded({ extended: true })); │   │
│  │                                                      │   │
│  │ Parse form data → req.body object                   │   │
│  │ {                                                   │   │
│  │   email: "test@test.com",                           │   │
│  │   password: "123456"                                 │   │
│  │ }                                                   │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
        ↓
┌─────────────────────────────────────────────────────────────┐
│  ROUTE HANDLER                                               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ router.post('/login', (req: Request, res: Response) => {││
│  │   const { email, password } = req.body;             │   │
│  │   res.send(`Email: ${email}, Password: ${password}`);   │
│  │ });                                                  │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
        ↓
     RESPONSE: "Email: test@test.com, Password: 123456"
```

### 📦 Middleware Stack

```
Request Flow:
┌─────────────────────────────────────────────────────────────┐
│  INCOMING REQUEST (POST /login)                             │
│  {                                                          │
│    email: "test@test.com",                                  │
│    password: "123456"                                       │
│  }                                                          │
└─────────────────────────────────────────────────────────────┘
        ↓
┌─────────────────────────────────────────────────────────────┐
│  MIDDLEWARE CHAIN (index.ts)                                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ 1. bodyParser.urlencoded({ extended: true })        │   │
│  │    ↓ Parse form data → req.body                      │   │
│  │ 2. (Other middleware...)                             │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
        ↓
┌─────────────────────────────────────────────────────────────┐
│  ROUTE HANDLER (loginRoutes.ts)                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ router.post('/login', (req, res) => {               │   │
│  │   // req.body sekarang available!                   │   │
│  │   const { email, password } = req.body;             │   │
│  │ });                                                 │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 📊 Form Data Transformation

| **Browser Sends** | **body-parser Parses** | **Access in Code** |
|-------------------|------------------------|-------------------|
| Form submission (URL-encoded) | JavaScript Object | `req.body` |
| `email=test@test.com&password=123456` | `{ email: "test@test.com", password: "123456" }` | Destructuring: `const { email, password } = req.body` |

---

## 3. Penjelasan Detail (Step-by-Step)

### 📝 Langkah 1: Implement GET /login Route

#### A. Edit `src/routes/loginRoutes.ts`

```typescript
// src/routes/loginRoutes.ts
import { Router, Request, Response } from 'express';

const router = Router();

// Ubah path dari '/' ke '/login'
router.get('/login', (req: Request, res: Response) => {
  res.send(`
    <div>
      <h1>Login Form</h1>
      <!-- Form akan ditambahkan di sini -->
    </div>
  `);
});

export { router };
```

#### B. Tambahkan Form HTML

Instruktur menulis form HTML dengan multi-line string (backticks):

```typescript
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
```

**Penjelasan HTML Elements:**

| Element | Attribute | Fungsi |
|---------|-----------|--------|
| `<form>` | `method="POST"` | HTTP method untuk form submission |
| | `action="/login"` | URL tujuan saat submit |
| `<input>` | `name="email"` | Key untuk form data (jadi `req.body.email`) |
| | `name="password"` | Key untuk form data (jadi `req.body.password`) |
| | `type="password"` | Obscure text (show bullets instead) |
| `<button>` | Text "Submit" | Tombol untuk submit form |

**⚠️ Penting: `name` attribute!**

```html
<input name="email" />  ← 'name' jadi key di req.body
<input name="password" />

// Setelah di-parse oleh body-parser:
req.body = {
  email: "value dari input email",
  password: "value dari input password"
}
```

---

### 🧪 Langkah 2: Test Login Form

#### A. Compile & Run

```bash
$ npm start
```

#### B. Visit di Browser

Navigate ke:
```
http://localhost:3000/login
```

**Expected Output:**
- Form dengan 2 input fields (Email, Password)
- Submit button

**Coba Submit Form (Sekarang akan Error!):**

Isi form dan click Submit → **Error!**

```
Cannot POST /login
```

**Kenapa?**
- Kita belum implement route handler untuk `POST /login`
- Browser kirim POST request, tapi Express tidak punya handler untuk itu

---

### 🔧 Langkah 3: Setup body-parser Middleware

#### A. Import body-parser di `index.ts`

```typescript
// src/index.ts
import express, { Request, Response } from 'express';
import bodyParser from 'body-parser';  // ← Import body-parser
import { router } from './routes/loginRoutes';

const app = express();
```

#### B. Wire Up Middleware (CRITICAL ORDER!)

```typescript
// src/index.ts
import express, { Request, Response } from 'express';
import bodyParser from 'body-parser';
import { router } from './routes/loginRoutes';

const app = express();

// ⚠️ PENTING: Taruh MIDDLEWARE sebelum route handlers!
app.use(bodyParser.urlencoded({ extended: true }));

app.use(router);

app.listen(3000, () => {
  console.log('Listening on port 3000');
});
```

**⚠️ ORDER MATTERS!**

Instruktur warning:

> *"Make sure you add this above. If you add it after, this is not going to work correctly."*

**Kenapa?**

```typescript
// ❌ WRONG: Middleware setelah routes (tidak akan jalan)
app.use(router);  // Routes di-register dulu
app.use(bodyParser.urlencoded({ extended: true }));  // Middleware terlambat!

// ✅ CORRECT: Middleware sebelum routes
app.use(bodyParser.urlencoded({ extended: true }));  // Parse dulu
app.use(router);  // Baru handle routes
```

**Middleware Execution Order:**
```
Request → Middleware 1 → Middleware 2 → ... → Route Handler
```

Jika route handler ditempatkan sebelum middleware:
- Request langsung ke route handler
- Middleware tidak pernah di-execute
- `req.body` akan undefined!

---

### 📦 Langkah 4: Implement POST /login Route

#### A. Add POST Route Handler

```typescript
// src/routes/loginRoutes.ts
import { Router, Request, Response } from 'express';

const router = Router();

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

// NEW: POST /login route
router.post('/login', (req: Request, res: Response) => {
  // Form data sekarang available di req.body
  const { email, password } = req.body;

  res.send(`Email: ${email}, Password: ${password}`);
});

export { router };
```

**Penjelasan Destructuring:**

```typescript
// Tanpa destructuring
const email = req.body.email;
const password = req.body.password;

// Dengan destructuring (lebih clean)
const { email, password } = req.body;
```

---

### 🧪 Langkah 5: Test Complete Flow

#### A. Test Submit Form

1. Visit `http://localhost:3000/login`
2. Fill in form:
   - Email: `test@test.com`
   - Password: `mypassword123`
3. Click Submit button

**Expected Response:**
```
Email: test@test.com, Password: mypassword123
```

✅ **Success!** Form data berhasil di-parse!

---

## 4. Bedah Kode & Error Handling

### 📄 Complete `src/routes/loginRoutes.ts`

```typescript
import { Router, Request, Response } from 'express';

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
router.post('/login', (req: Request, res: Response) => {
  const { email, password } = req.body;

  res.send(`Email: ${email}, Password: ${password}`);
});

export { router };
```

### 📄 Updated `src/index.ts`

```typescript
import express, { Request, Response } from 'express';
import bodyParser from 'body-parser';
import { router } from './routes/loginRoutes';

const app = express();

// ⚠️ PENTING: Middleware sebelum routes!
app.use(bodyParser.urlencoded({ extended: true }));

app.use(router);

app.listen(3000, () => {
  console.log('Listening on port 3000');
});
```

---

## 5. Referensi dari Context7: Body Parser & Form Data

### 📚 Parse Request Bodies in Express (Context7)

Berdasarkan dokumentasi Express resmi:

#### **Built-in Body Parsing (Express 4.16+)**

```javascript
const express = require('express');
const app = express();

// Parse JSON bodies (untuk API requests)
app.use(express.json());

// Parse URL-encoded bodies (untuk form submissions)
app.use(express.urlencoded({ extended: true }));

// Route handler
app.post('/login', (req, res) => {
  const { email, password } = req.body;
  res.send(`Email: ${email}, Password: ${password}`);
});
```

**Catatan:**
- Express 4.16+ sudah built-in `express.json()` dan `express.urlencoded()`
- Tidak perlu install `body-parser` package terpisah lagi
- Tapi instruktur tetap pakai `body-parser` untuk compatibility

---

#### **Body Parser Options**

```typescript
// URL-encoded options
app.use(bodyParser.urlencoded({
  extended: true,    // Gunakan qs library untuk parsing (recommended)
  limit: '100kb',    // Max body size
  parameterLimit: 1000 // Max number of parameters
}));

// JSON options
app.use(bodyParser.json({
  limit: '10mb',     // Max body size
  strict: true,      // Only parse objects/arrays
  type: 'application/json'
}));
```

**`extended: true` vs `extended: false`:**

| Option | Library | Format Support |
|--------|---------|----------------|
| `extended: false` | querystring | Simple key-value pairs |
| `extended: true` | qs | Nested objects, arrays |

**Example:**
```javascript
// Form data: user[name]=John&user[age]=30

// extended: false
req.body = {
  'user[name]': 'John',
  'user[age]': '30'
}

// extended: true
req.body = {
  user: {
    name: 'John',
    age: '30'
  }
}
```

---

#### **Handling Different Content Types**

```typescript
app.use(express.json());                    // application/json
app.use(express.urlencoded({ extended: true })); // application/x-www-form-urlencoded
app.use(express.raw());                      // application/octet-stream
app.use(express.text());                     // text/plain

// Route-specific parsing
app.post('/api/users', express.json(), (req, res) => {
  // req.body sudah di-parse sebagai JSON
  res.json(req.body);
});

app.post('/submit', express.urlencoded({ extended: true }), (req, res) => {
  // req.body sudah di-parse dari form
  res.json(req.body);
});
```

---

### 🎓 Form Data Best Practices

#### 1. **Always Set `name` Attributes**

```html
<!-- ❌ WRONG: Tanpa name attribute -->
<input id="email" />

<!-- ✅ CORRECT: Dengan name attribute -->
<input id="email" name="email" />
```

**Tanpa `name` attribute:**
```javascript
req.body = {
  // email TIDAK akan ada di sini!
}
```

#### 2. **Use Proper Input Types**

```html
<!-- Email validation -->
<input type="email" name="email" required />

<!-- Password obscuring -->
<input type="password" name="password" required />

<!-- Number input -->
<input type="number" name="age" min="18" max="100" />
```

#### 3. **Handle Missing Data**

```typescript
router.post('/login', (req: Request, res: Response) => {
  const { email, password } = req.body;

  // Validation
  if (!email || !password) {
    return res.status(400).send('Email and password required');
  }

  // Process login...
});
```

---

## 6. Troubleshooting

### ❌ Common Issues

#### Issue 1: `req.body` is `undefined`

**Cause:**
- Middleware body-parser tidak di-setup
- Atau middleware ditempatkan SETELAH route handlers

**Solution:**
```typescript
// Pastikan middleware SEBELUM routes
app.use(bodyParser.urlencoded({ extended: true }));  // ← PERTAMA
app.use(router);  // ← KEDUA
```

#### Issue 2: Form submits but nothing happens

**Cause:**
- Form tidak punya `action` atau `method` attribute
- Atau `method` tidak match dengan route handler

**Solution:**
```html
<form method="POST" action="/login">  ← Pastikan method & action benar
```

#### Issue 3: Cannot POST /login

**Cause:**
- Route handler untuk `POST /login` belum dibuat

**Solution:**
```typescript
// Tambahkan POST route
router.post('/login', (req: Request, res: Response) => {
  // Handle POST request
});
```

---

## 7. Kesimpulan

### ✅ Implementation Checklist

- [x] Implement `GET /login` route dengan form HTML
- [x] Add form dengan inputs (email, password) dan submit button
- [x] Import & setup body-parser middleware di `index.ts`
- [x] **CRITICAL:** Place middleware SEBELUM route handlers
- [x] Implement `POST /login` route untuk handle form submission
- [x] Destructure `req.body` untuk ambil email & password
- [x] Test complete flow: form → submit → receive data

### 🎯 Key Concepts

1. **Form HTML**: `method="POST"`, `action="/login"`, `name` attributes
2. **body-parser Middleware**: Parse form data menjadi `req.body` object
3. **Middleware Order**: Middleware harus sebelum route handlers!
4. **Destructuring**: `const { email, password } = req.body`
5. **Type Annotations**: Request & Response untuk type safety

### 🔑 Trivia: Express & Form Parsing

Instruktur menjelaskan:

> *"Express is not going to automatically parse the contents of a form for us."*

**Artinya:**
- Express secara default TIDAK parse form bodies
- Kita perlu middleware (body-parser) untuk handle itu
- Ini berbeda dengan beberapa framework lain yang auto-parse

### 🚀 Next Step

Form submission sudah working! Di video selanjutnya kita akan:
- Implement logic untuk validasi email & password
- Setup session management dengan cookie-session
- Implement login success & failure handling
- Add protected route yang cek login status

**Ready to implement auth logic! 🔐**
