# Implementasi Fetch Method dengan Async Coordination

## 1. Inti Pembahasan (TL;DR)

Kita akan mengimplementasikan method `fetch()` yang mengkoordinasikan **Attributes** dan **Sync** dengan pattern: get ID → validate → call API → update data. Ini adalah **coordination method dengan async operation** yang menggunakan Promise chaining untuk menangani HTTP request dari JSON server dan secara otomatis mengupdate data user serta trigger 'change' event.

---

## 2. Visualisasi Konsep (Async Flow)

### Diagram: Fetch Method Coordination Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  FETCH METHOD ASYNC COORDINATION                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  CALLER CODE:                                                  │
│  user.fetch();                                                 │
│                                                                 │
│  INTERNAL EXECUTION:                                            │
│  ┌──────────────────────────────────────────────────────┐      │
│  │  class User {                                        │      │
│  │    fetch(): void {                                   │      │
│  │      // STEP 1: Get ID                               │      │
│  │      const id = this.get('id');                      │      │
│  │                                                       │      │
│  │      // STEP 2: Validate ID                          │      │
│  │      if (typeof id !== 'number') {                   │      │
│  │        throw new Error('Cannot fetch without ID');   │      │
│  │      }                                               │      │
│  │                                                       │      │
│  │      // STEP 3: Fetch from API                       │      │
│  │      this.sync.fetch(id).then((response) => {        │      │
│  │        // STEP 4: Update data                        │      │
│  │        this.set(response.data);                      │      │
│  │      });                                             │      │
│  │    }                                                 │      │
│  │  }                                                   │      │
│  └──────────────────────────────────────────────────────┘      │
│           ↓                                                     │
│  OUTCOME:                                                      │
│  1. ID diambil dari Attributes ✓                              │
│  2. Validasi ID dilakukan ✓                                   │
│  3. Data di-fetch dari server ✓                               │
│  4. Data di-update ke Attributes ✓                            │
│  5. Event 'change' di-trigger otomatis ✓                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Diagram: Async Promise Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  ASYNC PROMISE CHAINING FLOW                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  user.fetch()                                                  │
│     ↓                                                          │
│  ┌──────────────────────────────────────────────────────┐      │
│  │  const id = this.get('id');  // Synchronous          │      │
│  │  Result: id = 1                                      │      │
│  └──────────────────────────────────────────────────────┘      │
│     ↓                                                          │
│  ┌──────────────────────────────────────────────────────┐      │
│  │  if (typeof id !== 'number')  // Validation         │      │
│  │  Result: Validation passed ✓                        │      │
│  └──────────────────────────────────────────────────────┘      │
│     ↓                                                          │
│  ┌──────────────────────────────────────────────────────┐      │
│  │  this.sync.fetch(id)  // Async - Returns Promise    │      │
│  │  ↓                                                   │      │
│  │  Promise<pending>  // Waiting for response...        │      │
│  │  ↓                                                   │      │
│  │  Promise<resolved>  // Response received!            │      │
│  └──────────────────────────────────────────────────────┘      │
│     ↓                                                          │
│  ┌──────────────────────────────────────────────────────┐      │
│  │  .then((response) => {  // Promise resolved          │      │
│  │    this.set(response.data);  // Update data          │      │
│  │  })                                                   │      │
│  │  ↓                                                   │      │
│  │  Triggers 'change' event automatically!              │      │
│  └──────────────────────────────────────────────────────┘      │
│     ↓                                                          │
│  COMPLETE: User data updated from server ✓                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Flow: Data Fetch Round Trip

```
┌─────────────────────────────────────────────────────────────┐
│  DATA FETCH ROUND TRIP                                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. CLIENT (Browser)                                        │
│     user.fetch()                                            │
│       ↓                                                      │
│                                                             │
│  2. USER CLASS (Coordination)                               │
│     ┌─────────────────────────────────────────────────┐    │
│     │  const id = this.get('id');  // Get ID: 1       │    │
│     │    ↓                                             │    │
│     │  this.sync.fetch(1)  // Call Sync               │    │
│     └─────────────────────────────────────────────────┘    │
│       ↓                                                      │
│                                                             │
│  3. SYNC CLASS (HTTP Request)                               │
│     ┌─────────────────────────────────────────────────┐    │
│     │  axios.get(`http://localhost:3000/users/${id}`) │    │
│     │    ↓                                             │    │
│     │  Request sent to JSON Server                     │    │
│     └─────────────────────────────────────────────────┘    │
│       ↓                                                      │
│                                                             │
│  4. JSON SERVER (Backend)                                   │
│     ┌─────────────────────────────────────────────────┐    │
│     │  GET /users/1                                    │    │
│     │    ↓                                             │    │
│     │  Find user with id=1 in db.json                 │    │
│     │    ↓                                             │    │
│     │  Return: { id: 1, name: 'new name', age: 9.99 } │    │
│     └─────────────────────────────────────────────────┘    │
│       ↓                                                      │
│                                                             │
│  5. RESPONSE (Back to Client)                               │
│     ┌─────────────────────────────────────────────────┐    │
│     │  response.data = { id: 1, name: 'new name', ... }│    │
│     │    ↓                                             │    │
│     │  this.set(response.data)  // Update Attributes   │    │
│     │    ↓                                             │    │
│     │  attributes.data = { id: 1, name: 'new name', ... }│   │
│     │    ↓                                             │    │
│     │  events.trigger('change')  // Notify listeners   │    │
│     └─────────────────────────────────────────────────┘    │
│       ↓                                                      │
│  6. LISTENERS NOTIFIED                                       │
│     console.log(user)  // Show updated user ✓              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Tabel Perbandingan: Method Types

| Aspect | Pass-Through | Simple Coordination | Async Coordination (fetch) |
|--------|-------------|-------------------|-------------------------|
| **Complexity** | Low | Medium | High |
| **Operations** | 1 call | 2+ calls | 3+ async calls |
| **Sub-modules** | 1 module | 2+ modules | 2+ modules |
| **Return Type** | Direct | Synchronous | Promise/void |
| **Example** | `get()`, `on()` | `set()` | `fetch()`, `save()` |
| **Error Handling** | Simple | Simple | Complex (async) |

---

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Fetch Method Overview

Instruktur menjelaskan alur fetch:

**The Flow:**
1. Get current ID dari Attributes
2. Validate ID exists
3. Call Sync.fetch() dengan ID tersebut
4. Wait untuk Promise resolve
5. Get response dari JSON server
6. Update Attributes dengan data dari server
7. 'change' event otomatis triggered via set()

**High Level of Coordination:**
> "There's definitely going to be a very high level of coordination between attributes and sync in this case."

---

### Konsep B: Step 1 - Get ID dari Attributes

```typescript
class User {
  fetch(): void {
    // Step 1: Get ID
    const id = this.get('id');
  }
}
```

**Using User.get() vs Attributes.get():**

Instruktur menyebutkan pilihan:
```typescript
// Option 1: Use User's get
const id = this.get('id');  // Getter delegation

// Option 2: Use Attributes directly
const id = this.attributes.get('id');  // Direct access
```

**Instruktur's Take:**
> "It's up to you. In the case of getting ID, it doesn't really make a big difference."

Karena `get()` tidak punya special coordination, kedua approach equally valid.

---

### Konsep C: Step 2 - Validate ID

```typescript
class User {
  fetch(): void {
    const id = this.get('id');

    // Step 2: Validate ID
    if (typeof id !== 'number') {
      throw new Error('Cannot fetch without ID');
    }
  }
}
```

**Kenapa Butuh Validation?**

1. **ID is Optional Property:**
   ```typescript
   interface UserProps {
     id?: number;  // ← Optional!
     name: string;
     age: number;
   }
   ```

2. **New User vs Existing User:**
   - New user: Tidak punya ID (belum di-save ke server)
   - Existing user: Punya ID (sudah ada di server)

3. **ID Presence = Server Representation:**
   > "It's solely the presence of this ID that indicates whether or not this instance of a user has a representation on our backend server."

**Error Message:**
```typescript
throw new Error('Cannot fetch without ID');
// Prevents trying to fetch non-existent user
```

---

### Konsep D: Step 3 - Call Sync.fetch()

```typescript
class User {
  fetch(): void {
    const id = this.get('id');

    if (typeof id !== 'number') {
      throw new Error('Cannot fetch without ID');
    }

    // Step 3: Async fetch
    this.sync.fetch(id).then((response: AxiosResponse) => {
      // Handle response
    });
  }
}
```

**Async Operation:**
- `sync.fetch(id)` returns **Promise**
- Promise akan resolve dengan `AxiosResponse`
- Kita butuh `.then()` untuk handle response

**Import AxiosResponse:**
```typescript
import { AxiosResponse } from 'axios';
```

---

### Konsep E: Step 4 - Handle Response dan Update Data

```typescript
class User {
  fetch(): void {
    const id = this.get('id');

    if (typeof id !== 'number') {
      throw new Error('Cannot fetch without ID');
    }

    this.sync.fetch(id).then((response: AxiosResponse): void => {
      // Step 4: Update data with response
      this.set(response.data);
    });
  }
}
```

**Anatomy of AxiosResponse:**
```typescript
interface AxiosResponse {
  data: any;        // ← Actual response body
  status: number;   // HTTP status (200, 404, etc.)
  statusText: string;
  headers: any;
  config: any;
}
```

**Why `response.data`?**
- JSON server mengembalikan user object di `data` property
- `response.data` = `{ id: 1, name: 'new name', age: 9.99 }`

---

### Konsep F: Keputusan Penting - `this.set()` vs `this.attributes.set()`

Instruktur mengangkat pertanyaan penting:

**The Dilemma:**
```typescript
// Option 1: Use User's set
this.set(response.data);  // Triggers 'change' event

// Option 2: Use Attributes directly
this.attributes.set(response.data);  // No 'change' event
```

**Instruktur's Analysis:**

1. **User.set() Benefits:**
   - Update attributes ✓
   - Triggers 'change' event ✓
   - Notifies entire app ✓
   - Maintains reactive pattern ✓

2. **Attributes.set() Only:**
   - Update attributes ✓
   - No 'change' event ❌
   - App not notified ❌

**Instruktur's Decision:**
> "I think that in this particular case, we might actually want to rely upon the set function inside of user as opposed to the one inside of attributes."

**Reasoning:**
- 'change' event adalah **primary tool** untuk notify other parts
- Always want to trigger 'change' when updating data
- Maintains consistency with reactive architecture

**Final Implementation:**
```typescript
this.sync.fetch(id).then((response: AxiosResponse): void => {
  this.set(response.data);  // Use User's set for automatic event triggering
});
```

---

### Konsep G: Testing Implementation

Instruktur melakukan comprehensive testing:

**Test Setup di index.ts:**

```typescript
// db.json has:
// { "id": 1, "name": "new name", "age": 9.99 }

// Create user with ID only
const user = new User({ id: 1 });

// Setup listener to see final result
user.on('change', () => {
  console.log(user);
});

// Fetch data from server
user.fetch();
```

**Expected Flow:**
1. User created dengan ID=1
2. `fetch()` called
3. GET request ke `/users/1`
4. Server returns: `{ id: 1, name: "new name", age: 9.99 }`
5. `set()` called dengan response data
6. 'change' event triggered
7. Listener logs user object
8. User now has name dan age properties!

**Browser Console Output:**
```javascript
User {
  attributes: Attributes {
    data: {
      id: 1,
      name: "new name",
      age: 9.99
    }
  },
  events: Eventing { ... },
  sync: Sync { ... }
}
```

**Success!** 🎉

---

## 4. Bedah Kode & Demonstrasi

### Kode Lengkap: User.fetch()

```typescript
// User.ts
import { AxiosResponse } from 'axios';
import { Attributes } from './Attributes';
import { Eventing } from './Eventing';
import { Sync } from './Sync';
import { UserProps } from './UserProps';

class User {
  constructor(
    private attributes: Attributes<UserProps>,
    private events: Eventing,
    private sync: Sync
  ) {}

  get get() {
    return this.attributes.get;
  }

  set(update: UserProps): void {
    this.attributes.set(update);
    this.events.trigger('change');
  }

  fetch(): void {
    // Step 1: Get ID
    const id = this.get('id');

    // Step 2: Validate ID
    if (typeof id !== 'number') {
      throw new Error('Cannot fetch without ID');
    }

    // Step 3-4: Fetch and update
    this.sync.fetch(id).then((response: AxiosResponse): void => {
      this.set(response.data);
    });
  }
}
```

### Demo: Usage Scenarios

**Scenario 1: Fetch Existing User**
```typescript
const user = new User({ id: 1 });

user.on('change', () => {
  console.log('User updated:', user.get('name'));
});

user.fetch();
// Makes GET request to /users/1
// Updates user data
// Triggers 'change'
// Logs: "User updated: new name"
```

**Scenario 2: Try Fetch New User (Error)**
```typescript
const user = new User({ name: 'John', age: 25 });
// No ID!

try {
  user.fetch();
} catch (error) {
  console.log(error.message);  // "Cannot fetch without ID"
}
```

**Scenario 3: Fetch and Chain Updates**
```typescript
const user = new User({ id: 1 });

user.on('change', () => {
  console.log('Data updated!');
});

user.fetch();  // Fetches from server

// After fetch completes:
user.set({ age: 30 });  // Triggers 'change' again
```

### Visualisasi Promise Timeline

```
┌─────────────────────────────────────────────────────────────┐
│  PROMISE TIMELINE: user.fetch()                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  TIME 0ms:                                                  │
│  user.fetch() called                                        │
│  ↓                                                           │
│  const id = this.get('id');  // id = 1                      │
│                                                             │
│  TIME 5ms:                                                  │
│  Validation: typeof id === 'number' ✓                       │
│                                                             │
│  TIME 10ms:                                                 │
│  this.sync.fetch(1) called                                  │
│  ↓                                                           │
│  Promise<pending> created                                   │
│                                                             │
│  TIME 10-100ms:                                             │
│  HTTP request in flight...                                  │
│  Waiting for JSON server...                                 │
│                                                             │
│  TIME 100ms:                                                │
│  Response received!                                         │
│  Promise<resolved> with AxiosResponse                       │
│  ↓                                                           │
│  .then() callback executes                                  │
│                                                             │
│  TIME 105ms:                                                │
│  this.set(response.data) called                             │
│  ↓                                                           │
│  attributes.data updated                                     │
│  ↓                                                           │
│  events.trigger('change') executed                          │
│                                                             │
│  TIME 110ms:                                                │
│  All 'change' listeners notified                            │
│  console.log(user) executed                                 │
│                                                             │
│  COMPLETE ✓                                                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. Advanced Concepts

### Async/Await Alternative

**Current Code (Promise.then):**
```typescript
fetch(): void {
  const id = this.get('id');
  if (typeof id !== 'number') {
    throw new Error('Cannot fetch without ID');
  }

  this.sync.fetch(id).then((response: AxiosResponse): void => {
    this.set(response.data);
  });
}
```

**Alternative (async/await):**
```typescript
async fetch(): Promise<void> {
  const id = this.get('id');
  if (typeof id !== 'number') {
    throw new Error('Cannot fetch without ID');
  }

  const response: AxiosResponse = await this.sync.fetch(id);
  this.set(response.data);
}
```

**Trade-offs:**
- async/await: More readable for simple chains
- Promise.then: More explicit about async nature
- Course uses .then() - stick with it for consistency

---

### Error Handling Enhancement

**Current:**
```typescript
if (typeof id !== 'number') {
  throw new Error('Cannot fetch without ID');
}
```

**Enhanced:**
```typescript
if (typeof id !== 'number') {
  throw new Error('Cannot fetch without ID');
}

this.sync.fetch(id)
  .then((response: AxiosResponse) => {
    this.set(response.data);
  })
  .catch((error) => {
    console.error('Fetch failed:', error);
    // Could trigger 'error' event
    this.events.trigger('error', error);
  });
```

---

### Type Safety dengan AxiosResponse

**Import Statement:**
```typescript
import { AxiosResponse } from 'axios';
```

**Why Type Annotation?**
```typescript
.then((response: AxiosResponse): void => {
  // TypeScript knows:
  // - response.data exists
  // - response.status exists
  // - response.headers exists
  // etc.
  this.set(response.data);
})
```

**Without Type Annotation:**
```typescript
.then((response): void => {
  // TypeScript infers 'any'
  // No IntelliSense support
  this.set(response.data);  // Risky!
})
```

---

## 6. Best Practices & Patterns

### Coordination Method Pattern

**When to Use:**
- Multiple sub-modules involved
- Data transformation needed
- Side effects required
- Async operations

**Structure:**
```typescript
coordinationMethod(): void {
  // Step 1: Extract data from module A
  const data = this.moduleA.get();

  // Step 2: Validate
  if (!isValid(data)) throw new Error();

  // Step 3: Call module B
  this.moduleB.process(data)
    .then((result) => {
      // Step 4: Update module A
      this.update(result);
    });
}
```

---

### Event-Driven Updates

**Pattern:**
1. Update data source (Attributes)
2. Trigger event (Eventing)
3. Listeners react automatically

**Benefits:**
- Loose coupling
- Extensibility
- Maintainability

**Our Implementation:**
```typescript
fetch(): void {
  // ... fetch logic
  this.set(response.data);  // Triggers 'change' automatically!
}
```

---

## 7. Roadmap ke Materi Selanjutnya

### Apa yang Sudah Kita Capai?

✅ **Fetch Method Complete:**
- Get ID dari Attributes
- Validate ID exists
- Call Sync.fetch() asynchronously
- Handle Promise response
- Update Attributes via User.set()
- Automatic 'change' event triggering
- Full round-trip working!

### Apa Selanjutnya?

Instruktur memberikan roadmap:
> "The last thing we need to work on is our save method."

**Coming Up:**
- `save()` method - Mirip dengan `fetch()`
- Get all data dari Attributes
- Pass to Sync.save()
- Handle POST vs PUT logic
- Update client after successful save

**Preview:**
```typescript
save(): void {
  const data = {
    id: this.get('id'),
    name: this.get('name'),
    age: this.get('age')
  };
  this.sync.save(data);
  // Will trigger 'change' after successful save?
}
```

---

## 8. Referensi Tambahan

### TypeScript Official Docs:
- [Promise Type](https://www.typescriptlang.org/docs/handbook/2/functions.html#promise-type)
- [Async/Await](https://www.typescriptlang.org/docs/handbook/2/functions.html#async-await)
- [Type Annotations for Callbacks](https://www.typescriptlang.org/docs/handbook/2/functions.html#callable)

### JavaScript Concepts:
- **Promise Lifecycle:** pending → fulfilled/rejected
- **Promise Chaining:** .then().then().catch()
- **Async Flow Control:** Sequential vs Parallel

### Real-World Patterns:
- **Data Fetching:** REST API integration
- **Optimistic Updates:** Update UI before server response
- **Pessimistic Updates:** Wait for server response first
- **Our Approach:** Pessimistic (wait for server)

### HTTP Methods:
- **GET (fetch):** Retrieve data
- **POST (save - new):** Create data
- **PUT (save - existing):** Update data

---

**Catatan:** Kita telah mengimplementasikan async coordination method pertama! Pattern ini akan menjadi template untuk `save()` method. Async coordination adalah kunci untuk membangun aplikasi yang terintegrasi dengan backend services! 🚀

**Highlight:** `fetch()` method menunjukkan kekuatan **reactive architecture** - setelah data di-fetch dari server, seluruh aplikasi otomatis diberitahu via 'change' event tanpa manual intervention! 💡

**Next Up:** `save()` method - method terakhir yang akan menyelesaikan persistence layer kita! 🎯
