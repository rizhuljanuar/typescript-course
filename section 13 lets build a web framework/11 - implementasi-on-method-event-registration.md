# Implementasi On Method: Event Registration Logic

## 1. Inti Pembahasan (TL;DR)

Kita menyelesaikan implementasi `on()` method yang mendaftarkan callback functions ke dalam event storage. **Issue pertama:** type alias `Callback` yang awalnya salah ditulis sebagai `() => {}` (yang berarti return object), diperbaiki menjadi `() => void` (return nothing). **Issue kedua:** saat pertama kali user dibuat, `this.events` adalah empty object, sehingga mengakses `this.events[eventName]` bisa menghasilkan `undefined` atau array of callbacks. Solusinya gunakan fallback pattern: `this.events[eventName] || []` untuk selalu mendapatkan array, lalu push callback baru, dan simpan kembali.

## 2. Visualisasi Konsep (Event Registration)

### Type Alias Fix: Return Object vs Return Void

```
┌─────────────────────────────────────────────────────────────────┐
│            TYPE ALIAS: ERROR vs CORRECT                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ❌ WRONG SYNTAX (Instruktur's Typo)                            │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  type Callback = () => {};  ← INCORRECT!                │   │
│  │                     └─┬─┘                               │   │
│  │                       └─ Empty object, bukan void!       │   │
│  │                                                          │   │
│  │  TypeScript mengartikan:                                 │   │
│  │  "Function yang mengembalikan OBJECT"                    │   │
│  │                                                          │   │
│  │  Contoh penggunaan:                                      │   │
│  │  const cb: Callback = () => {                            │   │
│  │    return { name: 'test' };  ← Harus return object      │   │
│  │  };                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ✅ CORRECT SYNTAX (Fixed)                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  type Callback = () => void;  ← CORRECT!                │   │
│  │                          └───┬───┘                       │   │
│  │                              └─ void = no return value   │   │
│  │                                                          │   │
│  │  TypeScript mengartikan:                                 │   │
│  │  "Function yang TIDAK mengembalikan apa-apa"            │   │
│  │                                                          │   │
│  │  Contoh penggunaan:                                      │   │
│  │  const cb: Callback = () => {                            │   │
│  │    console.log('test');  ← Tidak return apa-apa ✅      │   │
│  │  };                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  💡 KEY DIFFERENCE:                                             │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  () => {}   → Return object (ada return value)          │   │
│  │  () => void → Return nothing (tidak ada return value)   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Event Registration Flow

```
┌─────────────────────────────────────────────────────────────────┐
│          EVENT REGISTRATION FLOW (on() method)                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  SCENARIO: User Baru Dibuat                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  const user = new User({ name: 'Budi' });               │   │
│  │                                                          │   │
│  │  this.events = {}  ← Empty object di awal               │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 1: First Event Registration                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  user.on('change', callback1);                          │   │
│  │                                                          │   │
│  │  Problem: this.events['change'] = undefined ❌          │   │
│  │  (Belum ada property 'change' di events)                │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 2: Fallback Pattern Solution                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  const handlers = this.events['change'] || [];          │   │
│  │                        └──────┬──────┘                   │   │
│  │                               └─ Jika undefined, pakai []│   │
│  │                                                          │   │
│  │  Result: handlers = [] ✅ (empty array)                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 3: Push Callback                                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  handlers.push(callback1);                              │   │
│  │                                                          │   │
│  │  Result: handlers = [callback1] ✅                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 4: Save Back to Events                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  this.events['change'] = handlers;                      │   │
│  │                                                          │   │
│  │  Result:                                                 │   │
│  │  this.events = {                                        │   │
│  │    'change': [callback1]  ← Property baru dibuat!       │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 5: Second Registration (Same Event)                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  user.on('change', callback2);                          │   │
│  │                                                          │   │
│  │  const handlers = this.events['change'] || [];          │   │
│  │  Result: handlers = [callback1] ✅ (sudah ada!)         │   │
│  │                                                          │   │
│  │  handlers.push(callback2);                              │   │
│  │  Result: handlers = [callback1, callback2] ✅           │   │
│  │                                                          │   │
│  │  this.events['change'] = handlers;                      │   │
│  │  Result: this.events['change'] = [callback1, callback2] │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Undefined vs Array Handling

```
┌─────────────────────────────────────────────────────────────────┐
│         HANDLING UNDEFINED OR ARRAY VALUES                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  PROBLEM: this.events[eventName] bisa 2 nilai:                  │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  CASE 1: First registration (belum ada event)            │   │
│  │  this.events = {}                                       │   │
│  │  this.events['change'] = undefined ❌                   │   │
│  │                                                          │   │
│  │  CASE 2: Subsequent registration (sudah ada event)       │   │
│  │  this.events = { 'change': [callback1] }                │   │
│  │  this.events['change'] = [callback1] ✅                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  SOLUTION: Fallback Pattern                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  const handlers = this.events[eventName] || [];         │   │
│  │                      └──────────┬──────────┘             │   │
│  │                                 └─ Logical OR (||)       │   │
│  │                                   Jika kiri falsy,       │   │
│  │                                   pakai nilai kanan      │   │
│  │                                                          │   │
│  │  CASE 1: undefined || []  →  [] ✅                      │   │
│  │  CASE 2: [callback1] || [] →  [callback1] ✅            │   │
│  │                                                          │   │
│  │  Hasil: handlers SELALU array!                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  TRUTHY vs FALSY VALUES:                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  FALSY (trigger fallback):                              │   │
│  │  - undefined  → falls back to []                        │   │
│  │  - null       → falls back to []                        │   │
│  │  - 0          → falls back to []                        │   │
│  │  - ''         → falls back to []                        │   │
│  │                                                          │   │
│  │  TRUTHY (keep value):                                   │   │
│  │  - []         → keeps [] (empty array)                  │   │
│  │  - [callback]→ keeps [callback]                         │   │
│  │  - 'any'     → keeps 'any'                              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Testing Event Registration

```
┌─────────────────────────────────────────────────────────────────┐
│              TESTING EVENT REGISTRATION                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  TEST CODE:                                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  const user = new User({ name: 'Budi' });               │   │
│  │                                                          │   │
│  │  // Register event                                       │   │
│  │  user.on('change', () => console.log('Change 1'));      │   │
│  │  user.on('change', () => console.log('Change 2'));      │   │
│  │  user.on('save', () => console.log('Save'));            │   │
│  │                                                          │   │
│  │  // Check events property                                │   │
│  │  console.log(user.events);                              │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  EXPECTED OUTPUT:                                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  {                                                       │   │
│  │    'change': [                                           │   │
│  │      [Function],  ← Change 1 callback                   │   │
│  │      [Function]   ← Change 2 callback                   │   │
│  │    ],                                                    │   │
│  │    'save': [                                             │   │
│  │      [Function]   ← Save callback                       │   │
│  │    ]                                                     │   │
│  │  }                                                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  VERIFICATION:                                                   │
│  ✅ 'change' key exists                                          │
│  ✅ 'change' has 2 functions                                     │
│  ✅ 'save' key exists                                            │
│  ✅ 'save' has 1 function                                        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### 🔧 **Langkah 1: Housekeeping - Return Type Annotation**

Instruktur mulai dengan memperbaiki method signature yang terlewat:

```typescript
// Sebelumnya (tidak ada return type)
on(eventName: string, callback: Callback) {
  // implementation
}

// Diperbaiki (ditambahkan return type)
on(eventName: string, callback: Callback): void {
  // implementation
}
```

**Instruktur menjelaskan:**
> "I don't expect to return anything from this method, so I'll annotate it with a type of void"

**Kenapa penting?**
- Explicit return types = better documentation
- TypeScript bisa check consistency
- Mencegah accidental returns

### 🐛 **Langkah 2: Fixing Type Alias Typo**

Instruktur menemukan typo dalam type alias:

**Salah:**
```typescript
type Callback = () => {};
//                  └─┬─┘
//                    └─ Empty object!
```

**Diperbaiki:**
```typescript
type Callback = () => void;
//                    └───┬───┘
//                        └─ void type!
```

**Instruktur menjelaskan errornya:**
> "I used the incorrect syntax"
> "The syntax we put right here is actually interpreted by TypeScript as being a function that takes no arguments and returns an object"

**Perbedaan Mendasar:**
```typescript
// ❌ Salah: Return object
type Callback = () => {};
const cb1: Callback = () => {
  return { name: 'test' };  // Harus return object
};

// ✅ Benar: Return nothing
type Callback = () => void;
const cb2: Callback = () => {
  console.log('test');  // Tidak return apa-apa
};
```

### 🎯 **Langkah 3: Implementasi On Method - The Two Cases**

Instruktur mulai implementasi dengan mengidentifikasi dua skenario:

**Case 1: Event Belum Terdaftar**
```typescript
this.events = {};
this.events['change'];  // undefined ❌
```

**Case 2: Event Sudah Terdaftar**
```typescript
this.events = {
  'change': [callback1, callback2]
};
this.events['change'];  // [callback1, callback2] ✅
```

**Instruktur menjelaskan:**
> "When users first created, this line of code right here is guaranteed to be undefined"
> "But as we start to add in some actual events here, eventually some of these keys might give us back an array of callback functions"

### 🛡️ **Langkah 4: Fallback Pattern Solution**

Instruktur menunjukkan solusi dengan fallback pattern:

```typescript
on(eventName: string, callback: Callback): void {
  // Fallback pattern
  const handlers = this.events[eventName] || [];
  //                      └──────┬──────┘
  //                             └─ Jika undefined, pakai []
}
```

**How It Works:**
```typescript
// Skenario 1: Event belum ada
this.events['change']  // undefined
undefined || []        // Evaluates to []
handlers = []          ✅

// Skenario 2: Event sudah ada
this.events['change']  // [callback1]
[callback1] || []      // Evaluates to [callback1]
handlers = [callback1] ✅
```

**Instruktur menjelaskan:**
> "That's the trick"
> "If it does [undefined], then we will just fall back to assigning an empty array to handlers"
> "But if this dot events is defined... then we'll take that array of callbacks that we've already created and assign it to handlers instead"

### 📦 **Langkah 5: Push dan Simpan Kembali**

Setelah mendapatkan array yang aman, instruktur melanjutkan:

```typescript
on(eventName: string, callback: Callback): void {
  // Step 1: Get array dengan fallback
  const handlers = this.events[eventName] || [];

  // Step 2: Tambah callback baru
  handlers.push(callback);

  // Step 3: Simpan kembali ke events
  this.events[eventName] = handlers;
}
```

**Breakdown:**

**Step 1: Get handlers**
- Selalu menghasilkan array
- Tidak pernah khawatir tentang undefined

**Step 2: Push callback**
- `handlers.push(callback)` menambah ke array
- Bisa multiple callbacks untuk event yang sama

**Step 3: Save back**
- Menyimpan array yang sudah di-update
- Membuat property baru jika belum ada

**Instruktur menjelaskan:**
> "After we get that array, we can then say handlers push and we'll add in the brand new callback"
> "Then finally we're going to take the handlers array and assign it back to the this event object"

### 🧪 **Langkah 6: Testing Event Registration**

Instruktur membuat test code di index.ts:

```typescript
// src/index.ts

const user = new User({ name: 'Budi', age: 25 });

// Register event listener
user.on('change', () => {
  console.log('Something changed!');
});

// Check events property
console.log(user.events);
```

**Expected Output:**
```typescript
{
  'change': [Function]
}
```

**Instruktur menjelaskan approach testing:**
> "We don't actually have the ability to invoke any of these handlers just yet"
> "We only have the ability to just register them right now"
> "We can look at its events property and just make sure that it has a change property on there with at least one registered function"

### 🔄 **Langkah 7: Testing Multiple Registrations**

Instruktur menambahkan lebih banyak registrations:

```typescript
const user = new User({ name: 'Budi', age: 25 });

// Multiple callbacks untuk same event
user.on('change', () => console.log('Change 1'));
user.on('change', () => console.log('Change 2'));

// Different event
user.on('save', () => console.log('Save!'));

console.log(user.events);
```

**Output:**
```typescript
{
  'change': [Function, Function],  // 2 callbacks
  'save': [Function]                // 1 callback
}
```

**Instruktur menjelaskan:**
> "Now my user event object has that random key"
> "It also has the change property with two functions in there"
> "In theory, if we had the ability to trigger some event like trigger the change event, we would look at this array of functions right here and run each of those functions"

### 🎬 **Langkah 8: Preview Trigger Implementation**

Instruktur memberi preview untuk next video:

**Current State:**
```typescript
// ✅ Bisa register events
user.on('change', callback1);
user.on('change', callback2);

// ❌ Belum bisa trigger
user.trigger('change');  // TODO: Implement ini
```

**Next Steps:**
> "When we come back in the next video, we're going to do exactly that"
> "We're going to make sure that any time we call the trigger method, we can pass in the name of an event"
> "And then we'll loop through all those different callbacks and call them"

## 4. Bedah Kode & Error

### Type Alias Error: Object vs Void

```typescript
// ❌ ERROR TYPO (Instruktur's mistake)
type Callback = () => {};

// TypeScript mengira:
// "Function yang mengembalikan object kosong"

// Contoh usage yang SALAH:
const wrongCb: Callback = () => {
  console.log('test');
  // ❌ Error: Type '{}' is not assignable to type 'void'
  // Karena {} bukan void!
};

// Untuk memperbaiki typo ini:
const fixCb: Callback = () => {
  return {};  // ✅ Harus return object
};
```

```typescript
// ✅ CORRECT (Fixed)
type Callback = () => void;

// TypeScript mengerti:
// "Function yang tidak mengembalikan apa-apa"

// Contoh usage yang BENAR:
const correctCb: Callback = () => {
  console.log('test');
  // ✅ Tidak return apa-apa, sesuai void
};
```

### Fallback Pattern Deep Dive

```typescript
// PATTERN 1: Basic fallback
const handlers = this.events[eventName] || [];

// PATTERN 2: Explicit check
let handlers = this.events[eventName];
if (!handlers) {
  handlers = [];
}

// PATTERN 3: Nullish coalescing (TypeScript 3.7+)
const handlers = this.events[eventName] ?? [];

// Perbedaan:
// ||  → Fallback untuk semua falsy values (undefined, null, 0, '', false)
// ??  → Fallback hanya untuk null/undefined
```

### Complete On Method Implementation

```typescript
// src/models/User.ts

type Callback = () => void;

export class User {
  events: { [key: string]: Callback[] } = {};

  constructor(private data: UserProps) {}

  get(propName: string): string | number | undefined {
    return this.data[propName];
  }

  set(update: UserProps): void {
    Object.assign(this.data, update);
  }

  on(eventName: string, callback: Callback): void {
    // Step 1: Get handlers array dengan fallback
    const handlers = this.events[eventName] || [];

    // Step 2: Add callback ke array
    handlers.push(callback);

    // Step 3: Simpan kembali ke events object
    this.events[eventName] = handlers;
  }

  trigger(eventName: string): void {
    // TODO: Implementasi di next video
  }
}
```

### Testing Event Registration

```typescript
// Test 1: Single event, single callback
const user1 = new User({ name: 'Test' });
user1.on('click', () => console.log('Clicked!'));

console.log(user1.events);
// Output: { 'click': [Function] } ✅

// Test 2: Single event, multiple callbacks
const user2 = new User({ name: 'Test' });
user2.on('click', () => console.log('Click 1'));
user2.on('click', () => console.log('Click 2'));
user2.on('click', () => console.log('Click 3'));

console.log(user2.events);
// Output: { 'click': [Function, Function, Function] } ✅

// Test 3: Multiple events
const user3 = new User({ name: 'Test' });
user3.on('click', () => console.log('Click'));
user3.on('hover', () => console.log('Hover'));
user3.on('save', () => console.log('Save'));

console.log(user3.events);
// Output:
// {
//   'click': [Function],
//   'hover': [Function],
//   'save': [Function]
// } ✅

// Test 4: Event with no callbacks (edge case)
const user4 = new User({ name: 'Test' });
console.log(user4.events);
// Output: {} ✅ (empty object, tidak ada properties)
```

### Alternative Implementations

```typescript
// OPTION 1: With if statement (verbose)
on(eventName: string, callback: Callback): void {
  if (this.events[eventName]) {
    this.events[eventName].push(callback);
  } else {
    this.events[eventName] = [callback];
  }
}

// OPTION 2: With ternary operator (concise)
on(eventName: string, callback: Callback): void {
  this.events[eventName]
    ? this.events[eventName].push(callback)
    : this.events[eventName] = [callback];
}

// OPTION 3: With spread operator (functional)
on(eventName: string, callback: Callback): void {
  const handlers = this.events[eventName] || [];
  this.events[eventName] = [...handlers, callback];
}

// OPTION 4: Instruktur's approach (clear)
on(eventName: string, callback: Callback): void {
  const handlers = this.events[eventName] || [];
  handlers.push(callback);
  this.events[eventName] = handlers;
}
```

### Edge Cases dan Considerations

```typescript
// Edge Case 1: Empty string event name
user.on('', callback);
// ✅ Works: this.events[''] = [callback]

// Edge Case 2: Event name with spaces
user.on('event name', callback);
// ✅ Works: this.events['event name'] = [callback]

// Edge Case 3: Same callback registered twice
const cb = () => console.log('test');
user.on('click', cb);
user.on('click', cb);
// ✅ Works: this.events['click'] = [cb, cb]
// (akan di-call dua kali saat trigger)

// Edge Case 4: Undefined callback (should not happen with TypeScript)
user.on('click', undefined);
// ❌ TypeScript Error: Argument of type 'undefined' is not assignable to parameter of type 'Callback'
```

---

## 📋 Summary: On Method Implementation

1. ✅ **Housekeeping Selesai:**
   - Return type `:void` ditambahkan
   - Type alias diperbaiki dari `() => {}` ke `() => void`

2. ✅ **Fallback Pattern Implementasi:**
   - `this.events[eventName] || []` untuk handle undefined
   - Selalu menghasilkan array, tidak pernah undefined

3. ✅ **Registration Logic:**
   - Get handlers → Push callback → Save back
   - Support multiple callbacks per event
   - Support unlimited event types

4. ✅ **Testing Verified:**
   - Single event registration works
   - Multiple callbacks per event works
   - Multiple event types works

---

## 🎯 Next Steps

Kita sudah bisa registrasi events! Selanjutnya:
- Implement `trigger()` method
- Loop through callbacks array
- Execute each registered callback
- Test complete event system

**Next Up:** Trigger Method Implementation! ⚡🔥
