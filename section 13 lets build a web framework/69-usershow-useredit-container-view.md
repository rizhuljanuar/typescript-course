# Membuat UserShow & UserEdit - View Nesting Preparation

## 1. Inti Pembahasan (TL;DR)

Masalah yang dihadapi: Kita perlu membuat dua view baru: `UserShow` (untuk display user details) dan `UserEdit` (untuk nesting UserForm dan UserShow). Selain itu, View base class saat ini **mewajibkan** implementation `eventsMap()`, yang tidak cocok untuk view yang purely presentational seperti UserShow yang tidak butuh event handling.

Solusi: Ubah `eventsMap()` dari abstract method ke **concrete method dengan default implementation** (return empty object). Buat `UserShow` untuk display user details (read-only) dan `UserEdit` sebagai container view dengan nested divs untuk me-mount UserForm dan UserShow secara bersamaan.

---

## 2. Visualisasi Konsep (View Hierarchy & Default Methods)

### View Class Hierarchy

```
┌────────────────────────────────────────────────────────────────────┐
│                  VIEW CLASS HIERARCHY UPDATE                       │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  View.ts (Abstract Base Class) - UPDATED!                        │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  export abstract class View<T extends Model<K>, K> {    │    │
│  │                                                         │    │
│  │    constructor(parent, model) { ... }                   │    │
│  │                                                         │    │
│  │    // ✅ ABSTRACT METHOD - WAJIB implement              │    │
│  │    abstract template(): string;                         │    │
│  │                                                         │    │
│  │    // ✅ CONCRETE METHOD - TIDAK WAJIB override         │    │
│  │    eventsMap(): EventsMap {                             │    │
│  │      return {};  ← Default implementation!              │    │
│  │    }                                                    │    │
│  │                                                         │    │
│  │    render(): void { ... }                               │    │
│  │    bindEvents(): void { ... }                           │    │
│  │    bindModel(): void { ... }                            │    │
│  │  }                                                     │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          │ EXTENDS                                 │
│                          ├─────────────────────────────────────┐   │
│                          │                                     │   │
│                          ▼                                     │   │
│  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  UserForm.ts                                            │   │   │
│  │  ┌─────────────────────────────────────────────────┐   │   │   │
│  │  │  class UserForm extends View<User, UserProps> {  │   │   │   │
│  │  │    template(): string { ... }  ✅ Required        │   │   │   │
│  │  │                                                    │   │   │   │
│  │  │    // ✅ OVERRIDE eventsMap (punya events)        │   │   │   │
│  │  │    eventsMap(): EventsMap {                        │   │   │   │
│  │  │      return {                                      │   │   │   │
│  │  │        'click:.set-name': this.onSetNameClick,     │   │   │   │
│  │  │        'click:.save': this.onSaveClick             │   │   │   │
│  │  │      };                                            │   │   │   │
│  │  │    }                                               │   │   │   │
│  │  │  }                                                 │   │   │   │
│  │  └─────────────────────────────────────────────────┘   │   │   │
│  │                                                         │   │   │
│  │  Purpose: Edit mode (input form, update, save)          │   │   │
│  └─────────────────────────────────────────────────────────┘   │   │
│                                                                    │
│                          ▼                                         │
│  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  UserShow.ts                                            │   │   │
│  │  ┌─────────────────────────────────────────────────┐   │   │   │
│  │  │  class UserShow extends View<User, UserProps> {  │   │   │   │
│  │  │    template(): string { ... }  ✅ Required        │   │   │   │
│  │  │                                                    │   │   │   │
│  │  │    // ✅ TIDAK PERLU eventsMap (read-only)        │   │   │   │
│  │  │    // Default implementation dari View akan       │   │   │   │
│  │  │    // return empty object                          │   │   │   │
│  │  │  }                                                 │   │   │   │
│  │  └─────────────────────────────────────────────────┘   │   │   │
│  │                                                         │   │   │
│  │  Purpose: Display mode (show details, read-only)        │   │   │
│  └─────────────────────────────────────────────────────────┘   │   │
│                                                                    │
│                          ▼                                         │
│  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  UserEdit.ts                                            │   │   │   │
│  │  ┌─────────────────────────────────────────────────┐   │   │   │
│  │  │  class UserEdit extends View<User, UserProps> {  │   │   │   │
│  │  │    template(): string {                          │   │   │   │
│  │  │      return `                                     │   │   │   │
│  │  │        <div>                                       │   │   │   │
│  │  │          <div class="user-show"></div> ← Mount 1   │   │   │   │
│  │  │          <div class="user-form"></div> ← Mount 2   │   │   │   │
│  │  │        </div>                                       │   │   │   │
│  │  │      `;                                            │   │   │   │
│  │  │    }                                               │   │   │   │
│  │  │  }                                                 │   │   │   │
│  │  └─────────────────────────────────────────────────┘   │   │   │
│  │                                                         │   │   │
│  │  Purpose: Container untuk nesting UserShow + UserForm   │   │   │
│  └─────────────────────────────────────────────────────────┘   │   │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### Abstract vs Concrete Methods

```
┌────────────────────────────────────────────────────────────────────┐
│           ABSTRACT VS CONCRETE METHODS COMPARISON                   │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  SEBELUM (Abstract Method):                                        │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  abstract class View {                                   │    │
│  │    // 🔴 ABSTRACT - WAJIB implement di child class       │    │
│  │    abstract eventsMap(): EventsMap;                      │    │
│  │  }                                                      │    │
│  │                                                         │    │
│  │  class UserShow extends View {                          │    │
│  │    // ❌ ERROR WAJIB: Tidak implement eventsMap         │    │
│  │    template(): string {                                 │    │
│  │      return `<div>User Details</div>`;                  │    │
│  │    }                                                    │    │
│  │                                                         │    │
│  │    // ❌ Harus tambah ini walaupun tidak butuh:          │    │
│  │    eventsMap(): EventsMap {                             │    │
│  │      return {};  // Boilerplate!                        │    │
│  │    }                                                    │    │
│  │  }                                                      │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  SESUDAH (Concrete Method dengan Default):                         │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  abstract class View {                                   │    │
│  │    // ✅ CONCRETE - TIDAK WAJIB override                 │    │
│  │    eventsMap(): EventsMap {                             │    │
│  │      return {};  ← Default implementation               │    │
│  │    }                                                    │    │
│  │  }                                                      │    │
│  │                                                         │    │
│  │  class UserShow extends View {                          │    │
│  │    // ✅ Tidak PERLU eventsMap - pakai default!         │    │
│  │    template(): string {                                 │    │
│  │      return `<div>User Details</div>`;                  │    │
│  │    }                                                    │    │
│  │                                                         │    │
│  │    // ✅ Tidak perlu define eventsMap                   │    │
│  │    // Default dari View akan dipakai                    │    │
│  │  }                                                      │    │
│  │                                                         │    │
│  │  class UserForm extends View {                          │    │
│  │    template(): string { ... }                           │    │
│  │                                                         │    │
│  │    // ✅ OVERRIDE eventsMap jika butuh custom events    │    │
│  │    eventsMap(): EventsMap {                             │    │
│  │      return {                                           │    │
│  │        'click:.button': this.onClick                    │    │
│  │      };                                                  │    │
│  │    }                                                    │    │
│  │  }                                                      │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  KEUNTUNGAN CONCRETE METHOD:                                        │
│  ✅ Child classes TIDAK WAJIB implement jika tidak butuh           │
│  ✅ Menghilangkan boilerplate code (empty return {})               │
│  ✅ Lebih fleksibel - bisa override jika perlu                    │
│  ✅ Presentational views jadi lebih simple                         │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### View Nesting Strategy

```
┌────────────────────────────────────────────────────────────────────┐
│                    VIEW NESTING STRATEGY                            │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  USEREDIT (Container View)                                         │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  <div class="user-edit">  ← Parent container             │    │
│  │    ┌────────────────────────────────────────────────┐    │    │
│  │    │                                                │    │    │
│  │    │  <div class="user-show">                      │    │    │
│  │    │    ← UserShow view di-mount di sini            │    │    │
│  │    │    ← Menampilkan user details (read-only)       │    │    │
│  │    │                                                │    │    │
│  │    │    <h1>User Profile</h1>                       │    │    │
│  │    │    <div>Name: John</div>                       │    │    │
│  │    │    <div>Age: 30</div>                          │    │    │
│  │    │                                                │    │    │
│  │    │  </div>                                         │    │    │
│  │    │                                                │    │    │
│  │    │  <div class="user-form">                      │    │    │
│  │    │    ← UserForm view di-mount di sini            │    │    │
│  │    │    ← Input fields dan action buttons            │    │    │
│  │    │                                                │    │    │
│  │    │    <input placeholder="John" />                │    │    │
│  │    │    <button>Set Name</button>                    │    │    │
│  │    │    <button>Save User</button>                   │    │    │
│  │    │                                                │    │    │
│  │    │  </div>                                         │    │    │
│  │    │                                                │    │    │
│  │    └────────────────────────────────────────────────┘    │    │
│  │  </div>                                                   │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  RENDERING STRATEGY:                                               │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  1. UserEdit di-render ke DOM                             │    │
│  │  2. UserEdit.template() menghasilkan HTML dengan 2 divs  │    │
│  │  3. UserShow di-mount ke .user-show div                  │    │
│  │  4. UserForm di-mount ke .user-form div                  │    │
│  │  5. Ketiga views berbagi SAME model instance             │    │
│  │     → Perubahan di UserForm → UserShow ikut terupdate     │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  DATA FLOW:                                                        │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  User mengubah name di UserForm                          │    │
│  │         │                                                  │    │
│  │         ▼                                                  │    │
│  │  UserForm.model.set({ name: 'Jane' })                     │    │
│  │         │                                                  │    │
│  │         ▼                                                  │    │
│  │  Model trigger 'change' event                             │    │
│  │         │                                                  │    │
│  │         ├─→ UserForm bindModel listener → re-render       │    │
│  │         │                                                  │    │
│  │         └─→ UserShow bindModel listener → re-render       │    │
│  │                  (karena sama-sama bind ke same model!)   │    │
│  │                                                         │    │
│  │  Result: UserShow menampilkan name "Jane" ✅            │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Update View.ts - Buat eventsMap Opsional

Ubah `eventsMap()` dari abstract ke concrete method dengan default implementation:

```typescript
// File: src/views/View.ts

export abstract class View<T extends Model<K>, K> {
  constructor(
    public parent: Element,
    public model: T
  ) {
    this.bindModel();
  }

  // ==========================================
  // ABSTRACT METHOD - WAJIB implement
  // ==========================================
  abstract template(): string;

  // ==========================================
  // CONCRETE METHOD - TIDAK WAJIB override
  // ==========================================
  /**
   * Default implementation untuk eventsMap
   * Child classes TIDAK WAJIB override jika tidak punya events
   */
  eventsMap(): { [key: string]: () => void } {
    return {};  // ← Default: return empty object
  }

  // ==========================================
  // CONCRETE METHODS
  // ==========================================
  bindModel(): void {
    this.model.on('change', () => {
      this.render();
    });
  }

  render(): void {
    this.parent.innerHTML = '';
    const template = this.template();
    this.parent.insertAdjacentHTML('afterbegin', template);
    this.bindEvents();
  }

  bindEvents(): void {
    const eventsMap = this.eventsMap();  // ← Panggil eventsMap (bisa default atau override)

    for (let eventKey in eventsMap) {
      const [eventName, eventSelector] = eventKey.split(':');

      this.parent
        .querySelectorAll(eventSelector)
        .forEach(element => {
          element.addEventListener(eventName, eventsMap[eventKey]);
        });
    }
  }
}
```

**Penjelasan Perubahan:**
- **Sebelum:** `abstract eventsMap(): EventsMap;` → Child classes WAJIB implement
- **Sesudah:** `eventsMap(): EventsMap { return {}; }` → Child classes BOLEH override
- **Result:** Presentational views (UserShow) tidak perlu define eventsMap()

**Referensi TypeScript (Context7):**
```typescript
// Abstract vs Concrete methods
abstract class Base {
  // Abstract - MUST implement
  abstract requiredMethod(): void;

  // Concrete - CAN override (optional)
  optionalMethod(): void {
    console.log('Default implementation');
  }
}

class Derived extends Base {
  // ✅ WAJIB implement abstract method
  requiredMethod(): void {
    console.log('Implementation');
  }

  // ❌ TIDAK PERLU implement optionalMethod
  // Default dari Base akan dipakai
}
```

---

### Langkah 2: Buat UserShow View

Buat view untuk display user details (read-only):

```typescript
// File: src/views/UserShow.ts

import { View } from './View';
import { User, UserProps } from '../models/User';

/**
 * UserShow View
 * Untuk DISPLAY mode - menampilkan user details (read-only)
 */
export class UserShow extends View<User, UserProps> {
  // ==========================================
  // TEMPLATE
  // ==========================================

  /**
   * Template untuk user show
   * Menampilkan user details tanpa input fields
   */
  template(): string {
    return `
      <div class="user-show">
        <h1>User Profile</h1>

        <div class="user-details">
          <div class="detail-item">
            <strong>Name:</strong>
            <span>${this.model.get('name') || 'N/A'}</span>
          </div>

          <div class="detail-item">
            <strong>Age:</strong>
            <span>${this.model.get('age') || 'N/A'}</span>
          </div>

          <div class="detail-item">
            <strong>ID:</strong>
            <span>${this.model.get('id') || 'Not saved'}</span>
          </div>
        </div>
      </div>
    `;
  }

  // ==========================================
  // EVENTS MAP
  // ==========================================

  /**
   * UserShow TIDAK BUTUH event handling
   * Tidak perlu override eventsMap()
   * Default implementation dari View akan return empty object
   */
  // eventsMap(): { [key: string]: () => void } {
  //   return {};  ← Tidak perlu! View sudah provide default
  // }
}
```

**Penjelasan:**
- **Purpose:** Display mode (show details, read-only)
- **Template:** Menampilkan `<h1>`, name, age, dan id
- **Events:** Tidak ada event handling → Tidak perlu override `eventsMap()`
- **Simple:** Hanya return HTML tanpa interactive elements

---

### Langkah 3: Buat UserEdit Container View

Buat container view untuk nesting UserShow dan UserForm:

```typescript
// File: src/views/UserEdit.ts

import { View } from './View';
import { User, UserProps } from '../models/User';

/**
 * UserEdit View
 * Container view untuk nesting UserShow dan UserForm
 */
export class UserEdit extends View<User, UserProps> {
  // ==========================================
  // TEMPLATE
  // ==========================================

  /**
   * Template untuk user edit
   * Menyediakan div containers untuk UserShow dan UserForm
   */
  template(): string {
    return `
      <div class="user-edit">
        <!-- Container untuk UserShow -->
        <div class="user-show"></div>

        <!-- Container untuk UserForm -->
        <div class="user-form"></div>
      </div>
    `;
  }

  // ==========================================
  // EVENTS MAP
  // ==========================================

  /**
   * UserEdit TIDAK BUTUH event handling
   * Hanya provide containers untuk nested views
   */
  // eventsMap(): { [key: string]: () => void } {
  //   return {};  ← Tidak perlu! View sudah provide default
  // }
}
```

**Penjelasan:**
- **Purpose:** Container view untuk nesting
- **Template:** Menyediakan 2 div containers dengan class:
  - `.user-show` → Tempat UserShow di-mount
  - `.user-form` → Tempat UserForm di-mount
- **Events:** Tidak ada event handling → Tidak perlu override `eventsMap()`

---

### Langkah 4: Visualisasi DOM Structure

```
┌────────────────────────────────────────────────────────────────────┐
│                    FINAL DOM STRUCTURE                              │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  <div id="root">                                                   │
│  │  ← UserEdit di-render di sini                                  │
│  │                                                                 │
│  │  <div class="user-edit">  ← UserEdit template                  │
│  │    │                                                           │
│  │    │  <div class="user-show">  ← Container 1                  │
│  │    │    │                                                     │
│  │    │    │  ← UserShow di-mount di sini                        │
│  │    │    │  <div class="user-show">  ← UserShow template       │
│  │    │    │    <h1>User Profile</h1>                           │
│  │    │    │    <div><strong>Name:</strong> John</div>            │
│  │    │    │    <div><strong>Age:</strong> 30</div>               │
│  │    │    │  </div>                                            │
│  │    │    │                                                     │
│  │    │  </div>                                                  │
│  │    │                                                           │
│  │    │  <div class="user-form">  ← Container 2                  │
│  │    │    │                                                     │
│  │    │    │  ← UserForm di-mount di sini                        │
│  │    │    │  <div class="user-form">  ← UserForm template       │
│  │    │    │    <input placeholder="John" />                      │
│  │    │    │    <button>Set Name</button>                        │
│  │    │    │    <button>Save User</button>                       │
│  │    │    │  </div>                                            │
│  │    │    │                                                     │
│  │    │  </div>                                                  │
│  │    │                                                           │
│  │  </div>                                                        │
│  │                                                                 │
│  </div>                                                            │
│                                                                    │
│  STRUCTURE SUMMARY:                                                │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  root (UserEdit parent)                                   │    │
│  │    └─ user-edit (UserEdit)                                │    │
│  │       ├─ user-show (UserShow container)                   │    │
│  │       │  └─ user-show (UserShow actual)                   │    │
│  │       └─ user-form (UserForm container)                   │    │
│  │          └─ user-form (UserForm actual)                   │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

---

## 4. Bedah Kode & Error

### Kode Lengkap: Updated View dengan Default eventsMap

```typescript
// File: src/views/View.ts

import { Model } from '../models/Model';

type EventsMap = { [key: string]: () => void };

/**
 * Abstract base View class
 * Menyediakan reusable logic untuk rendering dan event binding
 */
export abstract class View<T extends Model<K>, K> {
  constructor(
    public parent: Element,
    public model: T
  ) {
    this.bindModel();
  }

  // ==========================================
  // ABSTRACT METHODS
  // ==========================================

  /**
   * Return HTML template string
   * Child classes MUST implement ini
   */
  abstract template(): string;

  // ==========================================
  // CONCRETE METHODS (Dengan Default Implementations)
  // ==========================================

  /**
   * Default implementation untuk eventsMap
   * Child classes TIDAK WAJIB override jika tidak punya events
   *
   * @returns {EventsMap} Object kosong secara default
   */
  eventsMap(): EventsMap {
    return {};  // ← Default: return empty object
  }

  /**
   * Render view ke DOM
   */
  render(): void {
    this.parent.innerHTML = '';
    const template = this.template();
    this.parent.insertAdjacentHTML('afterbegin', template);
    this.bindEvents();
  }

  /**
   * Bind events ke DOM elements
   */
  bindEvents(): void {
    const eventsMap = this.eventsMap();  // ← Bisa default atau override

    // Loop events dan bind ke elements
    for (let eventKey in eventsMap) {
      const [eventName, eventSelector] = eventKey.split(':');

      const elements = this.parent.querySelectorAll(eventSelector);

      elements.forEach(element => {
        element.addEventListener(eventName, eventsMap[eventKey]);
      });
    }
  }

  /**
   * Bind model changes ke auto-render
   */
  bindModel(): void {
    this.model.on('change', () => {
      this.render();
    });
  }
}
```

---

### Kode Lengkap: UserShow, UserForm, UserEdit

```typescript
// File: src/views/UserShow.ts

import { View } from './View';
import { User, UserProps } from '../models/User';

/**
 * UserShow - Display user details (read-only)
 */
export class UserShow extends View<User, UserProps> {
  template(): string {
    return `
      <div class="user-show">
        <h1>User Profile</h1>

        <div class="user-details">
          <div class="detail-item">
            <strong>Name:</strong>
            <span>${this.model.get('name') || 'N/A'}</span>
          </div>

          <div class="detail-item">
            <strong>Age:</strong>
            <span>${this.model.get('age') || 'N/A'}</span>
          </div>

          <div class="detail-item">
            <strong>ID:</strong>
            <span>${this.model.get('id') || 'Not saved'}</span>
          </div>
        </div>
      </div>
    `;
  }

  // ❌ TIDAK PERLU eventsMap() - default dari View sudah cukup!
}
```

```typescript
// File: src/views/UserForm.ts

import { View } from './View';
import { User, UserProps } from '../models/User';

/**
 * UserForm - Edit user (input form)
 */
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

        <div>
          <button class="save-model">Save User</button>
        </div>
      </div>
    `;
  }

  // ✅ OVERRIDE eventsMap() - UserForm punya events
  eventsMap(): { [key: string]: () => void } {
    return {
      'click:.set-name': this.onSetNameClick,
      'click:.set-random-age': this.onSetRandomAgeClick,
      'click:.save-model': this.onSaveClick,
    };
  }

  onSetNameClick = (): void => {
    const input = this.parent.querySelector('.name-input') as HTMLInputElement;
    if (input && input.value.trim()) {
      this.model.set({ name: input.value });
    }
  }

  onSetRandomAgeClick = (): void => {
    const age = Math.round(Math.random() * 100);
    this.model.set({ age });
  }

  onSaveClick = (): void => {
    this.model.save();
  }
}
```

```typescript
// File: src/views/UserEdit.ts

import { View } from './View';
import { User, UserProps } from '../models/User';

/**
 * UserEdit - Container untuk nesting UserShow + UserForm
 */
export class UserEdit extends View<User, UserProps> {
  template(): string {
    return `
      <div class="user-edit">
        <div class="user-show"></div>
        <div class="user-form"></div>
      </div>
    `;
  }

  // ❌ TIDAK PERLU eventsMap() - default dari View sudah cukup!
}
```

---

### Error yang Mungkin Terjadi

#### Error 1: Non-abstract class does not implement inherited abstract member

```typescript
// ❌ ERROR: eventsMap masih abstract
abstract class View {
  abstract eventsMap(): EventsMap;  // ← Masih abstract
}

class UserShow extends View {
  template(): string {
    return `<div>User Details</div>`;
  }

  // ❌ ERROR: Lupa implement eventsMap()
}
```

**Error Message:**
```
Non-abstract class 'UserShow' does not implement inherited
abstract member 'eventsMap' from class 'View'.
```

**Solusi:**
```typescript
// ✅ SOLUSI: Ubah eventsMap ke concrete method
abstract class View {
  eventsMap(): EventsMap {
    return {};  // ← Default implementation
  }
}

class UserShow extends View {
  template(): string {
    return `<div>User Details</div>`;
  }

  // ✅ Tidak perlu implement eventsMap()
}
```

---

#### Error 2: Property 'model' does not exist on type 'User'

```typescript
// ❌ ERROR: Generic type tidak specified
class UserShow extends View {
  template(): string {
    return `<div>${this.model.get('name')}</div>`;
    // ❌ Error: 'model' might not have 'get' method
  }
}
```

**Solusi:**
```typescript
// ✅ SOLUSI: Specify generic types
import { User, UserProps } from '../models/User';

class UserShow extends View<User, UserProps> {
  template(): string {
    // TypeScript tahu:
    // • this.model: User
    // • this.model.get('name'): string | undefined
    return `<div>${this.model.get('name')}</div>`;
  }
}
```

---

#### Error 3: Template literal returns undefined values

```typescript
// ❌ ERROR: Model property might be undefined
template(): string {
  return `
    <div>Name: ${this.model.get('name')}</div>
  `;
  // Jika name undefined, menampilkan "undefined"
}
```

**Solusi:**
```typescript
// ✅ SOLUSI 1: Gunakan default value
template(): string {
  return `
    <div>Name: ${this.model.get('name') || 'N/A'}</div>
  `;
}

// ✅ SOLUSI 2: Nullish coalescing
template(): string {
  return `
    <div>Name: ${this.model.get('name') ?? 'N/A'}</div>
  `;
}
```

---

### Testing Views

**Test 1: UserShow Displays User Details**
```typescript
// Setup
const user = User.buildUser({ id: 1, name: 'John', age: 30 });
const userShow = new UserShow(root, user);
userShow.render();

// Expected:
// H1: "User Profile"
// Name: "John"
// Age: "30"
// ID: "1"
```

**Test 2: UserEdit Has Nested Containers**
```typescript
// Setup
const user = User.buildUser({ name: 'Jane', age: 25 });
const userEdit = new UserEdit(root, user);
userEdit.render();

// Expected:
// DOM structure:
// <div class="user-edit">
//   <div class="user-show"></div>  ← Container siap
//   <div class="user-form"></div>  ← Container siap
// </div>
```

**Test 3: Default eventsMap Works**
```typescript
// Setup
const userShow = new UserShow(root, user);

// Test: eventsMap return empty object
const events = userShow.eventsMap();
console.log(Object.keys(events).length);  // 0 ✅

// Test: bindEvents tidak error
userShow.bindEvents();  // ✅ No errors
```

---

## 5. Kesimpulan

**Apa yang Kita Pelajari:**

1. **Default Method Implementations:** Mengubah abstract method ke concrete method dengan default behavior
2. **Optional Method Overriding:** Child classes bisa override jika perlu, tapi tidak wajib
3. **UserShow View:** Presentational view untuk display user details (read-only)
4. **UserEdit Container:** View untuk nesting UserShow dan UserForm
5. **Separation of Concerns:** UserShow (display) vs UserForm (edit)
6. **Container Preparation:** Menyiapkan DOM structure untuk nested views

**Langkah Implementasi:**
1. ✅ Ubah `eventsMap()` dari abstract ke concrete method dengan default return `{}`
2. ✅ Buat `UserShow` view dengan template HTML untuk display details
3. ✅ Buat `UserEdit` view dengan nested div containers
4. ✅ UserShow tidak perlu override `eventsMap()` (pakai default)
5. ✅ UserForm tetap override `eventsMap()` (punya custom events)
6. ✅ DOM structure siap untuk nesting views

**Konsep Kunci:**
- **Abstract vs Concrete Methods:** Abstract = wajib implement, Concrete = optional override
- **Default Implementations:** Provide behavior yang bisa digunakan atau di-override
- **Presentational Views:** Views yang hanya menampilkan data tanpa interaksi
- **Container Views:** Views yang provide structure untuk nested views
- **Method Overriding:** Child classes bisa ganti behavior dari parent class

**Referensi TypeScript (Context7):**
- Abstract classes dengan concrete dan abstract members
- Method overriding dengan `override` keyword (TypeScript 4.3+)
- Class inheritance patterns
- Default method implementations

**Next Up:** Dengan UserShow dan UserEdit container sudah siap, kita sekarang siap untuk mengimplementasikan **View Nesting** - me-mount multiple views ke dalam satu parent element dan meng-handle komunikasi antar views!

---

## Referensi Tambahan (TypeScript)

Dari dokumentasi resmi TypeScript (Context7):

### 1. Abstract vs Concrete Methods

```typescript
abstract class Base {
  // Abstract - MUST implement
  abstract required(): void;

  // Concrete - CAN override
  optional(): void {
    console.log('Default');
  }
}

class Derived extends Base {
  // ✅ Must implement
  required(): void {
    console.log('Implementation');
  }

  // ❌ Don't need to implement optional()
  // Default from Base will be used
}
```

### 2. Method Overriding

```typescript
class Base {
  greet(): void {
    console.log('Hello from Base');
  }
}

class Derived extends Base {
  // Override base method
  greet(): void {
    console.log('Hello from Derived');
    super.greet();  // Optional: call parent method
  }
}
```

### 3. Override Keyword (TypeScript 4.3+)

```typescript
class Base {
  someMethod(): void {}
}

class Derived extends Base {
  override someMethod(): void {
    // TypeScript akan verify bahwa someMethod ada di Base
    // Mencegah typo atau salah nama method
  }
}
```

### 4. Default Implementations Pattern

```typescript
abstract class View {
  // Default implementation
  render(): void {
    const html = this.template();
    document.body.innerHTML = html;
  }

  abstract template(): string;
}

class MyView extends View {
  template(): string {
    return '<div>Hello</div>';
  }

  // ✅ Tidak perlu override render() - default OK
}
```

### 5. Optional vs Required Members

```typescript
abstract class Component {
  // Required: child must implement
  abstract render(): string;

  // Optional: child can override
  getStyles(): object {
    return {};  // Default styles
  }
}
```
