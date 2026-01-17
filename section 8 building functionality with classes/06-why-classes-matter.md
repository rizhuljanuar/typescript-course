# Kenapa Classes Penting dan Di Mana Menggunakannya

## 1. Inti Pembahasan (TL;DR)
**Classes** adalah salah satu **primary tool** (alat utama) di TypeScript bersama dengan **interfaces**. Hampir semua yang akan kita lakukan di kursus ini akan berkisar pada penggunaan classes. Dalam aplikasi TypeScript yang typical, kita akan menggunakan classes sangat heavily, dan setiap file akan berisi satu class. Classes yang berbeda akan bekerja sama melalui interfaces untuk mencapai **code reuse** (penggunaan ulang kode).

---

## 2. Visualisasi Konsep (Classes & Interfaces dalam Aplikasi)

### Diagram Struktur Aplikasi TypeScript

```
┌─────────────────────────────────────────────────────────────────────────┐
│              STRUKTUR APLIKASI TYPESCRIPT YANG TYPICAL                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────┐         ┌─────────────────┐                       │
│  │   File 1.ts     │         │   File 2.ts     │                       │
│  │                 │         │                 │                       │
│  │  class User     │         │  class Product  │                       │
│  │  - name         │         │  - title        │                       │
│  │  - email        │         │  - price        │                       │
│  │  + login()      │         │  + getDetails() │                       │
│  │  + logout()     │         │                 │                       │
│  └────────┬────────┘         └────────┬────────┘                       │
│           │                           │                               │
│           │ implements                │ implements                    │
│           │                           │                               │
│           ▼                           ▼                               │
│  ┌─────────────────┐         ┌─────────────────┐                       │
│  │  Interface      │         │  Interface      │                       │
│  │  IUser          │         │  IProduct       │                       │
│  └─────────────────┘         └─────────────────┘                       │
│                                                                         │
│           │                           │                               │
│           └───────────┬───────────────┘                               │
│                       ▼                                               │
│           ┌─────────────────────────┐                                 │
│           │  Classes & Interfaces   │                                 │
│           │  Bekerja SAMA           │                                 │
│           │  untuk Code Reuse       │                                 │
│           └─────────────────────────┘                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Tabel Perbandingan Tools di TypeScript

| Tool | Fungsi | Peran dalam Aplikasi | Penggunaan di Kursus |
|------|--------|----------------------|---------------------|
| **Classes** | Blueprint untuk membuat objek dengan data & fungsi | **Primary Tool** - Logic utama aplikasi | ⭐⭐⭐ Sangat Heavy |
| **Interfaces** | Kontrak bentuk data | Connect classes & code reuse | ⭐⭐⭐ Sangat Heavy |
| **Types** | Definisi bentuk data | Support classes/interfaces | ⭐⭐ Sering |

### Tabel Pola Organisasi File

| Aturan | Deskripsi | Contoh |
|--------|-----------|--------|
| **1 File = 1 Class** | Setiap file berisi satu class | `User.ts` → `class User` |
| **Class + Interface** | Class mengimplement interface | `class User implements IUser` |
| **Classes Bekerja Sama** | Multiple classes berinteraksi via interface | `User` dan `Product` via interface |

---

## 3. Penjelasan Detail (Step-by-Step)

### Hubungan Classes & Interfaces
- **Classes** dan **Interfaces** adalah **2 primary tool** di TypeScript
- Keduanya selalu digunakan bersamaan
- Mirip dengan yang sudah kita pelajari sebelumnya tentang interfaces

### Peran Classes dalam Aplikasi
- **Primary tool** untuk logic aplikasi
- Hampir semua yang kita lakukan di kursus ini akan menggunakan classes
- Classes menggabungkan:
  - **Data** (fields/properties)
  - **Fungsi** (methods)
  - **Behavior** (aksi yang bisa dilakukan)

### Pola Organisasi File
Dalam aplikasi TypeScript yang **typical**:
1. **Setiap file** = **satu class**
2. Multiple classes bekerja sama melalui **interfaces**
3. Interfaces memungkinkan **code reuse** di antara classes

### Code Reuse dengan Interfaces
- Classes yang berbeda bisa menggunakan **interface yang sama**
- Ini memungkinkan **polymorphism** dan **code reuse**
- Contoh: `User` dan `Admin` keduanya bisa mengimplement `IUser` interface

### Kenapa Kita Peduli dengan Classes?
1. **Organisasi Code** - Classes membantu mengorganisir code dengan rapi
2. **Reusability** - Classes & interfaces memungkinkan code reuse
3. **Type Safety** - Classes + TypeScript = compile-time checking
4. **OOP** - Object-Oriented Programming principles

---

## 4. Bedah Kode & Example

### Contoh 1: Struktur File yang Typical

```
project/
├── models/
│   ├── User.ts          // File 1: 1 class
│   ├── Product.ts       // File 2: 1 class
│   └── Order.ts         // File 3: 1 class
├── interfaces/
│   ├── IUser.ts         // Interface untuk User
│   ├── IProduct.ts      // Interface untuk Product
│   └── IOrder.ts        // Interface untuk Order
└── app.ts               // Main application
```

**Penjelasan:**
- Setiap file di `models/` berisi **satu class**
- Interfaces di `interfaces/` mendefinisikan bentuk data
- Classes mengimplement interfaces yang sesuai

### Contoh 2: Class + Interface

```typescript
// File: interfaces/IUser.ts
interface IUser {
  name: string;
  email: string;
  login(): void;
  logout(): void;
}

// File: models/User.ts
class User implements IUser {
  name: string;
  email: string;

  constructor(name: string, email: string) {
    this.name = name;
    this.email = email;
  }

  login(): void {
    console.log(`${this.name} logged in`);
  }

  logout(): void {
    console.log(`${this.name} logged out`);
  }
}

// File: models/Admin.ts (menggunakan interface yang sama)
class Admin implements IUser {
  name: string;
  email: string;
  permissions: string[];

  constructor(name: string, email: string, permissions: string[]) {
    this.name = name;
    this.email = email;
    this.permissions = permissions;
  }

  login(): void {
    console.log(`Admin ${this.name} logged in with elevated privileges`);
  }

  logout(): void {
    console.log(`Admin ${this.name} logged out`);
  }

  // Method tambahan khusus Admin
  manageUsers(): void {
    console.log(`${this.name} is managing users`);
  }
}
```

**Penjelasan:**
- `User` dan `Admin` keduanya mengimplement `IUser` interface
- Keduanya harus punya `name`, `email`, `login()`, `logout()`
- `Admin` punya additional features (`permissions`, `manageUsers()`)
- **Code reuse** melalui interface yang sama

### Contoh 3: Classes Bekerja Sama

```typescript
// File: interfaces/IOrder.ts
interface IOrder {
  id: number;
  total: number;
  calculateTotal(): number;
}

// File: models/Order.ts
class Order implements IOrder {
  id: number;
  items: Product[];  // Menggunakan class Product
  total: number = 0;

  constructor(id: number, items: Product[]) {
    this.id = id;
    this.items = items;
  }

  calculateTotal(): number {
    this.total = this.items.reduce((sum, item) => sum + item.price, 0);
    return this.total;
  }
}

// File: models/Product.ts
class Product {
  id: number;
  name: string;
  price: number;

  constructor(id: number, name: string, price: number) {
    this.id = id;
    this.name = name;
    this.price = price;
  }
}

// File: app.ts
const product1 = new Product(1, "Laptop", 1000);
const product2 = new Product(2, "Mouse", 50);
const order = new Order(1, [product1, product2]);

console.log(order.calculateTotal()); // Output: 1050
```

**Penjelasan:**
- `Order` class menggunakan `Product` class
- Classes bekerja sama untuk mencapai tujuan aplikasi
- Interfaces memastikan consistency antar classes

### Contoh 4: Code Reuse Pattern

```typescript
// Interface dasar
interface IEntity {
  id: number;
  save(): void;
  delete(): void;
}

// Base class dengan common logic
abstract class BaseEntity implements IEntity {
  id: number;

  constructor(id: number) {
    this.id = id;
  }

  abstract save(): void;
  abstract delete(): void;

  // Common method yang bisa direuse
  getLogInfo(): string {
    return `Entity ID: ${this.id}`;
  }
}

// Class spesifik yang extend base class
class User extends BaseEntity {
  name: string;

  constructor(id: number, name: string) {
    super(id);
    this.name = name;
  }

  save(): void {
    console.log(`Saving user ${this.name}`);
  }

  delete(): void {
    console.log(`Deleting user ${this.name}`);
  }
}

class Product extends BaseEntity {
  title: string;
  price: number;

  constructor(id: number, title: string, price: number) {
    super(id);
    this.title = title;
    this.price = price;
  }

  save(): void {
    console.log(`Saving product ${this.title}`);
  }

  delete(): void {
    console.log(`Deleting product ${this.title}`);
  }
}

// Code reuse: getLogInfo() tersedia untuk keduanya
const user = new User(1, "John");
const product = new Product(1, "Laptop", 1000);

console.log(user.getLogInfo());     // Output: "Entity ID: 1"
console.log(product.getLogInfo());  // Output: "Entity ID: 1"
```

**Penjelasan:**
- **Inheritance**: `User` dan `Product` extend `BaseEntity`
- **Code reuse**: `getLogInfo()` method tersedia untuk keduanya
- **Interface**: `IEntity` memastikan semua classes punya method yang sama
- **Abstract class**: `BaseEntity` tidak bisa diinstansiasi langsung

---

## Catatan Penting

📌 **Primary Tools di TypeScript:**
1. **Classes** - Blueprint objek dengan data & fungsi
2. **Interfaces** - Kontrak bentuk data
3. Keduanya digunakan bersamaan untuk aplikasi yang maintainable

🎯 **Pola Aplikasi TypeScript:**
- Setiap file = satu class
- Classes bekerja sama melalui interfaces
- Interfaces memungkinkan code reuse

💡 **Kenapa Classes Penting:**
- Organisasi code yang rapi
- Code reuse melalui inheritance & interfaces
- Type safety dengan TypeScript
- Object-Oriented Programming principles

🚀 **Apa yang Akan Datang:**
- Section berikutnya: **Aplikasi pertama!**
- Fokus pada penggunaan classes dalam aplikasi nyata
- Code reuse dengan interfaces
- Contoh praktis yang jelas

🎓 **Tujuan Kursus:**
- Memahami bagaimana classes digunakan dalam aplikasi
- Melihat contoh nyata code reuse dengan interfaces
- Praktek langsung dengan aplikasi yang berfungsi

🔜 **Topik Berikutnya:**
Membangun aplikasi pertama dengan classes dan interfaces!
