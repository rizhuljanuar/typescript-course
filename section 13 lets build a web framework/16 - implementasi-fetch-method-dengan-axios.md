# Implementasi Fetch Method dengan Axios

## 1. Inti Pembahasan (TL;DR)

Kita mulai mengimplementasikan **fetch method** di User class untuk mengambil user data dari JSON Server. **Update UserProps interface** ditambahkan `id?: number` - optional karena user baru belum punya ID. Fetch method membuat HTTP GET request ke `/users/:id` menggunakan Axios, lalu mengupdate user data dengan `response.data` yang berisi user data lengkap dari server. Import Axios dan `AxiosResponse` type dari library axios. URL dibuat dengan **template literals** untuk inject ID secara dinamis.

## 2. Visualisasi Konsep (Fetch Implementation)

### UserProps Interface Update

```
┌─────────────────────────────────────────────────────────────────┐
│           USERPROPS INTERFACE: ADD ID PROPERTY                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  BEFORE UPDATE:                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  interface UserProps {                                  │   │
│  │    name?: string;                                       │   │
│  │    age?: number;                                        │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  AFTER UPDATE:                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  interface UserProps {                                  │   │
│  │    id?: number;      ← ✅ NEW! Optional ID              │   │
│  │    name?: string;                                       │   │
│  │    age?: number;                                        │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  KENAPA OPTIONAL (id?)?:                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  1. User baru (unsaved):                                │   │
│  │     const user = new User({ name: 'Budi' })             │   │
│  │     // data = { name: 'Budi' }                          │   │
│  │     // id = undefined (belum di-generate server)        │   │
│  │                                                         │   │
│  │  2. User setelah di-save/fetch:                         │   │
│  │     user.save() atau User.fetch(1)                      │   │
│  │     // data = { id: 1, name: 'Budi' }                   │   │
│  │     // id = 1 (sudah ada value)                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Fetch Method Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│              FETCH METHOD EXECUTION FLOW                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  STEP 1: User Instance dengan ID                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  const user = new User({ id: 1, name: 'Old' });         │   │
│  │  // user.data = { id: 1, name: 'Old' }                  │   │
│  │                                                         │   │
│  │  user.fetch();  ← Panggil fetch method                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 2: Build URL dengan Template Literals                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  const url = `http://localhost:3000/users/${            │   │
│  │    this.get('id')                                       │   │
│  │  }`;                                                    │   │
│  │                                                         │   │
│  │  // Jika id = 1:                                        │   │
│  │  // url = "http://localhost:3000/users/1"               │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 3: Axios GET Request                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  axios.get(url)                                         │   │
│  │    .then((response: AxiosResponse) => {                 │   │
│  │      // Handle response                                 │   │
│  │    })                                                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 4: JSON Server Response                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Response dari server:                                  │   │
│  │  {                                                      │   │
│  │    "id": 1,                                             │   │
│  │    "name": "Updated Name",  ← Data terbaru dari server  │   │
│  │    "age": 25                                            │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 5: Update User Data                                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  this.set(response.data);                               │   │
│  │                                                         │   │
│  │  // user.data sekarang:                                 │   │
│  │  {                                                      │   │
│  │    id: 1,                                               │   │
│  │    name: "Updated Name",  ← Updated!                    │   │
│  │    age: 25                                              │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Template Literals untuk URL Dinamis

```
┌─────────────────────────────────────────────────────────────────┐
│          TEMPLATE LITERALS: DYNAMIC URL BUILDING                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  SYNTAX:                                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  `http://localhost:3000/users/${this.get('id')}`         │   │
│  │  ───────────────────────────┬─────────────────           │   │
│  │                             └─ Template literal          │   │
│  │  Backticks (`) instead of quotes                         │   │
│  │  ${expression} untuk inject values                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  CONCRETE EXAMPLES:                                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  User 1:                                                 │   │
│  │  this.get('id') = 1                                      │   │
│  │  URL = `http://localhost:3000/users/${1}`                │   │
│  │  Result: "http://localhost:3000/users/1"                 │   │
│  │                                                         │   │
│  │  User 2:                                                 │   │
│  │  this.get('id') = 5                                      │   │
│  │  URL = `http://localhost:3000/users/${5}`                │   │
│  │  Result: "http://localhost:3000/users/5"                 │   │
│  │                                                         │   │
│  │  User 100:                                               │   │
│  │  this.get('id') = 100                                    │   │
│  │  URL = `http://localhost:3000/users/${100}`              │   │
│  │  Result: "http://localhost:3000/users/100"               │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ALTERNATIVE (Tanpa Template Literals):                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  // ❌ Verbose dan error-prone                           │   │
│  │  'http://localhost:3000/users/' + this.get('id')         │   │
│  │                                                         │   │
│  │  // ✅ Clean dan modern                                 │   │
│  │  `http://localhost:3000/users/${this.get('id')}`         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Axios Promise Chain dan Response

```
┌─────────────────────────────────────────────────────────────────┐
│           AXIOS PROMISE CHAIN & RESPONSE STRUCTURE                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  PROMISE CHAIN:                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  axios.get(url)                                         │   │
│  │    .then((response: AxiosResponse) => {                 │   │
│  │      // response = AxiosResponse object                  │   │
│  │      this.set(response.data);                           │   │
│  │    })                                                   │   │
│  │                                                         │   │
│  │  AxiosResponse Structure:                               │   │
│  │  {                                                      │   │
│  │    data: { id: 1, name: "Budi", age: 25 },  ← JSON!     │   │
│  │    status: 200,                                        │   │
│  │    statusText: "OK",                                   │   │
│  │    headers: { ... },                                   │   │
│  │    config: { ... }                                     │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  RESPONSE.DATA VS RESPONSE:                                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  response      → AxiosResponse object (semua info)      │   │
│  │  response.data → HANYA JSON data dari server            │   │
│  │                                                         │   │
│  │  Example:                                               │   │
│  │  response = {                                          │   │
│  │    data: { id: 1, name: "Budi" },                      │   │
│  │    status: 200,                                        │   │
│  │    ...                                                 │   │
│  │  }                                                      │   │
│  │                                                         │   │
│  │  response.data = { id: 1, name: "Budi" }                │   │
│  │  // Hanya JSON, tanpa status/headers/config            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### this.get() Method Usage

```
┌─────────────────────────────────────────────────────────────────┐
│           USING this.get() TO ACCESS ID                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  KENAPA this.get() BUKAN this.data.id?:                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ❌ Direct access (TIDAK bisa):                         │   │
│  │  this.data.id                                           │   │
│  │  // ERROR: data adalah PRIVATE!                         │   │
│  │                                                         │   │
│  │  ✅ Method access (BENAR):                              │   │
│  │  this.get('id')                                         │   │
│  │  // ✅ Work - menggunakan get() method                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  IMPLEMENTASI:                                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  class User {                                           │   │
│  │    private data: UserProps;                             │   │
│  │                                                         │   │
│  │    get(propName: string): number | string {            │   │
│  │      return this.data[propName];  ← Access data        │   │
│  │    }                                                    │   │
│  │                                                         │   │
│  │    fetch(): void {                                      │   │
│  │      const id = this.get('id');  ← Use get()!          │   │
│  │      // id = 1 (misalnya)                               │   │
│  │    }                                                    │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### 🔧 **Langkah 1: Update UserProps Interface**

Instruktur mulai dengan menambahkan ID property ke interface:

```typescript
// src/models/User.ts

interface UserProps {
  id?: number;    // ← NEW! Optional ID
  name?: string;
  age?: number;
}
```

**Instruktur menjelaskan:**
> "The first thing we need to do inside of our interface user props is add in a new optional property of ID, and that's going to be a number"

> "If a user has an ID, that means that they have a saved backend representation"
> "If they don't have an ID that indicates that this model is brand new and there's probably not some backend representation for them"

**Kenapa Optional?**
1. User baru tidak punya ID
2. ID di-generate oleh server
3. Setelah save/fetch, ID akan terisi

### 📥 **Langkah 2: Define Fetch Method Signature**

Instruktur mendefinisikan method signature:

```typescript
fetch(): void {
  // implementation
}
```

**Signature Breakdown:**
- **No parameters:** Tidak perlu arguments karena ID sudah ada di user instance
- **Return void:** Sementara return nothing (akan berubah nanti)

**Instruktur menjelaskan:**
> "I don't think that we need to really add in any arguments to this thing"
> "As far as the return type goes, well, I'm not sure that we really need to return anything from this either"
> "So I'm going to say a return type of void"

**Note tentang Promise:**
Instruktur menyebutkan bahwa return value akan "start to change over time" - ini adalah preview bahwa nanti akan return Promise.

### 📦 **Langkah 3: Import Axios dan AxiosResponse**

Instruktur menambahkan imports di bagian atas file:

```typescript
// src/models/User.ts
import axios, { AxiosResponse } from 'axios';

interface UserProps {
  id?: number;
  name?: string;
  age?: number;
}
```

**Instruktur menjelaskan imports:**
> "Import Axios from Axios"
> "From Axios import the type Axios response as well"

**Kenapa dua imports?**
1. `axios` - default export, untuk membuat HTTP requests
2. `AxiosResponse` - named export, type annotation untuk response object

### 🌐 **Langkah 4: Implementasi Axios GET Request**

Instruktur mengimplementasikan request ke JSON server:

```typescript
fetch(): void {
  axios.get(`http://localhost:3000/users/${this.get('id')}`)
    .then((response: AxiosResponse) => {
      // handle response
    });
}
```

**Breakdown:**

**1. URL Construction:**
```typescript
`http://localhost:3000/users/${this.get('id')}`
//     └─────────────┬─────────────┘  └────┬────┘
//                    Base URL             Dynamic ID
```

**Template Literal Benefits:**
- Clean dan readable
- Easy inject values
- Modern JavaScript/TypeScript

**2. Accessing ID:**
```typescript
this.get('id')
//     └───┬───┘
//         └─ Menggunakan get() method
```

**Instruktur menekankan:**
> "Notice how we are using that get syntax right there"
> "We access properties on our user by using that get method"

**Kenapa TIDAK `this.data.id`?**
- `data` adalah private property
- Tidak bisa diakses langsung
- Harus lewat `get()` method

### 🔄 **Langkah 5: Promise Chain dengan .then()**

Instruktur menggunakan promise chain:

```typescript
axios.get(url)
  .then((response: AxiosResponse) => {
    // handle response
  });
```

**Promise Chain:**
- `axios.get()` returns Promise
- `.then()` menunggu response
- Callback function menerima response

**Instruktur menjelaskan:**
> "This requesting right here is going to return a promise"
> "So we're going to chain on a dot then statement so we get some notice of when we get a response back from our server"

**Type Annotation:**
```typescript
(response: AxiosResponse) => void
//    └──────┬──────┘      └──┬──┘
//           Type arguman     Return type
```

**Instruktur menjelaskan:**
> "The response we get back, I will receive as an argument called response"
> "This thing is going to be of type Axios response"

### 📊 **Langkah 6: Menggunakan response.data**

Instruktur mengupdate user data dengan response dari server:

```typescript
axios.get(url)
  .then((response: AxiosResponse) => {
    this.set(response.data);
  });
```

**response.data Structure:**
```typescript
// Response dari server:
{
  "id": 1,
  "name": "Budi",
  "age": 25
}

// response.data = { id: 1, name: "Budi", age: 25 }
```

**Instruktur menjelaskan:**
> "Inside of response is the JSON data that we got back from our API"
> "And that should contain the ID and the name and the age of the user that we just fetched"

> "We're going to take that big object that represents that user"
> "And we're going to just set it on our user model and update all of its current properties"

**How `this.set()` works:**
```typescript
this.set(response.data);
//      └──────┬──────┘
//             User data from server

// Internal implementation (dari video sebelumnya):
set(update: UserProps): void {
  Object.assign(this.data, update);
}

// Effectively:
this.data = { ...this.data, ...response.data };
```

### ⚠️ **Langkah 7: Warning tentang URL Typo**

Instruktur memberikan warning penting:

> "This requesting right here is really nasty, so please triple check this"
> "If we start to test out this code and it just doesn't work, I can just about guarantee you, you probably made a typo inside this string right here"

**Common Typos:**
```typescript
// ❌ Wrong URL examples
'http://localhost:3000/user/1'     // 'user' bukan 'users'
'http://localhost:3000/users/ 1'   // Extra space
'http://localhost:3000users/1'     // Missing slash
'http://localhot:3000/users/1'     // Typo di localhost

// ✅ Correct
'http://localhost:3000/users/1'
```

## 4. Bedah Kode & Implementation

### Complete User.ts dengan Fetch Method

```typescript
// src/models/User.ts
import axios, { AxiosResponse } from 'axios';

interface UserProps {
  id?: number;
  name?: string;
  age?: number;
}

export class User {
  constructor(private data: UserProps) {}

  get(propName: string): number | string {
    return this.data[propName];
  }

  set(update: UserProps): void {
    Object.assign(this.data, update);
  }

  fetch(): void {
    // Build URL dengan template literals
    const url = `http://localhost:3000/users/${this.get('id')}`;

    // Make GET request
    axios.get(url)
      .then((response: AxiosResponse) => {
        // Update user data dengan server response
        this.set(response.data);
      });
  }
}
```

### Template Literals Deep Dive

```typescript
// BASIC TEMPLATE LITERALS
const id = 1;
const url = `http://localhost:3000/users/${id}`;
// Result: "http://localhost:3000/users/1"

// MULTIPLE INJECTIONS
const protocol = 'http';
const host = 'localhost';
const port = 3000;
const resource = 'users';
const id = 1;

const url = `${protocol}://${host}:${port}/${resource}/${id}`;
// Result: "http://localhost:3000/users/1"

// EXPRESSIONS IN TEMPLATE LITERALS
const userId = this.get('id');
const url = `http://localhost:3000/users/${userId}`;
// userId bisa 1, 2, 3, etc.

// COMPLEX EXPRESSIONS
const url = `http://localhost:3000/users/${this.get('id')}`;
//                                 └─────────────┬────────────┘
//                                                Expression
```

### AxiosResponse Type Structure

```typescript
// AxiosResponse TYPE DEFINITION
interface AxiosResponse<T = any> {
  data: T;                    // ← JSON response body
  status: number;             // ← HTTP status (200, 201, etc.)
  statusText: string;         // ← Status message ("OK", "Created")
  headers: any;               // ← Response headers
  config: AxiosRequestConfig; // ← Request config
}

// USAGE EXAMPLE
axios.get('http://localhost:3000/users/1')
  .then((response: AxiosResponse) => {
    console.log(response.data);    // { id: 1, name: "Budi", age: 25 }
    console.log(response.status);  // 200
    console.log(response.statusText); // "OK"
    console.log(response.headers);  // { content-type: "application/json", ... }
  });
```

### Promise Chain Variations

```typescript
// OPTION 1: Basic .then() (instruktur's approach)
fetch(): void {
  axios.get(url)
    .then((response: AxiosResponse) => {
      this.set(response.data);
    });
}

// OPTION 2: With error handling
fetch(): void {
  axios.get(url)
    .then((response: AxiosResponse) => {
      this.set(response.data);
    })
    .catch((error) => {
      console.error('Fetch error:', error);
    });
}

// OPTION 3: Async/await (future improvement)
async fetch(): Promise<void> {
  try {
    const response = await axios.get(url);
    this.set(response.data);
  } catch (error) {
    console.error('Fetch error:', error);
  }
}
```

### Testing Fetch Implementation

```typescript
// Test Setup di src/index.ts

// STEP 1: Create user dengan ID
const user = new User({
  id: 1,
  name: 'Old Name',
  age: 20
});

// STEP 2: Sebelum fetch
console.log('Before fetch:', user.get('name'));
// Output: "Old Name"

// STEP 3: Call fetch
user.fetch();

// STEP 4: Setelah fetch (async, butuh timeout/demonstration)
setTimeout(() => {
  console.log('After fetch:', user.get('name'));
  // Output: "Budi" (or whatever name di server)
}, 1000);
```

### URL Building Patterns

```typescript
// PATTERN 1: Template literal (instruktur's choice)
const url = `http://localhost:3000/users/${this.get('id')}`;

// PATTERN 2: String concatenation (old school)
const url = 'http://localhost:3000/users/' + this.get('id');

// PATTERN 3: URL constructor (more robust)
const url = new URL(`/users/${this.get('id')}`, 'http://localhost:3000').href;

// PATTERN 4: Config object (future proof)
const config = {
  baseURL: 'http://localhost:3000',
  url: `/users/${this.get('id')}`
};
axios.get(config.url, { baseURL: config.baseURL });
```

### Response Data Flow

```
┌─────────────────────────────────────────────────────────────────┐
│           RESPONSE DATA FLOW DETAIL                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  JSON SERVER RESPONSE:                                           │
│  {                                                              │
│    "id": 1,                                                     │
│    "name": "Budi",                                              │
│    "age": 25                                                    │
│  }                                                              │
│         │                                                        │
│         ▼                                                        │
│  AXIOS WRAPS IT:                                                │
│  {                                                              │
│    data: { id: 1, name: "Budi", age: 25 },  ← Our target!      │
│    status: 200,                                                 │
│    statusText: "OK",                                            │
│    headers: {...},                                              │
│    config: {...}                                                │
│  }                                                              │
│         │                                                        │
│         ▼                                                        │
│  response.data ACCESS:                                           │
│  this.set(response.data)                                        │
│  └──────┬──────────┘                                            │
│         └─ { id: 1, name: "Budi", age: 25 }                     │
│                                                                  │
│         ▼                                                        │
│  this.set() INTERNAL WORK:                                       │
│  Object.assign(this.data, response.data)                        │
│                                                                  │
│  { id: 1, name: "Budi", age: 25 }                               │
│          │                                                       │
│          ▼                                                       │
│  this.data UPDATED:                                              │
│  {                                                              │
│    id: 1,              ← From response                          │
│    name: "Budi",        ← From response (updated!)              │
│    age: 25              ← From response (updated!)              │
│  }                                                              │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Common Fetch Mistakes

```typescript
// MISTAKE 1: Wrong URL
❌ axios.get('http://localhost:3000/user/1')
  // Should be 'users' (plural)

✅ axios.get('http://localhost:3000/users/1')

// MISTAKE 2: Direct data access
❌ axios.get(`http://localhost:3000/users/${this.data.id}`)
  // data is private!

✅ axios.get(`http://localhost:3000/users/${this.get('id')}`)

// MISTAKE 3: Forgetting template literal syntax
❌ 'http://localhost:3000/users/this.get('id')'
  // Not a template literal!

✅ `http://localhost:3000/users/${this.get('id')}`

// MISTAKE 4: Wrong response access
❌ this.set(response)
  // response is AxiosResponse object, not data

✅ this.set(response.data)
  // response.data is actual JSON

// MISTAKE 5: Missing type import
❌ import axios from 'axios';
  const response: AxiosResponse = ...

✅ import axios, { AxiosResponse } from 'axios';
  const response: AxiosResponse = ...
```

---

## 📋 Summary: Fetch Method Implementation

1. ✅ **UserProps Interface Updated:**
   - Added `id?: number` property
   - Optional karena user baru belum punya ID
   - Required untuk saved users

2. ✅ **Fetch Method Signature:**
   - `fetch(): void` - no parameters
   - Returns void sementara (akan berubah)
   - Mengambil data berdasarkan ID user

3. ✅ **Axios GET Request:**
   - URL built dengan template literals
   - Dynamic ID injection: `${this.get('id')}`
   - Promise chain dengan `.then()`

4. ✅ **Response Handling:**
   - `AxiosResponse` type annotation
   - `response.data` berisi JSON dari server
   - `this.set(response.data)` update user data

5. ✅ **Type Safety:**
   - Import `AxiosResponse` type
   - Proper type annotations untuk callback
   - Compile-time error checking

---

## 🎯 Next Steps

Fetch method sudah diimplementasikan! Selanjutnya:
- Tambahkan testing code untuk fetch
- Implement `save()` method
- Handle POST vs PUT berdasarkan existence of ID
- Error handling untuk network requests

**Next Up:** Testing Fetch dan Implementasi Save Method! 💾🔄
