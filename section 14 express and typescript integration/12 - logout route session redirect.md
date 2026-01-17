# Logout Route - Menghapus Session dan Redirect

## 1. Inti Pembahasan (TL;DR)

Di video ini kita mengimplementasikan fitur **logout** yang memungkinkan user keluar dari aplikasi. Caranya sangat sederhana: set `req.session` menjadi `undefined` untuk menghapus data session, lalu redirect user kembali ke halaman root. Ini menyelesaikan alur autentikasi lengkap: login → cek status → logout.

## 2. Visualisasi Konsep (Type System)

### Diagram Alur Logout

```
User klik link "Logout"
       ↓
Request GET /logout
       ↓
┌─────────────────────────────────┐
│ Route Handler: /logout          │
│ 1. Set req.session = undefined  │
│ 2. Redirect ke /root            │
└─────────────────────────────────┘
       ↓
Browser mengalihkan ke /root
       ↓
┌─────────────────────────────────┐
│ Route Handler: /root            │
│ Type Guard Check:               │
│ req.session && req.session.loggedIn │
│ → FALSE (karena undefined)      │
└─────────────────────────────────┘
       ↓
Response: "You are NOT logged in"
+ Link "Log in"
```

### Tabel Perbandingan: Sebelum vs Sesudah Logout

| Status | req.session | req.session.loggedIn | Tampilan |
|--------|-------------|----------------------|----------|
| **Sebelum Logout** | Object session ada | `true` | "You are logged in" + link Logout |
| **Setelah Logout** | `undefined` | N/A (tidak bisa diakses) | "You are NOT logged in" + link Login |

### Visualisasi Perubahan Session

```typescript
// SEBELUM LOGOUT (User logged in)
req.session = {
    loggedIn: true,
    // ... data session lainnya
}

// SETelah LOGOUT
req.session = undefined
// ↑ Session di-reset total, bukan hanya property loggedIn
```

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Route Logout dengan GET Request

Kita membuat route baru yang menangani GET request ke path `/logout`. Meskipun logout mengubah state (menghapus session), kita menggunakan GET karena ini dipanggil melalui link `<a>` dari halaman HTML.

**Catatan:** Dalam aplikasi production, sebaiknya menggunakan POST untuk logout (mengikuti best practice HTTP methods), tapi untuk tutorial ini GET sudah cukup.

### Konsep B: Menghapus Session dengan `undefined`

Untuk menghapus session user dengan `cookie-session` middleware, kita cukup set `req.session` ke `undefined`:

```typescript
req.session = undefined;
```

Ini berbeda dengan express-session yang punya method `req.session.destroy(callback)`. Dengan `cookie-session`, karena data disimpan di cookie (bukan server-side store), menghapusnya sesederhana set ke `undefined`.

### Konsep C: Redirect dengan `res.redirect()`

Setelah session dihapus, kita mengalihkan user ke halaman lain menggunakan `res.redirect()`:

```typescript
res.redirect('/root');
```

Express akan otomatis mengirim response dengan status code 302 (Found) dan header `Location: /root`, yang membuat browser melakukan request baru ke `/root`.

### Konsep D: Alur Lengkap Autentikasi

Dengan logout route yang baru ditambahkan, sekarang kita memiliki alur lengkap:
1. User mengunjungi halaman dan melihat "Not logged in"
2. User klik link "Log in"
3. User mengisi form dan submit
4. Server set session dan redirect ke root
5. User melihat "You are logged in"
6. User klik link "Logout"
7. Server hapus session dan redirect ke root
8. User kembali melihat "Not logged in"

## 4. Bedah Kode & Error

### Kode Logout Route dari Video

```typescript
// File: routes/loginRoutes.ts

// Di bagian bawah file, tambahkan route baru
router.get('/logout', (req: Request, res: Response) => {
    // Hapus session dengan set ke undefined
    req.session = undefined;

    // Redirect user ke halaman root
    res.redirect('/root');
});
```

### Penjelasan Langkah per Langkah

```typescript
router.get('/logout', (req: Request, res: Response) => {
    // Step 1: Hapus session
    // Dengan cookie-session, menghapus session semudah set ke undefined
    req.session = undefined;

    // Step 2: Redirect ke halaman root
    // res.redirect() akan:
    // - Set status code 302 (default)
    // - Set header 'Location: /root'
    // - Browser otomatis request ke /root
    res.redirect('/root');
});
```

### Kode Lengkap dengan Semua Route

```typescript
// File: routes/loginRoutes.ts

import { Router, Request, Response } from 'express';

const router = Router();

// Route untuk halaman root (cek status login)
router.get('/root', (req: Request, res: Response) => {
    // Type guard untuk cek session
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

// Route untuk login handler (dari video sebelumnya)
router.post('/login', (req: Request, res: Response) => {
    const { email, password } = req.body;

    // Validasi input (dengan type guard)
    if (
        email &&
        typeof email === 'string' &&
        password &&
        typeof password === 'string' &&
        email.includes('@')
    ) {
        // Set session bahwa user logged in
        req.session = { loggedIn: true };
        res.redirect('/root');
    } else {
        res.send('Invalid email or password');
    }
});

// Route untuk logout (dari video ini)
router.get('/logout', (req: Request, res: Response) => {
    // Hapus session
    req.session = undefined;

    // Redirect ke halaman root
    res.redirect('/root');
});

export default router;
```

### Referensi dari Context7

#### 1. Express Session Destroy Method (untuk referensi)

Meskipun video menggunakan `cookie-session` (yang cukup set ke `undefined`), dokumentasi `express-session` menunjukkan method `destroy()`:

```javascript
// Dari express-session documentation
req.session.destroy(function(err) {
    // Setelah destroy, req.session tidak bisa diakses
    // Session dihapus dari store
})
```

**Perbedaan penting:**
- **cookie-session** (yang digunakan di video): Set `req.session = undefined` sudah cukup
- **express-session** (server-side session store): Perlu `req.session.destroy(callback)` untuk menghapus session dari store

#### 2. Express Redirect Method

Dari dokumentasi Express.js tentang redirect:

```javascript
// Redirect dengan status code default (302)
app.get('/old-route', (req, res) => {
    res.redirect('/new-route');
});

// Redirect dengan status code kustom (301 - Permanent)
app.get('/permanent-redirect', (req, res) => {
    res.redirect(301, '/new-route');
});

// Redirect ke referrer (halaman sebelumnya)
app.get('/go-back', (req, res) => {
    const referrer = req.get('Referrer') || '/';
    res.redirect(referrer);
});
```

#### 3. Contoh Logout Lengkap dengan express-session

Dari dokumentasi express-session, berikut contoh logout yang lebih robust:

```javascript
// Logout route dengan express-session
app.get('/logout', function (req, res, next) {
    // Clear user dari session object
    req.session.user = null;

    // Simpan session sebelum redirect
    req.session.save(function (err) {
        if (err) return next(err);

        // Regenerate session untuk mencegah session fixation
        req.session.regenerate(function (err) {
            if (err) return next(err);
            res.redirect('/');
        });
    });
});
```

**Catatan:** Video ini menggunakan pendekatan yang lebih sederhana dengan `cookie-session`, yang tidak memerlukan `save()` atau `regenerate()`.

## Ringkasan

1. **Logout sederhana**: Dengan `cookie-session`, cukup set `req.session = undefined`
2. **Redirect**: Gunakan `res.redirect(path)` untuk mengalihkan user ke halaman lain
3. **Alur lengkap**: Login → Cek status → Logout sekarang sudah berfungsi penuh
4. **Perbedaan middleware**: `cookie-session` (client-side) vs `express-session` (server-side) memiliki cara berbeda untuk menghapus session

## Catatan Penting

- Video menggunakan `cookie-session` middleware, jadi pendekatannya sederhana
- Untuk aplikasi production, pertimbangkan:
  - Menggunakan POST untuk logout (bukan GET)
  - CSRF protection
  - Session expiration management
  - Menggunakan `express-session` dengan proper store untuk aplikasi yang lebih kompleks
- Route `/logout` ditambahkan di file `loginRoutes` (tidak ideal untuk struktur, tapi cukup untuk demo)

## Apa Selanjutnya?

Video ini menutup dengan menyebutkan bahwa dua protected routes masih perlu ditangani. Protected routes adalah routes yang hanya boleh diakses oleh user yang sudah login, dan akan memberikan error atau redirect jika user belum login.
