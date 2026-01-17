# Integrasi Model ke View - Menampilkan Data di Template

## 1. Inti Pembahasan (TL;DR)

Instruktur mengintegrasikan **Model** ke dalam **View** (UserForm) dengan menambahkan `model` property di constructor. View sekarang menerima **User model instance** sebagai parameter dan menampilkan propertinya di template menggunakan **template literal interpolation**. Process: Update UserForm constructor dengan `model` parameter → Import User class → Create User instance dengan `User.buildUser()` → Pass ke UserForm constructor → Gunakan `this.model.get()` di template dengan `${...}` untuk menampilkan data. Hasil: Name dan Age berhasil ditampilkan!

## 2. Visualisasi Konsep

### Tabel: View Sebelum vs Sesudah Model Integration

| Aspect | Sebelum (Tanpa Model) | Sesudah (Dengan Model) |
|--------|----------------------|-------------------------|
| **Constructor** | `constructor(public parent: Element)` | `constructor(public parent: Element, public model: User)` |
| **Data Source** | Hardcoded di template | Dinamis dari model instance |
| **Template** | Static HTML saja | HTML dengan interpolation `${this.model.get()}` |
| **Reusability** | Tidak reusable | Reusable untuk berbagai user data |
| **Coupling** | Tidak coupled dengan model | Tightly coupled dengan User model |

### Diagram: Constructor Update - Model Parameter

```
┌─────────────────────────────────────────────────────────────────────────┐
│            CONSTRUCTOR UPDATE - MENAMBAHKAN MODEL PARAMETER              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  📝 SEBELUM (Tanpa Model):                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  export class UserForm {                                        │   │
│  │    constructor(public parent: Element) {}                     │   │
│  │    //                          ^^^^^^^^^^^                     │   │
│  │    //                          1 parameter saja               │   │
│  │                                                                  │   │
│  │    template(): string {                                         │   │
│  │      return `                                                    │   │
│  │        <div>                                                     │   │
│  │          <h1>User Form</h1>                                     │   │
│  │          <input />                                             │   │
│  │          <button>Click Me</button>                              │   │
│  │        </div>                                                    │   │
│  │      `;                                                          │   │
│  │    }                                                             │   │
│  │  }                                                               │   │
│  │                                                                  │   │
│  │  // Usage:                                                       │   │
│  │  const form = new UserForm(rootElement);  ⚠️ No model          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ✅ SESUDAH (Dengan Model):                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  export class UserForm {                                        │   │
│  │    constructor(                                                 │   │
│  │      public parent: Element,                                    │   │
│  │      public model: User  ⭐ Model parameter ditambah           │   │
│  │    ) {}                                                         │   │
│  │                                                                  │   │
│  │    template(): string {                                         │   │
│  │      return `                                                    │   │
│  │        <div>                                                     │   │
│  │          <h1>User Form</h1>                                     │   │
│  │          <div>Name: ${this.model.get('name')}</div>  ⭐ Data   │   │
│  │          <div>Age: ${this.model.get('age')}</div>    ⭐ Data   │   │
│  │          <input />                                             │   │
│  │          <button>Click Me</button>                              │   │
│  │        </div>                                                    │   │
│  │      `;                                                          │   │
│  │    }                                                             │   │
│  │  }                                                               │   │
│  │                                                                  │   │
│  │  // Usage:                                                       │   │
│  │  const user = User.buildUser({ name: 'JOHN', age: 20 });      │   │
│  │  const form = new UserForm(rootElement, user);  ✅ Dengan model│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🔍 PARAMETER PROPERTIES DETAIL:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  constructor(                                                   │   │
│  │    public parent: Element,  ⭐ Parameter 1 - DOM element       │   │
│  │    public model: User       ⭐ Parameter 2 - Model instance     │   │
│  │  ) {}                                                           │   │
│  │                                                                  │   │
│  │  // Ini adalah TypeScript "Parameter Properties" feature:     │   │
│  │  // Otomatis create & initialize properties                    │   │
│  │                                                                  │   │
│  │  // Equivalent to:                                              │   │
│  │  class UserForm {                                              │   │
│  │    public parent: Element;                                    │   │
│  │    public model: User;                                        │   │
│  │                                                                  │   │
│  │    constructor(parent: Element, model: User) {               │   │
│  │      this.parent = parent;                                    │   │
│  │      this.model = model;                                      │   │
│  │    }                                                           │   │
│  │  }                                                             │   │
│  │                                                                  │   │
│  │  // Access:                                                    │   │
│  │  const form = new UserForm(root, user);                      │   │
│  │  console.log(form.parent);  // <div id="root"></div>          │   │
│  │  console.log(form.model);   // User { attributes: {...} }    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: Template Literal Interpolation

```
┌─────────────────────────────────────────────────────────────────────────┐
│           TEMPLATE LITERAL INTERPOLATION - DISPLAY MODEL DATA            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  💡 TEMPLATE LITERAL SYNTAX:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  return `                                                        │   │
│  │    <div>Name: ${this.model.get('name')}</div>                  │   │
│  │              ^^^^^^^^^^^^^^^^^^^^^^^^                           │   │
│  │              Interpolation syntax                                │   │
│  │  `;                                                             │   │
│  │                                                                  │   │
│  │  // Bagian-bagian:                                              │   │
│  │  // ${          - Start interpolation                            │   │
│  │  //   ...        - Expression                                   │   │
│  │  // }           - End interpolation                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🎯 WORKING WITH MODEL.GET():                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Model properties diakses via .get() method:                │   │
│  │  this.model.get('name')  → 'JOHN'  (string)                   │   │
│  │  this.model.get('age')   → 20      (number)                   │   │
│  │                                                                  │   │
│  │  // Di dalam template literal:                                 │   │
│  │  `Name: ${this.model.get('name')}`                             │   │
│  │  // Result: "Name: JOHN"                                        │   │
│  │                                                                  │   │
│  │  `Age: ${this.model.get('age')}`                               │   │
│  │  // Result: "Age: 20"                                         │   │
│  │                                                                  │   │
│  │  // ⚠️ PENTING: Gunakan backticks (`), bukan quotes!          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  📊 COMPLETE EXAMPLE:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  template(): string {                                           │   │
│  │    return `                                                     │   │
│  │      <div>                                                      │   │
│  │        <h1>User Form</h1>                                      │   │
│  │                                                                 │   │
│  │        <!-- Display user name -->                               │   │
│  │        <div>                                                   │   │
│  │          Name: ${this.model.get('name')}  ⭐ Interpolation    │   │
│  │        </div>                                                   │   │
│  │                                                                 │   │
│  │        <!-- Display user age -->                                │   │
│  │        <div>                                                   │   │
│  │          Age: ${this.model.get('age')}  ⭐ Interpolation     │   │
│  │        </div>                                                   │   │
│  │                                                                 │   │
│  │        <input />                                               │   │
│  │        <button>Click Me</button>                                │   │
│  │      </div>                                                     │   │
│  │    `;                                                           │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Rendered HTML:                                              │   │
│  │  // <div>                                                       │   │
│  │  //   <h1>User Form</h1>                                        │   │
│  │  //   <div>Name: JOHN</div>  ← Data dari model!              │   │
│  │  //   <div>Age: 20</div>    ← Data dari model!              │   │
│  │  //   <input />                                                 │   │
│  │  //   <button>Click Me</button>                                │   │
│  │  // </div>                                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🔄 DATA FLOW:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1️⃣ CREATE USER INSTANCE                                         │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  const user = User.buildUser({                          │    │   │
│  │  │    name: 'JOHN',                                         │    │   │
│  │  │    age: 20                                               │    │   │
│  │  │  });                                                      │    │   │
│  │  │                                                          │    │   │
│  │  │  // User instance dibuat dengan data initial              │    │   │
│  │  │  // user.get('name') → 'JOHN'                            │    │   │
│  │  │  // user.get('age') → 20                                 │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                           │                                         │   │
│  │                           ▼                                         │   │
│  │  2️⃣ CREATE USERFORM WITH MODEL                                     │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  const form = new UserForm(rootElement, user);          │    │   │
│  │  │  //                              ^^^^                  │    │   │
│  │  │  //                              Pass user instance      │    │   │
│  │  │                                                          │    │   │
│  │  │  // form.model → user instance                          │    │   │
│  │  │  // form.model.get('name') → 'JOHN'                      │    │   │
│  │  │  // form.model.get('age') → 20                           │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                           │                                         │   │
│  │                           ▼                                         │   │
│  │  3️⃣ CALL TEMPLATE()                                               │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  template(): string {                                   │    │   │
│  │  │    return `                                             │    │   │
│  │  │      Name: ${this.model.get('name')}  ← Eksekusi       │    │   │
│  │  │      Age: ${this.model.get('age')}    ← Eksekusi       │    │   │
│  │  │    `;                                                   │    │   │
│  │  │  }                                                      │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                           │                                         │   │
│  │                           ▼                                         │   │
│  │  4️⃣ RETURN HTML STRING                                               │   │
│  │  ┌────────────────────────────────────────────────────────┘    │   │
│  │  │  // String returned:                                      │    │   │
│  │  │  "<div>                                                  │    │   │
│  │  │    Name: JOHN                                           │    │   │
│  │  │    Age: 20                                              │    │   │
│  │  │  </div>"                                                 │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: Import Path Resolution

```
┌─────────────────────────────────────────────────────────────────────────┐
│              IMPORT PATH - VIEWS KE MODELS FOLDER                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  📁 DIRECTORY STRUCTURE:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  src/                                                            │   │
│  │  ├── models/              ← User.ts ada di sini                │   │
│  │  │   ├── User.ts                                             │   │
│  │  │   ├── Model.ts                                            │   │
│  │  │   └── Collection.ts                                       │   │
│  │  │                                                          │   │
│  │  └── views/               ← UserForm.ts ada di sini          │   │
│  │      └── UserForm.ts                                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  📍 LOCATION: UserForm.ts                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // views/UserForm.ts                                          │   │
│  │  //     ↑                                                        │   │
│  │  //     └─ Saat ini kita ada di sini                          │   │
│  │                                                                  │   │
│  │  // Untuk import User.ts:                                       │   │
│  │  // 1. Naik ke src/ (..)                                       │   │
│  │  // 2. Masuk ke models/ (models/)                               │   │
│  │  // 3. Pilih User.ts (User)                                     │   │
│  │                                                                  │   │
│  │  // Result: ../models/User                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🔗 IMPORT STATEMENT:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // views/UserForm.ts                                          │   │
│  │                                                                  │   │
│  │  import { User } from '../models/User';  ⭐ Import statement   │   │
│  │  //              ^^^^^^^^^^^^^^^^^^^^                           │   │
│  │  //              Relative path                                   │   │
│  │                                                                  │   │
│  │  export class UserForm {                                        │   │
│  │    constructor(                                                 │   │
│  │      public parent: Element,                                    │   │
│  │      public model: User  ⭐ Sekarang User recognized            │   │
│  │    ) {}                                                         │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🧭 PATH BREAKDOWN:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Current file: views/UserForm.ts                                │   │
│  │  Target file:  models/User.ts                                   │   │
│  │                                                                  │   │
│  │  ../models/User                                                 │   │
│  │  ^^                                 ^^^^                         │   │
│  │  │                                   └── File name              │   │
│  │  │                                                                │   │
│  │  └── Naik satu level (dari views/ ke src/)                     │   │
│  │                                                                  │   │
│  │  Visual:                                                        │   │
│  │  src/                                                           │   │
│  │    ├── views/        ← Kita di sini                             │   │
│  │    │   └── UserForm.ts                                         │   │
│  │    │                                                          │   │
│  │    └── models/       ← Tujuan (naik satu level, masuk models)  │   │
│  │        └── User.ts                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ✅ PATH EXAMPLES:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Dari views/UserForm.ts:                                       │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  ../models/User           → User.ts (di models/)        │    │   │
│  │  │  ../models/Model          → Model.ts (di models/)       │    │   │
│  │  │  ../models/Collection     → Collection.ts                │    │   │
│  │  │  ../models                → models/ folder                │    │   │
│  │  │  ../../src                 → src/ folder (naik 2)         │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: User.buildUser() Static Method

```
┌─────────────────────────────────────────────────────────────────────────┐
│              USER.BUILDUSER() - STATIC FACTORY METHOD                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  🏭 FACTORY METHOD REVISITED:                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // User class (dari video sebelumnya)                        │   │
│  │  export class User extends Model<UserProps> {                   │   │
│  │    static buildUser(attrs: UserProps): User {                   │   │
│  │      return new User(attrs);  ⭐ Factory method                │   │
│  │    }                                                            │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Keuntungan:                                                 │   │
│  │  // • Semua sub-modules sudah ter-setup                           │   │
│  │  // • Attributes, Eventing, Sync sudah ter-wired               │   │
│  │  // • Cukup pass initial properties                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  📝 PENGGUNAAN DI INDEX.TS:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // index.ts                                                     │   │
│  │  import { User } from './models/User';                          │   │
│  │                                                                  │   │
│  │  // Create user instance dengan buildUser                      │   │
│  │  const user = User.buildUser({                                  │   │
│  │    name: 'JOHN',  ⭐ Initial name                              │   │
│  │    age: 20       ⭐ Initial age                               │   │
│  │  });                                                            │   │
│  │                                                                  │   │
│  │  // Sekarang 'user' adalah User instance yang siap dipakai     │   │
│  │  // user.get('name') → 'JOHN'                                  │   │
│  │  // user.get('age') → 20                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🔄 COMPLETE FLOW:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1️⃣ CALL BUILDUSER()                                              │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  User.buildUser({ name: 'JOHN', age: 20 })              │    │   │
│  │  │                                                          │    │   │
│  │  │  // Di dalam buildUser():                                │    │   │
│  │  │  return new User({ name: 'JOHN', age: 20 });             │    │   │
│  │  │                                                          │    │   │
│  │  │  // Di dalam User constructor:                          │    │   │
│  │  │  super(                                                     │    │   │
│  │  │    new Attributes(attrs),       ← Setup Attributes       │    │   │
│  │  │    new Eventing(),              ← Setup Eventing          │    │   │
│  │  │    new ApiSync(User.rootUrl)     ← Setup Sync             │    │   │
│  │  │  );                                                        │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                           │                                         │   │
│  │                           ▼                                         │   │
│  │  2️⃣ GET USER INSTANCE                                                │   │
│  │  ┌────────────────────────────────────────────────────────┘    │   │
│  │  │  // user sekarang adalah fully-initialized User instance   │    │   │
│  │  │  const user = User.buildUser({ name: 'JOHN', age: 20 });   │    │   │
│  │  │                                                          │    │   │
│  │  │  user.get('name')  → 'JOHN'                               │    │   │
│  │  │  user.get('age')   → 20                                   │    │   │
│  │  │  user.on('change', callback)  ← Eventing ready            │    │   │
│  │  │  user.fetch()             ← Sync ready                   │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                           │                                         │   │
│  │                           ▼                                         │   │
│  │  3️⃣ PASS TO USERFORM                                                │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  const form = new UserForm(rootElement, user);           │    │   │
│  │  │  //                                        ^^^^            │    │   │
│  │  │  //                                        User instance    │    │   │
│  │  │                                                          │    │   │
│  │  │  // Di dalam UserForm:                                  │    │   │
│  │  │  constructor(public parent: Element, public model: User)  │    │   │
│  │  │                                                          │    │   │
│  │  │  // form.model sekarang reference ke user instance       │    │   │
│  │  │  // form.model.get('name') → 'JOHN'                      │    │   │
│  │  │  // form.model.get('age') → 20                          │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                           │                                         │   │
│  │                           ▼                                         │   │
│  │  4️⃣ RENDER TEMPLATE                                                │   │
│  │  ┌────────────────────────────────────────────────────────┘    │   │
│  │  │  form.render() calls template()                             │    │   │
│  │  │                                                          │    │   │
│  │  │  template(): string {                                     │    │   │
│  │  │    return `                                               │    │   │
│  │  │      Name: ${this.model.get('name')}  ← Interpolate      │    │   │
│  │  │      Age: ${this.model.get('age')}    ← Interpolate      │    │   │
│  │  │    `;                                                     │    │   │
│  │  │  }                                                      │    │   │
│  │  │                                                          │    │   │
│  │  │  // Result di browser:                                   │    │   │
│  │  │  // Name: JOHN                                          │    │   │
│  │  │  // Age: 20                                            │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Update UserForm Constructor

Instruktur memodifikasi constructor:

```typescript
// views/UserForm.ts

// Sebelum:
constructor(public parent: Element) {}

// Sesudah:
constructor(
  public parent: Element,
  public model: User  ⭐ Model parameter ditambah
) {}
```

**Penjelasan:**
- Constructor sekarang menerima 2 parameter
- `model` bertipe `User` (specific model class)
- Menggunakan parameter properties pattern

### Langkah 2: Import User Class

Instruktur menambahkan import:

```typescript
// views/UserForm.ts

import { User } from '../models/User';
//              ^^^^^^^^^^^^^^^^^^^^
//              Relative path ke models folder

export class UserForm {
  constructor(
    public parent: Element,
    public model: User  ⭐ Sekarang User dikenali
  ) {}
}
```

**Path Resolution:**
- Dari `views/UserForm.ts`
- `..` = naik ke `src/`
- `models/` = masuk ke models folder
- `User` = file `User.ts`

### Langkah 3: Update index.ts - Import User

Instruktur mengupdate index.ts:

```typescript
// index.ts

// Import User class
import { User } from './models/User';
//                ^^^^^^^^^^^^^^^^
//                Dari src/models/User.ts

// ... existing code
```

### Langkah 4: Create User Instance

Instruktur membuat User instance:

```typescript
// index.ts

// Create user dengan static factory method
const user = User.buildUser({
  name: 'JOHN',  ⭐ Initial name
  age: 20       ⭐ Initial age
});

// user sekarang adalah User instance dengan:
// • user.get('name') → 'JOHN'
// • user.get('age') → 20
// • user.on() untuk events
// • user.fetch() untuk sync
// • user.save() untuk save
```

**Kenapa buildUser()?**
- Static factory method dari User class
- Semua sub-modules ter-setup (Attributes, Eventing, Sync)
- Cukup pass initial properties
- Lebih clean dari `new User()`

### Langkah 5: Pass User ke UserForm

Instruktur memperbaiki UserForm instantiation:

```typescript
// index.ts

// Sebelum (ERROR - hanya 1 argumen):
const userForm = new UserForm(rootElement);
// ❌ Error: Expected 2 arguments, but got 1

// Sesudah (FIX - 2 argumen):
const userForm = new UserForm(rootElement, user);
//                                        ^^^^
//                                        Pass User instance
```

### Langkah 6: Update Template dengan Model Data

Instruktur memodifikasi template:

```typescript
// views/UserForm.ts

template(): string {
  return `
    <div>
      <h1>User Form</h1>

      <!-- Display user name -->
      <div>Name: ${this.model.get('name')}</div>
      //                ^^^^^^^^^^^^^^^^^^^^
      //                Template literal interpolation

      <!-- Display user age -->
      <div>Age: ${this.model.get('age')}</div>
      //                ^^^^^^^^^^^^^^^^^^^^
      //                Template literal interpolation

      <input />
      <button>Click Me</button>
    </div>
  `;
}
```

**Penjelasan Interpolation:**
- `` ${...}` ` = interpolation syntax
- `this.model` = reference ke model instance
- `.get('name')` = method untuk get property value
- Hasil: Nilai 'JOHN' di-render ke HTML

### Langkah 7: Template Literal Interpolation (Context7)

Dari Context7 documentation:

> **Template Strings** allow arbitrary expressions to be embedded directly within strings using backticks.

**Syntax:**
```typescript
// Basic interpolation
let name = "John";
let greeting = `Hello, ${name}!`;
// Result: "Hello, John!"

// Expression evaluation
let age = 20;
let message = `Age: ${age + 1}`;
// Result: "Age: 21"

// Method calls
let fullName = `Name: ${user.get('name')}`;
// Result: "Name: JOHN"
```

### Langkah 8: Test di Browser

Instruktur menguji hasil:

```javascript
// Browser display:
User Form
Name: JOHN
Age: 20
[                    ]
[Click Me]

// Console:
(no errors = success!)
```

**Verifikasi:**
- ✅ Name 'JOHN' ditampilkan
- ✅ Age 20 ditampilkan
- ✅ Data dinamis dari model
- ✅ Template bekerja dengan baik

## 4. Bedah Kode & Error

### Kode Lengkap UserForm.ts (Dengan Model):

```typescript
// views/UserForm.ts

import { User } from '../models/User';  ⭐ Import User

export class UserForm {
  constructor(
    public parent: Element,
    public model: User  ⭐ Model parameter
  ) {}

  // Event handlers
  onButtonClick = (): void => {
    console.log('hi there');
  }

  onHeaderHover = (): void => {
    console.log('h1 was hovered over');
  }

  // Event mapping
  eventsMap(): { [key: string]: () => void } {
    return {
      'click:button': this.onButtonClick,
      'mouseenter:h1': this.onHeaderHover
    };
  }

  // Template dengan model data
  template(): string {
    return `
      <div>
        <h1>User Form</h1>
        <div>Name: ${this.model.get('name')}</div>  ⭐ Model data
        <div>Age: ${this.model.get('age')}</div>    ⭐ Model data
        <input />
        <button>Click Me</button>
      </div>
    `;
  }

  // Event binding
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

  // Render
  render(): void {
    const templateElement = document.createElement('template');
    templateElement.innerHTML = this.template();
    this.bindEvents(templateElement.content);
    this.parent.append(templateElement.content);
  }
}
```

### Kode Lengkap index.ts (Updated):

```typescript
// index.ts

import { UserForm } from './views/UserForm';  ⭐ Import UserForm
import { User } from './models/User';       ⭐ Import User

// Get root element
const rootElement = document.getElementById('root');

if (rootElement) {
  // Create user instance dengan buildUser
  const user = User.buildUser({
    name: 'JOHN',
    age: 20
  });

  // Create UserForm dengan model
  const userForm = new UserForm(rootElement, user);
  //                                         ^^^^
  //                                         Pass User instance

  // Render
  userForm.render();
}
```

### Error yang Mungkin Terjadi:

**Error 1: Missing Import**

```typescript
// ❌ ERROR - Lupa import User:
export class UserForm {
  constructor(
    public parent: Element,
    public model: User  ❌ Error: Cannot find name 'User'
  ) {}
}

// ✅ FIX - Import User:
import { User } from '../models/User';

export class UserForm {
  constructor(
    public parent: Element,
    public model: User  ✅ OK
  ) {}
}
```

**Error 2: Wrong Import Path**

```typescript
// ❌ ERROR - Salah path:
import { User } from './User';
//                   ^^^^^^^^
//                   User.ts tidak ada di views/

// ✅ FIX - Correct path:
import { User } from '../models/User';
//                   ^^^^^^^^^^^^^^^
//                   Naik ke src/, masuk models/
```

**Error 3: Missing Constructor Argument**

```typescript
// ❌ ERROR - Hanya 1 argumen:
const user = User.buildUser({ name: 'JOHN', age: 20 });
const form = new UserForm(rootElement);
// ❌ Error: Expected 2 arguments, but got 1

// ✅ FIX - 2 argumen:
const user = User.buildUser({ name: 'JOHN', age: 20 });
const form = new UserForm(rootElement, user);
// ✅ OK
```

**Error 4: Using Single Quotes Instead of Backticks**

```typescript
// ❌ ERROR - Single quotes:
template(): string {
  return '
    <div>Name: ${this.model.get('name')}</div>
  ';
}
// ❌ Error: Unexpected token

// ✅ FIX - Backticks:
template(): string {
  return `
    <div>Name: ${this.model.get('name')}</div>
  `;
}
```

**Error 5: Wrong Property Name**

```typescript
// ❌ ERROR - Salah property name:
template(): string {
  return `
    <div>Name: ${this.model.get('nama')}</div>
  //                       ^^^^
  //                       Salah! Harus 'name'
  `;
}
// Result: undefined (atau error jika strict)

// ✅ FIX - Correct property:
template(): string {
  return `
    <div>Name: ${this.model.get('name')}</div>
  //                       ^^^^
  //                       Benar!
  `;
}
```

### Contoh Advanced Template Interpolation:

```typescript
// Template dengan berbagai data dari model:
template(): string {
  return `
    <div class="user-card">
      <h2>User Profile</h2>

      <div class="user-info">
        <p><strong>Name:</strong> ${this.model.get('name')}</p>
        <p><strong>Age:</strong> ${this.model.get('age')}</p>
        <p><strong>ID:</strong> ${this.model.get('id') || 'N/A'}</p>
      </div>

      <div class="user-stats">
        <p>Is Adult: ${this.model.get('age') >= 18 ? 'Yes' : 'No'}</p>
        <p>Name Length: ${this.model.get('name').length} characters</p>
      </div>

      <button onclick="alert('Edit ${this.model.get('name')}')">
        Edit User
      </button>
    </div>
  `;
}

// Rendered HTML (contoh):
<div class="user-card">
  <h2>User Profile</h2>
  <div class="user-info">
    <p><strong>Name:</strong> JOHN</p>
    <p><strong>Age:</strong> 20</p>
    <p><strong>ID:</strong> N/A</p>
  </div>
  <div class="user-stats">
    <p>Is Adult: Yes</p>
    <p>Name Length: 4 characters</p>
  </div>
  <button onclick="alert('Edit JOHN')">
    Edit User
  </button>
</div>
```

## Ringkasan

| Konsep | Penjelasan |
|--------|------------|
| **Model Integration** | View menerima model instance sebagai constructor parameter |
| **Template Interpolation** | Gunakan `` ${expression}` ` di template literals |
| **this.model.get()** | Method untuk mengambil property value dari model |
| **buildUser()** | Static factory method untuk create User instance |
| **Parameter Properties** | Constructor parameters yang otomatis menjadi class properties |
| **Relative Path** | `../models/User` untuk import dari views ke models |

**Key Takeaways:**
1. ✅ UserForm constructor menerima model parameter
2. ✅ Import User class dari `../models/User`
3. ✅ Create User instance dengan `User.buildUser()`
4. ✅ Pass User ke UserForm constructor
5. ✅ Template menampilkan data dengan `` ${this.model.get()} ``
6. ✅ Name 'JOHN' dan Age 20 berhasil ditampilkan
7. ✅ View sekarang tightly coupled dengan User model

**Complete Flow:**
```
User.buildUser() → User instance → new UserForm(parent, user) → template() → ${this.model.get()} → HTML
                                                                                         ↓
                                                                                    "JOHN"
                                                                                    "20"
```

**Next Steps:**
- ⏳ Update properties dari HTML (form input)
- ⏳ Sync changes ke model
- ⏳ Implement form submission
- ⏳ Create UserShow view
- ⏳ Extract reusable logic

---

*Video ini menyelesaikan integrasi Model ke View dengan menambahkan model parameter ke constructor dan menggunakan template literal interpolation untuk menampilkan data. Next video akan menambahkan kemampuan untuk update properties dari HTML.*
