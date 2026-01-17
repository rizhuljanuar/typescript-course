# Implementasi Event Storage dan Index Signature

## 1. Inti Pembahasan (TL;DR)

Kita mengimplementasikan **event storage mechanism** dengan property `events` yang menggunakan **index signature**. Index signature `[key: string]: Callback[]` memungkinkan kita membuat object dengan keys dinamis (karena kita tidak tahu nama event apa saja yang akan didaftarkan). Setiap key (event name) akan memiliki value berupa array of callback functions. Struktur ini fleksibel untuk mendukung berbagai event types seperti 'click', 'hover', 'change', dll tanpa perlu hardcode property names.

## 2. Visualisasi Konsep (Event Storage Structure)

### Event Storage Object Structure

```
┌─────────────────────────────────────────────────────────────────┐
│              EVENTS OBJECT STRUCTURE                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  this.events = {                                                │
│    'click':   [callback1, callback2],  ← Array of Callbacks     │
│    'hover':   [callback3],             ← Array (1 element)      │
│    'mouseover':[callback4, callback5, callback6],                │
│    'change':  [],                         ← Empty array          │
│    'save':    [callback7]                                     │
│  }                                                              │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  KEY STRUCTURE:                                         │   │
│  │  - Type: string (event name)                            │   │
│  │  - Dynamic: Bisa ditambahkan kapan saja                 │   │
│  │  - Examples: 'click', 'hover', 'change', 'save', dll    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  VALUE STRUCTURE:                                        │   │
│  │  - Type: Array of Callback functions                    │   │
│  │  - Multiple callbacks per event allowed                 │   │
│  │  - Empty array jika belum ada callbacks                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Event Registration Flow

```
┌─────────────────────────────────────────────────────────────────┐
│          EVENT REGISTRATION AND EXECUTION FLOW                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  STEP 1: REGISTER EVENT LISTENERS                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  user.on('click', callback1);                           │   │
│  │  user.on('click', callback2);  ← Same event, diff func  │   │
│  │  user.on('hover', callback3);                           │   │
│  │  user.on('mouseover', callback4);                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 2: STORAGE STRUCTURE                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  this.events = {                                        │   │
│  │    'click':    [callback1, callback2],  ← 2 callbacks   │   │
│  │    'hover':    [callback3],             ← 1 callback    │   │
│  │    'mouseover':[callback4],              ← 1 callback    │   │
│  │    'change':   [],  ← No callbacks registered yet       │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 3: TRIGGER EVENT                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  user.trigger('click');                                 │   │
│  │                                                          │   │
│  │  Framework:                                              │   │
│  │    1. Access this.events['click']                       │   │
│  │    2. Iterate through array                             │   │
│  │    3. Execute each callback:                            │   │
│  │       - callback1();  ← Runs!                          │   │
│  │       - callback2();  ← Runs!                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Index Signature vs Regular Object Type

```
┌─────────────────────────────────────────────────────────────────┐
│            TYPE ANNOTATION COMPARISON                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  REGULAR OBJECT TYPE (Static Keys)                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  type Events = {                                        │   │
│  │    click: Callback[];     ← Must have 'click'           │   │
│  │    hover: Callback[];     ← Must have 'hover'           │   │
│  │  };                                                      │   │
│  │                                                          │   │
│  │  ❌ Problem:                                            │   │
│  │  - Hanya bisa pakai 'click' dan 'hover'                 │   │
│  │  - Tidak bisa tambah 'change', 'save', dll              │   │
│  │  - Tidak flexible                                        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  INDEX SIGNATURE (Dynamic Keys) ✅                             │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  type Events = {                                        │   │
│  │    [key: string]: Callback[];  ← ANY string key!        │   │
│  │  };                                                      │   │
│  │                                                          │   │
│  │  ✅ Benefits:                                           │   │
│  │  - Bisa pakai 'click', 'hover', 'change', dll           │   │
│  │  - Fleksibel untuk event types apapun                   │   │
│  │  - Dynamic property addition                             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Index Signature Syntax Breakdown

```
┌─────────────────────────────────────────────────────────────────┐
│            INDEX SIGNATURE SYNTAX                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  { [key: string]: Callback[] }                                  │
│   └──────┬────────┬──────┬──┬──────┬                           │
│          │        │      │  │      └─ Array of Callback type   │
│          │        │      │  └─ Value type                      │
│          │        │      └─ Colon separator                    │
│          │        └─ Key type (must be string or number)       │
│          └─ 'key' is conventional name (can be anything)       │
│                                                                  │
│  Equivalent expressions:                                         │
│  [key: string]: Callback[]    ← Most common                     │
│  [eventName: string]: Callback[]  ← More descriptive            │
│  [prop: string]: Callback[]     ← Short form                    │
│                                                                  │
│  Read as: "Object dengan ANY string key yang nilainya adalah    │
│             array of Callback functions"                        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### 💾 **Langkah 1: Konsep Event Storage**

Instruktur menjelaskan kebutuhan storage:

**Problem:**
- Kita bisa register event listeners sekarang
- Tapi baru akan di-trigger di masa depan
- Perlu menyimpan callback functions sampai waktu trigger

**Solution:**
Gunakan object untuk menyimpan semua events dengan callbacks mereka.

### 🎨 **Langkah 2: Diagram Events Object**

Instruktur menunjukkan diagram structure:

```typescript
// Structure yang akan dibuat:
this.events = {
  'click': [callback1, callback2],
  'hover': [],
  'mouseover': [callback3]
}
```

**Penjelasan Diagram:**
- **Keys:** Event names ('click', 'hover', 'mouseover')
- **Values:** Arrays of callback functions
- **Empty array:** Event tanpa callbacks masih valid

**Scenario Examples:**
```typescript
// Developer calls on() multiple times:
user.on('click', callback1);
user.on('click', callback2);  // Same event

// Result:
this.events = {
  'click': [callback1, callback2]  // Kedua callbacks disimpan
}

// Trigger event:
user.trigger('click');
// Iterate array dan call kedua callbacks
```

### 🏗️ **Langkah 3: Implement Events Property**

Instruktur menambahkan property ke User class:

```typescript
export class User {
  // Events property
  events: { [key: string]: Callback[] } = {};

  constructor(private data: UserProps) {}
  // ...
}
```

**Key Decisions:**
1. **Tidak di Constructor:**
   - Tidak di-pass saat create user
   - Events hanya register setelah user dibuat
   - Separate property definition

2. **Initial Value:**
   - Di-initialize sebagai empty object `{}`
   - Siap ditambahkan properties dinamis

### 🔑 **Langkah 4: Index Signature Explained**

Instruktur menjelaskan type annotation yang kompleks:

```typescript
events: { [key: string]: Callback[] }
```

**Kenapa Index Signature?**

**Regular Object Type:**
```typescript
// ❌ Tidak flexible
events: {
  click: Callback[];
  hover: Callback[];
}
// Hanya bisa 'click' dan 'hover'
```

**Index Signature:**
```typescript
// ✅ Flexible
events: { [key: string]: Callback[] }
// Bisa 'click', 'hover', 'change', 'save', apapun!
```

**Instruktur menjelaskan:**
> "We don't know what the different event names are that we will have tied to a user"

> "We might have eventually an event tied to a user called Click or Hover or mouse over or maybe like change or sync or delete"

### 📖 **Langkah 5: Understanding Dynamic Keys**

Instruktur memberi contoh penggunaan:

```typescript
// Karena pakai index signature, kita bisa:
this.events['click'] = [callback1, callback2];
this.events['hover'] = [callback3];
this.events['change'] = [callback4, callback5];
// Dan seterusnya... tanpa batas!
```

**Bracket Notation:**
```typescript
// Bracket notation untuk dynamic access:
this.events['click']     ← Valid
this.events['hover']     ← Valid
this.events['anything']  ← Valid!
```

**Instruktur menjelaskan:**
> "We can add any property we want to the events object and always point it at an array of callbacks"

### 🔍 **Langkah 6: Type Safety dengan Index Signature**

Instruktur menekankan type safety:

```typescript
// TypeScript mengerti:
this.events['click'] = [callback];     // ✅ Valid
this.events['click'] = 'string';       // ❌ Error: bukan array
this.events['click'] = [1, 2, 3];      // ❌ Error: bukan Callback
```

**Tapi juga flexible:**
```typescript
// Bisa tambah property baru kapan saja:
this.events['newEvent'] = [];  // ✅ Valid! TypeScript mengizinkan
```

## 4. Bedah Kode & Type System

### Index Signature Deep Dive

```typescript
// TYPE 1: String keys
type Events = {
  [key: string]: Callback[];
};

// TYPE 2: Number keys
type NumberDict = {
  [index: number]: string;
};

// TYPE 3: Both string and number
type Flexible = {
  [key: string]: Callback[];
  [index: number]: Callback[];  // Redundant but valid
};

// TYPE 4: Union value types
type FlexibleValues = {
  [key: string]: Callback[] | string;
};

// TYPE 5: Readonly index signature
type ReadonlyEvents = {
  readonly [key: string]: Callback[];
};
```

### Usage Examples

```typescript
class User {
  events: { [key: string]: Callback[] } = {};

  // Example 1: Add event listeners
  on(eventName: string, callback: Callback): void {
    // Initialize array jika belum ada
    if (!this.events[eventName]) {
      this.events[eventName] = [];
    }
    // Add callback ke array
    this.events[eventName].push(callback);
  }

  // Example 2: Trigger event
  trigger(eventName: string): void {
    // Get array of callbacks
    const callbacks = this.events[eventName];
    // Execute semua callbacks
    if (callbacks) {
      callbacks.forEach(callback => callback());
    }
  }
}
```

### Property Initialization Options

```typescript
// OPTION 1: Inline initialization
class User {
  events: { [key: string]: Callback[] } = {};
}

// OPTION 2: In constructor
class User {
  events: { [key: string]: Callback[] };

  constructor(private data: UserProps) {
    this.events = {};  // Initialize di constructor
  }
}

// OPTION 3: Definite assignment assertion
class User {
  events!: { [key: string]: Callback[] };  // ← ! operator

  constructor(private data: UserProps) {
    this.events = {};
  }
}
```

### Complete User.ts with Events Property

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
  // Event storage dengan index signature
  events: { [key: string]: Callback[] } = {};

  constructor(private data: UserProps) {}

  // Get data
  get(propName: string): string | number | undefined {
    return this.data[propName];
  }

  // Set data
  set(update: UserProps): void {
    Object.assign(this.data, update);
  }

  // Register event listener
  on(eventName: string, callback: Callback): void {
    // Implementation di next video
  }

  // Trigger event
  trigger(eventName: string): void {
    // Implementation di next video
  }
}
```

### Bracket Notation vs Dot Notation

```typescript
this.events = {};

// BRACKET NOTATION (Required for dynamic keys)
this.events['click'] = [];     // ✅ Valid
this.events['hover'] = [];     // ✅ Valid
this.events['any string'] = []; // ✅ Valid

// DOT NOTATION (Only for known keys)
this.events.click = [];        // ✅ Valid but NOT flexible
this.events.hover = [];        // ✅ Valid but NOT flexible
// this.events.any string = []; // ❌ Syntax error

// Dengan index signature, prefer bracket notation:
const eventName = 'change';
this.events[eventName] = [];   // ✅ Perfect!
```

### Type Safety Examples

```typescript
const user = new User({});

// ✅ Valid: Adding new events
user.events['click'] = [() => console.log('click')];
user.events['save'] = [() => console.log('save')];
user.events['customEvent'] = [() => console.log('custom')];

// ❌ Invalid: Wrong value type
user.events['click'] = 'string';        // Error: not Callback[]
user.events['click'] = [1, 2, 3];       // Error: not Callback[]
user.events['click'] = [() => {}];      // ✅ Valid

// ✅ Valid: Empty array
user.events['emptyEvent'] = [];

// ✅ Valid: Multiple callbacks
user.events['multi'] = [
  () => console.log('1'),
  () => console.log('2'),
  () => console.log('3')
];
```

---

## 📋 Summary: Event Storage Implementation

1. ✅ **Events Property Added:**
   - Type: `{ [key: string]: Callback[] }`
   - Default value: `{}`
   - Location: Class property (bukan constructor)

2. ✅ **Index Signature Explained:**
   - Mengizinkan dynamic keys
   - Key type: `string`
   - Value type: `Callback[]`

3. ✅ **Flexible Event System:**
   - Support unlimited event types
   - Multiple callbacks per event
   - Type-safe dengan TypeScript

4. ✅ **Bracket Notation:**
   - Required untuk dynamic key access
   - Bisa gunakan string variables sebagai keys

---

## 🎯 Next Steps

Kita sudah punya storage untuk events. Selanjutnya:
- Implement `on()` method untuk register callbacks
- Implement `trigger()` method untuk execute callbacks
- Test event system

**Next Up:** Implementasi `on()` dan `trigger()` Methods! ⚡
