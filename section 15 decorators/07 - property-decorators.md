# Property Decorators - Bagian 6

## 1. Inti Pembahasan (TL;DR)

**Property Decorators** memiliki **limitasi besar** dibanding method decorators. Property decorator hanya bisa mengetahui **keberadaan property** (dari `key`), tapi **TIDAK BISA** mengakses atau memodifikasi value property-nya. Ini karena decorator dijalankan saat class definition, bukan saat instance dibuat, dan instance properties (seperti string, number, array) ditaruh di constructor, bukan di prototype.

**Poin Penting:**
- Property decorator hanya menerima 2 arguments: `target` dan `key`
- TIDAK ada property descriptor sebagai argument ketiga
- Tidak bisa membaca atau mengubah value property
- Hanya berguna untuk metadata atau untuk menandai property
- Di-run saat class definition, sebelum instance ada

---

## 2. Visualisasi Property Decorator Limitations

### Property vs Method di Prototype

```
┌─────────────────────────────────────────────────────────────┐
│           PROTOTYPE vs INSTANCE PROPERTIES                   │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  PROTOTYPE (target)                                          │
│  ────────────────────                                       │
│  {                                                            │
│    pilot: [Function],        ← Method di prototype          │
│    formattedColor: [Getter]  ← Accessor di prototype         │
│  }                                                            │
│                                                              │
│  CONSTRUCTOR (instance properties)                           │
│  ────────────────────────────────                           │
│  {                                                            │
│    this.color = value;       ← Property di constructor       │
│  }                                                            │
│                                                              │
│  DECORATOR MENERIMA:                                         │
│  - target = prototype (TIDAK termasuk color property)        │
│  - key = "color"                                             │
│                                                              │
│  DECORATOR TIDAK BISA:                                       │
│  - Mengakses value property                                  │
│  - Mengubah value property                                   │
│  - Membaca dari instance (belum ada saat decorator dijalankan)│
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Timeline: Property Decorator Execution

```
1. Class Boat didefinisikan
        ↓
2. @testDecorator dijalankan ← Property decorator di-run di sini
        ↓
3. Constructor dibuat
        ↓
4. (Instance belum dibuat!)
        ↓
5. const boat = new Boat() ← Baru sekarang instance dibuat
        ↓
6. boat.color = "blue" ← Property value diassign di sini

MASALAH: Decorator jalan di step 2, tapi value baru ada di step 6!
```

---

## 3. Setup: Property Decorator

### Class dengan Property Decorator

```typescript
function testDecorator(
  target: any,
  key: string
) {
  console.log("Target:", target);
  console.log("Key:", key);
  // Mencoba mengakses property value?
  console.log("Value:", target[key]);  // ❌ undefined
  console.log("Direct:", target.color); // ❌ undefined
}

class Boat {
  @testDecorator
  color: string;  ← Property decorator di sini

  @logError("Pilot error!")
  pilot(): void {
    console.log("swish");
  }

  get formattedColor(): string {
    return `This boat color is ${this.color}`;
  }
}
```

### Visualisasi Structure

```
Boat Class
├── @testDecorator
│   └── color: string  ← Property decorator
├── @logError
│   └── pilot()       ← Method decorator
└── formattedColor()  ← Accessor decorator
```

---

## 4. Property Decorator Signature

### Arguments untuk Property Decorator

```typescript
type PropertyDecorator = (
  target: any,      // Object (prototype atau constructor)
  key: string       // Nama property
) => void;
```

### Perbedaan dengan Method Decorator

| Aspect | Property Decorator | Method Decorator |
|--------|-------------------|------------------|
| **Arguments** | 2 (`target`, `key`) | 3 (`target`, `key`, `descriptor`) |
| **Descriptor** | ❌ Tidak ada | ✅ Ada `PropertyDescriptor` |
| **Can modify value** | ❌ Tidak bisa | ✅ Bisa via `descriptor.value` |
| **Can wrap function** | ❌ Tidak relevan | ✅ Bisa wrap method |
| **Use case** | Metadata, marking | Wrapping, logging, validation |

### Visualisasi Perbedaan Arguments

```
METHOD DECORATOR:
function methodDecorator(
  target: any,
  key: string,
  descriptor: PropertyDescriptor  ← Ada descriptor!
) { ... }

PROPERTY DECORATOR:
function propertyDecorator(
  target: any,
  key: string
  // ❌ Tidak ada descriptor!
) { ... }
```

---

## 5. Eksperimen: Mencoba Mengakses Property Value

### Experiment 1: target[key]

```typescript
function testDecorator(
  target: any,
  key: string
) {
  console.log("Attempting to access property value...");
  console.log("target[key]:", target[key]);  // undefined
}
```

**Output:**
```javascript
Target: Boat {}
Key: color
target[key]: undefined
```

### Experiment 2: Direct Access

```typescript
function testDecorator(
  target: any,
  key: string
) {
  console.log("Attempting direct access...");
  console.log("target.color:", target.color);  // undefined
}
```

**Output:**
```javascript
Target: Boat {}
Key: color
target.color: undefined
```

### Experiment 3: Log Target Structure

```typescript
function testDecorator(
  target: any,
  key: string
) {
  console.log("Target keys:", Object.keys(target));
  console.log("Target:", JSON.stringify(target, null, 2));
}
```

**Output:**
```javascript
Target keys: []
Target: {}
```

### Visualisasi Hasil Eksperimen

```
┌─────────────────────────────────────────────────────────────┐
│          PROPERTY DECORATOR EXPERIMENTS                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ATTEMPT 1: target[key]                                     │
│  ──────────────────────                                     │
│  testDecorator(Boat.prototype, "color")                     │
│  Boat.prototype["color"]  → undefined ❌                     │
│                                                              │
│  ATTEMPT 2: target.color                                     │
│  ──────────────────────                                     │
│  Boat.prototype.color  → undefined ❌                        │
│                                                              │
│  ATTEMPT 3: Object.keys(target)                              │
│  ────────────────────────                                   │
│  Object.keys(Boat.prototype)  → [] ❌                        │
│                                                              │
│  KESIMPULAN: Property color tidak ada di prototype!         │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. Kenapa Tidak Bisa Mengakses Property?

### Alasan 1: Decorator Di-run Terlalu Awal

```
TIMELINE:
─────────

1. TypeScript compiles file
        ↓
2. JavaScript runs
        ↓
3. Class Boat definition starts
        ↓
4. @testDecorator is EXECUTED ← Decorator jalan di sini
        ↓
5. Class Boat definition completes
        ↓
6. Boat constructor function created
        ↓
7. const boat = new Boat() ← Instance dibuat di sini
        ↓
8. boat.color = "blue" ← Value diassign di sini

PROBLEM: Decorator run di step 4, value baru ada di step 8!
```

### Alasan 2: Property Ada di Constructor, Bukan Prototype

**Compile Output:**

```typescript
// TypeScript
class Boat {
  color: string;
}

// Compiled JavaScript
var Boat = /** @class */ (function () {
  function Boat() {
    this.color = undefined;  ← Property di constructor!
  }
  return Boat;
}());
```

### Visualisasi Compiler Output

```
TypeScript:
───────────
class Boat {
  @testDecorator
  color: string;
}

           ↓ TypeScript Compiler

JavaScript:
───────────
var Boat = (function () {
  function Boat() {
    this.color = undefined;  ← Property initialization di sini
  }
  
  // Decorator dijalankan untuk "color" key
  __decorate([
    testDecorator
  ], Boat.prototype, "color", null);  ← Target = prototype, not instance!
  
  return Boat;
}());
```

---

## 7. Apa yang Bisa Dilakukan Property Decorator?

### ✅ BISA: Menandai Property untuk Metadata

```typescript
// Mark property as required
const requiredMetadata = Symbol("required");

function Required(
  target: any,
  key: string
) {
  // Simpan metadata bahwa property ini required
  let requiredProps: string[] = Reflect.getMetadata(requiredMetadata, target) || [];
  requiredProps.push(key);
  Reflect.defineMetadata(requiredMetadata, requiredProps, target);
}

class User {
  @Required
  username: string;

  @Required
  email: string;
  
  age?: number;  ← Not required
}

// Cek required properties
const required = Reflect.getMetadata(requiredMetadata, User.prototype);
console.log("Required properties:", required);  // ["username", "email"]
```

### ✅ BISA: Membuat Validation Metadata

```typescript
const validationMetadata = Symbol("validation");

function Validate(regex: RegExp) {
  return function (target: any, key: string) {
    // Simpan validation rule
    let validations = Reflect.getMetadata(validationMetadata, target) || {};
    validations[key] = regex;
    Reflect.defineMetadata(validationMetadata, validations, target);
  };
}

class User {
  @Validate(/^[a-z0-9]+$/i)
  username: string;

  @Validate(/^[^\s@]+@[^\s@]+\.[^\s@]+$/)
  email: string;
}

// Gunakan metadata untuk validation
function validateObject(obj: any): boolean {
  const validations = Reflect.getMetadata(validationMetadata, obj.constructor.prototype);
  
  for (let key in validations) {
    const regex = validations[key];
    if (!regex.test(obj[key])) {
      console.error(`Invalid ${key}: ${obj[key]}`);
      return false;
    }
  }
  return true;
}

const user = new User();
user.username = "john123";
user.email = "john@example.com";
console.log("Valid:", validateObject(user));  // true
```

### ✅ BISA: Type Mapping untuk Serialization

```typescript
const typeMetadata = Symbol("type");

function Type(type: string) {
  return function (target: any, key: string) {
    let types = Reflect.getMetadata(typeMetadata, target) || {};
    types[key] = type;
    Reflect.defineMetadata(typeMetadata, types, target);
  };
}

class User {
  @Type("string")
  username: string;

  @Type("number")
  age: number;

  @Type("boolean")
  isActive: boolean;
}

// Serialize dengan type info
function serialize(obj: any): string {
  const types = Reflect.getMetadata(typeMetadata, obj.constructor.prototype);
  const result: any = {};
  
  for (let key in obj) {
    result[key] = {
      value: obj[key],
      type: types[key] || "unknown"
    };
  }
  
  return JSON.stringify(result, null, 2);
}

const user = new User();
user.username = "John";
user.age = 30;
user.isActive = true;

console.log(serialize(user));
```

**Output:**
```json
{
  "username": {
    "value": "John",
    "type": "string"
  },
  "age": {
    "value": 30,
    "type": "number"
  },
  "isActive": {
    "value": true,
    "type": "boolean"
  }
}
```

---

## 8. Apa yang TIDAK Bisa Dilakukan Property Decorator?

### ❌ TIDAK BISA: Mengubah Value Secara Langsung

```typescript
function DoubleValue(
  target: any,
  key: string
) {
  // ❌ Ini TIDAK akan bekerja!
  target[key] = target[key] * 2;  // undefined * 2 = NaN
}

class Calculator {
  @DoubleValue
  value: number = 5;  // Akan tetap 5, bukan 10
}
```

### ❌ TIDAK BISA: Mengakses Instance Properties

```typescript
function LogValue(
  target: any,
  key: string
) {
  // ❌ Instance belum ada saat decorator dijalankan
  console.log(`Property ${key} has value: ${target[key]}`);  // undefined
}

class Example {
  @LogValue
  data: string = "Hello";  // Tidak bisa log "Hello"
}
```

### ❌ TIDAK BISA: Validasi Runtime pada Definition

```typescript
function Positive(
  target: any,
  key: string
) {
  // ❌ Tidak bisa validasi value saat definition
  if (target[key] < 0) {  // undefined < 0 = false
    throw new Error("Value must be positive");
  }
}

class BankAccount {
  @Positive
  balance: number = 1000;  // Validasi tidak bekerja di sini
}
```

---

## 9. Workaround: Menggunakan Accessor Property

### Solusi: Gunakan Getter/Setter

```typescript
function LogChanges(
  target: any,
  key: string,
  descriptor: PropertyDescriptor
) {
  const originalGetter = descriptor.get;
  const originalSetter = descriptor.set;

  descriptor.get = function () {
    const value = originalGetter?.call(this);
    console.log(`Getting ${key}: ${value}`);
    return value;
  };

  descriptor.set = function (value: any) {
    console.log(`Setting ${key} to ${value}`);
    originalSetter?.call(this, value);
  };
}

class Boat {
  private _color: string;

  @LogChanges
  get color(): string {
    return this._color;
  }

  set color(value: string) {
    this._color = value;
  }
}

const boat = new Boat();
boat.color = "blue";  // Log: "Setting color to blue"
console.log(boat.color);  // Log: "Getting color: blue"
```

### Visualisasi Accessor vs Property

```
PROPERTY (Limited):
────────────────────
class Boat {
  @decorator
  color: string;  ← Tidak bisa monitor changes
}

ACCESSOR (More Control):
────────────────────────
class Boat {
  private _color: string;
  
  @decorator
  get color() { ... }  ← Bisa monitor get/set
  set color(value) { ... }
}
```

---

## 10. Best Practices untuk Property Decorators

### ✅ DO's

1. **Gunakan untuk Metadata**
   ```typescript
   @Required
   @ValidateEmail
   username: string;
   ```

2. **Gunakan Reflect Metadata**
   ```typescript
   Reflect.defineMetadata(key, value, target);
   ```

3. **Kombinasikan dengan Method Decorator**
   ```typescript
   class User {
     @Required  ← Property decorator untuk marking
     username: string;
     
     @Validate  ← Method decorator untuk validation
     save() { ... }
   }
   ```

### ❌ DON'Ts

1. **Jangan Coba Akses Value**
   ```typescript
   // ❌ Tidak akan bekerja
   console.log(target[key]);
   ```

2. **Jangan Coba Modifikasi Value**
   ```typescript
   // ❌ Tidak akan bekerja
   target[key] = newValue;
   ```

3. **Jangan Gunakan untuk Validasi Runtime**
   ```typescript
   // ❌ Validasi tidak bekerja di definition time
   @Positive
   balance: number = 100;
   ```

---

## 11. Kesimpulan Bagian 6

**Yang Kita Pelajari:**

✅ **Property Decorator Limitations** - Hanya menerima 2 arguments, tidak ada descriptor
✅ **Tidak Bisa Akses Value** - Property tidak ada di prototype saat decorator dijalankan
✅ **Timeline Execution** - Decorator run saat class definition, sebelum instance dibuat
✅ **Prototype vs Constructor** - Instance properties di constructor, methods di prototype
✅ **Hanya Bisa untuk Metadata** - Marking property, bukan memodifikasi value
✅ **Use Cases Nyata** - Required fields, validation rules, type mapping
✅ **Workaround** - Gunakan accessor (getter/setter) untuk lebih banyak kontrol
✅ **Best Practices** - DO's dan DON'Ts untuk property decorators

**Visualisasi Big Picture:**

```
┌─────────────────────────────────────────────────────────────┐
│          PROPERTY DECORATOR LIMITATIONS                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  WHAT YOU GET:                                              │
│  - target (prototype)                                        │
│  - key (property name)                                       │
│                                                              │
│  WHAT YOU DON'T GET:                                        │
│  - Property value ❌                                         │
│  - Property descriptor ❌                                    │
│  - Instance access ❌                                        │
│                                                              │
│  WHAT YOU CAN DO:                                           │
│  - Mark metadata ✅                                          │
│  - Store validation rules ✅                                 │
│  - Track property names ✅                                   │
│                                                              │
│  WHAT YOU CANNOT DO:                                        │
│  - Read property value ❌                                    │
│  - Modify property value ❌                                  │
│  - Wrap property behavior ❌                                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 12. Preview Bagian Selanjutnya

Di bagian selanjutnya, kita akan mempelajari:
- 🔨 **Parameter Decorators** - Decorator untuk function parameters
- 🔨 **Class Decorators** - Decorator untuk seluruh class
- 🔨 **Accessor Decorators** - Decorator untuk getters/setters
- 🔨 **Multiple Decorators** - Stack multiple decorators
- 🔨 **Real-world Examples** - Framework examples (Angular, NestJS, TypeORM)

**Sampai jumpa di part 7! 🚀**

---

## Referensi Tambahan

- [TypeScript Property Decorators](https://www.typescriptlang.org/docs/handbook/decorators#property-decorators)
- [Reflect Metadata API](https://github.com/rbuckton/reflect-metadata)
- [Decorator Metadata](https://www.typescriptlang.org/docs/handbook/decorators#metadata)
- [Class Transformer (TypeORM)](https://github.com/typeorm/typeorm/blob/master/docs/decorator-reference.md)

---

**Catatan Penulis:** Property decorators memiliki keterbatasan besar, tapi masih sangat berguna untuk metadata dan framework seperti TypeORM, Angular, dan NestJS. Kunci untuk memahaminya adalah menyadari bahwa decorator dijalankan pada class definition time, bukan runtime. Di bagian selanjutnya, kita akan lihat decorator types lain yang lebih powerful!
