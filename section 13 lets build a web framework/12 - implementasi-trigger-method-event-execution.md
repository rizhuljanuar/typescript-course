# Implementasi Trigger Method: Event Execution System

## 1. Inti Pembahasan (TL;DR)

Kita menyelesaikan eventing system dengan mengimplementasikan `trigger()` method yang mengeksekusi semua callback functions yang terdaftar untuk suatu event. Logic intinya: ambil array of callbacks dari `this.events[eventName]`, lakukan **early return** jika handlers tidak ada atau array kosong (guard clause), lalu gunakan `handlers.forEach()` untuk mengeksekusi setiap callback. Testing menunjukkan sistem bekerja perfect: trigger 'change' menjalankan 2 callbacks, trigger 'save' menjalankan 1 callback, dan trigger event yang tidak ada tidak menyebabkan crash (graceful handling).

## 2. Visualisasi Konsep (Trigger Execution Flow)

### Trigger Method Execution Flow

```
┌─────────────────────────────────────────────────────────────────┐
│              TRIGGER METHOD EXECUTION FLOW                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  SCENARIO: user.trigger('change') dipanggil                     │
│                                                                  │
│  STEP 1: Ambil Handlers dari Events Storage                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  const handlers = this.events['change'];                 │   │
│  │                                                          │   │
│  │  this.events = {                                        │   │
│  │    'change': [callback1, callback2],  ← Array of funcs  │   │
│  │    'save': [callback3]                       │   │
│  │  }                                                      │   │
│  │                                                         │   │
│  │  Result: handlers = [callback1, callback2] ✅           │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 2: Guard Clause - Check Handlers                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  if (!handlers || handlers.length === 0) {              │   │
│  │    return;  ← Early return!                             │   │
│  │  }                                                      │   │
│  │                                                         │   │
│  │  Check:                                                 │   │
│  │  !handlers         → false (handlers exists)            │   │
│  │  handlers.length   → 2 (ada 2 callbacks)                │   │
│  │  === 0             → false                             │   │
│  │  Overall condition → false (tidak return)               │   │
│  │                                                         │   │
│  │  Result: Lanjut ke execution! ✅                        │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 3: Execute All Callbacks                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  handlers.forEach(callback => {                         │   │
│  │    callback();  ← Jalankan setiap callback              │   │
│  │  });                                                    │   │
│  │                                                         │   │
│  │  Execution order:                                       │   │
│  │  1. callback1() → console.log('Change number one')      │   │
│  │  2. callback2() → console.log('Change number two')      │   │
│  │                                                         │   │
│  │  Console Output:                                        │   │
│  │  Change number one                                      │   │
│  │  Change number two                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Guard Clause Logic

```
┌─────────────────────────────────────────────────────────────────┐
│              GUARD CLAUSE - EARLY RETURN PATTERN                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  PATTERN:                                                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  if (!handlers || handlers.length === 0) {              │   │
│  │    return;  ← Exit function early                       │   │
│  │  }                                                      │   │
│  │                                                         │   │
│  │  // Rest of code hanya dijalanin jika condition FALSE   │   │
│  │  handlers.forEach(callback => callback());              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  CASE ANALYSIS:                                                  │
│                                                                  │
│  CASE 1: Event tidak terdaftar (undefined)                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  this.events = {}                                       │   │
│  │  handlers = this.events['random'];  → undefined          │   │
│  │                                                         │   │
│  │  !handlers              → !undefined → true ✅          │   │
│  │  handlers.length === 0  → (short-circuit)               │   │
│  │                                                         │   │
│  │  Result: Early return ✅ (tidak crash!)                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  CASE 2: Event terdaftar tapi array kosong                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  this.events = { 'change': [] }                         │   │
│  │  handlers = this.events['change'];  → []                │   │
│  │                                                         │   │
│  │  !handlers              → ![] → false                   │   │
│  │  handlers.length === 0  → 0 === 0 → true ✅            │   │
│  │                                                         │   │
│  │  Result: Early return ✅ (tidak execute apa-apa)        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  CASE 3: Event terdaftar dengan callbacks                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  this.events = { 'change': [cb1, cb2] }                 │   │
│  │  handlers = this.events['change'];  → [cb1, cb2]        │   │
│  │                                                         │   │
│  │  !handlers              → ![cb1, cb2] → false           │   │
│  │  handlers.length === 0  → 2 === 0 → false              │   │
│  │  false || false        → false                          │   │
│  │                                                         │   │
│  │  Result: Lanjut ke forEach! ✅                           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Complete Event System Flow

```
┌─────────────────────────────────────────────────────────────────┐
│          COMPLETE EVENT SYSTEM WORKFLOW                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  PHASE 1: REGISTRATION (on() method)                            │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  user.on('change', callback1);                          │   │
│  │  user.on('change', callback2);                          │   │
│  │  user.on('save', callback3);                            │   │
│  │                                                         │   │
│  │  Storage:                                               │   │
│  │  this.events = {                                        │   │
│  │    'change': [callback1, callback2],                    │   │
│  │    'save': [callback3]                                  │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  PHASE 2: TRIGGER (trigger() method)                            │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  user.trigger('change');                                │   │
│  │                                                         │   │
│  │  1. Get handlers: [callback1, callback2]                │   │
│  │  2. Check guards: Has handlers ✅                       │   │
│  │  3. forEach execution:                                  │   │
│  │     - callback1() → runs!                               │   │
│  │     - callback2() → runs!                               │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  PHASE 3: OUTPUT                                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Console:                                               │   │
│  │  Change number one                                      │   │
│  │  Change number two                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  EDGE CASE: Trigger Non-Existent Event                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  user.trigger('randomEvent');                           │   │
│  │                                                         │   │
│  │  1. Get handlers: undefined                             │   │
│  │  2. Check guards: !handlers → true                      │   │
│  │  3. Early return: exits gracefully ✅                   │   │
│  │  4. No crash, no error, no output                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Testing Scenarios

```
┌─────────────────────────────────────────────────────────────────┐
│              TESTING EVENT SYSTEM                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  TEST 1: Multiple Callbacks, Same Event                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Code:                                                  │   │
│  │  user.on('change', () => console.log('Change 1'));      │   │
│  │  user.on('change', () => console.log('Change 2'));      │   │
│  │  user.trigger('change');                                │   │
│  │                                                         │   │
│  │  Expected Output:                                       │   │
│  │  Change 1                                               │   │
│  │  Change 2                                               │   │
│  │                                                         │   │
│  │  Result: ✅ PASS - Both callbacks executed               │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  TEST 2: Different Events                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Code:                                                  │   │
│  │  user.on('change', () => console.log('Changed!'));      │   │
│  │  user.on('save', () => console.log('Saved!'));          │   │
│  │  user.trigger('save');                                  │   │
│  │                                                         │   │
│  │  Expected Output:                                       │   │
│  │  Saved!                                                 │   │
│  │                                                         │   │
│  │  Result: ✅ PASS - Only save callback executed           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  TEST 3: Non-Existent Event                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Code:                                                  │   │
│  │  user.trigger('randomEvent');                           │   │
│  │                                                         │   │
│  │  Expected Output:                                       │   │
│  │  (nothing)                                              │   │
│  │                                                         │   │
│  │  Result: ✅ PASS - No crash, graceful handling          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### 🎯 **Langkah 1: Trigger Method Signature**

Instruktur mulai dengan mendefinisikan method signature:

```typescript
trigger(eventName: string): void {
  // implementation
}
```

**Breakdown:**
- **Parameter:** `eventName: string` - Nama event yang ingin di-trigger
- **Return type:** `void` - Tidak mengembalikan value
- **Purpose:** Menjalankan semua callbacks yang terdaftar untuk event tersebut

**Instruktur menjelaskan:**
> "This is going to allow us to trigger all the different callbacks registered to some particular event"

> "I don't expect this function to return anything, so I'll give it a return type of void"

### 📦 **Langkah 2: Mengambil Handlers dari Events**

Instruktur mengambil array of callbacks dari events storage:

```typescript
trigger(eventName: string): void {
  const handlers = this.events[eventName];
  // ...
}
```

**Two Possible Values:**
```typescript
// CASE 1: Event belum terdaftar
this.events = {};
handlers = this.events['change'];  // undefined ❌

// CASE 2: Event sudah terdaftar
this.events = {
  'change': [callback1, callback2]
};
handlers = this.events['change'];  // [callback1, callback2] ✅
```

**Instruktur menjelaskan:**
> "Events right here at event name that can be an array or undefined, one or the other"

> "So we need to check to see if handlers is actually defined and if it is an array"

### 🛡️ **Langkah 3: Guard Clause - Early Return**

Instruktur mengimplementasikan guard clause untuk safety:

```typescript
trigger(eventName: string): void {
  const handlers = this.events[eventName];

  // Guard clause
  if (!handlers || handlers.length === 0) {
    return;  // Early return!
  }

  // Rest of code...
}
```

**Logic Breakdown:**

**Condition 1: `!handlers`**
```typescript
// Jika handlers undefined
handlers = undefined;
!handlers = !undefined = true;  // Trigger return ✅

// Jika handlers ada
handlers = [callback1, callback2];
!handlers = ![callback1, callback2] = false;  // Lanjut check
```

**Condition 2: `handlers.length === 0`**
```typescript
// Jika array kosong
handlers = [];
handlers.length === 0 = 0 === 0 = true;  // Trigger return ✅

// Jika array ada isinya
handlers = [callback1, callback2];
handlers.length === 0 = 2 === 0 = false;  // Lanjut execution
```

**Short-Circuit Evaluation:**
```typescript
// Jika condition 1 true, condition 2 TIDAK di-check
!undefined || ...  // true, langsung return

// Jika condition 1 false, baru check condition 2
false || handlers.length === 0  // Depends on length
```

**Instruktur menjelaskan:**
> "If there are no handlers, like if that variable just doesn't exist, if that is undefined"
> "Or if there are no handlers inside there. So handlers length equals equals equals zero, then we will just return early"

### ⚡ **Langkah 4: Execute All Callbacks dengan ForEach**

Setelah melewati guard clause, instruktur menggunakan forEach:

```typescript
trigger(eventName: string): void {
  const handlers = this.events[eventName];

  if (!handlers || handlers.length === 0) {
    return;
  }

  // Execute semua callbacks
  handlers.forEach(callback => {
    callback();
  });
}
```

**How ForEach Works:**
```typescript
handlers = [callback1, callback2, callback3];

// Iteration 1
callback = callback1;
callback();  // Jalankan callback1

// Iteration 2
callback = callback2;
callback();  // Jalankan callback2

// Iteration 3
callback = callback3;
callback();  // Jalankan callback3
```

**Alternative Syntax:**
```typescript
// OPTION 1: Arrow function (instruktur's choice)
handlers.forEach(callback => callback());

// OPTION 2: Block arrow function
handlers.forEach(callback => {
  callback();
});

// OPTION 3: Traditional function
handlers.forEach(function(callback) {
  callback();
});

// OPTION 4: For loop
for (let i = 0; i < handlers.length; i++) {
  handlers[i]();
}
```

**Instruktur menjelaskan:**
> "If we do have some defined handlers array and we do have some number of handlers in there, then we will call them all"

> "For each callback inside there, just run the callback and that's pretty much it"

### 🧪 **Langkah 5: Testing Complete System**

Instruktur membuat test code di index.ts:

```typescript
// src/index.ts

const user = new User({ name: 'Budi', age: 25 });

// Register callbacks dengan implementation
user.on('change', () => console.log('Change number one'));
user.on('change', () => console.log('Change number two'));
user.on('save', () => console.log('Save was triggered'));

// Trigger event
user.trigger('change');
```

**Expected Output:**
```
Change number one
Change number two
```

**Instruktur menjelaskan:**
> "We need to make sure that these callback functions actually have some implementation on them"

> "So I'll add in a console log of change, number one"
> "On the second one, I'll add in a console log of change, number two"

### ✅ **Langkah 6: Verifikasi Output - Test 1**

Instruktur menjalankan test pertama:

```typescript
user.trigger('change');
```

**Console Output:**
```
Change number one
Change number two
```

**Verification:**
- ✅ Kedua callbacks dijalankan
- ✅ Urutan execution sesuai registration
- ✅ Tidak ada error

**Instruktur mengkonfirmasi:**
> "Yep, sure do. Change number one and change number two"

### 🔄 **Langkah 7: Test Different Event**

Instruktur mengubah trigger ke event lain:

```typescript
user.trigger('save');
```

**Console Output:**
```
Save was triggered
```

**Verification:**
- ✅ Hanya save callback yang dijalankan
- ✅ Change callbacks TIDAK dijalankan
- ✅ Event isolation works correctly

**Instruktur menjelaskan:**
> "Likewise, I should be able to trigger a save event"
> "I'll change change change change to save"
> "Save was triggered"

### 🛡️ **Langkah 8: Test Non-Existent Event (Edge Case)**

Instruktur testing edge case - event yang tidak terdaftar:

```typescript
user.trigger('randomEvent');
// 'randomEvent' tidak pernah didaftarkan!
```

**Console Output:**
```
(empty - nothing)
```

**Verification:**
- ✅ Tidak ada crash
- ✅ Tidak ada error
- ✅ Graceful handling

**Instruktur menekankan:**
> "We get nothing at all"
> "And most importantly, we didn't get any crashes either, which is good"

**Kenapa tidak crash?**
```typescript
// handlers undefined
const handlers = this.events['randomEvent'];  // undefined

// Guard clause kicks in
if (!handlers || handlers.length === 0) {
  return;  // Early exit! ✅
}
```

### 🎉 **Langkah 9: Eventing System Selesai!**

Instruktur mengkonfirmasi completion:

> "So we've now completed our eventing system"

**What's Completed:**
1. ✅ `events` property dengan index signature
2. ✅ `on()` method untuk registration
3. ✅ `trigger()` method untuk execution
4. ✅ Guard clauses untuk safety
5. ✅ Testing untuk semua scenarios

**Preview Next Feature:**
Instruktur memberi preview untuk fitur berikutnya:
> "The last thing we are going to work on that is tied to a user is an actual syncing system as well"

> "We need to have the ability to make sure that we can fetch some data from some outside server about a user and also save some data about a user as well"

## 4. Bedah Kode & Implementation

### Complete Trigger Method

```typescript
// src/models/User.ts

export class User {
  events: { [key: string]: Callback[] } = {};

  // ... other methods

  trigger(eventName: string): void {
    // Step 1: Ambil handlers array
    const handlers = this.events[eventName];

    // Step 2: Guard clause - early return jika tidak ada handlers
    if (!handlers || handlers.length === 0) {
      return;
    }

    // Step 3: Execute semua callbacks
    handlers.forEach(callback => {
      callback();
    });
  }
}
```

### Guard Clause Deep Dive

```typescript
// PATTERN 1: Guard clause (instruktur's approach)
trigger(eventName: string): void {
  const handlers = this.events[eventName];

  if (!handlers || handlers.length === 0) {
    return;
  }

  // Main logic
  handlers.forEach(callback => callback());
}

// PATTERN 2: Inverse condition (less readable)
trigger(eventName: string): void {
  const handlers = this.events[eventName];

  if (handlers && handlers.length > 0) {
    handlers.forEach(callback => callback());
  }
}

// PATTERN 3: Nested checks (verbose)
trigger(eventName: string): void {
  const handlers = this.events[eventName];

  if (handlers) {
    if (handlers.length > 0) {
      handlers.forEach(callback => callback());
    }
  }
}

// PATTERN 4: Optional chaining + forEach (risky)
trigger(eventName: string): void {
  this.events[eventName]?.forEach(callback => callback());
  // ⚠️ Problem: forEach on undefined tetap safe, tapi tidak explicit
}
```

### ForEach vs For Loop

```typescript
// OPTION 1: forEach (instruktur's choice - functional)
handlers.forEach(callback => callback());

// OPTION 2: forEach with index
handlers.forEach((callback, index) => {
  console.log(`Executing callback ${index}`);
  callback();
});

// OPTION 3: Traditional for loop
for (let i = 0; i < handlers.length; i++) {
  handlers[i]();
}

// OPTION 4: for...of loop
for (const callback of handlers) {
  callback();
}

// OPTION 5: for...of with index
for (const [index, callback] of handlers.entries()) {
  console.log(`Executing ${index}`);
  callback();
}
```

### Complete Test Suite

```typescript
// Test 1: Basic trigger
const user1 = new User({ name: 'Test' });
user1.on('click', () => console.log('Clicked'));
user1.trigger('click');
// Output: Clicked ✅

// Test 2: Multiple callbacks
const user2 = new User({ name: 'Test' });
user2.on('event', () => console.log('1'));
user2.on('event', () => console.log('2'));
user2.on('event', () => console.log('3'));
user2.trigger('event');
// Output:
// 1
// 2
// 3 ✅

// Test 3: Empty event name
const user3 = new User({ name: 'Test' });
user3.on('', () => console.log('Empty'));
user3.trigger('');
// Output: Empty ✅

// Test 4: Non-existent event
const user4 = new User({ name: 'Test' });
user4.trigger('nonexistent');
// Output: (nothing) ✅

// Test 5: Event with no callbacks
const user5 = new User({ name: 'Test' });
user5.events['empty'] = [];
user5.trigger('empty');
// Output: (nothing) ✅

// Test 6: Multiple events
const user6 = new User({ name: 'Test' });
user6.on('save', () => console.log('Saved'));
user6.on('delete', () => console.log('Deleted'));
user6.trigger('save');
user6.trigger('delete');
// Output:
// Saved
// Deleted ✅
```

### Error Prevention

```typescript
// WITHOUT Guard Clause (DANGEROUS!)
triggerBad(eventName: string): void {
  const handlers = this.events[eventName];
  // ❌ Problem: handlers bisa undefined

  handlers.forEach(callback => callback());
  // ❌ Error: Cannot read property 'forEach' of undefined
}

// WITH Guard Clause (SAFE!)
triggerSafe(eventName: string): void {
  const handlers = this.events[eventName];

  if (!handlers || handlers.length === 0) {
    return;  // ✅ Safe exit
  }

  handlers.forEach(callback => callback());
  // ✅ Only runs if handlers exists and has items
}
```

### Real-World Usage Examples

```typescript
// Example 1: User update notifications
const user = new User({ name: 'Budi' });

user.on('change', () => console.log('UI updated'));
user.on('change', () => console.log('Analytics sent'));
user.on('change', () => console.log('Cache invalidated'));

user.set({ name: 'Budi Updated' });
user.trigger('change');
// Output:
// UI updated
// Analytics sent
// Cache invalidated

// Example 2: Save validation
user.on('save', () => console.log('Validating...'));
user.on('save', () => console.log('Sending to server...'));
user.on('save', () => console.log('Updating UI...'));

user.trigger('save');
// Output:
// Validating...
// Sending to server...
// Updating UI...

// Example 3: Conditional events
let isLoggedIn = false;

user.on('login', () => {
  isLoggedIn = true;
  console.log('User logged in');
});

user.on('dataFetch', () => {
  if (isLoggedIn) {
    console.log('Fetching private data...');
  } else {
    console.log('Please login first');
  }
});

user.trigger('login');
user.trigger('dataFetch');
// Output:
// User logged in
// Fetching private data...
```

### Performance Considerations

```typescript
// EVENT SYSTEM PERFORMANCE:

// Registration: O(1) - Constant time
user.on('event', callback);
// - Array lookup: O(1)
// - Push operation: O(1)

// Trigger: O(n) - Linear time
user.trigger('event');
// - Array lookup: O(1)
// - forEach iteration: O(n) where n = number of callbacks

// Memory: O(m) where m = total events × avg callbacks
this.events = {
  'event1': [cb1, cb2, cb3],    // 3 callbacks
  'event2': [cb4, cb5],          // 2 callbacks
  'event3': [cb6]                // 1 callback
};
// Total: 6 callback references stored
```

---

## 📋 Summary: Trigger Method Implementation

1. ✅ **Method Signature Defined:**
   - `trigger(eventName: string): void`
   - Clear parameter naming
   - Explicit void return type

2. ✅ **Guard Clause Implemented:**
   - Check if handlers undefined: `!handlers`
   - Check if array empty: `handlers.length === 0`
   - Early return untuk safety

3. ✅ **Callback Execution:**
   - `forEach` untuk iterate array
   - Execute each callback in order
   - Simple dan clean syntax

4. ✅ **Testing Verified:**
   - Multiple callbacks per event ✅
   - Different event types ✅
   - Non-existent events (graceful handling) ✅
   - No crashes or errors ✅

5. ✅ **Eventing System Complete:**
   - Registration (`on`) ✅
   - Execution (`trigger`) ✅
   - Storage (`events` property) ✅

---

## 🎯 Next Steps

Eventing system sudah complete! Selanjutnya:
- **Syncing System:** Fetch data dari server
- **Save System:** Save data ke server
- Integrasi eventing dengan data syncing

**Next Up:** Sync System Implementation! 🌐💾
