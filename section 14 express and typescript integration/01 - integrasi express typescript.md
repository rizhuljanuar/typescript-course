# Express & TypeScript Integration - Pendahuluan

## 1. Inti Pembahasan (TL;DR)

Kita sudah belajar fundamental TypeScript dengan style OOP (classes + interfaces), tapi **JavaScript library yang populer** seperti Express ditulis SEBELUM JavaScript punya classes (ES6 2015). Ini bikin integrasi TypeScript + Express jadi **menantang**. Di video ini kita bahas 3 pendekatan untuk mengintegrasikan TypeScript dengan JavaScript library yang sudah ada.

---

## 2. Visualisasi Konsep (Type System)

### 📊 Masalah Utama: Mismatch Style Programming

| **TypeScript Style** | **Express/JS Library Style** |
|---------------------|------------------------------|
| Object-Oriented Programming | Functional/Procedural |
| Classes + Interfaces | Functions + Middleware |
| Inheritance & Composition | Callback chaining |
| Strict Type System | Dynamic typing |
| ```ts```<br>```class UserController {```<br>```  @Get('/users')```<br>```  findAll() { ... }```<br>```}``` | ```js```<br>```app.get('/users', (req, res) => {```<br>```  res.json(users)```<br>```})``` |

### 🎯 3 Pendekatan Integrasi

```
┌─────────────────────────────────────────────────────────────┐
│  JavaScript Library (Express)                               │
│  ───────────────────────                                    │
│  ❌ Tidak pakai classes                                      │
│  ❌ Tidak pakai interfaces                                   │
│  ❌ Ditulis sebelum 2015                                     │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
        ┌──────────────────────────────────────────┐
        │  PILIHAN INTEGRASI TYPESCRIPT            │
        └──────────────────────────────────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
   ┌─────────┐      ┌──────────┐      ┌─────────────┐
   │ Opsi 1  │      │ Opsi 2   │      │ Opsi 3 ⭐   │
   │ Normal  │      │ Adapter  │      │ Class-based │
   └─────────┘      └──────────┘      └─────────────┘

Opsi 1: Pakai Express biasa + type annotation sederhana
Opsi 2: Pakai library adapter (contoh: express-decorators)
Opsi 3: "Twist" Express supaya cocok dengan classes (KITA PAKAI INI!)
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 📌 Konteks: Apa yang Sudah Kita Pelajari?

Selama kursus ini, kita diajari style TypeScript yang **ideal**:
- Pakai **Classes** untuk struktur data
- Pakai **Interfaces** untuk kontrak antar classes
- OOP murni dengan inheritance & composition

### 🤔 Tapi... Realitanya?

Instruktur bertanya: *"Seberapa sering kamu tulis JavaScript yang 100% pakai classes + interfaces?"*

**Jawabannya:** Hampir tidak pernah! 😅

Mungkin di React dulu ada class components, tapi:
1. React class components sudah ketinggalan zaman (sekarang pakai hooks)
2. Style React classes nggak pas banget sama TypeScript

### 💥 Masalah Besar: JavaScript Library vs TypeScript

**JavaScript library populer** (Express, Lodash, dll) ditulis:
- **SEBELUM** 2015 (sebelum ES6 classes ada)
- Pakai **functional programming**, bukan OOP
- Classes di JavaScript (2015) juga beda dari classes di bahasa tradisional

**Contoh: Express Framework**
- Ditulis dengan style functions + middleware
- Tidak pakai classes sama sekali
- Tidak ngerti konsep interfaces TypeScript

Ini bikin **mismatch** besar antara:
- ✅ Cara TypeScript ingin kita coding (OOP)
- ❌ Cara Express library sebenarnya bekerja (Functional)

---

## 4. Bedah Kode: 3 Pendekatan Integrasi

### 🔵 Opsi 1: Gunakan Library Normal (Pendekatan Minimalis)

```typescript
// Kita pakai Express biasa, cuma tambah type annotation sederhana
import express from 'express';

const app = express();

// Hanya tambah type annotation untuk request & response
app.get('/users', (req: express.Request, res: express.Response) => {
  res.json({ users: [] });
});

app.listen(3000);
```

**Kelebihan:**
- ✅ Mudah, tidak perlu ubah style coding
- ✅ Cukup tambah type annotation di tempat penting

**Kekurangan:**
- ❌ Tidak memaksimalkan fitur TypeScript
- ❌ Tidak konsisten dengan OOP style yang kita pelajari

---

### 🟡 Opsi 2: Pakai Adapter Library

Contoh: **express-decorators** (library pihak ketiga)

```typescript
// Dengan express-decorators, code jadi berbeda drastis
@Controller('/users')
export class UsersController {

  @Get('/')
  findAll(req: Request, res: Response) {
    res.json({ users: [] });
  }

  @Post('/')
  create(req: Request, res: Response) {
    res.status(201).json({ user: req.body });
  }
}
```

**Bentuk Visual:**

| **Express Asli** | **Express + Adapter (express-decorators)** |
|------------------|-------------------------------------------|
| ```js```<br>```app.get('/users', (req, res) => {...})```<br>```app.post('/users', (req, res) => {...})``` | ```ts```<br>```@Controller('/users')```<br>```class UsersController {```<br>```  @Get('/')```<br>```  findAll() {...}```<br>```  @Post('/')```<br>```  create() {...}```<br>```}``` |

**Kelebihan:**
- ✅ Code lebih OOP & rapi
- ✅ Ada dokumentasi untuk diikuti

**Kekurangan:**
- ❌ Tergantung library pihak ketiga
- ❌ Keluar dari best practice Express asli
- ❌ Perlu belajar syntax baru (decorators)

---

### 🔴 Opsi 3: "Twist" Library agar Cocok dengan Classes ⭐

**Ini yang KITA PAKAI di kursus ini!**

Kenapa? Karena ini **opsi paling sulit** dan paling edukatif. Kita akan:
- Membungkus Express dengan classes
- Membuat adapter sendiri (bukan pakai library orang)
- Memaksa Express bekerja dengan OOP pattern

```typescript
// Contoh konsep yang akan kita pelajari (coming soon videos)
class Application {
  private app: express.Application;

  constructor() {
    this.app = express();
    this.setupMiddleware();
    this.setupRoutes();
  }

  private setupMiddleware() {
    this.app.use(express.json());
  }

  private setupRoutes() {
    this.app.get('/users', (req, res) => {
      new UsersController().findAll(req, res);
    });
  }

  listen(port: number) {
    this.app.listen(port);
  }
}
```

**Kenapa pilih opsi sulit?**
- 🎓 **Opsi 1** (normal + types) → Gampang, kamu pasti bisa
- 📚 **Opsi 2** (adapter library) → Tinggal baca dokumentasi
- 🔥 **Opsi 3** (class-based) → Paling menantang, tapi ilmunya paling dalam!

---

## 5. Rencana Kursus ke Depan

Di section ini kita akan fokus ke **Express + TypeScript**:

1. **Setup Express project** dengan TypeScript
2. **Implement class-based structure** untuk Express
3. **Buat custom wrapper** yang OOP-friendly
4. **Type definitions** untuk Request, Response, Middleware
5. **Pattern yang reusable** untuk JavaScript library lain

---

## 6. Catatan Penting dari Context7 (Express Official Docs)

Berdasarkan dokumentasi Express resmi:

### Cara Setup Express Dasar
```typescript
// ES Module syntax (recommended untuk modern projects)
import express from 'express';
const app = express();

// Configure application settings
app.set('port', process.env.PORT || 3000);
app.set('view engine', 'ejs');
app.set('views', './views');

// Start the server
const server = app.listen(app.get('port'), () => {
  console.log(`Server running on port ${app.get('port')}`);
});
```

### Router Modular (Pattern yang Akan Kita OOP-kan)
```typescript
// Express Router pattern
const userRouter = express.Router();

userRouter.get('/', (req, res) => {
  res.json([{ id: 1, name: 'Alice' }]);
});

userRouter.get('/:id', (req, res) => {
  res.json({ id: req.params.id });
});

app.use('/api/users', userRouter);
```

**Express 5 menambah improved TypeScript compatibility**, jadi kita akan manfaatkan fitur ini!

---

## 7. Kesimpulan

- ✅ **TypeScript style** = OOP dengan classes + interfaces
- ❌ **JavaScript libraries** = Functional programming (Express, dll)
- 💡 **Solusi:** Kita akan "mengakali" Express supaya cocok dengan OOP style
- 🎯 **Tujuan:** Memahami cara integrasi TypeScript dengan library JavaScript yang sudah ada

**Next video:** Kita akan mulai coding Express project dengan pendekatan class-based! 🚀
