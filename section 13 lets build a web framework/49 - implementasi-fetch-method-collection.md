# Implementasi Fetch Method di Collection

## 1. Inti Pembahasan (TL;DR)

Instruktur mengimplementasikan **method `fetch()`** di class `Collection` yang melakukan HTTP GET request ke root URL (misalnya `http://localhost:3000/users`) untuk mengambil semua data users dari JSON Server. Response berupa array of objects yang kemudian di-loop dan di-convert menjadi `User` instances menggunakan `User.buildUser()`. Setiap User instance di-push ke `models` array, dan kemudian trigger event 'change' untuk memberitahu aplikasi bahwa data sudah siap.

## 2. Visualisasi Konsep

### Tabel: Fetch Method Flow

| Step | Action | Description |
|------|--------|-------------|
| **1** | Manual test dengan Axios | Melihat struktur response dari JSON Server |
| **2** | Constructor dengan rootUrl | Menerima URL endpoint secara dinamis |
| **3** | axios.get(rootUrl) | HTTP GET request ke endpoint |
| **4** | .then() dengan response | Menerima AxiosResponse dengan data |
| **5** | forEach loop | Iterate setiap object di response.data |
| **6** | User.buildUser() | Convert object jadi User instance |
| **7** | models.push() | Simpan User ke array |
| **8** | trigger('change') | Notify listeners bahwa data ready |

### Diagram: Alur Fetch Method

```
┌─────────────────────────────────────────────────────────────────────────┐
│                  FETCH METHOD IMPLEMENTATION FLOW                        │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  🧪 LANGKAH 1: MANUAL TEST DENGAN AXIOS                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // index.ts - Test code untuk melihat response structure     │   │
│  │  import axios, { AxiosResponse } from 'axios';                │   │
│  │                                                                  │   │
│  │  axios.get('http://localhost:3000/users')                      │   │
│  │    .then((response: AxiosResponse) => {                        │   │
│  │      console.log(response.data);                                │   │
│  │    });                                                           │   │
│  │                                                                  │   │
│  │  // Output di console:                                          │   │
│  │  [                                                              │   │
│  │    { id: 1, name: "John", age: 30 },                           │   │
│  │    { id: 2, name: "Jane", age: 25 },                           │   │
│  │    { id: 3, name: "Bob", age: 40 }                             │   │
│  │  ]                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🏗️ LANGKAH 2: UPDATE COLLECTION CLASS                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  import axios, { AxiosResponse } from 'axios';                 │   │
│  │  import { User } from './User';                                 │   │
│  │  import { UserProps } from './User';                            │   │
│  │                                                                  │   │
│  │  export class Collection {                                      │   │
│  │    public models: User[] = [];                                  │   │
│  │    public events: Eventing = new Eventing();                    │   │
│  │                                                                  │   │
│  │    // ⭐ NEW: Constructor dengan rootUrl                        │   │
│  │    constructor(public rootUrl: string) {}                       │   │
│  │                                                                  │   │
│  │    on(eventName: string, callback: Callback): void {            │   │
│  │      return this.events.on(eventName, callback);                │   │
│  │    }                                                             │   │
│  │                                                                  │   │
│  │    trigger(eventName: string): void {                            │   │
│  │      return this.events.trigger(eventName);                     │   │
│  │    }                                                             │   │
│  │                                                                  │   │
│  │    // ⭐ NEW: Fetch method                                      │   │
│  │    fetch(): void {                                               │   │
│  │      axios.get(this.rootUrl)                                    │   │
│  │        .then((response: AxiosResponse) => {                      │   │
│  │          // Convert JSON ke User instances                      │   │
│  │          response.data.forEach((value: UserProps) => {          │   │
│  │            const user = User.buildUser(value);                  │   │
│  │            this.models.push(user);                              │   │
│  │          });                                                     │   │
│  │                                                                  │   │
│  │          // Trigger event                                       │   │ │
│  │          this.trigger('change');                                │   │
│  │        });                                                       │   │
│  │    }                                                             │   │
│  │  }                                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🔁 LANGKAH 3: PENGGUNAAN DI INDEX.TS                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  import { Collection } from './models/Collection';             │   │
│  │                                                                  │   │
│  │  // Buat collection instance dengan root URL                   │   │
│  │  const collection = new Collection(                             │   │
│  │    'http://localhost:3000/users'  ⭐ Dynamic URL                │   │
│  │  );                                                              │   │
│  │                                                                  │   │
│  │  // Setup event handler untuk menunggu fetch selesai           │   │
│  │  collection.on('change', () => {                                │   │
│  │    console.log('Collection changed:', collection);             │   │
│  │    console.log('Total users:', collection.models.length);      │   │
│  │                                                                  │   │
│  │    // Iterate dan display semua users                          │   │
│  │    collection.models.forEach(user => {                          │   │
│  │      console.log(`- ${user.get('name')} (${user.get('age')})`); │   │
│  │    });                                                           │   │
│  │  });                                                             │   │
│  │                                                                  │   │
│  │  // Fetch semua users dari server                              │   │
│  │  collection.fetch();                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ✅ OUTPUT DI CONSOLE:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Collection changed: Collection {                              │   │
│  │    models: [                                                    │   │
│  │      User { attributes: { id: 1, name: "John", age: 30 } },    │   │
│  │      User { attributes: { id: 2, name: "Jane", age: 25 } },    │   │
│  │      User { attributes: { id: 3, name: "Bob", age: 40 } }      │   │
│  │    ],                                                           │   │
│  │    events: Eventing { ... }                                     │   │
│  │  }                                                              │   │
│  │  Total users: 3                                                │   │
│  │  - John (30)                                                    │   │
│  │  - Jane (25)                                                    │   │
│  │  - Bob (40)                                                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: Data Transformation Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│              DATA TRANSFORMATION: JSON → USER INSTANCES                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1️⃣ JSON SERVER RESPONSE (Raw JSON):                                    │
│     [                                                                 │
│       { "id": 1, "name": "John", "age": 30 },                         │
│       { "id": 2, "name": "Jane", "age": 25 },                         │
│       { "id": 3, "name": "Bob", "age": 40 }                           │
│     ]                                                                 │
│                              │                                          │
│                              ▼                                          │
│  2️⃣ AXIOS RESPONSE (response.data):                                   │
│     response.data: Array<UserProps>                                    │
│     [                                                                 │
│       { id: 1, name: "John", age: 30 },    // UserProps #1            │
│       { id: 2, name: "Jane", age: 25 },    // UserProps #2            │
│       { id: 3, name: "Bob", age: 40 }      // UserProps #3            │
│     ]                                                                 │
│                              │                                          │
│                              ▼                                          │
│  3️⃣ FOR EACH LOOP:                                                      │
│     response.data.forEach((value: UserProps) => {                       │
│       // value = { id: 1, name: "John", age: 30 }                      │
│       const user = User.buildUser(value);  ⭐ Convert to User          │
│       this.models.push(user);         ⭐ Add to array                  │
│     })                                                                 │
│                              │                                          │
│                              ▼                                          │
│  4️⃣ USER INSTANCES (collection.models):                                │
│     [                                                                 │
│       User {                                                         │
│         attributes: Attributes {                                      │
│           data: { id: 1, name: "John", age: 30 }                     │
│         },                                                            │
│         events: Eventing { },                                         │
│         sync: ApiSync { }                                             │
│       },                                                              │
│       User {                                                         │
│         attributes: Attributes {                                      │
│           data: { id: 2, name: "Jane", age: 25 }                     │
│         },                                                            │
│         events: Eventing { },                                         │
│         sync: ApiSync { }                                             │
│       },                                                              │
│       User {                                                         │
│         attributes: Attributes {                                      │
│           data: { id: 3, name: "Bob", age: 40 }                      │
│         },                                                            │
│         events: Eventing { },                                         │
│         sync: ApiSync { }                                             │
│       }                                                               │
│     ]                                                                 │
│                              │                                          │
│                              ▼                                          │
│  5️⃣ TRIGGER CHANGE EVENT:                                               │
│     this.trigger('change');  ⭐ Notify listeners                      │
│                                                                         │
│     Result:                                                           │
│     collection.on('change', callback) dijalankan                      │
│     UI bisa render users sekarang karena data ready                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Visualisasi: Constructor Parameter Properties

```
┌─────────────────────────────────────────────────────────────────────────┐
│            CONSTRUCTOR PARAMETER PROPERTIES: rootUrl                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ✅ PENDEKATAN YANG DIPAKAI:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  export class Collection {                                      │   │
│  │    constructor(public rootUrl: string) {}  ⭐ Parameter Props   │   │
│  │                                                                  │   │
│  │    fetch(): void {                                               │   │
│  │      axios.get(this.rootUrl)  ✅ Bisa akses langsung            │   │
│  │        .then(response => { ... });                               │   │
│  │    }                                                             │   │
│  │  }                                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🔍 APA YANG TERJADI:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  constructor(public rootUrl: string) {}                        │   │
│  │                                                                  │   │
│  │  // TypeScript otomatis membuat dan meng-initialize:           │   │
│  │  public rootUrl: string;                                        │   │
│  │                                                                  │   │
│  │  // Dan di constructor body (implicit):                        │   │
│  │  this.rootUrl = rootUrl;                                       │   │
│  │                                                                  │   │
│  │  // Jadi bisa langsung pakai this.rootUrl                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ❌ JIKA TANPA PARAMETER PROPERTIES:                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  export class Collection {                                      │   │
│  │    public rootUrl: string;  // Declaration only                 │   │
│  │                                                                  │   │
│  │    constructor(rootUrl: string) {                              │   │
│  │      this.rootUrl = rootUrl;  // Manual assignment              │   │
│  │    }                                                             │   │
│  │  }                                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  📊 PERBANDINGAN:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Parameter Properties (dipakai)  | Manual (tidak dipakai)      │   │
│  │  --------------------------------|-------------------------------│   │
│  │  1 baris                        | 4 baris                       │   │
│  │  Lebih clean                    | Lebih verbose                 │   │
│  │  Auto-create & assign           | Manual create & assign        │   │
│  │  Less boilerplate                | More boilerplate              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Manual Test dengan Axios

Instruktur mulai dengan manual test untuk melihat struktur response:

```typescript
// index.ts - Test code
import axios, { AxiosResponse } from 'axios';

axios.get('http://localhost:3000/users')
  .then((response: AxiosResponse) => {
    console.log(response.data);
  });
```

**Output:**
```javascript
[
  { id: 1, name: "John", age: 30 },
  { id: 2, name: "Jane", age: 25 },
  { id: 3, name: "Bob", age: 40 }
]
```

**Tujuan Test:**
- Melihat struktur data dari JSON Server
- Memastikan data sesuai dengan `UserProps` interface
- Memahami cara parse response

### Langkah 2: Menambahkan Constructor dengan rootUrl

Instruktur menambahkan constructor dengan parameter properties:

```typescript
export class Collection {
  public models: User[] = [];
  public events: Eventing = new Eventing();

  // ⭐ Constructor dengan parameter properties
  constructor(public rootUrl: string) {}

  on(eventName: string, callback: Callback): void {
    return this.events.on(eventName, callback);
  }

  trigger(eventName: string): void {
    return this.events.trigger(eventName);
  }
}
```

**Kenapa Parameter Properties?**
- Lebih clean (1 baris vs 4 baris)
- Auto-create dan assign property
- Bisa langsung pakai `this.rootUrl`

**Dokumentasi TypeScript Context7:**
```typescript
// Contoh parameter properties
class Params {
  constructor(
    public readonly x: number,
    protected y: number,
    private z: number
  ) {
    // No body necessary
  }
}
```

### Langkah 3: Menambahkan Import

Instruktur menambahkan imports yang dibutuhkan:

```typescript
import axios, { AxiosResponse } from 'axios';
import { User } from './User';
import { UserProps } from './User';
import { Eventing } from './Eventing';
```

**Dependencies:**
- `axios`: Untuk HTTP request
- `AxiosResponse`: Untuk type annotation
- `User`: Untuk `User.buildUser()`
- `UserProps`: Untuk type annotation di forEach
- `Eventing`: Untuk events system

### Langkah 4: Implementasi fetch() Method

Instruktur mengimplementasikan fetch method:

```typescript
fetch(): void {
  axios.get(this.rootUrl)
    .then((response: AxiosResponse) => {
      // Loop setiap object di response.data
      response.data.forEach((value: UserProps) => {
        // Convert ke User instance
        const user = User.buildUser(value);
        
        // Add ke models array
        this.models.push(user);
      });

      // Trigger change event
      this.trigger('change');
    });
}
```

**Penjelasan Step-by-Step:**

1. **axios.get(this.rootUrl)**
   - HTTP GET request ke URL
   - Contoh: `http://localhost:3000/users`
   - Return Promise<AxiosResponse>

2. **.then((response: AxiosResponse) => { ... })**
   - Handle Promise ketika selesai
   - Response berisi data dari server
   - Type: AxiosResponse

3. **response.data.forEach((value: UserProps) => { ... })**
   - Iterate setiap object di array
   - `value` adalah object UserProps
   - Contoh: `{ id: 1, name: "John", age: 30 }`

4. **User.buildUser(value)**
   - Factory method dari User class
   - Create User instance dari UserProps
   - Return User dengan Attributes, Events, ApiSync

5. **this.models.push(user)**
   - Add User instance ke array
   - `models` akan berisi semua User instances

6. **this.trigger('change')**
   - Trigger event setelah loop selesai
   - Notify listeners bahwa data ready
   - Memungkinkan reactive UI updates

### Langkah 5: Testing Implementation

Instruktur menguji implementation di index.ts:

```typescript
// index.ts
import { Collection } from './models/Collection';

// Buat collection instance
const collection = new Collection('http://localhost:3000/users');

// Event handler
collection.on('change', () => {
  console.log('Collection changed:', collection);
  console.log('Total users:', collection.models.length);
});

// Fetch data
collection.fetch();
```

**Expected Output:**
```javascript
Collection changed: Collection {
  models: [
    User { attributes: { data: { id: 1, name: "John", age: 30 } } },
    User { attributes: { data: { id: 2, name: "Jane", age: 25 } } },
    User { attributes: { data: { id: 3, name: "Bob", age: 40 } } }
  ],
  events: Eventing { }
}
Total users: 3
```

### Langkah 6: Rencana Refactor ke Generic

Instruktur menyadari masalah:

**Masalah Saat Ini:**
```typescript
export class Collection {
  public models: User[] = [];  // Hanya untuk User!
  
  fetch(): void {
    response.data.forEach((value: UserProps) => {  // User-specific!
      const user = User.buildUser(value);  // Hardcoded User!
      this.models.push(user);
    });
  }
}
```

**Solusi Nanti (Generic):**
```typescript
export class Collection<T extends Model> {
  public models: T[] = [];  // Generic - bisa untuk apapun!
  
  fetch(): void {
    response.data.forEach((value) => {
      const model = new Model(value);  // Generic initialization
      this.models.push(model);
    });
  }
}
```

## 4. Bedah Kode & Error

### Kode Lengkap Collection.ts:

```typescript
// models/Collection.ts
import axios, { AxiosResponse } from 'axios';
import { User } from './User';
import { UserProps } from './User';
import { Eventing } from './Eventing';

type Callback = () => void;

export class Collection {
  public models: User[] = [];
  public events: Eventing = new Eventing();

  constructor(public rootUrl: string) {}

  on(eventName: string, callback: Callback): void {
    return this.events.on(eventName, callback);
  }

  trigger(eventName: string): void {
    return this.events.trigger(eventName);
  }

  fetch(): void {
    axios.get(this.rootUrl)
      .then((response: AxiosResponse) => {
        response.data.forEach((value: UserProps) => {
          const user = User.buildUser(value);
          this.models.push(user);
        });

        this.trigger('change');
      });
  }
}
```

### Error yang Mungkin Terjadi:

**Error 1: Missing Imports**
```typescript
// ❌ ERROR
export class Collection {
  fetch(): void {
    axios.get(this.rootUrl);  // Error: Cannot find name 'axios'
  }
}

// ✅ FIX
import axios, { AxiosResponse } from 'axios';

export class Collection {
  fetch(): void {
    axios.get(this.rootUrl);  // OK
  }
}
```

**Error 2: Wrong URL**
```typescript
// ❌ WRONG - Typo dalam URL
const collection = new Collection('http://localhost:3000/user');
// Should be 'users' (plural), bukan 'user'

// ✅ CORRECT
const collection = new Collection('http://localhost:3000/users');
```

**Error 3: Lupa Trigger Event**
```typescript
// ❌ WRONG - Tidak trigger event
fetch(): void {
  axios.get(this.rootUrl)
    .then((response: AxiosResponse) => {
      response.data.forEach((value: UserProps) => {
        const user = User.buildUser(value);
        this.models.push(user);
      });
      // ⚠️ Lupa trigger('change')!
    });
}

// ✅ CORRECT
fetch(): void {
  axios.get(this.rootUrl)
    .then((response: AxiosResponse) => {
      response.data.forEach((value: UserProps) => {
        const user = User.buildUser(value);
        this.models.push(user);
      });
      
      this.trigger('change');  // ⭐ Jangan lupa!
    });
}
```

**Error 4: Event Handler Sebelum Fetch**
```typescript
// ❌ WRONG - Fetch sebelum setup event handler
const collection = new Collection('http://localhost:3000/users');
collection.fetch();  // Fetch dulu
collection.on('change', () => {  // Event handler terlambat!
  console.log('Changed!');
});

// ✅ CORRECT - Setup event handler dulu
const collection = new Collection('http://localhost:3000/users');
collection.on('change', () => {  // Setup dulu
  console.log('Changed!');
});
collection.fetch();  // Fetch kemudian
```

**Error 5: forEach Return Value**
```typescript
// ⚠️ POTENTIAL ISSUE
response.data.forEach((value: UserProps) => {
  const user = User.buildUser(value);
  this.models.push(user);
  // forEach tidak return apa-apa
});
this.trigger('change');  // OK, tapi forEach async?

// ✅ Lebih jelas dengan for...of
for (const value of response.data) {
  const user = User.buildUser(value);
  this.models.push(user);
}
this.trigger('change');
```

### Contoh Penggunaan Lengkap:

```typescript
// index.ts
import { Collection } from './models/Collection';

// Buat collection
const users = new Collection('http://localhost:3000/users');

// Setup event handler untuk rendering
users.on('change', () => {
  console.log('=== Users Loaded ===');
  console.log(`Total: ${users.models.length} users\n`);

  // Display semua users
  users.models.forEach((user, index) => {
    console.log(`${index + 1}. ${user.get('name')}`);
    console.log(`   Age: ${user.get('age')}`);
    console.log(`   ID: ${user.get('id')}`);
    console.log();
  });

  // Contoh: Find user tertentu
  const john = users.models.find(u => u.get('name') === 'John');
  if (john) {
    console.log('Found John!');
    john.set({ age: 31 });  // Update data
  }
});

// Fetch semua users
users.fetch();
```

## Ringkasan

| Konsep | Penjelasan |
|--------|------------|
| **fetch() Method** | HTTP GET request ke root URL untuk ambil semua data |
| **Constructor** | Parameter properties untuk rootURL |
| **axios.get()** | Promise-based HTTP request |
| **forEach Loop** | Iterate response.data dan convert ke User instances |
| **User.buildUser()** | Factory method untuk create User instance |
| **models.push()** | Add User instance ke array |
| **trigger('change')** | Notify listeners setelah data ready |
| **Event Handling** | collection.on('change') untuk reactive updates |

**Key Takeaways:**
1. ✅ Fetch ambil semua data dari server dalam satu request
2. ✅ Convert JSON array ke User instances dengan User.buildUser()
3. ✅ Simpan semua instances di models array
4. ✅ Trigger 'change' event untuk notify listeners
5. ✅ Constructor dengan parameter properties untuk rootUrl
6. ✅ Event-based approach untuk reactive UI updates
7. ⚠️ Masih User-specific - akan di-refactor ke generic

---

*Video ini menyelesaikan implementasi fetch method. Next step: refactor ke generic Collection<T>.*
