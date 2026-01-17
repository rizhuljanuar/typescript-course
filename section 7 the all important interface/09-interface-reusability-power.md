# Power of Interface Reusability - Satu Interface untuk Banyak Objects

## 1. Inti Pembahasan (TL;DR)

**Keajaiban Interface:** Satu interface `Reportable` bisa dipakai untuk **objects yang SANGAT berbeda** (Vehicle, Drink, dll) selama mereka punya method yang sama (`summary()`). Ini membuat **functions menjadi reusable** - satu function `printSummary()` bisa handle berbagai tipe objects. Interface encourage **generic code** yang lebih fleksibel dan maintainable.

## 2. Visualisasi Konsep (Polimorfisme dengan Interface)

### Visualisasi: Berbeda Objects, Satu Interface

```
┌─────────────────────────────────────────────────────────────────┐
│  POLIMORFISME: Berbeda Objects, Satu Interface                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  interface Reportable {                                         │
│    summary(): string;                                           │
│  }                                                              │
│                        ↓                                        │
│         ┌────────────────────────────────┐                     │
│         │   Semua objects dengan         │                     │
│         │   summary(): string            │                     │
│         └────────────────────────────────┘                     │
│                      │          │                              │
│          ┌───────────┘          └───────────┐                  │
│          │                                  │                  │
│          ▼                                  ▼                  │
│  ┌──────────────┐                  ┌──────────────┐           │
│  │   Vehicle    │                  │    Drink     │           │
│  │   (Civic)    │                  │  (Soda)      │           │
│  ├──────────────┤                  ├──────────────┤           │
│  │ name: string │                  │ color: string│           │
│  │ year: number │                  │ carbonated:  │           │
│  │ broken: bool │                  │   boolean    │           │
│  │ summary()    │ ←────────────→   │ sugar: number│           │
│  │              │     SAME         │ summary()    │           │
│  │              │     INTERFACE    │              │           │
│  └──────────────┘                  └──────────────┘           │
│          │                                  │                  │
│          └───────────┬──────────────────────┘                  │
│                      │                                         │
│                      ▼                                         │
│         ┌────────────────────────┐                            │
│         │  printSummary()        │                            │
│         │  (Reusable Function)   │                            │
│         └────────────────────────┘                            │
│                                                                 │
│  ✅ SATU interface untuk objects yang BERBEDA                  │
│  ✅ SATU function untuk handle SEMUA tipe objects              │
└─────────────────────────────────────────────────────────────────┘
```

### Visualisasi: Structure Matching

```
┌─────────────────────────────────────────────────────────────────┐
│  TYPESCRIPT STRUCTURAL CHECKING                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  interface Reportable {                                         │
│    summary(): string;  ← SATU-SATUNYA requirement!              │
│  }                                                              │
│                                                                 │
│  OBJECT 1: oldCivic                                             │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  name: 'Civic'          ← Extra property ✅              │   │
│  │  year: 2000             ← Extra property ✅              │   │
│  │  broken: true          ← Extra property ✅              │   │
│  │  summary(): string {   ← REQUIRED by interface ✅       │   │
│  │    return `Name: ${this.name}`;                            │   │
│  │  }                                                        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  OBJECT 2: drink                                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  color: 'brown'        ← Extra property ✅              │   │
│  │  carbonated: true      ← Extra property ✅              │   │
│  │  sugar: 40             ← Extra property ✅              │   │
│  │  summary(): string {   ← REQUIRED by interface ✅       │   │
│  │    return `Has ${this.sugar}g sugar`;                     │   │
│  │  }                                                        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  TypeScript Check:                                             │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  oldCivic vs Reportable:                                 │   │
│  │    ✅ Punya summary()? YA                               │   │
│  │    ✅ Return string? YA                                 │   │
│  │    ✅ Extra properties? TIDAK MASALAH                    │   │
│  │    RESULT: MATCHES Reportable interface ✅              │   │
│  ├─────────────────────────────────────────────────────────┤   │
│  │  drink vs Reportable:                                    │   │
│  │    ✅ Punya summary()? YA                               │   │
│  │    ✅ Return string? YA                                 │   │
│  │    ✅ Extra properties? TIDAK MASALAH                    │   │
│  │    RESULT: MATCHES Reportable interface ✅              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  KEDUA objects bisa dipakai dengan printSummary()!            │
└─────────────────────────────────────────────────────────────────┘
```

### Visualisasi: Code Reusability

```
┌─────────────────────────────────────────────────────────────────┐
│  CODE REUSABILITY: Satu Function, Banyak Types                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  // SATU interface definition:                                  │
│  interface Reportable {                                         │
│    summary(): string;                                           │
│  }                                                              │
│                                                                 │
│  // SATU function definition:                                   │
│  function printSummary(item: Reportable): void {                │
│    console.log(item.summary());                                 │
│  }                                                              │
│                                                                 │
│  // BANYAK different objects:                                   │
│                                                                 │
│  const civic = {                                                │
│    name: 'Civic',                                               │
│    summary(): string { return `Car: ${this.name}`; }           │
│  };                                                            │
│                                                                 │
│  const drink = {                                                │
│    color: 'brown',                                              │
│    summary(): string { return `Drink: ${this.color}`; }        │
│  };                                                            │
│                                                                 │
│  const user = {                                                │
│    username: 'budi',                                            │
│    summary(): string { return `User: ${this.username}`; }      │
│  };                                                            │
│                                                                 │
│  // SATU function untuk SEMUA objects:                          │
│  printSummary(civic);   // ✅ Works!                            │
│  printSummary(drink);   // ✅ Works!                            │
│  printSummary(user);   // ✅ Works!                            │
│                                                                 │
│  Benefits:                                                      │
│  ✅ Write once, use everywhere                                  │
│  ✅ Consistent behavior across types                             │
│  ✅ Easy to maintain                                            │
│  ✅ Easy to extend (add new types anytime)                      │
└─────────────────────────────────────────────────────────────────┘
```

### Visualisasi: Generic vs Specific Naming

```
┌─────────────────────────────────────────────────────────────────┐
│  NAMING: Specific vs Generic                                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ❌ SPECIFIC (Bad Practice):                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  interface Vehicle {                                    │   │
│  │    summary(): string;                                   │   │
│  │  }                                                      │   │
│  │                                                          │   │
│  │  function printVehicle(vehicle: Vehicle): void {        │   │
│  │    console.log(vehicle.summary());                      │   │
│  │  }                                                      │   │
│  │                                                          │   │
│  │  printVehicle(civic);   // ✅ Makes sense               │   │
│  │  printVehicle(drink);   // ❌ WEIRD! Drink bukan Vehicle │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ✅ GENERIC (Good Practice):                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  interface Reportable {                                  │   │
│  │    summary(): string;                                   │   │
│  │  }                                                      │   │
│  │                                                          │   │
│  │  function printSummary(item: Reportable): void {        │   │
│  │    console.log(item.summary());                         │   │
│  │  }                                                      │   │
│  │                                                          │   │
│  │  printSummary(civic);   // ✅ Makes sense               │   │
│  │  printSummary(drink);   // ✅ Makes sense               │   │
│  │  printSummary(user);   // ✅ Makes sense                │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Pilih nama generic untuk reusable code!                       │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Step 1: Membuat Object Kedua (Drink)

**Object Pertama: Old Civic**
```typescript
const oldCivic = {
  name: 'Civic',
  year: new Date(),
  broken: true,
  summary(): string {
    return `Name: ${this.name}`;
  }
};
```

**Object Kedua: Drink**
```typescript
const drink = {
  color: 'brown',
  carbonated: true,
  sugar: 40,
  summary(): string {
    return `Has ${this.sugar} grams of sugar`;
  }
};
```

**Penjelasan:**
- Dua objects yang SANGAT berbeda
- `oldCivic` merepresentasikan vehicle
- `drink` merepresentasikan beverage
- Domain completely different
- TAPI keduanya punya `summary()` method!

### Step 2: Common Interface - Reportable

**Interface yang Sama:**
```typescript
interface Reportable {
  summary(): string;
}
```

**Kedua Objects adalah Reportable:**
```typescript
// oldCivic adalah Reportable karena:
// - Punya summary() method ✅
// - Return string ✅

// drink adalah Reportable karena:
// - Punya summary() method ✅
// - Return string ✅
```

**Key Insight:**
- Vehicle dan Drink adalah objects berbeda
- Tapi keduanya implement `summary()` method
- Maka keduanya adalah `Reportable`
- TypeScript treat mereka sebagai same type!

### Step 3: Satu Function untuk Keduanya

**Reusable Function:**
```typescript
function printSummary(item: Reportable): void {
  console.log(item.summary());
}
```

**Menggunakan dengan Berbagai Objects:**
```typescript
printSummary(oldCivic);
// Output: "Name: Civic"

printSummary(drink);
// Output: "Has 40 grams of sugar"
```

**Yang Terjadi:**
- Satu function handle dua objects berbeda
- TypeScript cek: both adalah `Reportable`
- Type safety maintained
- Code jadi sangat reusable!

### Step 4: Mengapa Generic Nama Penting

**SEBELUM: Specific (Bad)**
```typescript
interface Vehicle {
  summary(): string;
}

function printVehicle(vehicle: Vehicle): void {
  console.log(vehicle.summary());
}

printVehicle(oldCivic);  // ✅ Makes sense
printVehicle(drink);     // ❌ WEIRD! "printVehicle" with "drink"?
```

**SESUDAH: Generic (Good)**
```typescript
interface Reportable {
  summary(): string;
}

function printSummary(item: Reportable): void {
  console.log(item.summary());
}

printSummary(oldCivic);  // ✅ Makes sense
printSummary(drink);     // ✅ Makes sense!
```

**Penjelasan:**
- Generic name memungkinkan penggunaan yang luas
- `printSummary` cocok untuk ANY reportable item
- `printVehicle` hanya masuk akal untuk vehicles
- Generic naming = reusable code!

### Step 5: Power of Generic Interfaces

**Satu Interface, Unlimited Types:**

```typescript
interface Reportable {
  summary(): string;
}

function printSummary(item: Reportable): void {
  console.log(item.summary());
}

// Bisa handle BANYAK types:

// 1. Vehicle:
const car = {
  make: 'Toyota',
  summary(): string {
    return `Car: ${this.make}`;
  }
};

// 2. Drink:
const soda = {
  flavor: 'Cola',
  summary(): string {
    return `Soda: ${this.flavor}`;
  }
};

// 3. User:
const person = {
  name: 'Budi',
  summary(): string {
    return `Person: ${this.name}`;
  }
};

// 4. Product:
const item = {
  title: 'Laptop',
  summary(): string {
    return `Product: ${this.title}`;
  }
};

// Semua bisa dipakai dengan satu function:
printSummary(car);     // ✅ "Car: Toyota"
printSummary(soda);    // ✅ "Soda: Cola"
printSummary(person);  // ✅ "Person: Budi"
printSummary(item);    // ✅ "Product: Laptop"
```

**Benefits:**
- **Reusability:** Write once, use everywhere
- **Consistency:** Same behavior across types
- **Maintainability:** Change in one place
- **Extensibility:** Add new types anytime
- **Type Safety:** Compiler enforce interface

### Step 6: Interface Encourage Generic Code

**Kenapa Interface Encourage Reusability?**

1. **Focus on Behavior, Not Entity:**
   - Interface describe WHAT something can DO
   - Bukan WHAT something IS
   - `Reportable` = can generate report
   - Bukan `Vehicle` = is a car

2. **Decoupling:**
   - Function tidak terikat ke specific type
   - `printSummary` tidak peduli Vehicle vs Drink
   - Hanya peduli: punya `summary()` method

3. **Flexibility:**
   - Mudah add new types
   - Tidak perlu modify function
   - Open for extension, closed for modification

## 4. Bedah Kode & Examples

### Contoh 1: Dua Berbeda Objects, Satu Interface

```typescript
interface Reportable {
  summary(): string;
}

// Object 1: Vehicle
const oldCivic = {
  name: 'Civic',
  year: 2000,
  broken: true,
  summary(): string {
    return `Vehicle: ${this.name} (${this.year})`;
  }
};

// Object 2: Drink
const drink = {
  color: 'brown',
  carbonated: true,
  sugar: 40,
  summary(): string {
    return `Drink: ${this.color}, ${this.sugar}g sugar`;
  }
};

// Satu function untuk keduanya:
function printSummary(item: Reportable): void {
  console.log(item.summary());
}

printSummary(oldCivic);
// Output: "Vehicle: Civic (2000)"

printSummary(drink);
// Output: "Drink: brown, 40g sugar"

// ✅ Satu function, dua objects berbeda!
// ✅ Type safety maintained
// ✅ Code sangat reusable
```

**Penjelasan:**
- Dua objects dengan domain berbeda
- Keduanya implement `summary()` method
- TypeScript treat keduanya sebagai `Reportable`
- Satu function handle keduanya dengan perfect

### Contoh 2: Lebih Banyak Types dengan Satu Interface

```typescript
interface Reportable {
  summary(): string;
}

function printReport(item: Reportable): void {
  console.log('=== REPORT ===');
  console.log(item.summary());
  console.log('==============');
}

// 1. Vehicle:
const car = {
  make: 'Toyota',
  model: 'Camry',
  summary(): string {
    return `${this.make} ${this.model}`;
  }
};

// 2. User:
const user = {
  username: 'budi',
  email: 'budi@example.com',
  summary(): string {
    return `User: ${this.username} (${this.email})`;
  }
};

// 3. Product:
const product = {
  name: 'Laptop',
  price: 1000,
  summary(): string {
    return `$${this.price} - ${this.name}`;
  }
};

// 4. Order:
const order = {
  id: 123,
  total: 500,
  summary(): string {
    return `Order #${this.id}: $${this.total}`;
  }
};

// Satu function untuk SEMUA:
printReport(car);     // ✅
printReport(user);    // ✅
printReport(product); // ✅
printReport(order);   // ✅
```

**Penjelasan:**
- Satu interface untuk 4 different types
- Satu function handle semua types
- Type safety untuk setiap type
- Mudah add new types tanpa modify function

### Contoh 3: Generic vs Specific Interface Comparison

**❌ BAD: Specific Interface**

```typescript
interface Vehicle {
  summary(): string;
}

function printVehicle(vehicle: Vehicle): void {
  console.log(vehicle.summary());
}

const civic = {
  name: 'Civic',
  summary(): string { return `Car: ${this.name}`; }
};

const drink = {
  color: 'brown',
  summary(): string { return `Drink: ${this.color}`; }
};

printVehicle(civic);  // ✅ Works
printVehicle(drink);  // ❌ Works tapi WEIRD! "printVehicle(drink)"?

// Problem:
// - Function name specific ke vehicle
// - Tidak masuk akal untuk non-vehicle objects
// - Code tidak reusable untuk domain lain
```

**✅ GOOD: Generic Interface**

```typescript
interface Reportable {
  summary(): string;
}

function printSummary(item: Reportable): void {
  console.log(item.summary());
}

const civic = {
  name: 'Civic',
  summary(): string { return `Car: ${this.name}`; }
};

const drink = {
  color: 'brown',
  summary(): string { return `Drink: ${this.color}`; }
};

printSummary(civic);  // ✅ Makes sense
printSummary(drink);  // ✅ Makes sense!

// Benefits:
// - Function name generic
// - Masuk akal untuk ANY reportable item
// - Code sangat reusable
```

**Penjelasan:**
- Generic naming memungkinkan reusability
- Function masuk akal untuk berbagai domains
- Code lebih maintainable dan flexible
- Follow good OOP principles

### Contoh 4: Template Strings dalam Summary Methods

```typescript
interface Reportable {
  summary(): string;
}

// Vehicle dengan template string:
const car = {
  make: 'Toyota',
  model: 'Camry',
  year: 2025,
  summary(): string {
    return `${this.make} ${this.model} (${this.year})`;
    //        ↑ interpolation
  }
};

// Drink dengan template string:
const soda = {
  flavor: 'Cola',
  sugar: 40,
  carbonated: true,
  summary(): string {
    return `${this.flavor} - ${this.sugar}g sugar ${this.carbonated ? '(carbonated)' : ''}`;
    //        ↑           ↑                    ↑ conditional
  }
};

// User dengan template string:
const person = {
  name: 'Budi',
  age: 25,
  city: 'Jakarta',
  summary(): string {
    return `Name: ${this.name}, Age: ${this.age}, City: ${this.city}`;
  }
};

function printSummary(item: Reportable): void {
  console.log(item.summary());
}

printSummary(car);    // "Toyota Camry (2025)"
printSummary(soda);   // "Cola - 40g sugar (carbonated)"
printSummary(person); // "Name: Budi, Age: 25, City: Jakarta"
```

**Penjelasan:**
- Template strings untuk clean string formatting
- Setiap object punya format sendiri
- Satu interface, berbagai implementations
- Very flexible dan expressive

### Contoh 5: Real-World - Reporting System

```typescript
// Generic interface untuk reporting:
interface Reportable {
  generateReport(): string;
}

// Generic reporting function:
function sendReport(item: Reportable): void {
  const report = item.generateReport();
  console.log('SENDING REPORT:');
  console.log(report);
  console.log('END OF REPORT\n');
}

// Berbagai entities:

class SalesReport implements Reportable {
  total: number;
  period: string;

  generateReport(): string {
    return `Sales Report for ${this.period}: $${this.total}`;
  }
}

class UserActivity implements Reportable {
  username: string;
  loginCount: number;
  lastLogin: Date;

  generateReport(): string {
    return `User: ${this.username}\nLogins: ${this.loginCount}\nLast: ${this.lastLogin.toDateString()}`;
  }
}

class SystemHealth implements Reportable {
  uptime: number;
  errors: number;
  cpuUsage: number;

  generateReport(): string {
    return `System Health:\nUptime: ${this.uptime}h\nErrors: ${this.errors}\nCPU: ${this.cpuUsage}%`;
  }
}

// Satu function untuk semua report types:
const sales = new SalesReport();
sales.total = 50000;
sales.period = 'January';

const user = new UserActivity();
user.username = 'budi';
user.loginCount = 150;
user.lastLogin = new Date();

const system = new SystemHealth();
system.uptime = 720;
system.errors = 3;
system.cpuUsage = 45;

sendReport(sales);   // ✅
sendReport(user);    // ✅
sendReport(system);  // ✅

// Benefits:
// - Satu interface untuk semua report types
// - Satu function untuk generate/send reports
// - Mudah add new report types
// - Very maintainable
```

**Penjelasan:**
- Real-world scenario di enterprise applications
- Generic `Reportable` interface
- Satu `sendReport` function
- Bisa handle unlimited report types
- Scalable architecture!

### Contoh 6: Extensibility - Adding New Types

```typescript
interface Reportable {
  summary(): string;
}

function printSummary(item: Reportable): void {
  console.log(item.summary());
}

// Existing types:
const car = {
  make: 'Toyota',
  summary(): string { return `Car: ${this.make}`; }
};

const user = {
  name: 'Budi',
  summary(): string { return `User: ${this.name}`; }
};

// ✅ Works with existing types:
printSummary(car);
printSummary(user);

// 🎯 ADD NEW TYPE anytime:
const book = {
  title: 'TypeScript Guide',
  author: 'John Doe',
  summary(): string {
    return `"${this.title}" by ${this.author}`;
  }
};

// ✅ Works IMMEDIATELY without any changes!
printSummary(book);

// 🎯 ADD ANOTHER TYPE:
const task = {
  title: 'Fix bug',
  priority: 'High',
  summary(): string {
    return `Task: ${this.title} [${this.priority}]`;
  }
};

// ✅ Also works immediately!
printSummary(task);

// Key Point:
// Tidak perlu modify interface atau function!
// Cukup buat object baru dengan summary() method!
// Open/Closed Principle terpenuhi!
```

**Penjelasan:**
- Interface memungkinkan easy extensibility
- Add new types tanpa modify existing code
- Open for extension, closed for modification
- SOLID principles in action!

---

**Ringkasan Penting:**
- ✅ **Satu Interface, Banyak Objects:** `Reportable` bisa dipakai untuk Vehicle, Drink, User, dll
- ✅ **Structural Typing:** TypeScript cek structure, bukan nama type
- ✅ **Reusable Functions:** Satu function handle berbagai types
- ✅ **Generic Naming:** Pakai nama generic (`Reportable`) bukan specific (`Vehicle`)
- ✅ **Encourage Generic Code:** Interface bikin kita tulis code yang lebih flexible
- ✅ **Open/Closed Principle:** Mudah add new types tanpa modify existing code

**Quick Reference:**
```typescript
// INTERFACE:
interface Reportable {
  summary(): string;
}

// FUNCTION:
function printSummary(item: Reportable): void {
  console.log(item.summary());
}

// OBJECTS (berbagai types):
const car = {
  make: 'Toyota',
  summary(): string { return `Car: ${this.make}`; }
};

const drink = {
  flavor: 'Cola',
  summary(): string { return `Drink: ${this.flavor}`; }
};

// USAGE:
printSummary(car);    // ✅
printSummary(drink);  // ✅
```

**Coming Up Next:**
- Classes dengan interfaces
- Polymorphism
- Strategy pattern
- Dependency injection
- Real-world architectural patterns
- Enterprise application design
