# Implementasi Model Constructor dan Inheritance

## 1. Inti Pembahasan (TL;DR)

Instruktur melanjutkan refactor dengan membuat **constructor di class `Model`** yang menerima tiga parameter (attributes, events, sync) sebagai **private properties** menggunakan TypeScript parameter properties. Class `Model` dibuat menjadi **generic dengan constraint `T extends HasId`** untuk memastikan setiap model punya property `id`. Semua methods dari `User` dipindahkan ke `Model`, dan kemudian `User` diubah untuk **extends Model** dengan menentukan generic type `UserProps`. Video ini diakhiri dengan rencana membuat **static method** untuk memudahkan pembuatan instance `User`.

## 2. Visualisasi Konsep

### Tabel: Transformasi dari User ke Model

| Aspek | Sebelum (User Class) | Sesudah (Model + User) |
|-------|---------------------|------------------------|
| **Generic Type** | Tidak ada (hardcoded UserProps) | `Model<T extends HasId>` |
| **Constructor** | Manual initialization | Parameter properties (private) |
| **Code Reuse** | Tidak reusable | Semua methods di Model |
| **Inheritance** | Tidak ada | `User extends Model<UserProps>` |
| **Type Safety** | UserProps hardcoded | Generic dengan `HasId` constraint |

### Diagram: Parameter Properties & Constructor Pattern

```
┌─────────────────────────────────────────────────────────────────────────┐
│           PARAMETER PROPERTIES CONSTRUCTOR PATTERN                       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ❌ CARA LAMA (Manual):                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  class User {                                                   │   │
│  │    private attributes: ModelAttributes<UserProps>;              │   │
│  │    private events: Events;                                      │   │
│  │    private sync: Sync<UserProps>;                               │   │
│  │                                                                  │   │
│  │    constructor(                                                  │   │
│  │      attributes: ModelAttributes<UserProps>,                     │   │
│  │      events: Events,                                             │   │
│  │      sync: Sync<UserProps>                                      │   │
│  │    ) {                                                           │   │
│  │      this.attributes = attributes;  // Manual assignment 🤮     │   │
│  │      this.events = events;            // Manual assignment 🤮     │   │
│  │      this.sync = sync;                // Manual assignment 🤮     │   │
│  │    }                                                             │   │
│  │  }                                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ✅ CARA BARU (Parameter Properties):                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  class Model<T extends HasId> {                                 │   │
│  │    constructor(                                                 │   │
│  │      private attributes: ModelAttributes<T>,  ⭐ Auto-created!   │   │
│  │      private events: Events,                    ⭐ Auto-created!  │   │
│  │      private sync: Sync<T>                      ⭐ Auto-created! │   │
│  │    ) { /* No body needed! */ }                                  │   │
│  │  }                                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Keuntungan:                                                             │
│  • Lebih sedikit kode (less boilerplate)                                │
│  • Properties otomatis created & assigned                               │
│  • Lebih mudah dibaca                                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: Inheritance Structure & Generic Type Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│              INHERITANCE STRUCTURE & GENERIC TYPE FLOW                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  📦 Base Class: Model<T extends HasId>                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Generic type T akan digunakan di seluruh class                  │   │
│  │                                                                  │   │
│  │  constructor(                                                    │   │
│  │    private attributes: ModelAttributes<T>,                      │   │
│  │    private events: Events,                                      │   │
│  │    private sync: Sync<T>                                        │   │
│  │  )                                                               │   │
│  │                                                                  │   │
│  │  // Methods yang menggunakan T:                                  │   │
│  │  set(value: T): void { ... }                                    │   │
│  │  getAll(): T { ... }                                            │   │
│  │  get<K extends keyof T>(key: K): T[K] { ... }                   │   │
│  │  save(): Promise { ... }  // Menggunakan T                     │   │
│  │  fetch(): void { ... }    // Menggunakan HasId.id              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                           ▲                                              │
│                           │ extends                                      │
│              ┌────────────┴─────────────┐                               │
│              │                          │                               │
│  🧑‍💼 Derived: User               📝 Derived: BlogPost                │
│  ┌──────────────────────────┐  ┌──────────────────────────┐           │
│  │ extends Model<UserProps> │  │ extends Model<PostProps> │           │
│  │                          │  │                          │           │
│  │ T = UserProps {          │  │ T = PostProps {          │           │
│  │   id?: number;           │  │   id?: number;           │           │
│  │   name: string;          │  │   title: string;         │           │
│  │   age: number;           │  │   content: string;       │           │
│  │ }                        │  │   published: boolean;    │           │
│  │                          │  │ }                        │           │
│  │ // Custom methods        │  │ // Custom methods        │           │
│  │ fullName(): string {     │  │ excerpt(): string {      │           │
│  │   const name =           │  │   const content =        │           │
│  │     this.get('name');    │  │     this.get('content'); │           │
│  │   const age =            │  │   return content         │           │
│  │     this.get('age');     │  │     .substring(0, 100);  │           │
│  │   return `${name}`;      │  │ }                        │           │
│  │ }                        │  │                          │           │
│  └──────────────────────────┘  └──────────────────────────┘           │
│                                                                         │
│  🔑 Generic Type Substitution:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Di Model: get<K extends keyof T>(key: K): T[K]                 │   │
│  │                                                                  │   │
│  │  Di User (T = UserProps):                                        │   │
│  │  get<K extends keyof UserProps>(key: K): UserProps[K]           │   │
│  │                                                                  │   │
│  │  Contoh pemanggilan:                                              │   │
│  │  user.get('name')  // K = 'name', return = string               │   │
│  │  user.get('age')   // K = 'age', return = number                │   │
│  │  user.get('id')    // K = 'id', return = number | undefined     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Visualisasi: HasId Constraint

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    HASID CONSTRAINT FOR GENERIC T                       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ❌ TANPA CONSTRAINT - ERROR:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  class Model<T> {                                              │   │
│  │    fetch(): void {                                             │   │
│  │      // Error! TypeScript tidak tahu T punya 'id'              │   │
│  │      this.sync.fetch(this.get('id'));  ❌                      │   │
│  │    }                                                            │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ✅ DENGAN HASID CONSTRAINT:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  interface HasId {                                              │   │
│  │    id?: number;  // Optional ID property                        │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  class Model<T extends HasId> {  ⭐ CONSTRAINT                  │   │
│  │    fetch(): void {                                             │   │
│  │      // OK! TypeScript tahu T pasti punya 'id'                  │   │
│  │      this.sync.fetch(this.get('id'));  ✅                      │   │
│  │    }                                                            │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Kenapa id?: number (optional)?                                         │
│  • User baru belum punya ID sebelum disimpan ke server                 │
│  • Setelah save, server akan mengembalikan object dengan ID            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Membuat Constructor dengan Parameter Properties

Instruktur membuat constructor di class `Model` menggunakan **parameter properties** - fitur TypeScript yang menggabungkan declaration dan assignment.

```typescript
// models/model.ts
export class Model<T extends HasId> {
  constructor(
    private attributes: ModelAttributes<T>,
    private events: Events,
    private sync: Sync<T>
  ) {
    // No body needed! Properties otomatis created
  }
}
```

**Dokumentasi TypeScript Context7 tentang Parameter Properties:**
```typescript
// Contoh dari TypeScript docs
class Params {
  constructor(
    public readonly x: number,
    protected y: number,
    private z: number
  ) {
    // No body necessary - properties otomatis dibuat
  }
}
```

**Keuntungan:**
- ✅ Tidak perlu deklarasi properties terpisah
- ✅ Tidak perlu manual assignment di constructor body
- ✅ Lebih sedikit kode (less boilerplate)

### Langkah 2: Membuat Model menjadi Generic

Class `Model` dibuat generic dengan type parameter `T` yang merepresentasikan struktur data model.

```typescript
export class Model<T extends HasId> {
  // T akan digunakan di seluruh class
  constructor(
    private attributes: ModelAttributes<T>,  // Menggunakan T
    private events: Events,
    private sync: Sync<T>                    // Menggunakan T
  ) {}
}
```

**Penjelasan:**
- `T` = Type parameter untuk struktur data (misal: UserProps, PostProps)
- `ModelAttributes<T>` = Interface butuh tahu struktur data
- `Sync<T>` = Interface butuh tahu struktur data untuk save method

### Langkah 3: Menambahkan HasId Constraint

Instruktur menambahkan constraint `T extends HasId` untuk memastikan setiap model punya property `id`.

```typescript
// Interface HasId
interface HasId {
  id?: number;  // Optional karena user baru belum punya ID
}

// Class Model dengan constraint
export class Model<T extends HasId> {
  // ...
}
```

**Mengapa constraint diperlukan?**

Di method `fetch()`, kita mengakses `id`:
```typescript
fetch(): void {
  this.sync.fetch(this.get('id'));  // Butuh id property!
}
```

Tanpa constraint, TypeScript error:
```
Error: Argument of type 'K' is not assignable to parameter of type 'keyof T'.
TypeScript tidak tahu bahwa T punya property 'id'
```

Dengan constraint `T extends HasId`, TypeScript tahu `T` pasti punya `id`.

### Langkah 4: Memindahkan Methods dari User ke Model

Instruktur memindahkan semua methods dari `User` ke `Model`:

```typescript
export class Model<T extends HasId> {
  constructor(
    private attributes: ModelAttributes<T>,
    private events: Events,
    private sync: Sync<T>
  ) {}

  // Delegation methods untuk attributes
  set(value: T): void {
    this.attributes.set(value);
    this.events.trigger('change');
  }

  getAll(): T {
    return this.attributes.getAll();
  }

  get<K extends keyof T>(key: K): T[K] {
    return this.attributes.get(key);
  }

  // Delegation methods untuk events
  on(eventName: string, callback: Callback): void {
    this.events.on(eventName, callback);
  }

  trigger(eventName: string): void {
    this.events.trigger(eventName);
  }

  // Delegation methods untuk sync
  fetch(): void {
    this.sync.fetch(this.get('id'));
  }

  save(): void {
    this.sync.save(this.getAll());
  }
}
```

**Penggantian UserProps → T:**

Semua referensi ke `UserProps` diganti dengan `T`:
- `set(value: UserProps)` → `set(value: T)`
- `getAll(): UserProps` → `getAll(): T`
- `get<K extends keyof UserProps>` → `get<K extends keyof T>`
- `Sync<UserProps>` → `Sync<T>`

### Langkah 5: Import AxiosResponse

Instruktur menambahkan import untuk `AxiosResponse`:
```typescript
import { AxiosResponse } from 'axios';
```

### Langkah 6: Mengubah User untuk Extend Model

Setelah `Model` selesai, instruktur merefactor `User`:

**SEBELUM (User class dengan semua kode):**
```typescript
export class User {
  constructor(
    private attributes: Attributes<UserProps>,
    private events: Eventing,
    private sync: Sync<UserProps>
  ) {}

  on(eventName: string, callback: Callback): void { /* ... */ }
  trigger(eventName: string): void { /* ... */ }
  get<K extends keyof UserProps>(key: K): UserProps[K] { /* ... */ }
  set(value: UserProps): void { /* ... */ }
  fetch(): void { /* ... */ }
  save(): void { /* ... */ }
}
```

**SESUDAH (User extends Model):**
```typescript
import { Model } from './Model';

export class User extends Model<UserProps> {
  // Hanya custom methods untuk User!
  fullName(): string {
    const name = this.get('name');
    const age = this.get('age');
    return `${name} (${age} years old)`;
  }
}
```

**Penjelasan Generic Type Specification:**

`extends Model<UserProps>` berarti:
- `T` di `Model` akan diganti dengan `UserProps`
- Semua methods di `Model` akan bekerja dengan `UserProps`
- `get<K extends keyof UserProps>` - hanya bisa akses keys dari UserProps
- `set(value: UserProps)` - hanya bisa set dengan UserProps structure

### Langkah 7: Rencana Static Method untuk User Creation

Instruktur menyebut masalah berikutnya:

**Masalah:**
Setiap kali kita buat `User`, harus pass semua dependencies:
```typescript
const user = new User(
  new Attributes<UserProps>({ name: 'John', age: 30 }),
  new Eventing(),
  new Sync<UserProps>('http://api.example.com/users')
);
// Terlalu verbose! 😫
```

**Solusi Rencana:**
Static method di `User` untuk pre-configured instance:
```typescript
export class User extends Model<UserProps> {
  static buildUser(attributes: UserProps): User {
    return new User(
      new Attributes<UserProps>(attributes),
      new Eventing(),
      new Sync<UserProps>('http://api.example.com/users')
    );
  }
}

// Penggunaan jauh lebih sederhana:
const user = User.buildUser({ name: 'John', age: 30 });  // ✅
```

Ini akan diimplementasikan di video berikutnya.

## 4. Bedah Kode & Error

### Kode Lengkap models/Model.ts:

```typescript
// models/Model.ts
import { AxiosResponse } from 'axios';

// Type alias untuk callback
type Callback = () => void;

// Interface HasId untuk constraint
interface HasId {
  id?: number;
}

// Interfaces dari video sebelumnya
export interface Events {
  on(eventName: string, callback: Callback): void;
  trigger(eventName: string): void;
}

export interface ModelAttributes<T> {
  set(value: T): void;
  getAll(): T;
  get<K extends keyof T>(key: K): T[K];
}

export interface Sync<T> {
  fetch(id: number): Promise<AxiosResponse>;
  save(data: T): Promise<AxiosResponse>;
}

// Model class dengan constructor
export class Model<T extends HasId> {
  constructor(
    private attributes: ModelAttributes<T>,
    private events: Events,
    private sync: Sync<T>
  ) {}

  // Delegation methods
  set(value: T): void {
    this.attributes.set(value);
    this.events.trigger('change');
  }

  getAll(): T {
    return this.attributes.getAll();
  }

  get<K extends keyof T>(key: K): T[K] {
    return this.attributes.get(key);
  }

  on(eventName: string, callback: Callback): void {
    this.events.on(eventName, callback);
  }

  trigger(eventName: string): void {
    this.events.trigger(eventName);
  }

  fetch(): void {
    this.sync.fetch(this.get('id'));
  }

  save(): void {
    this.sync.save(this.getAll());
  }
}
```

### Kode Lengkap User.ts (Setelah Refactor):

```typescript
// models/User.ts
import { Model } from './Model';

// Interface UserProps
export interface UserProps {
  id?: number;
  name: string;
  age: number;
}

// User class yang extends Model
export class User extends Model<UserProps> {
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

### Error yang Mungkin Terjadi:

**Error 1: Generic Type Tidak Didefinisikan**
```typescript
// ❌ ERROR
export class Model {
  // Error: Cannot find name 'T'
  constructor(
    private attributes: ModelAttributes<T>
  ) {}
}

// ✅ FIX
export class Model<T extends HasId> {
  constructor(
    private attributes: ModelAttributes<T>
  ) {}
}
```

**Error 2: Property 'id' Tidak Ada di Tipe T**
```typescript
// ❌ ERROR
export class Model<T> {
  fetch(): void {
    // Error: Argument of type 'K' is not assignable to parameter of type 'keyof T'
    this.sync.fetch(this.get('id'));
  }
}

// ✅ FIX dengan HasId constraint
interface HasId {
  id?: number;
}

export class Model<T extends HasId> {
  fetch(): void {
    // OK! TypeScript tahu T punya 'id'
    this.sync.fetch(this.get('id'));
  }
}
```

**Error 3: Missing AxiosResponse Import**
```typescript
// ❌ ERROR
export interface Sync<T> {
  fetch(id: number): Promise<AxiosResponse>;  // Name not found
}

// ✅ FIX
import { AxiosResponse } from 'axios';

export interface Sync<T> {
  fetch(id: number): Promise<AxiosResponse>;
}
```

### Contoh Penggunaan:

```typescript
// Membuat User (masih verbose - akan diperbaiki di video berikutnya)
const user = new User(
  new Attributes<UserProps>({ name: 'John', age: 30 }),
  new Eventing(),
  new Sync<UserProps>('http://api.example.com/users')
);

// Menggunakan methods dari Model
user.on('change', () => {
  console.log('User changed!');
});

user.set({ name: 'Jane', age: 25 });

// Menggunakan custom methods dari User
console.log(user.fullName());  // "Jane (25 years old)"
console.log(user.isAdult());   // true

// Sync operations
user.fetch();  // Fetch from API
user.save();   // Save to API
```

## Ringkasan

| Konsep | Penjelasan |
|--------|------------|
| **Parameter Properties** | Constructor parameters dengan modifier auto-create & assign properties |
| **Generic Class** | `Model<T>` memungkinkan class bekerja dengan berbagai tipe data |
| **HasId Constraint** | `T extends HasId` memastikan setiap model punya property `id` |
| **Inheritance** | `User extends Model<UserProps>` mewarisi semua methods dari Model |
| **Type Substitution** | `T` diganti dengan `UserProps` ketika User extends Model |
| **Code Reuse** | Semua methods di Model bisa digunakan oleh User, BlogPost, dll |

**Key Takeaways:**
1. ✅ Parameter properties mengurangi boilerplate code di constructor
2. ✅ Generic classes dengan constraints memberikan type safety maksimal
3. ✅ Inheritance memungkinkan code reuse tanpa syntax inconsistency
4. ✅ `T extends HasId` memastikan fetch() method bisa mengakses `id`
5. ✅ `User extends Model<UserProps>` menghubungkan generic type dengan concrete type

---

*Video ini menyelesaikan refactor besar untuk membuat `Model` class reusable dengan menggunakan generic classes, parameter properties, dan inheritance.*
