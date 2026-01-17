# Static buildUser Method (Factory Pattern)

## 1. Inti Pembahasan (TL;DR)

Instruktur menyelesaikan refactor terakhir dengan membuat **static method `buildUser`** di class `User` yang berfungsi sebagai **factory method** untuk membuat pre-configured instance `User`. Method ini secara otomatis menginisialisasi `Attributes`, `Eventing`, dan `ApiSync` dengan konfigurasi yang tepat, sehingga developer tidak perlu manual setup setiap kali membuat instance. Sebelumnya, instruktur juga me-rename class `Sync` menjadi `ApiSync` agar nama lebih jelas dan deskriptif.

## 2. Visualisasi Konsep

### Tabel: Manual Instance vs Factory Method

| Aspek | Manual Instance Creation | Factory Method (buildUser) |
|-------|-------------------------|----------------------------|
| **Kode yang Dibutuhkan** | ~5-7 baris per instance | 1 baris per instance |
| **Boilerplate** | Tinggi (ulang untuk setiap instance) | Rendah (terpusat di satu tempat) |
| **Error-prone** | Ya (bisa lupa pass dependency) | Tidak (otomatis terkonfigurasi) |
| **Consistency** | Rendah (bisa beda config tiap instance) | Tinggi (semua instance sama config) |
| **Maintainability** | Sulit (ubah di banyak tempat) | Mudah (ubah di satu tempat) |

### Diagram: Factory Method Pattern

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    FACTORY METHOD PATTERN                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ❌ MANUAL INSTANCE CREATION (Sebelum):                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Setiap kali buat user, harus ulang ini 😫                    │   │
│  │  const user1 = new User(                                        │   │
│  │    new Attributes<UserProps>({ name: 'John', age: 30 }),        │   │
│  │    new Eventing(),                                              │   │
│  │    new ApiSync<UserProps>('http://api.example.com/users')       │   │
│  │  );                                                              │   │
│  │                                                                  │   │
│  │  const user2 = new User(                                        │   │
│  │    new Attributes<UserProps>({ name: 'Jane', age: 25 }),        │   │
│  │    new Eventing(),                                              │   │
│  │    new ApiSync<UserProps>('http://api.example.com/users')       │   │
│  │  );                                                              │   │
│  │                                                                  │   │
│  │  const user3 = new User(                                        │   │
│  │    new Attributes<UserProps>({ name: 'Bob', age: 40 }),         │   │
│  │    new Eventing(),                                              │   │
│  │    new ApiSync<UserProps>('http://api.example.com/users')       │   │
│  │  );                                                              │   │
│  │                                                                  │   │
│  │  MASALAH:                                                        │   │
│  • Banyak boilerplate code                                          │   │
│  • Mudah lupa salah satu dependency                                  │   │
│  • URL bisa beda-beda (inconsistent)                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ✅ FACTORY METHOD (Sesudah):                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Sekali definisi di class User                               │   │
│  │  class User extends Model<UserProps> {                          │   │
│  │    static buildUser(attrs: UserProps): User {                   │   │
│  │      return new User(                                           │   │
│  │        new Attributes<UserProps>(attrs),                        │   │
│  │        new Eventing(),                                          │   │
│  │        new ApiSync<UserProps>('http://api.example.com/users')   │   │
│  │      );                                                          │   │
│  │    }                                                             │   │
│  │  }                                                               │   │
│  │                                                                  │   │
│  │  // Penggunaan jauh lebih simpel! 😊                            │   │
│  │  const user1 = User.buildUser({ name: 'John', age: 30 });      │   │
│  │  const user2 = User.buildUser({ name: 'Jane', age: 25 });      │   │
│  │  const user3 = User.buildUser({ name: 'Bob', age: 40 });       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KEUNTUNGAN:                                                             │
│  • 1 baris kode per instance                                            │
│  • Semua instance konsisten (sama URL, config)                          │
│  • Tidak bisa lupa dependency (otomatis)                                │
│  • Mudah maintain (ubah di satu tempat)                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: Alur Pembuatan Instance dengan Factory Method

```
┌─────────────────────────────────────────────────────────────────────────┐
│           INSTANCE CREATION FLOW WITH FACTORY METHOD                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. USER MEMANGGIL FACTORY METHOD                                       │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  const user = User.buildUser({ name: 'John', age: 30 });    │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                              │                                          │
│                              ▼                                          │
│  2. STATIC METHOD buildUser DI-EXECUTE                                 │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  static buildUser(attrs: UserProps): User {                  │    │
│     │    return new User(                                          │    │
│     │      new Attributes<UserProps>(attrs),  ⭐                   │    │
│     │      new Eventing(),                    ⭐                   │    │
│     │      new ApiSync<UserProps>(rootUrl)    ⭐                   │    │
│     │    );                                                         │    │
│     │  }                                                            │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                              │                                          │
│                              ▼                                          │
│  3. CONSTRUCTOR USER DI-PANGGIL (meng-extends MODEL)                   │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  class User extends Model<UserProps> {                       │    │
│     │    // Tidak punya constructor sendiri                        │    │
│     │    // Otomatis gunakan constructor Model                     │    │
│     │  }                                                           │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                              │                                          │
│                              ▼                                          │
│  4. CONSTRUCTOR MODEL MENERIMA DEPENDENCIES                            │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  constructor(                                               │    │
│     │    private attributes: ModelAttributes<UserProps>,          │    │
│     │    private events: Events,                                  │    │
│     │    private sync: Sync<UserProps>                            │    │
│     │  ) { // Properties otomatis dibuat }                        │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                              │                                          │
│                              ▼                                          │
│  5. INSTANCE USER SIAP DIGUNAKAN!                                      │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  const user = User.buildUser({ name: 'John', age: 30 });    │    │
│     │                                                              │    │
│     │  // Semua methods dari Model tersedia                        │    │
│     │  user.get('name')        // Dari Model → Attributes          │    │
│     │  user.set({ age: 31 })   // Dari Model → Attributes          │    │
│     │  user.on('change', fn)   // Dari Model → Events              │    │
│     │  user.fetch()           // Dari Model → Sync                 │    │
│     │  user.save()            // Dari Model → Sync                 │    │
│     │                                                              │    │
│     │  // Custom methods dari User juga tersedia                   │    │
│     │  user.fullName()         // Dari User class                  │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Visualisasi: Rename Sync → ApiSync

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    RENAME: SYNC → APISYNC                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ❌ SEBELUM (Nama kurang jelas):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  export class Sync<T extends HasId> {                          │   │
│  │    fetch(id: number): Promise<AxiosResponse> {                 │   │
│  │      return axios.get(`${this.rootUrl}/${id}`);                │   │
│  │    }                                                            │   │
│  │    save(data: T): Promise<AxiosResponse> {                     │   │
│  │      return axios.post(`${this.rootUrl}`, data);               │   │
│  │    }                                                            │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Masalah:                                                                │
│  • Nama "Sync" terlalu umum                                            │
│  • Tidak jelas bahwa ini sync ke API                                    │
│  • Sulit dibedakan dengan implementation lain (misal LocalStorageSync)  │
│                                                                         │
│  ✅ SESUDAH (Nama lebih deskriptif):                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  export class ApiSync<T extends HasId> {  ⭐ Lebih jelas!       │   │
│  │    fetch(id: number): Promise<AxiosResponse> {                 │   │
│  │      return axios.get(`${this.rootUrl}/${id}`);                │   │
│  │    }                                                            │   │
│  │    save(data: T): Promise<AxiosResponse> {                     │   │
│  │      return axios.post(`${this.rootUrl}`, data);               │   │
│  │    }                                                            │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Sekarang mudah membedakan:                                  │   │
│  │  export class LocalStorageSync<T extends HasId> {               │   │
│  │    fetch(id: number): Promise<AxiosResponse> {                 │   │
│  │      const data = localStorage.getItem(`id-${id}`);            │   │
│  │      return Promise.resolve({ data: JSON.parse(data) });       │   │
│  │    }                                                            │   │
│  │    save(data: T): Promise<AxiosResponse> {                     │   │
│  │      localStorage.setItem(`id-${data.id}`, JSON.stringify(data));│   │
│  │      return Promise.resolve({ data: 'saved' });                │   │
│  │    }                                                            │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Rename Sync → ApiSync

Instruktur mulai dengan me-rename class `Sync` menjadi `ApiSync` agar nama lebih deskriptif.

**Sebelum:**
```typescript
// Sync.ts
export class Sync<T extends HasId> {
  constructor(private rootUrl: string) {}

  fetch(id: number): Promise<AxiosResponse> {
    return axios.get(`${this.rootUrl}/${id}`);
  }

  save(data: T): Promise<AxiosResponse> {
    return axios.post(`${this.rootUrl}`, data);
  }
}
```

**Sesudah:**
```typescript
// ApiSync.ts
export class ApiSync<T extends HasId> {  // ⭐ Nama lebih jelas!
  constructor(private rootUrl: string) {}

  fetch(id: number): Promise<AxiosResponse> {
    return axios.get(`${this.rootUrl}/${id}`);
  }

  save(data: T): Promise<AxiosResponse> {
    return axios.post(`${this.rootUrl}`, data);
  }
}
```

**Alasan rename:**
- Nama `Sync` terlalu umum
- `ApiSync` jelas menunjukkan ini sync ke API eksternal
- Memudahkan jika nanti ada `LocalStorageSync`, `DatabaseSync`, dll

### Langkah 2: Import Dependencies di User

Instruktur menambahkan imports di file `User.ts`:

```typescript
// models/User.ts
import { Model } from './Model';
import { Attributes } from './Attributes';
import { Eventing } from './Eventing';
import { ApiSync } from './ApiSync';  // ⭐ Perhatikan nama baru
```

### Langkah 3: Membuat Static Method buildUser

Instruktur membuat static method `buildUser` di class `User`:

```typescript
export class User extends Model<UserProps> {
  static buildUser(attrs: UserProps): User {
    return new User(
      new Attributes<UserProps>(attrs),
      new Eventing(),
      new ApiSync<UserProps>(rootUrl)  // ⭐ rootUrl akan didefinisikan
    );
  }
}
```

**Penjelasan:**

1. **`static` keyword**
   - Method ini dipanggil dari class, bukan instance
   - Tidak perlu `new User()` untuk memanggilnya
   - Dipanggil dengan `User.buildUser()` bukan `user.buildUser()`

2. **Parameter `attrs: UserProps`**
   - Menerima data awal untuk user
   - Bisa `{ name: 'John', age: 30 }` atau `{ id: 1, name: 'Jane', age: 25 }`

3. **Return type `: User`**
   - Method mengembalikan instance `User` yang sudah terkonfigurasi

4. **`new Attributes<UserProps>(attrs)`**
   - Membuat instance `Attributes` dengan data awal
   - Generic type `<UserProps>` memastikan type safety

5. **`new Eventing()`**
   - Membuat instance `Eventing` untuk event handling
   - Tidak butuh parameter

6. **`new ApiSync<UserProps>(rootUrl)`**
   - Membuat instance `ApiSync` untuk sync ke API
   - Generic type `<UserProps>` untuk type safety
   - `rootUrl` adalah base URL untuk API endpoints

### Langkah 4: Menentukan rootUrl

Instruktur tidak menunjukkan definisi `rootUrl` di video ini, tapi berdasarkan konteks, ini bisa berupa:

**Opsi 1: Hardcoded string**
```typescript
static buildUser(attrs: UserProps): User {
  const rootUrl = 'http://localhost:3000/users';
  return new User(
    new Attributes<UserProps>(attrs),
    new Eventing(),
    new ApiSync<UserProps>(rootUrl)
  );
}
```

**Opsi 2: Parameter tambahan**
```typescript
static buildUser(attrs: UserProps, rootUrl: string): User {
  return new User(
    new Attributes<UserProps>(attrs),
    new Eventing(),
    new ApiSync<UserProps>(rootUrl)
  );
}
```

**Opsi 3: Property static**
```typescript
export class User extends Model<UserProps> {
  private static rootUrl = 'http://localhost:3000/users';

  static buildUser(attrs: UserProps): User {
    return new User(
      new Attributes<UserProps>(attrs),
      new Eventing(),
      new ApiSync<UserProps>(User.rootUrl)
    );
  }
}
```

### Langkah 5: Menggunakan buildUser Method

Setelah method dibuat, penggunaan jauh lebih sederhana:

**Sebelum (Manual):**
```typescript
const user = new User(
  new Attributes<UserProps>({ name: 'John', age: 30 }),
  new Eventing(),
  new ApiSync<UserProps>('http://localhost:3000/users')
);
```

**Sesudah (Factory Method):**
```typescript
const user = User.buildUser({ name: 'John', age: 30 });
```

**Dokumentasi TypeScript Context7 tentang Static Methods:**
```typescript
// Contoh dari TypeScript docs
class Greeter {
  static standardGreeting = "Hello, there";
  greeting: string;

  greet() {
    if (this.greeting) {
      return "Hello, " + this.greeting;
    } else {
      return Greeter.standardGreeting;  // Akses static property
    }
  }
}

let greeter1 = new Greeter();
greeter1.greeting = "John";
console.log(greeter1.greet());  // "Hello, John"
```

### Langkah 6: Menambahkan Custom Methods

Class `User` sekarang bisa fokus pada custom methods saja:

```typescript
export class User extends Model<UserProps> {
  static buildUser(attrs: UserProps): User {
    return new User(
      new Attributes<UserProps>(attrs),
      new Eventing(),
      new ApiSync<UserProps>('http://localhost:3000/users')
    );
  }

  // Custom methods untuk User
  fullName(): string {
    const name = this.get('name');
    const age = this.get('age');
    return `${name} (${age} years old)`;
  }

  isAdult(): boolean {
    return this.get('age') >= 18;
  }
}
```

### Langkah 7: Testing Factory Method

Instruktur menunjukkan penggunaan method (walau di video ini sempat error karena typo):

```typescript
// Membuat instance user
const user = User.buildUser({ name: 'John', age: 30 });

// Menggunakan methods dari Model
user.get('name');  // 'John'
user.get('age');   // 30
user.set({ name: 'Jane', age: 25 });
user.on('change', () => console.log('User changed!'));
user.fetch();  // Fetch from API
user.save();   // Save to API

// Menggunakan custom methods dari User
user.fullName();  // 'Jane (25 years old)'
user.isAdult();   // true
```

**Error di video:**
Instruktur sempat mendapat error "buildUser does not exist" karena:

```typescript
// ❌ TYPO - triple "build"
User.buildbuildUser({ name: 'John', age: 30 });

// ✅ CORRECT
User.buildUser({ name: 'John', age: 30 });
```

## 4. Bedah Kode & Error

### Kode Lengkap User.ts (Setelah Refactor):

```typescript
// models/User.ts
import { Model } from './Model';
import { Attributes } from './Attributes';
import { Eventing } from './Eventing';
import { ApiSync } from './ApiSync';

export interface UserProps {
  id?: number;
  name: string;
  age: number;
}

export class User extends Model<UserProps> {
  static buildUser(attrs: UserProps): User {
    return new User(
      new Attributes<UserProps>(attrs),
      new Eventing(),
      new ApiSync<UserProps>('http://localhost:3000/users')
    );
  }

  // Custom methods
  fullName(): string {
    const name = this.get('name');
    const age = this.get('age');
    return `${name} (${age} years old)`;
  }

  isAdult(): boolean {
    return this.get('age') >= 18;
  }
}
```

### Kode Lengkap ApiSync.ts (Setelah Rename):

```typescript
// models/ApiSync.ts
import axios, { AxiosPromise, AxiosResponse } from 'axios';

export interface HasId {
  id?: number;
}

export class ApiSync<T extends HasId> {
  constructor(private rootUrl: string) {}

  fetch(id: number): AxiosPromise {
    return axios.get(`${this.rootUrl}/${id}`);
  }

  save(data: T): AxiosPromise {
    const id = typeof data.id === 'number' ? data.id : Math.random();
    return axios.post(`${this.rootUrl}/${id}`, data);
  }
}
```

### Error yang Mungkin Terjadi:

**Error 1: Missing Generic Type Parameter**
```typescript
// ❌ ERROR
static buildUser(attrs: UserProps): User {
  return new User(
    new Attributes(attrs),  // Error: Generic type required
    new Eventing(),
    new ApiSync('http://localhost:3000/users')  // Error: Generic type required
  );
}

// ✅ FIX
static buildUser(attrs: UserProps): User {
  return new User(
    new Attributes<UserProps>(attrs),  // Specify generic type
    new Eventing(),
    new ApiSync<UserProps>('http://localhost:3000/users')  // Specify generic type
  );
}
```

**Error 2: Wrong Import Name**
```typescript
// ❌ ERROR (Setelah rename Sync → ApiSync)
import { Sync } from './Sync';

// Error: Module has no exported member 'Sync'

// ✅ FIX
import { ApiSync } from './ApiSync';
```

**Error 3: Typo in Method Name**
```typescript
// ❌ ERROR (Seperti di video)
User.buildbuildUser({ name: 'John', age: 30 });
// Error: buildbuildUser does not exist

// ✅ FIX
User.buildUser({ name: 'John', age: 30 });
```

**Error 4: Undefined rootUrl**
```typescript
// ❌ ERROR
static buildUser(attrs: UserProps): User {
  return new User(
    new Attributes<UserProps>(attrs),
    new Eventing(),
    new ApiSync<UserProps>(rootUrl)  // Error: rootUrl is not defined
  );
}

// ✅ FIX 1: Hardcoded
static buildUser(attrs: UserProps): User {
  const rootUrl = 'http://localhost:3000/users';
  return new User(
    new Attributes<UserProps>(attrs),
    new Eventing(),
    new ApiSync<UserProps>(rootUrl)
  );
}

// ✅ FIX 2: Static property
export class User extends Model<UserProps> {
  private static rootUrl = 'http://localhost:3000/users';

  static buildUser(attrs: UserProps): User {
    return new User(
      new Attributes<UserProps>(attrs),
      new Eventing(),
      new ApiSync<UserProps>(User.rootUrl)
    );
  }
}
```

### Contoh Penggunaan Lengkap:

```typescript
// Membuat user dengan factory method
const user = User.buildUser({ name: 'John', age: 30 });

// Event handling
user.on('change', () => {
  console.log('User data changed!');
  console.log(user.getAll());
});

// Mengubah data
user.set({ name: 'Jane', age: 25 });
// Output: User data changed!
// Output: { id: undefined, name: 'Jane', age: 25 }

// Mengambil data spesifik
console.log(user.get('name'));  // 'Jane'
console.log(user.get('age'));   // 25

// Custom methods
console.log(user.fullName());   // 'Jane (25 years old)'
console.log(user.isAdult());    // true

// Sync operations
user.save();  // POST/PUT ke http://localhost:3000/users
user.fetch(); // GET ke http://localhost:3000/users/:id
```

## Ringkasan

| Konsep | Penjelasan |
|--------|------------|
| **Factory Method** | Static method yang membuat & mengkonfigurasi instance |
| **Static Method** | Method yang dipanggil dari class, bukan instance |
| **Pre-configured** | Instance sudah terkonfigurasi dengan dependencies yang tepat |
| **Less Boilerplate** | Mengurangi kode repetitif saat pembuatan instance |
| **Consistency**** | Semua instance memiliki konfigurasi yang sama |
| **Rename Sync → ApiSync** | Nama lebih deskriptif tentang fungsi class |

**Key Takeaways:**
1. ✅ Factory method pattern menyederhanakan pembuatan instance
2. ✅ Static method `buildUser` meng encapsulate complex initialization logic
3. ✅ Rename `Sync` → `ApiSync` meningkatkan code clarity
4. ✅ Generic type parameters harus di-explicitly specify di factory method
5. ✅ Factory method memastikan consistency di seluruh aplikasi

---

*Video ini menyelesaikan refactor besar untuk membuat web framework yang reusable dengan menggunakan inheritance, generic classes, dan factory method pattern. Selamat! 🎉*
