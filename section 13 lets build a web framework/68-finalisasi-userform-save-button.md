# Finalisasi UserForm & Save Button

## 1. Inti Pembahasan (TL;DR)

Masalah yang dihadapi: `UserForm` masih menampilkan elemen yang seharusnya ada di view lain (seperti `<h1>` yang seharusnya di `UserShow`). Kita perlu membersihkan `UserForm` dan menambahkan fitur **Save** untuk menyimpan model ke server.

Solusi: Hapus elemen yang tidak perlu dari template `UserForm` (hapus `<h1>`, username display, age display). Tambahkan placeholder pada input field yang menampilkan nama user saat ini. Tambahkan "Save User" button yang memanggil `this.model.save()` untuk persist data ke server via HTTP POST/PUT request.

---

## 2. Visualisasi Konsep (CRUD Operations)

### UserForm vs UserShow Separation

```
┌────────────────────────────────────────────────────────────────────┐
│               USERFORM VS USERSHOW SEPARATION                      │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  UserForm.ts (EDIT MODE)                                          │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  <div class="user-form">                               │    │
│  │    ❌ Tidak ada <h1> (ada di UserShow)                 │    │
│  │    ❌ Tidak ada display name/age (ada di UserShow)      │    │
│  │                                                         │    │
│  │    ✅ Input field dengan placeholder                    │    │
│  │    <input                                               │    │
│  │      class="name-input"                                │    │
│  │      placeholder="${this.model.get('name')}"  ◀─────┐   │    │
│  │    />                                                │   │    │
│  │                                                      │   │    │
│  │    ✅ Action buttons:                                 │   │    │
│  │    <button class="set-name">Set Name</button>        │   │    │
│  │    <button class="set-random-age">Set Age</button>   │   │    │
│  │    <button class="save-model">Save User</button> ◀───┼───┼────┘
│  │  </div>                                               │   │
│  └──────────────────────────────────────────────────────────┘   │
│      │                                                          │
│      │ Placeholder = current name                             │
│      │ (User langsung tahu nama yang sedang diedit)           │
│      │                                                          │
│  UserShow.ts (DISPLAY MODE)                                     │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  <div class="user-show">                                │    │
│  │    ✅ <h1>User Profile</h1>                            │    │
│  │    ✅ <div>Name: ${this.model.get('name')}</div>       │    │
│  │    ✅ <div>Age: ${this.model.get('age')}</div>          │    │
│  │                                                         │    │
│  │    ✅ Action buttons:                                   │    │
│  │    <button class="edit">Edit User</button>             │    │
│  │  </div>                                                │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  SEPARATION OF CONCERNS:                                          │
│  • UserForm → Edit mode (input, update, save)                    │
│  • UserShow → Display mode (show details, read-only)              │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### Save Flow: Model Persistence

```
┌────────────────────────────────────────────────────────────────────┐
│                    SAVE FLOW: CLIENT → SERVER                       │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  USER INTERACTION                                                   │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  User mengisi form:                                       │    │
│  │  1. Input field: "John Doe"                               │    │
│  │  2. Click "Set Name" → Update model secara local          │    │
│  │  3. Click "Save User" → Trigger save to server            │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  USERFORM CLICK HANDLER                                            │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  eventsMap(): {                                          │    │
│  │    'click:.save-model': this.onSaveClick                 │    │
│  │  }                                                      │    │
│  │                                                         │    │
│  │  onSaveClick = (): void => {                            │    │
│  │    this.model.save();  ◀─────── TRIGGER SAVE            │    │
│  │  }                                                      │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  MODEL.SAVE() METHOD                                               │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  class Model<T extends HasId> {                         │    │
│  │    save(): void {                                       │    │
│  │      const id = this.get('id');                         │    │
│  │                                                         │    │
│  │      if (id) {                                          │    │
│  │        // UPDATE existing record                        │    │
│  │        // PUT request to /users/{id}                    │    │
│  │      } else {                                           │    │
│  │        // CREATE new record                             │    │
│  │        // POST request to /users                        │    │
│  │      }                                                  │    │
│  │    }                                                    │    │
│  │  }                                                      │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  HTTP REQUEST                                                      │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  CASE 1: CREATE (POST)                                   │    │
│  │  • User TANPA id → POST /users                           │    │
│  │  • Body: { name: "John Doe", age: 30 }                   │    │
│  │  • Server assigns id: 7                                  │    │
│  │  • Response: { id: 7, name: "John Doe", age: 30 }        │    │
│  │                                                         │    │
│  │  CASE 2: UPDATE (PUT)                                   │    │
│  │  • User DENGAN id → PUT /users/7                         │    │
│  │  • Body: { name: "Jane Doe", age: 25 }                   │    │
│  │  • Server updates record id: 7                           │    │
│  │  • Response: { id: 7, name: "Jane Doe", age: 25 }       │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  SERVER RESPONSE & MODEL UPDATE                                   │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  Server:                                                 │    │
│  │  • Save data to db.json                                 │    │
│  │  • Return updated user object with id                   │    │
│  │                                                         │    │
│  │  Model.update(response):                                │    │
│  │  • Update local data dengan response dari server        │    │
│  │  • Trigger 'change' event                               │    │
│  │                                                         │    │
│  │  View:                                                   │    │
│  │  • bindModel listener detects 'change'                  │    │
│  │  • Auto re-render view with updated data                │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### Template String Interpolation

```
┌────────────────────────────────────────────────────────────────────┐
│              TEMPLATE STRING INTERPOLATION                          │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  SYNTAX:                                                           │
│  `text ${expression} more text`                                    │
│     │                                                              │
│     └─→ Backticks (`) untuk template literals                      │
│         ${} untuk string interpolation                              │
│                                                                    │
│  CONTOH:                                                           │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  const name = "John";                                   │    │
│  │  const age = 30;                                        │    │
│  │                                                         │    │
│  │  // Template literal with interpolation                 │    │
│  │  const message = `Hello, ${name}! You are ${age}`;     │    │
│  │  // Result: "Hello, John! You are 30"                  │    │
│  │                                                         │    │
│  │  // Bisa juga panggil methods                          │    │
│  │  const html = `<div>Name: ${this.model.get('name')}</div>`; │  │
│  │  // Result: "<div>Name: John</div>"                     │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  DI USERFORM:                                                      │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  template(): string {                                   │    │
│  │    return `                                             │    │
│  │      <input                                            │    │
│  │        class="name-input"                               │    │
│  │        placeholder="${this.model.get('name')}"  ◀──────┐ │    │
│  │      />                                               │ │    │
│  │    `;                                                 │ │    │
│  │  }                                                    │ │    │
│  │      │                                                │ │    │
│  │      └─→ Interpolation: ${this.model.get('name')}     │ │    │
│  │          mengambil current name dari model             │ │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Bersihkan Template UserForm

Hapus elemen yang tidak seharusnya ada di UserForm:

```typescript
// File: src/views/UserForm.ts

export class UserForm extends View<User, UserProps> {
  template(): string {
    return `
      <div class="user-form">
        <!-- ❌ HAPUS: <h1> harusnya di UserShow -->
        <!-- <h1>User Details</h1> -->

        <!-- ❌ HAPUS: Display name/age harusnya di UserShow -->
        <!-- <div>Name: ${this.model.get('name')}</div> -->
        <!-- <div>Age: ${this.model.get('age')}</div> -->

        <!-- ✅ INPUT SECTION -->
        <div>
          <h3>Change Name</h3>
          <input
            class="name-input"
            type="text"
            placeholder="${this.model.get('name')}"  // ← Akan ditambah
          />
          <button class="set-name">Set Name</button>
        </div>

        <!-- ✅ AGE SECTION -->
        <div>
          <h3>Set Random Age</h3>
          <button class="set-random-age">Set Random Age</button>
        </div>

        <!-- ✅ SAVE SECTION (Akan ditambah) -->
        <!-- <button class="save-model">Save User</button> -->
      </div>
    `;
  }

  eventsMap(): { [key: string]: () => void } {
    return {
      'click:.set-name': this.onSetNameClick,
      'click:.set-random-age': this.onSetRandomAgeClick,
      // 'click:.save-model': this.onSaveClick  // ← Akan ditambah
    };
  }
}
```

**Penjelasan:**
- UserForm fokus ke **EDIT mode** (input, update, save)
- UserShow akan menangani **DISPLAY mode** (show details)
- Separation of concerns: Setiap view punya tanggung jawab spesifik

---

### Langkah 2: Tambahkan Placeholder pada Input Field

Gunakan template literal interpolation untuk menampilkan current name:

```typescript
// File: src/views/UserForm.ts

export class UserForm extends View<User, UserProps> {
  template(): string {
    return `
      <div class="user-form">
        <div>
          <h3>Change Name</h3>
          <input
            class="name-input"
            type="text"
            placeholder="${this.model.get('name')}"  // ← TEMPLATE INTERPOLATION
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

  // ... rest of implementation
}
```

**Referensi TypeScript (Context7):**
```typescript
// Template literal dengan interpolation
let fullName: string = `Bob Bobbington`;
let age: number = 37;

let sentence: string = `Hello, my name is ${fullName}.
I'll be ${age + 1} years old next month.`;

// Template literal support multi-line strings
// dan embedded expressions menggunakan ${}
```

**Penjelasan Template Literals:**
- **Backticks (`)** → Gunakan backticks, bukan single/double quotes
- **`${expression}`** → Interpolate expressions langsung di string
- **Multi-line support** → Bisa break lines tanpa `\n`
- **Expression support** → Bisa panggil methods, arithmetic, dll

---

### Langkah 3: Tambahkan Save Button ke Template

Tambahkan button untuk save model:

```typescript
// File: src/views/UserForm.ts

export class UserForm extends View<User, UserProps> {
  template(): string {
    return `
      <div class="user-form">
        <div>
          <h3>Change Name</h3>
          <input
            class="name-input"
            type="text"
            placeholder="${this.model.get('name')}"
          />
          <button class="set-name">Set Name</button>
        </div>

        <div>
          <h3>Set Random Age</h3>
          <button class="set-random-age">Set Random Age</button>
        </div>

        <!-- ✅ SAVE BUTTON -->
        <div>
          <button class="save-model">Save User</button>
        </div>
      </div>
    `;
  }

  eventsMap(): { [key: string]: () => void } {
    return {
      'click:.set-name': this.onSetNameClick,
      'click:.set-random-age': this.onSetRandomAgeClick,
      'click:.save-model': this.onSaveClick  // ← Tambah event handler
    };
  }
}
```

---

### Langkah 4: Implement Event Handler untuk Save

Tambahkan arrow function handler untuk save:

```typescript
// File: src/views/UserForm.ts

export class UserForm extends View<User, UserProps> {
  // ... existing methods

  /**
   * Handler untuk "Save User" button
   * Persist model ke server via model.save()
   */
  onSaveClick = (): void => {
    // Panggil save() pada model
    // Ini akan trigger HTTP POST (create) atau PUT (update)
    this.model.save();

    console.log('✅ Saving user to server...');
  }

  // ... other methods
}
```

**Kenapa Arrow Function?**
```typescript
// ❌ SALAH: Method biasa - this context bisa hilang
class UserForm {
  onSaveClick(): void {
    this.model.save();  // ❌ 'this' mungkin undefined
  }
}

// ✅ BENAR: Arrow function - this context terjaga
class UserForm {
  onSaveClick = (): void => {
    this.model.save();  // ✅ 'this' merujuk ke UserForm instance
  }
}
```

**Referensi TypeScript (Context7):**
```typescript
// Arrow function untuk method binding
class Handler {
  info: string;

  // Arrow function property - otomatis bind this
  onClickGood = (e: Event) => {
    this.info = e.message;  // ✅ 'this' terjaga
  };

  // Method biasa - this context bisa hilang
  onClickBad(e: Event) {
    this.info = e.message;  // ❌ 'this' mungkin undefined
  }
}
```

---

### Langkah 5: Model.save() Method Implementation

Method save() harus sudah ada di Model class:

```typescript
// File: src/models/Model.ts

export class Model<T extends HasId> {
  constructor(private data: T) {}

  get<K extends keyof T>(key: K): T[K] {
    return this.data[key];
  }

  set(value: T): void {
    Object.assign(this.data, value);
    this.trigger('change');
  }

  /**
   * Save model ke server
   * - POST request jika tidak ada id (create)
   * - PUT request jika ada id (update)
   */
  save(): void {
    const id = this.get('id');

    if (id) {
      // UPDATE existing record
      // PUT /users/{id}
      axios.put(`/users/${id}`, this.data)
        .then(response => {
          // Update local data dengan response dari server
          Object.assign(this.data, response.data);
          this.trigger('change');
          console.log('✅ User updated:', response.data);
        })
        .catch(error => {
          console.error('❌ Update failed:', error);
        });
    } else {
      // CREATE new record
      // POST /users
      axios.post('/users', this.data)
        .then(response => {
          // Server akan assign id
          Object.assign(this.data, response.data);
          this.trigger('change');
          console.log('✅ User created:', response.data);
        })
        .catch(error => {
          console.error('❌ Create failed:', error);
        });
    }
  }

  on(eventName: string, callback: Callback): void {
    // ... event listener logic
  }

  trigger(eventName: string): void {
    // ... event trigger logic
  }
}
```

**Penjelasan Save Flow:**
1. **Check id:** Jika model punya `id` → UPDATE, jika tidak → CREATE
2. **HTTP Request:**
   - CREATE → `POST /users` dengan body data
   - UPDATE → `PUT /users/{id}` dengan body data
3. **Server Response:** Server return updated user object dengan `id`
4. **Update Local:** Update `this.data` dengan response dari server
5. **Trigger Event:** Trigger `'change'` event untuk auto re-render view

---

## 4. Bedah Kode & Error

### Kode Lengkap: UserForm Final

```typescript
// File: src/views/UserForm.ts

import { View } from './View';
import { User, UserProps } from '../models/User';

/**
 * UserForm View
 * Untuk EDIT mode user (input, update, save)
 */
export class UserForm extends View<User, UserProps> {
  // ==========================================
  // TEMPLATE
  // ==========================================

  template(): string {
    return `
      <div class="user-form">
        <!-- NAME SECTION -->
        <div>
          <h3>Change Name</h3>
          <input
            class="name-input"
            type="text"
            placeholder="${this.model.get('name')}"
          />
          <button class="set-name">Set Name</button>
        </div>

        <!-- AGE SECTION -->
        <div>
          <h3>Set Random Age</h3>
          <button class="set-random-age">Set Random Age</button>
        </div>

        <!-- SAVE SECTION -->
        <div>
          <button class="save-model">Save User</button>
        </div>
      </div>
    `;
  }

  // ==========================================
  // EVENTS MAP
  // ==========================================

  eventsMap(): { [key: string]: () => void } {
    return {
      'click:.set-name': this.onSetNameClick,
      'click:.set-random-age': this.onSetRandomAgeClick,
      'click:.save-model': this.onSaveClick,
    };
  }

  // ==========================================
  // EVENT HANDLERS
  // ==========================================

  /**
   * Set name dari input field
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

    // Update model secara local
    this.model.set({ name });
    console.log(`✅ Name updated: ${name}`);
  }

  /**
   * Set random age
   */
  onSetRandomAgeClick = (): void => {
    const age = Math.round(Math.random() * 100);

    // Update model secara local
    this.model.set({ age });
    console.log(`✅ Age updated: ${age}`);
  }

  /**
   * Save user ke server
   * Ini akan trigger HTTP POST atau PUT
   */
  onSaveClick = (): void => {
    console.log('💾 Saving user to server...');

    // Panggil save() pada model
    // Model akan handle POST vs PUT berdasarkan ada/tidak id
    this.model.save();

    // Note: Setelah save selesai, model akan trigger 'change' event
    // Yang akan menyebabkan view re-render otomatis
  }
}
```

---

### Error yang Mungkin Terjadi

#### Error 1: Property 'name' does not exist on type 'UserProps'

```typescript
// ❌ ERROR: Type error di template interpolation
template(): string {
  return `
    <input placeholder="${this.model.get('name')}" />
  `;
}
```

**Solusi:**
```typescript
// ✅ SOLUSI: Pastikan UserProps punya property 'name'
interface UserProps extends HasId {
  name?: string;  // ← Pastikan ini ada
  age?: number;
}
```

---

#### Error 2: Cannot read property 'get' of undefined

```typescript
// ❌ ERROR: model belum di-initialize
constructor(public parent: Element) {
  // Lupa pass model parameter
  this.model.get('name');  // ❌ Error: model is undefined
}
```

**Solusi:**
```typescript
// ✅ SOLUSI: Pastikan model di-pass ke constructor
constructor(public parent: Element, public model: User) {
  super(parent, model);  // ← Pass model ke parent constructor
}

// Atau jika extends View:
class UserForm extends View<User, UserProps> {
  // Constructor otomatis dari View
  // Tidak perlu define constructor lagi
}
```

---

#### Error 3: 'this' context hilang di event handler

```typescript
// ❌ ERROR: Method biasa - this context hilang
class UserForm {
  onSaveClick(): void {
    this.model.save();  // ❌ 'this' mungkin undefined
  }

  eventsMap() {
    return {
      'click:.save-model': this.onSaveClick  // ❌ Context hilang
    };
  }
}
```

**Solusi:**
```typescript
// ✅ SOLUSI: Gunakan arrow function
class UserForm {
  onSaveClick = (): void => {  // ← Arrow function property
    this.model.save();  // ✅ 'this' terjaga
  }

  eventsMap() {
    return {
      'click:.save-model': this.onSaveClick  // ✅ Context OK
    };
  }
}
```

---

#### Error 4: Template literal tidak ter-interpolate

```typescript
// ❌ ERROR: Pakai single/double quotes bukan backticks
template(): string {
  return '<input placeholder="${this.model.get('name')}" />';
  // Hasil: "${this.model.get('name')}" → Literal string!
}
```

**Solusi:**
```typescript
// ✅ SOLUSI: Gunakan backticks (`) untuk template literals
template(): string {
  return `<input placeholder="${this.model.get('name')}" />`;
  // Hasil: "John" (actual value dari model)
}
```

---

### Testing UserForm

**Test 1: Placeholder Shows Current Name**
```typescript
// Setup
const user = User.buildUser({ name: 'John Doe', age: 30 });
const userForm = new UserForm(root, user);
userForm.render();

// Expected:
// Input field punya placeholder "John Doe"

// Test
const input = root.querySelector('.name-input') as HTMLInputElement;
console.log(input.placeholder);  // "John Doe" ✅
```

**Test 2: Save Button Triggers Model Save**
```typescript
// Setup
const user = User.buildUser({ name: 'Jane', age: 25 });
const userForm = new UserForm(root, user);
userForm.render();

// Mock model.save()
let saveCalled = false;
user.model.save = () => {
  saveCalled = true;
  console.log('✅ save() called');
};

// Test click
const saveButton = root.querySelector('.save-model') as HTMLButtonElement;
saveButton.click();

// Expected:
// saveCalled = true ✅
```

**Test 3: Network Request Occurs**
```typescript
// Setup
const user = User.buildUser({ name: 'Test', age: 20 });
const userForm = new UserForm(root, user);
userForm.render();

// Open Network tab di browser DevTools
// Click "Save User" button

// Expected:
// POST request ke /users dengan body { name: "Test", age: 20 }
// Server assigns id (misal: 7)
// Response: { id: 7, name: "Test", age: 20 }
// Model updated dengan id ✅
```

---

## 5. Kesimpulan

**Apa yang Kita Pelajari:**

1. **Template Cleanup:** Hapus elemen yang tidak perlu dari UserForm (separation of concerns)
2. **Template Literals:** Menggunakan backticks (`) dan interpolation `${}` untuk dynamic strings
3. **Placeholder Attribute:** Menampilkan current value di input field sebagai hint
4. **Arrow Functions:** Menggunakan arrow function properties untuk event handlers (this context)
5. **Model Persistence:** Memanggil `model.save()` untuk persist data ke server
6. **HTTP Methods:** POST untuk create, PUT untuk update

**Langkah Implementasi:**
1. ✅ Hapus `<h1>`, name display, age display dari template
2. ✅ Tambah placeholder dengan interpolation: `${this.model.get('name')}`
3. ✅ Tambah save button dengan class `save-model`
4. ✅ Add event handler: `onSaveClick` sebagai arrow function
5. ✅ Panggil `this.model.save()` di handler
6. ✅ Test save functionality di browser DevTools Network tab

**Konsep Kunci:**
- **Template Literals:** Backticks + interpolation untuk dynamic strings
- **Arrow Functions:** Auto-binding untuk event handlers
- **Model.save():** Method untuk persist model ke server
- **HTTP POST vs PUT:** POST untuk create (tanpa id), PUT untuk update (dengan id)
- **Separation of Concerns:** UserForm (edit) vs UserShow (display)

**Referensi TypeScript (Context7):**
- Template literal strings untuk interpolation
- Arrow functions untuk this context preservation
- Event handler patterns dalam classes
- Type-safe event handler implementations

**Next Up:** Dengan UserForm sudah complete dan berfungsi dengan save button, kita sekarang siap untuk membuat **UserShow** view dan mulai bekerja pada **Nested Views** - menempatkan view di dalam view lain!

---

## Referensi Tambahan (TypeScript)

Dari dokumentasi resmi TypeScript (Context7):

### 1. Template Literals

```typescript
// Basic template literal
let name = "John";
let greeting = `Hello, ${name}!`;

// Multi-line template literal
let html = `
  <div>
    <h1>${name}</h1>
  </div>
`;

// Expression interpolation
let a = 10;
let b = 20;
let sum = `The sum is ${a + b}`;  // "The sum is 30"
```

### 2. Arrow Functions untuk Event Handlers

```typescript
class MyClass {
  // Arrow function property - auto bind this
  handleClick = () => {
    console.log(this);  // ✅ This refers to MyClass instance
  };

  // Method biasa - this bisa hilang
  handleClickBad() {
    console.log(this);  // ❌ This might be undefined
  }
}
```

### 3. Type-Safe Event Handlers

```typescript
class Button {
  onClick: (e: MouseEvent) => void;

  constructor() {
    // Arrow function untuk type-safe event handler
    this.onClick = (e: MouseEvent) => {
      console.log('Button clicked at:', e.clientX, e.clientY);
    };
  }
}
```

### 4. Template Literal Types

```typescript
// Template literal types (TypeScript 4.1+)
type World = "world";
type Greeting = `hello ${World}`;
// type Greeting = "hello world"

// Bisa digunakan untuk string type construction
type EventName<T extends string> = `on${Capitalize<T>}`;
type ClickEvent = EventName<"click">;  // "onClick"
```

### 5. Placeholder Attribute Pattern

```typescript
// Dynamic placeholder dengan template literal
class InputField {
  constructor(private value: string) {}

  render(): string {
    return `
      <input
        type="text"
        placeholder="${this.value}"
        value="${this.value}"
      />
    `;
  }
}
```
