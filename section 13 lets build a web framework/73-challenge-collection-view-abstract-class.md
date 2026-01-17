# Challenge: Collection View - Abstract Class untuk Rendering Collections

## 1. Inti Pembahasan (TL;DR)

Dalam video ini, instruktur memberikan **challenge terakhir** untuk mengimplementasikan `CollectionView` - sebuah abstract class yang dapat me-render collections of models. Ini adalah fitur terakhir yang belum diimplementasikan dalam web framework kita.

Masalah yang diselesaikan: Saat ini kita sudah punya `Collection` class untuk fetch data (list of users), tapi belum ada view yang bisa render collections. Kita perlu cara untuk me-render multiple items (misalnya list of users) secara otomatis.

Challenge: Buat `CollectionView` abstract class yang:
1. Menerima `Collection` of models sebagai input
2. Memiliki `render()` method yang iterate setiap model
3. Memiliki abstract method `renderItem()` yang harus di-override oleh child classes
4. `renderItem()` menerima model dan parent element, lalu render single view

Ini adalah **optional challenge** yang cukup menantang dan memerlukan pemahaman tentang web development dan HTML.

---

## 2. Visualisasi Konsep (Collection View Architecture)

### Collection View Pattern

```
┌────────────────────────────────────────────────────────────────────┐
│              COLLECTION VIEW ARCHITECTURE                          │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  ABSTRACT BASE CLASS: CollectionView                             │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  export abstract class CollectionView<                   │    │
│  │    T extends Model,                                      │    │
│  │    K extends Collection                                   │    │
│  │  > {                                                     │    │
│  │                                                         │    │
│  │    constructor(                                         │    │
│  │      public parent: Element,                            │    │
│  │      public collection: K  // Collection of models       │    │
│  │    ) { }                                                │    │
│  │                                                         │    │
│  │    // ABSTRACT METHOD: Child class must implement       │    │
│  │    abstract renderItem(model: T, itemParent: Element): void;│    │
│  │                                                         │    │
│  │    // CONCRETE METHOD: Render all items                 │    │
│  │    render(): void {                                      │    │
│  │      this.parent.innerHTML = '';                         │    │
│  │                                                         │    │
│  │      // Fetch data dari collection                      │    │
│  │      this.collection.fetch().then(() => {                │    │
│  │        // Iterate setiap model di collection             │    │
│  │        this.collection.models.forEach((model) => {       │    │
│  │          // Create item parent element                   │    │
│  │          const itemParent = document.createElement('div');│    │
│  │                                                         │    │
│  │          // Call renderItem (implemented by child)      │    │
│  │          this.renderItem(model, itemParent);             │    │
│  │                                                         │    │
│  │          // Append to main parent                       │    │
│  │          this.parent.appendChild(itemParent);            │    │
│  │        });                                               │    │
│  │      });                                                 │    │
│  │    }                                                     │    │
│  │  }                                                       │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  CONCRETE CHILD CLASS: UserList                                  │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  export class UserList extends CollectionView<            │    │
│  │    User,                                                  │    │
│  │    UserCollection                                        │    │
│  │  > {                                                     │    │
│  │                                                         │    │
│  │    // IMPLEMENT renderItem abstract method               │    │
│  │    renderItem(model: User, itemParent: Element): void {  │    │
│  │      // Render single UserShow ke itemParent            │    │
│  │      new UserShow(itemParent, model).render();           │    │
│  │    }                                                     │    │
│  │  }                                                       │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### Data Flow: Collection → CollectionView → UserList

```
┌────────────────────────────────────────────────────────────────────┐
│         DATA FLOW: COLLECTION VIEW IMPLEMENTATION                   │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  STEP 1: CREATE COLLECTION                                         │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  const users = new UserCollection(                       │    │
│  │    'http://localhost:3000/users'                          │    │
│  │  );                                                      │    │
│  │                                                         │    │
│  │  // Collection initially empty                          │    │
│  │  users.models = [];  ← No data yet                      │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  STEP 2: CREATE COLLECTION VIEW INSTANCE                          │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  const userList = new UserList(root, users);             │    │
│  │                                                         │    │
│  │  UserList extends CollectionView<User, UserCollection>  │    │
│  │  - parent: root element                                  │    │
│  │  - collection: users (UserCollection)                    │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  STEP 3: CALL RENDER()                                            │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  userList.render();                                      │    │
│  │                                                         │    │
│  │  // render() method akan:                                │    │
│  │  // 1. Clear parent                                      │    │
│  │  // 2. Fetch data dari collection                       │    │
│  │  // 3. Iterate setiap model                              │    │
│  │  // 4. Call renderItem() untuk setiap model              │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  STEP 4: FETCH DATA FROM SERVER                                   │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  this.collection.fetch()                                │    │
│  │                                                         │    │
│  │  // HTTP GET request to /users                          │    │
│  │  // Response: [                                          │    │
│  │  //   { id: 1, name: 'John', age: 30 },                │    │
│  │  //   { id: 2, name: 'Jane', age: 25 },                │    │
│  │  //   { id: 3, name: 'Bob', age: 35 }                  │    │
│  │  // ]                                                  │    │
│  │                                                         │    │
│  │  // Collection.models populated:                        │    │
│  │  users.models = [                                       │    │
│  │    User { id: 1, name: 'John', age: 30 },              │    │
│  │    User { id: 2, name: 'Jane', age: 25 },              │    │
│  │    User { id: 3, name: 'Bob', age: 35 }                │    │
│  │  ];                                                     │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  STEP 5: ITERATE MODELS & RENDER ITEMS                            │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  this.collection.models.forEach((model: User) => {       │    │
│  │    // Create item parent element                         │    │
│  │    const itemParent = document.createElement('div');      │    │
│  │                                                         │    │
│  │    // Call renderItem (implemented in UserList)          │    │
│  │    this.renderItem(model, itemParent);                   │    │
│  │    ↓                                                      │    │
│  │    // renderItem will:                                   │    │
│  │    // new UserShow(itemParent, model).render();          │    │
│  │    // ← UserShow rendered into itemParent                │    │
│  │                                                         │    │
│  │    // Append to main parent                              │    │
│  │    this.parent.appendChild(itemParent);                  │    │
│  │  });                                                     │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  STEP 6: FINAL DOM STRUCTURE                                     │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  <div id="root">                                        │    │
│  │    <!-- Item 1 -->                                       │    │
│  │    <div>                                                │    │
│  │      <h1>User: John</h1>                                │    │
│  │      <div>Name: John, Age: 30</div>                     │    │
│  │      <button>Set Random Age</button>                     │    │
│  │    </div>                                                │    │
│  │                                                         │    │
│  │    <!-- Item 2 -->                                       │    │
│  │    <div>                                                │    │
│  │      <h1>User: Jane</h1>                                │    │
│  │      <div>Name: Jane, Age: 25</div>                     │    │
│  │      <button>Set Random Age</button>                     │    │
│  │    </div>                                                │    │
│  │                                                         │    │
│  │    <!-- Item 3 -->                                       │    │
│  │    <div>                                                │    │
│  │      <h1>User: Bob</h1>                                 │    │
│  │      <div>Name: Bob, Age: 35</div>                      │    │
│  │      <button>Set Random Age</button>                     │    │
│  │    </div>                                                │    │
│  │  </div>                                                 │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### Template Method Pattern

```
┌────────────────────────────────────────────────────────────────────┐
│            TEMPLATE METHOD PATTERN: render()                       │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  CollectionView defines the ALGORITHM (render method)             │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  render(): void {  ← TEMPLATE METHOD                     │    │
│  │    // Step 1: Clear parent                                │    │
│  │    this.parent.innerHTML = '';                             │    │
│  │                                                         │    │
│  │    // Step 2: Fetch data                                  │    │
│  │    this.collection.fetch().then(() => {                   │    │
│  │                                                         │    │
│  │      // Step 3: Iterate models                           │    │
│  │      this.collection.models.forEach((model) => {           │    │
│  │        // Step 3a: Create item parent                     │    │
│  │        const itemParent = document.createElement('div');    │    │
│  │                                                         │    │
│  │        // Step 3b: Render item (PRIMITIVE OPERATION)      │    │
│  │        this.renderItem(model, itemParent);  ← ABSTRACT!  │    │
│  │                                                         │    │
│  │        // Step 3c: Append to parent                       │    │
│  │        this.parent.appendChild(itemParent);                │    │
│  │      });                                                   │    │
│  │    });                                                     │    │
│  │  }                                                        │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  Child Class (UserList) implements PRIMITIVE OPERATION             │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  renderItem(model: User, itemParent: Element): void {    │    │
│  │    // PRIMITIVE OPERATION: Render single item             │    │
│  │    new UserShow(itemParent, model).render();              │    │
│  │  }                                                        │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  BENEFITS:                                                         │
│  ✅ Algorithm defined once in base class                           │
│  ✅ Primitive operation customizable by child classes              │
│  ✅ Child classes hanya perlu implement renderItem()               │
│  ✅ Reusable untuk berbagai jenis collections                      │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### Step 1: Memahami Masalah

Instruktur menjelaskan masalah yang perlu diselesaikan:

```typescript
// File: src/models/UserCollection.ts

/**
 * Kita sudah punya Collection class untuk fetch data
 * 
 * Instruktur: "You'll recall that when we were talking about our data 
 * layer, specifically all of our models, we created that generic 
 * collection object. And the purpose of this was to fetch a big list 
 * of all of our users or really any type of resource from our JSON 
 * server."
 */

export class UserCollection extends Collection<User> {
  constructor(url: string) {
    super(url);
  }
}

// Usage:
const users = new UserCollection('http://localhost:3000/users');
users.fetch();  // Fetch list of users
// users.models sekarang berisi array of User instances
```

**Masalah:**
- Instruktur: *"So we have the ability to have a collection of data, but we don't have anything right now that can actually render a collection."*
- Kita bisa fetch data, tapi belum ada view yang bisa render list of items
- Perlu cara untuk render multiple views (satu per model) secara otomatis

---

### Step 2: Collection View Design

Instruktur menjelaskan desain CollectionView:

```typescript
/**
 * CollectionView - Abstract Class untuk Rendering Collections
 * 
 * Instruktur: "So the last thing I want to do and I'm going to leave 
 * this up to you to try it on your own, is to create a sort of 
 * collection view."
 * 
 * Instruktur: "So the idea here is that we should have some kind of 
 * collection view as a class, and chances are it should probably be 
 * an abstract class because, well, we might want to have some subclass 
 * of it that implements some special functionality."
 */

export abstract class CollectionView<
  T extends Model<any>,
  K extends Collection<T>
> {
  constructor(
    public parent: Element,
    public collection: K
  ) {}

  /**
   * Abstract Method: Render Single Item
   * 
   * Instruktur: "In order to render out a view for each model, I think 
   * that we might have an abstract method called render item. So this 
   * would be abstract right here."
   * 
   * Instruktur: "So then any time that we subclass Collection View to 
   * create a class like user list, we would require user list to 
   * implement render item."
   * 
   * @param model - Single model dari collection
   * @param itemParent - Parent element untuk single item view
   */
  abstract renderItem(model: T, itemParent: Element): void;

  /**
   * Render All Items
   * 
   * Instruktur: "I imagine that this class would probably have a render 
   * method that is going to attempt to render out a view for each model 
   * that we have fetched"
   */
  render(): void {
    this.parent.innerHTML = '';

    // Fetch data dari collection
    this.collection.fetch().then(() => {
      // Iterate setiap model
      this.collection.models.forEach((model) => {
        // Create item parent element
        const itemParent = document.createElement('div');

        // Render item (implemented by child class)
        this.renderItem(model, itemParent);

        // Append to main parent
        this.parent.appendChild(itemParent);
      });
    });
  }
}
```

**Penjelasan Detail:**

1. **Generic Type Parameters:**
   - `T extends Model<any>`: Type dari individual model (misal: `User`)
   - `K extends Collection<T>`: Type dari collection (misal: `UserCollection`)

2. **Constructor:**
   - `parent: Element`: Container element untuk seluruh list
   - `collection: K`: Collection instance yang akan di-render

3. **Abstract Method `renderItem()`:**
   - Instruktur: *"I think that we might have an abstract method called render item"*
   - Harus di-override oleh child classes
   - Menerima model dan parent element
   - Bertanggung jawab untuk render single view

4. **Concrete Method `render()`:**
   - Instruktur: *"this class would probably have a render method that is going to attempt to render out a view for each model"*
   - Fetch data dari collection
   - Iterate setiap model
   - Call `renderItem()` untuk setiap model
   - Append hasil ke parent

---

### Step 3: Implementasi UserList Child Class

Instruktur menjelaskan bagaimana child class akan mengimplementasikan CollectionView:

```typescript
/**
 * UserList - Concrete Implementation of CollectionView
 * 
 * Instruktur: "So then any time that we subclass Collection View to 
 * create a class like user list, we would require user list to 
 * implement render item."
 * 
 * Instruktur: "And I would imagine that this method might take in an 
 * instance of a model and a reference to some parent element, HTML 
 * element. And then inside of render item, we could attempt to render 
 * a single view with that given model and pass in a reference to that 
 * item parent which remember is an element."
 */

import { CollectionView } from './CollectionView';
import { User } from '../models/User';
import { UserCollection } from '../models/UserCollection';
import { UserShow } from './UserShow';

export class UserList extends CollectionView<User, UserCollection> {
  /**
   * Implement renderItem abstract method
   * 
   * Instruktur: "And then inside of render item, we could attempt to 
   * render a single view with that given model and pass in a reference 
   * to that item parent which remember is an element."
   * 
   * @param model - Single User instance dari collection
   * @param itemParent - Parent element untuk UserShow view
   */
  renderItem(model: User, itemParent: Element): void {
    /**
     * Render single UserShow view
     * 
     * Instruktur: "So inside of render item, we could attempt to render 
     * a single view with that given model and pass in a reference to 
     * that item parent"
     * 
     * - Create UserShow instance
     * - Pass itemParent sebagai parent element
     * - Pass model sebagai data source
     * - Render view ke itemParent
     */
    new UserShow(
      itemParent,  // Parent element untuk single item
      model        // Model untuk single item
    ).render();
  }
}
```

**Penjelasan Detail:**

1. **Extend CollectionView:**
   - `extends CollectionView<User, UserCollection>`
   - T = `User` (individual model type)
   - K = `UserCollection` (collection type)

2. **Implement `renderItem()`:**
   - Menerima `model: User` (single user)
   - Menerima `itemParent: Element` (container untuk single item)
   - Membuat `UserShow` instance dengan model tersebut
   - Render UserShow ke itemParent

3. **Result:**
   - Setiap User di collection akan di-render sebagai UserShow
   - Semua UserShow instances di-append ke main parent
   - Kita dapat list of users dengan full functionality

---

### Step 4: Menggunakan UserList

Instruktur menjelaskan cara menggunakan UserList:

```typescript
// File: src/index.ts

import { UserCollection } from './models/UserCollection';
import { UserList } from './views/UserList';

/**
 * Setup Collection
 * 
 * Instruktur: "So the goal of collection view is to take in a collection 
 * of models."
 */
const users = new UserCollection('http://localhost:3000/users');

/**
 * Create Collection View Instance
 * 
 * Instruktur: "So the idea here is that we should have some kind of 
 * collection view as a class"
 */
const userList = new UserList(
  document.querySelector('#root')!,  // Parent element
  users                              // Collection
);

/**
 * Render Collection
 * 
 * Instruktur: "I imagine that this class would probably have a render 
 * method that is going to attempt to render out a view for each model"
 */
userList.render();

/**
 * Result:
 * 1. collection.fetch() dipanggil
 * 2. Data fetched dari /users endpoint
 * 3. collection.models populated dengan User instances
 * 4. Setiap model di-render sebagai UserShow
 * 5. Semua UserShow appended ke root element
 */
```

**Flow Lengkap:**
```
userList.render() dipanggil
  ↓
1. Clear root element
  ↓
2. Call users.fetch()
  ↓
3. HTTP GET request ke /users
  ↓
4. Response received:
   [
     { id: 1, name: 'John', age: 30 },
     { id: 2, name: 'Jane', age: 25 },
     { id: 3, name: 'Bob', age: 35 }
   ]
  ↓
5. Collection.models populated:
   users.models = [
     User { id: 1, name: 'John', age: 30 },
     User { id: 2, name: 'Jane', age: 25 },
     User { id: 3, name: 'Bob', age: 35 }
   ]
  ↓
6. Iterate setiap model:
   ↓
   Model 1: User { id: 1, name: 'John', age: 30 }
     - Create itemParent = <div></div>
     - Call renderItem(model, itemParent)
     - new UserShow(itemParent, model).render()
     - UserShow rendered ke itemParent
     - Append itemParent ke root
   ↓
   Model 2: User { id: 2, name: 'Jane', age: 25 }
     - Create itemParent = <div></div>
     - Call renderItem(model, itemParent)
     - new UserShow(itemParent, model).render()
     - UserShow rendered ke itemParent
     - Append itemParent ke root
   ↓
   Model 3: User { id: 3, name: 'Bob', age: 35 }
     - Create itemParent = <div></div>
     - Call renderItem(model, itemParent)
     - new UserShow(itemParent, model).render()
     - UserShow rendered ke itemParent
     - Append itemParent ke root
  ↓
7. Final DOM:
   <div id="root">
     <div><h1>User: John</h1>...</div>
     <div><h1>User: Jane</h1>...</div>
     <div><h1>User: Bob</h1>...</div>
   </div>
```

---

### Step 5: Instruktur's Notes

Instruktur memberikan beberapa catatan penting:

**1. Optional Challenge:**
- Instruktur: *"Now, this is 100% optional. You do not have to do this if you don't want to."*
- Ini adalah challenge, bukan requirement
- Boleh skip jika tidak ingin mengerjakan

**2. Difficulty Level:**
- Instruktur: *"And I'll be totally honest with you, it is a pretty challenging little project, so you could easily spend a pretty good amount of time putting this thing together."*
- Cukup menantang
- Butuh waktu yang signifikan

**3. Prerequisites:**
- Instruktur: *"It's definitely not for someone who doesn't have kind of a background with web development and HTML already."*
- Memerlukan background web development
- Perlu pemahaman tentang HTML dan DOM

**4. Alternative Approaches:**
- Instruktur: *"So this is just one possible way to implement a collection view. There is definitely some other ways we could approach this as well."*
- Ada berbagai cara untuk implement collection view
- Ini adalah salah satu pendekatan

**5. Solution Video:**
- Instruktur: *"We're going to come back in the next video and I'm going to walk through a solution that kind of takes this approach right here."*
- Solution akan dijelaskan di video berikutnya
- Mengikuti pendekatan yang dijelaskan di video ini

---

## 4. Bedah Kode & Challenge

### Challenge Specification

**Tugas:**
Buat `CollectionView` abstract class dengan spesifikasi berikut:

```typescript
/**
 * CHALLENGE: CollectionView Abstract Class
 * 
 * Requirements:
 * 1. Generic class dengan dua type parameters:
 *    - T extends Model<any> (model type)
 *    - K extends Collection<T> (collection type)
 * 
 * 2. Constructor:
 *    - parent: Element
 *    - collection: K
 * 
 * 3. Abstract method:
 *    - renderItem(model: T, itemParent: Element): void
 *    - Child classes must implement
 * 
 * 4. Concrete method:
 *    - render(): void
 *    - Fetch data dari collection
 *    - Iterate setiap model
 *    - Call renderItem() untuk setiap model
 *    - Append results ke parent
 * 
 * 5. Concrete implementation:
 *    - UserList extends CollectionView<User, UserCollection>
 *    - Implement renderItem() untuk render UserShow
 */

export abstract class CollectionView<
  T extends Model<any>,
  K extends Collection<T>
> {
  // TODO: Implement constructor
  constructor(public parent: Element, public collection: K) {}

  // TODO: Implement abstract method renderItem
  abstract renderItem(model: T, itemParent: Element): void;

  // TODO: Implement render method
  render(): void {
    // 1. Clear parent
    // 2. Fetch data from collection
    // 3. Iterate models
    // 4. Call renderItem for each model
    // 5. Append to parent
  }
}
```

---

### Skeleton Code untuk Memulai

**File: src/views/CollectionView.ts**

```typescript
import { Model } from '../models/Model';
import { Collection } from '../models/Collection';

/**
 * CollectionView - Abstract Base Class untuk Rendering Collections
 * 
 * TODO: Implement class ini berdasarkan spesifikasi di atas
 */
export abstract class CollectionView<
  T extends Model<any>,
  K extends Collection<T>
> {
  constructor(public parent: Element, public collection: K) {}

  /**
   * Abstract Method: Render Single Item
   * Child classes must implement this method
   */
  abstract renderItem(model: T, itemParent: Element): void;

  /**
   * Render All Items in Collection
   * TODO: Implement method ini
   */
  render(): void {
    // Hint:
    // 1. Clear parent: this.parent.innerHTML = ''
    // 2. Fetch data: this.collection.fetch()
    // 3. Use .then() to wait for fetch to complete
    // 4. Inside .then(): iterate this.collection.models
    // 5. For each model: create itemParent, call renderItem, append
  }
}
```

**File: src/views/UserList.ts**

```typescript
import { CollectionView } from './CollectionView';
import { User } from '../models/User';
import { UserCollection } from '../models/UserCollection';
import { UserShow } from './UserShow';

/**
 * UserList - Concrete Implementation untuk Rendering User Collection
 * TODO: Implement class ini
 */
export class UserList extends CollectionView<User, UserCollection> {
  /**
   * Implement renderItem abstract method
   * TODO: Implement method ini
   * 
   * Hint:
   * - Create new UserShow instance
   * - Pass itemParent sebagai parent element
   * - Pass model sebagai model
   * - Call render()
   */
  renderItem(model: User, itemParent: Element): void {
    // Your implementation here
  }
}
```

**File: src/index.ts (Testing)**

```typescript
import { UserCollection } from './models/UserCollection';
import { UserList } from './views/UserList';

/**
 * Test CollectionView Implementation
 */
const root = document.querySelector('#root')!;

// Create collection
const users = new UserCollection('http://localhost:3000/users');

// Create collection view
const userList = new UserList(root, users);

// Render collection
userList.render();

// Expected result:
// - Data fetched from /users
// - Each user rendered as UserShow
// - All UserShow instances displayed in root element
```

---

### Testing Scenarios

**Test 1: Basic Render**
```typescript
const users = new UserCollection('http://localhost:3000/users');
const userList = new UserList(root, users);

userList.render();

// Verify:
// 1. HTTP GET request ke /users
// 2. Collection.models populated
// 3. Multiple UserShow instances created
// 4. All instances visible in DOM
```

**Test 2: Empty Collection**
```typescript
const users = new UserCollection('http://localhost:3000/users');
users.models = [];  // Empty collection

const userList = new UserList(root, users);
userList.render();

// Verify:
// - No items rendered
// - No errors thrown
// - parent.innerHTML = ''
```

**Test 3: Single Item**
```typescript
const users = new UserCollection('http://localhost:3000/users');
users.models = [
  User.buildUser({ id: 1, name: 'John', age: 30 })
];

const userList = new UserList(root, users);
userList.render();

// Verify:
// - One UserShow instance created
// - User displays correctly
```

---

### Hints untuk Implementation

**Hint 1: Fetch Data**
```typescript
render(): void {
  this.parent.innerHTML = '';

  // Fetch data dari collection
  this.collection.fetch().then(() => {
    // Data sudah fetched, models populated
    // Lanjutkan rendering di sini
  });
}
```

**Hint 2: Iterate Models**
```typescript
this.collection.models.forEach((model: T) => {
  // Process setiap model
});
```

**Hint 3: Create Item Parent**
```typescript
const itemParent = document.createElement('div');
itemParent.className = 'user-item';  // Optional: add class
```

**Hint 4: Render Item**
```typescript
this.renderItem(model, itemParent);
```

**Hint 5: Append to Parent**
```typescript
this.parent.appendChild(itemParent);
```

---

## 5. Kesimpulan

**Apa yang Dipelajari:**

1. **Collection View Pattern:** Abstract class untuk rendering collections of models
2. **Template Method Pattern:** `render()` defines algorithm, `renderItem()` implements primitive operation
3. **Generic Type Parameters:** Menggunakan generics untuk type-safe collection handling
4. **Abstract Methods:** Child classes must implement specific methods
5. **Separation of Concerns:** Base class handles iteration, child class handles rendering

**Konsep Kunci:**

- **Abstract Class:** Cannot be instantiated, must be extended
- **Abstract Methods:** Child classes must implement
- **Generic Types:** Flexible dan type-safe
- **Template Method:** Define algorithm in base, customize in child
- **Collection Rendering:** Iterate models, render each item

**Spesifikasi Challenge:**

✅ Abstract class `CollectionView<T, K>`
✅ Generic type parameters untuk Model dan Collection
✅ Abstract method `renderItem(model, itemParent)`
✅ Concrete method `render()` untuk fetch dan iterate
✅ Child class `UserList` implements `renderItem()`
✅ Render each model as individual view

**Difficulty:**
- ⚠️ **Challenging** - Instruktur warning: *"pretty challenging little project"*
- ⏱️ **Time-Consuming** - *"spend a pretty good amount of time"*
- 📚 **Prerequisites** - Memerlukan web development background

**Next Up:**
Di video berikutnya, instruktur akan walk through solution yang mengikuti pendekatan ini. Kita akan melihat implementasi lengkap dari CollectionView dan UserList!

**Instruktur's Encouragement:**
*"So like I said, I would love if you took a shot at implementing this collection view. Now, this is 100% optional. You do not have to do this if you don't want to."*

---

## Referensi Tambahan (TypeScript - Context7)

### 1. Abstract Classes

```typescript
// Abstract class dengan abstract dan concrete methods
// Source: TypeScript documentation

abstract class CollectionView<T, K> {
  constructor(public parent: Element, public collection: K) {}

  // Abstract method - must be implemented by child class
  abstract renderItem(model: T, itemParent: Element): void;

  // Concrete method - implementation provided
  render(): void {
    this.parent.innerHTML = '';
    this.collection.fetch().then(() => {
      this.collection.models.forEach((model) => {
        const itemParent = document.createElement('div');
        this.renderItem(model, itemParent);
        this.parent.appendChild(itemParent);
      });
    });
  }
}

// Child class must implement abstract methods
class UserList extends CollectionView<User, UserCollection> {
  renderItem(model: User, itemParent: Element): void {
    new UserShow(itemParent, model).render();
  }
}

// Cannot instantiate abstract class directly
// new CollectionView(user, collection);  ❌ Error!

// Must use concrete child class
new UserList(root, users);  ✅ OK!
```

### 2. Generic Classes

```typescript
// Generic class dengan multiple type parameters
// Source: TypeScript generics

class CollectionView<T extends Model<any>, K extends Collection<T>> {
  constructor(
    public parent: Element,
    public collection: K
  ) {}

  renderItem(model: T, itemParent: Element): void {
    // T adalah Model subtype
    // K adalah Collection<T>
  }
}

// Type inference saat create instance
class UserList extends CollectionView<User, UserCollection> {
  // T = User
  // K = UserCollection
}
```

### 3. Template Method Pattern

```typescript
// Template method pattern in TypeScript
// Source: Design patterns

abstract class BaseClass {
  // Template method - defines algorithm
  templateMethod(): void {
    this.stepOne();
    this.stepTwo();  // Primitive operation
    this.stepThree();
  }

  stepOne(): void {
    console.log('Step one: Default implementation');
  }

  // Abstract primitive operation - child must implement
  abstract stepTwo(): void;

  stepThree(): void {
    console.log('Step three: Default implementation');
  }
}

class ConcreteClass extends BaseClass {
  // Implement primitive operation
  stepTwo(): void {
    console.log('Step two: Custom implementation');
  }
}

// Usage
const instance = new ConcreteClass();
instance.templateMethod();
// Output:
// Step one: Default implementation
// Step two: Custom implementation
// Step three: Default implementation
```

### 4. Collection Iteration

```typescript
// Iterate over collection models
// Source: TypeScript/JavaScript patterns

class Collection<T> {
  models: T[] = [];

  forEach(callback: (model: T) => void): void {
    this.models.forEach(callback);
  }
}

// Usage
collection.models.forEach((model: User) => {
  console.log(model.get('name'));
});
```

### 5. Async Fetch and Render

```typescript
// Fetch data then render
// Source: Promise patterns

render(): void {
  this.parent.innerHTML = '';

  // Fetch returns Promise
  this.collection.fetch().then(() => {
    // Inside .then(): data sudah fetched
    this.collection.models.forEach((model) => {
      // Safe to access models here
      this.renderItem(model, itemParent);
    });
  });
}
```
