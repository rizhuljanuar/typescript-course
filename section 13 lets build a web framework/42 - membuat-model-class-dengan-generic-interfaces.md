# Membuat Model Class dengan Generic Interfaces

## 1. Inti Pembahasan (TL;DR)

Instruktur mulai merefactor kode `User` dengan membuat **class `Model`** baru yang berisi semua kode reusable. Kunci dari refactor ini adalah membuat **tiga generic interfaces** (`ModelAttributes`, `Sync`, dan `Events`) untuk menggantikan hardcoded class references. Ini memungkinkan kita menukar implementasi dengan mudah - misalnya menggunakan `Sync` yang menyimpan ke localStorage alih-alih API, tanpa mengubah class `Model` itu sendiri. Interfaces ini menggunakan **generics** dan **`keyof` constraint** untuk menjaga type safety.

## 2. Visualisasi Konsep

### Tabel: Interface Definitions vs Implementations

| Interface | Tujuan | Generic Methods | Implementasi Contoh |
|-----------|--------|-----------------|---------------------|
| **Events** | Handle event registration & triggering | `on(eventName, callback)`, `trigger(eventName)` | `Eventing` class |
| **ModelAttributes\<T>** | Manage data (get/set properties) | `set(value: T)`, `getAll(): T`, `get<K>(key): T[K]` | `Attributes` class |
| **Sync\<T>** | Sync data dengan external source | `fetch(id): Promise`, `save(data): Promise` | `Sync` (API), `LocalStorageSync` |

### Diagram: Struktur Generic Interfaces

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    GENERIC INTERFACES STRUCTURE                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  📦 Interface Events (Non-Generic)                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  on(eventName: string, callback: Callback): void                │   │
│  │  trigger(eventName: string): void                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                          ▲                                              │
│                          │ implements                                   │
│                    ┌─────┴──────┐                                      │
│                    │ Eventing   │                                      │
│                    └────────────┘                                      │
│                                                                         │
│  📦 Interface ModelAttributes<T> (Generic dengan T)                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  set(value: T): void                                            │   │
│  │  getAll(): T                                                     │   │
│  │  get<K extends keyof T>(key: K): T[K]  ⭐ KEYOF CONSTRAINT       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                          ▲                                              │
│                          │ implements                                   │
│            ┌─────────────┴───────────────┐                              │
│            │                             │                              │
│  ModelAttributes<UserProps>     ModelAttributes<PostProps>            │
│  (T = UserProps)                 (T = PostProps)                       │
│                                                                         │
│  📦 Interface Sync<T> (Generic dengan T)                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  fetch(id: number): Promise<AxiosResponse>                      │   │
│  │  save(data: T): Promise<AxiosResponse>                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                          ▲                                              │
│                          │ implements                                   │
│            ┌─────────────┴───────────────┐                              │
│            │                             │                              │
│      ApiSync (ke REST API)        LocalStorageSync                      │
│                                    (ke localStorage)                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Visualisasi: Bagaimana `keyof T` Constraint Bekerja

```
┌─────────────────────────────────────────────────────────────────────────┐
│              KEYOF CONSTRAINT: Type Safety Magic ✨                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Tipe UserProps:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  interface UserProps {                                          │   │
│  │    id: number;                                                  │   │
│  │    name: string;        ← keyof UserProps = "id" | "name" | "age" │   │
│  │    age: number;                                                  │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Method get<K extends keyof T>(key: K): T[K]                            │
│                                                                         │
│  Contoh pemanggilan:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  const attrs = new Attributes<UserProps>();                     │   │
│  │                                                                  │   │
│  │  ✅ VALID:                                                       │   │
│  │  attrs.get('name')   // K = 'name', return type = string        │   │
│  │  attrs.get('age')    // K = 'age', return type = number         │   │
│  │  attrs.get('id')     // K = 'id', return type = number          │   │
│  │                                                                  │   │
│  │  ❌ ERROR (Compile-time):                                        │   │
│  │  attrs.get('email')  // Error: "email" tidak ada di UserProps    │   │
│  │  attrs.get('foo')    // Error: "foo" tidak ada di UserProps      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TypeScript otomatis mendeteksi return type berdasarkan key!            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Membuat File Model

Instruktur membuat file baru `model.ts` di dalam directory `models`:

```typescript
// models/model.ts
export class Model {
  // Akan diisi...
}
```

### Langkah 2: Mendefinisikan Tiga Interfaces

Instruktur memutuskan untuk menggunakan **interfaces untuk semua properties** demi konsistensi, meskipun kemungkinan besar kita hanya akan menukar `Sync` implementation.

**Alasannya:**
- `Events` dan `Attributes` mungkin tidak perlu diganti
- `Sync` sangat mungkin perlu diganti (misalnya untuk sync ke localStorage)
- Untuk konsistensi, semua pakai interface

```typescript
export interface ModelAttributes<T> { }
export interface Sync<T> { }
export interface Events { }
```

### Langkah 3: Interface Events (Paling Mudah)

Instruktur mulai dengan interface `Events` yang paling sederhana - tanpa generics.

**Membuka file `Eventing.ts` untuk referensi:**

```typescript
// Eventing.ts - Reference
class Eventing {
  on(eventName: string, callback: Callback): void { }
  trigger(eventName: string): void { }
}
```

**Membuat interface Events:**

```typescript
export interface Events {
  on(eventName: string, callback: Callback): void;
  trigger(eventName: string): void;
}
```

**Penjelasan:**
- `on`: Menerima nama event dan callback, tidak return apa-apa
- `trigger`: Menerima nama event, tidak return apa-apa
- `Callback` adalah type alias yang sudah didefinisikan sebelumnya

### Langkah 4: Interface ModelAttributes<T> (Generic)

Ini lebih menantang karena menggunakan **generics**. Kita butuh generic `T` karena kita tidak tahu tipe data apa yang akan dikelola.

```typescript
export interface ModelAttributes<T> {
  set(value: T): void;
  getAll(): T;
  get<K extends keyof T>(key: K): T[K];
}
```

**Penjelasan detail method `get`:**

1. **`<K extends keyof T>`** - Generic constraint
   - `K` adalah type parameter untuk key
   - `extends keyof T` berarti `K` harus salah satu dari keys yang ada di `T`
   - Contoh: jika `T = UserProps`, maka `K` harus `"id" | "name" | "age"`

2. **`(key: K)`** - Parameter
   - Menerima sebuah key dengan tipe `K`
   - Karena `K extends keyof T`, hanya valid keys yang diterima

3. **`: T[K]`** - Return type (Lookup Type)
   - `T[K]` artinya: "Ambil tipe dari property `K` di object `T`"
   - Contoh: jika `T = UserProps` dan `K = "name"`, maka return type = `string`
   - Contoh: jika `T = UserProps` dan `K = "age"`, maka return type = `number`

**Dokumentasi TypeScript Context7:**
```typescript
// Contoh dari TypeScript docs tentang keyof constraint
function getProperty<T, K extends keyof T>(obj: T, key: K) {
  return obj[key]; // Inferred type is T[K]
}

let x = { foo: 10, bar: "hello!" };
let foo = getProperty(x, "foo"); // number
let bar = getProperty(x, "bar"); // string
// let oops = getProperty(x, "wargarbl"); // Error! Not a valid key
```

### Langkah 5: Interface Sync<T> (Generic dengan Promise)

Terakhir, interface `Sync` juga menggunakan generic dan mengembalikan Promise.

**Instruktur membuka file `Sync.ts` untuk referensi:**

```typescript
// Sync.ts - Reference
class Sync<T> {
  fetch(id: number): Promise<AxiosResponse> { }
  save(data: T): Promise<AxiosResponse> { }
}
```

**Membuat interface Sync:**

```typescript
import { AxiosResponse } from 'axios';

export interface Sync<T> {
  fetch(id: number): Promise<AxiosResponse>;
  save(data: T): Promise<AxiosResponse>;
}
```

**Catatan instruktur tentang `fetch`:**
- Instruktur mempertimbangkan apakah `fetch` harus selalu return `Promise`
- Jika sync ke localStorage, operasinya synchronous (tidak perlu Promise)
- Tapi untuk saat ini, tetap pakai `Promise` untuk konsistensi

**Perlu import AxiosResponse:**
- Jika editor Anda tidak auto-import, tambahkan manually:
```typescript
import { AxiosResponse } from 'axios';
```

### Langkah 6: Mengapa Ini Penting?

Dengan tiga interfaces ini, kita sekarang bisa:

**1. Membuat User dengan API Sync:**
```typescript
class User extends Model<UserProps> {
  // Otomatis dapat semua methods dari Model
}

// Menggunakan ApiSync (ke REST API)
const user = new User(
  new Attributes<UserProps>(...),
  new Events(),
  new ApiSync<UserProps>(...)
);
```

**2. Membuat Image dengan LocalStorage Sync:**
```typescript
class Image extends Model<ImageProps> {
  // Custom methods untuk Image
}

// Menggunakan LocalStorageSync (ke localStorage browser)
const image = new Image(
  new Attributes<ImageProps>(...),
  new Events(),
  new LocalStorageSync<ImageProps>(...)  ← Berbeda implementasi!
);
```

**3. Fleksibilitas Penuh:**
- Setiap model bisa punya kombinasi sync yang berbeda
- Tanpa mengubah class `Model` sama sekali
- Hanya perlu swap implementation di constructor

### Langkah 7: Perubahan Nama (Rencana Refactor)

Instruktur menyebut kemungkinan **rename class `Sync` menjadi `ApiSync`** agar lebih jelas bahwa:
- `ApiSync` = Sync ke API eksternal
- `LocalStorageSync` = Sync ke localStorage
- Nama interface tetap `Sync` karena lebih umum

## 4. Bedah Kode & Error

### Kode Lengkap model.ts (Setelah Video Ini):

```typescript
// models/model.ts
import { AxiosResponse } from 'axios';

// Type alias untuk callback
type Callback = () => void;

// Interface Events - Non-generic
export interface Events {
  on(eventName: string, callback: Callback): void;
  trigger(eventName: string): void;
}

// Interface ModelAttributes - Generic dengan keyof constraint
export interface ModelAttributes<T> {
  set(value: T): void;
  getAll(): T;
  get<K extends keyof T>(key: K): T[K];
}

// Interface Sync - Generic dengan Promise
export interface Sync<T> {
  fetch(id: number): Promise<AxiosResponse>;
  save(data: T): Promise<AxiosResponse>;
}

// Class Model - Akan diisi di video berikutnya
export class Model {
  // Coming soon...
}
```

### Error yang Mungkin Terjadi:

**Error 1: Missing AxiosResponse Import**
```typescript
// ❌ ERROR
export interface Sync<T> {
  fetch(id: number): Promise<AxiosResponse>;  // AxiosResponse not found
}

// ✅ FIX
import { AxiosResponse } from 'axios';

export interface Sync<T> {
  fetch(id: number): Promise<AxiosResponse>;  // OK
}
```

**Error 2: Generic Type pada get Method**
```typescript
// ❌ ERROR (Tanpa keyof constraint)
export interface ModelAttributes<T> {
  get(key: string): T[keyof T];  // Tidak type-safe!
  // Bisa lewat sembarang string
}

// ✅ FIX (Dengan keyof constraint)
export interface ModelAttributes<T> {
  get<K extends keyof T>(key: K): T[K];
  // Hanya menerima valid keys
}
```

### Contoh Penggunaan Interfaces:

```typescript
// Contoh 1: User dengan tipe spesifik
interface UserProps {
  id: number;
  name: string;
  age: number;
}

const userAttrs: ModelAttributes<UserProps> = {
  set: (value: UserProps) => { },
  getAll: () => ({ id: 1, name: 'John', age: 30 }),
  get: <K extends keyof UserProps>(key: K): UserProps[K] => {
    // Implementation
    return {} as UserProps[K];
  }
};

// ✅ Type-safe calls
const name = userAttrs.get('name');  // string
const age = userAttrs.get('age');    // number

// ❌ Compile-time error
// userAttrs.get('email');  // Error: "email" tidak ada di UserProps
```

```typescript
// Contoh 2: Sync dengan implementasi berbeda
class ApiSync<T> implements Sync<T> {
  fetch(id: number): Promise<AxiosResponse> {
    return axios.get(`/users/${id}`);
  }
  save(data: T): Promise<AxiosResponse> {
    return axios.post('/users', data);
  }
}

class LocalStorageSync<T> implements Sync<T> {
  fetch(id: number): Promise<AxiosResponse> {
    const data = localStorage.getItem(`user-${id}`);
    return Promise.resolve({ data: JSON.parse(data) });
  }
  save(data: T): Promise<AxiosResponse> {
    localStorage.setItem(`user-${data.id}`, JSON.stringify(data));
    return Promise.resolve({ data: 'saved' });
  }
}

// Bisa swap dengan mudah!
const user1 = new User(..., new ApiSync<UserProps>());        // Ke API
const user2 = new User(..., new LocalStorageSync<UserProps>()); // Ke localStorage
```

## Ringkasan

| Konsep | Penjelasan |
|--------|------------|
| **Interface Events** | Non-generic, handle event registration & triggering |
| **ModelAttributes\<T>** | Generic untuk mengelola data dengan type-safe get |
| **Sync\<T>** | Generic untuk sync data ke external source/API |
| **K extends keyof T** | Constraint untuk memastikan hanya valid keys yang bisa diakses |
| **T[K]** | Lookup type untuk mendapatkan tipe property dari object |

**Key Takeaways:**
1. ✅ Interfaces memungkinkan kita menukar implementasi tanpa mengubah class utama
2. ✅ Generic interfaces dengan `keyof` constraint memberikan type safety maksimal
3. ✅ `get<K extends keyof T>(key: K): T[K]` adalah pola yang sangat powerful untuk property access
4. ✅ Dengan interfaces ini, kita bisa membuat model dengan sync yang berbeda-beda

---

*Video ini adalah langkah pertama dalam refactor besar untuk membuat `Model` class yang reusable dengan menggunakan generic interfaces.*
