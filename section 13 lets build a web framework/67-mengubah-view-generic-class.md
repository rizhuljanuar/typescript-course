# Mengubah View Menjadi Generic Class (Type Parameters & Constraints)

## 1. Inti Pembahasan (TL;DR)

Masalah yang dihadapi: View class masih memiliki reference langsung ke `User` type, yang berarti hanya bisa digunakan dengan User model. Kita perlu mengubah View menjadi **generic class** agar bisa bekerja dengan ANY model type (User, Product, Post, dll).

Solusi: Ubah View menjadi generic class dengan **DUA type parameters**: `<T extends Model<K>, K>`. `T` adalah model type (User, Product, dll) dan `K` adalah data props type (UserProps, ProductProps, dll). Ini memungkinkan View bekerja dengan berbagai model types sambil tetap type-safe.

---

## 2. Visualisasi Konsep (Generic Type Parameters)

### Masalah: View Terikat ke User Type

```
┌────────────────────────────────────────────────────────────────────┐
│             MASALAH: View Hardcoded ke User                        │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  View.ts                                                           │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  import { User } from '../models/User';                 │    │
│  │                                                         │    │
│  │  export abstract class View {                          │    │
│  │    constructor(                                        │    │
│  │      public parent: Element,                           │    │
│  │      public model: User  ◀─────── HARDCODED!           │    │
│  │    ) { ... }                                           │    │
│  │                                                         │    │
│  │    bindModel(): void {                                 │    │
│  │      this.model.on('change', () => {  ◀─── Mengakses   │    │
│  │        this.render();                                   │    │
│  │      });                                                │    │
│  │    }                                                    │    │
│  │                                                         │    │
│  │    abstract template(): string;                        │    │
│  │    abstract eventsMap(): EventsMap;                    │    │
│  │  }                                                     │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  PROBLEMS:                                                         │
│  ❌ Hanya bisa pakai User model                                   │
│  ❌ Tidak bisa pakai Product, Post, atau model lain               │
│  ❌ Harus buat View class terpisah untuk tiap model type          │
│  ❌ Tidak reusable                                                 │
│  ❌ Code duplication                                               │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### Solusi: Generic View dengan Dual Type Parameters

```
┌────────────────────────────────────────────────────────────────────┐
│         SOLUSI: Generic View dengan <T extends Model<K>, K>       │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  View.ts                                                           │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  import { Model } from '../models/Model';                │    │
│  │                                                         │    │
│  │  export abstract class View<                           │    │
│  │    T extends Model<K>,  ◀─────── T = Model type         │    │
│  │    K                    ◀─────── K = Data props type     │    │
│  │  > {                                                    │    │
│  │    constructor(                                        │    │
│  │      public parent: Element,                           │    │
│  │      public model: T      ◀─────── GENERIC!             │    │
│  │    ) { ... }                                           │    │
│  │                                                         │    │
│  │    bindModel(): void {                                 │    │
│  │      this.model.on('change', () => {  ◀─── TypeScript  │    │
│  │        this.render();              tahu T punya 'on'    │    │
│  │      });                                 karena T      │    │
│  │    }                                    extends Model  │    │
│  │                                                         │    │
│  │    abstract template(): string;                        │    │
│  │    abstract eventsMap(): EventsMap;                    │    │
│  │  }                                                     │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  UserForm.ts                                                       │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  import { View } from './View';                          │    │
│  │  import { User, UserProps } from '../models/User';       │    │
│  │                                                         │    │
│  │  export class UserForm extends View<                    │    │
│  │    User,        ← T: Model type (User)                  │    │
│  │    UserProps   ← K: Data props type (UserProps)         │    │
│  │  > {                                                    │    │
│  │    // TypeScript tahu:                                   │    │
│  │    // • this.model: User                                │    │
│  │    // • this.model.get('name'): string                  │    │
│  │    // • this.model.set({ ... }): void                   │    │
│  │                                                         │    │
│  │    template(): string {                                 │    │
│  │      const name = this.model.get('name');  ← Type-safe! │    │
│  │      return `<div>${name}</div>`;                       │    │
│  │    }                                                    │    │
│  │                                                         │    │
│  │    eventsMap(): EventsMap { ... }                       │    │
│  │  }                                                     │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  ProductForm.ts (Contoh Lain)                                     │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  import { View } from './View';                          │    │
│  │  import { Product, ProductProps } from '../models/Product' │  │
│  │                                                         │    │
│  │  export class ProductForm extends View<                  │    │
│  │    Product,        ← T: Model type (Product)             │    │
│  │    ProductProps   ← K: Data props type (ProductProps)    │    │
│  │  > {                                                    │    │
│  │    // TypeScript tahu:                                   │    │
│  │    // • this.model: Product                              │    │
│  │    // • this.model.get('price'): number                  │    │
│  │    // • this.model.set({ ... }): void                    │    │
│  │                                                         │    │
│  │    template(): string {                                 │    │
│  │      const price = this.model.get('price'); ← Type-safe!│    │
│  │      return `<div>$${price}</div>`;                      │    │
│  │    }                                                    │    │
│  │                                                         │    │
│  │    eventsMap(): EventsMap { ... }                       │    │
│  │  }                                                     │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  KEUNTUNGAN:                                                       │
│  ✅ View sekarang generic, bisa untuk ANY model                    │
│  ✅ TypeScript tahu exact type dari model (User, Product, dll)    │
│  ✅ Type-safe access ke model properties                          │
│  ✅ Reusable untuk berbagai model types                           │
│  ✅ No code duplication                                           │
│  ✅ Compile-time type checking                                    │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### Generic Type Parameters Deep Dive

```
┌────────────────────────────────────────────────────────────────────┐
│           GENERIC TYPE PARAMETERS: T dan K Dijelaskan              │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  SYNTAX:                                                           │
│  class View<T extends Model<K>, K>                                │
│                   │             │                                  │
│                   │             └─→ K: Data props type              │
│                   │                  (UserProps, ProductProps)       │
│                   │                                                    │
│                   └─→ T: Model type extends Model<K>                │
│                      (User, Product, Post)                          │
│                                                                    │
│  TYPE PARAMETER T:                                                 │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  T extends Model<K>                                     │    │
│  │                                                         │    │
│  │  • T adalah Model type                                 │    │
│  │  • T HARUS extends Model<K>                            │    │
│  │  • T bisa jadi: User, Product, Post, dll               │    │
│  │  • T menentukan class model (ada method on, set, get)   │    │
│  │                                                         │    │
│  │  Examples:                                              │    │
│  │  View<User, UserProps>      → T = User                 │    │
│  │  View<Product, ProductProps> → T = Product             │    │
│  │  View<Post, PostProps>       → T = Post                │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  TYPE PARAMETER K:                                                 │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  K (tidak ada constraint selain dari penggunaan T)      │    │
│  │                                                         │    │
│  │  • K adalah Data props type                             │    │
│  │  • K menentukan properties yang ada di model            │    │
│  │  • K bisa jadi: UserProps, ProductProps, PostProps      │    │
│  │  • K digunakan di Model<K> untuk define data type       │    │
│  │                                                         │    │
│  │  Examples:                                              │    │
│  │  View<User, UserProps>      → K = UserProps             │    │
│  │  View<Product, ProductProps> → K = ProductProps         │    │
│  │  View<Post, PostProps>       → K = PostProps            │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  HUBUNGAN T dan K:                                                │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │                                                          │    │
│  │  T extends Model<K>                                     │    │
│  │      │                                                   │    │
│  │      └─→ Model yang diparameterize dengan K             │    │
│  │                                                          │    │
│  │  Jika K = UserProps:                                    │    │
│  │  maka T = Model<UserProps> atau subclass-nya             │    │
│  │                                                          │    │
│  │  Jika K = ProductProps:                                  │    │
│  │  maka T = Model<ProductProps> atau subclass-nya          │    │
│  │                                                          │    │
│  │  CONTOH KONKRET:                                         │    │
│  │  ┌────────────────────────────────────────────────┐    │    │
│  │  │  interface UserProps {                        │    │    │
│  │  │    name?: string;                             │    │    │
│  │  │    age?: number;                              │    │    │
│  │  │  }                                            │    │    │
│  │  │                                               │    │    │
│  │  │  class User extends Model<UserProps> { ... } │    │    │
│  │  │                                               │    │    │
│  │  │  class UserForm extends View<                │    │    │
│  │  │    User,        ← T = User                   │    │    │
│  │  │    UserProps   ← K = UserProps               │    │    │
│  │  │  > { ... }                                   │    │    │
│  │  └────────────────────────────────────────────────┘    │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Hapus Reference ke User di View.ts

Pertama, hapus import User dan ganti dengan generic type:

```typescript
// File: src/views/View.ts

// ❌ SEBELUM: Hardcoded ke User
import { User } from '../models/User';

export abstract class View {
  constructor(
    public parent: Element,
    public model: User  // ❌ Hanya User
  ) {
    this.bindModel();
  }

  bindModel(): void {
    this.model.on('change', () => {  // ❌ Error jika bukan User
      this.render();
    });
  }

  // ... rest of implementation
}

// ✅ SESUDAH: Generic dengan T
import { Model } from '../models/Model';

export abstract class View<T extends Model<K>, K> {
  constructor(
    public parent: Element,
    public model: T  // ✅ Generic! Bisa User, Product, dll
  ) {
    this.bindModel();
  }

  bindModel(): void {
    this.model.on('change', () => {  // ✅ TypeScript tahu T punya method 'on'
      this.render();
    });
  }

  // ... rest of implementation
}
```

**Penjelasan:**
- Hapus `import { User }` → Tidak butuh specific User type
- Tambahkan `<T extends Model<K>, K>` → View menjadi generic
- Ganti `User` dengan `T` → Model type sekarang generic
- TypeScript tahu `T` punya method `on` karena `T extends Model<K>`

---

### Langkah 2: Memahami Error dan Kenapa Constraint Diperlukan

Saat kita membuat View generic, muncul error:

```typescript
// ❌ ERROR: Property 'on' might not exist on type T
export abstract class View<T> {  // ← Tidak ada constraint
  constructor(
    public parent: Element,
    public model: T  // ❌ TypeScript tidak tahu apa saja yang T punya
  ) {
    this.bindModel();
  }

  bindModel(): void {
    this.model.on('change', () => {  // ❌ Error: 'on' might not exist on T
      this.render();
    });
  }
}
```

**Masalah:**
- TypeScript tidak tahu apa saja properties/methods yang `T` punya
- `T` bisa saja ANY type → Tidak ada guarantee punya method `on`
- TypeScript complain: "Mungkin `T` tidak punya property `on`"

**Solusi 1: Interface untuk Constraint (DIBATALKAN)**
```typescript
// ❌ BATAL: Interface approach (terlalu kompleks)
interface ModelForView {
  on(eventName: string, callback: Callback): void;
  get(key: string): any;
  set(value: any): void;
  // ... harus list SEMUA properties dari Model!
}

export abstract class View<T extends ModelForView> {
  // ❌ Masalah: Harus update interface setiap kali Model berubah
  // ❌ Duplikasi: Interface + Model class punya definisi yang sama
}
```

**Solusi 2: Gunakan Model Class sebagai Constraint (DIPILIH) ✅**
```typescript
// ✅ PILIHAN: Gunakan Model class sebagai constraint
import { Model } from '../models/Model';

export abstract class View<T extends Model<K>, K> {
  // ✅ T extends Model<K> → T pasti punya semua Model methods
  // ✅ Tidak perlu define manual di interface
  // ✅ Single source of truth: Model class
}
```

**Kenapa Solusi 2 Lebih Baik?**
1. ✅ Single source of truth (Model class)
2. ✅ Tidak perlu maintain separate interface
3. ✅ Otomatis sync dengan Model changes
4. ✅ Less code duplication

---

### Langkah 3: Memahami Kenapa Perlu DUA Type Parameters

Masalah berikutnya: Model sendiri adalah generic class!

```typescript
// File: src/models/Model.ts

export class Model<T> {  // ← Model adalah GENERIC class!
  constructor(private data: T) {}

  get(key: keyof T): any { ... }
  set(value: T): void { ... }
  on(event: string, callback: Callback): void { ... }
}
```

**Masalah:**
```typescript
// ❌ ERROR: Generic type 'Model<T>' requires 1 type argument(s)
export abstract class View<T extends Model> {
  //                                  ^^^^^
  //                                  Model butuh type parameter!
  constructor(public model: T) {}
}
```

**Penjelasan:**
- `Model<T>` adalah generic class → Butuh type parameter
- Tidak bisa refer `Model` tanpa specify type parameter
- Harus provide type: `Model<UserProps>`, `Model<ProductProps>`, dll

**Solusi: Dual Type Parameters**
```typescript
// ✅ SOLUSI: Dua type parameters
export abstract class View<
  T extends Model<K>,  // T: Model type
  K                   // K: Data props type
> {
  constructor(
    public parent: Element,
    public model: T  // T = User, Product, dll
  ) {
    this.bindModel();
  }

  bindModel(): void {
    this.model.on('change', () => {
      this.render();
    });
  }
}
```

**Referensi TypeScript (Context7):**
```typescript
// Type parameters dalam generic constraints (F-Bounded Polymorphism)
function assign<T extends U, U>(target: T, source: U): T {
  for (let id in source) {
    target[id] = source[id];
  }
  return target;
}

// T extends U → T constrained oleh type parameter U lain
let x = { a: 1, b: 2, c: 3, d: 4 };
assign(x, { b: 10, d: 20 });  // ✅ OK
// assign(x, { e: 0 });       // ❌ Error: 'e' not in target
```

---

### Langkah 4: Visualisasi Hubungan T dan K

```
┌────────────────────────────────────────────────────────────────────┐
│              HUBUNGAN ANTARA T dan K                               │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  SYNTAX:                                                           │
│  View<T extends Model<K>, K>                                      │
│                                     │                             │
│                                     └─→ K dipakai di sini         │
│                                                                    │
│  FLOW:                                                             │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │                                                          │    │
│  │  1. UserForm specify View<User, UserProps>              │    │
│  │                                                          │    │
│  │  2. TypeScript process:                                  │    │
│  │     • K = UserProps                                      │    │
│  │     • T extends Model<UserProps>                         │    │
│  │     • T = User (yang extends Model<UserProps>)           │    │
│  │                                                          │    │
│  │  3. Hasil:                                               │    │
│  │     • this.model: User                                  │    │
│  │     • this.model.get('name'): string                     │    │
│  │     • this.model.set({ name: 'John' }): void            │    │
│  │                                                          │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  CONTOH KONKRET:                                                  │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  // Define UserProps                                     │    │
│  │  interface UserProps {                                   │    │
│  │    id?: number;                                          │    │
│  │    name?: string;                                        │    │
│  │    age?: number;                                         │    │
│  │  }                                                      │    │
│  │                                                         │    │
│  │  // Define User model                                    │    │
│  │  class User extends Model<UserProps> {                  │    │
│  │    // Model<UserProps> → K = UserProps                   │    │
│  │  }                                                      │    │
│  │                                                         │    │
│  │  // Define UserForm view                                 │    │
│  │  class UserForm extends View<                           │    │
│  │    User,        ← T = User (extends Model<UserProps>)   │    │
│  │    UserProps   ← K = UserProps                          │    │
│  │  > {                                                    │    │
│  │    constructor(                                        │    │
│  │      public parent: Element,                           │    │
│  │      public model: User  ← Type: User (bukan any!)     │    │
│  │    ) { ... }                                           │    │
│  │                                                         │    │
│  │    someMethod() {                                       │    │
│  │      // TypeScript tahu EXACT type:                     │    │
│  │      const name = this.model.get('name');              │    │
│  │      // name: string  ← TypeScript infer!               │    │
│  │                                                         │    │
│  │      this.model.set({ age: 25 });                       │    │
│  │      // ✅ Type-safe: age harus number                  │    │
│  │    }                                                    │    │
│  │  }                                                     │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

---

### Langkah 5: Update UserForm untuk Specify Generic Types

Sekarang update UserForm untuk menggunakan generic View:

```typescript
// File: src/views/UserForm.ts

import { View } from './View';
import { User, UserProps } from '../models/User';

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
    // TypeScript tahu:
    // • this.model: User
    // • this.model.get('name'): string | undefined
    // • this.model.get('age'): number | undefined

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

    // TypeScript tahu:
    // • this.model.set({ name: string })
    // • Parameter harus sesuai UserProps

    this.model.set({ name });
    console.log(`✅ Name updated ke: ${name}`);
  }

  onSetRandomAgeClick = (): void => {
    const age = Math.round(Math.random() * 100);

    // TypeScript tahu:
    // • this.model.set({ age: number })
    // • age harus number (bukan string)

    this.model.set({ age });
    console.log(`✅ Age updated ke: ${age}`);
  }
}
```

---

### Langkah 6: Contoh Lain - ProductForm

Sekarang kita bisa dengan mudah membuat view untuk model lain:

```typescript
// File: src/models/Product.ts

import { Model, HasId } from './Model';

/**
 * ProductProps interface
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
  static buildProduct(attrs: ProductProps): Product {
    return new Product(attrs);
  }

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
import { Product, ProductProps } from '../models/Product';

/**
 * ProductForm View
 * Extend generic View<Product, ProductProps>
 */
export class ProductForm extends View<Product, ProductProps> {
  // TypeScript tahu:
  // • this.model: Product
  // • this.model.get('price'): number | undefined
  // • this.model.set({ price: number })

  template(): string {
    return `
      <div class="product-form">
        <h1>Product Details</h1>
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

    // ✅ Type-safe: price harus number
    this.model.set({ price });
    console.log(`✅ Price updated ke: $${price}`);
  }

  onApplyDiscountClick = (percent: number): void => {
    // ✅ TypeScript tahu Product punya method applyDiscount
    this.model.applyDiscount(percent);
    console.log(`✅ ${percent}% discount applied!`);
  }
}
```

**Referensi TypeScript (Context7):**
```typescript
// Generic class dengan type inference
class Box<Type> {
  contents: Type;

  constructor(value: Type) {
    this.contents = value;
  }
}

// TypeScript infer type dari argument
const stringBox = new Box("hello!");
// Type: Box<string>

const numberBox = new Box(42);
// Type: Box<number>

// Atau specify secara eksplisit
const explicitBox: Box<string> = new Box("hello");
```

---

## 4. Bedah Kode & Error

### Error yang Mungkin Terjadi

#### Error 1: Property 'on' does not exist on type T

```typescript
// ❌ ERROR: Tidak ada constraint pada T
export abstract class View<T> {
  constructor(public model: T) {}

  bindModel(): void {
    this.model.on('change', () => {  // ❌ Error: 'on' might not exist
      this.render();
    });
  }
}
```

**Solusi:**
```typescript
// ✅ SOLUSI: Tambah constraint T extends Model<K>
import { Model } from '../models/Model';

export abstract class View<T extends Model<K>, K> {
  constructor(public model: T) {}

  bindModel(): void {
    // ✅ TypeScript tahu T punya method 'on' (dari Model)
    this.model.on('change', () => {
      this.render();
    });
  }
}
```

---

#### Error 2: Generic type 'Model<T>' requires 1 type argument(s)

```typescript
// ❌ ERROR: Model butuh type parameter
export abstract class View<T extends Model> {
  //                                  ^^^^^
  //                                  Butuh <K>
}
```

**Solusi:**
```typescript
// ✅ SOLUSI: Tambah type parameter K
export abstract class View<
  T extends Model<K>,  // T extends Model dengan data type K
  K                   // K: Data props type
> {
  // ✅ Model sekarang lengkap: Model<K>
}
```

---

#### Error 3: Type parameter 'K' declared but never used

```typescript
// ❌ WARNING: K dideklarasikan tapi tidak dipakai
export abstract class View<T extends Model<K>, K> {
  //                                        ^ Warning: unused
  constructor(public model: T) {}
  // K tidak dipakai di manapun!
}
```

**Solusi:**
```typescript
// ✅ SOLUSI: Pastikan K dipakai di constraint
export abstract class View<
  T extends Model<K>,  // ✅ K dipakai di sini
  K
> {
  constructor(public model: T) {}
  // ✅ K digunakan untuk define Model<K>
}
```

---

#### Error 4: Expected 2 type arguments, but got 1

```typescript
// ❌ ERROR: Lupa specify K di UserForm
class UserForm extends View<User> {
  //                    ^^^^^^^^^^^
  //                    Error: Expected 2 arguments, but got 1
}
```

**Solusi:**
```typescript
// ✅ SOLUSI: Specify kedua type parameters
import { User, UserProps } from '../models/User';

class UserForm extends View<User, UserProps> {
  // ✅ T = User, K = UserProps
}
```

---

### Type Inference Examples

**Contoh 1: Constructor Type Inference**
```typescript
// TypeScript infer types dari constructor arguments
const user = User.buildUser({ name: 'John', age: 30 });
const userForm = new UserForm(root, user);

// TypeScript infer:
// • T = User (dari type parameter UserForm)
// • K = UserProps (dari type parameter UserForm)
// ✅ Tidak perlu specify types lagi
```

**Contoh 2: Method Return Type Inference**
```typescript
class UserForm extends View<User, UserProps> {
  getName(): string | undefined {
    // TypeScript tahu:
    // • this.model: User
    // • this.model.get('name'): string | undefined

    return this.model.get('name');
  }
}
```

**Contoh 3: Generic Function dengan Inference**
```typescript
// Generic function untuk membuat view
function createView<T extends Model<K>, K>(
  ViewClass: new (parent: Element, model: T) => View<T, K>,
  parent: Element,
  model: T
): View<T, K> {
  return new ViewClass(parent, model);
}

// TypeScript infer T dan K dari arguments
const userForm = createView(UserForm, root, user);
// ✅ T = User, K = UserProps (inferred otomatis)
```

---

## 5. Kesimpulan

**Apa yang Kita Pelajari:**

1. **Menghapus Hardcoded Types:** Menghapus reference langsung ke `User` dari View
2. **Generic Class dengan Dual Parameters:** `<T extends Model<K>, K>` syntax
3. **Type Constraints:** `T extends Model<K>` untuk ensure T punya Model methods
4. **F-Bounded Polymorphism:** Type parameter T constrained oleh type parameter K
5. **Type Safety:** TypeScript tahu exact type dari model properties
6. **Reusability:** Satu View class untuk berbagai model types

**Langkah Implementasi:**
1. ✅ Hapus import User dari View.ts
2. ✅ Tambah generic type parameters: `<T extends Model<K>, K>`
3. ✅ Update UserForm untuk specify types: `View<User, UserProps>`
4. ✅ Pastikan Model di-import dengan benar
5. ✅ Test dengan model lain (Product, dll)

**Konsep Kunci:**
- **T** = Model type (User, Product, Post)
- **K** = Data props type (UserProps, ProductProps, PostProps)
- **T extends Model<K)** = Model yang diparameterize dengan K
- **Type inference** = TypeScript otomatis infer types
- **Compile-time safety** = TypeScript check types at compile-time

**Referensi TypeScript (Context7):**
- Generic class dengan multiple type parameters
- Type parameters dalam generic constraints (F-Bounded Polymorphism)
- Type inference untuk generic classes dan functions
- Generic constraints untuk type safety

**Keuntungan Generic View:**
- ✅ Single View class untuk semua model types
- ✅ Type-safe access ke model properties
- ✅ No code duplication
- ✅ Compile-time type checking
- ✅ Easy untuk buat view baru (ProductForm, PostShow, dll)
- ✅ Better developer experience dengan autocomplete

**Next Up:** Dengan generic View class yang sudah flexible, kita siap untuk membuat berbagai view types dan mulai bekerja pada **Nested Views** - menempatkan satu view di dalam view lain!

---

## Referensi Tambahan (TypeScript)

Dari dokumentasi resmi TypeScript (Context7):

### 1. Generic Class Syntax

```typescript
// Generic class dengan single type parameter
class Box<Type> {
  contents: Type;

  constructor(value: Type) {
    this.contents = value;
  }
}

// Type inference
const stringBox = new Box("hello");  // Box<string>
const numberBox = new Box(42);       // Box<number>
```

### 2. Multiple Type Parameters

```typescript
// Generic class dengan multiple type parameters
class Pair<T, U> {
  first: T;
  second: U;

  constructor(first: T, second: U) {
    this.first = first;
    this.second = second;
  }
}

const pair = new Pair("hello", 42);
// Pair<string, number>
```

### 3. Generic Constraints

```typescript
// Type parameter constrained oleh type parameter lain
function getProperty<T, K extends keyof T>(obj: T, key: K) {
  return obj[key];
}

const obj = { a: 1, b: 2 };
getProperty(obj, 'a');  // ✅ OK
// getProperty(obj, 'c');  // ❌ Error
```

### 4. F-Bounded Polymorphism

```typescript
// Type parameter dalam generic constraint
function assign<T extends U, U>(target: T, source: U): T {
  for (let id in source) {
    target[id] = source[id];
  }
  return target;
}

let x = { a: 1, b: 2, c: 3 };
assign(x, { b: 20 });  // ✅ OK
// assign(x, { d: 4 });  // ❌ Error
```

### 5. Generic Class Inheritance

```typescript
// Generic base class
class Model<T> {
  constructor(protected data: T) {}

  get<K extends keyof T>(key: K): T[K] {
    return this.data[key];
  }
}

// Generic derived class
class View<T extends Model<K>, K> {
  constructor(protected model: T) {}

  render(): void {
    // Model methods available
    const data = this.model.get('key');
  }
}
```
