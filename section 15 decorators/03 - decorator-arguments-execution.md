# Decorator Arguments & Execution - Bagian 2

## 1. Inti Pembahasan (TL;DR)

Decorators sebenarnya sangat sederhana - decorator hanyalah **syntactic sugar** untuk memanggil function dengan 3 arguments: **prototype**, **key**, dan **property descriptor**. Yang paling penting dipahami: decorator hanya dijalankan **SATU KALI** saat class didefinisikan, bukan saat instance dibuat. TypeScript meng-compile decorator menjadi function `__decorate` yang memanggil setiap decorator secara manual.

**Poin Penting:**
- `target` = prototype dari class
- `key` = nama property/method sebagai string
- `property descriptor` = object yang berisi konfigurasi property
- Decorator hanya jalan saat class definition, bukan instantiation

---

## 2. Visualisasi Arguments Decorator

### Structure of Decorator Arguments

```
┌─────────────────────────────────────────────────────────────┐
│              DECORATOR FUNCTION SIGNATURE                    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  function testDecorator(                                      │
│    target: any,        ← Argument 1: Prototype               │
│    key: string,        ← Argument 2: Key (nama property)     │
│    descriptor?: PropertyDescriptor  ← Argument 3: Descriptor │
│  ) { ... }                                                   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Argument 1: Target (Prototype)

```
Boat Prototype (target)
┌─────────────────────────────────────────┐
│  {                                      │
│    pilot: [Function],                   │
│    formattedColor: [Getter/Setter],     │
│    constructor: [Function]              │
│  }                                      │
└─────────────────────────────────────────┘
          ↓
   Tidak termasuk: color property
   (karena property ada di constructor)
```

**Penjelasan:**
- `target` adalah prototype object dari class Boat
- Berisi semua methods dan accessors
- **TIDAK** berisi properties (seperti `color`) karena properties ditaruh di constructor

### Argument 2: Key

```
Decorator Location              →   Key Value
─────────────────────────────────────────────────
@testDecorator                  →   "pilot"
pilot() { }                    

@testDecorator                  →   "formattedColor"
get formattedColor() { }

@testDecorator                  →   "color"
color: string;
```

**Contoh dari Video:**

```typescript
class Boat {
  color: string;

  @testDecorator
  pilot(): void {          ← Key: "pilot"
    console.log("swish");
  }

  get formattedColor(): string {  ← Jika decorator di sini, Key: "formattedColor"
    return `This boat color is ${this.color}`;
  }
}
```

### Argument 3: Property Descriptor

```
PropertyDescriptor Object
┌─────────────────────────────────────────┐
│  {                                      │
│    value: [Function],                   │
│    writable: true,                      │
│    enumerable: true,                    │
│    configurable: true                   │
│  }                                      │
└─────────────────────────────────────────┘
```

**Catatan:** Di video ini, instructor sengaja mengabaikan argument ketiga. Kita akan bahas lebih detail di part selanjutnya.

---

## 3. Output Console & Penjelasan

### Output Saat File Dijalankan

```bash
ts-node decorators.ts
```

**Output:**
```javascript
Target: Boat {}  // atau [Function: Boat] {}
Key: pilot
```

### Visualisasi Output

```
┌─────────────────────────────────────────────────────────────┐
│  CONSOLE OUTPUT ANALYSIS                                     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Target: Boat {}                                            │
│  ↓                                                           │
│  Ini adalah PROTOTYPE dari class Boat                        │
│  Berisi:                                                     │
│    - pilot method                                            │
│    - formattedColor getter                                   │
│    Tidak berisi:                                             │
│    - color property (ada di constructor)                     │
│                                                              │
│  Key: pilot                                                  │
│  ↓                                                           │
│  NAMA method/property yang didekorasi                        │
│  Dalam bentuk STRING                                         │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. Waktu Eksekusi Decorator

### Paling Penting: When Do Decorators Run?

> "Decorator is only applied when we first define our class"

**Timeline Eksekusi:**

```
1. File dimuat (decorators.ts)
        ↓
2. TypeScript meng-compile ke JavaScript
        ↓
3. JavaScript men-definisikan class Boat
        ↓
4. Decorator dijalankan ← SATU-SATUNYA kali decorator jalan!
        ↓
5. Class definition selesai
        ↓
6. (Belum ada instance yang dibuat)
        ↓
7. Jika nanti ada: const boat = new Boat()
        ↓
   Decorator TIDAK akan jalan lagi
```

### Visualisasi Bukti

```
File decorators.ts
┌─────────────────────────────────────────┐
│  // TIDAK ADA instance yang dibuat!     │
│                                          │
│  class Boat {                            │
│    @testDecorator                       │
│    pilot() { ... }                       │
│  }                                       │
│                                          │
│  // Tidak ada kode: new Boat()          │
└─────────────────────────────────────────┘
          ↓
Tetapi saat di-run:
          ↓
   Console.log MUNCUL!
   
Artinya: decorator jalan walau tanpa instance!
```

---

## 5. TypeScript Playground: Melihat Hasil Compile

### Compile Output - __decorate Function

Instructor mempaste code ke TypeScript playground untuk melihat hasil compile:

**Original Code (TypeScript):**
```typescript
function testDecorator(target: any, key: string): void {
  console.log("Target:", target);
  console.log("Key:", key);
}

class Boat {
  color: string;

  @testDecorator
  pilot(): void {
    console.log("swish");
  }

  get formattedColor(): string {
    return `This boat color is ${this.color}`;
  }
}
```

**Compiled Output (JavaScript):**
```javascript
var __decorate = (this && this.__decorate) || function (decorators, target, key, desc) {
    // ... implementation
};

var Boat = /** @class */ (function () {
    function Boat() {
    }
    Boat.prototype.pilot = function () {
        console.log("swish");
    };
    __decorate([
        testDecorator
    ], Boat.prototype, "pilot", null);
    return Boat;
}());
```

### Visualisasi __decorate Function

```
┌─────────────────────────────────────────────────────────────┐
│              TYPESCRIPT COMPILE PROCESS                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  TypeScript Code                                             │
│  ────────────────                                           │
│  @testDecorator                                             │
│  pilot() { ... }                                            │
│            ↓                                                 │
│            │                                                 │
│            │ TypeScript Compiler                            │
│            ↓                                                 │
│  JavaScript Code                                            │
│  ────────────────                                           │
│  1. Definisikan pilot method di prototype                    │
│  2. Panggil __decorate(                                     │
│       [testDecorator],  ← Array decorators                   │
│       Boat.prototype,    ← target                            │
│       "pilot",            ← key                              │
│       null                ← property descriptor              │
│     )                                                       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. Simplified __decorate Function

Instructor meng-copy `__decorate` function dan menghapus "extra fluff":

### Original __decorate (TypeScript Generated)

```javascript
var __decorate = (this && this.__decorate) || function (decorators, target, key, desc) {
    var c = arguments.length,
        r = c < 3 ? target : desc === null ? desc = Object.getOwnPropertyDescriptor(target, key) : desc,
        d;
    if (typeof Reflect === "object" && typeof Reflect.decorate === "function") 
        r = Reflect.decorate(decorators, target, key, desc);
    else
        for (var i = decorators.length - 1; i >= 0; i--)
            if (d = decorators[i]) r = (c < 3 ? d(r) : c > 3 ? d(target, key, r) : d(target, key)) || r;
    return c > 3 && r && Object.defineProperty(target, key, r), r;
};
```

### Simplified Version (Bare Minimum)

```javascript
function decorate(decorators, target, key) {
  // 1. Get property descriptor
  const descriptor = Object.getOwnPropertyDescriptor(target, key);
  
  // 2. Loop through all decorators
  decorators.forEach(decorator => {
    // 3. Call each decorator
    decorator(target, key, descriptor);
  });
}
```

**Penjelasan Simplified:**

| Step | Code | Penjelasan |
|------|------|------------|
| 1 | `Object.getOwnPropertyDescriptor(target, key)` | Ambil descriptor dari property |
| 2 | `decorators.forEach(...)` | Loop setiap decorator di array |
| 3 | `decorator(target, key, descriptor)` | Panggil decorator dengan 3 arguments |

### Visualisasi Flow __decorate

```
__decorate([
  testDecorator  ← decorators array
], Boat.prototype, "pilot", null)
        ↓
┌─────────────────────────────────────────┐
│  1. Get descriptor dari pilot           │
│     Object.getOwnPropertyDescriptor(     │
│       Boat.prototype,                   │
│       "pilot"                           │
│     )                                  │
└─────────────────────────────────────────┘
        ↓
┌─────────────────────────────────────────┐
│  2. Loop decorators                     │
│     for (decorator of decorators) {     │
│       decorator(                        │
│         Boat.prototype,  ← target       │
│         "pilot",          ← key         │
│         descriptor        ← descriptor  │
│       )                                │
│     }                                  │
└─────────────────────────────────────────┘
        ↓
┌─────────────────────────────────────────┐
│  3. testDecorator dipanggil             │
│     Console.log muncul!                 │
└─────────────────────────────────────────┘
```

---

## 7. Decorator Hanyalah Syntactic Sugar

> "All this decorator stuff is really just syntactic sugar. That's it."

### Membuktikan: Manual Decorator Execution

Kita bisa menghapus decorator syntax dan memanggilnya secara manual:

**Tanpa Decorator Syntax:**
```typescript
class Boat {
  color: string;

  pilot(): void {
    console.log("swish");
  }

  get formattedColor(): string {
    return `This boat color is ${this.color}`;
  }
}

// Panggil decorator secara manual
testDecorator(Boat.prototype, "pilot");
```

**Output: SAMA PERSIS!**
```javascript
Target: Boat {}
Key: pilot
```

### Visualisasi Perbandingan

```
┌─────────────────────────────────────────────────────────────┐
│        DENGAN vs TANPA Decorator Syntax                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  DENGAN @ Decorator           TANPA @ Decorator             │
│  ────────────────────         ────────────────────          │
│  class Boat {                 class Boat {                   │
│    @testDecorator               pilot() { ... }             │
│    pilot() { ... }              }                           │
│  }                              testDecorator(              │
│                                 Boat.prototype,             │
│                                 "pilot"                     │
│                               );                            │
│                                                              │
│  Output: SAMA                   Output: SAMA                │
│  Target: Boat {}               Target: Boat {}              │
│  Key: pilot                    Key: pilot                   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 8. Real Question: Kenapa Kita Peduli?

> "Understanding the mechanics here, not so bad. The real question is why do we care about using decorators at all?"

### Yang Sudah Kita Pahami:

✅ **Mechanics** - Bagaimana decorator bekerja di belakang layar
✅ **Arguments** - Apa itu target, key, dan descriptor
✅ **Execution** - Kapan decorator dijalankan
✅ **Syntactic Sugar** - Decorator hanyalah shortcut untuk memanggil function

### Pertanyaan Besar:

❓ **Kenapa kita mau pakai decorator?**
❓ **Apa yang bisa kita lakukan dengan decorator?**
❓ **Use case nyata di aplikasi nyata?**

---

## 9. Kesimpulan Bagian 2

**Yang Kita Pelajari:**

✅ **Decorator Arguments** - `target` (prototype), `key` (string), `descriptor` (object)
✅ **Prototype vs Property** - Prototype berisi methods/accessors, properties di constructor
✅ **Execution Timing** - Hanya jalan SATU KALI saat class definition
✅ **__decorate Function** - TypeScript compile decorator menjadi function manual
✅ **Simplified Implementation** - Decorator hanyalah loop yang memanggil function
✅ **Syntactic Sugar** - Bisa panggil decorator manual tanpa `@` syntax
✅ **Output Analysis** - Memahami console.log dari decorator

**Visualisasi Big Picture:**

```
┌─────────────────────────────────────────────────────────────┐
│           DECORATOR MECHANICS COMPLETE                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  TypeScript Code                                             │
│  ────────────────                                           │
│  @testDecorator                                             │
│  pilot() { ... }                                            │
│            ↓                                                 │
│  Compiler Output                                            │
│  ────────────────                                           │
│  __decorate([testDecorator], prototype, "pilot", null)     │
│            ↓                                                 │
│  Runtime Execution                                          │
│  ────────────────                                           │
│  testDecorator(Boat.prototype, "pilot", descriptor)        │
│            ↓                                                 │
│  Console Output                                             │
│  ────────────────                                           │
│  Target: Boat {}                                            │
│  Key: pilot                                                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 10. Preview Bagian Selanjutnya

Di bagian selanjutnya, kita akan mempelajari:
- 🔍 **Apa yang bisa kita lakukan dengan decorator?**
- 🔍 **Use case nyata: Logging, Validation, Binding**
- 🔨 **Membuat decorator yang berguna**
- 🔨 **Property descriptor dan cara memodifikasinya**
- 🔨 **Contoh implementasi decorator yang powerful

**Sampai jumpa di part 3! 🚀**

---

## Referensi Tambahan

- [Object.defineProperty() - MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty)
- [Object.getOwnPropertyDescriptor() - MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/getOwnPropertyDescriptor)
- [TypeScript Decorators Handbook](https://www.typescriptlang.org/docs/handbook/decorators)

---

**Catatan Penulis:** Bagian ini fokus pada pemahaman mechanics decorator. Instructor membuktikan bahwa decorator hanyalah syntactic sugar untuk memanggil function dengan prototype dan key. Di bagian selanjutnya, kita akan melihat use case nyata dan implementasi yang berguna!
