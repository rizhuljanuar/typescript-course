# Fields (Properties) dalam Classes TypeScript

## 1. Inti Pembahasan (TL;DR)
**Fields** (atau Properties) adalah nilai/data yang terpasang pada objek class. Dalam video ini, kita belajar 2 cara menginisialisasi fields: (1) langsung saat deklarasi dengan `= nilai`, atau (2) melalui **constructor** menggunakan `this.field = value`. Ada juga **shortcut syntax** dengan menambahkan modifier (`public`, `private`, `protected`) langsung di parameter constructor, yang otomatis membuat field dan mengassign nilai sekaligus. Modifiers yang sama untuk methods juga berlaku untuk fields.

---

## 2. Visualisasi Konsep (Fields & Constructor)

### Diagram Inisialisasi Fields

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    CARA INISIALISASI FIELDS                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  CARA 1: Langsung di Deklarasi                                          │
│  ──────────────────────────                                            │
│  class Vehicle {                                                        │
│    color: string = 'red';  // Inisialisasi langsung                     │
│  }                                                                      │
│                                                                         │
│  const vehicle = new Vehicle();                                         │
│  console.log(vehicle.color); // Output: 'red'                           │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  CARA 2: Melalui Constructor                                            │
│  ────────────────────────────                                          │
│  class Vehicle {                                                        │
│    color: string;                                                       │
│                                                                         │
│    constructor(color: string) {                                         │
│      this.color = color;  // Assign di constructor                      │
│    }                                                                    │
│  }                                                                      │
│                                                                         │
│  const vehicle = new Vehicle('orange');                                 │
│  console.log(vehicle.color); // Output: 'orange'                        │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  CARA 3: Shortcut dengan Modifier di Constructor Parameter              │
│  ─────────────────────────────────────────────────────────────────      │
│  class Vehicle {                                                        │
│    constructor(public color: string) {}  // Otomatis membuat field!     │
│  }                                                                      │
│                                                                         │
│  const vehicle = new Vehicle('orange');                                 │
│  console.log(vehicle.color); // Output: 'orange'                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Tabel Perbandingan 3 Cara Inisialisasi Fields

| Aspek | Cara 1 (Langsung) | Cara 2 (Constructor Manual) | Cara 3 (Shortcut Modifier) |
|-------|-------------------|----------------------------|----------------------------|
| **Syntax** | `field: type = value` | `field: type` + `this.field = value` | `constructor(public field: type)` |
| **Konfigurasi** | ❌ Nilai tetap sama untuk semua instance | ✅ Bisa beda tiap instance | ✅ Bisa beda tiap instance |
| **Jumlah Baris** | 1 baris | ~3 baris | 1 baris |
| **Repetisi** | Minimal | Repetitif (field muncul 3x) | Minimal |
| **Umum Dipakai** | Jarang | Jarang | **Sangat Umum** ✅ |

### Tabel Pengaruh Modifier pada Fields

| Modifier | Diakses dari Luar Class | Diakses dari Child Class | Contoh |
|----------|-------------------------|--------------------------|--------|
| **public** | ✅ Bisa | ✅ Bisa | `public color: string` |
| **private** | ❌ Tidak | ❌ Tidak | `private color: string` |
| **protected** | ❌ Tidak | ✅ Bisa | `protected color: string` |

---

## 3. Penjelasan Detail (Step-by-Step)

### Apa itu Fields?
- **Fields** (properties) = nilai/data yang terpasang pada objek class
- Berbeda dengan methods (fungsi), fields adalah nilai statis
- Setiap instance dari class bisa punya nilai fields yang berbeda

### Cara 1: Inisialisasi Langsung di Deklarasi
```typescript
class Vehicle {
  color: string = 'red';  // Deklarasi + inisialisasi langsung
}
```
- Setiap instance otomatis punya `color` dengan nilai `'red'`
- Nilai **sama untuk semua** instance
- Cocok untuk nilai default/konstan

### Cara 2: Inisialisasi Melalui Constructor
**Constructor** adalah fungsi spesial yang otomatis dijalankan saat instance dibuat:
- Dijalankan saat `new Vehicle()` dipanggil
- Menerima argument yang dilewatkan saat instance dibuat
- Menggunakan `this.field = value` untuk mengassign nilai

**Aturan Penting:**
- Inisialisasi fields adalah **either/or**:
  - Pilihan A: Inisialisasi langsung di deklarasi (`color: string = 'red'`)
  - Pilihan B: Inisialisasi di constructor (`this.color = color`)
- **JANGAN lakukan keduanya** (redundan)

### Cara 3: Shortcut dengan Modifier di Constructor Parameter
Ini adalah **syntax sugar** yang sangat umum dipakai:
```typescript
constructor(public color: string) {}
```
Sama dengan:
```typescript
color: string;  // Deklarasi field
constructor(color: string) {
  this.color = color;  // Assign nilai
}
```

**Keuntungan Shortcut:**
- Tidak repetitif (tidak menulis "color" 3x)
- Lebih pendek dan bersih
- Sangat umum dipakai di TypeScript

### Modifiers pada Fields
- Modifiers (`public`, `private`, `protected`) yang berlaku untuk methods **juga berlaku untuk fields**
- `public color: string` → Bisa diakses dari mana saja
- `private color: string` → Hanya bisa diakses di class yang sama
- `protected color: string` → Bisa diakses di class + child class

---

## 4. Bedah Kode & Error

### Kode 1: Inisialisasi Langsung (Cara 1)

```typescript
class Vehicle {
  // Deklarasi + inisialisasi langsung
  color: string = 'red';
}

const vehicle = new Vehicle();

console.log(vehicle.color); // Output: "red"
```

**Penjelasan:**
- Setiap instance `Vehicle` otomatis punya `color: 'red'`
- Nilai selalu 'red' untuk semua instance

### Kode 2: ERROR - Field Tidak Diinisialisasi

```typescript
class Vehicle {
  color: string;  // ❌ ERROR - Field tidak diinisialisasi
}
```

**Error Message:**
```
Property 'color' has no initializer and is not definitely assigned in the constructor.
```

**Penjelasan:**
- Field harus diinisialisasi, baik:
  - Saat deklarasi (`= 'red'`), ATAU
  - Di constructor (`this.color = color`)

### Kode 3: Inisialisasi dengan Constructor (Cara 2)

```typescript
class Vehicle {
  color: string;  // Deklarasi saja (tanpa inisialisasi)

  constructor(color: string) {
    this.color = color;  // Inisialisasi di constructor
  }
}

const vehicle = new Vehicle('orange');

console.log(vehicle.color); // Output: "orange"
```

**Penjelasan:**
- Constructor dijalankan otomatis saat `new Vehicle('orange')`
- Argument `'orange'` diterima di constructor
- `this.color = color` mengassign nilai ke field

### Kode 4: ERROR - Argument Tidak Diberikan

```typescript
class Vehicle {
  color: string;

  constructor(color: string) {
    this.color = color;
  }
}

const vehicle = new Vehicle(); // ❌ ERROR - Tidak ada argument
```

**Error Message:**
```
Expected 1 arguments, but got 0.
```

**Penjelasan:**
- Jika constructor menerima argument, wajib diberikan saat instance dibuat
- Harus: `new Vehicle('orange')` ✅
- Bukan: `new Vehicle()` ❌

### Kode 5: Shortcut dengan Public Modifier (Cara 3)

```typescript
class Vehicle {
  // Shortcut: public di parameter constructor otomatis membuat field
  constructor(public color: string) {}
}

const vehicle = new Vehicle('orange');

console.log(vehicle.color); // Output: "orange"
```

**Penjelasan:**
- `public color: string` di parameter constructor:
  1. Otomatis membuat field `color: string`
  2. Otomatis mengassign nilai dari argument
  3. Sama persis dengan Cara 2, tapi lebih pendek

### Kode 6: Perbandingan Cara 2 vs Cara 3

**Cara 2 (Manual):**
```typescript
class Vehicle {
  color: string;  // 1. Deklarasi

  constructor(color: string) {
    this.color = color;  // 2. Assign (repetitif!)
  }
}
```
- Kata "color" muncul 3x ❌

**Cara 3 (Shortcut):**
```typescript
class Vehicle {
  constructor(public color: string) {}  // Semua dalam 1 baris!
}
```
- Tidak repetitif ✅
- Lebih bersih ✅

### Kode 7: Private Field dengan Shortcut

```typescript
class Vehicle {
  constructor(private color: string) {}
}

const vehicle = new Vehicle('orange');

console.log(vehicle.color); // ❌ ERROR - private field
```

**Error Message:**
```
Property 'color' is private and only accessible within class 'Vehicle'.
```

**Penjelasan:**
- `private color: string` → Field hanya bisa diakses di dalam class
- Sama seperti private methods, private fields tidak bisa diakses dari luar

### Kode 8: Protected Field dengan Shortcut

```typescript
class Vehicle {
  constructor(protected color: string) {}
}

class Car extends Vehicle {
  showColor() {
    console.log(this.color); // ✅ OK - child class bisa akses protected
  }
}

const car = new Car('orange');
car.showColor(); // Output: "orange"

// console.log(car.color); // ❌ ERROR - protected tidak bisa diakses dari luar
```

**Penjelasan:**
- `protected color: string` → Field bisa diakses di:
  - ✅ Class sendiri (`Vehicle`)
  - ✅ Child class (`Car`)
  - ❌ Tidak bisa dari instance (`car.color`)

---

## Catatan Penting

📌 **3 Cara Inisialisasi Fields:**
1. **Langsung**: `color: string = 'red'` → Nilai tetap sama untuk semua instance
2. **Constructor Manual**: `this.color = color` → Bisa beda tiap instance, tapi repetitif
3. **Shortcut Modifier**: `constructor(public color: string)` → **Paling umum dipakai** ✅

🔑 **Constructor:**
- Fungsi spesial yang otomatis dijalankan saat instance dibuat
- Menerima argument yang dilewatkan saat `new ClassName(arg)`

⚠️ **Aturan Either/Or:**
- Inisialisasi field = **langsung di deklarasi** ATAU **di constructor**
- JANGAN lakukan keduanya (redundan)

🔒 **Modifiers pada Fields:**
- Sama seperti modifiers pada methods
- `public`, `private`, `protected` semua berlaku untuk fields

🔜 **Topik Berikutnya:**
Cara kerja fields saat menggunakan inheritance (class extends).
