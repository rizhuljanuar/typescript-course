# Membuat Abstract View Class - Refactoring

## 1. Inti Pembahasan (TL;DR)

Masalah yang dihadapi: `UserForm` class memiliki banyak reusable logic (constructor, bindModel, bindEvents, render) yang seharusnya bisa dipakai oleh view lain. Kita perlu mengekstrak logic ini ke base class yang bisa di-extend oleh semua view types.

Solusi: Buat **abstract class `View`** yang berisi semua reusable logic. `UserForm` akan extend `View` dan hanya perlu mengimplementasi abstract methods (`template()` dan `eventsMap()`) yang spesifik untuk form tersebut. Ini adalah refactoring yang jauh lebih simple dibanding composition approach.

---

## 2. Visualisasi Konsep (Refactoring Process)

### SEBELUM Refactoring: UserForm Standalone

```
┌────────────────────────────────────────────────────────────────────┐
│                  SEBELUM REFACTORING                               │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  UserForm Class (Standalone)                                      │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  ALL LOGIC IN ONE PLACE                                  │    │
│  │                                                          │    │
│  │  PROPERTIES:                                             │    │
│  │  - parent: Element                                       │    │
│  │  - model: User  ◀─────── Tied to User type only          │    │
│  │                                                          │    │
│  │  METHODS:                                                │    │
│  │  + constructor(parent, model)                            │    │
│  │  + bindModel()         ← Reusable logic                  │    │
│  │  + render()            ← Reusable logic                  │    │
│  │  + bindEvents()        ← Reusable logic                  │    │
│  │                                                          │    │
│  │  + template()          ← Custom to UserForm              │    │
│  │  + eventsMap()         ← Custom to UserForm              │    │
│  │  + onSetNameClick()    ← Custom to UserForm              │    │
│  │  + onSetAgeClick()     ← Custom to UserForm              │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  PROBLEMS:                                                         │
│  ❌ Reusable logic terjebak di UserForm                            │
│  ❌ Tidak bisa membuat view lain (UserShow, dll) dengan mudah      │
│  ❌ Harus copy-paste logic untuk setiap view baru                 │
│  ❌ Model type hardcoded ke User (tidak flexible)                 │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### SESUDAH Refactoring: Abstract View Base Class

```
┌────────────────────────────────────────────────────────────────────┐
│                  SESUDAH REFACTORING ✅                            │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  View.ts (Abstract Base Class)                                    │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  ABSTRACT CLASS - Reusable Logic Hub                     │    │
│  │                                                          │    │
│  │  PROPERTIES:                                             │    │
│  │  # parent: Element                                       │    │
│  │  # model: User  ← (Nanti akan di-generics)               │    │
│  │                                                          │    │
│  │  CONCRETE METHODS (Dipindah dari UserForm):              │    │
│  │  + constructor(parent, model) {                          │    │
│  │      super(parent, model);  ← Not applicable di abstract  │    │
│  │      this.bindModel();                                   │    │
│  │    }                                                     │    │
│  │                                                         │    │
│  │  + bindModel(): void       ← Dari UserForm               │    │
│  │    - model.on('change', () => this.render())            │    │
│  │                                                         │    │
│  │  + render(): void          ← Dari UserForm               │    │
│  │    - parent.innerHTML = ''                             │    │
│  │    - const html = this.template()  ← Call abstract      │    │
│  │    - parent.insertAdjacentHTML('afterbegin', html)      │    │
│  │    - this.bindEvents()                                │    │
│  │                                                         │    │
│  │  + bindEvents(): void      ← Dari UserForm               │    │
│  │    - const events = this.eventsMap()  ← Call abstract   │    │
│  │    - Loop dan bind events to DOM                        │    │
│  │                                                         │    │
│  │  ABSTRACT METHODS (Signature only, no implementation):   │    │
│  │  + abstract template(): string;     🔴 MUST IMPLEMENT    │    │
│  │  + abstract eventsMap(): EventsMap;  🔴 MUST IMPLEMENT   │    │
│  └──────────────────────────────────────────────────────────┘    │
│                         ▲                                           │
│                         │ EXTENDS                                   │
│                         │                                           │
│  UserForm.ts (Concrete Derived Class)                              │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  CONCRETE CLASS - UserForm Specific                       │    │
│  │                                                          │    │
│  │  INHERITED from View:                                    │    │
│  │  ✅ parent: Element                                      │    │
│  │  ✅ model: User                                          │    │
│  │  ✅ constructor()        ← Logic dari View                │    │
│  │  ✅ bindModel()          ← Logic dari View                │    │
│  │  ✅ render()             ← Logic dari View                │    │
│  │  ✅ bindEvents()         ← Logic dari View                │    │
│  │                                                          │    │
│  │  IMPLEMENTED ABSTRACT METHODS:                           │    │
│  │  + template(): string {    🔴 IMPLEMENTATION WAJIB        │    │
│  │      return `<div>...</div>`;  (UserForm HTML)           │    │
│  │    }                                                    │    │
│  │                                                         │    │
│  │  + eventsMap(): EventsMap { 🔴 IMPLEMENTASI WAJIB         │    │
│  │      return {                                           │    │
│  │        'click:.set-name': this.onSetNameClick,          │    │
│  │        'click:.set-age': this.onSetAgeClick             │    │
│  │      };                                                 │    │
│  │    }                                                    │    │
│  │                                                         │    │
│  │  CUSTOM METHODS (UserForm Specific):                    │    │
│  │  + onSetNameClick(): void     (Event handler)           │    │
│  │  + onSetAgeClick(): void      (Event handler)           │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  KEUNTUNGAN:                                                       │
│  ✅ Reusable logic terpisah di View base class                    │
│  ✅ UserForm hanya fokus ke UserForm-specific logic               │
│  ✅ Bisa buat view lain dengan mudah (UserShow, dll)              │
│  ✅ Abstract methods enforce implementation                       │
│  ✅ TypeScript akan error jika lupa implement abstract methods    │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### Refactoring Steps Summary

```
STEP-BY-STEP REFACTORING:

┌─────────────────────────────────────────────────────────────────┐
│  STEP 1: Buat File Baru "View.ts"                               │
├─────────────────────────────────────────────────────────────────┤
│  • Create: src/views/View.ts                                    │
│  • Export abstract class View                                   │
└─────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 2: Pindahkan Reusable Logic dari UserForm ke View        │
├─────────────────────────────────────────────────────────────────┤
│  CUT dari UserForm:                                             │
│  ✅ constructor(parent, model) + bindModel()                    │
│  ✅ bindModel() method                                          │
│  ✅ render() method                                             │
│  ✅ bindEvents() method                                         │
│                                                                 │
│  PASTE ke View.ts                                               │
└─────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 3: Tambahkan Abstract Methods ke View                     │
├─────────────────────────────────────────────────────────────────┤
│  Di View.ts, tambahkan:                                         │
│  🔴 abstract template(): string;                                │
│  🔴 abstract eventsMap(): EventsMap;                            │
│                                                                 │
│  Tujuan: Derived class MUST implement ini                       │
└─────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 4: Update UserForm untuk Extend View                      │
├─────────────────────────────────────────────────────────────────┤
│  Di UserForm.ts:                                                │
│  • Import View dari './View'                                    │
│  • Ubah: class UserForm extends View                            │
│  • Hapus constructor, bindModel, render, bindEvents             │
│  • Pastikan template() dan eventsMap() implemented               │
└─────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 5: Test dan Verifikasi                                    │
├─────────────────────────────────────────────────────────────────┤
│  • Pastikan tidak ada TypeScript errors                         │
│  • Test aplikasi di browser                                     │
│  • Verifikasi semua functionality masih bekerja                │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Membuat File View.ts

Buat file baru untuk abstract base class:

```typescript
// File: src/views/View.ts

// Import User sementara (nanti akan diganti generics)
import { User } from '../models/User';

/**
 * Abstract base class untuk semua View types
 * Berisi reusable logic untuk rendering dan event binding
 */
export abstract class View {
  /**
   * Constructor
   * @param parent - DOM element untuk me-mount view
   * @param model - User model yang akan di-bind
   */
  constructor(
    public parent: Element,
    public model: User
  ) {
    this.bindModel();
  }

  /**
   * Bind model changes ke auto-render
   * Dipanggil otomatis di constructor
   */
  bindModel(): void {
    this.model.on('change', () => {
      this.render();
    });
  }

  /**
   * Render view ke DOM
   * Logic ini SAMA untuk semua view types
   */
  render(): void {
    // Clear parent
    this.parent.innerHTML = '';

    // Get template dari derived class
    const template = this.template();

    // Insert ke DOM
    this.parent.insertAdjacentHTML('afterbegin', template);

    // Bind events
    this.bindEvents();
  }

  /**
   * Bind events ke DOM elements
   * Logic ini SAMA untuk semua view types
   */
  bindEvents(): void {
    const eventsMap = this.eventsMap();

    for (let eventKey in eventsMap) {
      const [eventName, eventSelector] = eventKey.split(':');

      this.parent
        .querySelectorAll(eventSelector)
        .forEach(element => {
          element.addEventListener(eventName, eventsMap[eventKey]);
        });
    }
  }

  // ==========================================
  // ABSTRACT METHODS
  // ==========================================

  /**
   * Return HTML template string
   * Derived class MUST implement ini
   */
  abstract template(): string;

  /**
   * Return events mapping object
   * Format: { 'eventType:selector': handlerFunction }
   * Derived class MUST implement ini
   */
  abstract eventsMap(): { [key: string]: () => void };
}
```

---

### Langkah 2: Update UserForm untuk Extend View

Sekarang kita refactor `UserForm` untuk extend abstract `View`:

```typescript
// File: src/views/UserForm.ts

// Import abstract View class
import { View } from './View';
import { User } from '../models/User';

/**
 * UserForm View
 * Extend abstract View dan implement abstract methods
 */
export class UserForm extends View {
  /**
   * Constructor sekarang di-handle oleh View base class
   * Kita tidak perlu define constructor di sini!
   *
   * View's constructor akan:
   * 1. Terima parent dan model
   * 2. Panggil bindModel()
   */

  // ==========================================
  // IMPLEMENT ABSTRACT METHODS (Required)
  // ==========================================

  /**
   * Template untuk user form
   * Required oleh abstract View class
   */
  template(): string {
    return `
      <div class="user-form">
        <h1>User Details</h1>
        <div>Name: ${this.model.get('name')}</div>
        <div>Age: ${this.model.get('age')}</div>

        <div>
          <h3>Change Name</h3>
          <input
            class="name-input"
            type="text"
            placeholder="Enter new name"
          />
          <button class="set-name">Set Name</button>
        </div>

        <div>
          <h3>Set Random Age</h3>
          <button class="set-random-age">Set Random Age</button>
        </div>
      </div>
    `;
  }

  /**
   * Events mapping untuk user form
   * Required oleh abstract View class
   */
  eventsMap(): { [key: string]: () => void } {
    return {
      'click:.set-name': this.onSetNameClick,
      'click:.set-random-age': this.onSetRandomAgeClick,
    };
  }

  // ==========================================
  // CUSTOM METHODS (UserForm Specific)
  // ==========================================

  /**
   * Handler untuk button "Set Name"
   */
  onSetNameClick = (): void => {
    const input = this.parent.querySelector('.name-input') as HTMLInputElement;

    if (!input) {
      console.error('Input not found!');
      return;
    }

    const name = input.value;

    if (!name.trim()) {
      console.warn('Name tidak boleh kosong!');
      return;
    }

    this.model.set({ name });
    console.log(`✅ Name updated ke: ${name}`);
  }

  /**
   * Handler untuk button "Set Random Age"
   */
  onSetRandomAgeClick = (): void => {
    const age = Math.round(Math.random() * 100);
    this.model.set({ age });
    console.log(`✅ Age updated ke: ${age}`);
  }
}
```

---

### Langkah 3: Menggunakan View di Aplikasi

```typescript
// File: src/index.ts

import { User } from './models/User';
import { UserForm } from './views/UserForm';

// Setup root element
const root = document.getElementById('root');

if (!root) {
  throw new Error('Root element tidak ditemukan!');
}

// Buat instance User
const user = User.buildUser({
  name: 'John Doe',
  age: 30
});

// Buat instance UserForm
// Constructor di-handle oleh View base class
const userForm = new UserForm(root, user);

// Render form
userForm.render();

console.log('✅ Aplikasi berhasil diinisialisasi!');
```

---

### Langkah 4: Membuat View Lain (Contoh UserShow)

Sekarang kita bisa dengan mudah membuat view lain:

```typescript
// File: src/views/UserShow.ts

import { View } from './View';
import { User } from '../models/User';

/**
 * UserShow View - Display user info tanpa form
 */
export class UserShow extends View {
  /**
   * Template untuk user show
   * BERBEDA dari UserForm template
   */
  template(): string {
    return `
      <div class="user-show">
        <div class="profile-card">
          <h1>👤 User Profile</h1>
          <div class="info">
            <p><strong>Name:</strong> ${this.model.get('name')}</p>
            <p><strong>Age:</strong> ${this.model.get('age')}</p>
          </div>
          <button class="back-button">Back to Form</button>
        </div>
      </div>
    `;
  }

  /**
   * Events mapping untuk user show
   * BERBEDA dari UserForm events
   */
  eventsMap(): { [key: string]: () => void } {
    return {
      'click:.back-button': this.onBackClick,
    };
  }

  // ==========================================
  // CUSTOM METHODS (UserShow Specific)
  // ==========================================

  onBackClick = (): void => {
    console.log('Back button clicked!');
    // Navigate back to form
  }
}
```

**Penggunaan:**

```typescript
// Bisa dengan mudah switch antar views
import { UserForm } from './views/UserForm';
import { UserShow } from './views/UserShow';

// Gunakan UserForm
const userForm = new UserForm(root, user);
userForm.render();

// Atau gunakan UserShow (ganti-ganti view dengan mudah!)
const userShow = new UserShow(root, user);
userShow.render();
```

---

### Perbandingan: Sebelum vs Sesudah Refactoring

| Aspek | SEBELUM (UserForm Standalone) | SESUDAH (UserForm extends View) |
|-------|------------------------------|--------------------------------|
| **Reusable Logic** | Terjebak di UserForm | Di View base class ✅ |
| **Buat View Baru** | Copy-paste logic | Extend View, implement abstract methods ✅ |
| **Constructor** | Manual define | Otomatis dari View ✅ |
| **render()** | Manual define | Otomatis dari View ✅ |
| **bindEvents()** | Manual define | Otomatis dari View ✅ |
| **bindModel()** | Manual define | Otomatis dari View ✅ |
| **Code Duplication** | Tinggi ❌ | Rendah ✅ |
| **Type Safety** | Partial | Full (abstract enforcement) ✅ |
| **Maintainability** | Sulit ❌ | Mudah ✅ |

---

### Penjelasan Abstract Methods

**Apa itu Abstract Method?**

```typescript
// Di View.ts
abstract class View {
  // 🔴 ABSTRACT METHOD: Hanya signature, TIDAK ada implementation
  abstract template(): string;

  // ❌ BUKAN abstract method: Ada implementation
  render(): void {
    const html = this.template();  // Call abstract method
    // ... implementation
  }
}
```

**Karakteristik:**
1. ✅ Hanya define signature (nama method, parameters, return type)
2. ✅ TIDAK ada implementation (body kosong / tidak ada)
3. ✅ Derived class MUST implement abstract methods
4. ✅ TypeScript akan error jika derived class lupa implement

**Referensi TypeScript (Context7):**

```typescript
// Dari TypeScript Handbook
abstract class Department {
  constructor(public name: string) {}

  printName(): void {
    console.log("Department: " + this.name);
  }

  // 🔴 Abstract method - MUST be implemented
  abstract printMeeting(): void;
}

class AccountingDepartment extends Department {
  constructor() {
    super("Accounting");
  }

  // ✅ MUST implement abstract method
  printMeeting(): void {
    console.log("Meeting every Monday at 10am");
  }

  // ✅ Bisa tambah additional methods
  generateReports(): void {
    console.log("Generating reports...");
  }
}

// ❌ ERROR: Cannot create instance of abstract class
// const dept = new Department("General");

// ✅ OK: Create instance of concrete class
const accounting = new AccountingDepartment();
accounting.printName();    // Method dari base class
accounting.printMeeting(); // Method yang di-implementasi
```

---

### Events Map Type Signature

Type signature untuk `eventsMap()` agak kompleks:

```typescript
eventsMap(): { [key: string]: () => void } {
  return {
    'click:.button': this.handler,
    'mouseenter:.div': this.onHover,
  };
}
```

**Penjelasan Type:**
- `{ [key: string]: () => void }` → Object dengan:
  - Keys: `string` (event selector seperti "click:.button")
  - Values: `() => void` (function yang tidak return apa-apa)

**Bisa juga pakai type alias:**

```typescript
// Type alias untuk readability
type EventsMap = { [key: string]: () => void };

abstract class View {
  abstract eventsMap(): EventsMap;
}
```

---

## 4. Bedah Kode & Error

### Error yang Mungkin Terjadi

#### Error 1: Non-abstract class does not implement inherited abstract member

```typescript
// ❌ ERROR: Lupa implement abstract method
class UserForm extends View {
  template(): string {
    return `<div>...</div>`;
  }

  // ❌ Lupa implement eventsMap()
}
```

**Error Message:**
```
Non-abstract class 'UserForm' does not implement inherited abstract
member 'eventsMap' from class 'View'.
```

**Solusi:**
```typescript
// ✅ IMPLEMENT semua abstract methods
class UserForm extends View {
  template(): string {
    return `<div>...</div>`;
  }

  eventsMap(): { [key: string]: () => void } {
    return { 'click:.button': this.onClick };
  }
}
```

---

#### Error 2: Cannot create an instance of an abstract class

```typescript
// ❌ ERROR: Coba instantiate View langsung
const view = new View(root, user);
```

**Error Message:**
```
Cannot create an instance of an abstract class.
```

**Solusi:**
```typescript
// ✅ Gunakan concrete derived class
const userForm = new UserForm(root, user);  // ✅ OK
userForm.render();
```

---

#### Error 3: Property 'model' does not exist

```typescript
// ❌ ERROR: Model private/protected
abstract class View {
  constructor(
    public parent: Element,
    private model: User  // ❌ private
  ) {}
}

class UserForm extends View {
  template(): string {
    return `${this.model.get('name')}`;  // ❌ Error
  }
}
```

**Solusi:**
```typescript
// ✅ Pastikan model public atau protected
abstract class View {
  constructor(
    public parent: Element,
    public model: User  // ✅ public
  ) {}
}

class UserForm extends View {
  template(): string {
    return `${this.model.get('name')}`;  // ✅ OK
  }
}
```

---

#### Error 4: Type mismatch pada eventsMap return value

```typescript
// ❌ ERROR: Return type salah
class UserForm extends View {
  eventsMap(): string {  // ❌ Salah return type
    return 'click:.button';
  }
}
```

**Solusi:**
```typescript
// ✅ Correct return type
class UserForm extends View {
  eventsMap(): { [key: string]: () => void } {
    return {
      'click:.button': this.onClick
    };
  }
}
```

---

## 5. Kesimpulan

**Apa yang Kita Pelajari:**

1. **Refactoring Process:** Cara mengekstrak reusable logic dari concrete class ke abstract base class
2. **Abstract Class Creation:** Membuat `View.ts` dengan concrete + abstract methods
3. **Inheritance Setup:** Derived class extend base class dengan `extends` keyword
4. **Abstract Methods:** Methods yang WAJIB di-implementasi oleh derived classes
5. **Type Safety:** TypeScript enforces abstract method implementation at compile-time
6. **Code Reusability:** Sekali View base class dibuat, mudah buat view baru

**Langkah Refactoring:**
1. ✅ Buat file `View.ts` dengan abstract class
2. ✅ Pindahkan reusable logic dari `UserForm` ke `View`
3. ✅ Tambah abstract methods (`template()`, `eventsMap()`)
4. ✅ Update `UserForm` untuk extend `View`
5. ✅ Implement abstract methods di `UserForm`
6. ✅ Test dan verify semua functionality

**Konsep Kunci:**
- `abstract class` → Base class dengan reusable logic + abstract methods
- `abstract method` → Method signature tanpa implementation, WAJIB override
- `extends` keyword → Mewarisi logic dari base class
- TypeScript compiler enforces implementation → Compile-time safety
- Reusable logic terpusat di satu tempat → DRY principle

**Keuntungan Refactoring:**
- ✅ Code lebih maintainable
- ✅ Mudah buat view baru
- ✅ Less code duplication
- ✅ Type safety dengan abstract enforcement
- ✅ Clear separation between reusable dan custom logic

**Next Up:** View base class sudah jadi tapi masih hardcoded ke `User` type. Di video berikutnya, kita akan mengubah `View` menjadi **generic class** sehingga bisa bekerja dengan ANY model type!

---

## Referensi Tambahan (TypeScript)

Dari dokumentasi resmi TypeScript (Context7):

### 1. Abstract Class Syntax

```typescript
abstract class Base {
  abstract methodName(): returnType;  // Abstract method
  concreteMethod() {
    // Implementation
  }
}

class Derived extends Base {
  methodName(): returnType {
    // Must implement
  }
}
```

### 2. Extending Abstract Classes

```typescript
abstract class Animal {
  abstract makeSound(): void;
  move(): void {
    console.log('Moving...');
  }
}

class Dog extends Animal {
  makeSound(): void {
    console.log('Woof!');
  }
}

const dog = new Dog();
dog.makeSound(); // Woof!
dog.move();      // Moving...
```

### 3. Type Signatures untuk Complex Objects

```typescript
// Object dengan string keys dan function values
type EventsMap = {
  [key: string]: () => void
};

// Atau langsung di method signature
eventsMap(): { [key: string]: () => void } {
  return {
    'click:.button': this.handler
  };
}
```

### 4. Constructor di Derived Classes

```typescript
abstract class Base {
  constructor(public value: number) {}
}

class Derived extends Base {
  constructor(value: number) {
    super(value);  // MUST call super()
  }
}
```

### 5. Abstract Class Constraints

```typescript
// ❌ Cannot instantiate abstract class
const view = new View(root, model);

// ✅ Can instantiate concrete class
const userForm = new UserForm(root, model);

// ✅ Can reference abstract type
let view: View = new UserForm(root, model);
view.render(); // OK (concrete method dari base)
```
