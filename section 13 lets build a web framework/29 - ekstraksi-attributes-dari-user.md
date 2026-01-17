# Ekstraksi Attributes dari User - Generic Class dengan Keyof

## 1. Inti Pembahasan (TL;DR)

Video ini menunjukkan **ekstraksi terakhir** dari kelas User: membuat kelas `Attributes` untuk menangani data storage (constructor, get, set). Ini adalah ekstraksi termudah karena hanya cut-paste methods. Namun, instruktur segera mengubah `Attributes` menjadi **generic class** `Attributes<T>` agar reusable untuk berbagai tipe data (User, BlogPost, Comment, dll). Video berhenti di teaser tentang method `get()` yang saat ini return type terlalu spesifik (`string | number`) dan perlu diperbaiki agar lebih generic menggunakan `keyof` operator.

---

## 2. Visualisasi Konsep (Ekstraksi Attributes)

### Ekstraksi Methods dari User ke Attributes

```
┌─────────────────────────────────────────────────────────────────┐
│           EKSTRAKSI ATTRIBUTES DARI USER                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  SEBELUM (di dalam User):                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  export class User {                                    │   │
│  │    public data: { [key: string]: any };                 │   │
│  │    public events: Eventing;                             │   │
│  │    public sync: Sync<UserProps>;                        │   │
│  │                                                          │   │
│  │    constructor(data: UserProps) {  ← DIEKSTRAKSI        │   │
│  │      this.data = data;                                  │   │
│  │    }                                                     │   │
│  │                                                          │   │
│  │    get(key: string): any {  ← DIEKSTRAKSI               │   │
│  │      return this.data[key];                             │   │
│  │    }                                                     │   │
│  │                                                          │   │
│  │    set(key: string, value: any): void {  ← DIEKSTRAKSI  │   │
│  │      this.data[key] = value;                            │   │
│  │    }                                                     │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  SESUDAH (Composition Pattern):                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  export class User {                                    │   │
│  │    public attributes: Attributes<UserProps>;  ← Compose │   │
│  │    public events: Eventing;                             │   │
│  │    public sync: Sync<UserProps>;                        │   │
│  │                                                          │   │
│  │    constructor(data: UserProps) {                       │   │
│  │      this.attributes = new Attributes(data);            │   │
│  │      this.events = new Eventing();                      │   │
│  │      this.sync = new Sync<UserProps>(rootUrl);          │   │
│  │    }                                                     │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  export class Attributes<T> {  ← Generic Class          │   │
│  │    constructor(private data: T) {}                      │   │
│  │                                                          │   │
│  │    get(key: string): any {  ← Akan diperbaiki          │   │
│  │      return this.data[key];                             │   │
│  │    }                                                     │   │
│  │                                                          │   │
│  │    set(update: T): void {                               │   │
│  │      Object.assign(this.data, update);                  │   │
│  │    }                                                     │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Masalah: Return Type get() Terlalu Spesifik

```
┌─────────────────────────────────────────────────────────────────┐
│         MASALAH: RETURN TYPE GET() TERLALU SPESIFIK               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  IMPLEMENTASI SAAT INI:                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  class Attributes<T> {                                  │   │
│  │    get(key: string): string | number {  ← TERLALU      │   │
│  │      return this.data[key];         SPESIFIK!          │   │
│  │    }                                                     │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  MASALAH:                                                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • Hanya cocok untuk UserProps                          │   │
│  │  • Bagaimana dengan BlogPost yang punya boolean?       │   │
│  │  • Bagaimana dengan nested object?                     │   │
│  │  • Tidak reusable untuk tipe data lain                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  CONTOH KASUS:                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  // UserProps                                            │   │
│  │  interface UserProps {                                  │   │
│  │    name: string;  → string | number ✅                  │   │
│  │    age: number;   → string | number ✅                  │   │
│  │  }                                                      │   │
│  │                                                          │   │
│  │  // BlogPostProps                                        │   │
│  │  interface BlogPostProps {                              │   │
│  │    title: string;      → string | number ❌            │   │
│  │    published: boolean; → string | number ❌            │   │
│  │    tags: string[];    → string | number ❌            │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  SOLUSI (di video berikutnya):                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  get<K extends keyof T>(key: K): T[K] {  ← KEYOF!       │   │
│  │    return this.data[key];                              │   │
│  │  }                                                      │   │
│  │                                                          │   │
│  │  • Keyof T: hanya bisa key yang valid                  │   │
│  │  • T[K]: return type sesuai tipe property               │   │
│  │  • Type safe dan reusable                               │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Reusable Attributes untuk Berbagai Tipe Data

```
┌─────────────────────────────────────────────────────────────────┐
│      ATTRIBUTES SEBAGAI REUSABLE MODEL STORAGE                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  DENGAN GENERIC CLASS:                                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  class Attributes<T> {  ← Generic untuk semua type       │   │
│  │    constructor(private data: T) {}                      │   │
│  │    get(key: keyof T): T[keyof T] { ... }               │   │
│  │    set(update: T): void { ... }                         │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  PENGGUNAAN 1: User                                             │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  interface UserProps {                                  │   │
│  │    id?: number;                                        │   │
│  │    name?: string;                                      │   │
│  │    age?: number;                                       │   │
│  │  }                                                      │   │
│  │                                                          │   │
│  │  class User {                                           │   │
│  │    attributes: Attributes<UserProps>;  ← Type UserProps │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  PENGGUNAAN 2: BlogPost                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  interface BlogPostProps {                              │   │
│  │    id?: number;                                        │   │
│  │    title?: string;                                     │   │
│  │    content?: string;                                   │   │
│  │    published?: boolean;  ← Berbeda tipe!               │   │
│  │  }                                                      │   │
│  │                                                          │   │
│  │  class BlogPost {                                       │   │
│  │    attributes: Attributes<BlogPostProps>;  ← Type      │   │
│  │                          BlogPostProps                  │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  PENGGUNAAN 3: Comment                                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  interface CommentProps {                               │   │
│  │    id?: number;                                        │   │
│  │    text?: string;                                      │   │
│  │    userId?: number;                                    │   │
│  │  }                                                      │   │
│  │                                                          │   │
│  │  class Comment {                                        │   │
│  │    attributes: Attributes<CommentProps>;  ← Type       │   │
│  │                          CommentProps                   │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  MANFAAT:                                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ✅ Satu class Attributes untuk SEMUA model            │   │
│  │  ✅ Type safety untuk setiap model                     │   │
│  │  ✅ Tidak perlu duplikasi kode                          │   │
│  │  ✅ Mudah menambah model baru                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### **Langkah 1: Buat File Attributes.ts**

Instruktur membuat file baru untuk kelas Attributes:

```bash
models/Attributes.ts
```

---

### **Langkah 2: Cut & Paste dari User ke Attributes**

**Methods yang diekstrak dari User:**
1. `constructor` - inisialisasi data
2. `get()` - mengambil value berdasarkan key
3. `set()` - mengupdate data

**Dari User.ts (SEBELUM):**
```typescript
export class User {
  public data: { [key: string]: any };
  public events: Eventing;
  public sync: Sync<UserProps>;

  constructor(data: UserProps) {
    this.data = data;
  }

  get(key: string): any {
    return this.data[key];
  }

  set(key: string, value: any): void {
    this.data[key] = value;
  }
}
```

**Ke Attributes.ts (SESUDAH):**
```typescript
export class Attributes<T> {
  constructor(private data: T) {}

  get(key: string): any {
    return this.data[key];
  }

  set(update: T): void {
    Object.assign(this.data, update);
  }
}
```

**Catatan Penting:**
- Instruktur langsung mengubah jadi generic class `Attributes<T>`
- `set()` sekarang menerima seluruh object `T`, bukan key-value pair
- Menggunakan `Object.assign()` untuk merge update

---

### **Langkah 3: Ubah User untuk Menggunakan Attributes**

**User.ts setelah ekstraksi:**
```typescript
import { Attributes } from './Attributes';
import { Eventing } from './Eventing';
import { Sync } from './Sync';

export class User {
  public attributes: Attributes<UserProps>;
  public events: Eventing;
  public sync: Sync<UserProps>;

  constructor(data: UserProps) {
    this.attributes = new Attributes(data);
    this.events = new Eventing();
    this.sync = new Sync<UserProps>(rootUrl);
  }
}
```

---

### **Langkah 4: Refactoring ke Generic Class**

Instruktur segera mengubah Attributes menjadi generic:

**Alasan:**
> "If attributes has a reference to user props, then it's only going to be good for working with our user model. And eventually we want to have some kind of very reusable model that we can use to represent different types of data, such as a blog post, image, comments and so on."

**Perubahan:**
```typescript
// SEBELUM (UserProps hardcoded):
export class Attributes {
  constructor(private data: UserProps) {}
  set(update: UserProps): void { ... }
}

// SESUDAH (Generic):
export class Attributes<T> {
  constructor(private data: T) {}
  set(update: T): void { ... }
}
```

---

### **Langkah 5: Masalah dengan Method get()**

Instruktur menyoroti masalah pada method `get()`:

**Kode saat ini:**
```typescript
get(key: string): string | number {
  return this.data[key];
}
```

**Masalah:**
- Return type `string | number` terlalu spesifik untuk UserProps
- Tidak cocok untuk tipe data lain yang mungkin punya:
  - `boolean` (published flag)
  - `array` (tags list)
  - `nested object` (metadata)

**Instruktur:**
> "Saying that get is only ever going to return either a number or a string is really not appropriate anymore. We might have other types of data inside of our application that might have Boolean values on them, or maybe some kind of nested object."

---

## 4. Bedah Kode & Implementasi

### **File: Attributes.ts (Initial Version)**

```typescript
export class Attributes<T> {
  constructor(private data: T) {}

  // ❌ Masalah: Return type terlalu spesifik
  get(key: string): string | number {
    return this.data[key];
  }

  set(update: T): void {
    Object.assign(this.data, update);
  }

  getAll(): T {
    return this.data;
  }
}
```

### **File: User.ts (After Extraction)**

```typescript
import { Attributes } from './Attributes';
import { Eventing } from './Eventing';
import { Sync } from './Sync';
import { UserProps } from './UserProps';

const rootUrl = 'http://localhost:3000/users';

export class User {
  public attributes: Attributes<UserProps>;
  public events: Eventing;
  public sync: Sync<UserProps>;

  constructor(data: UserProps) {
    this.attributes = new Attributes(data);
    this.events = new Eventing();
    this.sync = new Sync<UserProps>(rootUrl);
  }

  // Delegate methods ke attributes
  get get() {
    return this.attributes.get.bind(this.attributes);
  }

  get set() {
    return this.attributes.set.bind(this.attributes);
  }
}
```

### **Perbandingan: Set Method Lama vs Baru**

```typescript
// === LAMA (di User) ===
set(key: string, value: any): void {
  this.data[key] = value;
}

// Penggunaan:
user.set('name', 'Budi');
user.set('age', 25);

// === BARU (di Attributes) ===
set(update: T): void {
  Object.assign(this.data, update);
}

// Penggunaan:
user.attributes.set({ name: 'Budi' });
user.attributes.set({ age: 25 });

// Bisa juga multiple update:
user.attributes.set({ name: 'Budi', age: 25, city: 'Jakarta' });
```

---

## 5. Referensi TypeScript - Keyof Operator (via Context7)

**Dari dokumentasi resmi TypeScript (source: microsoft/typescript):**

### **Keyof Operator dengan Generic Constraints**

```typescript
// Generic function dengan keyof constraint
function getProperty<T, K extends keyof T>(obj: T, key: K) {
  return obj[key];
}

function setProperty<T, K extends keyof T>(obj: T, key: K, value: T[K]) {
  obj[key] = value;
}
```

**Penjelasan:**
- `K extends keyof T` → `K` hanya bisa berupa key yang valid dari `T`
- `T[K]` → Return type sesuai dengan tipe property yang diakses
- Ini memberikan type safety penuh untuk property access

### **Class Component dengan Keyof**

```typescript
class Component<PropType> {
  props: PropType;

  getProperty<K extends keyof PropType>(key: K) {
    return this.props[key];
  }

  setProperty<K extends keyof PropType>(key: K, value: PropType[K]) {
    this.props[key] = value;
  }
}
```

**Contoh Penggunaan:**
```typescript
interface Props {
  name: string;
  age: number;
  active: boolean;
}

const component = new Component<Props>();

// ✅ Type-safe: autocomplete hanya 'name', 'age', 'active'
const name = component.getProperty('name');  // Type: string
const age = component.getProperty('age');    // Type: number
const active = component.getProperty('active'); // Type: boolean

// ❌ Error: key tidak valid
const invalid = component.getProperty('invalid');
// Error: '"invalid"' is not assignable to parameter of type '"name" | "age" | "active"'
```

---

## 6. Kesimpulan & Lanjutan

**Yang Sudah Dicapai:**
✅ Extraction terakhir: Constructor, get, set dari User ke Attributes
✅ Attributes dikonversi menjadi generic class `Attributes<T>`
✅ User sekarang menggunakan composition: `attributes: Attributes<UserProps>`
✅ Reusable untuk berbagai tipe data (User, BlogPost, Comment, dll)

**Masalah yang Akan Diperbaiki:**
- Method `get()` return type terlalu spesifik (`string | number`)
- Perlu menggunakan `keyof` operator untuk type safety
- Akan dijelaskan di video berikutnya

**Instruktur:**
> "So let's take a quick pause. I'm going to save this file and user TS. We're going to come back in the next video. We're going to learn how we can update this type signature right here to something that makes a little bit more sense given that we don't really know what type of value we're going to return."

**Langkah Selanjutnya:**
Video berikutnya akan menjelaskan cara menggunakan `keyof` operator untuk membuat method `get()` yang truly generic dan type-safe.

---

## Ringkasan Singkat

Video ini menunjukkan **ekstraksi terakhir** dari kelas User: membuat kelas `Attributes` untuk menangani data storage (constructor, get, set). Ini adalah ekstraksi termudah karena hanya cut-paste, namun instruktur segera mengubahnya menjadi **generic class** `Attributes<T>` agar reusable. Video berhenti di teaser tentang method `get()` yang return type-nya terlalu spesifik (`string | number`) dan perlu diperbaiki menggunakan `keyof` operator agar bisa menangani berbagai tipe data (boolean, array, nested object) secara type-safe.

---

## Referensi Tambahan (Context7)

**Pattern yang sama digunakan di library-library besar:**

```typescript
// React Component Props
class Component<P> {
  props: P;
  getProp<K extends keyof P>(key: K): P[K] {
    return this.props[key];
  }
}

// Vue Reactive Object
class Reactive<T> {
  data: T;
  get<K extends keyof T>(key: K): T[K] {
    return this.data[key];
  }
  set<K extends keyof T>(key: K, value: T[K]): void {
    this.data[key] = value;
  }
}
```

Ini adalah pattern umum untuk membuat **type-safe property access** pada generic types di TypeScript.
