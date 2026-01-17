# Route Request Handler dengan Session & Type Guard

## 1. Inti Pembahasan (TL;DR)

Di video ini kita belajar membuat **route request handler** untuk menampilkan halaman yang berbeda tergantung status login user. TypeScript membantu kita dengan mendeteksi error potensial saat mengakses properti `session` yang mungkin `undefined`, dan kita menggunakan **type guard** untuk menyelesaikan masalah ini.

## 2. Visualisasi Konsep (Type System)

### Tabel Perbandingan: JavaScript vs TypeScript

| Aspek | JavaScript (Tanpa Type Guard) | TypeScript (Dengan Type Guard) |
|-------|-------------------------------|-------------------------------|
| **Akses Session** | `req.session.loggedIn` langsung diakses | Error: `req.session` mungkin `undefined` |
| **Risiko Error** | Runtime error jika session belum ada | Compile-time error, mencegah bug |
| **Solusi** | Tidak ada proteksi bawaan | Type guard: `if (req.session && req.session.loggedIn)` |

### Diagram Struktur Request Handler

```
Request GET /root
    ↓
┌─────────────────────────────────────┐
│  Type Guard Check                    │
│  if (req.session && req.session.loggedIn) │
└─────────────────────────────────────┘
         ↓                ↓
      [TRUE]           [FALSE]
         ↓                ↓
┌──────────────┐   ┌──────────────┐
│ User Logged  │   │ User Not     │
│ IN           │   │ Logged IN    │
└──────────────┘   └──────────────┘
    ↓                    ↓
HTML:               HTML:
"You are logged     "You are NOT
in" <logout>        logged in" <login>
```

### Visualisasi Type Guard

```
req.session类型: Session | undefined

❌ TANPA TYPE GUARD:
if (req.session.loggedIn) { ... }
// Error: Object is possibly 'undefined'

✅ DENGAN TYPE GUARD:
if (req.session && req.session.loggedIn) { ... }
// TypeScript tahu bahwa di dalam blok if,
// req.session pasti terdefinisi (bukan undefined)
```

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Route Request Handler

Kita membuat handler untuk route `/root` dengan method GET. Handler ini menerima dua parameter:
- **req** (Request): Object yang berisi informasi tentang request HTTP
- **res** (Response): Object untuk mengirim response ke klien

### Konsep B: Property Session di Request

Session disimpan di `req.session`. Namun, berdasarkan definisi type dari `cookie-session`, properti ini bisa:
- Berisi object session, **ATAU**
- Bernilai `undefined` (jika user belum memiliki session)

Inilah kenapa TypeScript memberi error!

### Konsep C: Type Guard untuk Optional Properties

**Type Guard** adalah ekspresi yang melakukan runtime check untuk memastikan tipe data.

Dalam kasus ini:
```typescript
if (req.session && req.session.loggedIn)
```

Ini bekerja dalam dua langkah:
1. `req.session` - Cek apakah session exists (bukan undefined/null)
2. `req.session.loggedIn` - Jika langkah 1 true, TypeScript otomatis tahu bahwa `req.session` pasti terdefinisi, jadi aman untuk mengakses `loggedIn`

### Konsep D: Response HTML dengan Template String

Kita mengirim HTML menggunakan template string (backticks) yang berisi:
- `<div>` untuk layout
- `<a>` (anchor tag) untuk link login/logout

## 4. Bedah Kode & Error

### Error yang Muncul di Video

```typescript
// ❌ ERROR: 'req.session' is possibly 'undefined'
if (req.session.loggedIn) {
    // ...
}
```

**Penjelasan Error:**
TypeScript melihat dari definisi type `cookie-session` bahwa `req.session` bisa bernilai `Session | undefined`. Jadi TypeScript melindungi kita dari error runtime yang mungkin terjadi jika `req.session` adalah `undefined`.

### Solusi dengan Type Guard

```typescript
// ✅ FIXED: Menggunakan type guard
if (req.session && req.session.loggedIn) {
    // Di dalam blok ini, TypeScript tahu bahwa
    // req.session pasti terdefinisi (bukan undefined)
    res.send(`
        <div>
            <div>You are logged in</div>
            <a href="/logout">Logout</a>
        </div>
    `);
} else {
    // User tidak logged in
    res.send(`
        <div>
            <div>You are NOT logged in</div>
            <a href="/login">Log in</a>
        </div>
    `);
}
```

### Kode Lengkap

```typescript
// File: routes/loginRoutes.ts (atau file routes Anda)

import { Router, Request, Response } from 'express';

const router = Router();

// Route handler untuk /root
router.get('/root', (req: Request, res: Response) => {
    // Type guard: cek apakah session exists DAN user logged in
    if (req.session && req.session.loggedIn) {
        // User sudah login
        res.send(`
            <div>
                <div>You are logged in</div>
                <a href="/logout">Logout</a>
            </div>
        `);
    } else {
        // User belum login
        res.send(`
            <div>
                <div>You are NOT logged in</div>
                <a href="/login">Log in</a>
            </div>
        `);
    }
});

export default router;
```

### Referensi dari Context7

Menurut dokumentasi Express.js tentang Request Properties:

```typescript
// Access Request Object Properties in Express.js
app.post('/analyze', (req, res) => {
    const requestInfo = {
        method: req.method,        // 'GET', 'POST', etc.
        url: req.url,              // '/root'
        path: req.path,            // '/root'
        body: req.body,            // Request body (butuh middleware)
        query: req.query,          // Query parameters
        params: req.params,        // URL parameters
        // ... dan banyak lagi
    };
    res.json(requestInfo);
});
```

Dan dari Express Session Documentation:

```typescript
// Session Data Access
app.get('/', function(req, res, next) {
    if (req.session.views) {
        // Session exists, aman untuk mengakses property
        req.session.views++
        res.send(`<p>views: ${req.session.views}</p>`)
    } else {
        // Session belum ada
        req.session.views = 1
        res.end('welcome to the session demo')
    }
})
```

## Ringkasan

1. **Type Guard** adalah teknik penting untuk menangani optional properties
2. Pattern `if (obj && obj.property)` memastikan objek exists sebelum mengakses property
3. TypeScript akan mempersempit (narrow) type di dalam blok `if`, jadi kode lebih aman
4. Response HTML dikirim menggunakan `res.send()` dengan template string

## Catatan Penting

- Di video, instruktur menaruh route `/root` di dalam file `loginRoutes` (tidak ideal, tapi untuk demo)
- Link logout (`/logout`) belum diimplementasikan di video ini
- Selalu gunakan type guard untuk optional properties dari third-party libraries
