# Fields dengan Inheritance dan Super Calls

## 1. Inti Pembahasan (TL;DR)
Saat menggunakan **inheritance** (class extends), constructor parent class otomatis dipanggil saat child class dibuat. Jika child class TIDAK punya constructor, parent constructor dipanggil otomatis. Jika child class PUNYA constructor, kita WAJIB memanggil `super()` (parent constructor) di baris pertama child constructor. `super()` juga menerima argument yang diteruskan ke parent constructor. Selain itu, kita belajar menambahkan fields spesifik di child class (contoh: `wheels` di `Car`) sambil mewarisi fields dari parent (`color` dari `Vehicle`).

---

## 2. Visualisasi Konsep (Inheritance & Super Calls)

### Diagram Constructor Calls dengan Inheritance

```
┌─────────────────────────────────────────────────────────────────────────┐
│               CONSTRUCTOR CALLS DENGAN INHERITANCE                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  SITUASI 1: Child Class TANPA Constructor                              │
│  ─────────────────────────────────────────                             │
│  class Vehicle {                                                        │
│    constructor(public color: string) {}                                 │
│  }                                                                      │
│                                                                         │
│  class Car extends Vehicle {}  // Tidak punya constructor               │
│                                                                         │
│  const car = new Car('red');                                           │
│  // TypeScript otomatis memanggil Vehicle constructor                  │
│  // Vehicle('red') → color = 'red'                                     │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  SITUASI 2: Child Class DENGAN Constructor                            │
│  ────────────────────────────────────────────                          │
│  class Vehicle {                                                        │
│    constructor(public color: string) {}                                 │
│  }                                                                      │
│                                                                         │
│  class Car extends Vehicle {                                            │
│    constructor(public wheels: number) {                                 │
│      super(color);  // WAJIB! Memanggil parent constructor             │
│    }                                                                    │
│  }                                                                      │
│                                                                         │
│  const car = new Car(4, 'red');                                        │
│  // 1. Car constructor menerima (wheels=4, color='red')                │
│  // 2. super('red') memanggil Vehicle constructor                      │
│  // 3. wheels=4 (field milik Car), color='red' (field milik Vehicle)  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Tabel Aturan Constructor dengan Inheritance

| Situasi | Constructor Child | Super Call | Keterangan |
|---------|-------------------|------------|------------|
| **Child TANPA Constructor** | Tidak ada | Otomatis | Parent constructor dipanggil otomatis |
| **Child DENGAN Constructor** | Ada | **WAJIB** `super()` | Harus memanggil `super()` secara eksplisit |
| **Tanpa Super** | Ada | Tidak ada | ❌ ERROR: Must contain 'super' call |

### Tabel Argument Flow dengan Super

| Langkah | Parent Class | Child Class | Instance Call | Flow |
|---------|--------------|-------------|---------------|------|
| 1 | `constructor(color: string)` | - | - | - |
| 2 | - | `constructor(wheels: number, color: string)` | - | - |
| 3 | - | - | `new Car(4, 'red')` | `wheels=4`, `color='red'` |
| 4 | `super(color)` → `Vehicle('red')` | `super(color)` | - | Child teruskan `color` ke parent |
| 5 | `color` = 'red' | `wheels` = 4 | `car.color` = 'red', `car.wheels` = 4 | Fields terisi |

---

## 3. Penjelasan Detail (Step-by-Step)

### Skenario 1: Child Class TANPA Constructor
```typescript
class Vehicle {
  constructor(public color: string) {}
}

class Car extends Vehicle {}  // Tidak punya constructor

const car = new Car('red');  // ✅ OK
```

**Apa yang Terjadi:**
- Child (`Car`) tidak punya constructor
- TypeScript otomatis memanggil constructor parent (`Vehicle`)
- Argument `'red'` diteruskan ke `Vehicle` constructor
- Hasil: `car.color` = `'red'`

### Skenario 2: Child Class DENGAN Constructor
Jika child punya constructor, **WAJIB** memanggil `super()`:

**Aturan Super Call:**
1. `super()` = referensi ke constructor parent class
2. Harus dipanggil di **baris pertama** child constructor
3. `super()` menerima argument untuk parent constructor

### Menambahkan Fields Spesifik di Child
Child bisa punya fields sendiri sambil mewarisi fields dari parent:
- Parent (`Vehicle`): punya field `color`
- Child (`Car`): punya field `wheels` (spesifik untuk car)

### Syntax Super Call
```typescript
class Car extends Vehicle {
  constructor(public wheels: number, color: string) {
    super(color);  // Memanggil Vehicle constructor dengan color
  }
}
```

**Penjelasan:**
- `wheels`: punya modifier `public` → membuat field `wheels` di `Car`
- `color`: TIDAK punya modifier `public` → Hanya parameter biasa untuk diteruskan ke parent
- `super(color)`: Memanggil constructor parent dengan argument `color`

### Kenapa Tidak Pakai `public` pada `color`?
- Field `color` sudah ada di parent (`Vehicle`)
- Kita TIDAK ingin membuat field `color` baru di child (`Car`)
- Kita hanya ingin meneruskan nilai `color` ke parent constructor
- Jadi, `color` di child constructor TANPA modifier `public`

---

## 4. Bedah Kode & Error

### Kode 1: Child TANPA Constructor - Otomatis Call Parent

```typescript
class Vehicle {
  constructor(public color: string) {}
}

class Car extends Vehicle {
  // Tidak ada constructor di Car
}

const car = new Car('red');  // ✅ OK - Vehicle constructor otomatis dipanggil

console.log(car.color); // Output: "red"
```

**Penjelasan:**
- `Car` tidak punya constructor
- TypeScript otomatis memanggil `Vehicle` constructor
- Argument `'red'` diteruskan ke parent
- Hasil: `car.color` = `'red'`

### Kode 2: Child TANPA Constructor - ERROR Tidak Ada Argument

```typescript
class Vehicle {
  constructor(public color: string) {}
}

class Car extends Vehicle {}

const car = new Car();  // ❌ ERROR - Tidak ada argument
```

**Error Message:**
```
Expected 1 arguments, but got 0.
```

**Penjelasan:**
- Parent constructor membutuhkan 1 argument (`color`)
- Saat `new Car()`, TypeScript otomatis memanggil `Vehicle` constructor
- Tapi tidak ada argument yang diberikan → ERROR

### Kode 3: Child DENGAN Constructor - ERROR Tidak Ada Super Call

```typescript
class Vehicle {
  constructor(public color: string) {}
}

class Car extends Vehicle {
  constructor(public wheels: number) {
    // Tidak ada super() ❌
  }
}
```

**Error Message:**
```
Constructors for derived classes must contain a 'super' call.
```

**Penjelasan:**
- Child class punya constructor
- Wajib memanggil `super()` (parent constructor)
- Tanpa `super()`, TypeScript error

### Kode 4: Child DENGAN Constructor - Super Call Tanpa Argument

```typescript
class Vehicle {
  constructor(public color: string) {}
}

class Car extends Vehicle {
  constructor(public wheels: number) {
    super();  // ❌ ERROR - Vehicle butuh argument color
  }
}
```

**Error Message:**
```
Expected 1 arguments, but got 0.
```

**Penjelasan:**
- `super()` memanggil `Vehicle` constructor
- `Vehicle` constructor butuh argument `color`
- `super()` tanpa argument → ERROR

### Kode 5: Super Call dengan Hardcoded String

```typescript
class Vehicle {
  constructor(public color: string) {}
}

class Car extends Vehicle {
  constructor(public wheels: number) {
    super('red');  // ✅ OK - hardcoded string
  }
}

const car = new Car(4);

console.log(car.color);  // Output: "red"
console.log(car.wheels); // Output: 4
```

**Penjelasan:**
- `super('red')` memanggil `Vehicle` constructor dengan `'red'`
- `wheels` = 4 (field milik `Car`)
- `color` = 'red' (field milik `Vehicle`)
- Tapi `color` selalu 'red' (hardcoded) - tidak fleksibel

### Kode 6: Super Call dengan Parameter dari Child

```typescript
class Vehicle {
  constructor(public color: string) {}
}

class Car extends Vehicle {
  constructor(public wheels: number, color: string) {  // color tanpa public
    super(color);  // Teruskan color ke parent
  }
}

const car = new Car(4, 'orange');

console.log(car.color);  // Output: "orange"
console.log(car.wheels); // Output: 4
```

**Penjelasan:**
- Child constructor menerima 2 parameter: `wheels` dan `color`
- `public wheels: number` → Membuat field `wheels` di `Car`
- `color: string` (tanpa `public`) → Hanya parameter biasa, BUKAN field baru
- `super(color)` → Meneruskan `color` ke `Vehicle` constructor
- Field `color` dibuat di `Vehicle`, bukan di `Car`

### Kode 7: Diagram Flow Argument

```typescript
class Vehicle {
  constructor(public color: string) {
    console.log(`Vehicle created with color: ${color}`);
  }
}

class Car extends Vehicle {
  constructor(public wheels: number, color: string) {
    super(color);  // Memanggil Vehicle constructor
    console.log(`Car created with wheels: ${wheels}`);
  }
}

const car = new Car(4, 'blue');
```

**Output:**
```
Vehicle created with color: blue
Car created with wheels: 4
```

**Flow Eksekusi:**
1. `new Car(4, 'blue')` dipanggil
2. `Car` constructor menerima `wheels=4`, `color='blue'`
3. `super('blue')` memanggil `Vehicle` constructor
4. `Vehicle` constructor dijalankan → Output: "Vehicle created with color: blue"
5. Kembali ke `Car` constructor → Output: "Car created with wheels: 4"

### Kode 8: Perbedaan `public` vs Tanpa Modifier di Child

**Salah (Double Field):**
```typescript
class Car extends Vehicle {
  constructor(public wheels: number, public color: string) {  // ❌ public color
    super(color);
  }
}
```
- `public color` membuat field `color` di `Car`
- `super(color)` membuat field `color` di `Vehicle`
- Hasil: **2 field `color`** (redundan!)

**Benar (Single Field):**
```typescript
class Car extends Vehicle {
  constructor(public wheels: number, color: string) {  // ✅ tanpa public
    super(color);
  }
}
```
- `color` tanpa `public` → Hanya parameter, BUKAN field di `Car`
- `super(color)` → Membuat field `color` di `Vehicle`
- Hasil: **1 field `color`** (milik `Vehicle`) ✅

---

## Catatan Penting

📌 **Aturan Constructor dengan Inheritance:**
1. **Child TANPA Constructor** → Parent constructor otomatis dipanggil
2. **Child DENGAN Constructor** → WAJIB panggil `super()` di baris pertama

🔗 **Super Call:**
- `super()` = referensi ke constructor parent class
- Menerima argument untuk parent constructor
- Harus dipanggil sebelum kode lain di child constructor

🎯 **Fields Spesifik Child:**
- Child bisa punya fields sendiri (contoh: `wheels` di `Car`)
- Child mewarisi fields dari parent (contoh: `color` dari `Vehicle`)
- Gunakan `public` HANYA untuk fields milik child class

⚠️ **Jangan Pakai `public` pada Parameter yang Diteruskan:**
- ❌ `public color: string` → Membuat field baru di child (redundan!)
- ✅ `color: string` → Hanya parameter untuk diteruskan ke parent

🎓 **Konteks Kursus:**
- Ini adalah **review cepat** syntax classes
- Semua konsep akan diulang secara detail di proyek-proyek berikutnya
- Fokus sekarang: terbiasa dengan syntax dasar

🔜 **Topik Berikutnya:**
Wrap up classes dan mulai proyek-proyek aplikasi nyata!
