# Property Descriptor - Bagian 3

## 1. Inti Pembahasan (TL;DR)

**Property Descriptor** adalah object yang berisi konfigurasi options untuk property di object. Ini bukan fitur TypeScript, melainkan fitur **ES5 JavaScript** yang tersedia di semua browser modern. Property descriptor memiliki 4 flag utama: `writable`, `enumerable`, `configurable`, dan `value`. Decorators menggunakan property descriptor untuk memodifikasi atau "wrap" method - kita tidak bisa langsung overwrite method di prototype, harus lewat descriptor ini.

**Poin Penting:**
- Property descriptor adalah bagian dari ES5 JavaScript, bukan TypeScript
- 4 flags: writable, enumerable, configurable, value
- `Object.getOwnPropertyDescriptor()` - untuk melihat descriptor
- `Object.defineProperty()` - untuk mengubah descriptor
- Decorator butuh descriptor untuk memodifikasi method

---

## 2. Visualisasi Property Descriptor

### Structure of Property Descriptor

```
┌─────────────────────────────────────────────────────────────┐
│              PROPERTY DESCRIPTOR OBJECT                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  {                                                            │
│    value: any,           ← Nilai saat ini                   │
│    writable: boolean,    ← Bisa diubah?                     │
│    enumerable: boolean,  ← Muncul di for...in loop?         │
│    configurable: boolean ← Bisa dihapus/di-konfigurasi?     │
│  }                                                            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Property Descriptor Flags

| Flag | Type | Deskripsi | Contoh |
|------|------|-----------|--------|
| **writable** | `boolean` | Apakah property bisa diubah? | `true` = bisa diubah, `false` = read-only |
| **enumerable** | `boolean` | Apakah muncul di `for...in` loop? | `true` = muncul, `false` = tersembunyi |
| **configurable** | `boolean` | Apakah bisa dihapus atau di-konfigurasi ulang? | `true` = bisa, `false` = terkunci |
| **value** | `any` | Nilai property tersebut | Bisa string, number, function, object |

---

## 3. Contoh Praktis Property Descriptor

### Setup Object untuk Demo

```javascript
// Define object car
const car = {
  make: "Honda",
  year: 2000
};
```

### Visualisasi Object Structure

```
car Object
┌─────────────────────────────────────────┐
│  {                                      │
│    make: "Honda",                       │
│    year: 2000                           │
│  }                                      │
└─────────────────────────────────────────┘
```

### Melihat Property Descriptor

**Method: `Object.getOwnPropertyDescriptor()`**

```javascript
// Get descriptor untuk 'make' property
const makeDescriptor = Object.getOwnPropertyDescriptor(car, "make");

console.log(makeDescriptor);
```

**Output:**
```javascript
{
  value: "Honda",
  writable: true,
  enumerable: true,
  configurable: true
}
```

### Visualisasi Descriptor Output

```
┌─────────────────────────────────────────────────────────────┐
│  GETOWNPROPERTYDESCRIPTOR(car, "make")                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  {                                                            │
│    value: "Honda",        ← Nilai property                  │
│    writable: true,        ← Bisa diubah                     │
│    enumerable: true,      ← Muncul di for...in              │
│    configurable: true     ← Bisa dihapus/di-modify          │
│  }                                                            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Contoh dengan for...in Loop

```javascript
for (let key in car) {
  console.log(key);  // Output: "make", "year"
}
```

**Kenapa muncul?** Karena `enumerable: true`

---

## 4. Mengubah Property Descriptor

### Method: `Object.defineProperty()`

```javascript
// Ubah descriptor untuk 'make' property
Object.defineProperty(car, "make", {
  writable: false  // Make read-only
});
```

### Visualisasi Perubahan

```
BEFORE: writable: true
        ↓
   car.make = "Chevy"  ← BERHASIL diubah
        ↓
   car.make = "Chevy"

AFTER: writable: false
        ↓
   car.make = "Chevy"  ← Terlihat berhasil...
        ↓
   console.log(car.make)
        ↓
   "Honda"  ← ...tapi sebenarnya TIDAK berubah!
```

### Full Code Example

```javascript
// 1. Create object
const car = {
  make: "Honda",
  year: 2000
};

// 2. Check current descriptor
console.log("BEFORE:");
console.log(Object.getOwnPropertyDescriptor(car, "make"));
// Output: { value: "Honda", writable: true, enumerable: true, configurable: true }

// 3. Try to change value (works because writable is true)
car.make = "Chevy";
console.log("After change:", car.make);  // "Chevy"

// 4. Now make it read-only
Object.defineProperty(car, "make", {
  writable: false
});

// 5. Check descriptor again
console.log("\nAFTER making writable false:");
console.log(Object.getOwnPropertyDescriptor(car, "make"));
// Output: { value: "Chevy", writable: false, enumerable: true, configurable: true }

// 6. Try to change again (won't work!)
car.make = "Toyota";
console.log("After attempted change:", car.make);  // Still "Chevy"!
```

**Output Console:**
```javascript
BEFORE:
{ value: 'Honda', writable: true, enumerable: true, configurable: true }
After change: Chevy

AFTER making writable false:
{ value: 'Chevy', writable: false, enumerable: true, configurable: true }
After attempted change: Chevy
```

### Visualisasi Timeline

```
┌─────────────────────────────────────────────────────────────┐
│           PROPERTY MODIFICATION TIMELINE                     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. car.make = "Honda" (initial)                            │
│     writable: true                                           │
│            ↓                                                 │
│  2. car.make = "Chevy"                                       │
│     ✅ BERHASIL diubah                                       │
│     car.make = "Chevy"                                       │
│            ↓                                                 │
│  3. Object.defineProperty(car, "make", { writable: false })│
│     writable: false                                          │
│            ↓                                                 │
│  4. car.make = "Toyota"                                      │
│     ❌ GAGAL diubah (silent failure)                         │
│     car.make = "Chevy" (tetap Chevy!)                        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. Setiap Flag dalam Detail

### Writable Flag

```javascript
const obj = { name: "John" };

// Writable true (default)
Object.defineProperty(obj, "name", {
  writable: true
});
obj.name = "Jane";  // ✅ Works

// Writable false
Object.defineProperty(obj, "name", {
  writable: false
});
obj.name = "Bob";   // ❌ Silent failure
console.log(obj.name);  // Still "Jane"
```

### Enumerable Flag

```javascript
const obj = {
  visible: "I'm visible",
  hidden: "I'm hidden"
};

// Make 'hidden' non-enumerable
Object.defineProperty(obj, "hidden", {
  enumerable: false
});

// Check with for...in
for (let key in obj) {
  console.log(key);  // Only "visible" appears!
}

// Check with Object.keys()
console.log(Object.keys(obj));  // ["visible"]

// But still accessible directly
console.log(obj.hidden);  // "I'm hidden"
```

### Configurable Flag

```javascript
const obj = { name: "John" };

// Configurable false
Object.defineProperty(obj, "name", {
  configurable: false
});

// Try to delete
delete obj.name;  // ❌ Silent failure
console.log(obj.name);  // Still "John"

// Try to reconfigure
Object.defineProperty(obj, "name", {
  writable: false
});  // ❌ Throws TypeError in strict mode!
```

---

## 6. Property Descriptor di Decorators

### Mengapa Perlu Property Descriptor?

> "Unfortunately, we cannot just overwrite methods directly on the prototype. Instead, if we want to change them, we essentially have to go through this property descriptor thing."

### Visualisasi Masalah

```
❌ TIDAK BISA langsung overwrite prototype:
Boat.prototype.pilot = function() { ... }

✅ HARUS lewat property descriptor:
descriptor.value = function() { ... }
```

### Flow Decorator dengan Descriptor

```
┌─────────────────────────────────────────────────────────────┐
│          DECORATOR DESCRIPTOR MODIFICATION FLOW              │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. Decorator dipanggil                                      │
│     @logError                                                │
│     pilot() { ... }                                         │
│            ↓                                                 │
│  2. TypeScript dapatkan descriptor                          │
│     const descriptor = Object.getOwnPropertyDescriptor(      │
│       Boat.prototype,                                       │
│       "pilot"                                                │
│     );                                                       │
│            ↓                                                 │
│  3. Decorator menerima descriptor                           │
│     function logError(target, key, descriptor) { ... }     │
│            ↓                                                 │
│  4. Decorator memodifikasi descriptor                       │
│     descriptor.value = wrappedFunction;                     │
│            ↓                                                 │
│  5. TypeScript apply descriptor kembali                     │
│     Object.defineProperty(target, key, descriptor);        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 7. Implementasi LogError Decorator - Preview

### Goal

Kita ingin membuat decorator yang:
1. Menangkap error dari method
2. Log error ke console
3. Tidak menghentikan program

### Setup Code

```typescript
// Decorator dengan property descriptor
function logError(
  target: any,
  key: string,
  descriptor: PropertyDescriptor
) {
  // Kita akan memodifikasi descriptor di sini
  // (detail di part selanjutnya)
}

class Boat {
  color: string;

  @logError
  pilot(): void {
    throw new Error("Pilot error!");
  }

  get formattedColor(): string {
    return `This boat color is ${this.color}`;
  }
}
```

### Property Descriptor Type

```typescript
function logError(
  target: any,
  key: string,
  descriptor: PropertyDescriptor  ← Type ini globally available!
) {
  // PropertyDescriptor adalah built-in type TypeScript
  // Tidak perlu import!
}
```

**Visualisasi Type:**
```
PropertyDescriptor
┌─────────────────────────────────────────┐
│  {                                      │
│    value?: Function,                    │
│    writable?: boolean,                  │
│    enumerable?: boolean,                │
│    configurable?: boolean               │
│  }                                      │
└─────────────────────────────────────────┘
```

---

## 8. Property Descriptor vs Prototype

### Perbedaan Penting

| Aspect | Prototype | Property Descriptor |
|--------|-----------|---------------------|
| **Apa itu?** | Object yang berisi shared methods | Konfigurasi untuk SATU property |
| **Cara akses** | `Boat.prototype.method` | `Object.getOwnPropertyDescriptor(obj, "key")` |
| **Bisa diubah langsung?** | TIDAK (untuk decorators) | YA, lewat `defineProperty` |
| **Use case** | Inheritance | Kontrol akses, wrapping, validation |

### Visualisasi Hubungan

```
Boat Prototype
┌─────────────────────────────────────────┐
│  {                                      │
│    pilot: [Function]  ← Method          │
│    formattedColor: [Getter]             │
│  }                                      │
└─────────────────────────────────────────┘
        ↓
Object.getOwnPropertyDescriptor(Boat.prototype, "pilot")
        ↓
┌─────────────────────────────────────────┐
│  {                                      │
│    value: [Function pilot],             │
│    writable: true,                      │
│    enumerable: true,                    │
│    configurable: true                   │
│  }                                      │
└─────────────────────────────────────────┘
```

---

## 9. Kesimpulan Bagian 3

**Yang Kita Pelajari:**

✅ **Property Descriptor** - Object dengan 4 flags: writable, enumerable, configurable, value
✅ **ES5 Feature** - Bukan TypeScript, tapi JavaScript murni
✅ **getOwnPropertyDescriptor()** - Melihat konfigurasi property
✅ **defineProperty()** - Mengubah konfigurasi property
✅ **Writable Flag** - Membuat property read-only
✅ **Enumerable Flag** - Menyembunyikan dari for...in loop
✅ **Configurable Flag** - Mencegah penghapusan/modifikasi
✅ **Decorator Connection** - Harus lewat descriptor, tidak bisa direct overwrite
✅ **Type Built-in** - `PropertyDescriptor` type globally available di TypeScript

**Visualisasi Big Picture:**

```
┌─────────────────────────────────────────────────────────────┐
│        PROPERTY DESCRIPTOR & DECORATORS                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  JavaScript ES5                                             │
│  ────────────────                                           │
│  Object.defineProperty(obj, key, descriptor)               │
│            ↓                                                 │
│  TypeScript Decorators                                      │
│  ────────────────────                                       │
│  function decorator(target, key, descriptor) {             │
│    descriptor.value = wrappedFunction;  ← Modify here!     │
│  }                                                          │
│            ↓                                                 │
│  Result                                                     │
│  ────────────────                                           │
│  Method "wrapped" dengan logging/error handling             │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 10. Preview Bagian Selanjutnya

Di bagian selanjutnya, kita akan mempelajari:
- 🔨 **Implementasi lengkap LogError decorator**
- 🔨 **Wrapping function dengan error handling**
- 🔨 **Memodifikasi descriptor.value**
- 🔨 **Testing decorator dengan error scenarios**
- 🔨 **Best practices untuk error logging decorators

**Sampai jumpa di part 4! 🚀**

---

## Referensi Tambahan

- [Object.defineProperty() - MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty)
- [Object.getOwnPropertyDescriptor() - MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/getOwnPropertyDescriptor)
- [PropertyDescriptors Explained - MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#Properties)
- [TypeScript Decorator Handbook](https://www.typescriptlang.org/docs/handbook/decorators)

---

**Catatan Penulis:** Property descriptor adalah konsep fundamental JavaScript yang sering diabaikan. Memahami ini adalah kunci untuk menguasai decorators di TypeScript. Di bagian selanjutnya, kita akan mengaplikasikan pengetahuan ini untuk membuat decorator yang berguna!
