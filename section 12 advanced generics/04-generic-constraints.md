# Generic Constraints - Membatasi Tipe dengan `extends`

## 1. Inti Pembahasan (TL;DR)

Video ini menjelaskan **Generic Constraints** - cara membatasi tipe generik agar hanya bisa menerima tipe yang memiliki properti/method tertentu. Masalah yang diselesaikan: Ketika kita membuat fungsi generik dan ingin memanggil method pada elemen (misalnya `.print()`), TypeScript akan error karena tidak tahu apakah tipe `T` punya method tersebut. Solusinya: Gunakan `T extends SomeInterface` untuk memberi jaminan bahwa `T` pasti punya method/properti yang dibutuhkan. Tanpa constraints, kita bisa saja memasukkan tipe yang salah (seperti `number`) dan menyebabkan runtime error!

---

## 2. Visualisasi Konsep (Type System)

### Tabel: Masalah Tanpa Constraints vs Dengan Constraints

| **Tanpa Constraints (Error!)** | **Dengan Constraints (Aman!)** |
|-------------------------------|-------------------------------|
| `function print<T>(arr: T[])` | `function print<T extends Printable>(arr: T[])` |
| `arr[i].print()` ❌ ERROR | `arr[i].print()` ✅ AMAN |
| TypeScript bilang: "T bisa apa saja, mungkin tidak punya method print!" | TypeScript bilang: "Oh, T pasti punya print karena extends Printable!" |

### Visualisasi Generic Constraint

```
┌─────────────────────────────────────────────────────────────────────────┐
│  GENERIC CONSTRAINT: T extends Printable                                │
│                                                                         │
│  Interface Printable (Kontrak):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Interface Printable = { print(): void }                        │   │
│  │                                                                  │   │
│  │  Kelas yang mengimplementasi:                                   │   │
│  │  ✅ Car (punya print)    → Bisa dipakai                         │   │
│  │  ✅ House (punya print)  → Bisa dipakai                         │   │
│  │  ❌ Number (tidak punya) → TIDAK BISA dipakai                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Dengan `T extends Printable`:                                         │
│  TypeScript menjamin: "T PASTI punya method print()"                   │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: Alur Error Tanpa Constraint

```
function print<T>(arr: T[]) {
  arr[i].print(); // ❌ ERROR!
  │
  └─> TypeScript bingung:
      "T bisa apa saja: string, number, boolean, dll.
       Apakah semua itu punya method print()?
       Saya tidak bisa menjamin ini aman!"
```

### Diagram: Solusi dengan Constraint

```
interface Printable {
  print(): void;
}

function print<T extends Printable>(arr: T[]) {
  arr[i].print(); // ✅ AMAN!
  │
  └─> TypeScript senang:
      "Oh, T extends Printable!
       Berarti T PASTI punya method print().
       Sekarang saya izinkan!"
```

---

## 3. Penjelasan Detail (Step-by-Step)

### **Konsep A: Masalah Memanggil Method pada Generic Type**

Instruktur mulai dengan skenario realistis:

1. **Fungsi generik sebelumnya:**
   ```typescript
   function printAnything<T>(arr: T[]): void {
     console.log(arr[i]); // Aman, hanya console.log
   }
   ```

2. **Skenario baru - ingin memanggil method:**
   ```typescript
   function printHousesOrCars<T>(arr: T[]): void {
     arr[i].print(); // ❌ ERROR!
   }
   ```

**Kenapa Error?**
- TypeScript tidak tahu apakah `T` punya method `print()`
- `T` bisa berupa `number`, `string`, atau tipe apapun
- Tidak semua tipe punya method `print()`
- TypeScript melindungi kita dari potensi runtime error!

---

### **Konsep B: Membuat Kelas dengan Method yang Sama**

Instruktur membuat dua kelas sebagai contoh:

1. **Kelas Car:**
   ```typescript
   class Car {
     print() {
       console.log('I am a car');
     }
   }
   ```

2. **Kelas House:**
   ```typescript
   class House {
     print() {
       console.log('I am a house');
     }
   }
   ```

**Tujuan:** Membuat fungsi yang bisa menerima array `Car` atau `House`, dan memanggil method `.print()` pada setiap elemen.

---

### **Konsep C: Mencoba Tanpa Constraint (Gagal!)**

Instruktur mencoba membuat fungsi generik:

```typescript
function printHousesOrCars<T>(arr: T[]): void {
  for (let i = 0; i < arr.length; i++) {
    arr[i].print(); // ❌ ERROR: Property 'print' does not exist on type 'T'
  }
}
```

**Error Message:**
> "Property print does not exist on type T"

**Penjelasan Error:**
- TypeScript berkata: "Hey, kamu bilang `T` bisa berupa tipe apapun. Tapi bagaimana saya tahu `T` pasti punya method `print()`?"
- Contoh skenario berbahaya:
  ```typescript
  printHousesOrCars<number>([1, 2, 3]);
  // Jika ini diizinkan, saat runtime akan error karena
  // number tidak punya method print()!
  ```

---

### **Konsep D: Solusi - Generic Constraint dengan `extends`**

Instruktur menunjukkan solusi dengan **interface + extends**:

1. **Buat Interface sebagai "Kontrak":**
   ```typescript
   interface Printable {
     print(): void;
   }
   ```
   - Ini adalah "kontrak" atau syarat yang harus dipenuhi
   - Setiap tipe yang mengimplementasikan `Printable` WAJIB punya method `print()`

2. **Gunakan Constraint pada Generic:**
   ```typescript
   function printHousesOrCars<T extends Printable>(arr: T[]): void {
     for (let i = 0; i < arr.length; i++) {
       arr[i].print(); // ✅ AMAN!
     }
   }
   ```

3. **Ajaibnya `extends`:**
   - `T extends Printable` berarti: "T adalah tipe APA SAJA yang mengimplementasikan interface Printable"
   - TypeScript sekarang TAHU bahwa `T` pasti punya method `print()`
   - Error hilang! 🎉

---

### **Konsep E: Constraint Membatasi Tipe yang Boleh Dipakai**

Setelah menambahkan constraint, terjadi sesuatu yang menarik:

1. **Tipe yang TIDAK memenuhi constraint akan error:**
   ```typescript
   printHousesOrCars<number>([1, 2, 3]);
   // ❌ ERROR: Type 'number' is not assignable to type 'Printable'
   ```
   - `number` tidak punya method `print()`
   - TypeScript menolak untuk mencegah runtime error

2. **Tipe yang memenuhi constraint boleh dipakai:**
   ```typescript
   printHousesOrCars<House>([new House(), new House()]);
   // ✅ AMAN - House punya method print()

   printHousesOrCars<Car>([new Car(), new Car()]);
   // ✅ AMAN - Car punya method print()
   ```

---

### **Konsep F: Kenapa Ini Penting?**

Instruktur menjelaskan manfaatnya:

> "Any time that we want to try to call a method or maybe reference a property on some value that's going to be marked by the generic type, we might want to make sure that that property or method actually exists."

**Alasan Penting:**
1. ✅ **Mencegah Runtime Error** - TypeScript menangkap error sebelum kode dijalankan
2. ✅ **Dokumentasi Hidup** - Constraint menjelaskan apa yang dibutuhkan dari tipe `T`
3. ✅ **IntelliSense Better** - IDE bisa memberikan autocomplete untuk method yang dijamin ada
4. ✅ **Self-Documenting Code** - Orang lain langsung tahu `T` harus punya method tertentu

---

### **Konsep G: Best Practice - Tetap Pakai Type Annotation**

Instruktur mengingatkan kembali best practice dari video sebelumnya:

```typescript
// Dengan explicit type annotation (lebih aman):
printHousesOrCars<House>([new House(), new House()]);
printHousesOrCars<Car>([new Car(), new Car()]);

// Bisa juga dengan inference:
printHousesOrCars([new House(), new House()]);
// TypeScript tahu ini array of House, dan House extends Printable
```

---

## 4. Bedah Kode & Error

### Kode Lengkap dari Transkrip:

```typescript
// ============================================
// DEFINISI KELAS DENGAN METHOD YANG SAMA
// ============================================

class Car {
  print() {
    console.log('I am a car');
  }
}

class House {
  print() {
    console.log('I am a house');
  }
}

// ============================================
// MASALAH: Tanpa Constraint - ERROR!
// ============================================

function printHousesOrCarsTanpaConstraint<T>(arr: T[]): void {
  for (let i = 0; i < arr.length; i++) {
    // ❌ ERROR: Property 'print' does not exist on type 'T'
    arr[i].print();
  }
}

// ============================================
// SOLUSI: Dengan Generic Constraint
// ============================================

// 1. Buat interface sebagai kontrak
interface Printable {
  print(): void;
}

// 2. Gunakan constraint dengan 'extends'
function printHousesOrCars<T extends Printable>(arr: T[]): void {
  for (let i = 0; i < arr.length; i++) {
    // ✅ AMAN - TypeScript tahu T pasti punya print()
    arr[i].print();
  }
}

// ============================================
// CONTOH PENGGUNAAN
// ============================================

// ✅ BENAR - Tipe yang memenuhi constraint
printHousesOrCars<House>([new House(), new House()]);
printHousesOrCars<Car>([new Car(), new Car()]);

// Bisa juga tanpa annotation (TypeScript bisa infer):
printHousesOrCars([new House(), new House()]); // T di-infer sebagai House
printHousesOrCars([new Car(), new Car()]);     // T di-infer sebagai Car

// ❌ SALAH - Tipe yang TIDAK memenuhi constraint
printHousesOrCars<number>([1, 2, 3]);
// ❌ ERROR: Type 'number' is not assignable to type 'Printable'

printHousesOrCars<string>(['a', 'b', 'c']);
// ❌ ERROR: Type 'string' is not assignable to type 'Printable'
// String tidak punya method print()

// ============================================
// CATATAN: Class implisit implements interface
// ============================================

// Car dan House otomatis "compatible" dengan Printable
// karena keduanya punya method print() dengan signature yang sama
// Kita tidak perlu tulis: class Car implements Printable
// TypeScript cukup pintar untuk mengecek struktur (structural typing)
```

### Penjelasan Error yang Mungkin Muncul:

1. **Error Property Not Exist (Tanpa Constraint):**
   ```typescript
   function print<T>(arr: T[]) {
     arr[i].print();
   }
   // ❌ ERROR: Property 'print' does not exist on type 'T'
   ```
   - **Penyebab:** TypeScript tidak tahu apakah `T` punya method `print()`
   - **Solusi:** Tambahkan constraint: `T extends Printable`

2. **Error Type Not Assignable (Melanggar Constraint):**
   ```typescript
   printHousesOrCars<number>([1, 2, 3]);
   // ❌ ERROR: Type 'number' is not assignable to type 'Printable'
   ```
   - **Penyebab:** `number` tidak memenuhi interface `Printable`
   - **Solusi:** Jangan pakai `number`, atau tambahkan method `print()` ke number (tidak bisa)

3. **Error Method Signature Tidak Cocok:**
   ```typescript
   class WrongPrintable {
     print(): string { // Mengembalikan string, bukan void
       return 'hello';
     }
   }
   printHousesOrCars<WrongPrintable>([new WrongPrintable()]);
   // ❌ ERROR: Type 'WrongPrintable' is not assignable to type 'Printable'
   // Property 'print' return type berbeda
   ```
   - **Penyebab:** Method `print()` harus return `void`, bukan `string`
   - **Solusi:** Sesuaikan return type dengan interface

---

## Catatan Penting dari Transkrip:

- ✅ **Generic Constraints:** Gunakan `T extends Interface` untuk membatasi tipe
- ✅ **Tujuan Constraint:** Menjamin tipe `T` punya method/properti yang dibutuhkan
- ✅ **Mencegah Error:** Tanpa constraint, kita bisa memasukkan tipe yang salah dan menyebabkan runtime error
- ✅ **Structural Typing:** TypeScript otomatis tahu bahwa `Car` dan `House` compatible dengan `Printable` karena strukturnya cocok
- ✅ **Best Practice:** Tetap gunakan type annotation secara eksplisit
- ✅ **Penting:** "It actually comes up all the time" - Ini adalah pattern yang sering dipakai di dunia nyata!
- 🎯 **Aplikasi Berikutnya:** Instruktur menyebutkan kita akan melihat contoh nyata penggunaan generic constraints di aplikasi berikutnya

---

**Ringkasan Konsep:**

| **Komponen** | **Penjelasan** |
|-------------|---------------|
| `interface Printable` | Kontrak yang mendefinisikan method/properti yang harus ada |
| `T extends Printable` | Constraint yang membatasi `T` hanya pada tipe yang mengimplementasikan `Printable` |
| `arr[i].print()` | Sekarang aman dipanggil karena TypeScript tahu `T` pasti punya `print()` |

**Inti Wisdom dari Instruktur:**
> "We're going to do that by defining the separate interface and then using that interface when we define the actual generic type itself."

Jadi, Generic Constraints = **Membatasi kebebasan generics untuk keamanan**! 🛡️
