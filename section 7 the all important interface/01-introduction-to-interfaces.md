# Pengenalan Interface di TypeScript

## 1. Inti Pembahasan (TL;DR)

**Interface** adalah cara membuat **custom type** di TypeScript yang mendeskripsikan **property names dan types** untuk sebuah object. Interface adalah fondasi untuk **code reuse** yang kuat, terutama saat bekerja dengan Classes. Interface + Classes = excellent application design. Kita akan sering membahas ini karena sangat penting!

## 2. Visualisasi Konsep (Primitive Types vs Custom Interface)

### Perbandingan: Built-in Types vs Interface

| Aspect | Built-in Types (string, number, boolean) | Interface (Custom Type) |
|--------|------------------------------------------|-------------------------|
| **Apa itu?** | Tipe dasar yang sudah ada di TypeScript | Tipe custom yang kita buat sendiri |
| **Purpose** | Tipe primitive values | Tipe complex object structures |
| **Example** | `string`, `number`, `boolean` | `Car`, `User`, `Product` |
| **Usage** | Variables sederhana | Object dengan struktur spesifik |
| **Code Reuse** | Terbatas | Sangat kuat dengan classes |

### Visualisasi Interface sebagai Custom Type

```
┌─────────────────────────────────────────────────────────────────┐
│  BUILT-IN TYPES (TypeScript Default)                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  string    = "Hello"                                            │
│  number    = 42                                                  │
│  boolean   = true                                                │
│                                                                 │
│  ✅ Sudah ada di TypeScript                                      │
│  ✅ Tidak perlu definisikan                                      │
│  ❌ Terbatas untuk primitive values                              │
└─────────────────────────────────────────────────────────────────┘

⬇️  Kita butuh lebih dari primitive types!

┌─────────────────────────────────────────────────────────────────┐
│  INTERFACE (Custom Type - Kita Buat Sendiri)                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  interface Car {                                                │
│    make: string;       // Property: make, Type: string         │
│    model: string;      // Property: model, Type: string        │
│    year: number;       // Property: year, Type: number         │
│  }                                                             │
│                                                                 │
│  const myCar: Car = {                                           │
│    make: 'Toyota',                                               │
│    model: 'Camry',                                               │
│    year: 2025                                                   │
│  };                                                             │
│                                                                 │
│  ✅ Custom type untuk complex objects                           │
│  ✅ Mendefinisikan struktur object                              │
│  ✅ Code reuse yang sangat kuat                                 │
│  ✅ Fondasi untuk OOP dengan classes                            │
└─────────────────────────────────────────────────────────────────┘
```

### Visualisasi Interface + Classes = Strong Code Reuse

```
┌─────────────────────────────────────────────────────────────────┐
│  FUNDASI CODE REUSE DI TYPESCRIPT                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────────┐              ┌──────────────────┐        │
│  │   INTERFACE      │              │     CLASSES      │        │
│  │  (Blueprint)     │ +            │  (Implementation)│        │
│  │                  │   =          │                  │  =     │
│  │  Describes       │              │  Implements      │  STRONG│
│  │  "WHAT"          │              │  "HOW"           │  REUSE │
│  └──────────────────┘              └──────────────────┘        │
│           │                                │                     │
│           └────────────┬───────────────────┘                     │
│                        │                                         │
│                        ▼                                         │
│            ┌───────────────────────┐                            │
│            │  EXCELLENT APP DESIGN │                            │
│            └───────────────────────┘                            │
│                                                                 │
│  Example:                                                       │
│  ┌───────────────────────┐      ┌───────────────────────┐      │
│  │ interface Vehicle {   │      │ class Car implements  │      │
│  │   make: string;       │      │   Vehicle { ... }      │      │
│  │   year: number;       │      │                        │      │
│  │ }                     │      │ class Bike implements │      │
│  └───────────────────────┘      │   Vehicle { ... }      │      │
│                                 └───────────────────────┘      │
│                                                                 │
│  → Satu interface bisa dipakai banyak classes!                │
└─────────────────────────────────────────────────────────────────┘
```

### Visualisasi Konsep Interface

```
┌─────────────────────────────────────────────────────────────────┐
│  APA ITU INTERFACE?                                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Interface = "Kontrak" atau "Blueprint" untuk object           │
│                                                                 │
│  Mendefinisikan:                                                │
│  ✅ Property NAMES (nama properties)                            │
│  ✅ Property TYPES (tipe data setiap property)                  │
│  ✅ Object STRUCTURE (bentuk/shape object)                      │
│                                                                 │
│  TAPI TIDAK mendefinisikan:                                     │
│  ❌ Implementation (cara kerja/detail)                          │
│  ❌ Values (nilai data)                                         │
│  ❌ Logic/behavior (implementasi)                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

CONCRETE EXAMPLE:

┌─────────────────────────────────────────────────────────────────┐
│  interface Car {                                                │
│    make: string;       ← Property: make                        │
│    model: string;      ← Property: model                       │
│    year: number;       ← Property: year                        │
│  }                                                             │
│                                                                 │
│  Ini adalah TYPE DEFINITION untuk Car:                          │
│  - Setiap Car harus punya property 'make' (string)              │
│  - Setiap Car harus punya property 'model' (string)             │
│  - Setiap Car harus punya property 'year' (number)              │
│                                                                 │
│  const myCar: Car = {                                           │
│    make: 'Toyota',                                               │
│    model: 'Camry',                                               │
│    year: 2025                                                   │
│  };                                                             │
│                                                                 │
│  ✅ myCar memenuhi kontrak interface Car                        │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Apa itu Interface?

**Definisi Sederhana:**
Interface adalah cara membuat **custom type** di TypeScript yang mendeskripsikan **struktur object** - property names dan types yang harus dimiliki object tersebut.

**Analogi:**
- Interface seperti **kontrak** atau **blueprint**
- Interface mendefinisikan **APA** yang harus dimiliki object
- Interface TIDAK mendefinisikan **BAGAIMANA** object bekerja

**Contoh Sederhana:**
```typescript
// Membuat interface untuk Car
interface Car {
  make: string;    // Property: make, tipe: string
  model: string;   // Property: model, tipe: string
  year: number;    // Property: year, tipe: number
}

// Menggunakan interface Car sebagai type
const myCar: Car = {
  make: 'Toyota',
  model: 'Camry',
  year: 2025
};
```

### Interface sebagai Custom Type

**Built-in Types vs Custom Types:**

**Built-in Types (TypeScript Default):**
- `string` - untuk teks
- `number` - untuk angka
- `boolean` - untuk true/false
- Sudah ada, tidak perlu dibuat

**Custom Types (Interface):**
- `Car` - untuk object mobil
- `User` - untuk object user
- `Product` - untuk object produk
- Kita buat sendiri sesuai kebutuhan

**Kenapa Butuh Custom Types?**
```typescript
// ❌ TANPA interface - repetitif dan tidak jelas:
const car1: { make: string; model: string; year: number } = {
  make: 'Toyota',
  model: 'Camry',
  year: 2025
};

const car2: { make: string; model: string; year: number } = {
  make: 'Honda',
  model: 'Civic',
  year: 2024
};

// ✅ DENGAN interface - clean dan reusable:
interface Car {
  make: string;
  model: string;
  year: number;
}

const car1: Car = { make: 'Toyota', model: 'Camry', year: 2025 };
const car2: Car = { make: 'Honda', model: 'Civic', year: 2024 };
```

### Interface Mendeskripsikan Property Names dan Types

**Apa yang Interface Definisikan:**

1. **Property NAMES** - Nama dari properties
2. **Property TYPES** - Tipe data dari setiap property
3. **Object STRUCTURE** - Shape/bentuk object

**Contoh:**
```typescript
interface User {
  // Property Names ↓  Property Types ↓
  name: string;           // name adalah string
  age: number;            // age adalah number
  email: string;          // email adalah string
  isActive: boolean;      // isActive adalah boolean
}
```

**Structural Typing:**
```typescript
interface User {
  name: string;
  age: number;
}

// TypeScript cek STRUCTURE, bukan nama type:
const person: User = {
  name: 'Budi',
  age: 25
};
// ✅ Valid karena structure cocok dengan interface User

const invalidUser: User = {
  name: 'Ani'
  // ❌ ERROR: Property 'age' missing
};

const invalidUser2: User = {
  name: 'Citra',
  age: '30'  // ❌ ERROR: age harus number, bukan string
};
```

### Interface untuk Code Reuse

**Kenapa Interface Penting untuk Code Reuse?**

1. **Single Source of Truth:**
```typescript
interface User {
  id: number;
  name: string;
  email: string;
}

// Dipakai di banyak tempat:
function getUser(id: number): User { /* ... */ }
function createUser(user: User): void { /* ... */ }
function updateUser(user: User): void { /* ... */ }

// ✅ Satu definisi, dipakai berkali-kali
```

2. **Consistency:**
```typescript
interface Car {
  make: string;
  model: string;
  year: number;
}

// Semua car object consistent:
const car1: Car = { make: 'Toyota', model: 'Camry', year: 2025 };
const car2: Car = { make: 'Honda', model: 'Civic', year: 2024 };

// ✅ Struktur konsisten di seluruh application
```

3. **Type Safety:**
```typescript
interface Product {
  id: number;
  name: string;
  price: number;
}

function sellProduct(product: Product) {
  // TypeScript tahu product punya id, name, price
  console.log(`Selling ${product.name} for $${product.price}`);
  // ✅ Autocomplete untuk product properties
}

// Type safety terjaga:
const validProduct: Product = { id: 1, name: 'Laptop', price: 1000 };
sellProduct(validProduct); // ✅ OK

const invalidProduct = { name: 'Mouse' }; // Missing id and price
sellProduct(invalidProduct); // ❌ ERROR
```

### Interface + Classes = Excellent Application Design

**Big Picture:**
- **Interface** = Blueprint/Kontrak (WHAT)
- **Classes** = Implementation (HOW)
- **Gabungan** = Strong code reuse & excellent design

**Contoh:**
```typescript
// INTERFACE - Blueprint/Kontrak:
interface Vehicle {
  make: string;
  year: number;
  start(): void;        // Method signature
  stop(): void;         // Method signature
}

// CLASSES - Implementations:
class Car implements Vehicle {
  make: string;
  year: number;

  constructor(make: string, year: number) {
    this.make = make;
    this.year = year;
  }

  start() {
    console.log(`${this.make} car starting...`);
  }

  stop() {
    console.log(`${this.make} car stopping...`);
  }
}

class Bike implements Vehicle {
  make: string;
  year: number;

  constructor(make: string, year: number) {
    this.make = make;
    this.year = year;
  }

  start() {
    console.log(`${this.make} bike pedaling...`);
  }

  stop() {
    console.log(`${this.make} bike braking...`);
  }
}

// ✅ Satu interface, banyak implementations
// ✅ Polymorphism - treat Car & Bike sebagai Vehicle
const vehicles: Vehicle[] = [
  new Car('Toyota', 2025),
  new Bike('Schwinn', 2024)
];

vehicles.forEach(v => v.start()); // ✅ Works!
```

### Kenapa Kita Akan Sering Bahas Interface?

**Alasan:**
1. **Fundamental TypeScript:** Interface adalah core feature
2. **Code Reuse:** Kunci untuk scalable architecture
3. **OOP Foundation:** Essential untuk classes dan inheritance
4. **Real-world Applications:** Kita akan pakai terus di后半 course
5. **Design Patterns:** Banyak design patterns butuh interface

**Course Structure:**
- Sekarang: Introduction to interfaces
- Nanti: Interface + Classes deep dive
- Applications: Praktek nyata interface + classes
- Best practices: Design patterns dengan interface

## 4. Bedah Kode & Concepts

### Contoh 1: Interface Dasar - Car

```typescript
// Mendefinisikan interface Car:
interface Car {
  make: string;     // Property: make, tipe: string
  model: string;    // Property: model, tipe: string
  year: number;     // Property: year, tipe: number
}

// Menggunakan interface Car sebagai type:
const myCar: Car = {
  make: 'Toyota',
  model: 'Camry',
  year: 2025
};

// ✅ TypeScript tahu myCar punya make, model, year
console.log(myCar.make);   // 'Toyota'
console.log(myCar.model);  // 'Camry'
console.log(myCar.year);   // 2025

// Type safety:
myCar.make = 'Honda';      // ✅ OK - string
myCar.year = 2024;         // ✅ OK - number
myCar.year = '2024';       // ❌ ERROR - year harus number
```

**Penjelasan:**
- Interface mendefinisikan structure object Car
- TypeScript enforce property names dan types
- Autocomplete dan type safety aktif
- Error jika tipe tidak sesuai

### Contoh 2: Interface untuk User

```typescript
// Interface untuk User:
interface User {
  id: number;
  name: string;
  email: string;
  age: number;
  isActive: boolean;
}

// Membuat user object:
const user1: User = {
  id: 1,
  name: 'Budi',
  email: 'budi@example.com',
  age: 25,
  isActive: true
};

// Menggunakan interface di function:
function displayUser(user: User) {
  console.log(`User: ${user.name}`);
  console.log(`Email: ${user.email}`);
  console.log(`Age: ${user.age}`);
  console.log(`Active: ${user.isActive ? 'Yes' : 'No'}`);
}

displayUser(user1);
// ✅ Type safety terjama
// ✅ Autocomplete untuk user properties

// Error handling:
const invalidUser = {
  id: 2,
  name: 'Ani'
  // ❌ Missing: email, age, isActive
};
displayUser(invalidUser); // ❌ ERROR
```

**Penjelasan:**
- Interface User sebagai single source of truth
- Dipakai di multiple functions
- Consistency terjama di seluruh app
- Error jika property kurang atau salah tipe

### Contoh 3: Interface + Function Parameters

```typescript
// Interface untuk Product:
interface Product {
  id: number;
  name: string;
  price: number;
  inStock: boolean;
}

// Function menggunakan interface:
function calculateTotal(product: Product, quantity: number): number {
  return product.price * quantity;
}

function displayProduct(product: Product): void {
  console.log(`${product.name} - $${product.price}`);
  console.log(`In Stock: ${product.inStock ? 'Yes' : 'No'}`);
}

// Menggunakan:
const laptop: Product = {
  id: 1,
  name: 'Laptop',
  price: 1000,
  inStock: true
};

console.log(calculateTotal(laptop, 5)); // 5000
displayProduct(laptop);

// ✅ Type safety untuk parameters
// ✅ Autocomplete untuk product properties
// ✅ Compiler cek structure saat compile-time
```

**Penjelasan:**
- Interface membuat function parameters jelas
- TypeScript tahu persis structure product
- Autocomplete dalam function body
- Error handling saat compile-time

### Contoh 4: Structural Typing

```typescript
// Interface mendefinisikan shape:
interface Point {
  x: number;
  y: number;
}

// Object yang cocok dengan structure:
const point1: Point = { x: 10, y: 20 };     // ✅ OK
const point2: Point = { x: 5, y: 15 };      // ✅ OK

// Object dengan extra properties (masih OK):
const point3: Point = {
  x: 30,
  y: 40,
  description: 'Origin'  // Extra property
}; // ✅ Masih OK - TypeScript cek minimal properties

// Object dengan kurang properties:
const point4: Point = { x: 50 }; // ❌ ERROR - missing y

// Object dengan salah tipe:
const point5: Point = { x: 60, y: '70' }; // ❌ ERROR - y harus number

// TypeScript cek STRUCTURE, bukan nama variable:
const coordinates = { x: 100, y: 200 };
const point6: Point = coordinates; // ✅ OK - structure cocok
```

**Penjelasan:**
- TypeScript pakai structural typing
- Cek shape/structure object
- Extra properties diperbolehkan
- Missing atau wrong types = error

### Contoh 5: Interface Preview untuk Classes

```typescript
// Interface sebagai blueprint:
interface Vehicle {
  make: string;
  year: number;
  start(): void;
  stop(): void;
}

// Class mengimplementasi interface:
class Car implements Vehicle {
  make: string;
  year: number;

  constructor(make: string, year: number) {
    this.make = make;
    this.year = year;
  }

  start() {
    console.log(`${this.make} starting engine...`);
  }

  stop() {
    console.log(`${this.make} stopping engine...`);
  }
}

// Menggunakan:
const myCar = new Car('Toyota', 2025);
console.log(myCar.make);  // 'Toyota'
myCar.start();            // 'Toyota starting engine...'
myCar.stop();             // 'Toyota stopping engine...'

// ✅ Interface enforce implementation
// ✅ Type safety untuk class instances
// ✅ Polymorphism (akan dibahas detail nanti)
```

**Penjelasan:**
- Interface sebagai kontrak untuk classes
- `implements` keyword untuk implement
- Class harus fulfill interface contract
- Fondasi untuk OOP dan polymorphism

### Contoh 6: Reusable Interface di Multiple Contexts

```typescript
// Interface tunggal untuk User:
interface User {
  id: number;
  name: string;
  email: string;
}

// Dipakai di berbagai contexts:

// 1. Type annotation:
const currentUser: User = {
  id: 1,
  name: 'Budi',
  email: 'budi@example.com'
};

// 2. Function parameter:
function sendEmail(user: User, message: string) {
  console.log(`Sending to ${user.email}: ${message}`);
}

// 3. Function return type:
function createUser(name: string, email: string): User {
  return {
    id: Date.now(),
    name,
    email
  };
}

// 4. Array type:
const userList: User[] = [
  { id: 1, name: 'Budi', email: 'budi@example.com' },
  { id: 2, name: 'Ani', email: 'ani@example.com' }
];

// 5. Class property:
class UserService {
  private users: User[] = [];

  addUser(user: User) {
    this.users.push(user);
  }
}

// ✅ Satu interface, unlimited reuse
// ✅ Consistency terjaman di seluruh app
// ✅ Single source of truth
```

**Penjelasan:**
- Satu interface bisa dipakai di banyak contexts
- Consistency across entire application
- Changes di satu place = efek ke semua
- Powerful abstraction mechanism

---

**Ringkasan Penting:**
- ✅ **Interface = Custom Type** untuk object structures
- ✅ **Mendefinisikan:** Property names + types + structure
- ✅ **Code Reuse:** Single source of truth untuk object types
- ✅ **Interface + Classes:** Fondasi excellent application design
- ✅ **Type Safety:** Compiler enforce structure at compile-time
- ⚠️ **Will Be Discussed A LOT:** Fundamental untuk后半 course

**Quick Reference:**
```typescript
// BASIC SYNTAX:
interface InterfaceName {
  propertyName: propertyType;
  methodName(): returnType;
}

// EXAMPLE:
interface Car {
  make: string;
  model: string;
  year: number;
}

const myCar: Car = {
  make: 'Toyota',
  model: 'Camry',
  year: 2025
};
```

**Coming Up Next:**
- Interface syntax lebih detail
- Optional properties
- Readonly properties
- Interface methods
- Interface vs Type aliases
- Interface + Classes deep dive
- Real-world applications
