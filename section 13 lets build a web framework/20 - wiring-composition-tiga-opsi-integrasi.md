# Wiring Composition: Tiga Opsi Integrasi

## 1. Inti Pembahasan (TL;DR)

Setelah mengekstrak Eventing class, kita perlu **wire it back** ke User class. Ada **tiga opsi** untuk integrasi: **Opsi 1** - terima dependencies sebagai **constructor argument kedua** (verbose, harus pass Eventing setiap create user). **Opsi 2** - constructor hanya untuk dependencies, static method untuk data (mirip MatchReader pattern, tapi ada duplication di initialization code). **Opsi 3** (yang dipilih) - **hardcoded dependencies sebagai properties**, initialize di class definition. Pilih opsi 3 karena eventing implementation tidak pernah di-swap, masih dapat benefits composition (reusability, testability), dan simpler.

## 2. Visualisasi Konsep (Tiga Opsi Wiring)

### Opsi 1: Constructor Argument Kedua

```
┌─────────────────────────────────────────────────────────────────┐
│              OPSI 1: CONSTRUCTOR ARGUMENT KEDUA                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  IMPLEMENTATION:                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  class User {                                           │   │
│  │    constructor(                                        │   │
│  │      private data: UserProps,                          │   │
│  │      private events: Eventing  ← Dependency argument   │   │
│  │    ) {}                                                │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  USAGE:                                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  const user = new User(                                 │   │
│  │    { id: 1, name: 'Budi' },  ← Data argument           │   │
│  │    new Eventing()             ← Dependency argument     │   │
│  │  );                                                     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ❌ PROBLEMS:                                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  - Harus pass Eventing setiap create user              │   │
│  │  - Verbose dan repetitive                              │   │
│  │  - Developer bisa lupa pass Eventing                   │   │
│  │  - Sulit jika ada banyak dependencies                  │   │
│  │    new User(data, events, sync, model, ...)            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Opsi 2: Constructor untuk Dependencies, Static Method untuk Data

```
┌─────────────────────────────────────────────────────────────────┐
│         OPSI 2: STATIC METHOD (MatchReader PATTERN)              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  IMPLEMENTATION:                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  class User {                                           │   │
│  │    private data: UserProps;  ← Declare property         │   │
│  │                                                         │   │
│  │    // Constructor hanya untuk dependencies               │   │
│  │    constructor(private events: Eventing) {}             │   │
│  │                                                         │   │
│  │    // Static method untuk pre-configure dan create       │   │
│  │    static fromData(data: UserProps): User {             │   │
│  │      const user = new User(new Eventing());             │   │
│  │      user.set(data);  ← Manual initialization           │   │
│  │      return user;                                        │   │
│  │    }                                                    │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  USAGE:                                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  const user = User.fromData({ id: 1, name: 'Budi' });   │   │
│  │  // Clean! Tapi ada implementation complexity           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ❌ PROBLEMS:                                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  - Manual initialization di static method               │   │
│  │  - Duplication jika ada multiple config options        │   │
│  │    static fromData(data) { ... }                       │   │
│  │    static fromDataWithSuperEvents(data) { ... }        │   │
│  │  - Banyak initialization code di static methods          │   │
│  │  - Tidak se-simple opsi 3                              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ✅ BENEFITS:                                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  - Constructor hanya untuk dependencies (clear)        │   │
│  │  - Bisa swap Eventing dengan other implementation      │   │
│  │  - Mirip pattern dari MatchReader project               │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Opsi 3: Hardcoded Dependencies (CHOSEN)

```
┌─────────────────────────────────────────────────────────────────┐
│            OPSI 3: HARDCODED DEPENDENCIES ✅                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  IMPLEMENTATION:                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  import { Eventing } from './Eventing';                  │   │
│  │                                                         │   │
│  │  class User {                                           │   │
│  │    // Hardcoded dependency!                             │   │
│  │    events: Eventing = new Eventing();  ← Auto-created!  │   │
│  │                                                         │   │
│  │    constructor(private data: UserProps) {}              │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  USAGE:                                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  const user = new User({ id: 1, name: 'Budi' });        │   │
│  │  // Super clean! Events otomatis ada                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ✅ BENEFITS:                                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  - Simple dan clean API                                │   │
│  │  - Tidak perlu manual configuration                     │   │
│  │  - Events otomatis available                           │   │
│  │  - Masih dapat composition benefits:                   │   │
│  │    • Eventing reusable di classes lain                 │   │
│  │    • Eventing testable secara independent               │   │
│  │    • Eventing terisolasi di file terpisah              │   │
│  │  - Developer friendly                                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ⚠️ DOWNSIDE:                                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  - Tidak bisa swap Eventing implementation             │   │
│  │    (tapi apakah perlu swap?)                            │   │
│  │  - Kurang flexible untuk Eventing specifically          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  💡 JUSTIFICATION:                                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  "Eventing implementation basically how all eventing    │   │
│  │   modules or eventually libraries are put together"     │   │
│  │                                                         │   │
│  │  "I have a really hard time imagining that we would    │   │
│  │   ever want to replace our eventing class with some     │   │
│  │   other alternate implementation"                         │   │
│  │                                                         │   │
│  │  "Is there really such a big difference between         │   │
│  │   different implementations of eventing libraries?"      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Comparison Table

```
┌─────────────────────────────────────────────────────────────────┐
│              OPSI COMPARISON TABLE                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Aspect           │ Opsi 1    │ Opsi 2    │ Opsi 3 (✅)       │
│                   │ Constructor │ Static    │ Hardcoded        │
│                   │ Arg        │ Method    │                  │
│  ─────────────────┼───────────┼───────────┼─────────────────  │
│  Simplicity       │ ❌ Low     │ ⚠️ Medium  │ ✅ High          │
│  Flexibility     │ ✅ High    │ ✅ High    │ ⚠️ Low          │
│  Swap Implementation│ ✅ Yes    │ ✅ Yes    │ ❌ No            │
│  Reusability     │ ✅ Yes     │ ✅ Yes     │ ✅ Yes           │
│  Testability     │ ✅ Yes     │ ✅ Yes     │ ✅ Yes           │
│  Configuration   │ ❌ Manual   │ ⚠️ Auto   │ ✅ Auto          │
│  Developer Exp   │ ❌ Verbose  │ ✅ Clean  │ ✅ Clean         │
│  Duplication Risk│ ❌ High     │ ⚠️ Medium  │ ✅ Low           │
│                                                                  │
│  CHOSEN: OPSI 3                                                  │
│  Reason: Eventing tidak pernah di-swap, simpler untuk user     │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### MatchReader Pattern Reference

```
┌─────────────────────────────────────────────────────────────────┐
│           MATCHREADER PATTERN (REFERENCE)                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  CONTOH DARI PROJECT SEBELUMNYA:                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  class MatchReader {                                     │   │
│  │    // Constructor terima dependency                      │   │
│  │    constructor(private reader: DataReader) {}            │   │
│  │                                                         │   │
│  │    // Static method untuk pre-configure                  │   │
│  │    static fromCSV(): MatchReader {                       │   │
│  │      return new MatchReader(new CSVFileReader());        │   │
│  │    }                                                    │   │
│  │                                                         │   │
│  │    // Bisa swap reader implementation                   │   │
│  │    static fromAPI(): MatchReader {                       │   │
│  │      return new MatchReader(new NetworkAPIReader());     │   │
│  │    }                                                    │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  KELENTUAN MATCHREADER:                                          │
│  - Bisa swap data source (CSV vs API)                         │
│  - Make sense karena data sources bervariasi                  │
│  - Composition memberikan big benefit                          │
│                                                                  │
│  PERBEDAAN DENGAN USER:                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  MatchReader:  Swap CSV ↔ API (sering diperlukan)      │   │
│  │  User:         Swap Eventing? (jarang/tidak perlu)       │   │
│  │                                                         │   │
│  │  Eventing implementations biasanya sama                  │   │
│  │  Tidak perlu fleksibility seperti MatchReader           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### 🎯 **Langkah 1: Goal dari Wiring Composition**

Instruktur menjelaskan target akhir:

**Target Architecture:**
```typescript
class User {
  events: Eventing;    ← Composed dependency
  attributes: Model;   ← Composed dependency (future)
  sync: Sync;          ← Composed dependency (future)
}
```

**Instruktur menjelaskan:**
> "Our end goal here through using composition is to have our class user and rather than having a ton of methods inside of it, we want to have a couple of different properties that class user can use to delegate out some very important operations"

> "We just extracted out some eventing class, and now we want to eventually assign it back to maybe some property on class user called events"

> "And then hopefully we will eventually have some attributes property and sync property to take care of handling properties tied to the user and take care of all that server saving stuff"

### 📚 **Langkah 2: Referensi ke MatchReader Pattern**

Instruktur mengingatkan kembali pattern dari project sebelumnya:

**MatchReader Pattern:**
```typescript
class MatchReader {
  constructor(private reader: DataReader) {}

  static fromCSV(): MatchReader {
    return new MatchReader(new CSVFileReader());
  }
}

// Usage:
const matchReader = MatchReader.fromCSV();
```

**Kenapa MatchReader pakai static method?**
- Swap data source (CSV vs API)
- Pre-configure dengan dependency yang tepat
- Bersih untuk developer

**Instruktur menjelaskan:**
> "We made use of composition very heavily on this project to get some amount of code re-use"
> "CSV file reader had all the logic of how to open up a CSV file"
> "So our whole idea here was that when we created an instance of Match Reader, we would pass into the constructor some property or some object that satisfied the data reader interface"

### ⚖️ **Langkah 3: Analisa Tiga Opsi**

Instruktur menampilkan tiga pendekatan:

**Opsi 1: Constructor Argument**
```typescript
class User {
  constructor(
    private data: UserProps,
    private events: Eventing  ← Second argument
  ) {}
}

// Verbose!
new User({ id: 1 }, new Eventing())
```

**Opsi 2: Static Method**
```typescript
class User {
  private data: UserProps;
  constructor(private events: Eventing) {}

  static fromData(data: UserProps): User {
    const user = new User(new Eventing());
    user.set(data);  ← Manual initialization
    return user;
  }
}

// Clean tapi ada initialization complexity
User.fromData({ id: 1 })
```

**Opsi 3: Hardcoded**
```typescript
class User {
  events: Eventing = new Eventing();  ← Hardcoded!

  constructor(private data: UserProps) {}
}

// Super simple!
new User({ id: 1 })
```

### 🔍 **Langkah 4: Deep Dive Opsi 1 - Constructor Argument**

Instruktur menjelaskan kekurangan opsi 1:

**Implementation:**
```typescript
// Opsi 1 File
class User {
  constructor(
    private data: UserProps,
    private events: Eventing  ← Dependency argument
  ) {}
}
```

**Usage:**
```typescript
// Setiap create user:
const user1 = new User({ id: 1 }, new Eventing());
const user2 = new User({ id: 2 }, new Eventing());
const user3 = new User({ id: 3 }, new Eventing());
// Verbose dan repetitive!
```

**Problems:**
1. Harus pass Eventing setiap kali
2. Developer bisa lupa
3. Jika ada lebih dependencies (sync, model):
   ```typescript
   new User(data, events, sync, model, ...)  // Very verbose!
   ```

**Instruktur menjelaskan:**
> "Every single time we create a user, we have to create an eventing class as well"
> "And that means that, like when we start to refactor out some different pieces of functionality, we're going to have to add those on as different arguments"
> "It just kind of feels nasty"

### 🔧 **Langkah 5: Deep Dive Opsi 2 - Static Method**

Instruktur menjelaskan opsi 2 yang mirip MatchReader:

**Implementation:**
```typescript
// Opsi 2 File
class User {
  private data: UserProps;  ← Declare property

  // Constructor hanya untuk dependencies
  constructor(private events: Eventing) {}

  // Static method untuk pre-configure
  static fromData(data: UserProps): User {
    const user = new User(new Eventing());
    user.set(data);  ← Manual initialization
    return user;
  }
}
```

**Usage:**
```typescript
// Bersih!
const user = User.fromData({ id: 1 });
```

**Problems:**
1. Manual initialization di static method
2. Duplication jika ada multiple config options:
   ```typescript
   static fromData(data) { ... }  // Default Eventing
   static fromDataWithSuperEvents(data) { ... }  // Duplication!
   ```
3. Banyak initialization code jika user lebih kompleks

**Instruktur menjelaskan:**
> "This would be way more similar to the match reader example we just looked at"
> "The constructor is always dedicated 100% to receiving configuration"
> "But I think you can kind of imagine that we might have some more complicated classes in the future that require many lines of initialization"
> "If we ever wanted to have some other configuration option... we would then have to duplicate our static class method"

### ✅ **Langkah 6: Deep Dive Opsi 3 - Hardcoded (CHOSEN)**

Instruktur menjelaskan opsi 3 yang dipilih:

**Implementation:**
```typescript
// Opsi 3 File
import { Eventing } from './Eventing';

class User {
  events: Eventing = new Eventing();  ← Hardcoded!

  constructor(private data: UserProps) {}
}
```

**Usage:**
```typescript
// Super simple!
const user = new User({ id: 1, name: 'Budi' });
// user.events otomatis available
```

**Benefits:**
1. ✅ Simple dan clean
2. ✅ Tidak perlu manual configuration
3. ✅ Events otomatis ada
4. ✅ Developer friendly
5. ✅ Masih dapat composition benefits

**Instruktur menjelaskan:**
> "We're going to say that the constructor is still all about receiving user properties"
> "We're going to say that we're just going to hardcoded our dependencies into this class as properties"

> "If I create a user... this thing is going to have a preconfigured events module inside of it. So events is already here. I don't have to do any further configuration"

### ⚠️ **Langkah 7: Justifikasi Opsi 3**

Instruktur menjelaskan kenapa opsi 3 acceptable:

**Downside:**
- Tidak bisa swap Eventing implementation
- Kurang flexible

**TAPI...**
> "We really lose out on some of the benefits of composition"
> "Every time we create a user, we're going to have the same exact class serving as our events sub module"

**Justifikasi:**
> "Our eventing class... is basically how all eventing modules or eventually libraries are put together"
> "I kind of have a really hard time imagining that we would ever want to replace our eventing class with some other alternate implementation"

> "Is there really such a big difference between different implementations of eventing libraries that we would ever want to swap this out?"
> "I kind of have a hard time believing that"

**Masih Mendapat Benefits:**
> "Even if we hardcode this thing, we still retain some of the benefits of composition"
> "We can very easily reuse that eventing class, in other classes inside of our project"
> "We can very easily test our eventing library in isolation"
> "So we still get a lot of the benefits of composition. We just can't easily swap out eventing on class user, that's all"

### 🔄 **Langkah 8: Future Proofing**

Instruktur menjelaskan bahwa hardcode tidak permanen:

**Bisa Global Swap:**
```typescript
// Jika ingin ganti implementation global:
class User {
  events: SuperEvents = new SuperEvents();  // Global change
}

// Semua user otomatis pakai SuperEvents
```

**Instruktur menjelaskan:**
> "We could always come back in and say like, okay, project wide, we are no longer using eventing, we're going to use this new like super events library"
> "That is always an option. We could replace this thing on a global level"
> "But again, at the end of the day, I just don't really see that happening"

### 📋 **Langkah 9: Summary Tiga Opsi**

Instruktur merangkum:

**Opsi 1: Constructor Argument**
- Continue terima dependencies sebagai constructor argument kedua
- Verbose, repetitive

**Opsi 2: Static Method**
- Constructor untuk dependencies, static method untuk data
- Mirip MatchReader, tapi ada duplication

**Opsi 3: Hardcoded** ✅
- Hardcoded dependencies sebagai properties
- Simple, clean, dapat benefits composition
- Pilihan untuk project ini

**Instruktur mengkonfirmasi:**
> "So on this project, as you might guess, we're going to go with option three"
> "I think this way will work out generally pretty well, although, who knows, we might eventually have to change it, maybe even sooner than you would think"

## 4. Bedah Kode & Implementation Options

### Opsi 1: Complete Implementation

```typescript
// src/models/User.ts - Opsi 1

import { Eventing } from './Eventing';

interface UserProps {
  id?: number;
  name?: string;
  age?: number;
}

export class User {
  constructor(
    private data: UserProps,
    private events: Eventing  ← Dependency
  ) {}

  get(propName: string): string | number {
    return this.data[propName];
  }

  set(update: UserProps): void {
    Object.assign(this.data, update);
  }
}

// USAGE:
const user = new User(
  { id: 1, name: 'Budi' },
  new Eventing()  ← Must pass every time!
);

// Dengan lebih banyak dependencies:
const user = new User(
  { id: 1, name: 'Budi' },
  new Eventing(),
  new Model(),      ← Verbose!
  new Sync()
);
```

### Opsi 2: Complete Implementation

```typescript
// src/models/User.ts - Opsi 2

import { Eventing } from './Eventing';

interface UserProps {
  id?: number;
  name?: string;
  age?: number;
}

export class User {
  private data: UserProps;  ← Declare property

  // Constructor untuk dependencies only
  constructor(private events: Eventing) {}

  // Static method untuk create dengan data
  static fromData(data: UserProps): User {
    const user = new User(new Eventing());
    user.set(data);  ← Manual initialization
    return user;
  }

  get(propName: string): string | number {
    return this.data[propName];
  }

  set(update: UserProps): void {
    Object.assign(this.data, update);
  }
}

// USAGE:
const user = User.fromData({ id: 1, name: 'Budi' });
// Clean tapi initialization complexity di static method

// Jika butuh alternate config:
static fromDataWithSuperEvents(data: UserProps): User {
  const user = new User(new SuperEvents());  ← Duplication!
  // ... banyak initialization code
  user.set(data);
  return user;
}
```

### Opsi 3: Complete Implementation (CHOSEN)

```typescript
// src/models/User.ts - Opsi 3 ✅

import { Eventing } from './Eventing';

interface UserProps {
  id?: number;
  name?: string;
  age?: number;
}

export class User {
  // Hardcoded dependency!
  events: Eventing = new Eventing();

  constructor(private data: UserProps) {}

  get(propName: string): string | number {
    return this.data[propName];
  }

  set(update: UserProps): void {
    Object.assign(this.data, update);
  }
}

// USAGE:
const user = new User({ id: 1, name: 'Budi' });
// Super simple! Events otomatis ada
user.events.on('change', () => { ... });
```

### Benefits Retained dengan Opsi 3

```typescript
// ═══════════════════════════════════════════════════════════
// BENEFIT 1: REUSABILITY
// ═══════════════════════════════════════════════════════════
// Eventing class bisa digunakan oleh classes lain!

class Post {
  events: Eventing = new Eventing();  ← Same class!
}

class Comment {
  events: Eventing = new Eventing();  ← Same class!
}

// ═══════════════════════════════════════════════════════════
// BENEFIT 2: TESTABILITY
// ═══════════════════════════════════════════════════════════
// Eventing bisa di-test secara independent

describe('Eventing', () => {
  it('should register and trigger callbacks', () => {
    const eventing = new Eventing();  ← Test Eventing alone!
    let called = false;

    eventing.on('test', () => { called = true; });
    eventing.trigger('test');

    expect(called).toBe(true);
  });
});

// ═══════════════════════════════════════════════════════════
// BENEFIT 3: ISOLATION
// ═══════════════════════════════════════════════════════════
// Eventing logic terpisah di file sendiri

// Eventing.ts - Self-contained
export class Eventing {
  events = {};
  on() { }
  trigger() { }
}

// User.ts - Clean tanpa event logic
class User {
  events: Eventing = new Eventing();
  // User fokus ke user-specific logic
}
```

### When to Use Each Option

```typescript
// ═══════════════════════════════════════════════════════════
// GUNAKAN OPSI 1 (Constructor Arg) JIKA:
// ═══════════════════════════════════════════════════════════
// - Dependency sering di-swap per instance
// - Butuh fleksibilitas tinggi
// - OK dengan verbose API

class DataProcessor {
  constructor(
    private data,
    private strategy: ProcessingStrategy  ← Swappable
  ) {}
}

// ═══════════════════════════════════════════════════════════
// GUNAKAN OPSI 2 (Static Method) JIKA:
// ═══════════════════════════════════════════════════════════
// - Multiple configuration scenarios
// - Inherit pattern dari existing codebase
// - OK dengan static methods

class User {
  static fromData(data) { ... }      ← Default
  static fromAdmin(data) { ... }     ← Admin config
  static fromGuest(data) { ... }     ← Guest config
}

// ═══════════════════════════════════════════════════════════
// GUNAKAN OPSI 3 (Hardcoded) JIKA:
// ═══════════════════════════════════════════════════════════
// - Dependency jarang/tdk pernah di-swap
// - Ingin simple API
// - Masih ingin reusability & testability
// - Default untuk most cases ✅

class User {
  events: Eventing = new Eventing();  ← Always Eventing
  sync: Sync = new Sync();            ← Always Sync
}
```

### Decision Matrix

```
┌─────────────────────────────────────────────────────────────────┐
│            DECISION MATRIX: CHOOSING AN OPTION                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Questions to Ask:                                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  1. Apakah dependency perlu di-swap per instance?       │   │
│  │     YES → Opsi 1 atau 2                                 │   │
│  │     NO  → Opsi 3                                        │   │
│  │                                                         │   │
│  │  2. Apakah ada multiple config scenarios?               │   │
│  │     YES → Opsi 2 (static methods)                       │   │
│  │     NO  → Opsi 1 atau 3                                 │   │
│  │                                                         │   │
│  │  3. Apakah simple API priority?                         │   │
│  │     YES → Opsi 3                                        │   │
│  │     NO  → Opsi 1 atau 2                                 │   │
│  │                                                         │   │
│  │  4. Apakah eventing implementation akan berubah?         │   │
│  │     YES → Opsi 1 atau 2                                 │   │
│  │     NO  → Opsi 3 ✅                                     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  PROJECT DECISION:                                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Question 1: Swap Eventing per instance?                 │   │
│  │  Answer: NO → Eventing selalu sama                      │   │
│  │                                                         │   │
│  │  Question 4: Eventing implementation berubah?            │   │
│  │  Answer: NO → Semua eventing libs sama                  │   │
│  │                                                         │   │
│  │  DECISION: OPSI 3 - Hardcoded ✅                        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📋 Summary: Wiring Composition Options

1. ✅ **Tiga Opsi Dievaluasi:**
   - Opsi 1: Constructor argument (verbose)
   - Opsi 2: Static method (duplication risk)
   - Opsi 3: Hardcoded (simple)

2. ✅ **Opsi 3 Dipilih:**
   - Hardcoded dependencies sebagai properties
   - `events: Eventing = new Eventing()`
   - Simple dan clean API

3. ✅ **Justifikasi:**
   - Eventing implementation tidak perlu di-swap
   - Semua eventing libraries pada dasarnya sama
   - Masih mendapat benefits composition (reusability, testability)

4. ✅ **Next Steps:**
   - Implement opsi 3 di User class
   - Wire Eventing kembali ke User
   - Delegate methods ke Eventing instance
   - Continue refactoring Model dan Sync

---

## 🎯 Next Steps

Sudah memilih opsi! Selanjutnya:
- **Implement opsi 3** di User class
- Add `events: Eventing = new Eventing()` property
- Delegate `on()` dan `trigger()` methods
- Test bahwa delegation bekerja
- Continue extracting Model dan Sync

**Next Up:** Implementasi Wiring Eventing ke User! 🔌✨
