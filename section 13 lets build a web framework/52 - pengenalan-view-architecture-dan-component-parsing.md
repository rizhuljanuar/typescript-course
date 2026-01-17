# Pengenalan View Architecture dan Component Parsing

## 1. Inti Pembahasan (TL;DR)

Setelah menyelesaikan **Data Layer** (Model & Collection), instruktur mulai membangun **View Layer** untuk menampilkan HTML ke layar. Pendekatan yang digunakan adalah **Component-Based Architecture** yang mirip dengan React/Angular, di mana UI dipecah menjadi **discrete components** (UserShow, UserForm, UserEdit) yang masing-masing bertanggung jawab atas segmen HTML tertentu. Setiap **View Class** akan menghasilkan HTML, menangani **events** (click, input), bisa **dinamis** (dipasangkan dengan Model), dan bisa **dinest** satu sama lain untuk membentuk hierarki UI. Strategi pengembangan: buat satu component dulu (UserForm), lalu ekstrak logic reusable-nya untuk dipakai di component lain.

## 2. Visualisasi Konsep

### Tabel: Data Layer vs View Layer

| Aspek | Data Layer (Selesai) | View Layer (Akan Dibangun) |
|-------|---------------------|---------------------------|
| **Tujuan** | Mengelola data & business logic | Menampilkan HTML ke layar |
| **Komponen Utama** | Model, Collection, Attributes, Sync, Eventing | View classes (UserShow, UserForm, UserEdit) |
| **Responsibility** | Fetch, save, validate data | Render HTML, handle events, update UI |
| **Coupling** | Loose (reusable untuk semua models) | Tight (setiap view coupled dengan specific model) |
| **Hierarki** | Model ← Collection | UserEdit (parent) → UserShow + UserForm (children) |

### Diagram: Component Architecture (React-like Pattern)

```
┌─────────────────────────────────────────────────────────────────────────┐
│           COMPONENT ARCHITECTURE - USER EDIT PAGE                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  📱 UI YANG AKAN DIBUAT:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │              USER EDIT (Parent Component)                │   │   │
│  │  │  ┌───────────────────────────────────────────────────┐  │   │   │
│  │  │  │  USER SHOW (Child Component)                       │  │   │   │
│  │  │  │  ┌─────────────────────────────────────────────┐  │  │   │   │
│  │  │  │  │  User Detail                                  │  │  │   │   │
│  │  │  │  │  - Name: John Doe                             │  │  │   │   │
│  │  │  │  │  - Age: 30                                    │  │  │   │   │
│  │  │  │  │  - ID: 1                                      │  │  │   │   │
│  │  │  │  └─────────────────────────────────────────────┘  │  │   │   │
│  │  │  └───────────────────────────────────────────────────┘  │   │   │
│  │  │                                                         │   │   │
│  │  │  ┌───────────────────────────────────────────────────┐  │   │   │
│  │  │  │  USER FORM (Child Component)                       │  │   │   │
│  │  │  │  ┌─────────────────────────────────────────────┐  │  │   │   │
│  │  │  │  │  Form:                                        │  │  │   │   │
│  │  │  │  │  ┌─────────────────────────────────────┐    │  │  │   │   │
│  │  │  │  │  │  Name: [___________________]        │    │  │  │   │   │
│  │  │  │  │  ├─────────────────────────────────────┤    │  │  │   │   │
│  │  │  │  │  │  Age:  [_______]                     │    │  │  │   │   │
│  │  │  │  │  └─────────────────────────────────────┘    │  │  │   │   │
│  │  │  │  │                                               │  │  │   │   │
│  │  │  │  │  [Save Button]                                │  │  │   │   │
│  │  │  │  └─────────────────────────────────────────────┘  │  │   │   │
│  │  │  └───────────────────────────────────────────────────┘  │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🏗️ CLASS HIERARCHY:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  UserEdit (Parent View Class)                          │    │   │
│  │  │  - Bertanggung jawab atas seluruh section User Edit     │    │   │
│  │  │  - Menampung UserShow dan UserForm                      │    │   │
│  │  │                                                          │    │   │
│  │  │  ┌──────────────────────────────────────────────────┐  │    │   │
│  │  │  │  UserShow (Child View Class)                     │  │    │   │
│  │  │  │  - Menampilkan user detail (read-only)           │  │    │   │
│  │  │  │  - Coupled dengan Model<UserProps>               │  │    │   │
│  │  │  │  - Menampilkan: name, age, id                     │  │    │   │
│  │  │  └──────────────────────────────────────────────────┘  │    │   │
│  │  │                                                          │    │   │
│  │  │  ┌──────────────────────────────────────────────────┐  │    │   │
│  │  │  │  UserForm (Child View Class)                     │  │    │   │
│  │  │  │  - Menampilkan form untuk edit user              │  │    │   │
│  │  │  │  - Coupled dengan Model<UserProps>               │  │    │   │
│  │  │  │  - Handle events: input change, button click     │  │    │   │
│  │  │  │  - Form fields: name (input), age (input)        │  │    │   │
│  │  │  └──────────────────────────────────────────────────┘  │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🔄 RELASI MODEL-VIEW:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Model<UserProps> (Data)                                         │   │
│  │       │                                                          │   │
│  │       │  • Pass model instance ke view classes                  │   │
│  │       │  • View mengambil data dari model                       │   │
│  │       ▼                                                          │   │
│  │  ┌──────────────────────────────────────────────────────┐      │   │
│  │  │  UserShow  ←  Menampilkan data dari model            │      │   │
│  │  └──────────────────────────────────────────────────────┘      │   │
│  │                                                                  │   │
│  │  ┌──────────────────────────────────────────────────────┐      │   │
│  │  │  UserForm  ←  Edit data dan update ke model         │      │   │
│  │  └──────────────────────────────────────────────────────┘      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: React-like Component Composition (Context7 Reference)

```
┌─────────────────────────────────────────────────────────────────────────┐
│           COMPONENT COMPOSITION - REACT PATTERN REFERENCE                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  📚 DARI CONTEXT7 - React Component Composition:                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // React Example - Nested Components                           │   │
│  │  export default function App() {                                │   │
│  │    return (                                                     │   │
│  │      <>                                                         │   │
│  │        <FancyText title text="Get Inspired App" />             │   │
│  │        <InspirationGenerator>                                   │   │
│  │          <Copyright year={2004} />                              │   │
│  │        </InspirationGenerator>                                  │   │
│  │      </>                                                         │   │
│  │    );                                                            │   │
│  │  }                                                               │   │
│  │                                                                  │   │
│  │  // Atau Gallery dengan nested Images:                          │   │
│  │  export default function Gallery() {                            │   │
│  │    return (                                                     │   │
│  │      <section>                                                  │   │
│  │        <h1>Inspiring Sculptures</h1>                           │   │
│  │        <Image />                                               │   │
│  │        <Image />                                               │   │
│  │        <Image />                                               │   │
│  │      </section>                                                │   │
│  │    );                                                            │   │
│  │  }                                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🎯 FRAMEWORK KITA - TypeScript Classes:                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // UserEdit (Parent Component)                                  │   │
│  │  class UserEdit {                                               │   │
│  │    // ...                                                        │   │
│  │                                                                  │   │
│  │    render() {                                                   │   │
│  │      return `                                                    │   │
│  │        <div>                                                     │   │
│  │          ${this.userShow.render()}   ⭐ Nest child 1            │   │
│  │          ${this.userForm.render()}   ⭐ Nest child 2            │   │
│  │        </div>                                                    │   │
│  │      `;                                                          │   │
│  │    }                                                             │   │
│  │  }                                                               │   │
│  │                                                                  │   │
│  │  // UserShow (Child Component)                                   │   │
│  │  class UserShow {                                               │   │
│  │    constructor(private model: Model<UserProps>) {}              │   │
│  │                                                                  │   │
│  │    render() {                                                   │   │
│  │      return `                                                    │   │
│  │        <div>                                                     │   │
│  │          Name: ${this.model.get('name')}                        │   │
│  │          Age: ${this.model.get('age')}                          │   │
│  │        </div>                                                    │   │
│  │      `;                                                          │   │
│  │    }                                                             │   │
│  │  }                                                               │   │
│  │                                                                  │   │
│  │  // UserForm (Child Component)                                   │   │
│  │  class UserForm {                                               │   │
│  │    constructor(private model: Model<UserProps>) {}              │   │
│  │                                                                  │   │
│  │    render() {                                                   │   │
│  │      return `                                                    │   │
│  │        <form>                                                    │   │
│  │          <input value="${this.model.get('name')}" />            │   │
│  │          <input value="${this.model.get('age')}" />             │   │
│  │          <button>Save</button>                                   │   │
│  │        </form>                                                   │   │
│  │      `;                                                          │   │
│  │    }                                                             │   │
│  │  }                                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  💡 PERBANDINGAN REACT vs FRAMEWORK KITA:                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Aspect              │ React                     │ Our Framework │   │
│  │  --------------------│--------------------------│--------------  │   │
│  │  Syntax              │ JSX                       │ Template Literals│   │
│  │  Component Type      │ Function/Class Components │ Classes only   │   │
│  │  Rendering           │ Virtual DOM               │ Direct HTML    │   │
│  │  State Management    │ useState Hook             │ Model classes  │   │
│  │  Event Handling      │ onClick={...}             │ addEventListener│   │
│  │  Composition         │ <Parent><Child /></Parent>│ Nest render()  │   │
│  │  Props Passing       │ props={data}              │ Constructor    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Visualisasi: View Requirements

```
┌─────────────────────────────────────────────────────────────────────────┐
│              VIEW CLASS REQUIREMENTS                                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ✅ REQUIREMENT 1: PRODUCE HTML                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Setiap View Class harus punya method untuk menghasilkan HTML   │   │
│  │                                                                  │   │
│  │  class UserShow {                                               │   │
│  │    render(): string {  ⭐ Return HTML string                   │   │
│  │      return `                                                    │   │
│  │        <div>                                                     │   │
│  │          <h1>User Details</h1>                                  │   │
│  │          <p>Name: ${this.model.get('name')}</p>                 │   │
│  │        </div>                                                    │   │
│  │      `;                                                          │   │
│  │    }                                                             │   │
│  │  }                                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ✅ REQUIREMENT 2: NESTING CAPABILITY                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Satu view bisa berisi view lain (parent-child relationship)    │   │
│  │                                                                  │   │
│  │  class UserEdit {                                               │   │
│  │    private userShow: UserShow;                                  │   │
│  │    private userForm: UserForm;                                  │   │
│  │                                                                  │   │
│  │    constructor(model: Model<UserProps>) {                       │   │
│  │      this.userShow = new UserShow(model);  ⭐ Create child 1    │   │
│  │      this.userForm = new UserForm(model);  ⭐ Create child 2    │   │
│  │    }                                                             │   │
│  │                                                                  │   │
│  │    render(): string {                                           │   │
│  │      return `                                                    │   │
│  │        <div>                                                     │   │
│  │          ${this.userShow.render()}  ⭐ Nest child 1 HTML        │   │
│  │          ${this.userForm.render()}  ⭐ Nest child 2 HTML        │   │
│  │        </div>                                                    │   │
│  │      `;                                                          │   │
│  │    }                                                             │   │
│  │  }                                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ✅ REQUIREMENT 3: EVENT HANDLING                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  View harus bisa handle user interactions (click, input, dll)   │   │
│  │                                                                  │   │
│  │  class UserForm {                                               │   │
│  │    constructor(private model: Model<UserProps>) {}              │   │
│  │                                                                  │   │
│  │    eventsMap(): {  ⭐ Define event handlers                    │   │
│  │      'click:.save-btn': this.onSaveClick                        │   │
│  │    }                                                             │   │
│  │                                                                  │   │
│  │    onSaveClick = (): void => {                                   │   │
│  │      console.log('Save button clicked!');                       │   │
│  │      // Save logic...                                           │   │
│  │    }                                                             │   │
│  │  }                                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ✅ REQUIREMENT 4: MODEL COUPLING                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  View akan tightly coupled dengan Model tertentu               │   │
│  │                                                                  │   │
│  │  class UserShow {                                               │   │
│  │    // ⭐ Tightly coupled dengan Model<UserProps>               │   │
│  │    constructor(private model: Model<UserProps>) {              │   │
│  │      // View menerima model instance                           │   │
│  │      // dan menggunakannya untuk render data                   │   │
│  │    }                                                             │   │
│  │                                                                  │   │
│  │    render(): string {                                           │   │
│  │      return `                                                    │   │
│  │        <div>                                                     │   │
│  │          <p>Name: ${this.model.get('name')}</p>  ⭐ Use model  │   │
│  │          <p>Age: ${this.model.get('age')}</p>    ⭐ Use model  │   │
│  │        </div>                                                    │   │
│  │      `;                                                          │   │
│  │    }                                                             │   │
│  │  }                                                               │   │
│  │                                                                  │   │
│  │  // Catatan:                                                    │   │
│  │  // - Tidak seperti Collection yang generic                    │   │
│  │  // - View classes spesifik untuk model tertentu               │   │
│  │  // - UserShow hanya bisa untuk Model<UserProps>               │   │
│  │  // - Tidak ada UserShow<Model<BlogPostProps>>                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ✅ REQUIREMENT 5: HTML ELEMENT ACCESS                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  View harus bisa akses & manipulasi DOM elements               │   │
│  │                                                                  │   │
│  │  class UserForm {                                               │   │
│  │    constructor(private model: Model<UserProps>) {}              │   │
│  │                                                                  │   │
│  │    onNameInput = (): void => {                                   │   │
│  │      // ⭐ Reach into HTML dan read user input                 │   │
│  │      const nameInput = document.querySelector('.name-input');   │   │
│  │                                                                  │   │
│  │      if (nameInput) {                                            │   │
│  │        const value = nameInput.value;  ⭐ Read input value     │   │
│  │        this.model.set('name', value);    ⭐ Update model       │   │
│  │      }                                                           │   │
│  │    }                                                             │   │
│  │  }                                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: Development Strategy

```
┌─────────────────────────────────────────────────────────────────────────┐
│            DEVELOPMENT STRATEGY - ITERATIVE APPROACH                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  🎯 GOAL: Build reusable View framework                                 │
│                                                                         │
│  📋 PHASE 1: IMPLEMENT ONE COMPONENT (UserForm)                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Focus: Membuat UserForm bekerja dengan baik                   │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  UserForm                                               │    │   │
│  │  │  ┌──────────────────────────────────────────────────┐  │    │   │
│  │  │  │  • Render form HTML                             │  │    │   │
│  │  │  │  • Handle events (button click, input change)    │  │    │   │
│  │  │  │  • Coupled dengan Model<UserProps>              │  │    │   │
│  │  │  │  • Read/write data from/to model                 │  │    │   │
│  │  │  └──────────────────────────────────────────────────┘  │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  Deliverables:                                                    │   │
│  │  ✅ UserForm bisa render form HTML                               │   │
│  │  ✅ UserForm bisa handle user events                              │   │
│  │  ✅ UserForm bisa update model saat user input                    │   │
│  │  ✅ UserForm bisa save data ke API                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  📋 PHASE 2: EXTRACT REUSABLE LOGIC                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Setelah UserForm bekerja, extract logic yang reusable         │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  Reusable Logic → Base View Class                      │    │   │
│  │  │  ┌──────────────────────────────────────────────────┐  │    │   │
│  │  │  │  • HTML rendering logic                          │  │    │   │
│  │  │  │  • Event binding logic                           │  │    │   │
│  │  │  │  • Element access logic                          │  │    │   │
│  │  │  │  • Model integration logic                       │  │    │   │
│  │  │  └──────────────────────────────────────────────────┘  │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  Deliverables:                                                    │   │
│  │  ✅ Base View class dengan reusable logic                         │   │
│  │  ✅ Generic methods untuk semua view types                        │   │
│  │  ✅ UserForm refactored untuk extend Base View                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  📋 PHASE 3: IMPLEMENT OTHER COMPONENTS                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Gunakan reusable logic untuk implement UserShow & UserEdit    │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  UserShow                                               │    │   │
│  │  │  ┌──────────────────────────────────────────────────┐  │    │   │
│  │  │  │  • Extend Base View                              │  │    │   │
│  │  │  │  • Render user detail (read-only)                │  │    │   │
│  │  │  │  • Display model data                            │  │    │   │
│  │  │  └──────────────────────────────────────────────────┘  │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  UserEdit                                               │    │   │
│  │  │  ┌──────────────────────────────────────────────────┐  │    │   │
│  │  │  │  • Extend Base View                              │  │    │   │
│  │  │  │  • Nest UserShow dan UserForm                    │  │    │   │
│  │  │  │  • Combine children HTML                         │  │    │   │
│  │  │  └──────────────────────────────────────────────────┘  │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  Deliverables:                                                    │   │
│  │  ✅ UserShow bisa display user detail                            │   │
│  │  ✅ UserEdit bisa nest UserShow & UserForm                        │   │
│  │  ✅ Semua views inherit dari Base View                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  💡 STRATEGI INI SAMA DENGAN MODEL DEVELOPMENT:                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Sebelumnya (Model):                                             │   │
│  │  1. Implement User class dulu                                   │   │
│  │  2. Extract logic ke Model, Sync, Attributes, Eventing         │   │
│  │  3. Gunakan untuk model lain (BlogPost, Image, dll)            │   │
│  │                                                                  │   │
│  │  Sekarang (View):                                                │   │
│  │  1. Implement UserForm dulu                                     │   │
│  │  2. Extract logic ke Base View class                           │   │
│  │  3. Gunakan untuk view lain (UserShow, UserEdit, dll)         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Review Data Layer yang Sudah Selesai

Instruktur meninjau apa yang sudah dibangun:

```typescript
// Data Layer Components:

// 1. Model<T>
//    - Menyimpan data (Attributes)
//    - Event handling (Eventing)
//    - Sync dengan API (ApiSync)
//    - Methods: get(), set(), on(), fetch(), save()

// 2. Collection<T, K>
//    - Menampung array of models
//    - Fetch data dari API
//    - Deserialize JSON → Model instances
//    - Event handling untuk change events

// Usage:
const userCollection = User.buildUserCollection();
userCollection.on('change', () => {
  console.log('Users loaded:', userCollection.models);
});
userCollection.fetch();
```

**Status Data Layer:**
- ✅ Model class reusable dan generic
- ✅ Collection class reusable dan generic
- ✅ Event handling system sudah ada
- ✅ API synchronization sudah bekerja
- ✅ Bisa representasi berbagai resources (users, posts, images, dll)

**Masalah:**
- ❌ Tidak ada UI untuk menampilkan data
- ❌ Tidak ada cara untuk render HTML
- ❌ Tidak ada event handling untuk user interactions

### Langkah 2: Pendekatan Component-Based Architecture

Instruktur memilih pendekatan yang mirip dengan **React/Angular**:

**Dari Context7 - React Component Architecture:**

> React memecah UI menjadi **reusable components** yang bisa **dinest** satu sama lain. Setiap component bertanggung jawab atas segmen UI tertentu dan menerima **props** untuk konfigurasi.

**Dalam Framework Kita:**
- **View Classes** = Components
- **Model instances** = Props (data source)
- **Nesting** = Parent-child relationships
- **Template literals** = JSX (untuk HTML generation)

**Alasan Memilih Component-Based Approach:**
1. **Modular** - Setiap section HTML terpisah dalam class
2. **Reusable** - Logic bisa diekstrak dan dipakai ulang
3. **Maintainable** - Perubahan pada satu component tidak affect lain
4. **Scalable** - Mudah menambah component baru
5. **Testable** - Setiap component bisa di-test secara独立

### Langkah 3: Definisikan UI yang Akan Dibangun

Instruktur mendefinisikan target UI:

```
Target: User Edit Page

Layout:
┌─────────────────────────────┐
│  USER SHOW                  │  ← Menampilkan user detail (read-only)
│  ┌───────────────────────┐  │
│  │ Name: John Doe        │  │
│  │ Age: 30               │  │
│  │ ID: 1                 │  │
│  └───────────────────────┘  │
├─────────────────────────────┤
│  USER FORM                  │  ← Form untuk edit user
│  ┌───────────────────────┐  │
│  │ Name: [___________]   │  │
│  │ Age:  [_____]         │  │
│  │ [Save Button]         │  │
│  └───────────────────────┘  │
└─────────────────────────────┘

Component Breakdown:
- UserEdit (Parent) → Container untuk seluruh section
- UserShow (Child) → Display user detail
- UserForm (Child) → Form untuk edit user
```

**Component Responsibilities:**

| Component | Responsibility | Data Source |
|-----------|---------------|-------------|
| **UserShow** | Display user detail (read-only) | `Model<UserProps>` |
| **UserForm** | Form untuk edit user, handle input | `Model<UserProps>` |
| **UserEdit** | Container, nest UserShow & UserForm | `Model<UserProps>` |

### Langkah 4: Definisikan View Requirements

Instruktur merinci 5 requirements utama untuk View classes:

#### Requirement 1: Produce HTML

```typescript
// Setiap View harus bisa menghasilkan HTML

interface View {
  render(): string;  // Return HTML string
}

// Example:
class UserShow {
  render(): string {
    return `
      <div class="user-show">
        <h1>User Details</h1>
        <p>Name: ${this.model.get('name')}</p>
        <p>Age: ${this.model.get('age')}</p>
      </div>
    `;
  }
}
```

#### Requirement 2: Nesting Capability

```typescript
// View bisa meng-embed view lain

class UserEdit {
  private userShow: UserShow;
  private userForm: UserForm;

  constructor(model: Model<UserProps>) {
    this.userShow = new UserShow(model);
    this.userForm = new UserForm(model);
  }

  render(): string {
    return `
      <div class="user-edit">
        ${this.userShow.render()}  <!-- Embed UserShow HTML -->
        ${this.userForm.render()}  <!-- Embed UserForm HTML -->
      </div>
    `;
  }
}
```

**Pattern ini sama dengan React:**
```typescript
// React
<div>
  <UserShow user={user} />
  <UserForm user={user} />
</div>

// Framework Kita
<div>
  ${userShow.render()}
  ${userForm.render()}
</div>
```

#### Requirement 3: Event Handling

```typescript
// View harus handle user interactions

class UserForm {
  eventsMap(): { [key: string]: Function } {
    return {
      'click:.save-btn': this.onSaveClick,
      'input:.name-input': this.onNameInput,
      'input:.age-input': this.onAgeInput
    };
  }

  onSaveClick = (): void => {
    console.log('Save clicked!');
    this.model.save();
  }

  onNameInput = (): void => {
    const input = document.querySelector('.name-input');
    if (input) {
      this.model.set('name', input.value);
    }
  }
}
```

**Event Handling Strategy:**
- Define event handlers di dalam view class
- Map events ke CSS selectors
- Bind events saat view di-render
- Update model saat user interact

#### Requirement 4: Model Coupling

```typescript
// View classes TIGHTLY COUPLED dengan model

class UserShow {
  // ⚠️ TIDAK GENERIC - Spesifik untuk Model<UserProps>
  constructor(private model: Model<UserProps>) {}

  render(): string {
    return `
      <div>
        <p>Name: ${this.model.get('name')}</p>  <!-- Use model.get() -->
        <p>Age: ${this.model.get('age')}</p>    <!-- Use model.get() -->
      </div>
    `;
  }
}

// Perbedaan dengan Collection:
// Collection<T, K>  ← GENERIC, bisa untuk semua models
// UserShow          ← NOT GENERIC, hanya untuk User
```

**Kenapa Tightly Coupled?**
- View menampilkan data spesifik dari model
- UserShow butuh field 'name' dan 'age'
- Tidak masuk akal membuat generic view
- Lebih mudah dan lebih explicit

#### Requirement 5: HTML Element Access

```typescript
// View harus bisa akses DOM elements

class UserForm {
  onNameInput = (): void => {
    // ⭐ Reach into HTML dan read value
    const nameInput = document.querySelector<HTMLInputElement>('.name-input');

    if (nameInput) {
      const value = nameInput.value;  // Read user input
      this.model.set('name', value);  // Update model
    }
  }

  onSaveClick = (): void => {
    // Read semua form values
    const nameInput = document.querySelector<HTMLInputElement>('.name-input');
    const ageInput = document.querySelector<HTMLInputElement>('.age-input');

    if (nameInput && ageInput) {
      this.model.set('name', nameInput.value);
      this.model.set('age', parseInt(ageInput.value));

      // Save ke API
      this.model.save();
    }
  }
}
```

**Use Cases untuk Element Access:**
1. Read user input dari form fields
2. Update model saat user types
3. Validate input values
4. Show/hide elements based on state
5. Focus elements programmatically

### Langkah 5: Strategy Development - Iterative Approach

Instruktur menetapkan strategi development yang mirip dengan pembuatan Model:

**Strategi:**
1. **Implement satu component dulu** (UserForm)
2. **Get it working perfectly**
3. **Extract reusable logic** ke Base View class
4. **Implement other components** dengan base class

**Kenapa Strategi Ini?**

| Approach | Kelebihan |
|----------|-----------|
| **Implement one, extract pattern** | • Bisa fokus pada satu use case<br>• Logic terbukti bekerja sebelum di-ekstrak<br>• Lebih mudah refactoring<br>• Pattern yang dihasilkan lebih practical |

**Timeline Development:**

```
Phase 1: UserForm Implementation
├─ Render form HTML
├─ Handle events (click, input)
├─ Read/write to model
└─ Test thoroughly

Phase 2: Extract Reusable Logic
├─ Identify common patterns
├─ Create Base View class
├─ Move generic logic to base
└─ Refactor UserForm to extend base

Phase 3: Implement Other Components
├─ UserShow using Base View
├─ UserEdit using Base View
└─ Test all components together
```

**Paralel dengan Model Development:**

```typescript
// Sebelumnya - Model Development:
// 1. User class dengan semua logic
// 2. Extract → Model, Sync, Attributes, Eventing
// 3. Gunakan untuk BlogPost, Image, dll

// Sekarang - View Development:
// 1. UserForm dengan semua logic
// 2. Extract → Base View class
// 3. Gunakan untuk UserShow, UserEdit, dll
```

### Langkah 6: Referensi ke React Component Pattern

Instruktur mengaitkan konsep dengan React pattern dari Context7:

**React Pattern (Context7):**

```typescript
// React Component Composition
function Gallery() {
  return (
    <section>
      <h1>Inspiring Sculptures</h1>
      <Image />
      <Image />
      <Image />
    </section>
  );
}

function Image() {
  return (
    <img
      src="https://i.imgur.com/ZF6s192.jpg"
      alt="Floralis Genérica"
    />
  );
}
```

**Framework Kita - Similar Pattern:**

```typescript
// Component Composition dengan Classes
class Gallery {
  private images: Image[] = [];

  constructor(images: string[]) {
    this.images = images.map(url => new Image(url));
  }

  render(): string {
    return `
      <section>
        <h1>Inspiring Sculptures</h1>
        ${this.images.map(img => img.render()).join('')}
      </section>
    `;
  }
}

class Image {
  constructor(private url: string) {}

  render(): string {
    return `<img src="${this.url}" alt="Sculpture" />`;
  }
}
```

**Perbandingan Konsep:**

| React | Framework Kita |
|-------|---------------|
| `<Gallery />` | `new Gallery().render()` |
| `<Image />` | `new Image().render()` |
| JSX | Template Literals |
| `props={data}` | `constructor(model)` |
| `onClick={...}` | Event bindings |
| Virtual DOM | Direct HTML manipulation |

### Langkah 7: Preparation untuk Next Video

Instruktur menutup dengan preparation untuk implementasi:

**Next Steps:**
1. ✅ Architecture sudah didefinisikan
2. ✅ Requirements sudah jelas
3. ✅ Strategy development sudah ditetapkan
4. ⏳ Mulai coding UserForm di next video

**Yang Akan Dibuat:**
```typescript
// UserForm.ts (skeleton)
export class UserForm {
  constructor(private model: Model<UserProps>) {}

  render(): string {
    // TODO: Return form HTML
    return '';
  }

  // TODO: Implement event handlers
  // TODO: Implement model integration
  // TODO: Implement form submission
}
```

## 4. Bedah Konsep & Preview

### Konsep: Component vs Monolithic

```
┌─────────────────────────────────────────────────────────────────────────┐
│        MONOLITHIC vs COMPONENT-BASED APPROACH                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ❌ MONOLITHIC APPROACH (Semua di satu tempat):                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  function renderUserEditPage() {                                │   │
│  │    return `                                                     │   │
│  │      <div>                                                      │   │
│  │        <!-- User Show Section -->                               │   │
│  │        <h1>User Details</h1>                                   │   │
│  │        <p>Name: ${user.name}</p>                               │   │
│  │        <p>Age: ${user.age}</p>                                 │   │
│  │                                                                  │   │
│  │        <!-- User Form Section -->                               │   │
│  │        <h2>Edit User</h2>                                      │   │
│  │        <input value="${user.name}" />                           │   │
│  │        <input value="${user.age}" />                            │   │
│  │        <button onclick="saveUser()">Save</button>               │   │
│  │      </div>                                                     │   │
│  │    `;                                                           │   │
│  │  }                                                               │   │
│  │                                                                  │   │
│  │  // Masalah:                                                     │   │
│  │  // • Satu function besar untuk semua UI                       │   │
│  │  // • Sulit untuk reuse user show section                       │   │
│  │  // • Sulit untuk test individual sections                      │   │
│  │  // • Perubahan di satu section affect seluruh function         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ✅ COMPONENT-BASED APPROACH (Pecah menjadi classes):                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  class UserShow {                                               │   │
│  │    render(): string { ... }  ← Fokus hanya user show           │   │
│  │  }                                                               │   │
│  │                                                                  │   │
│  │  class UserForm {                                               │   │
│  │    render(): string { ... }  ← Fokus hanya user form           │   │
│  │  }                                                               │   │
│  │                                                                  │   │
│  │  class UserEdit {                                               │   │
│  │    render(): string {                                           │   │
│  │      return `                                                    │   │
│  │        <div>                                                     │   │
│  │          ${this.userShow.render()}  ← Compose children         │   │
│  │          ${this.userForm.render()}                              │   │
│  │        </div>                                                    │   │
│  │      `;                                                          │   │
│  │    }                                                             │   │
│  │  }                                                               │   │
│  │                                                                  │   │
│  │  // Keuntungan:                                                 │   │
│  │  // • Setiap class bertanggung jawab atas satu section         │   │
│  │  // • UserShow bisa dipakai di tempat lain                     │   │
│  │  // • Bisa test UserShow secara independent                     │   │
│  │  // • Perubahan di UserShow tidak affect UserForm              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Preview: Arsitektur yang Akan Dibangun

```
┌─────────────────────────────────────────────────────────────────────────┐
│                 COMPLETE ARCHITECTURE PREVIEW                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  📦 DATA LAYER (✅ SELESAI):                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │   │
│  │  │ Model<T>     │  │ Collection<T,│  │ Attributes<T>│          │   │
│  │  │              │  │ K>           │  │              │          │   │
│  │  └──────────────┘  └──────────────┘  └──────────────┘          │   │
│  │                                                                  │   │
│  │  ┌──────────────┐  ┌──────────────┐                            │   │
│  │  │ Eventing     │  │ ApiSync<T>   │                            │   │
│  │  │              │  │              │                            │   │
│  │  └──────────────┘  └──────────────┘                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🎨 VIEW LAYER (🚧 AKAN DIBANGUN):                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │              Base View (Generic)                       │    │   │
│  │  │  ┌──────────────────────────────────────────────────┐  │    │   │
│  │  │  │  • render(): string                              │  │    │   │
│  │  │  │  • eventsMap(): { [key: string]: Function }      │  │    │   │
│  │  │  │  • bindEvents(): void                            │  │    │   │
│  │  │  │  • model: Model<T>                                │  │    │   │
│  │  │  └──────────────────────────────────────────────────┘  │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                            ▲                                     │   │
│  │                            │                                     │   │
│  │          ┌─────────────────┼─────────────────┐                  │   │
│  │          │                 │                 │                  │   │
│  │  ┌───────┴───────┐ ┌───────┴───────┐ ┌───────┴───────┐          │   │
│  │  │  UserShow     │ │  UserForm     │ │  UserEdit     │          │   │
│  │  │               │ │               │ │               │          │   │
│  │  │ Extend Base   │ │ Extend Base   │ │ Extend Base   │          │   │
│  │  └───────────────┘ └───────────────┘ └───────────────┘          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🔄 INTEGRATION:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Model<UserProps> ← provides data to → View Classes            │   │
│  │                                                                  │   │
│  │  User Collection ← fetches → User Models                        │   │
│  │        │                                                         │   │
│  │        │  (pass model to view)                                  │   │
│  │        ▼                                                         │   │
│  │  UserEdit View ← renders → HTML with UserShow + UserForm        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Ringkasan

| Konsep | Penjelasan |
|--------|------------|
| **View Layer** | Layer untuk menampilkan HTML ke layar |
| **Component-Based Architecture** | Pecah UI menjadi discrete components (classes) |
| **View Classes** | Setiap class bertanggung jawab atas segmen HTML tertentu |
| **Nesting** | Satu view bisa berisi view lain (parent-child) |
| **Model Coupling** | View classes tightly coupled dengan specific model |
| **Event Handling** | View harus handle user interactions (click, input, dll) |
| **HTML Element Access** | View harus bisa read/write DOM elements |
| **Iterative Development** | Buat satu component dulu, extract reusable logic, implement others |

**5 Requirements View Classes:**
1. ✅ Produce HTML - `render(): string`
2. ✅ Nesting capability - Embed child views
3. ✅ Event handling - Handle user interactions
4. ✅ Model coupling - Tightly coupled dengan specific model
5. ✅ Element access - Read/write DOM elements

**Development Strategy:**
1. Phase 1: Implement UserForm (get it working)
2. Phase 2: Extract reusable logic to Base View class
3. Phase 3: Implement UserShow & UserEdit using Base View

**Parallels with React:**
- Component composition pattern
- Parent-child relationships
- Props passing (via constructor)
- Event handling
- Reusability

**Key Takeaways:**
1. ✅ Data Layer selesai (Model, Collection)
2. ✅ View Layer akan menggunakan Component-Based Architecture
3. ✅ Setiap View class bertanggung jawab atas segmen HTML tertentu
4. ✅ View bisa di-nest untuk membentuk hierarki UI
5. ✅ View classes tightly coupled dengan model (tidak generic)
6. ✅ Strategy: Implement UserForm dulu, extract logic, implement others
7. ✅ Pattern mirip dengan React component architecture

---

*Video ini memperkenalkan View Architecture dan Component-Based approach untuk membangun UI layer. Next video akan mulai implementasi UserForm class.*
