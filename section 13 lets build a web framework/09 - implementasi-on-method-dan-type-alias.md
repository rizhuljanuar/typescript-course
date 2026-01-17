# Implementasi On Method: Type Alias dan Function Signatures

## 1. Inti Pembahasan (TL;DR)

Kita mulai mengimplementasikan eventing framework dengan method `on(eventName: string, callback: Callback)`. Untuk type annotation yang clean, instruktur memperkenalkan **type alias** untuk function types. Kita buat type `Callback` yang merepresentasikan function dengan no arguments dan no return value: `type Callback = () => void`. Ini membuat kode lebih readable daripada menulis function type inline (`() => void`). Masalah besar berikutnya: bagaimana menyimpan dan mengelola banyak events dengan berbagai nama berbeda? Ini akan dijelaskan dengan diagram di video selanjutnya.

## 2. Visualisasi Konsep (Type System)

### Function Type: Inline vs Type Alias

```
┌─────────────────────────────────────────────────────────────────┐
│           FUNCTION TYPE ANNOTATION STYLES                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  STYLE 1: INLINE (Confusing)                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  on(eventName: string, callback: () => void) {          │   │
│  │                           └──────┬──────┘               │   │
│  │                                  └─ Function type inline │   │
│  │  }                                                      │   │
│  │                                                          │   │
│  │  ⚠️ Problem:                                            │   │
│  │  - Sulit dibaca                                         │   │
│  │  - Bisa dikira function definition                      │   │
│  │  - Confusing saat ada arrow functions di kode          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  STYLE 2: TYPE ALIAS (Clear) ✅                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  type Callback = () => void;  ← Type alias              │   │
│  │                                                          │   │
│  │  on(eventName: string, callback: Callback) {            │   │
│  │                          └───────┬───────┘              │   │
│  │                                  └─ Lebih clear!        │   │
│  │  }                                                      │   │
│  │                                                          │   │
│  │  ✅ Benefits:                                           │   │
│  │  - Reusable                                             │   │
│  │  - Self-documenting                                     │   │
│  │  - Lebih mudah dibaca                                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Type Alias Syntax Breakdown

```
┌─────────────────────────────────────────────────────────────────┐
│              TYPE ALIAS SYNTAX BREAKDOWN                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  type Callback = () => void;                                    │
│  ─────┬─────────┬────┬──┬────┬                                 │
│       │         │    │  │    │                                 │
│       │         │    │  │    └─ Return type: void              │
│       │         │    │  └─ Arrow (function syntax)             │
│       │         │    └─ Empty parameters (no args)             │
│       │         └─ Assignment operator                         │
│       └─ Type alias name (capitalized by convention)           │
│                                                                  │
│  Equivalent inline syntax:                                      │
│  () => void                                                    │
│  ─┬─┬──┬──┬                                                   │
│   │ │  │  └─ Return type                                      │
│   │ │  └─ Arrow                                               │
│   │ └─ Empty params                                            │
│   └─ Parentheses (required for function type)                  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Event Storage Challenge

```
┌─────────────────────────────────────────────────────────────────┐
│              EVENT STORAGE PROBLEM                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  CHALLENGE: Bagaimana menyimpan events dengan berbagai nama?    │
│                                                                  │
│  user.on('change', callback1);  ← Register untuk 'change'       │
│  user.on('save', callback2);    ← Register untuk 'save'         │
│  user.on('change', callback3);  ← Register untuk 'change' lagi  │
│  user.on('fetch', callback4);   ← Register untuk 'fetch'        │
│                                                                  │
│  Kita butuh struktur data yang bisa:                            │
│  1. Simpan banyak event names berbeda                          │
│  2. Simpan banyak callbacks per event name                     │
│  3. Mudah diakses saat trigger()                               │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  STRUCTURE YANG DIBUTUHKAN:                              │   │
│  │                                                          │   │
│  │  events = {                                             │   │
│  │    'change': [callback1, callback3],  ← Array of funcs  │   │
│  │    'save': [callback2],                     ← Array      │   │
│  │    'fetch': [callback4]                     ← Array      │   │
│  │  }                                                      │   │
│  │                                                         │   │
│  │  Key = Event name (string)                              │   │
│  │  Value = Array of callbacks                             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### DOM Events Comparison

| Aspect | DOM Events | Our Custom Events |
|--------|-----------|-------------------|
| **Event Types** | `'click'`, `'hover'`, `'drag'`, etc. | `'change'`, `'save'`, `'fetch'`, etc. |
| **Built-in** | ✅ Browser provides | ❌ We define ourselves |
| **Unlimited Types** | ✅ Many predefined | ✅ Any string we want |
| **Multiple Listeners** | ✅ Can add multiple | ✅ Can add multiple |
| **Storage** | 🔒 Browser handles | 🔧 We must implement |

## 3. Penjelasan Detail (Step-by-Step)

### 📝 **Langkah 1: Stub On dan Trigger Methods**

Instruktur mulai dengan membuat stub untuk dua methods:

```typescript
// src/models/User.ts

export class User {
  constructor(private data: UserProps) {}

  get(propName: string): string | number | undefined {
    return this.data[propName];
  }

  set(update: UserProps): void {
    Object.assign(this.data, update);
  }

  // New methods - stubs
  on(eventName: string, callback: Callback): void {
    // Implementation
  }

  trigger(eventName: string): void {
    // Implementation
  }
}
```

### 🏷️ **Langkah 2: Parameter Naming**

Instruktur memilih nama parameter yang jelas:

```typescript
// ❌ Confusing - bisa dikira user's name
on(name: string, callback: Callback)

// ✅ Clear - jelas ini event name
on(eventName: string, callback: Callback)
```

**Kenapa `eventName` lebih baik?**
- Tidak ambigu dengan `user.name` property
- Lebih descriptive
- Lebih jelas maksudnya

### 🎯 **Langkah 3: Function Type Annotation**

Instruktur mulai dengan inline function type:

```typescript
on(eventName: string, callback: () => void): void
//                              └──────┬──────┘
//                                     └─ Function type inline
```

**Breakdown:**
- `() => void` berarti:
  - `()` - Tidak menerima arguments
  - `=>` - Function syntax
  - `void` - Tidak mengembalikan value

**Problem dengan Inline Syntax:**
Instruktur menjelaskan:
> "If this syntax looks a little bit nasty"

**Kenapa "nasty"?**
```typescript
// Bisa dikira ini function definition:
callback: () => void

// Padahal ini type annotation!
// Bukan arrow function yang sebenarnya
```

### ✨ **Langkah 4: Type Alias untuk Clarity**

Instruktur membuat type alias di bagian atas file:

```typescript
// src/models/User.ts

// Type alias untuk function type
type Callback = () => void;

export class User {
  // ...

  on(eventName: string, callback: Callback): void {
    // Lebih clear!
  }
}
```

**Syntax Type Alias:**
```typescript
type Callback = () => void;
//   └───────┬────┘   └──┬──┘
//           │          └─ Function type yang di-alias
//           └─ Nama type (capitalized by convention)
```

**Benefits Type Alias:**
1. **Reusable** - Bisa digunakan di multiple places
2. **Self-documenting** - Nama `Callback` jelas maknanya
3. **Less confusion** - Tidak dikira function definition
4. **Easy to update** - Ubah di satu tempat, apply everywhere

**Instruktur menekankan:**
> "Creating a type alias like this helps to add just a little bit of clarity to our code"

### 🤔 **Langkah 5: The Big Challenge - Event Storage**

Instruktur mengidentifikasi masalah besar:

**Problem:**
```typescript
// Kita bisa menerima berbagai event names:
user.on('change', callback1);
user.on('save', callback2);
user.on('fetch', callback3);
user.on('update', callback4);
// ... dan seterusnya

// Kita butuh cara untuk:
// 1. Store semua events ini
// 2. Catalog mereka dengan event name
// 3. Ready untuk dipanggil saat trigger()
```

**Instruktur menjelaskan:**
> "We need a way to store all these events"
> "Catalog them and get them ready to be called at some future point in time"

### 🌐 **Comparison dengan DOM Events**

Instruktur menggunakan analogi DOM events untuk menjelaskan:

**DOM Events:**
```javascript
// Browser punya banyak built-in event types:
element.addEventListener('click', callback);
element.addEventListener('hover', callback);
element.addEventListener('drag', callback);
element.addEventListener('mouseup', callback);
element.addEventListener('mouseover', callback);
// ... dan banyak lagi
```

**Custom Events:**
```typescript
// Kita butuh sistem yang sama:
user.on('change', callback);
user.on('save', callback);
user.on('fetch', callback);
// ... bisa tambah lebih banyak types
```

**Persamaan:**
- Banyak event types berbeda
- Bisa register multiple listeners
- Perlu storage mechanism yang flexible

**Perbedaan:**
- DOM events = Browser handles storage
- Custom events = We must implement storage

### 📊 **Mental Model untuk Event Storage**

Instruktur memberi hint tentang solution (detail di next video):

```typescript
// Struktur yang dibutuhkan (mental model):
events = {
  'change': [callback1, callback2, callback3],
  'save': [callback4, callback5],
  'fetch': [callback6]
}

// Key = Event name (string)
// Value = Array of callback functions
```

**Requirements:**
1. ✅ Support unlimited event names
2. ✅ Support multiple callbacks per event
3. ✅ Easy access by event name
4. ✅ Easy to iterate and execute

## 4. Bedah Kode & Type System

### Function Type Annotations Deep Dive

```typescript
// TYPE 1: Function with no args, no return
type Callback = () => void;

// TYPE 2: Function with args, no return
type CallbackWithData = (data: any) => void;

// TYPE 3: Function with args, with return
type Mapper = (input: string) => number;

// TYPE 4: Function with multiple args
type Handler = (event: string, data: any) => boolean;

// Usage examples:
const cb1: Callback = () => {
  console.log('No args, no return');
};

const cb2: CallbackWithData = (data) => {
  console.log('Has data:', data);
};

const cb3: Mapper = (input) => {
  return input.length;
};
```

### Type Alias Benefits Comparison

```typescript
// ❌ WITHOUT Type Alias
class User {
  on(eventName: string, callback: () => void): void { }
  trigger(eventName: string, callback: () => void): void { }
  register(eventName: string, callback: () => void): void { }
  unregister(eventName: string, callback: () => void): void { }
  // Repetitive dan bisa typo
}

// ✅ WITH Type Alias
type Callback = () => void;

class User {
  on(eventName: string, callback: Callback): void { }
  trigger(eventName: string, callback: Callback): void { }
  register(eventName: string, callback: Callback): void { }
  unregister(eventName: string, callback: Callback): void { }
  // Consistent, reusable, maintainable
}
```

### Complete User.ts So Far

```typescript
// src/models/User.ts

// Type alias untuk callback
type Callback = () => void;

// Interface dengan optional properties
interface UserProps {
  name?: string;
  age?: number;
}

export class User {
  constructor(private data: UserProps) {}

  // Get data
  get(propName: string): string | number | undefined {
    return this.data[propName];
  }

  // Set data
  set(update: UserProps): void {
    Object.assign(this.data, update);
  }

  // Register event listener (stub)
  on(eventName: string, callback: Callback): void {
    // TODO: Implement event storage
  }

  // Trigger event (stub)
  trigger(eventName: string): void {
    // TODO: Execute all callbacks for this event
  }
}
```

### Event Storage Options Analysis

**Option 1: Object with Arrays** (Likely Solution)
```typescript
private events: { [key: string]: Callback[] } = {};

// Usage:
this.events['change'] = [callback1, callback2];
this.events['save'] = [callback3];
```

**Option 2: Map**
```typescript
private events = new Map<string, Callback[]>();

// Usage:
this.events.set('change', [callback1, callback2]);
this.events.set('save', [callback3]);
```

**Option 3: Multiple Arrays**
```typescript
private changeEvents: Callback[] = [];
private saveEvents: Callback[] = [];

// Not flexible - hardcode event names
```

### Function Type Syntax Common Patterns

```typescript
// PATTERN 1: No args, no return
() => void

// PATTERN 2: With args, no return
(arg1: Type1, arg2: Type2) => void

// PATTERN 3: No args, with return
() => ReturnType

// PATTERN 4: With args, with return
(arg1: Type1, arg2: Type2) => ReturnType

// PATTERN 5: Optional args
(arg?: Type) => void

// PATTERN 6: Rest params
(...args: Type[]) => void

// PATTERN 7: Generic function
<T>(arg: T) => T
```

---

## 📋 Summary: Implementation Progress

1. ✅ **Type Alias Created:**
   - `type Callback = () => void`
   - Reusable function type
   - Lebih clear daripada inline

2. ✅ **Method Signatures Defined:**
   - `on(eventName: string, callback: Callback): void`
   - `trigger(eventName: string): void`

3. ⚠️ **Challenge Identified:**
   - Bagaimana menyimpan berbagai events?
   - Bagaimana catalog event names?
   - Solution di next video dengan diagram

---

## 🎯 Next Steps

Instruktur akan:
- Tunjukkan diagram untuk event storage
- Implementasikan event cataloging system
- Selesaikan `on()` method implementation

**Next Up:** Event Storage Diagram dan Implementation! ⚡
