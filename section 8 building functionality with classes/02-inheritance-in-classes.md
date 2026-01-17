# Inheritance (Pewarisan) dalam Classes TypeScript

## 1. Inti Pembahasan (TL;DR)
**Inheritance (Pewarisan)** adalah sistem di mana sebuah class bisa "mewarisi" semua methods dari class lain menggunakan keyword `extends`. Dalam video ini, kita belajar membuat class `Car` yang mewarisi dari class `Vehicle`, sehingga `Car` otomatis memiliki semua methods yang ada di `Vehicle` tanpa perlu copy-paste kode. Kita juga belajar **override method** - mengubah implementasi method yang diwarisi dari parent class.

---

## 2. Visualisasi Konsep (Inheritance System)

### Diagram Pewarisan Class

```
┌─────────────────────────────────────────────────────────────┐
│           PARENT CLASS (Superclass)                         │
│                                                             │
│              class Vehicle {                                │
│                drive() { "Chugga, chugga" }                 │
│                honk()  { "beep" }                           │
│              }                                              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
                         ↑
                         │ extends
                         │
┌─────────────────────────────────────────────────────────────┐
│           CHILD CLASS (Subclass)                            │
│                                                             │
│              class Car extends Vehicle {                    │
│                // Otomatis mewarisi drive() dan honk()      │
│                                                             │
│                // Override method drive()                   │
│                drive() { "Vroom" }                          │
│              }                                              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Tabel Perbandingan: Copy-Paste vs Extends

| Pendekatan | Kode | Kelemahan |
|------------|------|-----------|
| **Copy-Paste** | Manual copy semua methods ke `Car` | ❌ Duplikasi kode, sulit maintain |
| **Extends** | `class Car extends Vehicle` | ✅ Otomatis mewarisi, mudah maintain |

### Tabel Istilah Penting

| Istilah | Penjelasan | Contoh |
|---------|------------|--------|
| **Parent Class / Superclass** | Class yang diturunkan | `Vehicle` |
| **Child Class / Subclass** | Class yang mewarisi | `Car` |
| **Extends** | Keyword untuk mewarisi | `class Car extends Vehicle` |
| **Override** | Mengubah implementasi method parent | `drive()` di `Car` berbeda dengan `Vehicle` |

---

## 3. Penjelasan Detail (Step-by-Step)

### Konsep Dasar Inheritance
- **Car adalah tipe Vehicle** → Di dunia nyata, mobil adalah jenis kendaraan
- Apa yang bisa dilakukan Car, seharusnya Vehicle juga bisa melakukannya
- Daripada **copy-paste** methods dari `Vehicle` ke `Car`, gunakan `extends`

### Syntax Extends
```typescript
class ChildClass extends ParentClass {
  // Otomatis mewarisi semua methods dari ParentClass
}
```

### Cara Kerja Extends (Secara Konseptual)
- Ketika kita menulis `extends Vehicle`, TypeScript "meng-copy" semua methods dari `Vehicle` ke `Car`
- Secara teknis sistem ini lebih kompleks, tapi untuk sekarang bayangkan seperti copy-paste otomatis

### Method Overriding
- Child class bisa **mengubah implementasi** method yang diwarisi dari parent
- Cukup **redefinisi** method dengan nama yang sama di child class
- Method di child akan **menggantikan** method dari parent

---

## 4. Bedah Kode & Error

### Kode 1: Class Car Extends Vehicle

```typescript
// Parent class
class Vehicle {
  drive(): void {
    console.log("Chugga, chugga");
  }

  honk(): void {
    console.log("beep");
  }
}

// Child class yang mewarisi dari Vehicle
class Car extends Vehicle {
  // Tidak perlu menulis ulang drive() dan honk()
  // Otomatis mewarisi dari Vehicle!
}

// Membuat instance dari Car (bukan Vehicle)
const car = new Car();

// Car bisa menggunakan semua methods dari Vehicle
car.drive(); // Output: "Chugga, chugga"
car.honk();  // Output: "beep"
```

**Penjelasan:**
- `class Car extends Vehicle` → Car mewarisi semua methods dari Vehicle
- Tidak perlu copy-paste kode dari Vehicle ke Car
- Instance `car` bisa memanggil `drive()` dan `honk()` meskipun tidak didefinisikan di `Car`

### Kode 2: Override Method drive() di Car

```typescript
class Vehicle {
  drive(): void {
    console.log("Chugga, chugga");
  }

  honk(): void {
    console.log("beep");
  }
}

class Car extends Vehicle {
  // Override method drive() dengan implementasi berbeda
  drive(): void {
    console.log("Vroom");
  }
}

const car = new Car();

car.drive(); // Output: "Vroom" (bukan "Chugga, chugga")
car.honk();  // Output: "beep" (masih menggunakan method dari Vehicle)
```

**Penjelasan:**
- `drive()` di `Car` **menggantikan** `drive()` dari `Vehicle`
- Ketika dipanggil, output adalah "Vroom" (bukan "Chugga, chugga")
- `honk()` tetap menggunakan implementasi dari `Vehicle` karena tidak di-override

### Perbandingan: Sebelum vs Sesudah Override

| Method | Vehicle (Parent) | Car (Child) - Sebelum Override | Car (Child) - Sesudah Override |
|--------|------------------|--------------------------------|--------------------------------|
| `drive()` | "Chugga, chugga" | "Chugga, chugga" (inherited) | "Vroom" (overridden) |
| `honk()` | "beep" | "beep" (inherited) | "beep" (inherited) |

### Cara Menjalankan Kode

```bash
# Di terminal
node classes.ts
```

Output setelah override:
```
Vroom
beep
```

---

## Catatan Penting

📌 **Konsep Kunci:**
1. **Extends** → Child class mewarisi semua methods dari parent class
2. **Override** → Child class bisa mengubah implementasi method parent
3. **Parent Class** = Superclass, **Child Class** = Subclass
4. Tidak perlu copy-paste kode, gunakan `extends` untuk reuse kode

🔁 **Analogi Dunia Nyata:**
- **Vehicle** = Kendaraan (konsep umum)
- **Car** = Mobil (jenis spesifik dari kendaraan)
- Mobil bisa melakukan apa yang kendaraan lakukan (drive, honk)
- Tapi mobil bisa punya cara drive yang berbeda (misal: "Vroom" bukan "Chugga, chugga")

🔜 **Topik Berikutnya:**
Instruktur akan membahas topik tambahan lainnya seputar classes.
