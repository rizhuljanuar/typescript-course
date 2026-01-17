# Access Modifiers dalam Classes TypeScript

## 1. Inti Pembahasan (TL;DR)
**Access Modifiers** adalah keyword yang ditempatkan pada methods dan properties untuk membatasi akses. Ada 3 jenis: `public` (bisa dipanggil di mana saja), `private` (hanya bisa dipanggil di class yang sama), dan `protected` (bisa dipanggil di class yang sama DAN child class). Secara default, semua methods/properties adalah **public**. Modifiers BUKAN untuk keamanan aplikasi (security), tapi untuk membatasi developer lain agar tidak memanggil methods yang bisa merusak aplikasi.

---

## 2. Visualisasi Konsep (Access Modifiers)

### Diagram Tingkat Akses

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         ACCESS MODIFIERS                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  PUBLIC          →  Bisa dipanggil DIMANA SAJA                          │
│  (default)           (di dalam class, child class, dan luar class)      │
│                                                                         │
│  PRIVATE         →  Hanya bisa dipanggil di CLASS YANG SAMA             │
│                        (TIDAK bisa di child class atau luar class)      │
│                                                                         │
│  PROTECTED       →  Bisa dipanggil di CLASS YANG SAMA + CHILD CLASS    │
│                        (TIDAK bisa di luar class)                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Tabel Perbandingan Access Modifiers

| Modifier | Di Class Sendiri | Di Child Class | Di Luar Class | Default |
|----------|------------------|----------------|---------------|---------|
| **public** | ✅ Bisa | ✅ Bisa | ✅ Bisa | ✅ Ya |
| **private** | ✅ Bisa | ❌ Tidak | ❌ Tidak | ❌ Tidak |
| **protected** | ✅ Bisa | ✅ Bisa | ❌ Tidak | ❌ Tidak |

### Tabel Aturan Penting

| Aturan | Penjelasan |
|--------|------------|
| **Default = Public** | Tanpa modifier, semua methods/properties otomatis public |
| **Override Modifier** | Saat override method, modifier di child class HARUS sama dengan parent |
| **Bukan Security** | Modifiers bukan untuk keamanan hacking, tapi untuk membatasi developer |

---

## 3. Penjelasan Detail (Step-by-Step)

### Apa itu Access Modifiers?
- **Keyword** yang ditempatkan pada methods dan properties
- Tujuan: Membatasi **di mana** method/property bisa dipanggil
- 3 opsi: `public`, `private`, `protected`

### Default Modifier: Public
- Secara **default**, semua methods/properties adalah **public**
- Public = bisa dipanggil **di mana saja, kapan saja**
- Kita TIDAK perlu menulis `public` secara eksplisit (opsional)

### Private Modifier
- **Hanya bisa dipanggil** oleh methods di **class yang sama**
- **Tidak bisa** dipanggil dari child class atau luar class
- Gunakan ketika method terlalu rumit dan berisiko merusak aplikasi jika dipanggil sembarangan

### Protected Modifier
- Sama seperti private, **TAPI** child class **boleh memanggilnya**
- Bisa dipanggil di class yang sama DAN child class
- **Tidak bisa** dipanggil dari luar class (instance)

### Aturan Override Modifier
- Saat override method dari parent, **modifier tidak boleh berubah**
- Contoh: Jika parent punya `public drive()`, child TIDAK boleh override dengan `private drive()`

### Tujuan Modifiers (Bukan Security!)
- ❌ **BUKAN** untuk keamanan aplikasi (anti-hacking)
- ✅ **MEMBATASI** developer lain agar tidak memanggil methods yang berbahaya
- Gunakan `private` untuk methods yang sangat rumit dan riskan merusak aplikasi jika dipanggil sembarangan

---

## 4. Bedah Kode & Error

### Kode 1: Public Modifier (Default)

```typescript
class Car {
  // Ini semua PUBLIC secara default
  drive(): void {
    console.log("Vroom");
  }

  honk(): void {
    console.log("beep");
  }

  startDrivingProcess(): void {
    this.drive(); // Bisa dipanggil di dalam class yang sama
  }
}

const car = new Car();

car.drive();               // ✅ Bisa dipanggil dari luar class
car.honk();                // ✅ Bisa dipanggil dari luar class
car.startDrivingProcess(); // ✅ Bisa dipanggil dari luar class
```

**Penjelasan:**
- Tanpa modifier eksplisit, semua methods otomatis **public**
- Bisa dipanggil dari mana saja

### Kode 2: Private Modifier - ERROR!

```typescript
class Car {
  // Private method - hanya bisa dipanggil di class Car
  private drive(): void {
    console.log("Vroom");
  }

  startDrivingProcess(): void {
    this.drive(); // ✅ Bisa dipanggil di class yang sama
  }
}

const car = new Car();

car.drive(); // ❌ ERROR! Property 'drive' is private and only accessible within class Car
```

**Error Message:**
```
Property 'drive' is private and only accessible within class Car.
```

**Penjelasan:**
- `private drive()` hanya bisa dipanggil di dalam `class Car`
- ❌ Tidak bisa dipanggil dari instance `car.drive()`
- ✅ Bisa dipanggil dari method lain di class yang sama: `this.drive()`

### Kode 3: Private dengan Wrapper Method

```typescript
class Car {
  private drive(): void {
    console.log("Vroom");
  }

  // Public method yang memanggil private method
  startDrivingProcess(): void {
    this.drive(); // ✅ OK - method ini ada di class yang sama
  }
}

const car = new Car();

// car.drive(); // ❌ Tidak boleh langsung memanggil private method

car.startDrivingProcess(); // ✅ OK - memanggil public method yang memanggil private method
```

**Output:**
```
Vroom
```

**Penjelasan:**
- `drive()` private, tapi bisa dipanggil melalui `startDrivingProcess()` yang public
- Ini pola umum: private method untuk logic internal, public method sebagai "gateway"

### Kode 4: ERROR - Override dengan Modifier Berbeda

```typescript
class Vehicle {
  public drive(): void {
    console.log("Chugga, chugga");
  }
}

class Car extends Vehicle {
  // ❌ ERROR! Tidak boleh mengubah modifier saat override
  private drive(): void {
    console.log("Vroom");
  }
}
```

**Error Message:**
```
Class 'Car' incorrectly overrides base class 'Vehicle' property 'drive'.
Modifiers of the overridden property must be the same.
```

**Penjelasan:**
- Saat override, modifier di child class **HARUS sama** dengan parent
- Parent: `public drive()` → Child: Harus `public drive()` juga
- Solusi: Hapus modifier di child, atau ubah modifier di parent

### Kode 5: Private yang Tidak Override - OK

```typescript
class Vehicle {
  // Drive tidak ada di Vehicle
}

class Car extends Vehicle {
  // ✅ OK - ini bukan override, jadi boleh private
  private drive(): void {
    console.log("Vroom");
  }

  startDrivingProcess(): void {
    this.drive(); // ✅ Bisa dipanggil di class yang sama
  }
}

const car = new Car();
car.startDrivingProcess(); // Output: "Vroom"
// car.drive(); // ❌ ERROR - private method
```

**Penjelasan:**
- Jika parent **TIDAK punya** method yang sama, child **BOLEH** membuat private method
- Ini bukan override, jadi tidak ada konflik

### Kode 6: Protected Modifier

```typescript
class Vehicle {
  // Protected - bisa diakses di child class
  protected honk(): void {
    console.log("beep");
  }
}

class Car extends Vehicle {
  startDrivingProcess(): void {
    this.honk(); // ✅ OK - child class bisa akses protected method
  }
}

const car = new Car();
car.startDrivingProcess(); // Output: "beep"

const vehicle = new Vehicle();
// vehicle.honk(); // ❌ ERROR - protected tidak bisa dipanggil dari luar class
```

**Error Message:**
```
Property 'honk' is protected and only accessible within class 'Vehicle' and its subclasses.
```

**Penjelasan:**
- `protected honk()` bisa dipanggil di:
  - ✅ `Vehicle` (class sendiri)
  - ✅ `Car` (child class)
  - ❌ TIDAK bisa dari instance (`vehicle.honk()` atau `car.honk()`)

### Kode 7: Private di Parent Class - ERROR di Child

```typescript
class Vehicle {
  // Private di parent - hanya bisa diakses di Vehicle
  private honk(): void {
    console.log("beep");
  }
}

class Car extends Vehicle {
  startDrivingProcess(): void {
    this.honk(); // ❌ ERROR - private parent tidak bisa diakses child
  }
}
```

**Error Message:**
```
Property 'honk' is private and only accessible within class 'Vehicle'.
```

**Solusi - Gunakan Protected:**
```typescript
class Vehicle {
  protected honk(): void {  // ✅ Ubah private → protected
    console.log("beep");
  }
}

class Car extends Vehicle {
  startDrivingProcess(): void {
    this.honk(); // ✅ OK - protected bisa diakses child
  }
}
```

---

## Catatan Penting

📌 **3 Jenis Modifiers:**
1. **Public** (default) → Di mana saja
2. **Private** → Hanya class yang sama
3. **Protected** → Class yang sama + child class

🚫 **Aturan Override:**
- Saat override method, modifier TIDAK BOLEH berubah
- Parent `public` → Child harus `public`
- Parent `protected` → Child harus `protected`

🔒 **Tujuan Private:**
- ❌ BUKAN untuk security/hacking
- ✅ Membatasi developer agar tidak memanggil methods yang berbahaya
- ✅ Methods yang sangat rumit dan riskan merusak aplikasi

🔜 **Topik Berikutnya:**
Fields (properties/values) dalam classes.
