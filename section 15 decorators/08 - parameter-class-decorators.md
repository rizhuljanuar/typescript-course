# Parameter & Class Decorators - Bagian 7

## 1. Inti Pembahasan (TL;DR)

Selain method dan property decorators, ada **3 lokasi lagi** untuk menggunakan decorators: **accessors**, **parameters**, dan **class definition**. Parameter decorator menerima 3 arguments: `target`, `key`, dan `parameterIndex`. Class decorator hanya menerima 1 argument: `constructor function` dari class tersebut. Static members juga bisa didekorasi dengan cara yang sama.

**Poin Penting:**
- Accessor decorator = method decorator (punya descriptor)
- Parameter decorator: tidak bisa memodifikasi value parameter
- Class decorator: menerima constructor function sebagai argument
- Static members: bisa didekorasi juga
- Syntax parameter decorator terlihat agak "weird"

---

## 2. Visualisasi Semua Lokasi Decorator

### Complete Decorator Locations Map

```
┌─────────────────────────────────────────────────────────────┐
│              ALL DECORATOR LOCATIONS                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  @classDecorator        ← CLASS DECORATOR                    │
│  class Boat {                                                │
│                                                              │
│    @propertyDecorator   ← PROPERTY DECORATOR                 │
│    color: string;                                            │
│                                                              │
│    @accessorDecorator   ← ACCESSOR DECORATOR                 │
│    get formattedColor() { ... }                             │
│                                                              │
│    @methodDecorator     ← METHOD DECORATOR                   │
│    pilot(@paramDecorator speed: string) {                   │
│           ↑                                                   │
│           └── PARAMETER DECORATOR                            │
│    }                                                          │
│                                                              │
│    @staticMethodDecorator  ← STATIC DECORATOR               │
│    static buildBoat() { ... }                               │
│  }                                                            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Timeline of All Decorator Types

```
1. Class definition dimulai
        ↓
2. @classDecorator dijalankan (boat constructor function)
        ↓
3. Static member decorators dijalankan
        ↓
4. Instance member decorators dijalankan:
   - Property decorators
   - Accessor decorators
   - Method decorators
   - Parameter decorators (dalam urutan parameter)
        ↓
5. Class definition selesai
```

---

## 3. Accessor Decorator

### Setup Accessor dengan Decorator

```typescript
// Test decorator (bisa dipakai ulang)
function testDecorator(
  target: any,
  key: string
) {
  console.log(`Decorator on ${key}`);
}

class Boat {
  @testDecorator
  color: string;  ← Property decorator

  @testDecorator
  get formattedColor(): string {  ← Accessor decorator
    return `This boat color is ${this.color}`;
  }

  @testDecorator
  pilot(): void {  ← Method decorator
    console.log("swish");
  }
}
```

### Output Console

```javascript
Decorator on color
Decorator on formattedColor
Decorator on pilot
```

### Visualisasi Accessor Decorator

```
┌─────────────────────────────────────────────────────────────┐
│          ACCESSOR DECORATOR = METHOD DECORATOR               │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Accessor decorator SAMA PERSIS dengan method decorator:     │
│  - Menerima 3 arguments (target, key, descriptor)           │
│  - Bisa memodifikasi descriptor                             │
│  - Bisa wrap get/set behavior                               │
│                                                              │
│  @testDecorator                                             │
│  get formattedColor() { ... }                               │
│            ↓                                                 │
│  testDecorator(Boat.prototype, "formattedColor", descriptor)│
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. Parameter Decorator

### Setup Method dengan Parameter

```typescript
// Parameter decorator definition
function parameterDecorator(
  target: any,      // Prototype of Boat
  key: string,      // Method name: "pilot"
  parameterIndex: number  // Index of parameter
) {
  console.log(`Method: ${key}, Parameter Index: ${parameterIndex}`);
}

class Boat {
  color: string;

  // Parameter decorator syntax
  pilot(
    @parameterDecorator speed: string,
    @parameterDecorator generateWake: boolean
  ): void {
    if (speed === "fast") {
      console.log("swish");
    } else {
      console.log("boat's not moving");
    }
    
    if (generateWake) {
      console.log("Generating wake!");
    }
  }
}
```

### Visualisasi Parameter Decorator Syntax

```
┌─────────────────────────────────────────────────────────────┐
│          PARAMETER DECORATOR SYNTAX                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  method(                                                     │
│    @decorator    ← Decorator sebelum parameter              │
│    paramName: type  ← Parameter definition                  │
│  ) { ... }                                                   │
│                                                              │
│  CONCRETE EXAMPLE:                                           │
│  pilot(                                                      │
│    @parameterDecorator  ← Parameter 0                        │
│    speed: string,                                           │
│    @parameterDecorator  ← Parameter 1                        │
│    generateWake: boolean                                    │
│  ): void { ... }                                            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Output Console

```javascript
Method: pilot, Parameter Index: 0
Method: pilot, Parameter Index: 1
```

### Parameter Decorator Arguments

| Argument | Type | Deskripsi | Contoh Value |
|----------|------|-----------|--------------|
| `target` | `any` | Prototype dari class | `Boat {}` |
| `key` | `string` | Nama method | `"pilot"` |
| `parameterIndex` | `number` | Index parameter (0-based) | `0`, `1`, `2` |

### Visualisasi Parameter Index

```
pilot(speed: string, generateWake: boolean)
  ↓       ↓              ↓
  ↓       ↓              └── Parameter Index: 1
  ↓       └── Parameter Index: 0
  └── Method key: "pilot"

Target: Boat.prototype
```

---

## 5. Parameter Decorator Signature

### Type Definition

```typescript
type ParameterDecorator = (
  target: Object,           // Prototype atau constructor
  propertyKey: string | symbol,  // Nama method
  parameterIndex: number    // Index parameter
) => void;
```

### Penting: Tidak Ada Descriptor

```
METHOD DECORATOR:
function methodDecorator(
  target: any,
  key: string,
  descriptor: PropertyDescriptor  ← Ada descriptor!
) { ... }

PARAMETER DECORATOR:
function parameterDecorator(
  target: any,
  key: string,
  parameterIndex: number  ← Tidak ada descriptor!
) { ... }
```

### Limitations Parameter Decorator

❌ **TIDAK BISA:**
- Mengubah value parameter
- Memvalidasi value parameter
- Mengganti parameter dengan yang lain

✅ **BISA:**
- Menandai parameter (metadata)
- Merekam parameter index
- Menyimpan validation rules untuk dipakai nanti

---

## 6. Use Case Parameter Decorator: Required Validation

### Setup Required Decorator

```typescript
// Simpan required parameter metadata
const requiredMetadataKey = Symbol("required");

function Required(
  target: any,
  key: string,
  parameterIndex: number
) {
  // Simpan metadata bahwa parameter ini required
  let requiredParams: number[] = 
    Reflect.getMetadata(requiredMetadataKey, target, key) || [];
  requiredParams.push(parameterIndex);
  Reflect.defineMetadata(requiredMetadataKey, requiredParams, target, key);
}

// Method decorator untuk validasi
function Validate(
  target: any,
  key: string,
  descriptor: PropertyDescriptor
) {
  const originalMethod = descriptor.value;

  descriptor.value = function (...args: any[]) {
    // Ambil required parameters metadata
    let requiredParams: number[] = 
      Reflect.getMetadata(requiredMetadataKey, target, key) || [];
    
    // Validasi semua required parameters
    requiredParams.forEach(index => {
      if (args[index] === undefined || args[index] === null) {
        throw new Error(
          `Parameter at index ${index} is required for method ${key}`
        );
      }
    });
    
    return originalMethod.apply(this, args);
  };
  
  return descriptor;
}
```

### Usage

```typescript
class UserService {
  @Validate
  createUser(
    @Required username: string,
    @Required email: string,
    age?: number  ← Not required
  ) {
    console.log(`Creating user: ${username} (${email})`);
    if (age !== undefined) {
      console.log(`Age: ${age}`);
    }
  }
}

const userService = new UserService();

// ✅ Works
userService.createUser("john", "john@example.com", 30);

// ❌ Error: Missing required parameter
userService.createUser("john");  // Error: Parameter at index 1 is required

// ❌ Error: Missing required parameter
userService.createUser(undefined, "john@example.com");  // Error: Parameter at index 0 is required
```

### Visualisasi Flow

```
┌─────────────────────────────────────────────────────────────┐
│          PARAMETER VALIDATION FLOW                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. Class definition                                        │
│     @Required on username (index 0)                         │
│     @Required on email (index 1)                            │
│     → Metadata tersimpan: [0, 1]                            │
│            ↓                                                 │
│  2. Method dipanggil                                        │
│     createUser("john", "john@example.com", 30)             │
│            ↓                                                 │
│  3. @Validate decorator dijalankan                          │
│     Ambil metadata: [0, 1]                                  │
│            ↓                                                 │
│  4. Validasi parameters                                     │
│     args[0] = "john" ✅                                      │
│     args[1] = "john@example.com" ✅                         │
│            ↓                                                 │
│  5. Original method dijalankan                              │
│     Console.log output                                      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 7. Class Decorator

### Setup Class Decorator

```typescript
// Class decorator definition
function classDecorator(
  constructor: Function  // Constructor function dari Boat
) {
  console.log("Class decorator received:", constructor.name);
}

@classDecorator  ← Ditaruh di atas class
class Boat {
  color: string;

  constructor(color: string) {
    this.color = color;
  }

  pilot(): void {
    console.log("swish");
  }
}
```

### Output Console

```javascript
Class decorator received: Boat
```

### Visualisasi Class Decorator

```
┌─────────────────────────────────────────────────────────────┐
│              CLASS DECORATOR ARGUMENT                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  @classDecorator                                             │
│  class Boat {                                                │
│    color: string;                                           │
│    constructor(color: string) { ... }                       │
│  }                                                           │
│            ↓                                                 │
│  classDecorator(Boat constructor function)                  │
│            ↓                                                 │
│  Function Boat() {                                          │
│    this.color = color;                                      │
│  }                                                           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Class Decorator Signature

```typescript
type ClassDecorator = <TFunction extends Function>(
  target: TFunction
) => TFunction | void;
```

### Type Annotation Options

```typescript
// Option 1: Generic Function type
function classDecorator(
  constructor: Function
) { ... }

// Option 2: typeof ClassName
function classDecorator(
  constructor: typeof Boat  ← Constructor function type
) { ... }

// Option 3: Any
function classDecorator(
  constructor: any  ← Most flexible
) { ... }
```

---

## 8. Class Decorator: Modifying Constructor

### Example: Singleton Pattern

```typescript
function Singleton<T extends { new(...args: any[]): {} }>(
  constructor: T
) {
  let instance: any;
  
  return class extends constructor {
    constructor(...args: any[]) {
      if (instance) {
        return instance;
      }
      super(...args);
      instance = this;
    }
  };
}

@Singleton
class Database {
  private data: string[] = [];

  addRecord(record: string) {
    this.data.push(record);
    console.log("Record added:", record);
  }

  getRecords() {
    return this.data;
  }
}

// Test singleton
const db1 = new Database();
db1.addRecord("Record 1");

const db2 = new Database();
db2.addRecord("Record 2");

console.log("Same instance?", db1 === db2);  // true
console.log("Records:", db2.getRecords());  // ["Record 1", "Record 2"]
```

### Visualisasi Singleton Pattern

```
┌─────────────────────────────────────────────────────────────┐
│              SINGLETON CLASS DECORATOR                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  new Database()  ← Pertama kali                             │
│        ↓                                                      │
│  instance = null                                            │
│        ↓                                                      │
│  Create new instance                                         │
│  instance = this                                            │
│        ↓                                                      │
│  Return instance                                            │
│                                                              │
│  new Database()  ← Kedua kali                               │
│        ↓                                                      │
│  instance exists!                                           │
│        ↓                                                      │
│  Return existing instance                                   │
│        ↓                                                      │
│  db1 === db2  → true                                        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 9. Static Member Decorators

### Static Methods, Properties, Accessors

```typescript
// Static method decorator
function staticMethodDecorator(
  target: any,  // Constructor function, not prototype!
  key: string,
  descriptor: PropertyDescriptor
) {
  console.log(`Static method decorator on ${key}`);
}

// Static property decorator
function staticPropertyDecorator(
  target: any,  // Constructor function
  key: string
) {
  console.log(`Static property decorator on ${key}`);
}

class Boat {
  @staticPropertyDecorator
  static boatCount: number = 0;

  color: string;

  constructor(color: string) {
    this.color = color;
    Boat.boatCount++;
  }

  @staticMethodDecorator
  static getBoatCount(): number {
    return Boat.boatCount;
  }
}

// Test
const boat1 = new Boat("blue");
const boat2 = new Boat("red");
console.log("Total boats:", Boat.getBoatCount());  // 2
```

### Output Console

```javascript
Static property decorator on boatCount
Static method decorator on getBoatCount
Total boats: 2
```

### Visualisasi Static vs Instance

```
┌─────────────────────────────────────────────────────────────┐
│          STATIC vs INSTANCE DECORATORS                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  INSTANCE DECORATORS:                                        │
│  - target = prototype                                       │
│  - Di-run untuk setiap instance method/property             │
│                                                              │
│  STATIC DECORATORS:                                          │
│  - target = constructor function                            │
│  - Di-run sekali untuk static member                        │
│                                                              │
│  class Boat {                                                │
│    @instancePropDecor                                       │
│    color: string;  ← Instance property                      │
│                                                              │
│    @staticPropDecor                                         │
│    static count: number;  ← Static property                 │
│  }                                                           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 10. Perbandingan Semua Decorator Types

### Complete Comparison Table

| Decorator Type | Target | Arguments | Has Descriptor? | Use Cases |
|----------------|--------|-----------|-----------------|-----------|
| **Class** | Constructor function | `constructor: Function` | N/A | Singleton, mixins, metadata |
| **Method** | Prototype | `target, key, descriptor` | ✅ Yes | Logging, binding, validation |
| **Property** | Prototype | `target, key` | ❌ No | Metadata, marking |
| **Accessor** | Prototype | `target, key, descriptor` | ✅ Yes | Validation, computed props |
| **Parameter** | Prototype | `target, key, parameterIndex` | ❌ No | Required validation, DI |
| **Static Method** | Constructor | `target, key, descriptor` | ✅ Yes | Static logging, caching |
| **Static Property** | Constructor | `target, key` | ❌ No | Static metadata |
| **Static Accessor** | Constructor | `target, key, descriptor` | ✅ Yes | Static validation |

### Visualisasi Arguments

```
CLASS DECORATOR:
─────────────────
constructor (Function)

METHOD/ACCESSOR DECORATOR:
───────────────────────────
target (Prototype) + key (string) + descriptor (PropertyDescriptor)

PROPERTY/STATIC PROPERTY DECORATOR:
────────────────────────────────────
target (Prototype/Constructor) + key (string)

PARAMETER DECORATOR:
────────────────────
target (Prototype) + key (string) + parameterIndex (number)
```

---

## 11. Syntax Formatting Tips

### Parameter Decorator Line Length

```typescript
// ❌ Terlalu panjang satu baris
pilot(@parameterDecorator speed: string, @parameterDecorator generateWake: boolean): void { }

// ✅ Multi-line untuk readability
pilot(
  @parameterDecorator speed: string,
  @parameterDecorator generateWake: boolean
): void { }

// ✅ Atau pisah definisinya
class Boat {
  pilot(
    @parameterDecorator
    speed: string,
    
    @parameterDecorator
    generateWake: boolean
  ): void {
    // ...
  }
}
```

### Multiple Decorators

```typescript
// Multiple decorators pada parameter
pilot(
  @Required
  @ValidateString
  speed: string
): void { }

// Multiple decorators pada method
@logError
@measureTime
pilot(speed: string): void { }

// Multiple decorators pada class
@Singleton
@Component({ selector: 'boat' })
class Boat { }
```

---

## 12. Real-World Examples

### Angular: Component & Dependency Injection

```typescript
// Class decorator
@Component({
  selector: 'app-boat',
  template: '<div>Boat Component</div>'
})
class BoatComponent {
  // Parameter decorator (DI)
  constructor(
    @Inject(BoatService) private boatService: BoatService
  ) { }
}
```

### NestJS: Controller & Validation

```typescript
// Class decorator
@Controller('boats')
class BoatController {
  // Method decorator
  @Get()
  findAll() { }

  // Parameter decorator
  @Post()
  create(
    @Body() createBoatDto: CreateBoatDto,
    @Param('id') id: string
  ) { }
}
```

### TypeORM: Entity & Columns

```typescript
// Class decorator
@Entity('boats')
class Boat {
  // Property decorator
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  color: string;

  // Method decorator
  @BeforeInsert()
  validate() { }
}
```

---

## 13. Kesimpulan Bagian 7

**Yang Kita Pelajari:**

✅ **Accessor Decorator** - Sama dengan method decorator (punya descriptor)
✅ **Parameter Decorator** - 3 arguments: target, key, parameterIndex
✅ **Parameter Index** - 0-based index untuk setiap parameter
✅ **Parameter Syntax** - `@decorator paramName: type`
✅ **Parameter Limitations** - Tidak bisa mengubah value parameter
✅ **Class Decorator** - Menerima constructor function
✅ **Static Decorators** - Bisa diterapkan ke static members
✅ **Complete Comparison** - Tabel semua decorator types
✅ **Real Examples** - Angular, NestJS, TypeORM patterns
✅ **Formatting Tips** - Cara format multi-line decorators

**Visualisasi Big Picture:**

```
┌─────────────────────────────────────────────────────────────┐
│          ALL DECORATOR TYPES SUMMARY                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  CLASS LEVEL:                                                │
│  @decorator                                                  │
│  class MyClass { }                                           │
│                                                              │
│  MEMBER LEVEL:                                               │
│  class MyClass {                                             │
│    @decorator prop: type;     ← Property                    │
│    @decorator get prop() { }   ← Accessor                   │
│    @decorator method() { }     ← Method                      │
│    static @decorator prop;    ← Static property             │
│    static @decorator method() ← Static method               │
│                                                              │
│    method(                                                   │
│      @decorator param: type   ← Parameter                   │
│    ) { }                                                     │
│  }                                                           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 14. Preview Bagian Selanjutnya

Di bagian selanjutnya, kita akan mempelajari:
- 🔨 **Practical Examples with Express** - Menggunakan decorators di Express app
- 🔨 **Middleware Decorators** - Creating decorators for Express middleware
- 🔨 **Route Decorators** - Decorating routes in Express
- 🔨 **Real Implementation** - Building complete solution with decorators
- 🔨 **Best Practices** - Production-ready decorator patterns

**Sampai jumpa di part 8! 🚀**

---

## Referensi Tambahan

- [TypeScript Decorator Handbook](https://www.typescriptlang.org/docs/handbook/decorators)
- [Decorator Types Reference](https://www.typescriptlang.org/docs/handbook/decorators#decorator-composition)
- [Parameter Decorators](https://www.typescriptlang.org/docs/handbook/decorators#parameter-decorators)
- [Class Decorators](https://www.typescriptlang.org/docs/handbook/decorators#class-decorators)

---

**Catatan Penulis:** Kita telah melihat semua lokasi dan jenis decorators di TypeScript! Dari class level sampai parameter level. Meskipun beberapa decorator types (seperti parameter decorator) terlihat "weird" secara syntax, mereka sangat powerful di framework modern seperti Angular, NestJS, dan TypeORM. Di bagian selanjutnya, kita akan mengaplikasikan semua pengetahuan ini ke Express app!
