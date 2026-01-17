# Implementasi Set Method dan Automatic Change Event

## 1. Inti Pembahasan (TL;DR)

Kita akan mengimplementasikan method `set()` sebagai **coordination method** yang menggabungkan dua operasi: update data melalui `Attributes` dan trigger `change` event melalui `Eventing`. Ini menciptakan **reactive pattern** di mana setiap perubahan data otomatis memberi notifikasi ke seluruh aplikasi, memungkinkan update UI otomatis tanpa manual refresh.

---

## 2. Visualisasi Konsep (Design Pattern)

### Diagram: Set Method Coordination

```
┌─────────────────────────────────────────────────────────────────┐
│  SET METHOD COORDINATION PATTERN                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  CALLER CODE:                                                  │
│  user.set({ name: 'New Name' });                                │
│                                                                 │
│  INTERNAL EXECUTION:                                            │
│  ┌──────────────────────────────────────────────────────┐      │
│  │  class User {                                        │      │
│  │    set(update: UserProps): void {                    │      │
│  │      // STEP 1: Update data                          │      │
│  │      this.attributes.set(update);                     │      │
│  │      ↓                                                │      │
│  │      // STEP 2: Notify listeners                     │      │
│  │      this.events.trigger('change');                  │      │
│  │    }                                                 │      │
│  │  }                                                   │      │
│  └──────────────────────────────────────────────────────┘      │
│           ↓                                                     │
│  OUTCOME:                                                      │
│  1. Data di Attributes di-update ✓                            │
│  2. Event 'change' di-trigger ✓                               │
│  3. Semua listeners menerima notifikasi ✓                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Diagram: Reactive Programming Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  REACTIVE PROGRAMMING: AUTOMATIC UI UPDATES                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  STEP 1: SETUP EVENT LISTENER                                  │
│  ┌──────────────────────────────────────────────────────┐      │
│  │  user.on('change', () => {                           │      │
│  │    updateUI();  // Refresh HTML with new data        │      │
│  │  });                                                 │      │
│  └──────────────────────────────────────────────────────┘      │
│                                                                 │
│  STEP 2: UPDATE DATA                                           │
│  ┌──────────────────────────────────────────────────────┐      │
│  │  user.set({ name: 'Budi' });                         │      │
│  │    ↓                                                  │      │
│  │  // 1. attributes.set() updates data                 │      │
│  │  // 2. events.trigger('change') fires                │      │
│  └──────────────────────────────────────────────────────┘      │
│           ↓                                                     │
│  STEP 3: AUTOMATIC NOTIFICATION                                 │
│  ┌──────────────────────────────────────────────────────┐      │
│  │  Listener callback runs!                             │      │
│  │    ↓                                                  │      │
│  │  updateUI() executes                                 │      │
│  │    ↓                                                  │      │
│  │  HTML updates automatically! ✓                       │      │
│  └──────────────────────────────────────────────────────┘      │
│                                                                 │
│  BENEFIT: No manual refresh needed!                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Flow: Data Change Propagation

```
┌─────────────────────────────────────────────────────────────┐
│  DATA CHANGE PROPAGATION                                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  user.set({ name: 'NewName' })                             │
│     ↓                                                       │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  User.set() executes                               │   │
│  │    ↓                                                │   │
│  │  attributes.set({ name: 'NewName' })               │   │
│  │    ↓                                                │   │
│  │  attributes.data = { name: 'NewName', age, id }     │   │
│  └─────────────────────────────────────────────────────┘   │
│     ↓                                                       │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  events.trigger('change')                           │   │
│  │    ↓                                                │   │
│  │  All 'change' listeners notified                   │   │
│  │    ↓                                                │   │
│  │  Listener 1: updateUI()                             │   │
│  │  Listener 2: saveToDatabase()                       │   │
│  │  Listener 3: sendAnalytics()                        │   │
│  │  ...                                               │   │
│  └─────────────────────────────────────────────────────┘   │
│     ↓                                                       │
│  RESULT: Whole app responds to data change! ✓             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Tabel Perbandingan: Method Types

| Aspect | Pass-Through | Coordination (set) |
|--------|-------------|-------------------|
| **Complexity** | Simple (1 operation) | Medium (2+ operations) |
| **Sub-modules** | 1 module | 2+ modules |
| **Example** | `on()`, `trigger()`, `get()` | `set()`, `fetch()`, `save()` |
| **Operations** | Single delegate | Multiple coordinated |
| **Pattern** | Reference return | Execute + trigger |
| **Use Case** | Simple access | Data changes with side effects |

---

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Kenapa `set()` Lebih Kompleks?

Instruktur menjelaskan kenapa `set()` tidak sekadar pass-through:

**Pass-Through Version (Simple tapi Kurang Powerful):**
```typescript
class User {
  // Bukan ini yang kita mau!
  set(update: UserProps): void {
    this.attributes.set(update);  // Hanya update data
  }
}
```

**Coordination Version (Complex tapi Powerful):**
```typescript
class User {
  set(update: UserProps): void {
    // Step 1: Update data
    this.attributes.set(update);

    // Step 2: Notify listeners
    this.events.trigger('change');
  }
}
```

**Kenapa Butuh Step 2?**
- Untuk reactive programming
- Untuk automatic UI updates
- Untuk notify other parts of application

---

### Konsep B: The "Change" Event Convention

Instruktur menunjukkan pattern yang sudah berulang kali:

**Pattern yang Terlihat:**
```typescript
// Berkali-kali instruktur menggunakan event 'change'
user.on('change', () => { /*...*/ });
user.trigger('change');
```

**Kenapa 'change'?**
- Convention yang umum di event-driven programming
- Intuitif: data berubah → trigger 'change'
- Similar dengan `change` event di DOM elements

**Special Event untuk User:**
```typescript
// 'change' adalah special event di User class
// Setiap update data → otomatis trigger 'change'
```

---

### Konsep C: Tujuan Reactive Programming

Instruktur menjelaskan tujuan utama:

**GOAL:**
> "We're going to allow other parts of our application to essentially listen to our instance of user and get some notification whenever users data is changed."

**Use Cases:**

1. **UI Auto-Update:**
   ```typescript
   user.on('change', () => {
     updateDisplayName();  // Refresh HTML
   });
   ```

2. **Database Sync:**
   ```typescript
   user.on('change', () => {
     user.save();  // Auto-save ke server
   });
   ```

3. **Analytics:**
   ```typescript
   user.on('change', () => {
     trackUserModification();  // Send analytics
   });
   ```

4. **Logging:**
   ```typescript
   user.on('change', () => {
     console.log('User data changed:', user.get());
   });
   ```

---

### Konsep D: Implementation Steps

#### **Step 1: Define Method Signature**

```typescript
class User {
  set(update: UserProps): void {
    // implementation
  }
}
```

**Type Analysis:**
- `update: UserProps` - Partial update object
- `: void` - Tidak return apa-apa
- Sama signature dengan `Attributes.set()`

---

#### **Step 2: Call Attributes.set()**

```typescript
class User {
  set(update: UserProps): void {
    this.attributes.set(update);
  }
}
```

**Apa yang Terjadi:**
```typescript
// Di Attributes class:
set(update: T): void {
  Object.assign(this.data, update);
}

// Jadi:
this.attributes.set({ name: 'Budi' });
// Sama dengan:
Object.assign(attributes.data, { name: 'Budi' });
```

---

#### **Step 3: Trigger Change Event**

```typescript
class User {
  set(update: UserProps): void {
    this.attributes.set(update);        // Step 1
    this.events.trigger('change');      // Step 2
  }
}
```

**Execution Order:**
1. Update data dulu
2. Lalu notify listeners
3. Listeners get updated data

---

### Konsep E: Testing Implementation

Instruktur melakukan testing di `index.ts`:

```typescript
// Setup listener
user.on('change', () => {
  console.log('User was changed');
});

// Update data
user.set({ name: 'new name' });
```

**Expected Output:**
```
User was changed
```

**How it Works:**
```
user.set({ name: 'new name' })
  ↓
User.set() executes
  ↓
attributes.set({ name: 'new name' })  // Data updated
  ↓
events.trigger('change')              // Event fired
  ↓
Listener callback runs
  ↓
console.log('User was changed')       // Output ✓
```

---

### Konsep F: Real-World Application

Instruktur memberikan preview real usage:

**Scenario: Web Framework**

```typescript
// Somewhere in framework:
user.on('change', () => {
  const name = user.get('name');
  document.querySelector('.user-name').textContent = name;
});

// Developer code:
user.set({ name: 'Budi' });
// HTML otomatis terupdate! ✓
```

**Without Reactive Pattern:**
```typescript
// Manual update (painful!)
user.set({ name: 'Budi' });
const name = user.get('name');
document.querySelector('.user-name').textContent = name;  // Manual
```

**With Reactive Pattern:**
```typescript
// Setup once
user.on('change', updateUI);

// Update many times
user.set({ name: 'Budi' });   // UI updates automatically
user.set({ age: 30 });       // UI updates automatically
user.set({ name: 'Siti' });  // UI updates automatically
```

---

## 4. Bedah Kode & Demonstrasi

### Kode Lengkap: User.set()

```typescript
// User.ts
class User {
  constructor(
    private attributes: Attributes<UserProps>,
    private events: Eventing
  ) {}

  // Pass-through methods
  get on() {
    return this.events.on;
  }

  get get() {
    return this.attributes.get;
  }

  // Coordination method
  set(update: UserProps): void {
    // Step 1: Update data di Attributes
    this.attributes.set(update);

    // Step 2: Trigger 'change' event di Eventing
    this.events.trigger('change');
  }
}
```

### Demo: Usage in index.ts

```typescript
// index.ts
const user = new User({ id: 1, name: 'John', age: 25 });

// Setup listener (could be in framework initialization)
user.on('change', () => {
  console.log('User was changed');
  // Dalam real app: updateUI(), saveToDatabase(), etc.
});

// Update data - triggers event!
user.set({ name: 'Jane' });
// Output: "User was changed"

// Update again - triggers again!
user.set({ age: 26 });
// Output: "User was changed"
```

### Visualisasi Event Flow

```
┌─────────────────────────────────────────────────────────────┐
│  EVENT FLOW: user.set({ name: 'Jane' })                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. METHOD CALL                                             │
│     user.set({ name: 'Jane' })                              │
│                                                             │
│  2. DATA UPDATE                                             │
│     ┌─────────────────────────────────────────────────┐    │
│     │  this.attributes.set({ name: 'Jane' })          │    │
│     │    ↓                                             │    │
│     │  attributes.data = {                             │    │
│     │    id: 1,                                        │    │
│     │    name: 'Jane',   // ← Updated!                │    │
│     │    age: 25                                       │    │
│     │  }                                              │    │
│     └─────────────────────────────────────────────────┘    │
│                                                             │
│  3. EVENT TRIGGER                                           │
│     ┌─────────────────────────────────────────────────┐    │
│     │  this.events.trigger('change')                   │    │
│     │    ↓                                             │    │
│     │  Find all 'change' listeners                    │    │
│     │    ↓                                             │    │
│     │  Execute each listener callback                 │    │
│     └─────────────────────────────────────────────────┘    │
│                                                             │
│  4. LISTENER EXECUTION                                      │
│     ┌─────────────────────────────────────────────────┐    │
│     │  Listener callback:                              │    │
│     │  () => {                                          │    │
│     │    console.log('User was changed');               │    │
│     │  }                                                │    │
│     │    ↓                                             │    │
│     │  Output: "User was changed"                      │    │
│     └─────────────────────────────────────────────────┘    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. Advanced Concepts

### Event-Driven Architecture

**Definition:**
Architecture di mana components communicate via events rather than direct calls.

**Benefits:**
1. **Loose Coupling:** Components tidak perlu tahu tentang satu sama lain
2. **Extensibility:** Mudah tambah listeners baru
3. **Maintainability:** Centralized event handling

**Our Implementation:**
```typescript
// User adalah Event Publisher
user.set({ name: 'Budi' });  // Publish 'change' event

// UI adalah Event Subscriber
user.on('change', updateUI);

// Database adalah Event Subscriber
user.on('change', saveToDatabase);

// Analytics adalah Event Subscriber
user.on('change', trackChange);
```

---

### Observer Pattern

**Classic Pattern:**
- Subject (User) maintains list of observers
- Observers register untuk notifications
- Subject notifies semua observers saat state berubah

**Our Implementation:**
```typescript
// Subject (User)
class User {
  set(update: UserProps): void {
    this.attributes.set(update);    // Change state
    this.events.trigger('change');  // Notify observers
  }
}

// Observers
user.on('change', observer1);
user.on('change', observer2);
user.on('change', observer3);
```

---

### Reactive Programming Principles

**Core Idea:**
> "Automatic propagation of data changes"

**In Our Code:**
```typescript
// 1. Data source
user.set({ name: 'Budi' });

// 2. Automatic propagation (via events)
// 3. Automatic reactions (listeners)
// 4. No manual orchestration needed
```

**Comparison:**

**Imperative (Manual):**
```typescript
user.set({ name: 'Budi' });
updateUI();          // Manual
saveToDatabase();    // Manual
sendAnalytics();     // Manual
```

**Reactive (Automatic):**
```typescript
// Setup once
user.on('change', updateUI);
user.on('change', saveToDatabase);
user.on('change', sendAnalytics);

// Many updates, all automatic
user.set({ name: 'Budi' });  // All 3 run automatically
user.set({ age: 30 });       // All 3 run automatically
```

---

## 6. Best Practices & Patterns

### When to Use Coordination Methods

✅ **Use coordination when:**
- Data changes need side effects
- Multiple parts of app need notification
- Want to maintain consistency
- Building reactive systems

❌ **Don't overuse when:**
- Simple getter/setter enough
- No listeners needed
- Performance critical (tiny overhead)

---

### Event Naming Conventions

**Common Events:**
- `change` - Data changed
- `save` - Data saved
- `fetch` - Data fetched
- `error` - Error occurred
- `destroy` - Object destroyed

**Our Convention:**
```typescript
user.set({ name: 'Budi' });  // Triggers 'change'
user.save();                 // Could trigger 'save'
user.fetch();                // Could trigger 'fetch'
```

---

### Multiple Listeners Pattern

```typescript
// Setup multiple listeners
user.on('change', () => {
  console.log('Listener 1: UI Update');
  updateUI();
});

user.on('change', () => {
  console.log('Listener 2: Analytics');
  trackChange();
});

user.on('change', () => {
  console.log('Listener 3: Auto-save');
  saveToDatabase();
});

// Single change triggers all
user.set({ name: 'Budi' });
// Output:
// Listener 1: UI Update
// Listener 2: Analytics
// Listener 3: Auto-save
```

---

## 7. Roadmap ke Materi Selanjutnya

### Apa yang Sudah Kita Capai?

✅ **Set Method Complete:**
- Update data via Attributes
- Trigger 'change' event via Eventing
- Reactive pattern established
- Automatic notifications working

### Apa Selanjutnya?

Instruktur memberikan roadmap:
> "When we come back in the next video, we're going to move on to fetch and save."

**Coming Up:**
1. `fetch()` - Coordinate Attributes + Sync
2. `save()` - Coordinate Attributes + Sync

**Pattern Preview:**
```typescript
// fetch() - Get ID from Attributes, pass to Sync
fetch(): void {
  const id = this.get('id');
  this.sync.fetch(id);
}

// save() - Get all data from Attributes, pass to Sync
save(): void {
  const data = {
    id: this.get('id'),
    name: this.get('name'),
    age: this.get('age')
  };
  this.sync.save(data);
}
```

---

## 8. Referensi Tambahan

### Design Patterns:
- **Observer Pattern:** Classic behavioral pattern
- **Pub-Sub Pattern:** Publish-subscribe messaging
- **Reactive Programming:** Automatic data propagation

### Real-World Examples:
- **React:** `setState()` triggers re-render
- **Vue:** `data` changes trigger template updates
- **Angular:** `@Output()` events for child-parent communication
- **Redux:** State changes trigger subscriber updates

### TypeScript Official Docs:
- [Event Emitter Pattern](https://www.typescriptlang.org/docs/handbook/declaration-files/do-s-and-don-ts.html)
- [Union Types for Events](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#union-types)

### Books & Resources:
- "Reactive Programming with RxJS"
- "Design Patterns: Elements of Reusable Object-Oriented Software"
- "Learning React" (Chapter on State Management)

---

**Catatan:** Kita sekarang telah mengimplementasikan coordination method pertama! Pattern ini akan menjadi template untuk `fetch()` dan `save()` di materi berikutnya. Reactive programming adalah konsep powerful yang digunakan di modern frameworks seperti React, Vue, dan Angular! 🚀

**Highlight:** Setiap kali `user.set()` dipanggil, SELURUH aplikasi bisa bereaksi secara otomatis tanpa manual intervention. Ini adalah kekuatan event-driven architecture! 💡
