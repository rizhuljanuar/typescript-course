# Composition vs Inheritance: Extracting Reusable View Logic

## 1. Inti Pembahasan (TL;DR)

Masalah yang dihadapi: `UserForm` class memiliki banyak logic yang bisa digunakan kembali (reusable) untuk view lain. Kita perlu mengekstrak logic ini agar bisa membuat view baru dengan mudah. Ada dua pendekatan utama: **Composition** (membuat class terpisah `HtmlRenderer` dan menggunakannya sebagai property) vs **Inheritance** (membuat abstract base class `View` dan di-extend oleh view-specific classes).

Solusi: Setelah menganalisis kedua pendekatan, **Inheritance** lebih cocok untuk kasus ini karena menghindari bidirectional relationship yang kompleks dan lebih mudah untuk developer framework. Kita akan membuat abstract class `View` dengan reusable logic dan abstract methods yang harus di-implementasi oleh derived classes.

---

## 2. Visualisasi Konsep (Composition vs Inheritance)

### Pendekatan 1: Composition (Bidirectional Relationship)

```
┌────────────────────────────────────────────────────────────────────┐
│                    COMPOSITION APPROACH                            │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  UserForm Class ─────────────────────────────────────────┐        │
│  ┌──────────────────────────────────────────────────┐   │        │
│  │  PROPERTIES:                                      │   │        │
│  │  - model: User                                   │   │        │
│  │  - parent: Element                               │   │        │
│  │  - renderer: HtmlRenderer  ◀─────── COMPOSITION  │   │        │
│  │                                                   │   │        │
│  │  METHODS:                                         │   │        │
│  │  + template(): string        (Custom to UserForm)│   │        │
│  │  + eventsMap(): EventMap     (Custom to UserForm)│   │        │
│  │                                                   │   │        │
│  │  + render(): void                              │   │        │
│  │    - Calls template()                          │   │        │
│  │    - Delegates to renderer.render(template)    │   │        │
│  │                                                   │   │        │
│  │  + bindEvents(): void                          │   │        │
│  │    - Calls eventsMap()                         │   │        │
│  │    - Delegates to renderer.bindEvents(events)  │   │        │
│  │                                                   │   │        │
│  │  + onSetNameClick(): void     (Custom handler) │   │        │
│  │  + onSetAgeClick(): void      (Custom handler) │   │        │
│  └──────────────────────────────────────────────────┘   │        │
│                         │                                   │        │
│                         │ HAS-A reference                   │        │
│                         ▼                                   │        │
│  HtmlRenderer Class ────────────────────────────────┐       │        │
│  ┌──────────────────────────────────────────────────┐│       │        │
│  │  PROPERTIES:                                      ││       │        │
│  │  - view: ViewInterface  ◀─────── BACK REFERENCE  ││       │        │
│  │                                                   ││       │        │
│  │  METHODS:                                         ││       │        │
│  │  + render(template: string): void                 ││       │        │
│  │    - Insert HTML to DOM                          ││       │        │
│  │                                                   ││       │        │
│  │  + bindEvents(events: EventMap): void             ││       │        │
│  │    - Bind events to DOM elements                  ││       │        │
│  └──────────────────────────────────────────────────┘│       │        │
│                         │                               │        │        │
│                         │ NEEDS reference back          │        │        │
│                         └───────────────────────────────┼────────┘        │
│                         ▲                                                 │
│                         │                                                 │
│              BIDIRECTIONAL RELATIONSHIP ❌                                │
│              (Complex, Tight Coupling)                                   │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘

MASALAH COMPOSITION:
❌ UserForm perlu reference ke HtmlRenderer
❌ HtmlRenderer perlu reference balik ke UserForm (untuk akses template/eventsMap)
❌ Bidirectional relationship = kompleks dan sulit maintain
❌ Developer harus implement delegation logic secara manual
```

### Pendekatan 2: Inheritance (Unidirectional Relationship)

```
┌────────────────────────────────────────────────────────────────────┐
│                    INHERITANCE APPROACH ✅                         │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  View Class (Abstract Base Class)                                 │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  ABSTRACT CLASS (Tidak bisa di-instantiate)             │    │
│  │                                                          │    │
│  │  PROPERTIES:                                             │    │
│  │  # parent: Element                                       │    │
│  │  # model: Model<T>  (Generic)                           │    │
│  │                                                          │    │
│  │  CONCRETE METHODS (Reusable Logic):                      │    │
│  │  + render(): void                                       │    │
│  │    - Clears parent                                      │    │
│  │    - Calls this.template()  ← Abstract method          │    │
│  │    - Inserts HTML to DOM                                │    │
│  │                                                         │    │
│  │  + bindEvents(): void                                  │    │
│  │    - Calls this.eventsMap()  ← Abstract method         │    │
│  │    - Binds events to DOM elements                       │    │
│  │                                                         │    │
│  │  + bindModel(): void                                   │    │
│  │    - Listens to model change events                     │    │
│  │    - Auto-renders on change                             │    │
│  │                                                         │    │
│  │  ABSTRACT METHODS (Must be implemented):                │    │
│  │  + abstract template(): string           🔴 REQUIRED    │    │
│  │  + abstract eventsMap(): EventsMap        🔴 REQUIRED   │    │
│  └──────────────────────────────────────────────────────────┘    │
│                         ▲                                           │
│                         │ EXTENDS                                   │
│                         │ IS-A relationship                          │
│                         │                                           │
│  UserForm Class (Derived Concrete Class)                           │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  CONCRETE CLASS (Bisa di-instantiate)                    │    │
│  │                                                          │    │
│  │  INHERITED FROM View:                                    │    │
│  │  ✅ parent: Element                                      │    │
│  │  ✅ model: User                                          │    │
│  │  ✅ render(): void        (Logic dari View)              │    │
│  │  ✅ bindEvents(): void   (Logic dari View)               │    │
│  │  ✅ bindModel(): void    (Logic dari View)               │    │
│  │                                                          │    │
│  │  IMPLEMENTED ABSTRACT METHODS:                           │    │
│  │  + template(): string {    🔴 IMPLEMENTASI WAJIB         │    │
│  │      return `<div>...</div>`;  (Custom HTML)            │    │
│  │    }                                                    │    │
│  │                                                         │    │
│  │  + eventsMap(): EventsMap { 🔴 IMPLEMENTASI WAJIB        │    │
│  │      return {                                           │    │
│  │        'click:.set-name': this.onSetNameClick,          │    │
│  │        'click:.set-age': this.onSetAgeClick             │    │
│  │      };                                                 │    │
│  │    }                                                    │    │
│  │                                                         │    │
│  │  CUSTOM METHODS (Specific to UserForm):                 │    │
│  │  + onSetNameClick(): void     (Event handler)           │    │
│  │  + onSetAgeClick(): void      (Event handler)           │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  UserShow Class (Derived Concrete Class)                          │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  CONCRETE CLASS                                          │    │
│  │                                                          │    │
│  │  INHERITED FROM View:                                    │    │
│  │  ✅ parent: Element                                      │    │
│  │  ✅ model: User                                          │    │
│  │  ✅ render(): void        (Logic dari View)              │    │
│  │  ✅ bindEvents(): void   (Logic dari View)               │    │
│  │  ✅ bindModel(): void    (Logic dari View)               │    │
│  │                                                         │    │
│  │  IMPLEMENTED ABSTRACT METHODS:                           │    │
│  │  + template(): string {    🔴 IMPLEMENTASI WAJIB         │    │
│  │      return `<h1>Name: ${this.model.get('name')}</h1>`; │    │
│  │    }                                                    │    │
│  │                                                         │    │
│  │  + eventsMap(): EventsMap { 🔴 IMPLEMENTASI WAJIB        │    │
│  │      return {                                           │    │
│  │        'click:.edit': this.onEditClick                  │    │
│  │      };                                                 │    │
│  │    }                                                    │    │
│  │                                                         │    │
│  │  CUSTOM METHODS:                                        │    │
│  │  + onEditClick(): void                                  │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  KEUNTUNGAN INHERITANCE:                                          │
│  ✅ Unidirectional relationship (UserForm → View)                  │
│  ✅ Tidak perlu bidirectional references                          │
│  ✅ Reusable logic otomatis tersedia untuk semua derived classes   │
│  ✅ Abstract methods memaksa implementasi yang konsisten           │
│  ✅ TypeScript enforces abstract method implementation             │
│  ✅ Lebih mudah untuk developer framework                          │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### Perbandingan: Composition vs Inheritance

| Aspek | Composition (HtmlRenderer) | Inheritance (View) |
|-------|-------------------------|-------------------|
| **Relationship** | Bidirectional (UserForm ↔ HtmlRenderer) | Unidirectional (UserForm → View) |
| **Complexity** | Complex (back references) | Simple (extends) |
| **Reusable Logic** | Manual delegation | Automatic inheritance |
| **Type Safety** | Needs interface for View | Abstract methods enforce implementation |
| **Developer UX** | Harus implement delegation logic | Cukup extend dan implement abstract methods |
| **Framework Ease** | Sulit (banyak boilerplate) | Mudah (sedikit kode) |
| **Coupling** | Tight coupling (both ways) | Loose coupling (one way) |

---

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Analisis UserForm - Reusable vs Custom Methods

Mari kita identifikasi mana yang reusable dan mana yang custom:

```typescript
class UserForm {
  // ==========================================
  // PROPERTIES
  // ==========================================

  // ✅ REUSABLE: Semua view butuh parent element
  constructor(public parent: Element, public model: User) {
    this.bindModel();
  }

  // ==========================================
  // REUSABLE METHODS (Pindah ke View base class)
  // ==========================================

  // ✅ REUSABLE: Logic render sama untuk semua view
  render(): void {
    this.parent.innerHTML = '';
    const template = this.template();  // ← Panggil abstract method
    this.parent.insertAdjacentHTML('afterbegin', template);
    this.bindEvents();  // ← Panggil concrete method
  }

  // ✅ REUSABLE: Bind events logic sama untuk semua
  bindEvents(): void {
    const eventsMap = this.eventsMap();  // ← Panggil abstract method
    // Loop dan bind events...
  }

  // ✅ REUSABLE: Bind model logic sama untuk semua
  bindModel(): void {
    this.model.on('change', () => {
      this.render();
    });
  }

  // ==========================================
  // ABSTRACT METHODS (Custom per view)
  // ==========================================

  // 🔴 CUSTOM: Template berbeda tiap view
  template(): string {
    return `
      <div>
        <input class="name-input" />
        <button class="set-name">Set Name</button>
      </div>
    `;
  }

  // 🔴 CUSTOM: Events berbeda tiap view
  eventsMap(): { [key: string]: () => void } {
    return {
      'click:.set-name': this.onSetNameClick,
    };
  }

  // ==========================================
  // CUSTOM METHODS (Specific to UserForm)
  // ==========================================

  // 🔴 CUSTOM: Event handler khusus UserForm
  onSetNameClick = (): void => {
    const input = this.parent.querySelector('.name-input');
    if (input) {
      const name = input.value;
      this.model.set({ name });
    }
  }
}
```

---

### Konsep B: Masalah dengan Composition Approach

Jika kita gunakan composition dengan `HtmlRenderer` class:

```typescript
// ==========================================
// COMPOSITION APPROACH (Problematic)
// ==========================================

interface ViewInterface {
  template(): string;
  eventsMap(): { [key: string]: () => void };
}

class HtmlRenderer {
  // ❌ BUTUH reference back ke UserForm!
  constructor(private view: ViewInterface) {}

  render(): void {
    // Harus akses view.template()
    const template = this.view.template();
    // Insert to DOM...
  }

  bindEvents(): void {
    // Harus akses view.eventsMap()
    const events = this.view.eventsMap();
    // Bind events...
  }
}

class UserForm implements ViewInterface {
  // ❌ BUTUH reference ke HtmlRenderer!
  private renderer: HtmlRenderer;

  constructor(public parent: Element, public model: User) {
    // Bidirectional dependency!
    this.renderer = new HtmlRenderer(this);
  }

  // Delegation methods (boilerplate!)
  render(): void {
    this.renderer.render();  // Delegate
  }

  bindEvents(): void {
    this.renderer.bindEvents();  // Delegate
  }

  template(): string {
    return `<div>...</div>`;
  }

  eventsMap() {
    return { 'click:.button': this.onClick };
  }
}
```

**Masalah:**
1. ❌ Bidirectional relationship (UserForm ↔ HtmlRenderer)
2. ❌ UserForm harus implement delegation methods manual
3. ❌ Developer framework harus paham delegation pattern
4. ❌ Tight coupling antar classes
5. ❌ Sulit untuk extend dan maintain

---

### Konsep C: Inheritance Approach dengan Abstract Class

Dengan inheritance dan abstract class:

```typescript
// ==========================================
// INHERITANCE APPROACH (Clean ✅)
// ==========================================

// STEP 1: Define generic Model type
type Callback = () => void;

interface Model<T> {
  get(key: keyof T): any;
  set(update: T): void;
  on(eventName: string, callback: Callback): void;
}

// STEP 2: Abstract base View class
abstract class View<T extends Model<any>> {
  // Reusable properties
  constructor(
    public parent: Element,
    public model: T
  ) {
    this.bindModel();
  }

  // ==========================================
  // CONCRETE METHODS (Reusable Logic)
  // ==========================================

  // ✅ Render logic sama untuk semua view
  render(): void {
    this.parent.innerHTML = '';
    const template = this.template();  // Call abstract method
    this.parent.insertAdjacentHTML('afterbegin', template);
    this.bindEvents();  // Call concrete method
  }

  // ✅ Bind events logic sama untuk semua
  bindEvents(): void {
    const eventsMap = this.eventsMap();  // Call abstract method

    for (let eventKey in eventsMap) {
      const [eventName, eventSelector] = eventKey.split(':');

      this.parent
        .querySelectorAll(eventSelector)
        .forEach(element => {
          element.addEventListener(eventName, eventsMap[eventKey]);
        });
    }
  }

  // ✅ Bind model logic sama untuk semua
  bindModel(): void {
    this.model.on('change', () => {
      this.render();
    });
  }

  // ==========================================
  // ABSTRACT METHODS (Must be implemented)
  // ==========================================

  // 🔴 ABSTRACT: Derived class MUST implement
  abstract template(): string;

  // 🔴 ABSTRACT: Derived class MUST implement
  abstract eventsMap(): { [key: string]: () => void };
}

// STEP 3: Concrete UserForm class
class UserForm extends View<User> {
  // ✅ Inherits: parent, model, render(), bindEvents(), bindModel()

  // 🔴 IMPLEMENT abstract methods
  template(): string {
    return `
      <div>
        <input class="name-input" />
        <button class="set-name">Set Name</button>
      </div>
    `;
  }

  eventsMap(): { [key: string]: () => void } {
    return {
      'click:.set-name': this.onSetNameClick,
    };
  }

  // Custom methods
  onSetNameClick = (): void => {
    const input = this.parent.querySelector('.name-input') as HTMLInputElement;
    if (input) {
      this.model.set({ name: input.value });
    }
  }
}

// STEP 4: Concrete UserShow class (Contoh lain)
class UserShow extends View<User> {
  // ✅ Inherits: parent, model, render(), bindEvents(), bindModel()

  // 🔴 IMPLEMENT abstract methods (berbeda dari UserForm)
  template(): string {
    return `
      <div>
        <h1>Name: ${this.model.get('name')}</h1>
        <p>Age: ${this.model.get('age')}</p>
        <button class="edit">Edit</button>
      </div>
    `;
  }

  eventsMap(): { [key: string]: () => void } {
    return {
      'click:.edit': this.onEditClick,
    };
  }

  // Custom methods (berbeda dari UserForm)
  onEditClick = (): void => {
    console.log('Edit clicked');
  }
}
```

**Keuntungan:**
1. ✅ Unidirectional relationship (UserForm → View)
2. ✅ Tidak perlu delegation boilerplate
3. ✅ Reusable logic otomatis tersedia
4. ✅ Abstract methods enforce implementation
5. ✅ TypeScript akan error jika abstract methods tidak di-implementasi
6. ✅ Mudah untuk developer framework

---

### Konsep D: Abstract Classes di TypeScript

**Apa itu Abstract Class?**
- Class yang TIDAK BISA di-instantiate langsung
- Boleh punya concrete methods (ada implementation)
- Boleh punya abstract methods (TIDAK ada implementation, WAJIB di-override)
- Berguna sebagai base class untuk reusable logic

**Referensi TypeScript (Context7):**

```typescript
// Dari TypeScript Handbook
abstract class Department {
  constructor(public name: string) {}

  printName(): void {
    // ✅ Concrete method (ada implementation)
    console.log("Department name: " + this.name);
  }

  // 🔴 Abstract method (TIDAK ada implementation)
  // Derived class MUST implement this
  abstract printMeeting(): void;
}

class AccountingDepartment extends Department {
  constructor() {
    // ❌ ERROR jika lupa super()
    super("Accounting and Auditing");
  }

  // 🔴 MUST implement abstract method
  printMeeting(): void {
    console.log("The Accounting Department meets each Monday at 10am.");
  }

  generateReports(): void {
    // ✅ Additional method specific to AccountingDepartment
    console.log("Generating accounting reports...");
  }
}

// ❌ ERROR: Cannot create an instance of an abstract class
// const dept = new Department("General");

// ✅ OK: Create instance of concrete derived class
const accounting = new AccountingDepartment();
accounting.printName();      // Method dari base class
accounting.printMeeting();   // Method dari derived class
// accounting.generateReports(); // Method khusus derived class
```

**Abstract Properties:**

```typescript
// Dari TypeScript 2.0+
abstract class Base {
  // 🔴 Abstract property (must be implemented)
  abstract name: string;

  // 🔴 Abstract getter/setter
  abstract get value();
  abstract set value(v: number);
}

class Derived extends Base {
  // ✅ MUST implement abstract property
  name = "derived";

  // ✅ MUST implement abstract getter/setter
  value = 1;
}
```

---

### Konsep E: Abstract Methods vs Interface

Kapan gunakan abstract class vs interface?

| Abstract Class | Interface |
|----------------|-----------|
| Bisa punya concrete methods | HANYA method signatures |
| Bisa punya properties/constructors | Tidak bisa punya properties/constructors |
| Bisa di-extend (satu class) | Bisa di-implement (banyak interface) |
| Untuk reusable logic + contract | Untuk contract saja |
| `extends` keyword | `implements` keyword |

**Contoh:**

```typescript
// ✅ ABSTRACT CLASS: Ada reusable logic
abstract class View {
  constructor(public parent: Element) {}

  // Concrete method (ada logic)
  render(): void {
    this.parent.innerHTML = '';
    const html = this.template();
    this.parent.insertAdjacentHTML('afterbegin', html);
  }

  // Abstract method (harus di-override)
  abstract template(): string;
}

// ✅ INTERFACE: Hanya contract
interface Renderable {
  render(): void;
  template(): string;
}

// Pilih abstract class jika:
// - Ada reusable logic yang share antar derived classes
// - Butuh constructor atau properties dengan default values
// - Ingin enforce implementation + provide default behavior

// Pilih interface jika:
// - Hanya perlu define contract tanpa implementation
// - Perlu multiple inheritance (implement banyak interface)
// - Class bisa berbagai jenis (tidak ada hubungan inheritance)
```

---

### Konsep F: Generics dengan Abstract Classes

Kita bisa kombinasikan generics dengan abstract classes:

```typescript
// Generic Model interface
interface Model<T> {
  get(key: keyof T): any;
  set(value: T): void;
  on(event: string, callback: () => void): void;
}

// Generic abstract View class
abstract class View<T extends Model<any>> {
  constructor(
    public parent: Element,
    public model: T  // Generic type
  ) {
    this.bindModel();
  }

  render(): void {
    this.parent.innerHTML = '';
    const template = this.template();
    this.parent.insertAdjacentHTML('afterbegin', template);
    this.bindEvents();
  }

  bindModel(): void {
    // TypeScript tahu this.model bertipe T
    this.model.on('change', () => {
      this.render();
    });
  }

  abstract template(): string;
  abstract eventsMap(): { [key: string]: () => void };
  bindEvents(): void;
}

// User model type
interface UserProps {
  name: string;
  age: number;
}

// User model
class User implements Model<UserProps> {
  // ... implementation
}

// UserForm dengan generic User model
class UserForm extends View<User> {
  // ✅ this.model otomatis bertipe User
  onSetNameClick = (): void => {
    const name = this.model.get('name');  // Type-safe!
  }

  template(): string {
    return `<div>Name: ${this.model.get('name')}</div>`;
  }

  eventsMap() {
    return { 'click:.button': this.onClick };
  }

  bindEvents() {
    // ... implementation
  }
}
```

---

## 4. Bedah Kode & Error

### Kode Lengkap: Abstract View Class Implementation

```typescript
// ==========================================
// MODEL TYPES & INTERFACES
// ==========================================

interface Model<T> {
  get(key: keyof T): any;
  set(value: T): void;
  on(eventName: string, callback: Callback): void;
}

type Callback = () => void;

interface EventsMap {
  [key: string]: () => void;
}

// ==========================================
// ABSTRACT VIEW CLASS
// ==========================================

/**
 * Abstract base class untuk semua View
 * Tidak bisa di-instantiate langsung
 * Menyediakan reusable logic untuk rendering dan event binding
 */
abstract class View<T extends Model<any>> {
  /**
   * Constructor
   * @param parent - DOM element untuk me-mount view
   * @param model - Model yang akan di-bind ke view
   */
  constructor(
    public parent: Element,
    public model: T
  ) {
    // Auto-bind model changes
    this.bindModel();
  }

  // ==========================================
  // CONCRETE METHODS (Reusable Logic)
  // ==========================================

  /**
   * Render view ke DOM
   * Logic ini SAMA untuk semua view types
   */
  render(): void {
    // STEP 1: Clear parent element
    this.parent.innerHTML = '';

    // STEP 2: Get template dari derived class
    const template = this.template();

    // STEP 3: Insert HTML ke DOM
    this.parent.insertAdjacentHTML('afterbegin', template);

    // STEP 4: Bind events
    this.bindEvents();
  }

  /**
   * Bind events ke DOM elements
   * Logic ini SAMA untuk semua view types
   */
  bindEvents(): void {
    // STEP 1: Get events map dari derived class
    const eventsMap = this.eventsMap();

    // STEP 2: Loop setiap event definition
    for (let eventKey in eventsMap) {
      // Parse event key: "eventType:selector"
      const [eventName, eventSelector] = eventKey.split(':');

      // STEP 3: Query all elements dengan selector
      const elements = this.parent.querySelectorAll(eventSelector);

      // STEP 4: Bind event ke setiap element
      elements.forEach(element => {
        element.addEventListener(eventName, eventsMap[eventKey]);
      });
    }
  }

  /**
   * Bind model changes ke auto-render
   * Logic ini SAMA untuk semua view types
   */
  bindModel(): void {
    this.model.on('change', () => {
      this.render();
    });
  }

  // ==========================================
  // ABSTRACT METHODS (Must be Implemented)
  // ==========================================

  /**
   * Return HTML template string
   * Derived class MUST implement ini
   */
  abstract template(): string;

  /**
   * Return events mapping
   * Derived class MUST implement ini
   */
  abstract eventsMap(): EventsMap;
}

// ==========================================
// USER MODEL (Example)
// ==========================================

interface UserProps {
  id?: number;
  name?: string;
  age?: number;
}

class User implements Model<UserProps> {
  private data: UserProps;
  private events: { [key: string]: Callback[] } = {};

  constructor(data: UserProps) {
    this.data = data;
  }

  get(key: keyof UserProps): any {
    return this.data[key];
  }

  set(value: UserProps): void {
    Object.assign(this.data, value);
    this.trigger('change');
  }

  on(eventName: string, callback: Callback): void {
    const handlers = this.events[eventName] || [];
    handlers.push(callback);
    this.events[eventName] = handlers;
  }

  private trigger(eventName: string): void {
    const handlers = this.events[eventName];
    if (handlers) {
      handlers.forEach(handler => handler());
    }
  }
}

// ==========================================
// USER FORM VIEW (Concrete Implementation)
// ==========================================

/**
 * Concrete View untuk User Form
 * Extend abstract View dan implement abstract methods
 */
class UserForm extends View<User> {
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
  eventsMap(): EventsMap {
    return {
      'click:.set-name': this.onSetNameClick,
      'click:.set-random-age': this.onSetRandomAgeClick,
    };
  }

  // ==========================================
  // CUSTOM METHODS (Specific to UserForm)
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
      console.warn('Name cannot be empty!');
      return;
    }

    this.model.set({ name });
    console.log(`✅ Name updated to: ${name}`);
  }

  /**
   * Handler untuk button "Set Random Age"
   */
  onSetRandomAgeClick = (): void => {
    const age = Math.round(Math.random() * 100);
    this.model.set({ age });
    console.log(`✅ Age updated to: ${age}`);
  }
}

// ==========================================
// USER SHOW VIEW (Another Concrete Implementation)
// ==========================================

/**
 * Concrete View untuk User Show (Display only)
 * Berbeda template dan events dengan UserForm
 */
class UserShow extends View<User> {
  // ==========================================
  // IMPLEMENT ABSTRACT METHODS
  // ==========================================

  template(): string {
    // Template BERBEDA dari UserForm (display only)
    return `
      <div class="user-show">
        <h1>User Profile</h1>
        <div class="profile-card">
          <h2>Name: ${this.model.get('name')}</h2>
          <p>Age: ${this.model.get('age')}</p>
        </div>
        <button class="edit-button">Edit User</button>
      </div>
    `;
  }

  eventsMap(): EventsMap {
    // Events BERBEDA dari UserForm
    return {
      'click:.edit-button': this.onEditClick,
    };
  }

  // ==========================================
  // CUSTOM METHODS
  // ==========================================

  onEditClick = (): void => {
    console.log('Edit button clicked!');
    // Navigate to edit form or show modal
  }
}

// ==========================================
// USAGE
// ==========================================

// Setup root element
const root = document.getElementById('root');
if (!root) {
  throw new Error('Root element not found');
}

// Create user
const user = new User({ name: 'John Doe', age: 30 });

// Create UserForm view
const userForm = new UserForm(root, user);
userForm.render();

// Create UserShow view (bisa ganti-ganti view)
// const userShow = new UserShow(root, user);
// userShow.render();
```

---

### Error yang Mungkin Terjadi

#### Error 1: Non-abstract class does not implement inherited abstract member

```typescript
// ❌ ERROR: Lupa implement abstract method
class UserForm extends View<User> {
  // ❌ Lupa implement template()
  // ❌ Lupa implement eventsMap()
}
```

**Error Message:**
```
Non-abstract class 'UserForm' does not implement inherited abstract member 'template' from class 'View'.
Non-abstract class 'UserForm' does not implement inherited abstract member 'eventsMap' from class 'View'.
```

**Solusi:**
```typescript
// ✅ IMPLEMENT semua abstract methods
class UserForm extends View<User> {
  template(): string {
    return `<div>...</div>`;
  }

  eventsMap(): EventsMap {
    return { 'click:.button': this.onClick };
  }
}
```

---

#### Error 2: Cannot create an instance of an abstract class

```typescript
// ❌ ERROR: Coba instantiate abstract class
const view = new View(root, user);
```

**Error Message:**
```
Cannot create an instance of an abstract class.
```

**Solusi:**
```typescript
// ✅ Gunakan concrete derived class
const view = new UserForm(root, user);  // ✅ OK
view.render();
```

---

#### Error 3: Property 'model' does not exist on type 'View'

```typescript
// ❌ ERROR: Akses model dari reference tipe View
abstract class View<T> {
  constructor(public parent: Element, public model: T) {}
}

const view: View<User> = new UserForm(root, user);
console.log(view.model);  // ❌ Error jika model private
```

**Solusi:**
```typescript
// ✅ Pastikan model adalah public property
abstract class View<T extends Model<any>> {
  constructor(
    public parent: Element,
    public model: T  // ✅ public
  ) {}
}

const view: View<User> = new UserForm(root, user);
console.log(view.model.get('name'));  // ✅ OK
```

---

#### Error 4: Type inference issues dengan generics

```typescript
// ❌ ERROR: Generic type tidak inferred
class UserForm extends View {
  // TypeScript bingung: Tipe T apa?
}
```

**Solusi:**
```typescript
// ✅ Specify generic type explicitly
class UserForm extends View<User> {
  // ✅ TypeScript tahu T = User
}
```

---

## 5. Kesimpulan

**Apa yang Kita Pelajari:**

1. **Composition vs Inheritance:** Dua pendekatan untuk mengekstrak reusable logic
2. **Composition Problems:** Bidirectional relationships, complex delegation, tight coupling
3. **Inheritance Benefits:** Unidirectional, automatic reuse, abstract enforcement, simpler DX
4. **Abstract Classes:** Base class yang tidak bisa di-instantiate, punya concrete + abstract methods
5. **Abstract Methods:** Methods yang WAJIB di-implementasi oleh derived classes
6. **Generics + Inheritance:** Kombinasi untuk type-safe, reusable view logic

**Konsep Kunci:**
- `abstract class` → Base class dengan reusable logic + abstract methods
- `abstract method` → Method signature tanpa implementation, WAJIB override
- `extends` keyword → Mewarisi logic dari base class
- Generic types `<T>` → Type-safe, flexible base classes
- TypeScript enforces abstract method implementation → Compile-time safety

**Keputusan Design:**
- ✅ Gunakan **Inheritance** untuk framework views
- ❌ Hindari **Composition** untuk kasus ini (too complex)
- ✅ Abstract classes → Reusable logic + enforcement
- ✅ Generics → Type-safe, flexible base classes

**Referensi Tambahan (TypeScript):**
- Abstract classes dan abstract members
- Inheritance dengan `extends` keyword
- Generic classes untuk type flexibility
- Method overriding dengan `super()`
- Type guards dan type narrowing

**Next Up:** Dengan abstract `View` class sebagai foundation, kita sekarang siap untuk membuat multiple view types (UserForm, UserShow, dll) dan mulai bekerja pada **Nested Views** - menempatkan satu view di dalam view lain!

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

### 2. Abstract Properties

```typescript
abstract class Base {
  abstract name: string;  // Abstract property
  abstract get value(): number;
  abstract set value(v: number);
}
```

### 3. Generic Abstract Classes

```typescript
abstract class View<T extends Model> {
  constructor(public model: T) {}
  abstract render(): void;
}

class UserView extends View<UserModel> {
  render(): void {
    // Implementation
  }
}
```

### 4. Extending Abstract Classes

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

// Cannot instantiate Animal
// const animal = new Animal(); // Error

// Can instantiate Dog
const dog = new Dog();
dog.makeSound(); // Woof!
dog.move();      // Moving...
```
