# Interface sebagai Gatekeeper - Pattern Code Reuse

## 1. Inti Pembahasan (TL;DR)

Interface bekerja sebagai **"Gatekeeper"** yang mengontrol akses ke function. Untuk memanggil function dengan interface parameter, object **HARUS implement** interface tersebut (punya methods/properties yang sesuai). Ini adalah **prime strategy untuk code reuse** di TypeScript: buat functions yang terima interface sebagai parameter, lalu objects/classes mengimplement interface tersebut untuk bisa pakai function tersebut.

## 2. Visualisasi Konsep (Gatekeeper Pattern)

### Visualisasi: Interface sebagai Gatekeeper

```
┌─────────────────────────────────────────────────────────────────┐
│  INTERFACE GATEKEEPER PATTERN                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                        ┌───────────────┐                        │
│                        │   FUNCTION    │                        │
│                        │ printSummary()│                        │
│                        └───────┬───────┘                        │
│                                │                                │
│                                │ Parameter:                      │
│                                │ item: Reportable                │
│                                │                                │
│                                ▼                                │
│                        ┌───────────────┐                        │
│                        │  INTERFACE    │                        │
│                        │  GATEKEEPER   │                        │
│                        │  Reportable   │                        │
│                        │               │                        │
│                        │ Requires:     │                        │
│                        │ summary():    │                        │
│                        │   string      │                        │
│                        └───────┬───────┘                        │
│                                │                                │
│                                │ "Hanya yang implement         │
│                                │  Reportable boleh lewat!"      │
│                                │                                │
│            ┌───────────────────┴───────────────────┐            │
│            │                                       │            │
│            ▼                                       ▼            │
│  ┌───────────────────┐                   ┌───────────────────┐  │
│  │     oldCivic      │                   │      drink        │  │
│  ├───────────────────┤                   ├───────────────────┤  │
│  │ Implementasi:     │                   │ Implementasi:     │  │
│  │ ✅ summary()      │                   │ ✅ summary()      │  │
│  │   return string   │                   │   return string   │  │
│  │                   │                   │                   │  │
│  │ Boleh lewat       │                   │ Boleh lewat       │  │
│  │ gatekeeper! ✅    │                   │ gatekeeper! ✅    │  │
│  └───────────────────┘                   └───────────────────┘  │
│                                                                 │
│  ┌───────────────────┐                                           │
│  │     noSummary     │                                           │
│  ├───────────────────┤                                           │
│  │ ❌ summary()      │                                           │
│  │    tidak ada      │                                           │
│  │                   │                                           │
│  │ DITOLAK oleh      │                                           │
│  │ gatekeeper! ❌    │                                           │
│  └───────────────────┘                                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Visualisasi: Code Reuse Strategy

```
┌─────────────────────────────────────────────────────────────────┐
│  TYPESCRIPT CODE REUSE STRATEGY                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  GENERAL PATTERN:                                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  1. Buat Interface                                      │   │
│  │  2. Buat Function yang terima Interface sebagai param   │   │
│  │  3. Objects/Classes implement Interface                 │   │
│  │  4. Objects bisa dipakai dengan Function                │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  CONCRETE EXAMPLE:                                              │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  STEP 1: Buat Interface                                 │   │
│  ├─────────────────────────────────────────────────────────┤   │
│  │  interface Reportable {                                 │   │
│  │    summary(): string;                                   │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              ↓                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  STEP 2: Buat Function                                  │   │
│  ├─────────────────────────────────────────────────────────┤   │
│  │  function printSummary(item: Reportable): void {        │   │
│  │    console.log(item.summary());                         │   │
│  │  }                                                      │   │
│  │                                                         │   │
│  │  Function "terkunci" dengan interface gatekeeper        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              ↓                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  STEP 3: Objects Implement Interface                    │   │
│  ├─────────────────────────────────────────────────────────┤   │
│  │  const civic = {                                        │   │
│  │    name: 'Civic',                                       │   │
│  │    summary(): string {                                  │   │
│  │      return `Car: ${this.name}`;                         │   │
│  │    }                                                    │   │
│  │  };                                                     │   │
│  │                                                         │   │
│  │  const drink = {                                        │   │
│  │    color: 'brown',                                      │   │
│  │    summary(): string {                                  │   │
│  │      return `Drink: ${this.color}`;                      │   │
│  │    }                                                    │   │
│  │  };                                                     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              ↓                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  STEP 4: Objects Bisa Pakai Function                    │   │
│  ├─────────────────────────────────────────────────────────┤   │
│  │  printSummary(civic);   // ✅ Works!                     │   │
│  │  printSummary(drink);   // ✅ Works!                     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  RESULT: Code Reuse yang Powerful!                             │
└─────────────────────────────────────────────────────────────────┘
```

### Visualisasi: Generalized Pattern

```
┌─────────────────────────────────────────────────────────────────┐
│  GENERALIZED PATTERN (Arbitrary Interface)                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────┐                                           │
│  │   FUNCTION      │                                           │
│  │ someFunction()  │                                           │
│  └────────┬────────┘                                           │
│           │                                                    │
│           │ Requires:                                          │
│           │ arg: SomeInterface                                  │
│           │                                                    │
│           ▼                                                    │
│  ┌─────────────────┐                                           │
│  │   INTERFACE     │                                           │
│  │   GATEKEEPER    │                                           │
│  │ SomeInterface   │                                           │
│  │                 │                                           │
│  │ Requirements:   │                                           │
│  │ - methodA()     │                                           │
│  │ - propB: type   │                                           │
│  └────────┬────────┘                                           │
│           │                                                    │
│           │ "Implement SomeInterface untuk akses!"             │
│           │                                                    │
│           ├───────────────┬──────────────────┐                  │
│           │               │                  │                  │
│           ▼               ▼                  ▼                  │
│  ┌─────────────┐ ┌─────────────┐  ┌─────────────┐            │
│  │  Object A   │ │  Object B   │  │  Object C   │            │
│  ├─────────────┤ ├─────────────┤  ├─────────────┤            │
│  │ Implements  │ │ Implements  │  │ ❌ Does NOT │            │
│  │ SomeInt. ✅ │ │ SomeInt. ✅ │  │ implement   │            │
│  │             │ │             │  │ SomeInt. ❌ │            │
│  │ Can access  │ │ Can access  │  │             │            │
│  │ function ✅  │ │ function ✅  │  │ DENIED ❌   │            │
│  └─────────────┘ └─────────────┘  └─────────────┘            │
│                                                                 │
│  Key Concept:                                                  │
│  - Interface mengontrol akses ke function                      │
│  - Hanya objects yang implement interface yang boleh lewat    │
│  - Code jadi reusable dan type-safe                            │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Konsep: Interface sebagai Gatekeeper

**Apa itu Gatekeeper?**
Interface bertindak sebagai "penjaga gerbang" yang mengontrol mana objects yang boleh mengakses function.

**How it Works:**
1. Function menetapkan interface sebagai requirement
2. Object harus implement interface tersebut
3. TypeScript validasi bahwa object memenuhi requirement
4. Jika lulus, object boleh menggunakan function
5. Jika gagal, TypeScript akan error

**Benefits:**
- Type safety
- Code reuse
- Encapsulation
- Clear contracts
- Maintainable code

### Step 1: Function dengan Interface Parameter

**Membuat Gatekeeper:**

```typescript
interface Reportable {
  summary(): string;
}

// Function dengan interface sebagai "gatekeeper":
function printSummary(item: Reportable): void {
  console.log(item.summary());
}
```

**Penjelasan:**
- `printSummary` adalah function yang "dilindungi"
- Parameter `item` harus bertipe `Reportable`
- `Reportable` adalah gatekeeper
- Hanya objects yang implement `Reportable` boleh lewat

### Step 2: Objects Implement Interface

**Objects yang Implement Gatekeeper:**

```typescript
// Object 1: oldCivic
const oldCivic = {
  name: 'Civic',
  year: 2000,
  broken: true,
  summary(): string {
    return `Name: ${this.name}`;
  }
};

// Object 2: drink
const drink = {
  color: 'brown',
  carbonated: true,
  sugar: 40,
  summary(): string {
    return `Has ${this.sugar}g sugar`;
  }
};
```

**TypeScript Validation:**
- TypeScript cek: `oldCivic` punya `summary()`? ✅
- TypeScript cek: `drink` punya `summary()`? ✅
- Keduanya lulus gatekeeper ✅

### Step 3: Mengakses Function melalui Gatekeeper

**Using the Gatekeeper:**

```typescript
// Kedua objects boleh lewat gatekeeper:
printSummary(oldCivic);  // ✅ Allowed - implements Reportable
printSummary(drink);     // ✅ Allowed - implements Reportable

// Object yang tidak implement:
const noSummary = {
  name: 'Test'
  // ❌ Missing summary()
};

printSummary(noSummary);
// ❌ ERROR - Does not implement Reportable
// Property 'summary' is missing
```

**Penjelasan:**
- Gatekeeper hanya allow objects yang implement interface
- Type safety enforced at compile-time
- Error message jelas jika tidak lulus

### Step 4: Code Reuse Strategy

**Primary Strategy for Code Reuse:**

```typescript
// 1. Create Interface
interface Reportable {
  summary(): string;
}

// 2. Create Function with Interface Parameter
function printSummary(item: Reportable): void {
  console.log(item.summary());
}

// 3. Objects Implement Interface
const car = {
  make: 'Toyota',
  summary(): string { return `Car: ${this.make}`; }
};

const user = {
  name: 'Budi',
  summary(): string { return `User: ${this.name}`; }
};

const product = {
  title: 'Laptop',
  summary(): string { return `Product: ${this.title}`; }
};

// 4. All Objects Can Use the Function
printSummary(car);     // ✅
printSummary(user);    // ✅
printSummary(product); // ✅
```

**Benefits:**
- **Write Once:** Function ditulis sekali
- **Use Everywhere:** Dipakai untuk banyak tipe
- **Type Safe:** Compiler enforce interface
- **Maintainable:** Changes in one place
- **Extensible:** Add new types anytime

### Step 5: General Pattern

**Arbitrary Interface Example:**

```typescript
// Arbitrary interface:
interface Serializable {
  serialize(): string;
}

// Function dengan gatekeeper:
function saveData(item: Serializable): void {
  const data = item.serialize();
  console.log(`Saving: ${data}`);
}

// Objects yang implement:
const user = {
  username: 'budi',
  serialize(): string {
    return JSON.stringify({ username: this.username });
  }
};

const config = {
  settings: {},
  serialize(): string {
    return JSON.stringify(this.settings);
  }
};

// Semua bisa menggunakan function:
saveData(user);    // ✅
saveData(config);  // ✅
```

**Pattern Recognition:**
- Interface → Gatekeeper
- Function → Protected resource
- Objects → Implement interface untuk akses
- Result → Reusable, type-safe code

## 4. Bedah Kode & Examples

### Contoh 1: Gatekeeper Pattern Dasar

```typescript
// GATEKEEPER:
interface Reportable {
  summary(): string;
}

// PROTECTED FUNCTION:
function printReport(item: Reportable): void {
  console.log(item.summary());
}

// OBJECTS YANG LULUS GATEKEEPER:

const car = {
  make: 'Toyota',
  model: 'Camry',
  summary(): string {
    return `${this.make} ${this.model}`;
  }
};

const person = {
  name: 'Budi',
  age: 25,
  summary(): string {
    return `${this.name}, ${this.age} years old`;
  }
};

// MENGAKSES FUNCTION:
printReport(car);     // ✅ "Toyota Camry"
printReport(person);  // ✅ "Budi, 25 years old"

// OBJECT YANG GAGAL GATEKEEPER:
const invalid = {
  name: 'Test'
  // ❌ Missing summary()
};

printReport(invalid);
// ❌ ERROR: Property 'summary' is missing
```

**Penjelasan:**
- `Reportable` interface adalah gatekeeper
- Function `printReport` hanya terima `Reportable` items
- TypeScript enforce bahwa object harus implement interface
- Error jelas jika tidak lulus gatekeeper

### Contoh 2: Multiple Gatekeepers

```typescript
// GATEKEEPER 1:
interface Reportable {
  summary(): string;
}

// GATEKEEPER 2:
interface Loggable {
  log(): void;
}

// FUNCTION 1 (protected by Reportable):
function printSummary(item: Reportable): void {
  console.log(item.summary());
}

// FUNCTION 2 (protected by Loggable):
function logItem(item: Loggable): void {
  item.log();
}

// OBJECTS:

const car = {
  make: 'Toyota',
  summary(): string {
    return `Car: ${this.make}`;
  }
  // ❌ Missing log()
};

const logger = {
  message: 'Test',
  log(): void {
    console.log(this.message);
  }
  // ❌ Missing summary()
};

// USAGE:
printSummary(car);    // ✅ Implements Reportable
printSummary(logger); // ❌ ERROR - Missing summary()

logItem(logger);      // ✅ Implements Loggable
logItem(car);        // ❌ ERROR - Missing log()
```

**Penjelasan:**
- Bisa punya banyak gatekeepers
- Setiap function punya requirement sendiri
- Object bisa implement multiple interfaces
- Very flexible untuk berbagai use cases

### Contoh 3: Real-World - Validation Gatekeeper

```typescript
// GATEKEEPER:
interface Validatable {
  validate(): boolean;
}

// PROTECTED FUNCTION:
function processItem(item: Validatable): void {
  if (item.validate()) {
    console.log('Item is valid, processing...');
  } else {
    console.log('Item is invalid!');
  }
}

// OBJECTS:

class User implements Validatable {
  username: string;
  email: string;

  validate(): boolean {
    return this.username.length > 0 && this.email.includes('@');
  }
}

class Product implements Validatable {
  name: string;
  price: number;

  validate(): boolean {
    return this.name.length > 0 && this.price > 0;
  }
}

class Order implements Validatable {
  items: string[];

  validate(): boolean {
    return this.items.length > 0;
  }
}

// SEMUA bisa menggunakan validation logic:
const user = new User();
user.username = 'budi';
user.email = 'budi@example.com';
processItem(user);  // ✅ Valid

const product = new Product();
product.name = '';
product.price = -10;
processItem(product); // ✅ Invalid (ditolak)

const order = new Order();
order.items = ['item1', 'item2'];
processItem(order);  // ✅ Valid
```

**Penjelasan:**
- Gatekeeper `Validatable` untuk validation logic
- Satu function `processItem` handle semua types
- Setiap class implement validation sendiri
- Very reusable dan maintainable

### Contoh 4: Gatekeeper untuk API Calls

```typescript
// GATEKEEPER:
interface ApiSerializable {
  toApiFormat(): object;
}

// PROTECTED FUNCTION:
function sendToApi(item: ApiSerializable): void {
  const data = item.toApiFormat();
  console.log('Sending to API:', JSON.stringify(data));
  // Di real-world: fetch('/api', { method: 'POST', body: JSON.stringify(data) })
}

// OBJECTS:

class User implements ApiSerializable {
  name: string;
  email: string;

  toApiFormat(): object {
    return {
      type: 'user',
      attributes: {
        name: this.name,
        email: this.email
      }
    };
  }
}

class Product implements ApiSerializable {
  title: string;
  price: number;

  toApiFormat(): object {
    return {
      type: 'product',
      attributes: {
        title: this.title,
        price: this.price
      }
    };
  }
}

class Order implements ApiSerializable {
  userId: number;
  productId: number;

  toApiFormat(): object {
    return {
      type: 'order',
      attributes: {
        userId: this.userId,
        productId: this.productId
      }
    };
  }
}

// SATU function untuk semua API calls:
const user = new User();
user.name = 'Budi';
user.email = 'budi@example.com';
sendToApi(user);

const product = new Product();
product.title = 'Laptop';
product.price = 1000;
sendToApi(product);

const order = new Order();
order.userId = 1;
order.productId = 100;
sendToApi(order);
```

**Penjelasan:**
- Gatekeeper untuk API serialization
- Satu `sendToApi` function untuk semua entities
- Setiap class punya format API sendiri
- Consistent API communication pattern

### Contoh 5: Gatekeeper dengan Multiple Requirements

```typescript
// COMPLEX GATEKEEPER:
interface Processable {
  validate(): boolean;
  process(): void;
  getStatus(): string;
}

// PROTECTED FUNCTION:
function handleItem(item: Processable): void {
  if (item.validate()) {
    item.process();
    console.log(`Status: ${item.getStatus()}`);
  }
}

// OBJECT:

class DataProcessor implements Processable {
  data: string[];

  validate(): boolean {
    return this.data.length > 0;
  }

  process(): void {
    this.data = this.data.map(d => d.toUpperCase());
  }

  getStatus(): string {
    return `Processed ${this.data.length} items`;
  }
}

// USAGE:
const processor = new DataProcessor();
processor.data = ['item1', 'item2', 'item3'];

handleItem(processor);
// Output:
// "Status: Processed 3 items"

console.log(processor.data);
// ['ITEM1', 'ITEM2', 'ITEM3']
```

**Penjelasan:**
- Interface dengan multiple method requirements
- Gatekeeper enforce semua methods harus ada
- Complex workflows dengan single interface
- Very powerful untuk business logic

### Contoh 6: Extensibility dengan Gatekeeper

```typescript
// GATEKEEPER:
interface Exportable {
  export(): string;
}

// PROTECTED FUNCTION:
function exportToFile(item: Exportable, filename: string): void {
  const content = item.export();
  console.log(`Exporting to ${filename}:`);
  console.log(content);
}

// EXISTING TYPES:

class Report implements Exportable {
  title: string;
  content: string;

  export(): string {
    return `REPORT: ${this.title}\n${this.content}`;
  }
}

class UserData implements Exportable {
  username: string;
  email: string;

  export(): string {
    return `USER: ${this.username} <${this.email}>`;
  }
}

// 🎯 ADD NEW TYPE anytime:
class Configuration implements Exportable {
  settings: Record<string, any>;

  export(): string {
    return `CONFIG:\n${JSON.stringify(this.settings, null, 2)}`;
  }
}

// SEMUA bisa export:
const report = new Report();
report.title = 'Sales Report';
report.content = 'Total: $50,000';
exportToFile(report, 'report.txt');

const user = new UserData();
user.username = 'budi';
user.email = 'budi@example.com';
exportToFile(user, 'user.txt');

const config = new Configuration();
config.settings = { theme: 'dark', language: 'en' };
exportToFile(config, 'config.json');

// ✅ New types work immediately!
// ✅ No changes to exportToFile function!
// ✅ Open/Closed Principle in action!
```

**Penjelasan:**
- Gatekeeper pattern enables easy extensibility
- Add new types tanpa modify existing code
- Function terpisah dari implementations
- Very scalable architecture

---

**Ringkasan Penting:**
- ✅ **Gatekeeper Pattern:** Interface mengontrol akses ke function
- ✅ **Mechanics:** Object harus implement interface untuk menggunakan function
- ✅ **Code Reuse Strategy:** Primary strategy untuk reuse di TypeScript
- ✅ **Implementation:** Functions terima interface parameters, objects implement interfaces
- ✅ **Type Safety:** TypeScript enforce interface requirements at compile-time
- ⚠️ **Course Focus:** Seluruh course akan fokus pada pattern ini!

**Quick Reference:**
```typescript
// PATTERN:
// 1. Interface (Gatekeeper)
interface Reportable {
  summary(): string;
}

// 2. Function (Protected Resource)
function printSummary(item: Reportable): void {
  console.log(item.summary());
}

// 3. Objects (Implement Gatekeeper)
const car = {
  summary(): string { return 'Car'; }
};

// 4. Usage
printSummary(car); // ✅
```

**Key Takeaway:**
> "Interface sebagai Gatekeeper - Hanya objects yang implement interface yang boleh mengakses function. Ini adalah prime strategy untuk code reuse di TypeScript!"

**Coming Up Next:**
- Classes dengan interfaces
- Implements keyword
- Multiple interfaces
- Inheritance vs Interfaces
- Real-world architectural patterns
- Enterprise application design
