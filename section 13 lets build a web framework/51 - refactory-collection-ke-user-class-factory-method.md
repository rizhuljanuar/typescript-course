# Refactory Collection Creation ke User Class Factory Method

## 1. Inti Pembahasan (TL;DR)

Instruktur memindahkan logic pembuatan Collection dari file `index.ts` ke dalam `User` class menggunakan **Static Factory Method**. Alih-alih menulis boilerplate code berulang-ulang (`new Collection<User, UserProps>(url, deserialize)`), instruktur membuat method `User.buildUserCollection()` yang meng-encapsulate seluruh logic tersebut. Ini mengikuti **Factory Method Pattern** dari Design Patterns, di mana sebuah class bertanggung jawab membuat instance dari objek lain (Collection).

## 2. Visualisasi Konsep

### Tabel: Sebelum vs Sesudah Refactoring

| Aspek | ❌ SEBELUM (di index.ts) | ✅ SESUDAH (di User.ts) |
|-------|------------------------|------------------------|
| **Lokasi Logic** | Di file konsumen (index.ts) | Di dalam User class |
| **Boilerplate** | Banyak (import, type args, function) | Minimal (satu panggilan method) |
| **Reusability** | Harus copy-paste setiap kali buat collection | Panggil `User.buildUserCollection()` |
| **Encapsulation** | Logic tersebar di mana-mana | Logic terkonsentrasi di User |
| **Kode** | `new Collection<User, UserProps>(url, fn)` | `User.buildUserCollection()` |

### Diagram: Factory Method Pattern

```
┌─────────────────────────────────────────────────────────────────────────┐
│              FACTORY METHOD PATTERN - IMPLEMENTATION                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  📚 DESIGN PATTERN CONCEPT:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Factory Method Pattern:                                         │   │
│  │  "Define an interface for creating an object, but let subclasses │   │
│  │   decide which class to instantiate."                            │   │
│  │                                                                  │   │
│  │  Dalam konteks ini:                                              │   │
│  │  • User class = Factory                                          │   │
│  │  • Collection = Product yang dibuat                             │   │
│  │  • buildUserCollection() = Factory Method                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ❌ SEBELUM (Boilerplate di Consumer Code):                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // index.ts                                                      │   │
│  │  import { Collection } from './Collection';                     │   │
│  │  import { User, UserProps } from './User';                      │   │
│  │                                                                  │   │
│  │  const userCollection = new Collection<User, UserProps>(        │   │
│  │    'http://localhost:3000/users',                               │   │
│  │    (json: UserProps) => User.buildUser(json)  ⚠️ Repetitive    │   │
│  │  );                                                              │   │
│  │                                                                  │   │
│  │  // Masalah:                                                      │   │
│  │  // 1. Harus import Collection, User, UserProps                 │   │
│  │  // 2. Harus specify types <User, UserProps>                    │   │
│  │  // 3. Harus define deserialize function                        │   │
│  │  // 4. Harus pass URL                                            │   │
│  │  // 5. Jika butuh collection lain, harus ulang semuanya!        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ✅ SESUDAH (Factory Method di User Class):                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // User.ts                                                       │   │
│  │  import { Collection } from './Collection';                     │   │
│  │  import { UserProps } from './User';                            │   │
│  │                                                                  │   │
│  │  export class User extends Model<UserProps> {                   │   │
│  │    static rootUrl = 'http://localhost:3000/users';              │   │
│  │                                                                  │   │
│  │    // ⭐ FACTORY METHOD - Membuat Collection                   │   │
│  │    static buildUserCollection(): Collection<User, UserProps> {  │   │
│  │      return new Collection<User, UserProps>(                    │   │
│  │        this.rootUrl,  ⭐ Reuse URL dari class                   │   │
│  │        (json: UserProps) => User.buildUser(json)  ⭐ Deserialize │   │
│  │      );                                                          │   │
│  │    }                                                             │   │
│  │  }                                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🎯 PENGGUNAAN (Sangat Simple!):                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // index.ts                                                      │   │
│  │  import { User } from './User';  ⭐ Cuma import User!           │   │
│  │                                                                  │   │
│  │  const userCollection = User.buildUserCollection();  ⭐ One line!│   │
│  │                                                                  │   │
│  │  userCollection.on('change', () => {                            │   │
│  │    console.log('Users:', userCollection.models);                │   │
│  │  });                                                             │   │
│  │                                                                  │   │
│  │  userCollection.fetch();  ⭐ Done!                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: Static Method Lifecycle

```
┌─────────────────────────────────────────────────────────────────────────┐
│           STATIC METHOD EXECUTION FLOW                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1️⃣ CALL:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  User.buildUserCollection()                                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  2️⃣ EXECUTE:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  static buildUserCollection(): Collection<User, UserProps> {    │   │
│  │    return new Collection<User, UserProps>(                      │   │
│  │      this.rootUrl,                                              │   │
│  │      (json: UserProps) => User.buildUser(json)                  │   │
│  │    );                                                            │   │
│  │  }                                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  3️⃣ RETURN:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Collection<User, UserProps> {                                 │   │
│  │    models: User[] = [],                                         │   │
│  │    rootUrl: 'http://localhost:3000/users',                      │   │
│  │    deserialize: (json: UserProps) => User.buildUser(json)      │   │
│  │  }                                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  4️⃣ USE:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  userCollection.fetch()  → Fetch data dari API                 │   │
│  │  userCollection.models  → Array of User instances              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Visualisasi: Reuse Class Property

```
┌─────────────────────────────────────────────────────────────────────────┐
│            STATIC PROPERTY REUSE dalam Factory Method                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  📝 DEFINISI STATIC PROPERTY:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  export class User extends Model<UserProps> {                   │   │
│  │    static rootUrl = 'http://localhost:3000/users';  ⭐ Static  │   │
│  │    //                                                     │   │
│  │    // ^ 'static' berarti property ada di CLASS, bukan instance │   │
│  │  }                                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🔍 CARA AKSES:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Dari instance:                                                │   │
│  │  const user = User.buildUser({ name: 'John' });                 │   │
│  │  user.rootUrl  // ❌ ERROR! rootUrl tidak ada di instance       │   │
│  │                                                                  │   │
│  │  // Dari class:                                                   │   │
│  │  User.rootUrl  // ✅ OK! 'http://localhost:3000/users'          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  💡 MANFAAT DI FACTORY METHOD:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  static buildUserCollection(): Collection<User, UserProps> {    │   │
│  │    return new Collection<User, UserProps>(                      │   │
│  │      this.rootUrl,  ⭐ Akses static property via 'this'        │   │
│  │      (json: UserProps) => User.buildUser(json)                  │   │
│  │    );                                                            │   │
│  │  }                                                               │   │
│  │                                                                  │   │
│  │  // Note: 'this' dalam static context mengacu ke CLASS本身      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🎯 KEUNTUNGAN:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Single Source of Truth                                       │   │
│  │     • URL didefinisikan sekali di static property               │   │
│  │     • Tidak perlu hardcode di multiple places                   │   │
│  │                                                                  │   │
│  │  2. Easy to Change                                               │   │
│  │     • Ubah URL di satu tempat, semua factory method terupdate   │   │
│  │                                                                  │   │
│  │  3. Consistency                                                  │   │
│  │     • Semua instance Collection menggunakan URL yang sama       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Identifikasi Masalah di index.ts

Instruktur melihat kode berikut di `index.ts`:

```typescript
// index.ts
import { Collection } from './models/Collection';
import { User, UserProps } from './models/User';

const userCollection = new Collection<User, UserProps>(
  'http://localhost:3000/users',
  (json: UserProps) => User.buildUser(json)
);
```

**Masalah:**
- Terlalu banyak boilerplate code
- Harus specify types `<User, UserProps>`
- Harus define deserialize function
- URL hard-coded
- Tidak DRY (Don't Repeat Yourself)

### Langkah 2: Pindahkan Logic ke User.ts

Instruktur memutuskan untuk memindahkan logic ke dalam `User` class:

**Alasan:**
- User class adalah "Domain Expert" untuk User-related objects
- User sudah tahu URL-nya (`static rootUrl`)
- User sudah tahu cara deserialize (`User.buildUser()`)
- Lebih encapsulated

### Langkah 3: Import Collection di User.ts

```typescript
// User.ts
import { Collection } from './Collection';
import { UserProps } from './User';

export class User extends Model<UserProps> {
  static rootUrl = 'http://localhost:3000/users';

  // ... existing code
}
```

**Catatan:**
- Import `Collection` dari module yang sesuai
- Import `UserProps` untuk type annotation
- Static property `rootUrl` sudah ada sebelumnya

### Langkah 4: Tambahkan Static Factory Method

Instruktur menambahkan method `buildUserCollection()`:

```typescript
export class User extends Model<UserProps> {
  static rootUrl = 'http://localhost:3000/users';

  // ⭐ FACTORY METHOD
  static buildUserCollection(): Collection<User, UserProps> {
    return new Collection<User, UserProps>(
      this.rootUrl,  // Reuse static property
      (json: UserProps) => User.buildUser(json)  // Deserialize function
    );
  }

  // ... existing code
}
```

**Anatomi Method:**

| Bagian | Penjelasan |
|--------|------------|
| `static` | Method milik class, bukan instance |
| `buildUserCollection` | Nama method (descriptive) |
| `: Collection<User, UserProps>` | Return type annotation |
| `return new Collection<...>()` | Membuat & mengembalikan Collection instance |
| `this.rootUrl` | Menggunakan static property untuk URL |
| `(json: UserProps) => ...` | Deserialize function untuk convert JSON → User |

### Langkah 5: Hapus Boilerplate dari index.ts

```typescript
// ❌ DELETE semua ini
import { Collection } from './models/Collection';
import { User, UserProps } from './models/User';

const userCollection = new Collection<User, UserProps>(
  'http://localhost:3000/users',
  (json: UserProps) => User.buildUser(json)
);

// ✅ GANTI dengan ini
import { User } from './models/User';

const userCollection = User.buildUserCollection();
```

**Perbandingan:**

| Aspek | Sebelum | Sesudah |
|-------|---------|---------|
| Imports | 3 imports (Collection, User, UserProps) | 1 import (User) |
| Lines of Code | 5 lines | 1 line |
| Types to Specify | `<User, UserProps>` | None (implicit) |
| URL | Hard-coded | Reused from class |
| Deserialize Function | Explicit | Hidden in factory |

### Langkah 6: Testing di Browser

Instruktur menguji implementation:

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
- ✅ Collection berhasil dibuat
- ✅ Fetch berhasil mengambil data
- ✅ Deserialization bekerja dengan baik
- ✅ Semua users ada di `models` array

### Langkah 7: Review Design Pattern

Instruktur menekankan bahwa ini adalah **Factory Method Pattern**:

**Dari Context7 Documentation:**

> **Factory Method Pattern** provides an interface for creating objects in a superclass while allowing subclasses to alter the type of objects created. Rather than instantiating classes directly throughout your code, you define an abstract creator class with a factory method that subclasses override to produce specific product types.

**Dalam konteks kita:**
- **Creator (Factory)**: `User` class
- **Factory Method**: `User.buildUserCollection()`
- **Product**: `Collection<User, UserProps>`
- **Benefit**: Decouple collection creation logic from consumer code

### Langkah 8: Refactor untuk Models Lain (Hypothetical)

Instruktur menunjukkan pattern ini bisa diterapkan ke model lain:

```typescript
// BlogPost.ts (hypothetical)
export class BlogPost extends Model<PostProps> {
  static rootUrl = 'http://localhost:3000/posts';

  static buildPostCollection(): Collection<BlogPost, PostProps> {
    return new Collection<BlogPost, PostProps>(
      this.rootUrl,
      (json: PostProps) => BlogPost.buildPost(json)
    );
  }
}

// Image.ts (hypothetical)
export class Image extends Model<ImageProps> {
  static rootUrl = 'http://localhost:3000/images';

  static buildImageCollection(): Collection<Image, ImageProps> {
    return new Collection<Image, ImageProps>(
      this.rootUrl,
      (json: ImageProps) => Image.buildImage(json)
    );
  }
}

// Usage
const posts = BlogPost.buildPostCollection();
const images = Image.buildImageCollection();
```

**Pattern yang Konsisten:**
1. Setiap Model punya static `rootUrl`
2. Setiap Model punya static `build[Model]Collection()`
3. Factory method meng-encapsulate collection creation logic
4. Consumer code sangat clean: `User.buildUserCollection()`

## 4. Bedah Kode & Error

### Kode Lengkap User.ts (dengan Factory Method):

```typescript
// User.ts
import { Axios } from 'axios';
import { Model } from './Model';
import { Collection } from './Collection';
import { Attributes } from './Attributes';
import { Eventing } from './Eventing';
import { ApiSync } from './ApiSync';

export interface UserProps {
  id?: number;
  name?: string;
  age?: number;
}

// ⭐ STATIC PROPERTY - URL untuk API
export class User extends Model<UserProps> {
  static rootUrl = 'http://localhost:3000/users';

  // ⭐ FACTORY METHOD - Membuat Collection
  static buildUserCollection(): Collection<User, UserProps> {
    return new Collection<User, UserProps>(
      this.rootUrl,  // Reuse static property
      (json: UserProps) => User.buildUser(json)  // Deserialize function
    );
  }

  // Constructor tetap sama
  constructor(attributes: UserProps) {
    super(
      new Attributes<UserProps>(attributes),
      new Eventing(),
      new ApiSync<UserProps>(User.rootUrl)
    );
  }
}
```

### Kode Lengkap Collection.ts (Generic):

```typescript
// Collection.ts
import axios, { AxiosResponse } from 'axios';
import { Eventing } from './Eventing';

type Callback = () => void;

export class Collection<T, K> {
  public models: T[] = [];
  public events: Eventing = new Eventing();

  constructor(
    public rootUrl: string,
    private deserialize: (value: K) => T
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
        response.data.forEach((value: K) => {
          const model = this.deserialize(value);
          this.models.push(model);
        });

        this.trigger('change');
      });
  }
}
```

### Penggunaan di index.ts (Clean!):

```typescript
// index.ts
import { User } from './models/User';

// ⭐ Satu line untuk membuat collection!
const userCollection = User.buildUserCollection();

// Setup event listener
userCollection.on('change', () => {
  console.log('Collection:', userCollection);
  console.log('Models:', userCollection.models);

  // Access specific users
  userCollection.models.forEach(user => {
    console.log(`User: ${user.get('name')}, Age: ${user.get('age')}`);
  });
});

// Fetch data dari API
userCollection.fetch();
```

### Error yang Mungkin Terjadi:

**Error 1: Lupa Import Collection di User.ts**

```typescript
// ❌ ERROR
// User.ts
// export class User extends Model<UserProps> {
//   static buildUserCollection(): Collection<User, UserProps> {
//     return new Collection<User, UserProps>(...);  // Error: Cannot find name 'Collection'
//   }
// }

// ✅ FIX
import { Collection } from './Collection';

export class User extends Model<UserProps> {
  static buildUserCollection(): Collection<User, UserProps> {
    return new Collection<User, UserProps>(...);  // OK
  }
}
```

**Error 2: Salah Return Type**

```typescript
// ❌ ERROR
static buildUserCollection(): Collection {
  // Error: Generic type 'Collection<T, K>' requires 2 type argument(s)
  return new Collection(...);
}

// ✅ FIX
static buildUserCollection(): Collection<User, UserProps> {
  return new Collection<User, UserProps>(...);  // Specify types
}
```

**Error 3: Lupa Return Statement**

```typescript
// ❌ ERROR
static buildUserCollection(): Collection<User, UserProps> {
  new Collection<User, UserProps>(
    this.rootUrl,
    (json: UserProps) => User.buildUser(json)
  );
  // Error: A function whose declared type is not 'void' must return a value
}

// ✅ FIX
static buildUserCollection(): Collection<User, UserProps> {
  return new Collection<User, UserProps>(  // Add return!
    this.rootUrl,
    (json: UserProps) => User.buildUser(json)
  );
}
```

**Error 4: Salah Type di Deserialize Function**

```typescript
// ❌ ERROR
static buildUserCollection(): Collection<User, UserProps> {
  return new Collection<User, UserProps>(
    this.rootUrl,
    (json: UserProps) => json  // Error: Type 'UserProps' is not assignable to type 'User'
  );
}

// ✅ FIX
static buildUserCollection(): Collection<User, UserProps> {
  return new Collection<User, UserProps>(
    this.rootUrl,
    (json: UserProps) => User.buildUser(json)  // Convert to User instance
  );
}
```

**Error 5: Mengakses Static Property dari Instance**

```typescript
// ❌ ERROR
const user = User.buildUser({ name: 'John' });
console.log(user.rootUrl);  // Error: Property 'rootUrl' does not exist on type 'User'

// ✅ FIX
console.log(User.rootUrl);  // OK - access from class, not instance
```

**Error 6: Tidak Ada Static Property rootUrl**

```typescript
// ❌ ERROR
export class User extends Model<UserProps> {
  // Lupa define static rootUrl

  static buildUserCollection(): Collection<User, UserProps> {
    return new Collection<User, UserProps>(
      this.rootUrl,  // Error: Property 'rootUrl' does not exist on type 'typeof User'
      (json: UserProps) => User.buildUser(json)
    );
  }
}

// ✅ FIX
export class User extends Model<UserProps> {
  static rootUrl = 'http://localhost:3000/users';  // Define static property

  static buildUserCollection(): Collection<User, UserProps> {
    return new Collection<User, UserProps>(
      this.rootUrl,  // OK
      (json: UserProps) => User.buildUser(json)
    );
  }
}
```

### Contoh Pattern untuk Model Lain:

```typescript
// BlogPost.ts
import { Collection } from './Collection';
import { Model } from './Model';

export interface PostProps {
  id?: number;
  title?: string;
  content?: string;
}

export class BlogPost extends Model<PostProps> {
  static rootUrl = 'http://localhost:3000/posts';

  // ⭐ FACTORY METHOD untuk BlogPost
  static buildPostCollection(): Collection<BlogPost, PostProps> {
    return new Collection<BlogPost, PostProps>(
      this.rootUrl,
      (json: PostProps) => BlogPost.buildPost(json)
    );
  }

  static buildPost(props: PostProps): BlogPost {
    return new BlogPost(props);
  }
}

// Image.ts
import { Collection } from './Collection';
import { Model } from './Model';

export interface ImageProps {
  id?: number;
  url?: string;
  caption?: string;
}

export class Image extends Model<ImageProps> {
  static rootUrl = 'http://localhost:3000/images';

  // ⭐ FACTORY METHOD untuk Image
  static buildImageCollection(): Collection<Image, ImageProps> {
    return new Collection<Image, ImageProps>(
      this.rootUrl,
      (json: ImageProps) => Image.buildImage(json)
    );
  }

  static buildImage(props: ImageProps): Image {
    return new Image(props);
  }
}

// Usage di Consumer Code
import { BlogPost } from './models/BlogPost';
import { Image } from './models/Image';

const posts = BlogPost.buildPostCollection();
const images = Image.buildImageCollection();

posts.on('change', () => {
  console.log('Posts loaded:', posts.models.length);
});

images.on('change', () => {
  console.log('Images loaded:', images.models.length);
});

posts.fetch();
images.fetch();
```

### Testing Scenarios:

**Scenario 1: Basic Fetch**

```typescript
const users = User.buildUserCollection();

users.on('change', () => {
  console.log(`Total users: ${users.models.length}`);
  // Output: Total users: 3
});

users.fetch();
```

**Scenario 2: Access Individual Users**

```typescript
const users = User.buildUserCollection();

users.on('change', () => {
  users.models.forEach(user => {
    console.log(`User ID: ${user.get('id')}`);
    console.log(`Name: ${user.get('name')}`);
    console.log(`Age: ${user.get('age')}`);
  });
});

users.fetch();

// Output:
// User ID: 1
// Name: John
// Age: 30
// User ID: 2
// Name: Jane
// Age: 25
// ...
```

**Scenario 3: Multiple Collections**

```typescript
const users = User.buildUserCollection();
const posts = BlogPost.buildPostCollection();
const images = Image.buildImageCollection();

// Setup listeners
users.on('change', () => console.log('Users updated!'));
posts.on('change', () => console.log('Posts updated!'));
images.on('change', () => console.log('Images updated!'));

// Fetch all data
users.fetch();
posts.fetch();
images.fetch();

// Output:
// Users updated!
// Posts updated!
// Images updated!
```

## Ringkasan

| Konsep | Penjelasan |
|--------|------------|
| **Factory Method Pattern** | Design pattern untuk membuat objek melalui method, bukan direct instantiation |
| **Static Factory Method** | Method static di class yang bertugas membuat instance dari class lain |
| **Encapsulation** | Menyembunyikan complexity collection creation di dalam User class |
| **Static Property Reuse** | `this.rootUrl` mengacu pada static property di class |
| **Single Responsibility** | User class bertanggung jawab atas User-related object creation |
| **DRY Principle** | Don't Repeat Yourself - logic ditulis sekali, dipakai di mana-mana |

**Key Takeaways:**
1. ✅ Factory Method Pattern diterapkan dengan static method di User class
2. ✅ `User.buildUserCollection()` meng-encapsulate collection creation logic
3. ✅ Static property `rootUrl` di-reuse dalam factory method
4. ✅ Consumer code menjadi sangat clean (1 line vs 5 lines)
5. ✅ Pattern ini reusable untuk model lain (BlogPost, Image, dll)
6. ✅ Mengikuti Design Pattern best practices dari Context7
7. ✅ Lebih maintainable dan scalable

**Benefits:**
- **Cleaner API**: `User.buildUserCollection()` vs `new Collection<User, UserProps>(...)`
- **Encapsulation**: Logic tersembunyi di dalam User class
- **Reusability**: Pattern bisa diterapkan ke model lain
- **Maintainability**: Perubahan logic cukup di satu tempat
- **Type Safety**: TypeScript masih memvalidasi semua types

---

*Video ini menyelesaikan refactoring collection creation menggunakan Factory Method Pattern. Next step: Melanjutkan ke materi berikutnya (kemungkinan tentang View/HTML rendering).*
