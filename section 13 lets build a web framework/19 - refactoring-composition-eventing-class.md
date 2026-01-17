# Refactoring dengan Composition: Eventing Class

## 1. Inti Pembahasan (TL;DR)

Kita memulai **refactoring mega user class** menggunakan **composition pattern** untuk memisahkan responsibilities. User class saat ini melakukan **3 hal berbeda**: data management, event handling, dan data persistence - ini melanggar **Single Responsibility Principle**. Solution: **Extract functionality** ke separate classes. Yang pertama diekstrak adalah **eventing logic** (on, trigger methods, events property) ke **Eventing.ts** class. Perpindahan termasuk **type alias Callback** dan **events property**. User class nanti akan **delegate** event handling ke Eventing instance.

## 2. Visualisasi Konsep (Composition Refactoring)

### Mega User Class Problem

```
┌─────────────────────────────────────────────────────────────────┐
│              MEGA USER CLASS (BEFORE REFACTORING)                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  class User {                                                    │
│  ╔═══════════════════════════════════════════════════════════╗  │
│  ║ RESPONSIBILITY 1: DATA MANAGEMENT                         ║  │
│  ║  - constructor(private data: UserProps)                  ║  │
│  ║  - get(propName: string)                                 ║  │
│  ║  - set(update: UserProps)                                ║  │
│  ╚═══════════════════════════════════════════════════════════╝  │
│  ╔═══════════════════════════════════════════════════════════╗  │
│  ║ RESPONSIBILITY 2: EVENT HANDLING                         ║  │
│  ║  - events: { [key: string]: Callback[] }                  ║  │
│  ║  - on(eventName: string, callback: Callback)             ║  │
│  ║  - trigger(eventName: string)                            ║  │
│  ║  - type Callback = () => void                            ║  │
│  ╚═══════════════════════════════════════════════════════════╝  │
│  ╔═══════════════════════════════════════════════════════════╗  │
│  ║ RESPONSIBILITY 3: DATA PERSISTENCE                        ║  │
│  ║  - fetch(): void                                         ║  │
│  ║  - save(): void                                          ║  │
│  ║  - (Axios requests)                                      ║  │
│  ╚═══════════════════════════════════════════════════════════╝  │
│  }                                                              │
│                                                                  │
│  ❌ PROBLEMS:                                                   │
│  - Terlalu banyak responsibilities                             │
│  - Melanggar Single Responsibility Principle                   │
│  - Sulit di-maintain                                           │
│  - Sulit di-test                                               │
│  - Sulit di-extend                                             │
│  - "Mega class" anti-pattern                                   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Composition Solution Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│         COMPOSITION SOLUTION (AFTER REFACTORING)                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  SEPARATE CLASSES:                                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  📦 Eventing.ts  📦 Model.ts  📦 Sync.ts               │   │
│  │                                                             │   │
│  │  Eventing class     Model class       Sync class          │   │
│  │  - events           - data            - fetch()           │   │
│  │  - on()             - get()           - save()            │   │
│  │  - trigger()        - set()                               │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                    │                   │               │
│         └────────────────────┴───────────────────┘               │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  class User {                                           │   │
│  │    // Delegate to separate objects                       │   │
│  │    eventing: Eventing;  ← Composition!                  │   │
│  │    data: Model;         ← Composition!                  │   │
│  │    sync: Sync;           ← Composition!                  │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ✅ BENEFITS:                                                   │
│  - Setiap class punya SATU responsibility                      │
│  - Reusable across different models                           │
│  - Easier to test                                              │
│  - Easier to maintain                                          │
│  - Follows SOLID principles                                    │
│  - Better code organization                                    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Eventing Extraction Process

```
┌─────────────────────────────────────────────────────────────────┐
│           EVENTING EXTRACTION: STEP-BY-STEP                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  STEP 1: Identify Eventing Components in User.ts                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  // src/models/User.ts                                  │   │
│  │                                                         │   │
│  │  // Type alias                                          │   │
│  │  type Callback = () => void;                            │   │
│  │                                                         │   │
│  │  class User {                                           │   │
│  │    // Property                                          │   │
│  │    events: { [key: string]: Callback[] } = {};          │   │
│  │                                                         │   │
│  │    // Methods                                            │   │
│  │    on(eventName: string, callback: Callback): void {    │   │
│  │      // ...                                              │   │
│  │    }                                                     │   │
│  │                                                         │   │
│  │    trigger(eventName: string): void {                   │   │
│  │      // ...                                              │   │
│  │    }                                                     │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 2: Create New File Eventing.ts                             │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  // src/models/Eventing.ts  ← NEW FILE!                 │   │
│  │                                                         │   │
│  │  type Callback = () => void;                            │   │
│  │                                                         │   │
│  │  export class Eventing {                               │   │
│  │    events: { [key: string]: Callback[] } = {};          │   │
│  │                                                         │   │
│  │    on(eventName: string, callback: Callback): void {    │   │
│  │      // Moved from User!                                │   │
│  │    }                                                     │   │
│  │                                                         │   │
│  │    trigger(eventName: string): void {                   │   │
│  │      // Moved from User!                                │   │
│  │    }                                                     │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 3: Remove from User.ts                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  // src/models/User.ts - CLEANED!                      │   │
│  │                                                         │   │
│  │  class User {                                           │   │
│  │    // Events, on, trigger REMOVED!                      │   │
│  │    // Only data management and sync left                │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 4: Wire Back to User (Coming Next Video)                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  // User will delegate to Eventing instance             │   │
│  │  class User {                                           │   │
│  │    eventing: Eventing;                                  │   │
│  │                                                         │   │
│  │    on(eventName, callback) {                            │   │
│  │      this.eventing.on(eventName, callback);             │   │
│  │    }                                                     │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Components Being Extracted

```
┌─────────────────────────────────────────────────────────────────┐
│            COMPONENTS EXTRACTED TO EVENTING CLASS                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  COMPONENT 1: Type Alias                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  type Callback = () => void;                            │   │
│  │                                                         │   │
│  │  Function type yang tidak return apa-apa               │   │
│  │  Digunakan untuk event callbacks                        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  COMPONENT 2: Events Property                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  events: { [key: string]: Callback[] } = {};            │   │
│  │                                                         │   │
│  │  Index signature untuk menyimpan callbacks              │   │
│  │  Key = event name (string)                              │   │
│  │  Value = array of Callback functions                    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  COMPONENT 3: On Method                                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  on(eventName: string, callback: Callback): void {      │   │
│  │    const handlers = this.events[eventName] || [];       │   │
│  │    handlers.push(callback);                             │   │
│  │    this.events[eventName] = handlers;                   │   │
│  │  }                                                      │   │
│  │                                                         │   │
│  │  Register event listener                                │   │
│  │  Add callback ke events storage                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  COMPONENT 4: Trigger Method                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  trigger(eventName: string): void {                     │   │
│  │    const handlers = this.events[eventName];             │   │
│  │    if (!handlers || handlers.length === 0) {             │   │
│  │      return;                                            │   │
│  │    }                                                     │   │
│  │    handlers.forEach(callback => callback());            │   │
│  │  }                                                      │   │
│  │                                                         │   │
│  │  Execute semua callbacks untuk event                    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Delegation Pattern (How It Will Work)

```
┌─────────────────────────────────────────────────────────────────┐
│            DELEGATION PATTERN: USER → EVENTING                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  BEFORE (Direct Implementation):                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  class User {                                           │   │
│  │    events = {};                                         │   │
│  │                                                         │   │
│  │    on(eventName, callback) {                            │   │
│  │      // User implements logic directly                  │   │
│  │    }                                                     │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  AFTER (Delegation):                                             │
│  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  class User {                                           │   │
│  │    eventing: Eventing;  ← Has-a Eventing               │   │
│  │                                                         │   │
│  │    on(eventName, callback) {                            │   │
│  │      // Delegate to Eventing instance                   │   │
│  │      this.eventing.on(eventName, callback);             │   │
│  │    }                                                     │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  BENEFITS OF DELEGATION:                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ✅ User doesn't need to know implementation details    │   │
│  │  ✅ Eventing can be reused by other classes             │   │
│  │  ✅ Eventing can be tested independently               │   │
│  │  ✅ Easy to swap Eventing implementation                │   │
│  │  ✅ Cleaner separation of concerns                     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### 🏗️ **Langkah 1: Identifikasi Mega User Class Problem**

Instruktur mengidentifikasi architectural problem:

**Current State:**
```typescript
class User {
  // Data management
  constructor(private data: UserProps) {}
  get(propName) { }
  set(update) { }

  // Event handling
  events = {};
  on(eventName, callback) { }
  trigger(eventName) { }

  // Data persistence
  fetch() { }
  save() { }
}
```

**Instruktur menjelaskan:**
> "The big issue with our user class right now is that it's got a ton of different functions that do very different things"

> "It had these three very big responsibilities"
> "I just want to try to refactor this thing using composition"
> "And I essentially want to extract that behavior into a separate class"

### 🔧 **Langkah 2: Composition Strategy**

Instruktur menjelaskan refactoring approach:

**Goal:**
- **Extract** functionality ke separate classes
- **Delegate** implementation dari User class
- **Maintain** same interface di User class

**Three Separate Classes:**
1. **Data Storage** - Manage user properties
2. **Eventing** - Handle event logic
3. **Persistence** - Handle sync (fetch/save)

**Instruktur menjelaskan:**
> "I want to have one class that's going to be responsible for storing data related to a user"
> "I want to have another that's responsible for all that eventing logic"
> "And then one more to handle the actual persistence of data"

> "We're still going to tie all these different systems together inside the user class"
> "But the actual functionality is going to be completely delegated to these outside objects"

### 📋 **Langkah 3: Pilih Eventing untuk Pertama**

Instruktur memilih eventing logic untuk diekstrak pertama:

**Kenapa Eventing Pertama?**
- Tidak ada kode lain yang memanggil `on` atau `trigger`
- Self-contained logic
- Easy to extract
- Good starting point

**Instruktur menjelaskan:**
> "The easiest place to get started is going to be that eventing logic we put together"
> "The on method and the trigger method, nothing else inside of our user class is calling those two methods right now"
> "So it should be really easy to extract them into some separate class"

### 📁 **Langkah 4: Buat File Eventing.ts**

Instruktur membuat file baru:

```typescript
// src/models/Eventing.ts
```

**Purpose:**
- Implement class untuk handle semua event logic
- Reusable di seluruh aplikasi
- Independent dari User class

**Instruktur menjelaskan:**
> "The goal of this file right here is to implement a class that's going to be responsible for handling all the different events tied to a user"

### ✂️ **Langkah 5: Pindahkan Type Alias Callback**

Instruktur memindahkan type alias:

**Dari User.ts:**
```typescript
type Callback = () => void;
```

**Ke Eventing.ts:**
```typescript
// src/models/Eventing.ts

type Callback = () => void;

export class Eventing {
  // ...
}
```

**Instruktur menjelaskan:**
> "We've got a broken type reference right here of callback"
> "Remember we had set up a type alias for that"
> "We define the type alias inside of user dots"
> "So I'm going to cut that type alias"
> "Flip back over to events and paste it at the top"

### ✂️ **Langkah 6: Pindahkan Events Property**

Instruktur memindahkan events property:

**Dari User.ts:**
```typescript
class User {
  events: { [key: string]: Callback[] } = {};
}
```

**Ke Eventing.ts:**
```typescript
export class Eventing {
  events: { [key: string]: Callback[] } = {};
}
```

**Instruktur menjelaskan:**
> "We had to find events as a property on our user class"
> "So now I want everything tied to handling events to be tied to last eventing"
> "I'm going to cut it out. And then paste that inside of eventing as well"

### ✂️ **Langkah 7: Pindahkan On Method**

Instruktur memindahkan on method:

**Dari User.ts:**
```typescript
on(eventName: string, callback: Callback): void {
  const handlers = this.events[eventName] || [];
  handlers.push(callback);
  this.events[eventName] = handlers;
}
```

**Ke Eventing.ts:**
```typescript
export class Eventing {
  events: { [key: string]: Callback[] } = {};

  on(eventName: string, callback: Callback): void {
    const handlers = this.events[eventName] || [];
    handlers.push(callback);
    this.events[eventName] = handlers;
  }
}
```

**Instruktur menjelaskan:**
> "I'm going to find the on method right here. I'm going to cut it. And paste it into eventing"

### ✂️ **Langkah 8: Pindahkan Trigger Method**

Instruktur memindahkan trigger method:

**Dari User.ts:**
```typescript
trigger(eventName: string): void {
  const handlers = this.events[eventName];
  if (!handlers || handlers.length === 0) {
    return;
  }
  handlers.forEach(callback => callback());
}
```

**Ke Eventing.ts:**
```typescript
export class Eventing {
  events: { [key: string]: Callback[] } = {};

  on(eventName: string, callback: Callback): void {
    const handlers = this.events[eventName] || [];
    handlers.push(callback);
    this.events[eventName] = handlers;
  }

  trigger(eventName: string): void {
    const handlers = this.events[eventName];
    if (!handlers || handlers.length === 0) {
      return;
    }
    handlers.forEach(callback => callback());
  }
}
```

**Instruktur menjelaskan:**
> "I'm going to find Trigger. I'm going to cut it. And I'm going to paste it inside of eventing as well"

### ✅ **Langkah 9: Complete Eventing Class**

Setelah semua dipindahkan, Eventing.ts lengkap:

```typescript
// src/models/Eventing.ts

type Callback = () => void;

export class Eventing {
  events: { [key: string]: Callback[] } = {};

  on(eventName: string, callback: Callback): void {
    const handlers = this.events[eventName] || [];
    handlers.push(callback);
    this.events[eventName] = handlers;
  }

  trigger(eventName: string): void {
    const handlers = this.events[eventName];
    if (!handlers || handlers.length === 0) {
      return;
    }
    handlers.forEach(callback => callback());
  }
}
```

**Instruktur mengkonfirmasi:**
> "So we've now extracted everything around handling events into a separate class"

### 🔄 **Langkah 10: Preview Wiring Back to User**

Instruktur memberi preview untuk next video:

**Yang Akan Dilakukan:**
```typescript
// src/models/User.ts
import { Eventing } from './Eventing';

export class User {
  // User akan punya Eventing instance
  eventing: Eventing;

  constructor() {
    this.eventing = new Eventing();
  }

  // Delegate on ke Eventing
  on(eventName: string, callback: Callback): void {
    this.eventing.on(eventName, callback);
  }

  // Delegate trigger ke Eventing
  trigger(eventName: string): void {
    this.eventing.trigger(eventName);
  }
}
```

**Instruktur menjelaskan:**
> "We want to make sure that whenever we create a user, we have the ability to essentially throw in some module or some class or some object to use for handling events"

> "Now that we've extracted all that event logic, we're going to figure out how to wire it back in to our user"

## 4. Bedah Kode & Refactoring

### Before Refactoring (User.ts)

```typescript
// src/models/User.ts
import axios, { AxiosResponse } from 'axios';

type Callback = () => void;  ← Type alias di User

interface UserProps {
  id?: number;
  name?: string;
  age?: number;
}

export class User {
  events: { [key: string]: Callback[] } = {};  ← Property di User

  constructor(private data: UserProps) {}

  get(propName: string): string | number {
    return this.data[propName];
  }

  set(update: UserProps): void {
    Object.assign(this.data, update);
  }

  on(eventName: string, callback: Callback): void {  ← Method di User
    const handlers = this.events[eventName] || [];
    handlers.push(callback);
    this.events[eventName] = handlers;
  }

  trigger(eventName: string): void {  ← Method di User
    const handlers = this.events[eventName];
    if (!handlers || handlers.length === 0) {
      return;
    }
    handlers.forEach(callback => callback());
  }

  fetch(): void { }

  save(): void { }
}
```

### After Refactoring (Eventing.ts)

```typescript
// src/models/Eventing.ts
type Callback = () => void;  ← Type alias dipindahkan

export class Eventing {
  events: { [key: string]: Callback[] } = {};  ← Property dipindahkan

  on(eventName: string, callback: Callback): void {  ← Method dipindahkan
    const handlers = this.events[eventName] || [];
    handlers.push(callback);
    this.events[eventName] = handlers;
  }

  trigger(eventName: string): void {  ← Method dipindahkan
    const handlers = this.events[eventName];
    if (!handlers || handlers.length === 0) {
      return;
    }
    handlers.forEach(callback => callback());
  }
}
```

### After Refactoring (User.ts - Cleaned)

```typescript
// src/models/User.ts
import axios, { AxiosResponse } from 'axios';

// type Callback DIHAPUS!
// events property DIHAPUS!
// on() method DIHAPUS!
// trigger() method DIHAPUS!

interface UserProps {
  id?: number;
  name?: string;
  age?: number;
}

export class User {
  // Eventing stuff GONE!

  constructor(private data: UserProps) {}

  get(propName: string): string | number {
    return this.data[propName];
  }

  set(update: UserProps): void {
    Object.assign(this.data, update);
  }

  fetch(): void { }

  save(): void { }
}
```

### Benefits of This Refactoring

```typescript
// ═══════════════════════════════════════════════════════════
// BENEFIT 1: REUSABILITY
// ═══════════════════════════════════════════════════════════
// Eventing class bisa digunakan oleh models lain!

class Post {
  eventing: Eventing;  ← Same Eventing class!
}

class Comment {
  eventing: Eventing;  ← Same Eventing class!
}

// ═══════════════════════════════════════════════════════════
// BENEFIT 2: TESTABILITY
// ═══════════════════════════════════════════════════════════
// Bisa test Eventing secara independent

test('Eventing on and trigger', () => {
  const eventing = new Eventing();
  let called = false;

  eventing.on('test', () => { called = true; });
  eventing.trigger('test');

  expect(called).toBe(true);
});

// ═══════════════════════════════════════════════════════════
// BENEFIT 3: MAINTAINABILITY
// ═══════════════════════════════════════════════════════════
// Perubahan event logic hanya di Eventing.ts

// Update trigger logic? Hanya di satu file!

// ═══════════════════════════════════════════════════════════
// BENEFIT 4: SEPARATION OF CONCERNS
// ═══════════════════════════════════════════════════════════
// User class fokus ke user-specific logic
// Eventing class fokus ke event logic

class User {
  // User-related logic only
  get() { }
  set() { }
  fetch() { }
  save() { }
}

class Eventing {
  // Event-related logic only
  on() { }
  trigger() { }
}
```

### Refactoring Checklist

```typescript
// ✅ COMPLETED:
// [x] Create Eventing.ts file
// [x] Move type Callback alias
// [x] Move events property
// [x] Move on() method
// [x] Move trigger() method
// [x] Export Eventing class

// ⏳ PENDING (Next Video):
// [ ] Import Eventing into User
// [ ] Create Eventing instance in User
// [ ] Delegate on() to eventing.on()
// [ ] Delegate trigger() to eventing.trigger()
// [ ] Test delegation works
```

### Single Responsibility Principle (SRP)

```typescript
// ═══════════════════════════════════════════════════════════
// VIOLATION (Before)
// ═══════════════════════════════════════════════════════════
class User {
  // ❌ VIOLATES SRP
  // Reason: Changes to events require changing User class
  //         Changes to sync require changing User class

  events = {};
  on() { }
  trigger() { }
  fetch() { }
  save() { }
}

// ═══════════════════════════════════════════════════════════
// COMPLIANCE (After)
// ═══════════════════════════════════════════════════════════
class Eventing {
  // ✅ SINGLE RESPONSIBILITY: Event handling
  events = {};
  on() { }
  trigger() { }
}

class User {
  // ✅ SINGLE RESPONSIBILITY: User data & sync
  fetch() { }
  save() { }
}

// Changes to events don't affect User
// Changes to User don't affect Eventing
```

### File Structure After Refactoring

```
src/models/
├── User.ts           ← Data management + sync
├── Eventing.ts       ← Event handling (NEW!)
└── (future) Model.ts ← Data storage (coming soon)
```

---

## 📋 Summary: Eventing Extraction Refactoring

1. ✅ **Mega User Class Problem Identified:**
   - User class doing too many things
   - Violates Single Responsibility Principle
   - Hard to maintain, test, dan extend

2. ✅ **Composition Strategy Chosen:**
   - Extract functionality ke separate classes
   - Delegate implementation dari User
   - Maintain same interface

3. ✅ **Eventing Class Created:**
   - New file: Eventing.ts
   - Contains type Callback
   - Contains events property
   - Contains on() method
   - Contains trigger() method

4. ✅ **Extraction Process:**
   - Cut dari User.ts
   - Paste ke Eventing.ts
   - Fix type references
   - Move all event-related code

5. ✅ **Benefits Achieved:**
   - Eventing reusable across models
   - Easier to test independently
   - Better separation of concerns
   - Cleaner User class

---

## 🎯 Next Steps

Eventing logic sudah diekstrak! Selanjutnya:
- **Wire Eventing back ke User** class
- Create Eventing instance di User constructor
- Delegate on() dan trigger() methods
- Test delegation works correctly
- Continue refactoring Model dan Sync

**Next Up:** Wiring Eventing ke User dengan Delegation! 🔌⚡
