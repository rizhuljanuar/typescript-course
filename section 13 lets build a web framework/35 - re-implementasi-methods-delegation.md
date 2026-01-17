# Re-implementasi Methods dengan Delegation Pattern

## 1. Inti Pembahasan (TL;DR)

Kita akan mengembalikan akses ke methods User class dengan **delegation pattern**. Ada 2 tipe methods: **Direct Pass-Through** (seperti `on`, `trigger`, `get`) yang langsung meneruskan panggilan ke sub-modules, dan **Coordination Methods** (seperti `fetch`, `save`, `set`) yang perlu mengkoordinasikan beberapa sub-modules. Kita juga akan menggunakan **getter accessor** untuk membuat `get()` method terasa seperti property access, bukan function call.

---

## 2. Visualisasi Konsep (Design Pattern)

### Diagram: Dua Tipe Methods

```
┌─────────────────────────────────────────────────────────────────┐
│  METODE RE-IMPLEMENTASI - DUA TIPE                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  TIPE 1: DIRECT PASS-THROUGH (Simple)                          │
│  ┌──────────────────────────────────────────────────────┐      │
│  │  user.on(eventName, callback)                         │      │
│  │    → this.events.on(eventName, callback)             │      │
│  │                                                       │      │
│  │  user.trigger(eventName)                              │      │
│  │    → this.events.trigger(eventName)                   │      │
│  │                                                       │      │
│  │  user.get(key)                                        │      │
│  │    → this.attributes.get(key)                         │      │
│  └──────────────────────────────────────────────────────┘      │
│                                                                 │
│  TIPE 2: COORDINATION (Complex)                                │
│  ┌──────────────────────────────────────────────────────┐      │
│  │  user.fetch()                                         │      │
│  │    → const id = this.attributes.get('id')             │      │
│  │    → this.sync.fetch(id)                              │      │
│  │                                                       │      │
│  │  user.save()                                          │      │
│  │    → const data = {                                   │      │
│  │        id: this.attributes.get('id'),                 │      │
│  │        name: this.attributes.get('name'),             │      │
│  │        age: this.attributes.get('age')                │      │
│  │      }                                                │      │
│  │    → this.sync.save(data)                             │      │
│  │                                                       │      │
│  │  user.set(update)                                     │      │
│  │    → // Complicated (akan dijelaskan nanti)           │      │
│  └──────────────────────────────────────────────────────┘      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Diagram: Getter vs Method Call

```
┌─────────────────────────────────────────────────────────────────┐
│  GETTER ACCESSOR VS METHOD CALL                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  TRADITIONAL METHOD CALL:                                       │
│  ┌──────────────────────────────────────────────────────┐      │
│  │  class Person {                                       │      │
│  │    fullName(): string {                              │      │
│  │      return `${this.firstName} ${this.lastName}`;    │      │
│  │    }                                                  │      │
│  │  }                                                    │      │
│  └──────────────────────────────────────────────────────┘      │
│                                                                 │
│  USAGE:                                                         │
│  console.log(person.fullName());  // Butuh parentheses ()       │
│                                                                 │
│  ────────────────────────────────────────────────────────      │
│                                                                 │
│  GETTER ACCESSOR (Better for data retrieval):                  │
│  ┌──────────────────────────────────────────────────────┐      │
│  │  class Person {                                       │      │
│  │    get fullName(): string {                          │      │
│  │      return `${this.firstName} ${this.lastName}`;    │      │
│  │    }                                                  │      │
│  │  }                                                    │      │
│  └──────────────────────────────────────────────────────┘      │
│                                                                 │
│  USAGE:                                                         │
│  console.log(person.fullName);  // Tidak butuh parentheses!    │
│                                                                 │
│  PERBEDAAN:                                                     │
│  - Method: Seperti melakukan aksi (change state)                │
│  - Getter: Seperti mengambil data (read-only access)            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Flow: Method Delegation

```
┌─────────────────────────────────────────────────────────────┐
│  FLOW DELEGATION: USER METHODS                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  EXAMPLE 1: on() - Direct Pass-Through                      │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  user.on('change', callback)                         │   │
│  │    ↓                                                 │   │
│  │  class User {                                         │   │
│  │    on(eventName: string, callback: Function) {       │   │
│  │      this.events.on(eventName, callback);            │   │
│  │    }                                                  │   │
│  │  }                                                    │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  EXAMPLE 2: fetch() - Coordination                           │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  user.fetch()                                         │   │
│  │    ↓                                                 │   │
│  │  class User {                                         │   │
│  │    fetch(): void {                                    │   │
│  │      const id = this.get('id');  // ← Uses get()      │   │
│  │      this.sync.fetch(id);                             │   │
│  │    }                                                  │   │
│  │  }                                                    │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Tabel Perbandingan: Method Types

| Aspect | Direct Pass-Through | Coordination |
|--------|-------------------|--------------|
| **Complexity** | ✅ Simple (1 baris) | ⚠️ Medium (multi-baris) |
| **Sub-modules** | 1 module saja | 2+ modules |
| **Example** | `on()`, `trigger()`, `get()` | `fetch()`, `save()`, `set()` |
| **Logic** | Forward arguments | Extract & combine data |
| **Code Pattern** | `return this.module.method(args)` | Multi-step coordination |

---

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Dua Tipe Methods untuk Re-implementasi

Instruktur mengategorikan methods ke dalam 2 tipe:

#### **Tipe 1: Direct Pass-Through (Simple)**

Methods yang langsung meneruskan arguments ke sub-modules tanpa modifikasi:

```typescript
// on() - Direct pass ke Eventing
on(eventName: string, callback: Function): void {
  this.events.on(eventName, callback);
}

// trigger() - Direct pass ke Eventing
trigger(eventName: string): void {
  this.events.trigger(eventName);
}

// get() - Direct pass ke Attributes
get<K extends keyof UserProps>(key: K): UserProps[K] {
  return this.attributes.get(key);
}
```

**Kenapa Simple?**
- Tidak perlu transform data
- Tidak perlu koordinasi antar modules
- Just forwarding!

---

#### **Tipe 2: Coordination (Complex)**

Methods yang perlu mengkoordinasikan beberapa sub-modules:

```typescript
// fetch() - Butuh koordinasi Attributes + Sync
fetch(): void {
  const id = this.get('id');        // Step 1: Get ID dari Attributes
  this.sync.fetch(id);               // Step 2: Pass ke Sync
}

// save() - Butuh koordinasi Attributes + Sync
save(): void {
  const data = {                      // Step 1: Extract semua data
    id: this.get('id'),
    name: this.get('name'),
    age: this.get('age')
  };
  this.sync.save(data);               // Step 2: Pass ke Sync
}

// set() - Lebih kompleks (akan dijelaskan nanti)
set(update: UserProps): void {
  // Complicated logic here!
}
```

**Kenapa Kompleks?**
- Harus extract data dari satu module
- Lalu pass ke module lain
- Mungkin butuh transform atau validation
- Multi-step logic

---

### Konsep B: Reminder - Getter Accessor Syntax

Sebelum implement methods, instruktur memberikan reminder tentang **getter accessor**.

#### **Traditional Method Approach:**

```typescript
class Person {
  constructor(
    private firstName: string,
    private lastName: string
  ) {}

  // Method biasa
  fullName(): string {
    return `${this.firstName} ${this.lastName}`;
  }
}

// USAGE - Butuh parentheses
const person = new Person('John', 'Doe');
console.log(person.fullName());  // "John Doe"
```

**Masalah:**
- Harus pakai parentheses `()`
- Terasa seperti calling a function
- Padahal kita cuma mau **retrieve data**, bukan **execute action**

---

#### **Getter Accessor Approach:**

```typescript
class Person {
  constructor(
    private firstName: string,
    private lastName: string
  ) {}

  // Getter accessor
  get fullName(): string {
    return `${this.firstName} ${this.lastName}`;
  }
}

// USAGE - Tidak butuh parentheses!
const person = new Person('John', 'Doe');
console.log(person.fullName);  // "John Doe"
```

**Keuntungan:**
- Tidak butuh parentheses
- Terasa seperti **accessing property**, bukan calling function
- Lebih intuitive untuk data retrieval
- Konvensi: getter untuk **read-only access**

---

### Konsep C: Kenapa Pakai Getter?

Instruktur menjelaskan filosofi di balik getter:

**Mental Model Developer:**

```typescript
// Saat lihat code ini:
person.fullName();  // ↓ Developer berpikir:
// "Ini melakukan aksi! Mungkin mengubah state?"

// Saat lihat code ini:
person.fullName;    // ↓ Developer berpikir:
// "Ini cuma mengambil data. Read-only operation."
```

**Best Practice:**
- **Method ()** → Untuk actions yang mengubah state atau melakukan computation
- **Getter** → Untuk retrieving data tanpa side effects

**Contoh:**
```typescript
// ✅ Method - melakukan action
user.save();        // Mengubah state (save ke server)
user.delete();      // Menghapus data

// ✅ Getter - retrieving data
user.fullName;      // Cuma ambil data
user.age;           // Cuma ambil data
user.id;            // Cuma ambil data
```

---

### Konsep D: Penerapan Getter di User Class

Instruktur memberikan hint bahwa kita akan menggunakan getter untuk method `get()`:

**Before (Method):**
```typescript
const name = user.get('name');  // Terasa seperti function call
```

**After (Getter):**
```typescript
const name = user.get('name');  // Tetap sama, tapi internal pakai getter
```

**Wait, apakah bedanya?**

Instruktur belum memberikan detail lengkap, tapi kemungkinan:
```typescript
class User {
  // Getter untuk access data attributes
  get<K extends keyof UserProps>(key: K): UserProps[K] {
    return this.attributes.get(key);
  }
}
```

Atau mungkin akan dibuat seperti:
```typescript
class User {
  get id(): number {
    return this.attributes.get('id');
  }

  get name(): string {
    return this.attributes.get('name');
  }

  get age(): number {
    return this.attributes.get('age');
  }
}

// Usage:
const id = user.id;      // Lebih clean!
const name = user.name;  // Tanpa string literal!
```

Tapi instruktur belum mengkonfirmasi ini. Kita tunggu video berikutnya! 🎯

---

## 4. Bedah Kode & Demonstrasi

### Demo 1: Getter Accessor Example

Instruktur menunjukkan demo langsung di `index.ts`:

```typescript
// Demo Getter vs Method

// STEP 1: Method approach
class Person {
  constructor(
    private firstName: string,
    private lastName: string
  ) {}

  fullName(): string {
    return `${this.firstName} ${this.lastName}`;
  }
}

const person = new Person('first', 'last');
console.log(person.fullName());  // "first last"

// STEP 2: Getter approach
class Person {
  constructor(
    private firstName: string,
    private lastName: string
  ) {}

  get fullName(): string {
    return `${this.firstName} ${this.lastName}`;
  }
}

const person = new Person('first', 'last');
console.log(person.fullName);  // "first last" (no parens!)
```

**Key Difference:**
- Method: `person.fullName()` ← dengan parentheses
- Getter: `person.fullName` ← tanpa parentheses

### Demo 2: Re-implementasi Methods di User Class

**Tipe 1 - Direct Pass-Through:**

```typescript
class User {
  constructor(
    private attributes: Attributes<UserProps>,
    private events: Eventing,
    private sync: Sync
  ) {}

  // Direct pass-through to events.on()
  on(eventName: string, callback: Function): void {
    this.events.on(eventName, callback);
  }

  // Direct pass-through to events.trigger()
  trigger(eventName: string): void {
    this.events.trigger(eventName);
  }

  // Direct pass-through to attributes.get()
  get<K extends keyof UserProps>(key: K): UserProps[K] {
    return this.attributes.get(key);
  }
}
```

**Tipe 2 - Coordination:**

```typescript
class User {
  // ... properties dan constructor

  // Coordinates attributes + sync
  fetch(): void {
    const id = this.get('id');  // Get ID from attributes
    this.sync.fetch(id);        // Pass to sync
  }

  // Coordinates attributes + sync
  save(): void {
    const data = {
      id: this.get('id'),
      name: this.get('name'),
      age: this.get('age')
    };
    this.sync.save(data);
  }

  // More complicated (will be explained)
  set(update: UserProps): void {
    // Complex logic here!
  }
}
```

### Visualisasi Code Flow

```
┌─────────────────────────────────────────────────────────────┐
│  CODE FLOW COMPARISON                                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  BEFORE (Direct Access - Painful):                          │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  // User harus tau struktur internal                │   │
│  │  user.events.on('change', callback);                │   │
│  │  user.attributes.get('name');                       │   │
│  │  user.sync.save({                                   │   │
│  │    id: user.attributes.get('id'),                   │   │
│  │    name: user.attributes.get('name'),               │   │
│  │    age: user.attributes.get('age')                  │   │
│  │  });                                                │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  AFTER (Delegation - Clean!):                               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  // User tidak perlu tau struktur internal          │   │
│  │  user.on('change', callback);  // Simple!           │   │
│  │  user.get('name');              // Simple!           │   │
│  │  user.save();                   // Simple!           │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  INTERNAL IMPLEMENTATION (User class):                       │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  on(eventName, callback) {                          │   │
│  │    this.events.on(eventName, callback);  // Delegate│   │
│  │  }                                                  │   │
│  │                                                      │   │
│  │  get(key) {                                          │   │
│  │    return this.attributes.get(key);     // Delegate │   │
│  │  }                                                  │   │
│  │                                                      │   │
│  │  save() {                                            │   │
│  │    const data = { /* extract from attributes */ };  │   │
│  │    this.sync.save(data);               // Coordinate│   │
│  │  }                                                  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. Roadmap ke Materi Selanjutnya

### Apa yang Akan Di-implementasi?

Instruktur merencanakan re-implementasi semua methods:

**List Methods:**
1. ✅ **on()** - Direct pass-through ke events
2. ✅ **trigger()** - Direct pass-through ke events
3. ✅ **get()** - Direct pass-through ke attributes
4. ✅ **fetch()** - Coordination (attributes + sync)
5. ✅ **save()** - Coordination (attributes + sync)
6. ⚠️ **set()** - Complicated (akan dijelaskan khusus)

### Target API:

```typescript
const user = new User({ id: 1, name: 'Budi', age: 25 });

// Event handling (direct pass-through)
user.on('change', () => console.log('Changed!'));
user.trigger('change');

// Data access (direct pass-through)
const name = user.get('name');  // Bisa jadi getter nanti
const age = user.get('age');

// Persistence (coordination)
user.save();   // Extract data → Pass to sync
user.fetch();  // Get ID → Pass to sync

// Data update (complicated)
user.set({ age: 26 });  // Akan ada logic tambahan
```

### Mystery: Set Method Lebih Kompleks?

Instruktur memberikan teaser:
> "Our set method is going to be a little bit more complicated than that. You'll see why in just a little bit."

**Apa yang membuat `set()` complicated?**

Kemungkinan:
1. Trigger event setelah update?
2. Validation sebelum set?
3. Auto-save setelah set?
4. Update internal state berbeda sub-modules?

Kita tunggu penjelasan di video berikutnya! 🎯

---

## 6. Referensi Tambahan

### TypeScript Official Docs:
- [Getters and Setters](https://www.typescriptlang.org/docs/handbook/2/classes.html#getters--setters)
- [Property Accessors](https://www.typescriptlang.org/docs/handbook/classes.html#getters--setters)
- [Access Modifiers](https://www.typescriptlang.org/docs/handbook/classes.html#members)

### Best Practices:
**When to use Getters vs Methods:**
```typescript
// ✅ USE GETTER untuk:
// - Retrieving computed data
get fullName(): string { return `${this.first} ${this.last}`; }

// ✅ USE METHOD untuk:
// - Actions yang mengubah state
save(): void { /* save to server */ }
// - Operations dengan side effects
sendEmail(): void { /* send email */ }
// - Parameters yang kompleks
findByAge(min: number, max: number): User[] { /* ... */ }
```

### Design Patterns:
**Delegation Pattern:**
- User class delegates ke sub-modules
- Hides complexity from callers
- Maintains simple interface

**Facade Pattern:**
- User provides simplified interface
- To complex subsystem (Attributes + Eventing + Sync)
- Common in library design

### Real-World Examples:
```typescript
// React Component
get isValid(): boolean { return this.state.errors.length === 0; }

// Axios Response
get data(): T { return this.response.data; }

// Node.js Stream
get readable(): boolean { return this._readableState.flowing; }
```

---

## 7. Warning Signs & Tips

### 🔴 Code Smell: Over-delegation

```typescript
// ❌ BAD: Terlalu banyak delegation layers
class User {
  on(event, callback) { this.events.on(event, callback); }
  trigger(event) { this.events.trigger(event); }
  // ... 20 more delegation methods
}
```

**Solution:**
- Pertimbangkan apakah perlu semua methods
- Atau expose module secara selective

### ✅ Tip: Getter untuk Read-Only Computed Properties

```typescript
class User {
  constructor(private firstName: string, private lastName: string) {}

  // ✅ GOOD: Computed property
  get fullName(): string {
    return `${this.firstName} ${this.lastName}`;
  }

  // ❌ BAD: Getter dengan side effects
  get fullName(): string {
    console.log('Accessing fullName');  // Side effect!
    return `${this.firstName} ${this.lastName}`;
  }
}
```

### ⚠️ Warning: Setter vs Method

```typescript
// Setter - untuk assignment
set name(newName: string) {
  this.firstName = newName;
}

// Method - untuk logic kompleks
updateName(newName: string, notify: boolean = true): void {
  this.firstName = newName;
  if (notify) this.trigger('change');
}
```

---

**Catatan:** Kita sekarang siap untuk implementasi semua methods! Materi berikutnya akan coding session yang menarik di mana kita akan menulis semua wrapper methods untuk User class. Prepare untuk banyak delegation code! 🚀

**Teaser:** Method `set()` ternyata lebih complicated dari yang kita kira. Apa rahasianya? Stay tuned untuk video berikutnya! 🎯
