# Masalah Usability dan Delegation Pattern

## 1. Inti Pembahasan (TL;DR)

Setelah melakukan refactoring User class dengan memecahnya menjadi tiga sub-modules (Attributes, Eventing, Sync), kita menghadapi **masalah usability besar**. User code sekarang harus menembus ke sub-modules secara manual, yang melanggar prinsip **delegation**. Solusinya: User class harus menyediakan **wrapper methods** yang delegasikan panggilan ke sub-modules, sehingga interface User tetap simple dan mudah digunakan.

---

## 2. Visualisasi Konsep (Design Pattern)

### Diagram: Masalah Direct Access (Anti-Pattern)

```
┌─────────────────────────────────────────────────────────────────┐
│  ❌ ANTI-PATTERN: DIRECT ACCESS TO SUB-MODULES                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  CALLER CODE (index.ts):                                        │
│                                                                 │
│  const user = new User({ name: 'Budi', age: 25, id: 1 });       │
│                                                                 │
│  // INI SANGAT PAINFUL! 😱                                     │
│  user.sync.save({                                               │
│    id: user.attributes.get('id'),    // Call 1/3                │
│    name: user.attributes.get('name'), // Call 2/3               │
│    age: user.attributes.get('age')     // Call 3/3               │
│  });                                                            │
│                                                                 │
│  MASALAH:                                                       │
│  - Caller harus tahu struktur internal User class               │
│  - Harus call get() 3 kali untuk extract data                  │
│  - Harus tahu sync ada di property 'sync'                       │
│  - Harus tahu attributes ada di property 'attributes'           │
│  - Code menjadi sangat verbose                                  │
│  - Mudah error jika struktur berubah                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Diagram: Delegation Pattern (Yang Diinginkan)

```
┌─────────────────────────────────────────────────────────────────┐
│  ✅ DELEGATION PATTERN: CLEAN INTERFACE                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  CALLER CODE (index.ts):                                        │
│                                                                 │
│  const user = new User({ name: 'Budi', age: 25, id: 1 });       │
│                                                                 │
│  // SIMPLE & CLEAN! ✓                                          │
│  user.save();  // That's it!                                    │
│                                                                 │
│  APA YANG TERJADI DI BALIK LAYAR:                               │
│  ┌──────────────────────────────────────────────────────┐      │
│  │  user.save()                                          │      │
│  │    ↓                                                  │      │
│  │  class User {                                         │      │
│  │    save() {                                           │      │
│  │      // 1. Get data from Attributes                   │      │
│  │      const data = {                                   │      │
│  │        id: this.attributes.get('id'),                 │      │
│  │        name: this.attributes.get('name'),             │      │
│  │        age: this.attributes.get('age')                │      │
│  │      };                                               │      │
│  │      // 2. Pass to Sync                                │      │
│  │      this.sync.save(data);                            │      │
│  │    }                                                   │      │
│  │  }                                                     │      │
│  └──────────────────────────────────────────────────────┘      │
│                                                                 │
│  KEUNTUNGAN:                                                    │
│  - Caller tidak perlu tahu struktur internal                   │
│  - Interface simple dan intuitive                              │
│  - User class meng-handle complexity                           │
│  - Easy to use!                                                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Diagram: Perbandingan Before vs After Refactoring

```
┌─────────────────────────────────────────────────────────────────┐
│  EVOLUSI USER CLASS                                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  SEBELUM REFACTORING (Monolithic):                             │
│  ┌──────────────────────────────────────────────────────┐      │
│  │  class User {                                         │      │
│  │    save() { /* implementasi langsung */ }            │      │
│  │    on() { /* implementasi langsung */ }              │      │
│  │    get() { /* implementasi langsung */ }             │      │
│  │  }                                                     │      │
│  └──────────────────────────────────────────────────────┘      │
│                                                                 │
│  USAGE:                                                         │
│  user.save();  // ✓ Simple                                     │
│                                                                 │
│  ────────────────────────────────────────────────────────      │
│                                                                 │
│  SESUDAH REFACTORING (Composition - TANPA Delegation):         │
│  ┌──────────────────────────────────────────────────────┐      │
│  │  class User {                                         │      │
│  │    public attributes: Attributes;                     │      │
│  │    public events: Eventing;                           │      │
│  │    public sync: Sync;                                 │      │
│  │  }                                                     │      │
│  └──────────────────────────────────────────────────────┘      │
│                                                                 │
│  USAGE:                                                         │
│  user.sync.save({ /* manual data extraction */ });  // ❌ Pain!│
│                                                                 │
│  ────────────────────────────────────────────────────────      │
│                                                                 │
│  SOLUSI (Composition + Delegation):                            │
│  ┌──────────────────────────────────────────────────────┐      │
│  │  class User {                                         │      │
│  │    constructor(                                       │      │
│  │      private attributes: Attributes,                  │      │
│  │      private events: Eventing,                        │      │
│  │      private sync: Sync                               │      │
│  │    ) {}                                               │      │
│  │                                                        │      │
│  │    save() { this.sync.save(/* data from attrs */); } │      │
│  │    on() { return this.events.on(...); }               │      │
│  │    get() { return this.attributes.get(...); }         │      │
│  │  }                                                     │      │
│  └──────────────────────────────────────────────────────┘      │
│                                                                 │
│  USAGE:                                                         │
│  user.save();  // ✓ Simple lagi!                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Flow: Delegation in Action

```
┌─────────────────────────────────────────────────────────────┐
│  DELEGATION FLOW: user.save()                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. EXTERNAL CALL:                                          │
│     user.save();                                            │
│                                                             │
│  2. USER CLASS RECEIVES CALL:                               │
│     ┌───────────────────────────────────────────────────┐  │
│     │  class User {                                      │  │
│     │    save() {                                        │  │
│     │      // Delegate to Attributes & Sync              │  │
│     │    }                                               │  │
│     │  }                                                 │  │
│     └───────────────────────────────────────────────────┘  │
│           ↓                                                  │
│  3. COORDINATE SUB-MODULES:                                  │
│     ┌───────────────────────────────────────────────────┐  │
│     │  save() {                                          │  │
│     │    // Step 1: Get data from Attributes             │  │
│     │    const data = this.attributes.getAll();          │  │
│     │                                                     │  │
│     │    // Step 2: Save via Sync                        │  │
│     │    this.sync.save(data);                           │  │
│     │  }                                                  │  │
│     └───────────────────────────────────────────────────┘  │
│           ↓                                                  │
│  4. SUB-MODULES EXECUTE:                                     │
│     Attributes.getAll() → { id, name, age }                 │
│     Sync.save(data) → POST/PUT to API                      │
│                                                             │
│  HASIL: Simple API, Complex Implementation! ✓             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Tabel: Perbandingan Approach

| Aspect | Direct Access (Saat Ini) | Delegation Pattern |
|--------|-------------------------|-------------------|
| **Caller Code** | ❌ Verbose, complex | ✅ Simple, clean |
| **Encapsulation** | ❌ Exposes internal structure | ✅ Hides complexity |
| **Maintainability** | ❌ Fragile (breaks if structure changes) | ✅ Flexible |
| **User Experience** | ❌ Painful to use | ✅ Easy to use |
| **Code Example** | `user.sync.save({ id: user.attributes.get('id'), ... })` | `user.save()` |
| **Principle** | ❌ Violates delegation | ✅ Follows delegation |

---

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Testing User Class - Masalah Muncul

Instruktur mulai dengan mencoba menggunakan User class yang sudah di-refactor:

```typescript
// index.ts
const user = new User({ id: 1, name: 'Budi', age: 25 });

// Mencoba save user...
user.save();
// ❌ ERROR: Property 'save' does not exist on type 'User'
```

**Masalah Pertama:** Method `save()` tidak ada lagi di User class!

---

### Konsep B: Mencoba Akses Langsung ke Sub-modules

Instruktur mencoba mengakses langsung ke sub-modules:

```typescript
// Percobaan 1: Coba akses sync
user.sync.save(/* data */);

// ❌ ERROR: Need to pass data to save()
```

**Masalah Kedua:** `save()` butuh data, tapi data ada di Attributes!

```typescript
// Percobaan 2: Coba ambil data dari attributes
user.sync.save({
  id: user.attributes.get('id'),
  name: user.attributes.get('name'),
  age: user.attributes.get('age')
});
```

**Masalah Ketiga:** `data` adalah private property, harus pakai `get()` untuk tiap property!

---

### Konsep C: Realisasi - Ini Sangat Painful! 😱

Instruktur menyadari betapa painful-nya menggunakan User class sekarang:

**Before Refactoring:**
```typescript
// SIMPLE & CLEAN
const user = new User({ name: 'Budi', age: 25, id: 1 });
user.save();  // That's it! ✓
```

**After Refactoring (Tanpa Delegation):**
```typescript
// VERY PAINFUL
const user = new User({ name: 'Budi', age: 25, id: 1 });
user.sync.save({
  id: user.attributes.get('id'),
  name: user.attributes.get('name'),
  age: user.attributes.get('age')
});  // So many steps! ❌
```

**Instruktur berkata:**
> "Using this new refactored version of user is really a pain in the rear."

---

### Konsep D: Konsep Delegation Pattern

Instruktur menjelaskan konsep **delegation** dengan diagram:

**Definisi Delegation:**
- Caller memanggil method pada User class
- User class **mendelegasikan** implementasi ke sub-modules
- Caller tidak perlu tahu ada sub-modules Attributes, Eventing, Sync

**Key Points:**

1. **User adalah Facade:**
   - Menyediakan interface simple
   - Menyembunyikan complexity sub-modules

2. **Delegation, Bukan Direct Access:**
   - ❌ Salah: `user.sync.save()`
   - ✅ Benar: `user.save()` → internally delegates to sync

3. **Koordinasi Sub-modules:**
   - User class mengkoordinasikan Attributes + Sync
   - Contoh: `save()` butuh data dari Attributes, lalu pass ke Sync

---

### Konsep E: Dua Tipe Implementasi Wrapper Methods

Instruktur menjelaskan ada 2 tipe wrapper methods yang akan dibuat:

#### Tipe 1: Simple Pass-Through (Mudah)

Method yang langsung meneruskan panggilan ke sub-module:

```typescript
// Example: get()
class User {
  get<K extends keyof UserProps>(key: K): UserProps[K] {
    // Direct pass-through to Attributes
    return this.attributes.get(key);
  }
}
```

**Usage:**
```typescript
const name = user.get('name');  // Delegate to attributes.get('name')
```

#### Tipe 2: Coordination (Lebih Kompleks)

Method yang harus mengkoordinasikan beberapa sub-modules:

```typescript
// Example: save()
class User {
  save(): void {
    // Step 1: Get all data from Attributes
    const data = {
      id: this.attributes.get('id'),
      name: this.attributes.get('name'),
      age: this.attributes.get('age')
    };

    // Step 2: Pass to Sync
    this.sync.save(data);
  }
}
```

**Usage:**
```typescript
user.save();  // Coordinates Attributes + Sync
```

---

## 4. Bedah Kode & Demonstrasi

### Kode Masalah (Current State)

```typescript
// index.ts
const user = new User({ id: 1, name: 'Budi', age: 25 });

// ❌ MASALAH BESAR:
// Tidak ada method save() di User class lagi!

// Percobaan 1: Langsung call sync (tidak bekerja)
user.sync.save(/* butuh data! */);

// Percobaan 2: Manual data extraction (PAINFUL!)
user.sync.save({
  id: user.attributes.get('id'),
  name: user.attributes.get('name'),
  age: user.attributes.get('age')
});

// Ini melanggar prinsip delegation!
// Caller harus tahu:
// 1. Ada property 'sync'
// 2. Ada property 'attributes'
// 3. Cara pakai method get()
// 4. Struktur data yang diharapkan save()
```

### Comparison: Before vs After

#### BEFORE (Monolithic User Class):

```typescript
class User {
  constructor(private data: UserProps) {}

  get<K extends keyof UserProps>(key: K): UserProps[K] {
    return this.data[key];
  }

  save(): void {
    axios.post(`${this.rootUrl}/${this.get('id')}`, this.data);
  }

  on(eventName: string, callback: () => void): void {
    // event handling logic
  }
}

// USAGE:
const user = new User({ id: 1, name: 'Budi', age: 25 });
user.save();  // ✓ SIMPLE!
```

#### AFTER (Composition - Tanpa Delegation):

```typescript
class User {
  public attributes: Attributes<UserProps>;
  public events: Eventing;
  public sync: Sync;

  constructor(attrs: UserProps) {
    this.attributes = new Attributes<UserProps>(attrs);
    this.events = new Eventing();
    this.sync = new Sync(userProps);
  }
}

// USAGE:
const user = new User({ id: 1, name: 'Budi', age: 25 });

// ❌ PAINFUL! Caller harus navigasi sub-modules
user.sync.save({
  id: user.attributes.get('id'),
  name: user.attributes.get('name'),
  age: user.attributes.get('age')
});
```

#### SOLUTION (Composition + Delegation):

```typescript
class User {
  constructor(
    private attributes: Attributes<UserProps>,
    private events: Eventing,
    private sync: Sync
  ) {}

  // Wrapper method - delegates to attributes
  get<K extends keyof UserProps>(key: K): UserProps[K] {
    return this.attributes.get(key);
  }

  // Wrapper method - coordinates attributes + sync
  save(): void {
    const data = {
      id: this.attributes.get('id'),
      name: this.attributes.get('name'),
      age: this.attributes.get('age')
    };
    this.sync.save(data);
  }

  // Wrapper method - delegates to events
  on(eventName: string, callback: () => void): void {
    this.events.on(eventName, callback);
  }
}

// USAGE:
const user = new User({ id: 1, name: 'Budi', age: 25 });
user.save();  // ✓ SIMPLE AGAIN!
```

### Visualisasi Error Messages

```
┌─────────────────────────────────────────────────────────────┐
│  ERROR PROGRESSION                                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ATTEMPT 1:                                                 │
│  user.save();                                               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Property 'save' does not exist on type 'User'       │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ATTEMPT 2:                                                 │
│  user.sync.save();                                          │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Expected 1 arguments, but got 0                      │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ATTEMPT 3:                                                 │
│  user.sync.save(user.attributes.data);                     │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Property 'data' is private and only accessible      │   │
│  │ within class 'Attributes'                            │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ATTEMPT 4 (Working but PAINFUL):                          │
│  user.sync.save({                                           │
│    id: user.attributes.get('id'),                          │
│    name: user.attributes.get('name'),                      │
│    age: user.attributes.get('age')                         │
│  });                                                        │
│  ✓ Works, but violates delegation!                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. Prinsip Delegation Pattern

### Definisi Formal

**Delegation Pattern** adalah design pattern di mana sebuah object mengekspresikan sebuah behavior ke helper object. Dalam konteks kita:

- **User class** = Delegator
- **Attributes, Eventing, Sync** = Delegates
- **Caller** = Klien yang menggunakan User class

### Aturan Delegation:

1. **Encapsulation:**
   - Sub-modules harus private atau protected (tidak public)
   - Caller tidak bisa mengakses langsung

2. **Interface Preservation:**
   - User class harus menyediakan semua methods yang dibutuhkan caller
   - Method signatures harus tetap same/similar dengan sebelumnya

3. **Implementation Forwarding:**
   - Methods di User class meng- forwarding calls ke sub-modules
   - Kadang butuh koordinasi antar sub-modules

### Diagram Class Structure (Target):

```
┌─────────────────────────────────────────────────────────────┐
│  USER CLASS - FACADE PATTERN                                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  class User {                                               │
│    // Private delegates (encapsulated)                      │
│    private attributes: Attributes<UserProps>;               │
│    private events: Eventing;                                │
│    private sync: Sync;                                      │
│                                                             │
│    // Public API (delegation methods)                       │
│    get<K extends keyof UserProps>(key: K): UserProps[K]     │
│    set(update: UserProps): void                             │
│    on(eventName: string, callback: Function): void          │
│    trigger(eventName: string): void                         │
│    save(): void                                             │
│    fetch(): void                                            │
│  }                                                          │
│                                                             │
│  IMPLEMENTATION:                                            │
│  - get() → delegates to attributes.get()                    │
│  - set() → delegates to attributes.set()                    │
│  - on() → delegates to events.on()                          │
│  - trigger() → delegates to events.trigger()                │
│  - save() → coordinates attributes + sync                   │
│  - fetch() → delegates to sync.fetch()                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. Roadmap ke Materi Selanjutnya

### Apa yang Akan Dilakukan?

Instruktur merencanakan:

1. ✅ **Identifikasi Masalah** - Selesai (usability issue)
2. 🔄 **Re-implement Methods di User** - Video berikutnya
3. 🔄 **Wrapper Methods** - Simple pass-through & coordination
4. 🔄 **Testing Complete Flow** - Ensure everything works

### Metode yang Akan Di-implementasi:

**Tipe 1 - Simple Pass-Through:**
- `get()` → attributes.get()
- `set()` → attributes.set()
- `on()` → events.on()
- `trigger()` → events.trigger()
- `fetch()` → sync.fetch()

**Tipe 2 - Coordination:**
- `save()` → get data dari attributes + pass ke sync

### Target Akhir:

```typescript
// API harus tetap SIMPLE:
const user = new User({ id: 1, name: 'Budi', age: 25 });

// Data access
const name = user.get('name');
user.set({ age: 26 });

// Events
user.on('change', () => console.log('Changed!'));
user.trigger('change');

// Persistence
user.save();   // Simple!
user.fetch();  // Simple!
```

---

## 7. Referensi Tambahan

### Design Patterns:

**Delegation Pattern:**
- Object composition over inheritance
- "Has-a" relationship instead of "Is-a"
- Forwarding behavior to helper objects

**Facade Pattern:**
- Provides simple interface to complex subsystem
- Hides complexity from clients
- Very common in library design

### TypeScript Official Docs:
- [Class Modifiers (private/public)](https://www.typescriptlang.org/docs/handbook/2/classes.html#members-visibility)
- [Method Implementation](https://www.typescriptlang.org/docs/handbook/2/classes.html#members)

### Real-World Examples:
- **React Components:** Delegate rendering to child components
- **Express.js:** Delegates routing to middleware
- **Axios:** Delegates HTTP calls to adapters

### Code Smell Detected: 🔴

**Feature Envy:**
```typescript
// ❌ Code that "envies" other class
user.sync.save(user.attributes.get('id'));

// The code is overly interested in
// the internal structure of User
```

**Solution:**
```typescript
// ✅ Use delegation instead
user.save(); // User handles the complexity
```

---

**Catatan:** Kita sekarang di fase **"U-turn"** - setelah refactoring untuk separation of concerns, kita sekarang perlu menambahkan delegation layer untuk usability. Ini adalah bagian normal dari evolutionary design! 🔄

Materi selanjutnya akan implementasi semua wrapper methods yang dibutuhkan. Stay tuned! 🚀
