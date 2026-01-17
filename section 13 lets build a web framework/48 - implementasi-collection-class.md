# Implementasi Collection Class

## 1. Inti Pembahasan (TL;DR)

Instruktur mulai mengimplementasikan **class `Collection`** yang akan menampung array dari `User` instances. Class ini memiliki property `models` (array of User), `events` (instance of Eventing), dan getter methods `on()` dan `trigger()` untuk expose event system ke luar. Instruktur sengaja **menggunakan getter methods** (bukan shorthand syntax) karena `events` di-initialize inline (bukan lewat parameter properties), sehingga shorthand syntax tidak bisa dipakai karena initialization order issue.

## 2. Visualisasi Konsep

### Tabel: Collection Structure

| Property | Type | Purpose | Initialization |
|----------|------|---------|----------------|
| **models** | `User[]` | Array berisi semua User instances | `[]` (empty array) |
| **events** | `Eventing` | Event system untuk collection | `new Eventing()` (inline) |
| **on()** | Getter method | Expose events.on() ke luar | `return this.events.on` |
| **trigger()** | Getter method | Expose events.trigger() ke luar | `return this.events.trigger` |

### Diagram: Collection Class Structure

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    COLLECTION CLASS STRUCTURE                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  📦 Collection Class (Untuk Users - akan di-refactor nanti)              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  import { User } from './User';                                 │   │
│  │  import { Eventing } from './Eventing';                         │   │
│  │                                                                  │   │
│  │  export class Collection {                                      │   │
│  │    // ⭐ PROPERTY 1: Array untuk menyimpan User instances       │   │
│  │    public models: User[] = [];                                  │   │
│  │                                                                  │   │
│  │    // ⭐ PROPERTY 2: Event system untuk collection              │   │
│  │    public events: Eventing = new Eventing();  // Inline init   │   │
│  │                                                                  │   │
│  │    // ⭐ GETTER 1: Expose on() method                          │   │
│  │    on(eventName: string, callback: Callback): void {            │   │
│  │      return this.events.on(eventName, callback);                │   │
│  │    }                                                             │   │
│  │                                                                  │   │
│  │    // ⭐ GETTER 2: Expose trigger() method                     │   │
│  │    trigger(eventName: string): void {                            │   │
│  │      return this.events.trigger(eventName);                     │   │
│  │    }                                                             │   │
│  │  }                                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🔍 PENJELASAN TIAP KOMPONEN:                                          │
│                                                                         │
│  1️⃣ MODELS (User[])                                                    │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  - Array kosong di awal                                     │    │
│     │  - Akan diisi setelah fetch() selesai                      │    │
│     │  - Berisi User instances                                    │    │
│     │  - Bisa di-iterate untuk render UI                          │    │
│     │                                                              │    │
│     │  Contoh isi setelah fetch:                                  │    │
│     │  models: [                                                   │    │
│     │    User { attributes: { id: 1, name: "John", age: 30 } },   │    │
│     │    User { attributes: { id: 2, name: "Jane", age: 25 } },   │    │
│     │    User { attributes: { id: 3, name: "Bob", age: 40 } }     │    │
│     │  ]                                                           │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  2️⃣ EVENTS (Eventing)                                                   │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  - Di-initialize inline: new Eventing()                     │    │
│     │  - Tidak pakai parameter properties                         │    │
│     │  - Hardcoded karena tidak akan pernah swap                  │    │
│     │  - Digunakan untuk broadcast 'change' event                 │    │
│     │                                                              │    │
│     │  Event flow:                                                 │    │
│     │  1. Client code: collection.on('change', handler)           │    │
│     │  2. Collection fetch data                                   │    │
│     │  3. Collection trigger: this.events.trigger('change')       │    │
│     │  4. Handler dijalankan                                       │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  3️⃣ ON() GETTER METHOD                                                  │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  - Getter method (bukan shorthand)                          │    │
│     │  - Delegasikan ke this.events.on()                          │    │
│     │  - Memungkinkan client code register event listener         │    │
│     │                                                              │    │
│     │  Penggunaan:                                                 │    │
│     │  collection.on('change', () => {                             │    │
│     │    console.log('Data fetched!');                             │    │
│     │  });                                                         │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  4️⃣ TRIGGER() GETTER METHOD                                             │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  - Getter method (bukan shorthand)                          │    │
│     │  - Delegasikan ke this.events.trigger()                     │    │
│     │  - Digunakan internal untuk broadcast events                 │    │
│     │                                                              │    │
│     │  Penggunaan (internal):                                      │    │
│     │  fetch(): void {                                             │    │
│     │    // ... fetch logic ...                                    │    │
│     │    this.events.trigger('change');  ⭐ Notify listeners       │    │
│     │  }                                                           │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: Mengapa Getter Methods Bukan Shorthand?

```
┌─────────────────────────────────────────────────────────────────────────┐
│         KENAPA GETTER METHODS, BUKAN SHORTHAND SYNTAX?                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ❌ SHORTHAND SYNTAX (TIDAK BISA dipakai):                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  export class Collection {                                      │   │
│  │    public events: Eventing = new Eventing();  // Inline init   │   │
│  │                                                                  │   │
│  │    // ❌ ERROR! Ini akan di-initialize SEBELUM new Eventing()   │   │
│  │    on = this.events.on;  // this.events masih undefined!       │   │
│  │    trigger = this.events.trigger;  // ❌ Juga error!           │   │
│  │  }                                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🔴 INITIALIZATION ORDER YANG SALAH:                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Class body property assignments:                            │   │
│  │     on = this.events.on;           ❌ this.events = undefined   │   │
│  │     trigger = this.events.trigger; ❌ this.events = undefined   │   │
│  │                                                                  │   │
│  │  2. Inline property assignments:                               │   │
│  │     events = new Eventing();       ⭐ Terlambat!                │   │
│  │                                                                  │   │
│  │  Result: ReferenceError!                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ✅ GETTER METHODS (YANG DIPAKAI):                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  export class Collection {                                      │   │
│  │    public events: Eventing = new Eventing();  // Inline init   │   │
│  │                                                                  │   │
│  │    // ✅ Getter methods - dipanggil saat runtime, bukan init   │   │
│  │    on(eventName: string, callback: Callback): void {            │   │
│  │      return this.events.on(eventName, callback); ✅ Aman!      │   │
│  │    }                                                             │   │
│  │                                                                  │   │
│  │    trigger(eventName: string): void {                            │   │
│  │      return this.events.trigger(eventName); ✅ Aman!            │   │
│  │    }                                                             │   │
│  │  }                                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ✅ INITIALIZATION ORDER YANG BENAR:                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Inline property assignments:                               │   │
│  │     events = new Eventing();       ✅ events sudah ada          │   │
│  │                                                                  │   │
│  │  2. Getter method definitions: (hanya definisi, bukan eksekusi)│   │
│  │     on() { ... }                    ✅ Hanya definisi           │   │
│  │     trigger() { ... }               ✅ Hanya definisi           │   │
│  │                                                                  │   │
│  │  3. Runtime - ketika on() dipanggil:                           │   │
│  │     collection.on('change', fn)     ✅ this.events sudah ada   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  🔑 PERBEDAAN UTAMA:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Shorthand: on = this.events.on                                │   │
│  │  → Di-initialize SAAT class dibuat                             │   │
│  │  → this.events harus sudah ada sebelum class body assignments  │   │
│  │                                                                  │   │
│  │  Getter Method: on() { return this.events.on }                 │   │
│  │  → Di-definisikan SAAT class dibuat                            │   │
│  │  → Di-eksekusi SAAT dipanggil (runtime)                        │   │
│  │  → this.events pasti sudah ada saat runtime                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Visualisasi: Naming Convention Strategy

```
┌─────────────────────────────────────────────────────────────────────────┐
│              NAMING: COLLECTION vs USERCOLLECTION                        │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  🤔 STRATEGI NAMING:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Opsi 1: UserCollection                                         │   │
│  │  → Lebih jelas bahwa ini untuk User                             │   │
│  │  → Tapi nanti harus rename saat refactor ke generic             │   │
│  │                                                                  │   │
│  │  Opsi 2: Collection (yang dipilih instruktur) ⭐                │   │
│  │  → Sepertinya generic, tapi sebenarnya user-specified          │   │
│  │  → Tidak perlu rename saat refactor                             │   │
│  │  → Sedikit misleading di awal, tapi lebih praktis              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  📋 REFACTOR PATH:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Phase 1 (Sekarang):                                            │   │
│  │  class Collection {                                             │   │
│  │    models: User[] = [];  // User-specified                      │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  Phase 2 (Nanti):                                               │   │
│  │  class Collection<T extends Model> {  ⭐ Generic                │   │
│  │    models: T[] = [];          // Generic type                   │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  Keuntungan pakai "Collection" dari awal:                      │   │
│  │  • Tidak perlu rename file                                     │   │
│  │  • Tidak perlu update imports                                   │   │
│  │  • Smoother transition ke generic                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Membuat File Collection.ts

Instruktur membuat file baru di models directory:

```bash
models/
├── User.ts
├── Model.ts
├── Attributes.ts
├── Eventing.ts
├── ApiSync.ts
└── Collection.ts  ⭐ File baru
```

**Alasan Naming:**
- Dipanggil `Collection` bukan `UserCollection`
- Meskipun sekarang user-specified
- Tapi tidak perlu rename saat refactor ke generic
- Lebih praktis untuk jangka panjang

### Langkah 2: Import Dependencies

```typescript
// models/Collection.ts
import { User } from './User';
import { Eventing } from './Eventing';
```

**Dependencies:**
- `User`: Untuk tipe array `models`
- `Eventing`: Untuk event system di collection

### Langkah 3: Mendefinisikan models Property

```typescript
export class Collection {
  public models: User[] = [];
}
```

**Penjelasan:**
- `public`: Bisa diakses dari luar class
- `models`: Nama property untuk menyimpan array
- `User[]`: Array of User instances
- `= []`: Initialize dengan empty array

**Dokumentasi TypeScript Context7 tentang Array Types:**
```typescript
// Contoh dari TypeScript docs
type StringArray = Array<string>;
type NumberArray = Array<number>;
type ObjectWithNameArray = Array<{ name: string }>;
```

### Langkah 4: Mendefinisikan events Property

```typescript
export class Collection {
  public models: User[] = [];
  public events: Eventing = new Eventing();
}
```

**Penjelasan:**
- `events`: Event system untuk collection
- `Eventing`: Tipe dari Eventing class
- `= new Eventing()`: Inline initialization
- **Hardcoded**: Tidak akan pernah swap implementation

**Kenapa Inline Initialization?**
- Sederhana dan langsung
- Eventing sangat unlikely perlu diganti
- Tidak perlu constructor untuk ini

### Langkah 5: Getter Method on()

```typescript
export class Collection {
  public models: User[] = [];
  public events: Eventing = new Eventing();

  on(eventName: string, callback: Callback): void {
    return this.events.on(eventName, callback);
  }
}
```

**Penjelasan:**
- Getter method (bukan shorthand syntax)
- Menerima `eventName` dan `callback`
- Delegasikan ke `this.events.on()`
- Mengembalikan void

**Kenapa Getter Method, Bukan Shorthand?**

Instruktur menjelaskan kembali initialization order:

```typescript
// ❌ SHORTHAND - TIDAK BISA
export class Collection {
  public events: Eventing = new Eventing();
  on = this.events.on;  // ❌ this.events masih undefined!
}

// ✅ GETTER METHOD - BISA
export class Collection {
  public events: Eventing = new Eventing();
  on() { return this.events.on(); }  // ✅ Aman!
}
```

**Alasannya:**
1. Inline assignment `events = new Eventing()` terjadi setelah class body
2. Shorthand `on = this.events.on` di-initialize di class body (sebelum `new Eventing()`)
3. Getter method hanya definisi, eksekusi di runtime ketika dipanggil
4. Saat runtime, `this.events` sudah pasti di-initialize

### Langkah 6: Getter Method trigger()

```typescript
export class Collection {
  public models: User[] = [];
  public events: Eventing = new Eventing();

  on(eventName: string, callback: Callback): void {
    return this.events.on(eventName, callback);
  }

  trigger(eventName: string): void {
    return this.events.trigger(eventName);
  }
}
```

**Penjelasan:**
- Sama seperti `on()`
- Getter method untuk delegasi
- Memungkinkan collection trigger events

**Use Case:**
```typescript
// Internal use di fetch() nanti
fetch(): void {
  // ... fetch logic ...
  this.events.trigger('change');  // Notify listeners
}
```

### Langkah 7: Callback Type

Perlu definisi type untuk `Callback`:

```typescript
type Callback = () => void;
```

Atau import dari tempat lain jika sudah didefinisikan.

## 4. Bedah Kode & Error

### Kode Lengkap Collection.ts (Setelah Video Ini):

```typescript
// models/Collection.ts
import { User } from './User';
import { Eventing } from './Eventing';

// Type alias untuk callback
type Callback = () => void;

export class Collection {
  // Array untuk menyimpan User instances
  public models: User[] = [];

  // Event system - inline initialization
  public events: Eventing = new Eventing();

  // Getter method untuk event registration
  on(eventName: string, callback: Callback): void {
    return this.events.on(eventName, callback);
  }

  // Getter method untuk triggering events
  trigger(eventName: string): void {
    return this.events.trigger(eventName);
  }
}
```

### Error yang Mungkin Terjadi:

**Error 1: Missing Import**
```typescript
// ❌ ERROR
export class Collection {
  public models: User[] = [];  // Error: Cannot find name 'User'
}

// ✅ FIX
import { User } from './User';

export class Collection {
  public models: User[] = [];
}
```

**Error 2: Menggunakan Shorthand Syntax**
```typescript
// ❌ ERROR
export class Collection {
  public events: Eventing = new Eventing();
  on = this.events.on;  // Error: 'on' is used before being assigned
}

// Solusi: Gunakan getter method (seperti di video)
export class Collection {
  public events: Eventing = new Eventing();

  on(eventName: string, callback: Callback): void {
    return this.events.on(eventName, callback);
  }
}
```

**Error 3: Lupa Initialize Array**
```typescript
// ❌ ERROR
export class Collection {
  public models: User[];  // undefined!

  addModel(user: User) {
    this.models.push(user);  // Error if models is undefined
  }
}

// ✅ FIX
export class Collection {
  public models: User[] = [];  // Initialize dengan empty array
}
```

**Error 4: Wrong Return Type**
```typescript
// ⚠️ POTENTIAL ISSUE
on(eventName: string, callback: Callback) {
  return this.events.on(eventName, callback);
  // Type 'void' mungkin tidak cocok
}

// ✅ FIX - Hapus return atau ganti dengan void
on(eventName: string, callback: Callback): void {
  this.events.on(eventName, callback);
}
```

### Contoh Penggunaan (Setelah Implementasi Fetch):

```typescript
// index.ts
import { Collection } from './models/Collection';

// Buat collection instance
const users = new Collection();

// Setup event handler
users.on('change', () => {
  console.log('Users fetched!');
  console.log('Total users:', users.models.length);

  // Render semua users
  users.models.forEach(user => {
    console.log(`- ${user.get('name')}`);
  });
});

// Fetch users (akan diimplementasikan di video berikutnya)
users.fetch();

// Output yang diharapkan:
// Users fetched!
// Total users: 4
// - John
// - Jane
// - Bob
// - Alice
```

### Perbandingan: Shorthand vs Getter Methods

| Aspect | Shorthand (`on = this.events.on`) | Getter Method (`on() { return... }`) |
|--------|-----------------------------------|----------------------------------------|
| **Syntax** | Lebih pendek | Lebih panjang |
| **Initialization** | Saat class creation | Saat class creation (definisi) |
| **Execution** | Reference langsung | Function call |
| **Requirement** | Parameter properties | Bisa dengan inline init |
| **When Called** | Property access | Runtime execution |
| **Use Case** | Model class | Collection class |

## Ringkasan

| Konsep | Penjelasan |
|--------|------------|
| **Collection Class** | Class untuk mengelola array of User instances |
| **models Property** | Array kosong yang akan diisi User instances |
| **events Property** | Eventing instance untuk collection-level events |
| **Getter Methods** | Delegation methods untuk expose events system |
| **Inline Init** | Events di-initialize langsung `new Eventing()` |
| **Initialization Order** | Getter methods aman, shorthand tidak aman |

**Key Takeaways:**
1. ✅ Collection akan menampung array User instances
2. ✅ Events system untuk broadcast 'change' events
3. ✅ Getter methods (on, trigger) untuk delegation
4. ✅ Inline initialization → gunakan getter methods, bukan shorthand
5. ✅ Nama "Collection" dipilih untuk memudahkan refactor ke generic
6. ✅ fetch() method akan diimplementasikan di video berikutnya

---

*Video ini adalah setup awal untuk Collection class. Fetch method dan konversi JSON ke User instances akan diimplementasikan di video berikutnya.*
