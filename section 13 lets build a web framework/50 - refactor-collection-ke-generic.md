# Refactor Collection ke Generic Class

## 1. Inti Pembahasan (TL;DR)

Instruktur merefactor class `Collection` menjadi **generic class** dengan dua type parameters `<T, K>` agar reusable untuk berbagai model. `T` adalah tipe Model (User, BlogPost, dll), sedangkan `K` adalah tipe JSON/Props (UserProps, PostProps, dll). Untuk mengatasi masalah hard-coded `User.buildUser()`, instruktur menambahkan **deserialize function** sebagai parameter constructor yang bertugas mengkonversi JSON data menjadi Model instance. Ini memungkinkan Collection digunakan untuk ANY type of data.

## 2. Visualisasi Konsep

### Tabel: Generic Type Parameters

| Type Parameter | Purpose | Contoh Untuk User | Contoh Untuk BlogPost |
|---------------|---------|-------------------|----------------------|
| **T** | Tipe Model class | `User` | `BlogPost` |
| **K** | Tipe Props/JSON data | `UserProps` | `PostProps` |

### Diagram: User-Specific vs Generic Collection

```
┌─────────────────────────────────────────────────────────────────────────┐
│         USER-SPECIFIC vs GENERIC COLLECTION                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ❌ SEBELUM (User-Specific):                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  import { User } from './User';                                 │   │
│  │  import { UserProps } from './User';                            │   │
│  │                                                                  │   │
│  │  export class Collection {                                      │   │
│  │    public models: User[] = [];          ⚠️ Hardcoded User       │   │
│  │    public events: Eventing = new Eventing();                    │   │
│  │                                                                  │   │
│  │    constructor(public rootUrl: string) {}                       │   │
│  │                                                                  │   │
│  │    fetch(): void {                                               │   │
│  │      axios.get(this.rootUrl)                                    │   │
│  │        .then((response: AxiosResponse) => {                      │   │
│  │          response.data.forEach((value: UserProps) => {          │   │
│  │            const user = User.buildUser(value);  ⚠️ Hardcoded    │   │
│  │            this.models.push(user);                              │   │
│  │          });                                                     │   │
│  │          this.trigger('change');                                │   │
│  │        });                                                       │   │
│  │    }                                                             │   │
│  │  }                                                               │   │
│  │                                                                  │   │
│  │  // ❌ TIDAK BISA untuk BlogPost, Image, dll                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ✅ SESUDAH (Generic):                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Tidak perlu import User atau UserProps!                     │   │
│  │                                                                  │   │
│  │  export class Collection<T, K> {  ⭐ Dua generic types         │   │
│  │    public models: T[] = [];             ⭐ Generic array        │   │
│  │    public events: Eventing = new Eventing();                    │   │
│  │                                                                  │   │
│  │    constructor(                                                 │   │
│  │      public rootUrl: string,                                    │   │
│  │      private deserialize: (value: K) => T  ⭐ Deserialize fn    │   │
│  │    ) {}                                                         │   │
│  │                                                                  │   │
│  │    fetch(): void {                                               │   │
│  │      axios.get(this.rootUrl)                                    │   │
│  │        .then((response: AxiosResponse) => {                      │   │
│  │          response.data.forEach((value: K) => {  ⭐ Generic K    │   │
│  │            const model = this.deserialize(value);  ⭐ Deserialize│   │
│  │            this.models.push(model);                             │   │
│  │          });                                                     │   │
│  │          this.trigger('change');                                │   │
│  │        });                                                       │   │
│  │    }                                                             │   │
│  │  }                                                               │   │
│  │                                                                  │   │
│  │  // ✅ BISA untuk User, BlogPost, Image, APA SAJA!              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: Deserialize Function Pattern

```
┌─────────────────────────────────────────────────────────────────────────┐
│              DESERIALIZE FUNCTION PATTERN                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  🎯 MASALAH:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  response.data.forEach((value: UserProps) => {                  │   │
│  │    const user = User.buildUser(value);  ⚠️ Hardcoded!          │   │
│  │    this.models.push(user);                                      │   │
│  │  });                                                             │   │
│  │                                                                  │   │
│  │  Masalah:                                                         │   │
│  │  • User.buildUser() adalah hard-coded reference                 │   │
│  │  • Tidak bisa diganti untuk BlogPost, Image, dll               │   │
│  │  • Collection tidak reusable                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  💡 SOLUSI: Deserialize Function                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  constructor(                                                 │   │
│  │    public rootUrl: string,                                     │   │
│  │    private deserialize: (value: K) => T  ⭐ Function type      │   │
│  │  ) {}                                                           │   │
│  │                                                                  │   │
│  │  // Type annotation:                                             │   │
│  │  // - Input: K (JSON data / Props)                              │   │
│  │  // - Output: T (Model instance)                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🔧 PENGGUNAAN:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Untuk User:                                                  │   │
│  │  const userCollection = new Collection<User, UserProps>(       │   │
│  │    'http://localhost:3000/users',                               │   │
│  │    (json: UserProps) => User.buildUser(json)  ⭐ Deserialize    │   │
│  │  );                                                              │   │
│  │                                                                  │   │
│  │  // Untuk BlogPost:                                              │   │
│  │  const postCollection = new Collection<BlogPost, PostProps>(    │   │
│  │    'http://localhost:3000/posts',                               │   │
│  │    (json: PostProps) => BlogPost.buildPost(json) ⭐ Deserialize  │   │
│  │  );                                                              │   │
│  │                                                                  │   │
│  │  // Untuk Image:                                                 │   │
│  │  const imageCollection = new Collection<Image, ImageProps>(     │   │
│  │    'http://localhost:3000/images',                              │   │
│  │    (json: ImageProps) => Image.buildImage(json) ⭐ Deserialize  │   │
│  │  );                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  📊 TYPE SIGNATURE:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  deserialize: (value: K) => T                                   │   │
│  │                                                                  │   │
│  │  Artinya:                                                        │   │
│  │  • Function yang menerima satu parameter 'value'                │   │
│  │  • 'value' bertipe K (JSON data / Props)                        │   │
│  │  • Function mengembalikan T (Model instance)                   │   │
│  │                                                                  │   │
│  │  Contoh untuk User:                                             │   │
│  │  deserialize: (value: UserProps) => User                        │   │
│  │                                                                  │   │
│  │  Implementasi:                                                   │   │
│  │  (value: UserProps) => User.buildUser(value)                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Visualisasi: Multiple Type Parameters

```
┌─────────────────────────────────────────────────────────────────────────┐
│            MULTIPLE GENERIC TYPE PARAMETERS                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  📝 SYNTAX:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  class Collection<T, K> {  ⭐ Dua type parameters              │   │
│  │    models: T[];  ⭐ T untuk Model instances                     │   │
│  │    fetch(): void {                                               │   │
│  │      // forEach menggunakan K untuk JSON data                   │   │
│  │      response.data.forEach((value: K) => { ... });              │   │
│  │    }                                                             │   │
│  │  }                                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🔍 TYPE MAPPING:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Collection Type       | T (Model)    | K (Props)              │   │
│  │  --------------------- | ------------- | ---------------------  │   │
│  │  Collection<User,      | User         | UserProps              │   │
│  │    UserProps>          |              |                        │   │
│  │                        |              |                        │   │
│  │  Collection<BlogPost,  | BlogPost     | PostProps              │   │
│  │    PostProps>          |              |                        │   │
│  │                        |              |                        │   │
│  │  Collection<Image,     | Image        | ImageProps             │   │
│  │    ImageProps>         |              |                        │   │
│  │                        |              |                        │   │
│  │  Collection<Comment,   | Comment      | CommentProps           │   │
│  │    CommentProps>       |              |                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  💡 KENAPA DUA TYPE PARAMETERS?                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. T (Model)                                                    │   │
│  │     • Tipe class yang akan disimpan di models array            │   │
│  │     • Contoh: User, BlogPost, Image                             │   │
│  │     • Memiliki methods seperti get(), set(), fetch(), save()    │   │
│  │                                                                  │   │
│  │  2. K (Props)                                                    │   │
│  │     • Tipe data JSON dari API response                         │   │
│  │     • Contoh: UserProps, PostProps, ImageProps                  │   │
│  │     • Plain object dengan properties (id, name, dll)            │   │
│  │                                                                  │   │
│  │  Kenapa dipisah?                                                  │   │
│  │  • Model ≠ Props (Model punya logic, Props hanya data)         │   │
│  │  • Kita butuh convert Props → Model (deserialize)               │   │
│  │  • TypeScript butuh tahu kedua-duanya untuk type safety        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: Penggunaan Generic Collection

```
┌─────────────────────────────────────────────────────────────────────────┐
│             PENGGUNAAN GENERIC COLLECTION                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  📝 CONTOH 1: USER COLLECTION                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  import { Collection } from './Collection';                     │   │
│  │  import { User } from './User';                                 │   │
│  │  import { UserProps } from './User';                            │   │
│  │                                                                  │   │
│  │  // ⭐ Specify types: T = User, K = UserProps                  │   │
│  │  const userCollection = new Collection<User, UserProps>(        │   │
│  │    'http://localhost:3000/users',                               │   │
│  │    (json: UserProps) => User.buildUser(json)  ⭐ Deserialize    │   │
│  │  );                                                              │   │
│  │                                                                  │   │
│  │  userCollection.on('change', () => {                            │   │
│  │    console.log('Users:', userCollection.models);                │   │
│  │  });                                                             │   │
│  │                                                                  │   │
│  │  userCollection.fetch();                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  📝 CONTOH 2: BLOGPOST COLLECTION                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  import { BlogPost } from './BlogPost';                         │   │
│  │  import { PostProps } from './BlogPost';                        │   │
│  │                                                                  │   │
│  │  // ⭐ Specify types: T = BlogPost, K = PostProps              │   │
│  │  const postCollection = new Collection<BlogPost, PostProps>(    │   │
│  │    'http://localhost:3000/posts',                               │   │
│  │    (json: PostProps) => BlogPost.buildPost(json) ⭐ Deserialize  │   │
│  │  );                                                              │   │
│  │                                                                  │   │
│  │  postCollection.on('change', () => {                            │   │
│  │    console.log('Posts:', postCollection.models);                │   │
│  │  });                                                             │   │
│  │                                                                  │   │
│  │  postCollection.fetch();                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ⚠️ MASALAH: Terlalu Banyak Boilerplate!                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Setiap kali buat collection, harus:                         │   │
│  │  1. Specify types <User, UserProps>                             │   │
│  │  2. Pass URL                                                   │   │
│  │  3. Define deserialize function                                │   │
│  │                                                                  │   │
│  │  // Terlalu verbose! 😫                                         │   │
│  │  const users = new Collection<User, UserProps>(                │   │
│  │    'http://localhost:3000/users',                               │   │
│  │    (json: UserProps) => User.buildUser(json)                   │   │
│  │  );                                                              │   │
│  │                                                                  │   │
│  │  // Solusi: Static method di User class (next video)            │   │
│  │  const users = User.buildCollection();  ⭐ Lebih clean!         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Hapus User-Specific Imports

Instruktur mulai dengan menghapus imports yang User-specific:

```typescript
// ❌ DELETE
import { User } from './User';
import { UserProps } from './User';
```

**Alasan:**
- Collection harus generic
- Tidak boleh ada referensi ke User
- Bisa digunakan untuk Model apapun

### Langkah 2: Tambahkan Generic Type Parameters

Instruktur mengubah Collection menjadi generic class:

```typescript
// ✅ NEW
export class Collection<T, K> {
  public models: T[] = [];  // Generic array
  public events: Eventing = new Eventing();

  constructor(public rootUrl: string) {}

  // ...
}
```

**Penjelasan:**
- `<T, K>` = Dua type parameters
- `T` = Type of Model (User, BlogPost, dll)
- `K` = Type of Props/JSON data (UserProps, PostProps, dll)

**Dokumentasi TypeScript Context7:**
```typescript
// Contoh multiple type parameters
function getProperty<Type, Key extends keyof Type>(obj: Type, key: Key) {
  return obj[key];
}

// F-Bounded Polymorphism
function assign<T extends U, U>(target: T, source: U): T {
  // ...
}
```

### Langkah 3: Update models Property Type

```typescript
// Sebelum
public models: User[] = [];

// Sesudah
public models: T[] = [];
```

**Penjelasan:**
- `User[]` diganti dengan `T[]`
- `T` akan diganti dengan tipe Model saat instantiation
- Contoh: `Collection<User, UserProps>` → `models: User[]`

### Langkah 4: Update forEach di fetch()

```typescript
// Sebelum
response.data.forEach((value: UserProps) => {
  const user = User.buildUser(value);
  this.models.push(user);
});

// Sesudah
response.data.forEach((value: K) => {
  // Masih ada masalah: User.buildUser() hard-coded!
  const model = this.deserialize(value);
  this.models.push(model);
});
```

**Masalah yang Muncul:**
- `User.buildUser()` adalah reference ke class/function, bukan tipe
- Tidak bisa diganti dengan `T` atau `K` (hanya untuk types)
- Butuh cara untuk meng-convert JSON → Model secara generic

### Langkah 5: Tambahkan Deserialize Function Parameter

Instruktur menambahkan deserialize function ke constructor:

```typescript
constructor(
  public rootUrl: string,
  private deserialize: (value: K) => T  ⭐ Deserialize function
) {}
```

**Type Annotation:**
- `(value: K) => T` = Function type
- Input: `value` bertipe `K` (JSON data)
- Output: Return tipe `T` (Model instance)

**Dokumentasi TypeScript Context7 tentang Function Types:**
```typescript
// Function type dengan generics
let fst: <T, U>(a: T, b: U) => T = (a, b) => a;
```

### Langkah 6: Gunakan Deserialize di fetch()

```typescript
fetch(): void {
  axios.get(this.rootUrl)
    .then((response: AxiosResponse) => {
      response.data.forEach((value: K) => {
        const model = this.deserialize(value);  ⭐ Convert JSON → Model
        this.models.push(model);
      });
      
      this.trigger('change');
    });
}
```

**Penjelasan:**
- `this.deserialize(value)` memanggil function dari constructor
- `value` adalah JSON data (tipe `K`)
- Return value adalah Model instance (tipe `T`)
- Model di-push ke `models` array

### Langkah 7: Update Penggunaan di index.ts

Instruktur mengupdate cara menggunakan Collection:

```typescript
import { Collection } from './models/Collection';
import { User } from './models/User';
import { UserProps } from './models/User';

// ⭐ Specify types: T = User, K = UserProps
const userCollection = new Collection<User, UserProps>(
  'http://localhost:3000/users',
  (json: UserProps) => User.buildUser(json)  ⭐ Deserialize function
);

userCollection.on('change', () => {
  console.log('Collection:', userCollection);
  console.log('Models:', userCollection.models);
});

userCollection.fetch();
```

**Penjelasan:**
1. Type arguments: `<User, UserProps>`
2. URL: `'http://localhost:3000/users'`
3. Deserialize function: `(json: UserProps) => User.buildUser(json)`
   - Menerima JSON (UserProps)
   - Return User instance

### Langkah 8: Testing

Instruktur menguji implementation di browser:

```javascript
// Console output
Collection {
  models: [
    User { attributes: { data: { id: 1, name: "John", age: 30 } } },
    User { attributes: { data: { id: 2, name: "Jane", age: 25 } } },
    User { attributes: { data: { id: 3, name: "Bob", age: 40 } } }
  ],
  events: Eventing { }
}
```

**Hasil:**
- ✅ Semua data berhasil di-fetch
- ✅ JSON berhasil di-convert ke User instances
- ✅ Generic Collection bekerja dengan baik

## 4. Bedah Kode & Error

### Kode Lengkap Collection.ts (Generic):

```typescript
// models/Collection.ts
import axios, { AxiosResponse } from 'axios';
import { Eventing } from './Eventing';

type Callback = () => void;

// ⭐ GENERIC dengan dua type parameters
export class Collection<T, K> {
  public models: T[] = [];
  public events: Eventing = new Eventing();

  constructor(
    public rootUrl: string,
    private deserialize: (value: K) => T  ⭐ Deserialize function
  ) {}

  on(eventName: string, callback: Callback): void {
    return this.events.on(eventName, callback);
  }

  trigger(eventName: string): void {
    return this.events.trigger(eventName);
  }

  fetch(): void {
    axios.get(this.rootUrl)
      .then((response: AxiosResponse) => {
        response.data.forEach((value: K) => {  ⭐ Generic K
          const model = this.deserialize(value);  ⭐ Deserialize
          this.models.push(model);
        });

        this.trigger('change');
      });
  }
}
```

### Error yang Mungkin Terjadi:

**Error 1: Generic Type Not Specified**
```typescript
// ❌ ERROR
const collection = new Collection(
  'http://localhost:3000/users',
  (json) => User.buildUser(json)
);
// Error: Generic type 'Collection<T, K>' requires 2 type argument(s)

// ✅ FIX
const collection = new Collection<User, UserProps>(
  'http://localhost:3000/users',
  (json: UserProps) => User.buildUser(json)
);
```

**Error 2: Wrong Deserialize Function Type**
```typescript
// ❌ ERROR
const collection = new Collection<User, UserProps>(
  'http://localhost:3000/users',
  (json: UserProps) => {  // Missing return type annotation
    return User.buildUser(json);
  }
);

// ✅ FIX - Explicit return type
const collection = new Collection<User, UserProps>(
  'http://localhost:3000/users',
  (json: UserProps): User => {  // Explicit return type
    return User.buildUser(json);
  }
);

// Atau arrow function implicit return
const collection = new Collection<User, UserProps>(
  'http://localhost:3000/users',
  (json: UserProps) => User.buildUser(json)  // Implicit return
);
```

**Error 3: Type Mismatch in Deserialize**
```typescript
// ❌ ERROR - Return type salah
const collection = new Collection<User, UserProps>(
  'http://localhost:3000/users',
  (json: UserProps) => {
    return json;  // Error: Type 'UserProps' is not assignable to type 'User'
  }
);

// ✅ FIX - Return User instance
const collection = new Collection<User, UserProps>(
  'http://localhost:3000/users',
  (json: UserProps) => User.buildUser(json)  // OK
);
```

**Error 4: Missing Type Arguments**
```typescript
// ❌ ERROR
const collection = new Collection(
  'http://localhost:3000/users',
  (json) => User.buildUser(json)
);
// Error: Expected 2 type arguments, but got 0

// ✅ FIX - Specify both T and K
const collection = new Collection<User, UserProps>(
  'http://localhost:3000/users',
  (json) => User.buildUser(json)
);
```

### Contoh Penggunaan Lengkap:

```typescript
// index.ts
import { Collection } from './models/Collection';
import { User, UserProps } from './models/User';
import { BlogPost, PostProps } from './models/BlogPost';

// Example 1: User Collection
const userCollection = new Collection<User, UserProps>(
  'http://localhost:3000/users',
  (json: UserProps) => User.buildUser(json)
);

userCollection.on('change', () => {
  console.log('Users loaded:', userCollection.models.length);
  userCollection.models.forEach(user => {
    console.log(`- ${user.get('name')}`);
  });
});

userCollection.fetch();

// Example 2: BlogPost Collection (hypothetical)
const postCollection = new Collection<BlogPost, PostProps>(
  'http://localhost:3000/posts',
  (json: PostProps) => BlogPost.buildPost(json)
);

postCollection.on('change', () => {
  console.log('Posts loaded:', postCollection.models.length);
  postCollection.models.forEach(post => {
    console.log(`- ${post.get('title')}`);
  });
});

postCollection.fetch();
```

## Ringkasan

| Konsep | Penjelasan |
|--------|------------|
| **Generic Class** | `Collection<T, K>` dengan dua type parameters |
| **T (Model)** | Tipe class yang disimpan di models array |
| **K (Props)** | Tipe JSON data dari API response |
| **Deserialize Function** | Function untuk convert JSON → Model instance |
| **Function Type** | `(value: K) => T` - menerima K, mengembalikan T |
| **Reusability** | Collection bisa digunakan untuk ANY model type |

**Key Takeaways:**
1. ✅ Collection sekarang generic dengan `<T, K>`
2. ✅ `T` = Model class type (User, BlogPost, dll)
3. ✅ `K` = Props/JSON data type (UserProps, PostProps, dll)
4. ✅ Deserialize function convert JSON → Model
5. ✅ Collection reusable untuk berbagai model types
6. ⚠️ Masih terlalu banyak boilerplate saat instantiation
7. ⏳ Next: Static method untuk simplify instantiation

---

*Video ini menyelesaikan refactor Collection ke generic class. Next step: menambahkan static method di Model classes untuk simplify Collection creation.*
