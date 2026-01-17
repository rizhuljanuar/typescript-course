# Memperkenalkan UserCollection

## 1. Inti Pembahasan (TL;DR)

Instruktur mengidentifikasi **masalah besar** dalam framework saat ini: tidak ada cara untuk mengetahui users apa saja yang ada di server tanpa meng-hardcode ID. Method `fetch()` butuh ID spesifik, jadi kita tidak bisa mendapatkan daftar semua users yang tersedia. Solusinya adalah membuat **class `UserCollection`** yang akan memanfaatkan RESTful convention `GET /users` untuk mengambil semua users sekaligus. `UserCollection` akan memiliki property `models` (array of users), `events`, dan method `fetch()` untuk mengambil dan mengkonversi JSON data menjadi User instances.

## 2. Visualisasi Konsep

### Tabel: Masalah Chicken & Egg vs Solusi Collection

| Aspek | Masalah Saat Ini (Single User) | Solusi (UserCollection) |
|-------|-------------------------------|-------------------------|
| **Mengetahui IDs** | Harus hardcode ID secara manual | Automatic dari server |
| **Fetch Semua Users** | Harus fetch satu per satu | Satu request untuk semua |
| **Daftar Users** | Tidak ada cara mudah | `userCollection.models` |
| **Endpoint** | `GET /users/:id` (per user) | `GET /users` (semua users) |
| **Kode yang Dibutuhkan** | Banyak baris repetitif | Minimal dan reusable |

### Diagram: Masalah Chicken & Egg Scenario

```
┌─────────────────────────────────────────────────────────────────────────┐
│              CHICKEN & EGG PROBLEM: TANPA COLLECTION                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  🥚 PROBLEM: Bagaimana mengetahui users yang ada?                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // db.json di server:                                         │   │
│  │  {                                                            │   │
│  │    "users": [                                                 │   │
│  │      { "id": 1, "name": "John", "age": 30 },                  │   │
│  │      { "id": 2, "name": "Jane", "age": 25 },                  │   │
│  │      { "id": 3, "name": "Bob", "age": 40 },                   │   │
│  │      { "id": 4, "name": "Alice", "age": 35 }                  │   │
│  │    ]                                                           │   │
│  │  }                                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ❌ SOLUSI YANG BURUK (Hardcode IDs):                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Harus tahu ID dulu - tapi dari mana tahu ID-nya?           │   │
│  │                                                                  │   │
│  │  const user1 = User.buildUser({ id: 1 });                      │   │
│  │  user1.fetch();  // Fetch user dengan ID 1                     │   │
│  │                                                                  │   │
│  │  const user2 = User.buildUser({ id: 2 });                      │   │
│  │  user2.fetch();  // Fetch user dengan ID 2                     │   │
│  │                                                                  │   │
│  │  const user3 = User.buildUser({ id: 3 });                      │   │
│  │  user3.fetch();  // Fetch user dengan ID 3                     │   │
│  │                                                                  │   │
│  │  // ... dan seterusnya untuk setiap user 😫                     │   │
│  │                                                                  │   │
│  │  MASALAH:                                                       │   │
│  │  • Harus hardcode setiap ID                                     │   │
│  │  • Tidak tahu user mana yang ada sebelum fetch                  │   │
│  │  • Banyak request HTTP (satu per user)                          │   │
│  │  • Tidak efisien                                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ❌ ATAU JUGA BURUK (Fetch Random IDs):                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Coba fetch ID dari 1 sampai 100?                           │   │
│  │  for (let i = 1; i <= 100; i++) {                              │   │
│  │    const user = User.buildUser({ id: i });                     │   │
│  │    user.fetch().catch(() => {                                  │   │
│  │      // Asumsikan user tidak ada jika error                     │   │
│  │    });                                                          │   │
│  │  }                                                             │   │
│  │                                                                  │   │
│  │  // MASALAH BESAR:                                              │   │
│  │  • 100 HTTP request! 😱                                         │   │
│  │  • Banyak wasted request untuk ID yang tidak ada               │   │
│  │  • Tidak tahu kapan berhenti (berapa banyak user?)             │   │
│  │  • Sangat tidak efisien                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: Solusi dengan UserCollection

```
┌─────────────────────────────────────────────────────────────────────────┐
│              SOLUSI: USERCOLLECTION CLASS                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ✅ IDE: Satu request untuk mendapatkan SEMUA users                      │
│                                                                         │
│  📡 RESTFUL CONVENTION:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  GET /users  →  Mengembalikan ARRAY semua users                 │   │
│  │                                                                  │   │
│  │  Response:                                                       │   │
│  │  [                                                              │   │
│  │    { "id": 1, "name": "John", "age": 30 },                      │   │
│  │    { "id": 2, "name": "Jane", "age": 25 },                      │   │
│  │    { "id": 3, "name": "Bob", "age": 40 },                       │   │
│  │    { "id": 4, "name": "Alice", "age": 35 }                      │   │
│  │  ]                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🏗️ USERCOLLECTION CLASS STRUCTURE:                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  class UserCollection {                                         │   │
│  │    // Array untuk menyimpan User instances                      │   │
│  │    models: User[] = [];                                         │   │
│  │                                                                  │   │
│  │    // Events untuk memantai perubahan                           │   │
│  │    events: Events;                                              │   │
│  │                                                                  │   │
│  │    // Constructor                                               │   │
│  │    constructor() {                                              │   │
│  │      this.events = new Eventing();                              │   │
│  │    }                                                             │   │
│  │                                                                  │   │
│  │    // Fetch semua users dari server                             │   │
│  │    fetch(): void {                                              │   │
│  │      // 1. HTTP GET ke /users                                  │   │
│  │      // 2. Terima array JSON data                               │   │
│  │      // 3. Convert setiap object jadi User instance            │   │
│  │      // 4. Simpan ke this.models                               │   │
│  │    }                                                             │   │
│  │  }                                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🔁 ALUR KERJA USERCOLLECTION.FETCH():                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Buat UserCollection instance                                │   │
│  │     const users = new UserCollection();                          │   │
│  │                                                                  │   │
│  │  2. Call fetch()                                                │   │
│  │     users.fetch();                                              │   │
│  │                                                                  │   │
│  │  3. HTTP Request dibuat                                         │   │
│  │     GET http://localhost:3000/users                             │   │
│  │                                                                  │   │
│  │  4. Terima Response dari JSON Server                            │   │
│  │     [                                                            │   │
│  │       { "id": 1, "name": "John", "age": 30 },                   │   │
│  │       { "id": 2, "name": "Jane", "age": 25 },                   │   │
│  │       { "id": 3, "name": "Bob", "age": 40 }                     │   │
│  │     ]                                                            │   │
│  │                                                                  │   │
│  │  5. Convert JSON ke User Instances                               │   │
│  │     User.buildUser({ id: 1, name: "John", age: 30 })           │   │
│  │     User.buildUser({ id: 2, name: "Jane", age: 25 })           │   │
│  │     User.buildUser({ id: 3, name: "Bob", age: 40 })            │   │
│  │                                                                  │   │
│  │  6. Simpan ke models property                                    │   │
│  │     this.models = [user1, user2, user3];                        │   │
│  │                                                                  │   │
│  │  7. Trigger event                                               │   │
│  │     this.events.trigger('change');                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  📝 PENGGUNAAN:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  const users = new UserCollection();                            │   │
│  │                                                                  │   │
│  │  // Event handler untuk menunggu data selesai di-load          │   │
│  │  users.on('change', () => {                                     │   │
│  │    console.log('Users loaded:', users.models);                  │   │
│  │    // Sekarang bisa render semua users ke UI                    │   │
│  │  });                                                             │   │
│  │                                                                  │   │
│  │  // Fetch semua users                                           │   │
│  │  users.fetch();                                                 │   │
│  │                                                                  │   │
│  │  // Akses individual users                                      │   │
│  │  users.models.forEach(user => {                                 │   │
│  │    console.log(user.get('name'));                               │   │
│  │  });                                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: Rencana Refactor ke Generic Collection

```
┌─────────────────────────────────────────────────────────────────────────┐
│           FUTURE REFACTOR: GENERIC COLLECTION                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  🎯 TUJUAN: Membuat Collection yang reusable untuk berbagai model       │
│                                                                         │
│  ❌ SAAT INI (User-Specific):                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  class UserCollection {                                         │   │
│  │    models: User[] = [];  // Hanya untuk User                    │   │
│  │    events: Events;                                              │   │
│  │    fetch(): void { /* fetch /users */ }                         │   │
│  │  }                                                               │   │
│  │                                                                  │   │
│  │  // Tidak bisa untuk BlogPost, Image, dll                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ✅ NANTI (Generic Collection):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  class Collection<T extends Model> {  ⭐ Generic!              │   │
│  │    models: T[] = [];           // Bisa User, BlogPost, dll     │   │
│  │    events: Events;                                              │   │
│  │                                                                  │   │
│  │    constructor(public rootUrl: string) {}                       │   │
│  │                                                                  │   │
│  │    fetch(): void { /* fetch rootUrl */ }                        │   │
│  │  }                                                               │   │
│  │                                                                  │   │
│  │  // Bisa digunakan untuk apapun!                                │   │
│  │  const users = new Collection<User>('http://.../users');        │   │
│  │  const posts = new Collection<BlogPost>('http://.../posts');    │   │
│  │  const images = new Collection<Image>('http://.../images');     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  📋 REFACTOR PATH:                                                       │
│  1. Buat UserCollection (spesifik untuk User)                          │
│  2. Test dan pastikan bekerja dengan baik                               │
│  3. Extract pattern ke Collection<T> (generic)                          │
│  4. UserCollection extends Collection<User> atau gunakan Collection    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Identifikasi Masalah

Instruktur menunjukkan masalah dengan `fetch()` method di `ApiSync`:

```typescript
// ApiSync.ts
class ApiSync<T extends HasId> {
  fetch(id: number): AxiosPromise {
    return axios.get(`${this.rootUrl}/${id}`);
    //                    ^^^ BUTUH ID!
  }
}
```

**Masalah:**
- Untuk memanggil `fetch()`, kita BUTUH ID
- Tapi kita tidak tahu ID apa saja yang ada di server
- Ini "chicken and egg" problem:
  - Butuh ID untuk fetch user
  - Tapi harus fetch user dulu untuk tahu ID-nya

### Langkah 2: Solusi Buruk yang Pernah Dipakai

**Solusi 1: Hardcode IDs**
```typescript
const user1 = User.buildUser({ id: 1 });
user1.fetch();

const user2 = User.buildUser({ id: 2 });
user2.fetch();

// ... dan seterusnya
```

**Masalah:**
- Harus tahu ID sebelumnya
- Tidak skalabel
- Tidak dinamis

**Solusi 2: Fetch Range**
```typescript
for (let i = 1; i <= 100; i++) {
  const user = User.buildUser({ id: i });
  user.fetch().catch(() => {
    // Ignore error jika user tidak ada
  });
}
```

**Masalah:**
- 100 HTTP request! 😱
- Banyak wasted request
- Tidak tahu kapan berhenti
- Sangat tidak efisien

### Langkah 3: RESTful Convention sebagai Solusi

Instruktur mengingatkan kembali RESTful conventions:

```
GET /users/:id  → Mendapatkan SATU user spesifik
GET /users      → Mendapatkan SEMUA users (array)
```

**Contoh Response dari `GET /users`:**
```json
[
  { "id": 1, "name": "John", "age": 30 },
  { "id": 2, "name": "Jane", "age": 25 },
  { "id": 3, "name": "Bob", "age": 40 },
  { "id": 4, "name": "Alice", "age": 35 }
]
```

**Keuntungan:**
- ✅ Satu HTTP request saja
- ✅ Mendapatkan semua users sekaligus
- ✅ Tidak perlu hardcode IDs
- ✅ Skalabel

### Langkah 4: Desain UserCollection Class

Instruktur merancang struktur `UserCollection`:

```typescript
class UserCollection {
  // Property untuk menyimpan array User instances
  models: User[] = [];

  // Events untuk memantai perubahan
  events: Events;

  // Constructor
  constructor() {
    this.events = new Eventing();
  }

  // Method untuk fetch semua users
  fetch(): void {
    // 1. GET request ke /users
    // 2. Terima array JSON data
    // 3. Convert setiap object jadi User instance
    // 4. Simpan ke this.models
  }
}
```

**Komponen Utama:**

1. **models: User[]**
   - Array untuk menyimpan User instances
   - Diisi setelah fetch selesai
   - Bisa diakses untuk render UI

2. **events: Events**
   - Event system untuk memantai perubahan
   - Trigger 'change' setelah fetch selesai
   - Memungkinkan reactive programming

3. **fetch()**
   - Method untuk mengambil semua users
   - Convert JSON ke User instances
   - Simpan ke `models` property

### Langkah 5: Alur Kerja fetch()

Instruktur menjelaskan alur kerja method `fetch()`:

```typescript
fetch(): void {
  // 1. HTTP GET request ke /users
  axios.get('http://localhost:3000/users')
    .then(response => {
      // 2. Terima array JSON data
      const usersData: UserProps[] = response.data;

      // 3. Convert setiap object jadi User instance
      this.models = usersData.map((userProps: UserProps) => {
        return User.buildUser(userProps);
      });

      // 4. Trigger event untuk notify
      this.events.trigger('change');
    });
}
```

**Dokumentasi TypeScript Context7 tentang Array Methods:**
```typescript
// Contoh dari TypeScript docs - generic map function
function map<Input, Output>(arr: Input[], func: (arg: Input) => Output): Output[] {
  return arr.map(func);
}

// Penggunaan:
const parsed = map(["1", "2", "3"], (n) => parseInt(n));
// parsed adalah number[]
```

### Langkah 6: Rencana Refactor ke Generic Collection

Instruktur menyadari bahwa `UserCollection` akan segera di-refactor:

**Sekarang (User-Specific):**
```typescript
class UserCollection {
  models: User[] = [];  // Hardcoded untuk User
  fetch(): void { /* hardcoded /users endpoint */ }
}
```

**Nanti (Generic):**
```typescript
class Collection<T extends Model> {
  models: T[] = [];  // Generic - bisa untuk apapun!
  constructor(private rootUrl: string) {}
  fetch(): void { /* fetch this.rootUrl */ }
}

// Penggunaan:
const users = new Collection<User>('http://localhost:3000/users');
const posts = new Collection<BlogPost>('http://localhost:3000/posts');
```

**Alasan Refactor:**
- Saat ini hanya untuk User
- Nanti butuh untuk BlogPost, Image, dll
- Pattern-nya sama, hanya tipe dan URL yang beda
- Generic collection akan jauh lebih reusable

## 4. Bedah Kode & Error

### Struktur UserCollection (Rencana):

```typescript
// models/UserCollection.ts
import { User } from './User';
import { Eventing } from './Eventing';
import axios, { AxiosPromise } from 'axios';

export interface UserProps {
  id?: number;
  name: string;
  age: number;
}

export class UserCollection {
  public models: User[] = [];
  public events: Eventing;

  constructor() {
    this.events = new Eventing();
  }

  public fetch(): void {
    // Akan diimplementasikan di video berikutnya
    // 1. GET /users
    // 2. Parse JSON
    // 3. Map ke User instances
    // 4. Simpan ke models
  }
}
```

### Contoh Penggunaan (Setelah Implementasi):

```typescript
// index.ts
import { UserCollection } from './models/UserCollection';

// Buat collection instance
const users = new UserCollection();

// Setup event handler
users.on('change', () => {
  console.log('Users loaded:', users.models.length);

  // Render semua users ke UI
  users.models.forEach(user => {
    console.log(`- ${user.get('name')} (${user.get('age')} years old)`);
  });
});

// Fetch semua users
users.fetch();

// Setelah fetch selesai:
// Users loaded: 4
// - John (30 years old)
// - Jane (25 years old)
// - Bob (40 years old)
// - Alice (35 years old)
```

### Error yang Mungkin Terjadi:

**Error 1: Lupa Initialize Array**
```typescript
// ❌ WRONG
export class UserCollection {
  public models: User[];  // undefined!

  fetch(): void {
    this.models = [...];  // Error jika models undefined
  }
}

// ✅ FIX
export class UserCollection {
  public models: User[] = [];  // Initialize dengan empty array
}
```

**Error 2: Generic Type di Array**
```typescript
// ⚠️ POTENTIAL ISSUE
this.models = usersData.map(userProps => {
  return User.buildUser(userProps);
});
// TypeScript mungkin complain tentang return type

// ✅ FIX dengan explicit typing
this.models = usersData.map((userProps: UserProps): User => {
  return User.buildUser(userProps);
});
```

**Error 3: Event Before Initialization**
```typescript
// ❌ WRONG
const users = new UserCollection();
users.on('change', () => { ... });  // Error jika events belum initialized

// ✅ FIX - Initialize events di constructor
export class UserCollection {
  public events: Eventing;

  constructor() {
    this.events = new Eventing();  // Selalu initialize di constructor
  }
}
```

### Perbandingan: Sebelum vs Sesudah Collection

**SEBELUM (Tanpa Collection):**
```typescript
// Harus hardcode setiap user
const user1 = User.buildUser({ id: 1 });
user1.fetch();

const user2 = User.buildUser({ id: 2 });
user2.fetch();

// Tidak tahu ada user berapa banyak
// Tidak bisa mudah iterate semua users
// Tidak bisa render list users
```

**SESUDAH (Dengan Collection):**
```typescript
// Satu instance untuk semua users
const users = new UserCollection();

users.on('change', () => {
  // Render semua users
  users.models.forEach(user => {
    console.log(user.get('name'));
  });
});

users.fetch();  // Satu request untuk semua!
```

## Ringkasan

| Konsep | Penjelasan |
|--------|------------|
| **Chicken & Egg Problem** | Butuh ID untuk fetch, tapi harus fetch untuk tahu ID |
| **RESTful Convention** | `GET /users` mengembalikan array semua users |
| **UserCollection** | Class untuk mengelola multiple User instances |
| **models Property** | Array berisi semua User instances |
| **fetch() Method** | Mengambil semua users dan convert ke User instances |
| **Generic Collection** | Refactor masa depan untuk reusable collection class |

**Key Takeaways:**
1. ✅ Masalah: Tidak bisa mendapatkan daftar users tanpa hardcode IDs
2. ✅ Solusi: RESTful endpoint `GET /users` untuk mendapatkan semua users
3. ✅ UserCollection: Class dengan `models` array dan `fetch()` method
4. ✅ Events: Trigger 'change' setelah fetch selesai
5. ✅ Refactor: Akan diubah jadi generic `Collection<T>` nanti
6. ✅ Single Request: Satu HTTP request untuk semua users

---

*Video ini memperkenalkan konsep Collection untuk mengelola multiple model instances, yang akan diimplementasikan di video berikutnya.*
