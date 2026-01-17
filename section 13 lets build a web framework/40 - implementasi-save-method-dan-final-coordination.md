# Implementasi Save Method dan Final Coordination

## 1. Inti Pembahasan (TL;DR)

Kita akan mengimplementasikan method `save()` terakhir yang menyelesaikan CRUD operations. Method ini mengkoordinasikan **Attributes** (ambil semua data), **Sync** (kirim ke server), dan **Eventing** (notify status). Kita juga menambahkan method `getAll()` ke Attributes untuk efisiensi, serta implementasi event-driven success/error notifications dengan Promise chaining.

---

## 2. Visualisasi Konsep (Final Coordination)

### Diagram: Save Method Complete Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  SAVE METHOD - COMPLETE ASYNC COORDINATION                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  CALLER CODE:                                                  │
│  user.save();                                                  │
│                                                                 │
│  INTERNAL EXECUTION:                                            │
│  ┌──────────────────────────────────────────────────────┐      │
│  │  class User {                                        │      │
│  │    save(): void {                                    │      │
│  │      // STEP 1: Get all data                         │      │
│  │      const data = this.attributes.getAll();          │      │
│  │                                                       │      │
│  │      // STEP 2: Save to server                       │      │
│  │      this.sync.save(data)                            │      │
│  │        .then((response) => {                         │      │
│  │          // STEP 3a: Success notification            │      │
│  │          this.events.trigger('save');                │      │
│  │        })                                            │      │
│  │        .catch((error) => {                           │      │
│  │          // STEP 3b: Error notification              │      │
│  │          this.events.trigger('error', error);        │      │
│  │        });                                           │      │
│  │    }                                                 │      │
│  │  }                                                   │      │
│  └──────────────────────────────────────────────────────┘      │
│           ↓                                                     │
│  OUTCOME:                                                      │
│  1. Semua data diambil dari Attributes ✓                       │
│  2. Data di-save ke server (POST/PUT) ✓                        │
│  3. Event 'save' triggered jika sukses ✓                       │
│  4. Event 'error' triggered jika gagal ✓                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Diagram: Promise Chaining dengan Success/Error

```
┌─────────────────────────────────────────────────────────────────┐
│  PROMISE CHAINING: SAVE WITH EVENTS                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  user.save()                                                   │
│     ↓                                                          │
│  ┌──────────────────────────────────────────────────────┐      │
│  │  const data = this.attributes.getAll();              │      │
│  │  Result: { id, name, age }                           │      │
│  └──────────────────────────────────────────────────────┘      │
│     ↓                                                          │
│  ┌──────────────────────────────────────────────────────┐      │
│  │  this.sync.save(data)  // Returns Promise            │      │
│  │  ↓                                                   │      │
│  │  Promise<pending>                                    │      │
│  │    ↓                                                 │      │
│  │  Waiting for server response...                      │      │
│  └──────────────────────────────────────────────────────┘      │
│     ↓                                                          │
│  ┌──────────────────────────────────────────────────────┐      │
│  │  SCENARIO A: SUCCESS                                 │      │
│  │  ┌─────────────────────────────────────────────────┐ │      │
│  │  │  Promise<resolved>                               │ │      │
│  │  │    ↓                                             │ │      │
│  │  │  .then((response) => {                           │ │      │
│  │  │    this.events.trigger('save');  // Success! ✓  │ │      │
│  │  │  })                                              │ │      │
│  │  └─────────────────────────────────────────────────┘ │      │
│  │                                                       │      │
│  │  SCENARIO B: ERROR                                    │      │
│  │  ┌─────────────────────────────────────────────────┐ │      │
│  │  │  Promise<rejected>                               │ │      │
│  │  │    ↓                                             │ │      │
│  │  │  .catch((error) => {                             │ │      │
│  │  │    this.events.trigger('error', error);  // Error│ │      │
│  │  │  })                                              │ │      │
│  │  └─────────────────────────────────────────────────┘ │      │
│  └──────────────────────────────────────────────────────┘      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Diagram: Event-Driven Save Notifications

```
┌─────────────────────────────────────────────────────────────────┐
│  EVENT NOTIFICATIONS: SAVE & ERROR                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  SETUP: Listeners                                               │
│  ┌──────────────────────────────────────────────────────┐      │
│  │  user.on('save', () => {                             │      │
│  │    console.log('User saved successfully!');          │      │
│  │    showSuccessMessage();                             │      │
│  │  });                                                 │      │
│  │                                                       │      │
│  │  user.on('error', (error) => {                       │      │
│  │    console.error('Save failed:', error);             │      │
│  │    showErrorMessage(error.message);                  │      │
│  │  });                                                 │      │
│  └──────────────────────────────────────────────────────┘      │
│                                                                 │
│  EXECUTION: Save Operation                                     │
│  ┌──────────────────────────────────────────────────────┐      │
│  │  user.save();                                         │      │
│  │    ↓                                                  │      │
│  │  HTTP Request to Server...                            │      │
│  │    ↓                                                  │      │
│  │  ┌───────────────────┐                               │      │
│  │  │ SUCCESS           │                               │      │
│  │  │ ↓                 │                               │      │
│  │  │ trigger('save')   │ → "User saved successfully!" │      │
│  │  └───────────────────┘                               │      │
│  │    ↓                                                  │      │
│  │  ┌───────────────────┐                               │      │
│  │  │ ERROR             │                               │      │ │
│  │  │ ↓                 │                               │      │ │
│  │  │ trigger('error')  │ → "Save failed: ..."         │      │
│  │  └───────────────────┘                               │      │
│  └──────────────────────────────────────────────────────┘      │
│                                                                 │
│  BENEFIT: UI can react to save status! ✓                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Flow: Data Save Round Trip

```
┌─────────────────────────────────────────────────────────────┐
│  DATA SAVE ROUND TRIP                                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. CLIENT (Browser)                                        │
│     user.save()                                             │
│       ↓                                                      │
│                                                             │
│  2. USER CLASS (Coordination)                               │
│     ┌─────────────────────────────────────────────────┐    │
│     │  const data = this.attributes.getAll()          │    │
│     │    ↓                                             │    │
│     │  data = { id: 1, name: 'newer name', age: 0 }   │    │
│     │    ↓                                             │    │
│     │  this.sync.save(data)                            │    │
│     └─────────────────────────────────────────────────┘    │
│       ↓                                                      │
│                                                             │
│  3. SYNC CLASS (HTTP Request)                               │
│     ┌─────────────────────────────────────────────────┐    │
│     │  axios.post/put(url, data)                      │    │
│     │    ↓                                             │    │
│     │  POST /users (if no ID)                          │    │
│     │  PUT /users/1 (if ID exists)                     │    │
│     │    ↓                                             │    │
│     │  Request sent to JSON Server                     │    │
│     └─────────────────────────────────────────────────┘    │
│       ↓                                                      │
│                                                             │
│  4. JSON SERVER (Backend)                                   │
│     ┌─────────────────────────────────────────────────┐    │
│     │  POST /users                                      │    │
│     │    ↓                                             │    │
│     │  Create new record                               │    │
│     │    ↓                                             │    │
│     │  Return: { id: 1, name: 'newer name', age: 0 }  │    │
│     │                                                     │    │
│     │  PUT /users/1                                     │    │
│     │    ↓                                             │    │
│     │  Update existing record                           │    │
│     │    ↓                                             │    │
│     │  Return: { id: 1, name: 'newer name', age: 0 }  │    │
│     └─────────────────────────────────────────────────┘    │
│       ↓                                                      │
│                                                             │
│  5. RESPONSE (Back to Client)                               │
│     ┌─────────────────────────────────────────────────┐    │
│     │  SUCCESS:                                         │    │
│     │  response.data = { id: 1, name: 'newer name', ... }│   │
│     │    ↓                                             │    │
│     │  events.trigger('save')  // Notify listeners     │    │
│     │    ↓                                             │    │
│     │  UI shows "Saved successfully!"                  │    │
│     │                                                     │    │
│     │  ERROR:                                            │    │
│     │  error = Network error / Validation error         │    │
│     │    ↓                                             │    │
│     │  events.trigger('error', error)  // Notify        │    │
│     │    ↓                                             │    │
│     │  UI shows error message                          │    │
│     └─────────────────────────────────────────────────┘    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Tabel Perbandingan: Semua Methods

| Method | Type | Sub-modules | Async? | Events Triggered |
|--------|------|-------------|--------|------------------|
| **get()** | Pass-through | Attributes | No | - |
| **on()** | Pass-through | Eventing | No | - |
| **trigger()** | Pass-through | Eventing | No | - |
| **set()** | Coordination | Attributes + Eventing | No | `change` |
| **fetch()** | Async Coordination | Attributes + Sync | Yes | `change` (via set) |
| **save()** | Async Coordination | Attributes + Sync + Eventing | Yes | `save`, `error` |

---

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Masalah dengan Current Implementation

Instruktur mengidentifikasi masalah:

**Current Attributes Methods:**
```typescript
class Attributes<T> {
  get<K extends keyof T>(key: K): T[K] {
    return this.data[key];
  }

  // Hanya bisa get satu property per call!
}
```

**Problem di User.save():**
```typescript
// Untuk save semua data, harus call get() berkali-kali:
const data = {
  id: this.get('id'),
  name: this.get('name'),
  age: this.get('age')
};
// INEFFICIENT! 😫
```

**Instruktur's Frustration:**
> "I'm going to suggest that maybe that is super not useful."

---

### Konsep B: Solusi - Method `getAll()`

Instruktur menambahkan method baru ke Attributes:

**Implementation:**
```typescript
class Attributes<T> {
  constructor(private data: T) {}

  get<K extends keyof T>(key: K): T[K] {
    return this.data[key];
  }

  // NEW METHOD!
  getAll(): T {
    return this.data;  // Return seluruh object
  }
}
```

**Type Signature:**
- No arguments
- Returns `T` (the entire data object)
- Simple dan efficient!

**Usage:**
```typescript
// BEFORE: Inefficient
const data = {
  id: this.attributes.get('id'),
  name: this.attributes.get('name'),
  age: this.attributes.get('age')
};

// AFTER: Efficient!
const data = this.attributes.getAll();
// Returns: { id, name, age }
```

---

### Konsep C: Implementasi `save()` di User

**Step 1: Get All Data**
```typescript
class User {
  save(): void {
    const data = this.attributes.getAll();
  }
}
```

**Step 2: Call Sync.save()**
```typescript
class User {
  save(): void {
    const data = this.attributes.getAll();
    this.sync.save(data);
  }
}
```

**Current Implementation:**
```typescript
save(): void {
  this.sync.save(this.attributes.getAll());
}
```

Simple! Tapi instruktur ingin lebih...

---

### Konsep D: Event-Driven Success/Error Notifications

Instruktur menambahkan Promise chaining untuk events:

**Enhanced Implementation:**
```typescript
save(): void {
  this.sync.save(this.attributes.getAll())
    .then((response: AxiosResponse): void => {
      // Success - trigger 'save' event
      this.events.trigger('save');
    })
    .catch((error): void => {
      // Error - trigger 'error' event
      this.events.trigger('error', error);
    });
}
```

**Events:**

1. **'save' Event:**
   - Triggered ketika save SUKSES
   - UI bisa show success message
   - App bisa proceed ke next step

2. **'error' Event:**
   - Triggered ketika save GAGAL
   - UI bisa show error message
   - App bisa handle error gracefully

---

### Konsep E: Testing Save Operation

Instruktur melakukan comprehensive testing:

**Test Setup:**
```typescript
// index.ts
const user = new User({
  id: 1,
  name: 'newer name',
  age: 0
});

// Setup listener untuk 'save' event
user.on('save', () => {
  console.log(user);  // Log user setelah save
});

// Execute save
user.save();
```

**Expected Flow:**
1. User created dengan data
2. `save()` called
3. `getAll()` extracts semua data
4. `sync.save(data)` kirim ke server
5. Server returns success (200 OK)
6. `'save'` event triggered
7. Listener logs user object
8. db.json updated dengan data baru

**Browser Console:**
```javascript
User {
  attributes: Attributes {
    data: {
      id: 1,
      name: "newer name",
      age: 0
    }
  }
}
```

**db.json Verification:**
```json
{
  "users": [
    {
      "id": 1,
      "name": "newer name",
      "age": 0
    }
  ]
}
```

**Success!** 🎉

---

### Konsep F: Complete CRUD Operations

Instruktur menegaskan milestone penting:

> "I think we've now reimplemented all of our functionality back on class user using a composition style approach."

**Complete Feature Set:**
- ✅ **Create:** `save()` (POST untuk new user)
- ✅ **Read:** `fetch()` (GET dari server)
- ✅ **Update:** `set()` + `save()` (PUT ke server)
- ✅ **Delete:** (belum diimplementasi)
- ✅ **Events:** `change`, `save`, `error`
- ✅ **Reactive:** Automatic notifications

---

### Konsep G: The Final Big Problem

Instruktur introduces problem terakhir:

**Current Situation:**
```typescript
class User {
  // Fully functional
  // BUT only works for User!
}
```

**The Problem:**
> "We now have a class user that is fully functional and it has a ton of functionality tied to it, but it's only good for users."

**What's Needed:**
- BlogPost model
- Image model
- Comment model
- Other models...

**All models need:**
- Attributes (data management)
- Events (notifications)
- Sync (server communication)
- get, set, fetch, save methods

**Solution Preview:**
Extract User functionality ke **generic Model class** yang bisa digunakan untuk semua entity types!

---

## 4. Bedah Kode & Demonstrasi

### Kode Lengkap: Attributes dengan getAll()

```typescript
// Attributes.ts
export class Attributes<T> {
  constructor(private data: T) {}

  get = <K extends keyof T>(key: K): T[K] => {
    return this.data[key];
  }

  set(update: T): void {
    Object.assign(this.data, update);
  }

  // NEW METHOD!
  getAll(): T {
    return this.data;
  }
}
```

### Kode Lengkap: User.save()

```typescript
// User.ts
import { AxiosResponse } from 'axios';

class User {
  constructor(
    private attributes: Attributes<UserProps>,
    private events: Eventing,
    private sync: Sync
  ) {}

  // ... other methods

  save(): void {
    this.sync.save(this.attributes.getAll())
      .then((response: AxiosResponse): void => {
        this.events.trigger('save');
      })
      .catch((error): void => {
        this.events.trigger('error', error);
      });
  }
}
```

### Demo: Complete Usage

**Scenario 1: Create New User**
```typescript
const user = new User({ name: 'John', age: 25 });

user.on('save', () => {
  console.log('User created successfully!');
  user.fetch();  // Get server-generated ID
});

user.save();  // POST to /users
```

**Scenario 2: Update Existing User**
```typescript
const user = new User({ id: 1, name: 'John', age: 25 });

user.on('save', () => {
  console.log('User updated successfully!');
});

user.set({ age: 26 });  // Triggers 'change'
user.save();  // PUT to /users/1
```

**Scenario 3: Error Handling**
```typescript
const user = new User({ name: 'John', age: 25 });

user.on('error', (error) => {
  console.error('Save failed:', error.message);
  // Show error UI
});

user.save();  // If server down → 'error' event triggered
```

### Visualisasi Event Timeline

```
┌─────────────────────────────────────────────────────────────┐
│  SAVE EVENT TIMELINE                                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  user.save() called                                        │
│  ↓                                                           │
│  const data = this.attributes.getAll()                      │
│  ↓                                                           │
│  this.sync.save(data)                                       │
│  ↓                                                           │
│  Promise<pending> - Request sent...                         │
│  ↓                                                           │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  SCENARIO A: SUCCESS                                │   │
│  │  ↓                                                  │   │
│  │  Promise<resolved>                                  │   │
│  │  ↓                                                  │   │
│  │  .then() executes                                   │   │
│  │  ↓                                                  │   │
│  │  this.events.trigger('save')                        │   │
│  │  ↓                                                  │   │
│  │  All 'save' listeners notified                     │   │
│  │  ↓                                                  │   │
│  │  UI: "Saved successfully!"                          │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  SCENARIO B: ERROR                                  │   │
│  │  ↓                                                  │   │
│  │  Promise<rejected>                                  │   │
│  │  ↓                                                  │   │
│  │  .catch() executes                                  │   │
│  │  ↓                                                  │   │
│  │  this.events.trigger('error', error)               │   │
│  │  ↓                                                  │   │
│  │  All 'error' listeners notified                    │   │
│  │  ↓                                                  │   │
│  │  UI: "Save failed: Network error"                  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. Advanced Concepts

### Promise Chaining Best Practices

**.then() untuk Success:**
```typescript
promise
  .then((response) => {
    // Handle success
    updateUI(response.data);
  })
```

**.catch() untuk Error:**
```typescript
promise
  .then((response) => {
    // Handle success
  })
  .catch((error) => {
    // Handle error
    showError(error.message);
  });
```

**.finally() untuk Cleanup:**
```typescript
promise
  .then((response) => { /* ... */ })
  .catch((error) => { /* ... */ })
  .finally(() => {
    // Always runs
    hideLoadingSpinner();
  });
```

---

### Event Naming Conventions

**Standard Events:**
- `change` - Data changed
- `save` - Successfully saved
- `error` - Error occurred
- `fetch` - Data fetched
- `sync` - Sync completed

**Our Implementation:**
```typescript
set() → trigger('change')
save() → trigger('save') or trigger('error')
fetch() → trigger('change') via set()
```

---

### Error Event dengan Payload

**Implementation:**
```typescript
.catch((error): void => {
  this.events.trigger('error', error);
  //                              ^^^^^
  //                         Error payload
})
```

**Listener:**
```typescript
user.on('error', (error) => {
  console.log(error.message);  // Access error details
  console.log(error.stack);    // Stack trace
});
```

---

## 6. Best Practices & Patterns

### Coordination Method Checklist

**Setiap coordination method harus:**
1. ✅ Extract data dari source modules
2. ✅ Validate data jika perlu
3. ✅ Call target module
4. ✅ Handle success (trigger event)
5. ✅ Handle errors (trigger event)

**Template:**
```typescript
coordinationMethod(): void {
  // 1. Extract
  const data = this.module.getAll();

  // 2. Validate (optional)
  if (!isValid(data)) throw new Error();

  // 3. Call
  this.targetModule.doSomething(data)
    .then((result) => {
      // 4. Success
      this.events.trigger('success');
    })
    .catch((error) => {
      // 5. Error
      this.events.trigger('error', error);
    });
}
```

---

## 7. Roadmap ke Materi Selanjutnya

### Apa yang Sudah Kita Capai?

✅ **Complete User Class:**
- All CRUD operations working
- Event-driven architecture
- Composition pattern implemented
- Reactive notifications

✅ **All Methods Implemented:**
1. `get()` - Pass-through ✓
2. `set()` - Coordination ✓
3. `on()` - Pass-through ✓
4. `trigger()` - Pass-through ✓
5. `fetch()` - Async coordination ✓
6. `save()` - Async coordination ✓

✅ **Attributes Enhancement:**
- `get()` - Get single property
- `set()` - Update properties
- `getAll()` - Get all properties (NEW!)

### Apa Selanjutnya? 🎯

**The Final Big Problem:**

Instruktur menegaskan:
> "We're going to very quickly run into the final big issue with the data side of our framework, and that is we now have a class user that is fully functional and it has a ton of functionality tied to it, but it's only good for users."

**Solution Coming:**
Extract User class ke **generic Model class** yang bisa digunakan untuk:
- BlogPost
- Image
- Comment
- Any other model!

**Preview:**
```typescript
// Instead of:
class User { /* User-specific code */ }
class BlogPost { /* BlogPost-specific code */ }
class Comment { /* Comment-specific code */ }

// We'll have:
class Model<T> { /* Generic code */ }

// Usage:
class User extends Model<UserProps> { }
class BlogPost extends Model<BlogPostProps> { }
class Comment extends Model<CommentProps> { }
```

---

## 8. Referensi Tambahan

### Design Patterns:
- **Template Method Pattern:** Generic methods di base class
- **Factory Pattern:** Create different model types
- **Strategy Pattern:** Different sync strategies

### TypeScript Official Docs:
- [Generic Classes](https://www.typescriptlang.org/docs/handbook/2/generics.html#generic-classes)
- [Inheritance](https://www.typescriptlang.org/docs/handbook/2/classes.html#inheritance)
- [Method Overriding](https://www.typescriptlang.org/docs/handbook/2/classes.html#inheritance)

### Real-World Frameworks:
- **Backbone.js:** Model dengan attributes, events, sync
- **Ember Data:** DS.Model dengan similar pattern
- **Angular:** Services dengan similar coordination

### Books & Resources:
- "Patterns of Enterprise Application Architecture"
- "Domain-Driven Design" (Eric Evans)
- "Building SPAs with JavaScript"

---

**Catatan:** Kita telah menyelesaikan **seluruh User class** dengan semua CRUD operations dan event handling! 🎉

**Highlight:** Event-driven architecture memberikan reactive experience - UI otomatis update berdasarkan status save operation! 💡

**Next Up:** **Generic Model Class** - refactoring terbesar yang akan membuat framework kita reusable untuk SEMUA model types! 🚀

Ini adalah climax dari course ini - kita akan mengubah User-specific code ke generic, reusable framework! 🎯
