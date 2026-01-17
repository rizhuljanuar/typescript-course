# Generic View Class dengan HasId Constraint

## 1. Inti Pembahasan (TL;DR)

Masalah yang dihadapi: `View` class saat ini masih hardcoded ke `User` type. Kita perlu membuatnya menjadi **generic class** agar bisa bekerja dengan ANY model type. Namun, saat kita menambahkan dua generic type parameters (`T extends Model<K>, K`), muncul error: *"Type 'K' does not satisfy the constraint 'HasId'"*.

Solusi: Export `HasId` interface dari `Model.ts` dan tambahkan constraint `K extends HasId` pada View class. Ini memastikan bahwa semua models yang digunakan dengan View memiliki property `id?: number`, yang penting untuk CRUD operations.

---

## 2. Visualisasi Konsep (Generic Constraints)

### Masalah: View Hardcoded ke User Type

```
┌────────────────────────────────────────────────────────────────────┐
│               MASALAH: View Hardcoded ke User                      │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  View.ts (SEBELUM Generic)                                        │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  import { User } from '../models/User';                 │    │
│  │                                                        │    │
│  │  export abstract class View {                          │    │
│  │    constructor(                                        │    │
│  │      public parent: Element,                           │    │
│  │      public model: User  ◀─────── HARDCODED to User!  │    │
│  │    ) { ... }                                           │    │
│  │                                                        │    │
│  │    render(): void { ... }                              │    │
│  │    bindEvents(): void { ... }                          │    │
│  │    bindModel(): void { ... }                           │    │
│  │                                                        │    │
│  │    abstract template(): string;                        │    │
│  │    abstract eventsMap(): EventsMap;                    │    │
│  │  }                                                     │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  PROBLEMS:                                                         │
│  ❌ Hanya bisa pakai User model                                   │
│  ❌ Tidak bisa pakai model lain (Product, Post, dll)               │
│  ❌ Harus buat View class berbeda untuk tiap model                │
│  ❌ Tidak reusable untuk model types lain                         │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### Solusi: Generic View dengan Constraints

```
┌────────────────────────────────────────────────────────────────────┐
│            SOLUSI: Generic View dengan Type Constraints            │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  Model.ts                                                          │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  // Interface untuk constraint                           │    │
│  │  export interface HasId {                                │    │
│  │    id?: number;  // Semua models WAJIB punya id          │    │
│  │  }                                                      │    │
│  │                                                         │    │
│  │  // Generic Model class                                  │    │
│  │  export class Model<T extends HasId> {                  │    │
│  │    constructor(private data: T) {}                      │    │
│  │                                                         │    │
│  │    get(key: keyof T): any { ... }                       │    │
│  │    set(value: T): void { ... }                          │    │
│  │    on(event: string, callback: Callback): void { ... }  │    │
│  │  }                                                      │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  View.ts                                                           │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  import { Model, HasId } from '../models/Model';        │    │
│  │                                                        │    │
│  │  export abstract class View<                           │    │
│  │    T extends Model<K>,  ◀─────── Model generic         │    │
│  │    K extends HasId       ◀─────── Data generic         │    │
│  │  > {                                                    │    │
│  │    constructor(                                        │    │
│  │      public parent: Element,                           │    │
│  │      public model: T      ◀─────── Generic Model type  │    │
│  │    ) { ... }                                           │    │
│  │                                                        │    │
│  │    // Reusable methods (sama untuk semua models)       │    │
│  │    render(): void { ... }                              │    │
│  │    bindEvents(): void { ... }                          │    │
│  │    bindModel(): void { ... }                           │    │
│  │                                                        │    │
│  │    // Abstract methods                                 │    │
│  │    abstract template(): string;                        │    │
│  │    abstract eventsMap(): EventsMap;                    │    │
│  │  }                                                     │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  UserForm.ts (Generic Implementation)                             │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  import { View } from './View';                          │    │
│  │  import { User } from '../models/User';                 │    │
│  │                                                        │    │
│  │  // UserProps extends HasId (punya id)                  │    │
│  │  interface UserProps {                                  │    │
│  │    id?: number;     ← Dari HasId                       │    │
│  │    name?: string;                                       │
│  │    age?: number;                                        │
│  │  }                                                     │    │
│  │                                                        │    │
│  │  // User extends Model<UserProps>                       │    │
│  │  class User extends Model<UserProps> { ... }            │    │
│  │                                                        │    │
│  │  // UserForm extends View<User, UserProps>              │    │
│  │  export class UserForm extends View<                   │    │
│  │    User,        ← T: Model type                        │    │
│  │    UserProps   ← K: Data props type                    │    │
│  │  > {                                                    │    │
│  │    template(): string { ... }                           │    │
│  │    eventsMap(): EventsMap { ... }                       │    │
│  │  }                                                     │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  ProductForm.ts (Contoh Lain)                                     │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  interface ProductProps {                                │    │
│  │    id?: number;     ← Dari HasId                       │    │
│  │    name?: string;                                       │
│  │    price?: number;                                      │
│  │  }                                                     │    │
│  │                                                        │    │
│  │  class Product extends Model<ProductProps> { ... }      │    │
│  │                                                        │    │
│  │  export class ProductForm extends View<                │    │
│  │    Product,        ← T: Model type                     │    │
│  │    ProductProps   ← K: Data props type                 │    │
│  │  > {                                                  │    │
│  │    template(): string { ... }                           │    │
│  │    eventsMap(): EventsMap { ... }                       │    │
│  │  }                                                     │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  KEUNTUNGAN:                                                       │
│  ✅ View class sekarang generic, bisa dipakai untuk ANY model     │
│  ✅ HasId constraint memastikan semua models punya id             │
│  ✅ Type safety dengan generic constraints                        │
│  ✅ Reusable untuk User, Product, Post, dll                       │
│  ✅ TypeScript enforce HasId constraint at compile-time           │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### Generic Constraints Diagram

```
┌────────────────────────────────────────────────────────────────────┐
│              GENERIC CONSTRAINTS EXPLAINED                          │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  SYNTAX:                                                           │
│  class View<T extends Model<K>, K extends HasId>                  │
│                   │                │                               │
│                   │                └─→ K harus punya id (HasId)    │
│                   │                                                    │
│                   └─→ T harus Model<K>                             │
│                                                                    │
│  TYPE PARAMETERS:                                                  │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  T = Model type (User, Product, Post, dll)              │    │
│  │  K = Data props type (UserProps, ProductProps, dll)      │    │
│  │                                                         │    │
│  │  CONSTRAINTS:                                            │    │
│  │  • T extends Model<K>   → T adalah Model dengan data K   │    │
│  │  • K extends HasId      → K WAJIB punya property id      │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  CONSTRAINT CHAIN:                                                 │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │                                                          │    │
│  │  K extends HasId                                        │    │
│  │      │                                                   │    │
│  │      └─→ { id?: number }                                 │    │
│  │                                                          │    │
│  │  Model<K> extends K                                      │    │
│  │      │                                                   │    │
│  │      └─→ Model<{ id?: number, ...otherProps }>           │    │
│  │                                                          │    │
│  │  T extends Model<K>                                      │    │
│  │      │                                                   │    │
│  │      └─→ T = User, Product, Post, dll                    │    │
│  │           yang semuanya extends Model<K>                │    │
│  │                                                          │    │
│  │  View<T, K>                                             │    │
│  │      │                                                   │    │
│  │      └─→ View<User, UserProps>                          │    │
│  │           View<Product, ProductProps>                    │    │
│  │           View<Post, PostProps>                          │    │
│  │                                                          │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Export HasId Interface dari Model.ts

Pertama, kita perlu export `HasId` interface:

```typescript
// File: src/models/Model.ts

/**
 * Interface untuk constraint
 * Semua models yang akan dipakai dengan View WAJIB implement ini
 */
export interface HasId {
  id?: number;
}

/**
 * Generic Model class
 * T adalah type untuk data properties
 * T HARUS extends HasId (punya id)
 */
export class Model<T extends HasId> {
  // ... implementation
}
```

**Penjelasan:**
- `HasId` interface mendefinisikan contract: "Harus punya property `id?: number`"
- `export` keyword membuat interface bisa di-import di file lain
- `id?` → Optional property (mungkin belum ada saat create new)

---

### Langkah 2: Update View.ts dengan Generic Types

Sekarang update View class untuk menjadi generic:

```typescript
// File: src/views/View.ts

// ❌ SEBELUM (Hardcoded ke User)
import { User } from '../models/User';

export abstract class View {
  constructor(
    public parent: Element,
    public model: User  // ❌ Hanya bisa User
  ) {
    this.bindModel();
  }

  // ... rest of implementation
}

// ✅ SESUDAH (Generic dengan constraints)
import { Model, HasId } from '../models/Model';

export abstract class View<
  T extends Model<K>,  // T: Model type (User, Product, dll)
  K extends HasId      // K: Data props type (UserProps, ProductProps, dll)
> {
  constructor(
    public parent: Element,
    public model: T  // ✅ Generic! Bisa User, Product, dll
  ) {
    this.bindModel();
  }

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

  abstract template(): string;
  abstract eventsMap(): { [key: string]: () => void };
}
```

**Penjelasan Generic Parameters:**
```typescript
View<
  T extends Model<K>,  // Type parameter 1: T
  K extends HasId      // Type parameter 2: K
>

// T = Model type (User, Product, Post)
// K = Data props type (UserProps, ProductProps, PostProps)

// CONSTRAINTS:
// • T harus extends Model<K> (Model dengan data type K)
// • K harus extends HasId (punya property id)
```

---

### Langkah 3: Update User Model untuk Implements HasId

Pastikan User model dan props mengimplement HasId:

```typescript
// File: src/models/User.ts

import { Model, HasId } from './Model';

/**
 * UserProps interface
 * Extends HasId (punya id?: number)
 */
export interface UserProps extends HasId {
  name?: string;
  age?: number;
}

/**
 * User Model
 * Extends Model<UserProps>
 */
export class User extends Model<UserProps> {
  /**
   * Static factory method untuk create User
   */
  static buildUser(attrs: UserProps): User {
    return new User(attrs);
  }

  /**
   * Set random age
   */
  setRandomAge(): void {
    const age = Math.round(Math.random() * 100);
    this.set({ age });
  }
}
```

**Penjelasan:**
- `UserProps extends HasId` → UserProps punya `id?: number` + props tambahan
- `User extends Model<UserProps>` → User adalah Model dengan data UserProps
- Type `UserProps` otomatis punya `id` karena extends HasId

---

### Langkah 4: Update UserForm untuk Use Generic Types

Update UserForm untuk specify generic type arguments:

```typescript
// File: src/views/UserForm.ts

import { View } from './View';
import { User } from '../models/User';

/**
 * UserForm View
 * Extend generic View<User, UserProps>
 */
export class UserForm extends View<User, UserProps> {
  // ✅ T = User (Model type)
  // ✅ K = UserProps (Data props type)

  // ==========================================
  // IMPLEMENT ABSTRACT METHODS
  // ==========================================

  template(): string {
    return `
      <div class="user-form">
        <h1>User Details</h1>
        <div>ID: ${this.model.get('id') || 'N/A'}</div>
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

  eventsMap(): { [key: string]: () => void } {
    return {
      'click:.set-name': this.onSetNameClick,
      'click:.set-random-age': this.onSetRandomAgeClick,
    };
  }

  // ==========================================
  // CUSTOM METHODS
  // ==========================================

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

  onSetRandomAgeClick = (): void => {
    const age = Math.round(Math.random() * 100);
    this.model.set({ age });
    console.log(`✅ Age updated ke: ${age}`);
  }
}
```

---

### Langkah 5: Contoh Model Lain (Product)

Sekarang kita bisa dengan mudah membuat model lain:

```typescript
// File: src/models/Product.ts

import { Model, HasId } from './Model';

/**
 * ProductProps interface
 * Extends HasId
 */
export interface ProductProps extends HasId {
  name?: string;
  price?: number;
  description?: string;
}

/**
 * Product Model
 */
export class Product extends Model<ProductProps> {
  /**
   * Static factory method
   */
  static buildProduct(attrs: ProductProps): Product {
    return new Product(attrs);
  }

  /**
   * Apply discount
   */
  applyDiscount(percent: number): void {
    const price = this.get('price') || 0;
    const discountedPrice = price * (1 - percent / 100);
    this.set({ price: discountedPrice });
  }
}
```

```typescript
// File: src/views/ProductForm.ts

import { View } from './View';
import { Product } from '../models/Product';

/**
 * ProductForm View
 * Extend generic View<Product, ProductProps>
 */
export class ProductForm extends View<Product, ProductProps> {
  template(): string {
    return `
      <div class="product-form">
        <h1>Product Details</h1>
        <div>ID: ${this.model.get('id') || 'N/A'}</div>
        <div>Name: ${this.model.get('name')}</div>
        <div>Price: $${this.model.get('price')}</div>

        <div>
          <h3>Update Price</h3>
          <input
            class="price-input"
            type="number"
            placeholder="Enter new price"
          />
          <button class="set-price">Update Price</button>
        </div>

        <div>
          <h3>Apply Discount</h3>
          <button class="apply-10-discount">10% Off</button>
          <button class="apply-20-discount">20% Off</button>
        </div>
      </div>
    `;
  }

  eventsMap(): { [key: string]: () => void } {
    return {
      'click:.set-price': this.onSetPriceClick,
      'click:.apply-10-discount': () => this.onApplyDiscountClick(10),
      'click:.apply-20-discount': () => this.onApplyDiscountClick(20),
    };
  }

  onSetPriceClick = (): void => {
    const input = this.parent.querySelector('.price-input') as HTMLInputElement;

    if (!input) return;

    const price = parseFloat(input.value);

    if (isNaN(price) || price < 0) {
      console.warn('Invalid price!');
      return;
    }

    this.model.set({ price });
    console.log(`✅ Price updated ke: $${price}`);
  }

  onApplyDiscountClick = (percent: number): void => {
    this.model.applyDiscount(percent);
    console.log(`✅ ${percent}% discount applied!`);
  }
}
```

**Referensi TypeScript (Context7):**
```typescript
// Generic Constraints dengan interface
interface Lengthwise {
  length: number;
}

// T extends Lengthwise → T WAJIB punya property length
function loggingIdentity<Type extends Lengthwise>(arg: Type): Type {
  console.log(arg.length);  // ✅ Aman, T pasti punya length
  return arg;
}

// ✅ Valid: object punya length
loggingIdentity({ length: 10, value: 3 });

// ❌ Invalid: number tidak punya length
// loggingIdentity(3);  // Error!
```

---

## 4. Bedah Kode & Error

### Error yang Terjadi: Type 'K' does not satisfy the constraint 'HasId'

**Error Message:**
```
Type 'K' does not satisfy the constraint 'HasId'.ts(2344)

View.ts(3, 48): This type parameter might need an `extends HasId` constraint.
(type parameter) K in View<T extends Model<K>, K>
```

**Penyebab:**
```typescript
// ❌ KURANG constraint untuk K
export abstract class View<T extends Model<K>, K> {
  //                                        ^^^
  //                                        K tidak punya constraint!
}

// Model<K> expects K extends HasId
// Tapi View tidak enforce K extends HasId
// TypeScript complain: "K mungkin tidak punya HasId!"
```

**Solusi:**
```typescript
// ✅ TAMBAH constraint untuk K
import { Model, HasId } from '../models/Model';

export abstract class View<
  T extends Model<K>,
  K extends HasId  // ✅ K sekarang constrained to HasId
> {
  // ...
}
```

---

### Error Types yang Mungkin Terjadi

#### Error 1: Type 'K' does not satisfy the constraint 'HasId'

```typescript
// ❌ ERROR: Lupa export HasId
// File: Model.ts
interface HasId {  // ❌ Tidak di-export
  id?: number;
}

// File: View.ts
import { Model } from '../models/Model';  // ❌ HasId tidak di-import

export abstract class View<T extends Model<K>, K> {
  // ❌ Error: K tidak punya constraint HasId
}
```

**Solusi:**
```typescript
// ✅ SOLUSI 1: Export HasId
// File: Model.ts
export interface HasId {  // ✅ Export
  id?: number;
}

// File: View.ts
import { Model, HasId } from '../models/Model';  // ✅ Import HasId

export abstract class View<T extends Model<K>, K extends HasId> {
  // ✅ K sekarang extends HasId
}
```

---

#### Error 2: Cannot find name 'HasId'

```typescript
// ❌ ERROR: Lupa import HasId
// File: View.ts
import { Model } from '../models/Model';  // ❌ HasId tidak di-import

export abstract class View<T extends Model<K>, K extends HasId> {
  // ❌ Error: Cannot find name 'HasId'
}
```

**Solusi:**
```typescript
// ✅ SOLUSI: Import HasId
import { Model, HasId } from '../models/Model';  // ✅ Import HasId

export abstract class View<T extends Model<K>, K extends HasId> {
  // ✅ HasId sekarang dikenali
}
```

---

#### Error 3: Type 'UserProps' has no properties in common with type 'HasId'

```typescript
// ❌ ERROR: UserProps tidak extends HasId
// File: User.ts
import { Model } from './Model';  // ❌ HasId tidak di-import

export interface UserProps {  // ❌ Tidak extends HasId
  name?: string;
  age?: number;
}

export class User extends Model<UserProps> {
  // ❌ Error: UserProps tidak punya id
}
```

**Solusi:**
```typescript
// ✅ SOLUSI: UserProps extends HasId
import { Model, HasId } from './Model';  // ✅ Import HasId

export interface UserProps extends HasId {  // ✅ Extends HasId
  name?: string;
  age?: number;
  // id?: number; ← Otomatis ada dari HasId
}

export class User extends Model<UserProps> {
  // ✅ UserProps sekarang punya id
}
```

---

#### Error 4: Generic type instantiation is excessively deep

```typescript
// ❌ ERROR: Circular generic constraint
export abstract class View<T extends Model<T>> {
  //                          ^^^^^^^^^
  //                          T extends Model<T>?
  //                          Circular!
}
```

**Solusi:**
```typescript
// ✅ SOLUSI: Pisah type parameters
export abstract class View<
  T extends Model<K>,  // T extends Model dengan data K
  K extends HasId      // K adalah data props type
> {
  // ✅ Tidak circular
}
```

---

### Generic Type Inference Examples

**Contoh 1: Type Inference Berfungsi**
```typescript
// TypeScript bisa infer types dari constructor arguments
const user = User.buildUser({ name: 'John', age: 30 });
const userForm = new UserForm(root, user);

// TypeScript infer:
// • T = User
// • K = UserProps
// ✅ Tidak perlu specify types secara eksplisit
```

**Contoh 2: Explicit Type Specification**
```typescript
// Bisa juga specify types secara eksplisit
const userForm: View<User, UserProps> = new UserForm(root, user);

// Atau
class UserForm extends View<User, UserProps> {
  // ✅ Explicit type specification
}
```

**Contoh 3: Generic Constraints Enforcement**
```typescript
// ❌ ERROR: Tidak memenuhi constraint
interface BadProps {
  name?: string;  // ❌ Tidak punya id!
}

class BadModel extends Model<BadProps> {
  // ❌ Error: BadProps tidak extends HasId
}

// ✅ OK: Memenuhi constraint
interface GoodProps extends HasId {
  name?: string;  // ✅ Punya id dari HasId
}

class GoodModel extends Model<GoodProps> {
  // ✅ OK: GoodProps extends HasId
}
```

---

## 5. Kesimpulan

**Apa yang Kita Pelajari:**

1. **Generic Class dengan Multiple Type Parameters:** `View<T, K>` dengan dua type parameters
2. **Generic Constraints:** `T extends Model<K>` dan `K extends HasId`
3. **HasId Interface:** Contract untuk memastikan semua models punya `id` property
4. **Export/Import Interfaces:** Export `HasId` untuk dipakai di View.ts
5. **Type Safety:** TypeScript enforce constraints at compile-time
6. **Reusability:** Satu View class bisa dipakai untuk User, Product, Post, dll

**Langkah Solusi:**
1. ✅ Export `HasId` interface dari `Model.ts`
2. ✅ Import `HasId` di `View.ts`
3. ✅ Tambah constraint `K extends HasId` pada View class
4. ✅ Update semua model props untuk extends `HasId`
5. ✅ Update view classes untuk specify generic types

**Konsep Kunci:**
- `HasId` interface → Contract untuk id property
- Generic constraints `extends HasId` → Enforce id property at compile-time
- Multiple type parameters `<T, K>` → Flexible type system
- Type inference → TypeScript otomatis infer types
- Generic classes → Reusable logic untuk berbagai types

**Referensi TypeScript (Context7):**
- Generic constraints dengan `extends` keyword
- Interface untuk type constraints
- Multiple type parameters
- Type inference patterns
- Compile-time type enforcement

**Keuntungan Generic View:**
- ✅ Satu View class untuk semua model types
- ✅ Type safety dengan generic constraints
- ✅ Enforce id property untuk semua models
- ✅ Reusable, maintainable code
- ✅ TypeScript compile-time checking

**Next Up:** Dengan generic View class yang sudah flexible, kita sekarang siap untuk membuat berbagai view types (UserForm, ProductForm, PostShow, dll) dengan mudah dan tetap type-safe!

---

## Referensi Tambahan (TypeScript)

Dari dokumentasi resmi TypeScript (Context7):

### 1. Generic Constraints Syntax

```typescript
// Single type parameter dengan constraint
interface Lengthwise {
  length: number;
}

function loggingIdentity<T extends Lengthwise>(arg: T): T {
  console.log(arg.length);
  return arg;
}
```

### 2. Multiple Type Parameters

```typescript
// Dua type parameters dengan constraints
function getProperty<T, K extends keyof T>(obj: T, key: K) {
  return obj[key];
}

// Usage
const obj = { a: 1, b: 2 };
getProperty(obj, 'a');  // ✅ OK
// getProperty(obj, 'c');  // ❌ Error
```

### 3. Interface untuk Constraints

```typescript
interface HasId {
  id?: number;
}

class Model<T extends HasId> {
  constructor(private data: T) {}

  getId(): number | undefined {
    return this.data.id;  // ✅ Aman, T pasti punya id
  }
}
```

### 4. Extending Multiple Constraints

```typescript
interface HasId {
  id?: number;
}

interface Timestamps {
  createdAt: Date;
  updatedAt: Date;
}

// Model harus punya HasId DAN Timestamps
class Model<T extends HasId & Timestamps> {
  constructor(private data: T) {}

  getId(): number | undefined {
    return this.data.id;
  }

  getCreatedDate(): Date {
    return this.data.createdAt;
  }
}
```

### 5. Generic Class Constraints

```typescript
// Generic class dengan constraints
abstract class View<
  T extends Model<K>,
  K extends HasId
> {
  constructor(public model: T) {}

  render(): void {
    // T dan K tersedia dengan constraints yang terpenuhi
    const id = this.model.get('id');
    console.log(`Rendering model with ID: ${id}`);
  }
}
```
