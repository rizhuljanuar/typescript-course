# Implementasi Set Random Age - Model Method & Arrow Function Fix

## 1. Inti Pembahasan (TL;DR)

Instruktur mengimplementasi logic **set random age** dengan menambahkan method `setRandomAge()` di User model class dan memanggilnya dari event handler. Saat testing terjadi error: **`this` is undefined** karena event handler menggunakan regular method. Solusi: Ubah event handler menjadi **arrow function property** untuk maintain `this` binding. Setelah perbaikan, random age berhasil di-set ke model, tapi **HTML tidak update** karena fitur re-render saat model change belum diimplementasi (next video).

## 2. Visualisasi Konsep

### Tabel: Regular Method vs Arrow Function Property

| Aspect | Regular Method | Arrow Function Property |
|--------|---------------|------------------------|
| **Syntax** | `methodName() {}` | `methodName = () => {}` |
| **`this` Binding** | Dinamis (depends on call site) | Lexical (bound ke instance) |
| **Event Handler** | ❌ `this` undefined/incorrect | ✅ `this` = instance |
| **Use Case** | Methods yang need override | Event handlers, callbacks |

### Diagram: this Binding Problem in Event Handlers

```
┌─────────────────────────────────────────────────────────────────────────┐
│            THIS BINDING PROBLEM - EVENT HANDLERS                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ❌ PROBLEM: Regular Method - this is Undefined                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  export class UserForm {                                        │   │
│  │    constructor(public parent: Element, public model: User) {}    │   │
│  │                                                                  │   │
│  │    // Regular method                                          │   │
│  │    onSetAgeClick() {  ⚠️ Method syntax                        │   │
│  │      this.model.setRandomAge();  ❌ Error: this is undefined! │   │
│  │    }                                                            │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Saat event listener dipanggil:                             │   │
│  │  element.addEventListener('click', this.onSetAgeClick);         │   │
│  │  //                                ^^^^^^^^^^^^^^^^           │   │
│  │  //                                Reference ke method           │   │
│  │                                                                  │   │
│  │  // Problem:                                                   │   │
│  │  // value of 'this' tergantung dari MANA yang memanggil     │   │
│  │  // Event listener dipanggil oleh DOM event                   │   │
│  │  // 'this' TIDAK mengacu ke UserForm instance                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🔍 EXECUTION FLOW - PROBLEM:                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1️⃣ Event Triggered                                                │   │
│  │      User clicks button → 'click' event fired                    │   │
│  │                                                                  │   │
│  │  2️⃣ addEventListener Calls Handler                                    │   │
│  │      element.addEventListener('click', this.onSetAgeClick)       │   │
│  │                                                                  │   │
│  │  3️⃣ onSetAgeClick Executed                                         │   │
│  │      Handler dipanggil, tapi 'this' context berubah            │   │
│  │                                                                  │   │
│  │  4️⃣ this Reference                                                  │   │
│  │      this.model.setRandomAge()                                 │   │
│  │      ^^^^^^                                                    │   │
│  │      undefined ❌                                              │   │
│  │                                                                  │   │
│  │  5️⃣ ERROR                                                        │   │
│  │      TypeError: Cannot read property 'model' of undefined       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ✅ SOLUTION: Arrow Function Property - Lexical this Binding            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  export class UserForm {                                        │   │
│  │    constructor(public parent: Element, public model: User) {}    │   │
│  │                                                                  │   │
│  │    // Arrow function property                                  │   │
│  │    onSetAgeClick = () => {  ✅ Arrow function property          │   │
│  │      this.model.setRandomAge();  ✅ this = UserForm instance    │   │
│  │    }                                                            │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Arrow function capture 'this' dari surrounding scope       │   │
│  │  // 'this' selalu mengacu ke UserForm instance                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🎯 EXECUTION FLOW - SOLUTION:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1️⃣ Event Triggered                                                │   │
│  │      User clicks button → 'click' event fired                    │   │
│  │                                                                  │   │
│  │  2️⃣ addEventListener Calls Handler                                    │   │
│  │      element.addEventListener('click', this.onSetAgeClick)       │   │
│  │                                                                  │   │
│  │  3️⃣ Arrow Function Executed                                          │   │
│  │      Handler dipanggil, 'this' context PRESERVED                │   │
│  │                                                                  │   │
│  │  4️⃣ this Reference                                                  │   │
│  │      this.model.setRandomAge()                                 │   │
│  │      ^^^^^^                                                    │   │
│  │      UserForm instance ✅                                      │   │
│  │                                                                  │   │
│  │  5️⃣ SUCCESS                                                        │   │
│  │      Random age berhasil di-set ke model!                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: Arrow Function vs Regular Method - Context7 Reference

```
┌─────────────────────────────────────────────────────────────────────────┐
│         ARROW FUNCTION VS REGULAR METHOD - CONTEXT7 EXPLANATION            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  📚 DARI CONTEXT7 - Arrow Functions:                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Arrow functions capture the `this` where the function is     │   │
│  │   created rather than where it is invoked."                      │   │
│  │                                                                  │   │
│  │  Regular function:                                              │   │
│  │  • `this` ditentukan saat function dipanggil                      │   │
│  │  • Bergantung pada call site                                      │   │
│  │                                                                  │   │
│  │  Arrow function:                                                │   │
│  │  • `this` di-capture saat function dibuat                        │   │
│  │  • Selalu mengacu ke context saat definisi                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🔍 PRACTICAL EXAMPLE - Event Handler:                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  export class UserForm {                                        │   │
│  │    constructor(public model: User) {}                          │   │
│  │                                                                  │   │
│  │    // ❌ REGULAR METHOD - Problem:                             │   │
│  │    onSetAgeClick() {                                            │   │
│  │      console.log(this);  // undefined ❌ saat dipanggil oleh │   │
│  │                          // event listener                     │   │
│  │    }                                                            │   │
│  │                                                                  │   │
│  │    // ✅ ARROW FUNCTION PROPERTY - Solution:                     │   │
│  │    onSetAgeClick = () => {                                      │   │
│  │      console.log(this);  // UserForm instance ✅                │   │
│  │    }                                                            │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  💡 KEY DIFFERENCES:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Aspect            │ Regular Method    │ Arrow Function       │   │
│  │  ──────────────────┼──────────────────┼────────────────────  │   │
│  │  Syntax            │ methodName() {}   │ methodName = () => {} │   │
│  │  this binding      │ Dynamic          │ Lexical            │   │
│  │  this in events    │ undefined ❌     │ Instance ✅         │   │
│  │  Super support     │ Yes              │ No ❌                │   │
│  │  Memory usage      │ Less             │ More                 │   │
│  │  Use in eventsMap   │ ❌ Not suitable   │ ✅ Recommended        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ⚠️ TRADE-OFFS:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Arrow Function Property:                                       │   │
│  │  • ✅ Pro: Correct this binding for events                     │   │
│  │  • ✅ Pro: Simple syntax                                        │   │
│  │  • ⚠️ Con: Tidak bisa panggil super()                          │   │
│  │  • ⚠️ Con: Menggunakan lebih memory per instance                │   │
│  │                                                                  │   │
│  │  Regular Method:                                                 │   │
│  │  • ✅ Pro: Bisa panggil super()                               │   │
│  │  • ✅ Pro: Lebih hemat memory                                 │   │
│  │  • ❌ Con: this binding problem di events                      │   │
│  │  • ❌ Con: Butuh manual bind                                   │   │
│  │                                                                  │   │
│  │  Instruktur's Choice:                                          │   │
│  │  "Every time that we define an event handler, we're going       │   │
│  │   to have to use an arrow function to avoid the same error."    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: Model Method - setRandomAge Implementation

```
┌─────────────────────────────────────────────────────────────────────────┐
│           MODEL METHOD - SETRANDOMAGE IMPLEMENTATION                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  📁 LOCATION: User.ts (Model Class)                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  export class User extends Model<UserProps> {                   │   │
│  │    // ... existing code                                          │   │
│  │                                                                  │   │
│  │    // ⭐ NEW METHOD - setRandomAge                           │   │
│  │    setRandomAge(): void {                                        │   │
│  │      // 1. Generate random age                                  │   │
│  │      const age = Math.round(Math.random() * 100);               │   │
│  │      //          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^                  │   │
│  │      //          Random number 0-100, dibulatkan                 │   │
│  │                                                                  │   │
│  │      // 2. Set ke model                                        │   │
│  │      this.set({ age });  ⭐ Set method dari Model class       │   │
│  │      //    ^^^^^^^^^^^^                                         │   │
│  │      //    Property shorthand (age: age)                         │   │
│  │    }                                                            │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🎯 METHOD BREAKDOWN:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1️⃣ GENERATE RANDOM AGE                                            │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  Math.round(Math.random() * 100)                          │    │   │
│  │  │                                                         │    │   │
│  │  │  • Math.random() → 0.0 sampai 1.0 (exclusive)             │    │   │
│  │  │  • * 100 → 0.0 sampai 100.0                               │    │   │
│  │  │  • Math.round() → Bulatkan ke integer terdekat             │    │   │
│  │  │  • Result: 0, 1, 2, ..., 99, 100 (inclusive)                │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  2️⃣ SET TO MODEL                                                   │   │
│  │  ┌────────────────────────────────────────────────────────┘    │   │
│  │  │  this.set({ age });                                          │   │
│  │  │         ^^^^                                               │   │
│  │  │         Property shorthand                                  │   │
│  │  │                                                          │   │   │
│  │  │  Equivalent to (verbose):                                     │   │
│  │  │  this.set({ age: age });                                  │   │
│  │  │                                                          │   │   │
│  │  │  // .set() dari Model class akan:                           │   │
│  │  │  // 1. Update attributes                                       │   │
│  │  │  // 2. Trigger 'change' event                                  │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  💡 WHY IN MODEL CLASS?                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Instruktur's reasoning:                                         │   │
│  │  "We're talking about modifying a user model in a very          │   │
│  │   specific way. There might be other applications or other       │   │
│  │   classes inside of our app where we want to set a random        │   │
│  │   age as well."                                                  │   │
│  │                                                                  │   │
│  │  Principles:                                                     │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  • Domain logic di model class                             │    │   │
│  │  │  • Reusable dari manapunja                                │    │   │
│  │  │  • Single source of truth                                    │    │   │
│  │  │  • Easy to test                                            │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  Alternative yang TIDAK dipilih:                               │   │
│  │  ❌ Logic di view class (tidak reusable)                       │   │
│  │  ❌ Standalone function (tidak terkait model)                  │   │
│  │  ❌ Global helper (tidak encapsulated)                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: Event Handler Update Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│               EVENT HANDLER UPDATE - FIXED THIS BINDING                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  🔄 UPDATE PROCESS:                                                      │
│                                                                         │
│  1️⃣ SEBELUM (PROBLEM):                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  export class UserForm {                                        │   │
│  │    // ❌ Regular method                                          │   │
│  │    onSetAgeClick() {                                            │   │
│  │      this.model.setRandomAge();  ❌ this is undefined         │   │
│  │    }                                                            │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Saat dipanggil oleh addEventListener:                       │   │
│  │  // this → global/undefined (bukan UserForm instance)            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  2️⃣ SESUDAH (SOLUTION):                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  export class UserForm {                                        │   │
│  │    // ✅ Arrow function property                                 │   │
│  │    onSetAgeClick = () => {                                      │   │
│  │      this.model.setRandomAge();  ✅ this = UserForm instance    │   │
│  │    }                                                            │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Arrow function capture this dari UserForm instance          │   │
│  │  // Saat dipanggil oleh addEventListener:                        │   │
│  │  // this → UserForm instance (terjaga)                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🎯 SYNTAX COMPARISON:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ❌ REGULAR METHOD (Class Property):                              │   │
│  │  onSetAgeClick() {                                              │   │
│  │    this.model.setRandomAge();                                   │   │
│  │  }                                                              │   │
│  │  // Defined di prototype                                         │   │
│  │  // this bergantung pada call site                             │   │
│  │                                                                  │   │
│  │  ✅ ARROW FUNCTION (Instance Property):                           │   │
│  │  onSetAgeClick = () => {                                        │   │
│  │    this.model.setRandomAge();                                   │   │
│  │  }                                                              │   │
│  │  // Defined di instance                                         │   │
│  │  // this terikat ke class instance                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  📝 PROPERTY SHORTHAND (ES6):                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  this.set({ age });  ⭐ Property shorthand                    │   │
│  │  //    ^^^^^^^                                                 │   │
│  │  //    Property shorthand syntax                                  │   │
│  │                                                                  │   │
│  │  ES6 Feature:                                                     │   │
│  │  const age = 25;                                                │   │
│  │  this.set({ age });  ← age: age                              │   │
│  │  //                ^^^^                                       │   │
│  │  //                Shorthand when key = variable name            │   │
│  │                                                                  │   │
│  │  Equivalent to:                                                 │   │
│  │  this.set({ age: age });  ← Verbose                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Identifikasi Masalah - Logic Location

Instruktur memikirkan lokasi logic set random age:

```typescript
// Di UserForm (View class) - SALAH
export class UserForm {
  onSetAgeClick() {
    // Generate random age dan set ke model
    const age = Math.round(Math.random() * 100);
    this.model.set({ age });
  }
}
```

**Masalah:**
- Logic mengubah User model secara spesifik
- Mungkin reusable di tempat lain
- Sebaiknya logic ada di Model class

**Prinsip:**
> "Any time that we try to write out some logic that directly modifies a class or something, a model will usually tuck that into the model class itself as a helper method."

### Langkah 2: Tambah Method di User Model

Instruktur membuka User.ts dan menambah method:

```typescript
// models/User.ts

export class User extends Model<UserProps> {
  // ... existing code

  // ⭐ NEW METHOD - setRandomAge
  setRandomAge(): void {
    // Generate random age 0-100
    const age = Math.round(Math.random() * 100);

    // Set ke model
    this.set({ age });
  }
}
```

**Penjelasan:**
- `Math.random()` → 0.0 sampai 1.0 (exclusive)
- `* 100` → 0.0 sampai 100.0
- `Math.round()` → Bulatkan ke integer
- `this.set({ age })` → Update model dengan property shorthand

### Langkah 3: Update Event Handler di UserForm

Instruktur mengupdate handler:

```typescript
// views/UserForm.ts

export class UserForm {
  constructor(
    public parent: Element,
    public model: User
  ) {}

  // ❌ SEBELUM - Regular method
  onSetAgeClick() {
    this.model.setRandomAge();  // ❌ this undefined
  }

  // ✅ SESUDAH - Arrow function property
  onSetAgeClick = () => {
    this.model.setRandomAge();  // ✅ this = UserForm instance
  }
}
```

### Langkah 4: Error - this is Undefined

Saat testing dengan regular method:

```javascript
// Browser Console Error:
TypeError: Cannot read property 'model' of undefined
//    at onSetAgeClick (UserForm.ts:xx:xx)
//    at HTMLButtonElement.onclick (index.ts:xx:xx)
```

**Penyebab:**
- Regular method: `onSetAgeClick() {}`
- Saat dipanggil oleh event listener, `this` context berubah
- `this` TIDAK mengacu ke UserForm instance
- Hasil: `this` = `undefined` atau global object

**Dari Context7:**
> "When `this` is used in a function that is not a method, it will be set to `window` (or `undefined` in strict mode) instead of the object it was intended to be associated with."

### Langkah 5: Solusi - Arrow Function Property

Instruktur mengubah ke arrow function:

```typescript
// ✅ Arrow function property
onSetAgeClick = () => {
  this.model.setRandomAge();
}
```

**Kenapa Arrow Function?**
Dari Context7 documentation:

> **Arrow functions capture the `this` where the function is created rather than where it is invoked.**

**Penjelasan:**
- Arrow function defined saat class initialization
- `this` di-capture dari surrounding scope (UserForm instance)
- Saat dipanggil oleh event listener, `this` tetap UserForm instance
- Hasil: `this.model` bekerja dengan benar

### Langkah 6: Test Set Random Age

Instruktur menguji hasil:

```javascript
// Test 1: Click "Set Random Age" button
// Browser:
// 1. Event triggered
// 2. onSetAgeClick called
// 3. this.model.setRandomAge() executed
// 4. Model age updated with random value

// Console:
// (no errors = success!)
```

**Hasil:**
- ✅ Random age berhasil di-set ke model
- ✅ Tidak ada `this` error

### Langkah 7: Masalah Baru - HTML Tidak Update

Instruktur menemukan masalah baru:

```javascript
// Browser Display:
User Form
Name: JOHN
Age: 20  ← Tidak berubah!
[Set Random Age]

// Setelah klik "Set Random Age":
// Age masih 20 (tidak update meskipun model sudah berubah)
```

**Masalah:**
- Model berubah ✅
- Tapi HTML tidak re-render ❌

**Instruktur's Insight:**
> "This is one of the nice things about building your own framework. When something goes wrong, you can kind of say, Oh yeah, have I even built that in yet?"

**Penyebab:**
- Belum ada fitur re-render saat model change
- Model trigger 'change' event, tapi View tidak listen
- Fitur ini akan diimplementasi di next video

## 4. Bedah Kode & Error

### Kode Lengkap User.ts (Dengan setRandomAge):

```typescript
// models/User.ts

import { Model } from './Model';
import { Attributes } from './Attributes';
import { Eventing } from './Eventing';
import { ApiSync } from './ApiSync';
import { Collection } from './Collection';

export interface UserProps {
  id?: number;
  name?: string;
  age?: number;
}

export class User extends Model<UserProps> {
  static rootUrl = 'http://localhost:3000/users';

  // ... existing methods

  // ⭐ NEW METHOD - setRandomAge
  setRandomAge(): void {
    // Generate random age 0-100
    const age = Math.round(Math.random() * 100);

    // Set ke model menggunakan property shorthand
    this.set({ age });
  }

  static buildUser(attrs: UserProps): User {
    return new User(
      new Attributes<UserProps>(attrs),
      new Eventing(),
      new ApiSync<UserProps>(User.rootUrl)
    );
  }

  static buildUserCollection(): Collection<User, UserProps> {
    return new Collection<User, UserProps>(
      this.rootUrl,
      (json: UserProps) => User.buildUser(json)
    );
  }
}
```

### Kode Lengkap UserForm.ts (Dengan Arrow Function):

```typescript
// views/UserForm.ts

import { User } from '../models/User';

export class UserForm {
  constructor(
    public parent: Element,
    public model: User
  ) {}

  // ✅ Arrow function property untuk event handler
  onSetAgeClick = (): void => {
    // Panggil method dari model
    this.model.setRandomAge();
  }

  // Event mapping
  eventsMap(): { [key: string]: () => void } {
    return {
      'click:.set-age': this.onSetAgeClick
    };
  }

  // Template
  template(): string {
    return `
      <div>
        <h1>User Form</h1>
        <div>Name: ${this.model.get('name')}</div>
        <div>Age: ${this.model.get('age')}</div>
        <button>Click Me</button>
        <button class="set-age">Set Random Age</button>
      </div>
    `;
  }

  bindEvents(fragment: DocumentFragment): void {
    const eventsMap = this.eventsMap();
    for (const eventKey in eventsMap) {
      const [eventName, selector] = eventKey.split(':');
      const elements = fragment.querySelectorAll(selector);
      elements.forEach(element => {
        element.addEventListener(eventName, eventsMap[eventKey]);
      });
    }
  }

  render(): void {
    const templateElement = document.createElement('template');
    templateElement.innerHTML = this.template();
    this.bindEvents(templateElement.content);
    this.parent.append(templateElement.content);
  }
}
```

### Error yang Mungkin Terjadi:

**Error 1: this is Undefined (Regular Method)**

```typescript
// ❌ ERROR - Regular method:
export class UserForm {
  onSetAgeClick() {
    this.model.setRandomAge();
    // ^^^^^
    // TypeError: Cannot read property 'model' of undefined
  }
}

// ✅ FIX - Arrow function property:
export class UserForm {
  onSetAgeClick = () => {  ⭐ Arrow function
    this.model.setRandomAge();  ✅ Works!
  }
}
```

**Error 2: Menggunakan Regular Method untuk Event Handler**

```typescript
// ❌ ERROR - Regular method di eventsMap:
export class UserForm {
  onSetAgeClick() { ... }  // Regular method

  eventsMap(): { [key: string]: () => void } {
    return {
      'click:.set-age': this.onSetAgeClick  ❌ this will be undefined
    };
  }
}

// ✅ FIX - Arrow function property:
export class UserForm {
  onSetAgeClick = () => { ... }  ⭐ Arrow function

  eventsMap(): { [key: string]: () => void } {
    return {
      'click:.set-age': this.onSetAgeClick  ✅ this is UserForm instance
    };
  }
}
```

**Error 3: Lupa Define Arrow Function Property**

```typescript
// ❌ ERROR - Undefined method:
export class UserForm {
  // onSetAgeClick tidak didefinisikan
}

eventsMap(): { [key: string]: () => void } {
  return {
    'click:.set-age': this.onSetAgeClick  ❌ Error: Method doesn't exist
  };
}

// ✅ FIX - Define property:
export class UserForm {
  onSetAgeClick = (): void => { ... }  ⭐ Define sebagai property
}
```

### Contoh Property Shorthand (ES6):

```typescript
// Property shorthand di object literals:

// ❌ VERBOSE - Menulis key dan value:
const name = "John";
const obj = {
  name: name,
  age: age
};

// ✅ SHORTHAND - Key = variable name:
const name = "John";
const age = 20;
const obj = { name, age };
//            ^^^^
//            Property shorthand

// Di setRandomAge method:
setRandomAge(): void {
  const age = Math.round(Math.random() * 100);

  // Property shorthand:
  this.set({ age });
  //         ^^^^
  //         age: age (shorthand)

  // Equivalent to:
  this.set({ age: age });  // Verbose
}
```

### Contoh Perbandingan Arrow vs Regular Method:

```typescript
export class UserForm {
  constructor(public model: User) {}

  // ❌ REGULAR METHOD - Problematic in events
  onSetAgeClick() {
    console.log(this);  // undefined saat dipanggil oleh event
    this.model.setRandomAge();
  }

  // ✅ ARROW FUNCTION PROPERTY - Works in events
  onSetAgeClickAlt = () => {
    console.log(this);  // UserForm instance ✅
    this.model.setRandomAge();
  }

  // ⚠️ ALTERNATIVE - Manual bind (tidak recommended)
  onSetAgeClickManual() {
    console.log(this);  // Perlu manual bind
    this.model.setRandomAge();
  }

  constructor(public model: User) {
    // Manual bind (verbose)
    this.onSetAgeClickManual = this.onSetAgeClickManual.bind(this);
  }
}
```

## Ringkasan

| Konsep | Penjelasan |
|--------|------------|
| **Model Method** | Logic domain logic diletakkan di Model class |
| **setRandomAge()** | Method di User model untuk generate & set random age |
| **Arrow Function Property** | `handler = () => {}` untuk maintain `this` binding |
| **this Binding** | Arrow functions capture `this` lexically (saat definisi) |
| **Event Handler** | Harus pakai arrow function property untuk eventsMap |
| **Property Shorthand** | `{ age }` sama dengan `{ age: age }` |
| **Re-render Issue** | HTML tidak update karena belum ada re-render logic |

**Key Takeaways:**
1. ✅ `setRandomAge()` method ditambahkan ke User model class
2. ✅ Generate random age dengan `Math.round(Math.random() * 100)`
3. ✅ Set ke model dengan property shorthand: `this.set({ age })`
4. ✅ Event handler harus arrow function property: `onSetAgeClick = () => {}`
5. ✅ Arrow function maintain `this` binding ke class instance
6. ✅ Set random age berhasil (no error)
7. ⏳ HTML tidak update - perlu fitur re-render (next video)

**Complete Flow:**
```
Click Button → Event Triggered → onSetAgeClick() → this.model.setRandomAge() → Model Updated
                                                            ↓
                                                            [AGE CHANGED]
                                                            ↓
                                                            HTML: [NO UPDATE YET]
```

**Context7 Reference - Arrow Functions:**
> Arrow functions capture the `this` where the function is created rather than where it is invoked. This ensures `this` always refers to the intended object, regardless of how the function is called.

**Next Steps:**
- ⏳ Implement re-render saat model change
- ⏳ Listen to model 'change' event
- ⏳ Update HTML saat model berubah
- ⏳ Complete data binding cycle

---

*Video ini menyelesaikan implementasi set random age logic dengan model method dan memperbaiki `this` binding issue dengan arrow function property. Next video akan menambahkan fitur re-render saat model berubah.*
