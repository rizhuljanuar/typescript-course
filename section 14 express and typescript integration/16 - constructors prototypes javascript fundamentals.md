# Constructors dan Prototypes - JavaScript Fundamentals untuk Decorators

## 1. Inti Pembahasan (TL;DR)

Video ini menjelaskan **fundamental JavaScript** yang wajib dipahami sebelum belajar decorators: **Constructors** dan **Prototypes**. ES6/TypeScript classes sebenarnya adalah **syntactic sugar** di atas JavaScript's prototype inheritance system. Ketika kita menulis class, di belakang layar JavaScript menggunakan **prototype chain** untuk inheritance. Memahami ini krusial karena decorators bekerja dengan memanipulasi prototypes. Fitur unik: Prototypes bisa dimodifikasi **setelah** object dibuat, yang akan mengubah semua instance - ini penting untuk decorators!

## 2. Visualisasi Konsep (Type System)

### Diagram: Class vs Prototype (Behind the Scenes)

```
┌─────────────────────────────────────────────────────────────────┐
│              TYPESCRIPT CLASS (SOURCE CODE)                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  class Boat {                                                  │
│      color: string = 'red';                                    │
│                                                                 │
│      pilot(): void {                                           │
│          console.log('swish');                                 │
│      }                                                         │
│  }                                                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
                            ↓ Compiles to
┌─────────────────────────────────────────────────────────────────┐
│           JAVASCRIPT PROTOTYPE SYSTEM (ACTUAL CODE)            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  function Boat() {              ← Constructor Function          │
│      this.color = 'red';        ← Instance properties          │
│  }                                                             │
│                                                                 │
│  Boat.prototype.pilot = function() {  ← Methods on prototype  │
│      console.log('swish');                                    │
│  };                                                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Diagram: Prototype Chain Lookup

```
┌──────────────────────────────────────────────────────────────┐
│                  PROTOTYPE CHAIN LOOKUP                      │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  myBoat = new Boat()                                         │
│                                                              │
│  ┌─────────────────────────────────────┐                    │
│  │  myBoat Instance                    │                    │
│  │  ┌─────────────────────────────┐    │                    │
│  │  │ color: "red"                 │    │ ← Direct property │
│  │  └─────────────────────────────┘    │                    │
│  │                                      │                    │
│  │  __proto__ → Boat.prototype          │ ← Hidden link      │
│  └─────────────────────────────────────┘                    │
│                    ↓                                          │
│  ┌─────────────────────────────────────┐                    │
│  │  Boat.prototype                     │                    │
│  │  ┌─────────────────────────────┐    │                    │
│  │  │ pilot() function             │    │ ← Method found!    │
│  │  └─────────────────────────────┘    │                    │
│  │                                      │                    │
│  │  __proto__ → Object.prototype        │                    │
│  └─────────────────────────────────────┘                    │
│                    ↓                                          │
│  ┌─────────────────────────────────────┐                    │
│  │  Object.prototype                   │                    │
│  │  ┌─────────────────────────────┐    │                    │
│  │  │ toString(), valueOf(), etc   │    │                    │
│  │  └─────────────────────────────┘    │                    │
│  │                                      │                    │
│  │  __proto__ → null                    │                    │
│  └─────────────────────────────────────┘                    │
│                                                              │
│  FLOW: myBoat.pilot()                                        │
│  1. Cari di myBoat → Tidak ada                               │
│  2. Cari di Boat.prototype → Ada! Eksekusi                   │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### Visualisasi `__proto__` vs `prototype`

```
┌─────────────────────────────────────────────────────────────────┐
│           __proto__ vs prototype - CONFUSION CLEARED           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  FUNCTION OBJECT (Boat constructor)                            │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │  function Boat() { ... }                                │  │
│  │                                                         │  │
│  │  Boat.prototype → { pilot: function }  ← Methods here  │  │
│  │  ↑                                                     │  │
│  │  │ (function has "prototype" property)                 │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                                 │
│  INSTANCE OBJECT (myBoat)                                      │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │  myBoat = new Boat()                                    │  │
│  │                                                         │  │
│  │  myBoat.color = "red"                                   │  │
│  │  myBoat.__proto__ → Boat.prototype  ← Points to fn proto│  │
│  │  ↑                                                     │  │
│  │  │ (instance has "__proto__ property)                   │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                                 │
│  KEY DIFFERENCE:                                               │
│  - prototype: Property pada FUNCTION (untuk define methods)    │
│  - __proto__: Property pada INSTANCE (link ke prototype)       │
│  - __proto__ adalah browser-specific, bukan JavaScript spec    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Tabel Perbandingan: Class vs Prototype

| Aspek | TypeScript/ES6 Class | JavaScript Prototype |
|-------|---------------------|---------------------|
| **Syntax** | `class Boat { ... }` | `function Boat() {}` + `Boat.prototype.method = ...` |
| **Properties** | Di constructor/methods | Di constructor function (this.property) |
| **Methods** | Di dalam class body | Di prototype property |
| **Inheritance** | `extends` keyword | Prototype chain manual |
| **Readability** | Lebih mudah dibaca | Lebih verbose |
| **Reality** | Syntactic sugar | Actual implementation |
| **Runtime behavior** | Sama saja! | Ini yang terjadi sebenarnya |

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Classes adalah Syntactic Sugar

**Important Truth:** Classes tidak benar-benar ada di JavaScript!

Classes ditambahkan di ES6 (2015) untuk memudahkan developer dari background OOP (Java, C#), tapi di belakang layar semuanya masih menggunakan **prototype inheritance**.

```typescript
// Kita tulis ini (TypeScript)
class Boat {
    color: string = 'red';

    pilot(): void {
        console.log('swish');
    }
}
```

```javascript
// JavaScript meng-compile ke ini
function Boat() {
    this.color = 'red';
}

Boat.prototype.pilot = function() {
    console.log('swish');
};
```

### Konsep B: Constructor Function

**Constructor** adalah function yang digunakan untuk membuat instance object.

```javascript
function Boat() {
    // "this" merujuk ke instance yang sedang dibuat
    this.color = 'red';  // Property langsung di instance
}

// Membuat instance
const myBoat = new Boat();
console.log(myBoat.color);  // "red"
```

**Aturan Constructor:**
- Hanya assign **data properties** (strings, numbers, booleans, arrays, objects)
- JANGAN assign methods di constructor (inefficient, setiap instance punya copy sendiri)
- Methods harus di **prototype**

### Konsep C: Prototype Property

**Prototype** adalah object yang berisi methods yang shared oleh semua instances.

```javascript
function Boat() {
    this.color = 'red';  // Instance property
}

// Methods di prototype (shared)
Boat.prototype.pilot = function() {
    console.log('swish');
};

Boat.prototype.float = function() {
    console.log('boat is floating');
};

const boat1 = new Boat();
const boat2 = new Boat();

// Kedua instance share method yang sama
console.log(boat1.pilot === boat2.pilot);  // true!
```

**Kenapa methods di prototype?**
- Efficient: Satu function untuk semua instances
- Dynamic update: Ubah prototype = update semua instances
- Memory efficient: Tidak duplikasi code

### Konsep D: Prototype Chain Lookup

Ketika kita memanggil method pada instance, JavaScript melakukan **lookup**:

```javascript
const myBoat = new Boat();
myBoat.pilot();  // Bagaimana ini bekerja?
```

**Proses di belakang layar:**

1. JavaScript cari `pilot` di `myBoat` object → **Tidak ada**
2. JavaScript cek `myBoat.__proto__` (yang merujuk ke `Boat.prototype`)
3. JavaScript cari `pilot` di `Boat.prototype` → **Ada!**
4. JavaScript eksekusi `pilot` dari prototype

Semua ini terjadi **otomatis dan invisible**!

### Konsep E: __proto__ Browser Magic

Di browser console, kamu akan melihat `__proto__`:

```javascript
const myBoat = new Boat();
console.log(myBoat);
// Output: Boat {color: "red", __proto__: Boat.prototype}
```

**Important Facts:**
- `__proto__` **TIDAK ADA** di JavaScript specification
- Ini adalah **browser-specific feature** untuk debugging
- Di JavaScript spec, ini disebut `[[Prototype]]` (internal slot)
- Gunakan `Object.getPrototypeOf()` untuk kode production

```javascript
// ❌ Jangan gunakan di production
myBoat.__proto__

// ✅ Gunakan ini
Object.getPrototypeOf(myBoat)
```

### Konsep F: Dynamic Prototype Modification (FITUR PENTING!)

Ini adalah **key insight** untuk decorators!

```javascript
// Buat instance dulu
const boatWithoutSink = new Boat();

// Coba panggil method yang belum ada
boatWithoutSink.sink();  // Error: sink is not a function

// TAMBAH method ke prototype SETELAH instance dibuat
Boat.prototype.sink = function() {
    console.log('boat is sinking');
};

// Sekarang bisa dipanggil!
boatWithoutSink.sink();  // "boat is sinking" ✅
```

**Wow Factor:**
- Method ditambahkan ke prototype **setelah** instance dibuat
- **Semua existing instances** seketika punya method baru
- **Future instances** juga akan punya method ini
- Ini bisa dilakukan kapan saja, runtime!

Ini penting untuk decorators karena decorators memodifikasi prototype/class saat decoration time!

## 4. Bedah Kode & Demonstrasi

### Demo Code dari Video

```typescript
// TypeScript Playground - Left Side
class Boat {
    color: string = 'red';

    pilot(): void {
        console.log('swish');
    }
}
```

```javascript
// TypeScript Playground - Right Side (Compiled JavaScript)
"use strict";

// Constructor function
function Boat() {
    // Instance properties
    this.color = 'red';
}

// Methods on prototype
Boat.prototype.pilot = function() {
    console.log('swish');
};
```

### Testing di Browser Console

```javascript
// Paste compiled JavaScript ke console
function Boat() {
    this.color = 'red';
}

Boat.prototype.pilot = function() {
    console.log('swish');
};

// Test instance
const myBoat = new Boat();
console.log(myBoat.color);  // "red"
myBoat.pilot();              // "swish"

// Cari method pilot di instance
console.log(myBoat.pilot);   // Function (ditemukan!)
console.log(myBoat.__proto__);  // Boat.prototype

// Expand __proto__ untuk melihat methods
// Di Chrome DevTools: myBoat akan punya __proto__ property
// Di dalam __proto__ ada pilot method
```

### Dynamic Modification Demo

```javascript
// Buat beberapa instances
const boat1 = new Boat();
const boat2 = new Boat();

// Tambah method baru ke prototype
Boat.prototype.float = function() {
    console.log('boat is floating');
};

// Semua existing instances seketika punya method ini
boat1.float();  // "boat is floating"
boat2.float();  // "boat is floating"

// Instance baru juga punya
const boat3 = new Boat();
boat3.float();  // "boat is floating"
```

### Referensi dari MDN Web Docs

#### 1. Prototype Chain Inheritance

```javascript
// Setiap object punya prototype
const myObject = {};
console.log(Object.getPrototypeOf(myObject) === Object.prototype);  // true

// Prototype chain terus sampai null
console.log(Object.getPrototypeOf(Object.prototype));  // null
```

**Chain properties:**
1. Object punya properties sendiri
2. Jika property tidak ditemukan, cari di prototype
3. Jika tidak ada di prototype, cari di prototype's prototype
4. Lanjut sampai menemukan atau sampai `null`

#### 2. __proto__ vs [[Prototype]]

Dari MDN:
- `[[Prototype]]` adalah internal slot (spec)
- `__proto__` adalah accessor property yang expose `[[Prototype]]`
- `__proto__` deprecated untuk production use
- Gunakan `Object.getPrototypeOf()` dan `Object.setPrototypeOf()`

```javascript
// Modern approach
const proto = {};
const obj = Object.create(proto);

// Get prototype
Object.getPrototypeOf(obj) === proto;  // true

// Set prototype (use with caution)
Object.setPrototypeOf(obj, newProto);
```

#### 3. Adding Methods After Instance Creation

```javascript
function Car(make) {
    this.make = make;
}

const myCar = new Car('Toyota');

// Method belum ada
console.log(myCar.drive);  // undefined

// Tambah method ke prototype
Car.prototype.drive = function() {
    console.log(`${this.make} is driving`);
};

// Sekarang method ada
myCar.drive();  // "Toyota is driving"
```

## Ringkasan

1. **Classes = Syntactic Sugar:** TypeScript classes compile ke prototype-based JavaScript
2. **Constructor Function:** Function untuk membuat instances, assign data properties
3. **Prototype Property:** Object pada function yang berisi shared methods
4. **Prototype Chain:** Lookup otomatis dari instance → prototype → prototype's prototype
5. **__proto__:** Browser-specific debugging property, bukan JavaScript spec
6. **Dynamic Modification:** Prototypes bisa dimodifikasi runtime, mempengaruhi semua instances

## Catatan Penting

- `__proto__` hanya ada di browser untuk debugging, gunakan `Object.getPrototypeOf()` di kode
- Methods di prototype = lebih efficient (shared, bukan duplikat)
- Dynamic prototype modification adalah kunci untuk memahami decorators
- Classes tidak mengubah how JavaScript works, hanya syntax yang lebih mudah
- Video ini adalah **foundational knowledge** untuk decorators di video berikutnya

## Apa Selanjutnya?

Setelah memahami constructors dan prototypes, video berikutnya akan membahas **Decorators** - yang memanipulasi prototypes untuk mengubah behavior classes dan methods secara declarative. Pemahaman prototype chain adalah PREREQUISITE untuk memahami bagaimana decorators bekerja di bawah hood.
