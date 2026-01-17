# Implementasi Getter Accessor untuk Method Delegation

## 1. Inti Pembahasan (TL;DR)

Kita akan mengimplementasikan methods `on()`, `trigger()`, dan `get()` menggunakan **getter accessor** yang mengembalikan **reference ke function** dari sub-modules, bukan memanggil function tersebut. Ini memungkinkan kita menghindari **duplication of method signatures** - jika signature function di sub-module berubah, kita tidak perlu update User class. Pattern ini disebut **function reference delegation**.

---

## 2. Visualisasi Konsep (Design Pattern)

### Diagram: Traditional Method vs Getter Accessor

```
┌─────────────────────────────────────────────────────────────────┐
│  TRADITIONAL METHOD DELEGATION (❌ BAD)                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  class User {                                                   │
│    on(eventName: string, callback: Callback): void {           │
│      this.events.on(eventName, callback);  // Manual forwarding │
│    }                                                            │
│  }                                                              │
│                                                                 │
│  MASALAH:                                                       │
│  ❌ Harus copy-paste signature                                  │
│  ❌ Jika events.on() berubah → User.on() harus di-update        │
│  ❌ Banyak boilerplate code                                     │
│  ❌ Duplication of type information                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  GETTER ACCESSOR DELEGATION (✅ GOOD)                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  class User {                                                   │
│    get on() {                                                  │
│      return this.events.on;  // Return reference, not call!    │
│    }                                                            │
│  }                                                              │
│                                                                 │
│  KEUNTUNGAN:                                                    │
│  ✅ Tidak perlu copy signature                                  │
│  ✅ Jika events.on() berubah → User tetap work                  │
│  ✅ Minimal code                                                │
│  ✅ Single source of truth untuk signature                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Diagram: Function Reference Flow

```
┌─────────────────────────────────────────────────────────────┐
│  FUNCTION REFERENCE MECHANISM                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  CODE:                                                      │
│  user.on('change', callback);                               │
│                                                             │
│  STEP 1: Access user.on                                     │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  class User {                                       │   │
│  │    get on() {                                      │   │
│  │      return this.events.on;  // ← Return function   │   │
│  │    }                                               │   │
│  │  }                                                 │   │
│  └─────────────────────────────────────────────────────┘   │
│           ↓                                                   │
│  Result: Reference ke events.on function                     │
│  (NOT the result of calling events.on!)                      │
│                                                             │
│  STEP 2: Call the returned function                          │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  events.on('change', callback)  // ← Invoked now!   │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  KEY POINT:                                                 │
│  user.on → Return function reference                        │
│  user.on(...) → Invoke the returned function                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Flow: Comparison Approach

```
┌─────────────────────────────────────────────────────────────┐
│  APPROACH COMPARISON                                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  APPROACH 1: Traditional Method Delegation                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  // User class                                      │   │
│  │  on(eventName: string, callback: Callback): void {  │   │
│  │    this.events.on(eventName, callback);             │   │
│  │  }                                                  │   │
│  │                                                     │   │
│  │  // Eventing class                                  │   │
│  │  on(eventName: string, callback: Callback): void {  │   │
│  │    // implementation...                             │   │
│  │  }                                                  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  PROBLEM: Duplication!                                      │
│  - Signature ditulis 2x                                     │
│  - Jika berubah di Eventing → harus update di User          │
│                                                             │
│  ────────────────────────────────────────────────────────   │
│                                                             │
│  APPROACH 2: Getter Accessor (Winner!)                      │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  // User class                                      │   │
│  │  get on() {                                         │   │
│  │    return this.events.on;  // Reference only!       │   │
│  │  }                                                  │   │
│  │                                                     │   │
│  │  // Eventing class                                  │   │
│  │  on(eventName: string, callback: Callback): void {  │   │
│  │    // implementation...                             │   │
│  │  }                                                  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  SOLUTION: Single Source of Truth!                         │
│  - Signature hanya di Eventing                             │
│  - User hanya return reference                            │
│  - Perubahan otomatis reflected                            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Tabel Perbandingan: Implementation Style

| Aspect | Traditional Method | Getter Accessor |
|--------|-------------------|-----------------|
| **Code Amount** | ❌ Many lines | ✅ 1 line |
| **Signature Duplication** | ❌ Duplicated | ✅ Single source |
| **Maintenance** | ❌ Manual update needed | ✅ Automatic |
| **Type Safety** | ⚠️ Manual sync | ✅ Auto-synced |
| **When signature changes** | ❌ Must update User class | ✅ No changes needed |
| **Example** | `on(name, cb) { this.events.on(name, cb); }` | `get on() { return this.events.on; }` |

---

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Masalah dengan Traditional Method Delegation

Instruktur mulai dengan menunjukkan masalah traditional approach:

**Langkah 1: Cek Signature di Eventing Class**

```typescript
// events.ts
class Eventing {
  on(eventName: string, callback: Callback): void {
    // implementation...
  }
}
```

**Langkah 2: Implementasi di User (Traditional)**

```typescript
// User.ts
class User {
  on(eventName: string, callback: Callback): void {
    // Manual forwarding - harus copy signature!
    this.events.on(eventName, callback);
  }
}
```

**Masalah Utama:**

1. **Duplication of Signature:**
   - `eventName: string, callback: Callback` ditulis 2x
   - Type information duplikat

2. **Maintenance Nightmare:**
   ```typescript
   // Jika Eventing.on() berubah signature:
   on(eventName: string, callback: Callback, priority?: number): void {
     // Uh oh! User.on() sekarang OUTDATED!
     // Harus manual update di setiap class yang pakai Eventing
   }
   ```

3. **Scalability Issues:**
   - Jika 10 classes pakai Eventing → must update 10 files
   - Error-prone dan mudah lupa

Instruktur berkata:
> "That could potentially be a real nightmare because hey, in theory, if we start changing this method right here, we would have to go to every separate class inside of our application that made use of eventing and do a refactor there as well."

---

### Konsep B: Getter Accessor Solution

Instruktur memperkenalkan **getter accessor approach**:

**Implementation:**

```typescript
// User.ts
class User {
  // Getter accessor
  get on() {
    return this.events.on;  // Return reference, NOT call!
  }
}
```

**Key Point:**
```typescript
return this.events.on;  // ← NO parentheses!
// NOT: return this.events.on();  // ← This would CALL the function
```

**Perbedaan Mendasar:**
- `this.events.on` → Reference ke function object
- `this.events.on()` → Result of calling the function

---

### Konsep C: Cara Kerja Getter Accessor

Mari kita break down bagaimana ini bekerja:

#### **Step 1: Define Getter**

```typescript
class User {
  constructor(private events: Eventing) {}

  get on() {
    return this.events.on;
  }
}
```

#### **Step 2: Usage di Caller Code**

```typescript
const user = new User(/*...*/);

// OPTION 1: Assign ke variable dulu
const onFunction = user.on;  // onFunction sekarang = events.on reference
onFunction('change', () => console.log('Changed!'));

// OPTION 2: Call langsung (lebih common)
user.on('change', () => console.log('Changed!'));
```

#### **Step 3: Apa yang Terjadi?**

```typescript
user.on('change', callback);
// ↓
// 1. Access user.on property
// 2. Getter runs: return this.events.on
// 3. Result: Reference ke events.on function
// 4. Parentheses (...) invoke the returned function
// 5. Final: events.on('change', callback)
```

---

### Konsep D: The "Leap of Faith" Concept

Instruktur menekankan konsep penting ini:

**Critical Understanding:**

```typescript
get on() {
  return this.events.on;  // ← Return function REFERENCE
}
```

**Bukan ini:**
```typescript
get on() {
  return this.events.on();  // ← Wrong! This CALLS the function
}
```

**Visualisasi:**

```
┌─────────────────────────────────────────────────────────────┐
│  THE PARENTHESIS MYSTERY                                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  CODE: user.on('change', callback);                         │
│                                                             │
│  BREAKDOWN:                                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  user.on                                            │   │
│  │    ↓                                                │   │
│  │  Getter runs: return this.events.on                │   │
│  │    ↓                                                │   │
│  │  Result: Function reference (not called yet!)      │   │
│  └─────────────────────────────────────────────────────┘   │
│           ↓                                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  ('change', callback)                               │   │
│  │    ↓                                                │   │
│  │  Parentheses INVOKE the function reference          │   │
│  │    ↓                                                │   │
│  │  events.on('change', callback) is executed          │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  KEY:                                                       │
│  - First part: user.on → Access getter → Return reference  │
│  - Second part: (...) → Invoke that reference              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

Instruktur berkata:
> "The real leap of faith you need to make here is understanding that I am not trying to call a function right here. Instead, I am trying to return a reference to the events.on method."

---

### Konsep E: Implementasi untuk trigger dan get

Instruktur menerapkan pattern yang sama untuk dua methods lain:

**Trigger Method:**

```typescript
class User {
  constructor(
    private events: Eventing,
    private attributes: Attributes<UserProps>
  ) {}

  get on() {
    return this.events.on;
  }

  // Same pattern for trigger
  get trigger() {
    return this.events.trigger;
  }
}
```

**Get Method:**

```typescript
class User {
  // ... other code

  // Funny syntax! "get get"
  get get() {
    return this.attributes.get;
  }
}
```

**Usage:**

```typescript
// All work the same way!
user.on('change', callback);
user.trigger('change');
user.get('name');  // Calls attributes.get('name')
```

---

## 4. Bedah Kode & Demonstrasi

### Demo 1: Traditional Delegation (Problem)

```typescript
// User.ts - Manual Delegation
class User {
  constructor(private events: Eventing) {}

  // ❌ BAD: Manual signature duplication
  on(eventName: string, callback: Callback): void {
    this.events.on(eventName, callback);
  }

  trigger(eventName: string): void {
    this.events.trigger(eventName);
  }
}

// Eventing.ts
class Eventing {
  on(eventName: string, callback: Callback): void {
    // implementation
  }

  // Uh oh! If we add this parameter:
  on(eventName: string, callback: Callback, priority?: number): void {
    // Now User.on() is OUTDATED! 😱
  }
}
```

**Problem:**
- User class now has wrong signature
- No compile error (TypeScript thinks it's fine)
- Runtime bugs possible

---

### Demo 2: Getter Accessor (Solution)

```typescript
// User.ts - Getter Delegation
class User {
  constructor(private events: Eventing) {}

  // ✅ GOOD: No signature duplication
  get on() {
    return this.events.on;
  }

  get trigger() {
    return this.events.trigger;
  }
}

// Eventing.ts - Can change freely!
class Eventing {
  // Change signature here:
  on(eventName: string, callback: Callback, priority?: number): void {
    // implementation
  }
}

// ✅ User.on() automatically picks up new signature!
// No changes needed in User class!
```

---

### Demo 3: Testing the Getter

```typescript
// index.ts

const user = new User({ id: 1, name: 'Budi', age: 25 });

// OPTION 1: Two-step process
const onFunction = user.on;  // Get reference
onFunction('change', () => console.log('Changed'));

// OPTION 2: One-step (preferred)
user.on('change', () => console.log('Changed'));

// Both work identically!
```

**TypeScript Type Inference:**

```typescript
// TypeScript knows:
user.on;  // Type: (eventName: string, callback: Callback) => void

// Same as events.on!
```

---

### Visualisasi Type Flow

```
┌─────────────────────────────────────────────────────────────┐
│  TYPE INFERENCE WITH GETTER                                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Eventing.on:                                               │
│  (eventName: string, callback: Callback) => void            │
│                                                             │
│  User.on (getter):                                          │
│  get on(): (eventName: string, callback: Callback) => void  │
│  // TypeScript auto-infers return type!                    │
│                                                             │
│  user.on:                                                   │
│  (eventName: string, callback: Callback) => void            │
│  // Same type as Eventing.on!                              │
│                                                             │
│  CHANGE DETECTION:                                          │
│  If Eventing.on signature changes...                        │
│  → User.on type automatically updates ✓                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. Advanced Concepts

### Function Reference vs Function Call

**Critical Distinction:**

```typescript
// Function REFERENCE (no parentheses)
const func = someObject.method;  // func = reference to method

// Function CALL (with parentheses)
const result = someObject.method();  // result = return value
```

**Real-world Example:**

```typescript
class Calculator {
  add(a: number, b: number): number {
    return a + b;
  }
}

const calc = new Calculator();

// REFERENCE
const addFunc = calc.add;  // addFunc = function reference
addFunc(5, 3);  // 8

// CALL
const result = calc.add(5, 3);  // result = 8
```

---

### Limitation of Getter Approach

Instruktur mentions that there's an even better approach coming later:

**Current Approach (Getter):**
```typescript
class User {
  get on() {
    return this.events.on;
  }
}
```

**Future Approach (Even Better):**
```typescript
// Hint: Possibly using constructor parameter properties
class User {
  constructor(
    public on = events.on,  // Direct assignment?
    // But this has issues with initialization order
  ) {}
}
```

**Why Not Yet?**
- Initialization order issues
- Constructor complexity
- Need to solve current implementation first

Instruktur berkata:
> "We're going to look at another way of handling this later on. That's going to even further condense the syntax a little bit more and will make life even easier than it is with the getters. However, we can't use this syntax just yet because of some really funky stuff around how we are initializing these different sub module properties."

---

## 6. Catatan Penting untuk Materi Selanjutnya

### Apa yang Sudah Kita Capai?

✅ **Implementasi 3 Methods dengan Getter:**
- `get on()` → Delegates to events.on
- `get trigger()` → Delegates to events.trigger
- `get get()` → Delegates to attributes.get

✅ **Single Source of Truth:**
- Signature hanya di sub-modules
- User class hanya return reference
- Changes automatically reflected

✅ **Solved Maintenance Problem:**
- No more manual signature updates
- Type safety maintained
- Less boilerplate code

### Apa Selanjutnya?

Instruktur memberikan teaser:
> "But let's do a quick test in the next video we're going to test out, say, our get method and we're going to very quickly run into an error message. So we're going to figure out why we are still seeing an error and we'll figure out a fix for it."

**Mystery Error Coming! 🔍**
- `get()` method akan di-test
- Akan muncul error message
- Perlu figure out kenapa dan bagaimana fix-nya

---

## 7. Referensi Tambahan

### TypeScript Official Docs:
- [Getters and Setters](https://www.typescriptlang.org/docs/handbook/2/classes.html#getters--setters)
- [Function Types](https://www.typescriptlang.org/docs/handbook/2/functions.html#function-types)
- [Type Inference](https://www.typescriptlang.org/docs/handbook/type-inference.html)

### JavaScript Concepts:
**First-Class Functions:**
- Functions can be passed as values
- Functions can be returned from functions
- Functions can be assigned to variables

**Method References:**
```typescript
const obj = {
  method() { return 'hello'; }
};

const methodRef = obj.method;  // Reference
methodRef();  // 'hello'
```

### Design Patterns:
**Proxy Pattern:**
- User acts as proxy to sub-modules
- Forwards calls transparently

**Facade Pattern:**
- Simplified interface to complex subsystem
- Getter is a type of facade

---

**Catatan:** Kita sekarang telah mengimplementasikan 3 methods dengan pattern yang sangat elegant! Tapi ada error yang akan muncul di materi berikutnya. Apa penyebabnya? Stay tuned! 🎯

**Tips:** Perhatikan betul perbedaan antara `this.events.on` (reference) dan `this.events.on()` (call). Ini adalah konsep kunci yang sering membingungkan developer JavaScript/TypeScript! 🔑
