# Testing Refactor dan Custom Methods

## 1. Inti Pembahasan (TL;DR)

Instruktur menguji refactor yang sudah dilakukan dengan mengganti pembuatan instance `User` dari manual `new User()` menjadi factory method `User.buildUser()`. Testing berhasil - `fetch()` bekerja dengan baik dan event handler ter-trigger dengan benar. Instruktur juga menunjukkan bagaimana **menambahkan custom methods** di class `User` (seperti `isAdminUser()`) yang memanfaatkan methods dari `Model` sambil menambahkan behavior spesifik untuk User. Ini membuktikan bahwa **inheritance approach** berhasil memberikan code reuse tanpa syntax inconsistency.

## 2. Visualisasi Konsep

### Tabel: Testing Sebelum vs Sesudah Refactor

| Aspek | Sebelum Refactor (Manual) | Sesudah Refactor (Factory) |
|-------|-------------------------|----------------------------|
| **Instance Creation** | `new User(...)` dengan 3 dependencies | `User.buildUser({ id: 1 })` |
| **Kode di index.ts** | ~7 baris boilerplate | 1 baris clean |
| **Event Handling** | `user.on('change', fn)` | `user.on('change', fn)` ✅ Sama |
| **Fetch Operations** | `user.fetch()` | `user.fetch()` ✅ Sama |
| **Data Access** | `user.get('name')` | `user.get('name')` ✅ Sama |
| **Custom Methods** | Tidak ada | Bisa tambah `isAdminUser()` ✅ Baru |
| **Syntax Consistency** | Konsisten | Konsisten ✅ Lebih baik |

### Diagram: Testing Flow dan Hasil

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    TESTING REFACTOR FRAMEWORK                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  📝 KODE DI index.ts                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // SEBELUM (Manual - sudah tidak dipakai)                      │   │
│  │  const user = new User(                                        │   │
│  │    new Attributes<UserProps>({ id: 1 }),                       │   │
│  │    new Eventing(),                                             │   │
│  │    new ApiSync<UserProps>('http://localhost:3000/users')        │   │
│  │  );                                                              │   │
│  │                                                                  │   │
│  │  // SESUDAH (Factory Method - yang dipakai sekarang)           │   │
│  │  const user = User.buildUser({ id: 1 });  ⭐ Lebih simpel!      │   │
│  │                                                                  │   │
│  │  // Setup event listener                                        │   │
│  │  user.on('change', () => {                                     │   │
│  │    console.log('User changed:', user.getAll());                │   │
│  │  });                                                             │   │
│  │                                                                  │   │
│  │  // Fetch data dari API                                         │   │
│  │  user.fetch();  ⭐ Trigger HTTP request                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🔁 ALUR EKSEKUSI PROGRAM                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. User.buildUser({ id: 1 })                                  │   │
│  │     → Membuat instance User dengan Attributes, Eventing, ApiSync│   │
│  │                                                                  │   │
│  │  2. user.on('change', callback)                                │   │
│  │     → Meregister event listener ke Eventing system              │   │
│  │                                                                  │   │
│  │  3. user.fetch()                                                │   │
│  │     → Memanggil ApiSync.fetch(1)                               │   │
│  │     → HTTP GET ke http://localhost:3000/users/1                 │   │
│  │     → JSON Server mengembalikan:                                │   │
│  │       { "id": 1, "name": "newer name", "age": 0 }              │   │
│  │                                                                  │   │
│  │  4. Data diterima, Attributes di-update                         │   │
│  │     → attributes.set(data)                                     │   │
│  │     → events.trigger('change') di-panggil                      │   │
│  │                                                                  │   │
│  │  5. Event handler ter-trigger!                                  │   │
│  │     → Console log ditampilkan                                  │   │
│  │     → User changed: { id: 1, name: "newer name", age: 0 }      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ✅ HASIL DI BROWSER CONSOLE                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  User changed: {                                                │   │
│  │    id: 1,                                                       │   │
│  │    name: "newer name",  ⭐ Data dari JSON Server                │   │
│  │    age: 0                                                       │   │
│  │  }                                                               │   │
│  │                                                                  │   │
│  │  // Bisa expand object untuk inspect:                           │   │
│  │  ▼ attributes                                                    │   │
│  │    ▼ data                                                        │   │
│  │      - id: 1                                                     │   │
│  │      - name: "newer name"                                       │   │
│  │      - age: 0                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ✅ KESIMPULAN TESTING:                                                 │
│  • Factory method bekerja dengan sempurna                              │
│  • Event system berfungsi baik                                         │
│  • Fetch data dari API berhasil                                        │
│  • Data attributes ter-update dengan benar                             │
│  • Semua methods dari Model accessible                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: Custom Methods dengan Inheritance

```
┌─────────────────────────────────────────────────────────────────────────┐
│              CUSTOM METHODS DENGAN INHERITANCE                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  📦 BASE CLASS: Model<T> (Reusable Logic)                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  constructor(                                                  │   │
│  │    private attributes: ModelAttributes<T>,                     │   │
│  │    private events: Events,                                     │   │
│  │    private sync: Sync<T>                                       │   │
│  │  )                                                              │   │
│  │                                                                  │   │
│  │  // Methods yang diwarisi oleh semua derived classes            │   │
│  │  get<K extends keyof T>(key: K): T[K]                           │   │
│  │  set(value: T): void                                            │   │
│  │  getAll(): T                                                    │   │
│  │  on(eventName: string, callback: Callback): void                │   │
│  │  trigger(eventName: string): void                               │   │
│  │  fetch(): void                                                   │   │
│  │  save(): void                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                           ▲                                              │
│                           │ extends                                      │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  🧑‍💼 DERIVED CLASS: User (Inherits + Custom Behavior)          │  │
│  │  ┌────────────────────────────────────────────────────────────┐ │  │
│  │  │ // Constructor tidak perlu - otomatis gunakan Model       │ │  │
│  │  │                                                            │ │  │
│  │  │ // Factory method untuk mudah membuat instance            │ │  │
│  │  │ static buildUser(attrs: UserProps): User {                │ │  │
│  │  │   return new User(                                        │ │  │
│  │  │     new Attributes<UserProps>(attrs),                     │ │  │
│  │  │     new Eventing(),                                       │ │  │
│  │  │     new ApiSync<UserProps>('http://localhost:3000/users')  │ │  │
│  │  │   );                                                      │ │  │
│  │  │ }                                                         │ │  │
│  │  │                                                           │ │  │
│  │  │ // ⭐ CUSTOM METHODS - spesifik untuk User                │ │  │
│  │  │ isAdminUser(): boolean {                                  │ │  │
│  │  │   // Menggunakan get() dari Model                        │ │  │
│  │  │   return this.get('id') === 1;                            │ │  │
│  │  │ }                                                         │ │  │
│  │  │                                                           │ │  │
│  │  │ fullName(): string {                                      │ │  │
│  │  │   // Menggunakan get() dari Model                        │ │  │
│  │  │   const name = this.get('name');                          │ │  │
│  │  │   const age = this.get('age');                            │ │  │
│  │  │   return `${name} (${age} years old)`;                    │ │  │
│  │  │ }                                                         │ │  │
│  │  │                                                           │ │  │
│  │  │ isAdult(): boolean {                                      │ │  │
│  │  │   // Menggunakan get() dari Model                        │ │  │
│  │  │   return this.get('age') >= 18;                           │ │  │
│  │  │ }                                                         │ │  │
│  │  └────────────────────────────────────────────────────────────┘ │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  💡 PENGGUNAAN:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  const user = User.buildUser({ id: 1, name: 'John', age: 30 });│   │
│  │                                                                  │   │
│  │  // Methods dari Model (inherited)                              │   │
│  │  user.get('name')     // 'John'                                │   │
│  │  user.set({ age: 31 })                                          │   │
│  │  user.on('change', fn)                                          │   │
│  │  user.fetch()                                                   │   │
│  │  user.save()                                                    │   │
│  │                                                                  │   │
│  │  // Custom methods dari User                                   │   │
│  │  user.isAdminUser()   // true (karena id === 1)                │   │
│  │  user.fullName()      // 'John (30 years old)'                 │   │
│  │  user.isAdult()       // true                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Visualisasi: Factory Method Variants

```
┌─────────────────────────────────────────────────────────────────────────┐
│              FLEXIBILITAS FACTORY METHODS                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  💡 IDE: Bisa buat beberapa factory methods dengan konfigurasi berbeda  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  class User extends Model<UserProps> {                          │   │
│  │                                                                  │   │
│  │    // Factory Method 1: API Sync (default)                      │   │
│  │    static buildUser(attrs: UserProps): User {                   │   │
│  │      return new User(                                           │   │
│  │        new Attributes<UserProps>(attrs),                        │   │
│  │        new Eventing(),                                          │   │
│  │        new ApiSync<UserProps>('http://localhost:3000/users')    │   │
│  │      );                                                          │   │
│  │    }                                                             │   │
│  │                                                                  │   │
│  │    // Factory Method 2: Local Storage Sync                      │   │
│  │    static buildLocalUser(attrs: UserProps): User {              │   │
│  │      return new User(                                           │   │
│  │        new Attributes<UserProps>(attrs),                        │   │
│  │        new Eventing(),                                          │   │
│  │        new LocalStorageSync<UserProps>()  ⭐ Beda sync!         │   │
│  │      );                                                          │   │
│  │    }                                                             │   │
│  │                                                                  │   │
│  │    // Factory Method 3: Test Sync (mock)                        │   │
│  │    static buildTestUser(attrs: UserProps): User {               │   │
│  │      return new User(                                           │   │
│  │        new Attributes<UserProps>(attrs),                        │   │
│  │        new Eventing(),                                          │   │
│  │        new MockSync<UserProps>()  ⭐ Mock untuk testing        │   │
│  │      );                                                          │   │
│  │    }                                                             │   │
│  │  }                                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  📝 PENGGUNAAN:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // User dengan API Sync                                        │   │
│  │  const apiUser = User.buildUser({ name: 'John', age: 30 });    │   │
│  │  apiUser.save();  // POST ke API                                 │   │
│  │                                                                  │   │
│  │  // User dengan Local Storage Sync                              │   │
│  │  const localUser = User.buildLocalUser({ name: 'Jane', age: 25 });│   │
│  │  localUser.save();  // Save ke localStorage                      │   │
│  │                                                                  │   │
│  │  // User dengan Mock Sync (untuk testing)                       │   │
│  │  const testUser = User.buildTestUser({ name: 'Bob', age: 40 }); │   │
│  │  testUser.save();  // Mock call, tidak ada HTTP request         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KEUNTUNGAN:                                                             │
│  • Satu class User bisa punya berbagai "flavors"                       │
│  • Bisa pilih sync implementation berdasarkan use case                  │
│  • Sangat berguna untuk testing (mock sync)                             │
│  • Semua methods dari Model tetap available                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Fix Typo di Static Method

Instruktur menunjukkan typo yang dibuat di video sebelumnya:

**Sebelum (Salah):**
```typescript
class User extends Model<UserProps> {
  static buildbuildUser(attrs: UserProps): User {  // ❌ Typo!
    // ...
  }
}
```

**Sesudah (Benar):**
```typescript
class User extends Model<UserProps> {
  static buildUser(attrs: UserProps): User {  // ✅ Correct!
    // ...
  }
}
```

### Langkah 2: Update index.ts untuk Testing

Instruktur mengupdate kode di `index.ts` untuk menggunakan factory method:

```typescript
// index.ts
// SEBELUM (manual - sudah tidak dipakai)
// const user = new User(
//   new Attributes<UserProps>({ id: 1 }),
//   new Eventing(),
//   new ApiSync<UserProps>('http://localhost:3000/users')
// );

// SESUDAH (factory method)
const user = User.buildUser({ id: 1 });

// Setup event listener
user.on('change', () => {
  console.log('User changed:', user.getAll());
});

// Fetch data dari API
user.fetch();
```

### Langkah 3: Testing di Browser

Setelah save dan refresh browser, instruktur memeriksa console:

**Hasil yang Diharapkan:**
```javascript
// Console output:
User changed: {
  id: 1,
  name: "newer name",
  age: 0
}
```

**Verifikasi:**
- ✅ `id: 1` - ID yang diminta
- ✅ `name: "newer name"` - Data dari db.json
- ✅ `age: 0` - Data dari db.json

**Instruktur meng-expand object untuk memastikan:**
```
▼ attributes
  ▼ data
    - id: 1
    - name: "newer name"
    - age: 0
```

**Kesimpulan Testing:**
- Factory method bekerja dengan sempurna
- Event system berfungsi baik
- Fetch data berhasil
- Data attributes ter-update dengan benar

### Langkah 4: Refactor Pattern yang Digunakan

Instruktur menjelaskan bahwa refactor ini menggunakan pattern yang sudah sering dilihat:

**Pattern: Composition melalui Static Method**

```typescript
// Tidak mau menulis ini setiap kali:
const user = new User(
  new Attributes<UserProps>({ name: 'John' }),
  new Eventing(),
  new ApiSync<UserProps>('http://localhost:3000/users')
);

// Lebih baik buat satu factory method:
const user = User.buildUser({ name: 'John' });
```

**Instruktur menggunakan istilah "sub-modules":**
- `Attributes` adalah sub-module
- `Eventing` adalah sub-module
- `ApiSync` adalah sub-module
- Bukan "subclasses" (istilah yang salah untuk composition)

### Langkah 5: Fleksibilitas Factory Methods

Instruktur menunjukkan bahwa kita bisa membuat beberapa factory methods:

**Contoh 1: buildUser (API Sync)**
```typescript
static buildUser(attrs: UserProps): User {
  return new User(
    new Attributes<UserProps>(attrs),
    new Eventing(),
    new ApiSync<UserProps>('http://localhost:3000/users')
  );
}
```

**Contoh 2: buildLocalUser (LocalStorage Sync)**
```typescript
static buildLocalUser(attrs: UserProps): User {
  return new User(
    new Attributes<UserProps>(attrs),
    new Eventing(),
    new LocalStorageSync<UserProps>()  // Beda implementation!
  );
}
```

**Keuntungan:**
- Bisa membuat user dengan berbagai sync implementations
- Sangat berguna untuk testing (mock sync)
- Tidak perlu mengubah class `User` atau `Model`
- Cukup tambahkan factory method baru

### Langkah 6: Menambahkan Custom Methods

Instruktur menunjukkan bagaimana mudahnya menambahkan custom behavior:

**Contoh Method: isAdminUser()**
```typescript
class User extends Model<UserProps> {
  static buildUser(attrs: UserProps): User {
    return new User(
      new Attributes<UserProps>(attrs),
      new Eventing(),
      new ApiSync<UserProps>('http://localhost:3000/users')
    );
  }

  // ⭐ Custom method untuk User
  isAdminUser(): boolean {
    // Menggunakan get() dari Model
    return this.get('id') === 1;
  }
}
```

**Penjelasan:**
- Method ini menggunakan `this.get('id')` dari class `Model`
- Return `true` jika ID sama dengan 1
- Logic: User dengan ID 1 adalah admin (first user)

**Dokumentasi TypeScript Context7 tentang Inheritance:**
```typescript
// Contoh dari TypeScript docs
class Animal {
  move(distanceInMeters: number = 0) {
    console.log(`Animal moved ${distanceInMeters}m.`);
  }
}

class Dog extends Animal {
  bark() {
    console.log("Woof! Woof!");
  }
}

const dog = new Dog();
dog.bark();  // Method dari Dog
dog.move(10);  // Method dari Animal (inherited)
```

### Langkah 7: Menggunakan Custom Methods

Di `index.ts`, kita bisa menggunakan custom method:

```typescript
const user = User.buildUser({ id: 1, name: 'John', age: 30 });

// Menggunakan custom method
if (user.isAdminUser()) {
  console.log('This is an admin user!');
} else {
  console.log('Regular user');
}

// Output: This is an admin user! (karena id === 1)
```

**Contoh Custom Methods Lain:**

```typescript
class User extends Model<UserProps> {
  // ... buildUser method ...

  isAdminUser(): boolean {
    return this.get('id') === 1;
  }

  fullName(): string {
    const name = this.get('name');
    const age = this.get('age');
    return `${name} (${age} years old)`;
  }

  isAdult(): boolean {
    return this.get('age') >= 18;
  }

  canVote(): boolean {
    return this.isAdult() && this.isAdminUser();
  }

  getInitials(): string {
    const name = this.get('name');
    return name.split(' ')
      .map(n => n[0])
      .join('.')
      .toUpperCase();
  }
}
```

### Langkah 8: Data Layer yang Solid

Instruktur menyimpulkan bahwa refactor ini menghasilkan **data layer yang sangat solid** untuk framework:

**Keuntungan:**
1. ✅ **Reusable**: Semua methods di `Model` bisa digunakan oleh model lain
2. ✅ **Type-Safe**: Generic types dengan constraints memastikan safety
3. ✅ **Flexible**: Bisa swap sync implementations dengan mudah
4. ✅ **Extensible**: Mudah menambahkan custom methods per model
5. ✅ **Clean**: Factory methods mengurangi boilerplate
6. ✅ **Testable**: Bisa membuat mock implementations untuk testing

**Apa yang Selanjutnya?**
Instruktur menyebut "next phase of our framework" - kemungkinan masuk ke View layer atau user interface.

## 4. Bedah Kode & Error

### Kode Lengkap index.ts (Setelah Testing):

```typescript
// index.ts
import { User } from './models/User';
import { UserProps } from './models/User';

// Membuat instance user dengan factory method
const user = User.buildUser({ id: 1 });

// Setup event listener
user.on('change', () => {
  console.log('User changed:', user.getAll());
});

// Fetch data dari server
user.fetch();

// Contoh penggunaan custom methods
console.log('Is admin?', user.isAdminUser());  // true
console.log('Full name:', user.fullName());    // 'newer name (0 years old)'
```

### Kode Lengkap User.ts (Setelah Custom Methods):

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

  // Custom methods untuk User
  isAdminUser(): boolean {
    return this.get('id') === 1;
  }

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

### Error yang Mungkin Terjadi:

**Error 1: Typo di Method Name**
```typescript
// ❌ ERROR (seperti di video)
User.buildbuildUser({ id: 1 });
// Error: buildbuildUser does not exist on type 'typeof User'

// ✅ FIX
User.buildUser({ id: 1 });
```

**Error 2: get() Return Type Bisa Undefined**
```typescript
// ⚠️ POTENTIAL ISSUE
isAdminUser(): boolean {
  return this.get('id') === 1;  // get('id') bisa number | undefined
}

// Lebih aman:
isAdminUser(): boolean {
  const id = this.get('id');
  return id !== undefined && id === 1;
}

// Atau gunakan non-null assertion (hanya jika yakin):
isAdminUser(): boolean {
  return this.get('id') === 1;
}
```

**Error 3: Event Handler Tidak Ter-trigger**
```typescript
// ❌ WRONG - fetch SEBELUM on()
user.fetch();
user.on('change', () => console.log('Changed!'));

// ✅ CORRECT - on() SEBELUM fetch()
user.on('change', () => console.log('Changed!'));
user.fetch();
```

**Error 4: Async Issue di Testing**
```typescript
// ⚠️ MUNGKIN TIDAK melihat data di console jika langsung di-cek
user.fetch();
console.log(user.getAll());  // Mungkin masih data lama (async belum selesai)

// ✅ Gunakan event handler
user.on('change', () => {
  console.log(user.getAll());  // Data sudah ter-update
});
user.fetch();
```

### Contoh Penggunaan Lengkap:

```typescript
// index.ts
import { User } from './models/User';

// Membuat user
const user = User.buildUser({ id: 1 });

// Setup multiple event handlers
user.on('change', () => {
  console.log('Data changed!');
  console.log('Name:', user.get('name'));
  console.log('Age:', user.get('age'));
  console.log('Is Admin:', user.isAdminUser());
  console.log('Is Adult:', user.isAdult());
  console.log('Full Name:', user.fullName());
});

user.on('save', () => {
  console.log('Data saved to server!');
});

// Fetch data
user.fetch();

// Setelah fetch, bisa update data
setTimeout(() => {
  user.set({ name: 'Updated Name', age: 25 });
}, 2000);

// Save updated data
setTimeout(() => {
  user.save();
}, 4000);
```

## Ringkasan

| Konsep | Penjelasan |
|--------|------------|
| **Testing Refactor** | Menguji apakah factory method dan inheritance bekerja dengan benar |
| **Event System** | `on('change')` listener ter-trigger ketika data fetch selesai |
| **Custom Methods** | Menambahkan behavior spesifik di derived class (User) |
| **Inheritance Benefits** | Reusable methods dari Model + custom behavior di User |
| **Factory Method Flexibility** | Bisa buat multiple factory methods dengan config berbeda |
| **Data Layer** | Foundation yang solid untuk membangun aplikasi |

**Key Takeaways:**
1. ✅ Factory method `buildUser()` bekerja sempurna
2. ✅ Semua methods dari Model accessible di User
3. ✅ Custom methods bisa menggunakan inherited methods
4. ✅ Event system berfungsi dengan baik
5. ✅ Bisa membuat multiple factory methods untuk use cases berbeda
6. ✅ Framework sekarang punya data layer yang solid dan extensible

---

*Video ini menyelesaikan fase data layer dan membuka jalan untuk fase berikutnya dalam pembangunan framework. 🎉*
