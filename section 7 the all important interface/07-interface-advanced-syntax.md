# Advanced Syntax Interface - Complex Types & Functions

## 1. Inti Pembahasan (TL;DR)

Interface **TIDAK terbatas** pada primitive types (string, number, boolean). Bisa menggunakan **ANY type** termasuk complex objects (Date, custom objects) dan **functions**. Function di interface ditulis dengan syntax `methodName(): returnType`. Object yang mengimplementasi interface harus punya function dengan signature yang cocok.

## 2. Visualisasi Konsep (Primitive vs Complex Types in Interface)

### Perbandingan: Primitive vs Complex Types in Interface

| Aspect | Primitive Types | Complex Types | Functions |
|--------|----------------|---------------|-----------|
| **Example** | `string`, `number`, `boolean` | `Date`, custom objects | `summary(): string` |
| **Usage** | Simple values | Object instances | Methods/behaviors |
| **Syntax** | `prop: string` | `prop: Date` | `method(): returnType` |
| **Implementation** | Direct value | Object instance | Function definition |

### Visualisasi Interface dengan Complex Types

```
┌─────────────────────────────────────────────────────────────────┐
│  INTERFACE dengan PRIMITIVE TYPES (Basic)                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  interface Vehicle {                                            │
│    name: string;           ← primitive type                     │
│    year: number;           ← primitive type                     │
│    broken: boolean;        ← primitive type                     │
│  }                                                              │
│                                                                 │
│  const civic: Vehicle = {                                       │
│    name: 'Civic',         ← string value                        │
│    year: 2000,            ← number value                        │
│    broken: true           ← boolean value                       │
│  };                                                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

⬇️  Bisa menggunakan COMPLEX TYPES!

┌─────────────────────────────────────────────────────────────────┐
│  INTERFACE dengan COMPLEX TYPES (Advanced)                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  interface Vehicle {                                            │
│    name: string;           ← primitive type                     │
│    year: Date;             ← COMPLEX TYPE (Date object) 🎯      │
│    broken: boolean;        ← primitive type                     │
│    summary(): string;      ← FUNCTION TYPE 🎯                   │
│  }                                                              │
│                                                                 │
│  const civic: Vehicle = {                                       │
│    name: 'Civic',                                               │
│    year: new Date(2000, 0, 1),  ← Date instance                 │
│    broken: true,                                               │
│    summary(): string {               ← function implementation  │
│      return `Name: ${this.name}`;                               │
│    }                                                            │
│  };                                                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Visualisasi Function di Interface

```
┌─────────────────────────────────────────────────────────────────┐
│  FUNCTION SYNTAX dalam INTERFACE                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  interface Vehicle {                                            │
│    ...                                                           │
│    summary(): string;                                           │
│    └─────┬─────┘ └───┬───┘                                     │
│          │         │                                           │
│       method      return                                       │
│       name        type                                         │
│  }                                                              │
│                                                                 │
│  Artinya:                                                       │
│  "Object harus punya method bernama 'summary'                   │
│   yang tidak menerima parameter dan return string"              │
│                                                                 │
│  IMPLEMENTATION di Object:                                      │
│  const civic = {                                                │
│    ...                                                           │
│    summary(): string {  ← cocok dengan signature                │
│      return `Name: ${this.name}`;                               │
│    }                                                            │
│  };                                                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Visualisasi Perbandingan Sebelum/Sesudah

```
┌─────────────────────────────────────────────────────────────────┐
│  SEBELUM: Hanya Properties                                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  const oldCivic = {                                             │
│    name: 'Civic',                                               │
│    year: 2000,                                                  │
│    broken: true                                                 │
│  };                                                            │
│                                                                 │
│  function printVehicle(vehicle: Vehicle): void {                │
│    console.log(`Name: ${vehicle.name}`);                         │
│    console.log(`Year: ${vehicle.year}`);                         │
│    console.log(`Broken: ${vehicle.broken}`);                     │
│  }                                                              │
│                                                                 │
│  ❌ Function harus extract manual semua properties              │
└─────────────────────────────────────────────────────────────────┘

⬇️

┌─────────────────────────────────────────────────────────────────┐
│  SESUDAH: Dengan Method di Interface                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  const oldCivic = {                                             │
│    name: 'Civic',                                               │
│    year: 2000,                                                  │
│    broken: true,                                                │
│    summary(): string {                                          │
│      return `Name: ${this.name}`;                               │
│    }                                                            │
│  };                                                            │
│                                                                 │
│  function printVehicle(vehicle: Vehicle): void {                │
│    console.log(vehicle.summary());  ← panggil method!          │
│  }                                                              │
│                                                                 │
│  ✅ Lebih clean - logic summary di dalam object                 │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Note 1: Interface Tidak Terbatas Primitive Types

**Primitive Types (Basic):**
```typescript
interface Vehicle {
  name: string;      // Primitive
  year: number;      // Primitive
  broken: boolean;   // Primitive
}
```

**Complex Types (Advanced):**
```typescript
interface Vehicle {
  name: string;
  year: Date;        // Complex type - Date object
  broken: boolean;
}

const civic: Vehicle = {
  name: 'Civic',
  year: new Date(2000, 0, 1),  // Date instance
  broken: true
};
```

**Penjelasan:**
- Interface bisa pakai **ANY type**
- Tidak terbatas string, number, boolean
- Bisa pakai Date, custom objects, arrays, dll
- TypeScript cek tipe complex juga

### Step 1: Mengganti Number dengan Date

**SEBELUM (year sebagai number):**
```typescript
interface Vehicle {
  name: string;
  year: number;      // Simple number
  broken: boolean;
}

const oldCivic: Vehicle = {
  name: 'Civic',
  year: 2000,        // Number value
  broken: true
};
```

**SESUDAH (year sebagai Date):**
```typescript
interface Vehicle {
  name: string;
  year: Date;        // Date object type
  broken: boolean;
}

const oldCivic: Vehicle = {
  name: 'Civic',
  year: new Date(2000, 0, 1),  // Date instance
  broken: true
};
```

**Penjelasan:**
- `Date` adalah built-in JavaScript/TypeScript object
- `new Date(2000, 0, 1)` membuat Date instance
- TypeScript enforce tipe Date
- Error jika mencoba assign number ke year

### Note 2: Interface Bisa Berisi Functions

**Function Syntax dalam Interface:**

```typescript
interface Vehicle {
  name: string;
  year: Date;
  broken: boolean;
  summary(): string;  // ← Function signature
}
```

**Function Signature Breakdown:**
- `summary` - Nama method
- `()` - Parameter list (kosong = no parameters)
- `: string` - Return type

**Artinya:**
- Object harus punya method bernama `summary`
- Method tidak menerima parameter
- Method harus return string

### Step 2: Menambahkan Method ke Interface

**Menambahkan summary method:**

```typescript
interface Vehicle {
  name: string;
  year: Date;
  broken: boolean;
  summary(): string;  // Tambah method ini
}
```

**Implementasi di Object:**

```typescript
const oldCivic: Vehicle = {
  name: 'Civic',
  year: new Date(2000, 0, 1),
  broken: true,
  summary(): string {  // Implementasi method
    return `Name: ${this.name}`;
  }
};
```

**Penjelasan:**
- Object harus implement method yang cocok dengan signature
- `summary(): string` berarti:
  - Method bernama `summary`
  - Tidak ada parameter
  - Return string
- Menggunakan `this.name` untuk akses property object

### Step 3: Menggunakan Method dari Interface

**Function yang memanggil method:**

```typescript
function printVehicle(vehicle: Vehicle): void {
  // SEBELUM: Manual property extraction:
  // console.log(`Name: ${vehicle.name}`);
  // console.log(`Year: ${vehicle.year}`);
  // console.log(`Broken: ${vehicle.broken}`);

  // SESUDAH: Panggil method:
  console.log(vehicle.summary());
}

printVehicle(oldCivic);
// Output: "Name: Civic"
```

**Penjelasan:**
- TypeScript tahu `vehicle` punya method `summary()`
- Autocomplete untuk `vehicle.summary()`
- Return type known (string)
- Lebih clean dan encapsulated

### Step 4: Template Strings dalam Method

**ES6 Template String:**

```typescript
summary(): string {
  return `Name: ${this.name}`;
  //        ↑                ↑
  //     backticks     interpolation
}
```

**Penjelasan:**
- Template strings pakai backticks `` ` ``
- Interpolation dengan `${expression}`
- Bisa multiple interpolations:
  ```typescript
  summary(): string {
    return `Name: ${this.name}, Year: ${this.year.getFullYear()}`;
  }
  ```

### Step 5: Any Type dalam Interface

**Interface bisa pakai ANY type:**

```typescript
// Built-in types:
interface Example1 {
  date: Date;
  regex: RegExp;
  error: Error;
  map: Map<string, number>;
}

// Custom object types:
interface Address {
  street: string;
  city: string;
  zipCode: string;
}

interface Person {
  name: string;
  address: Address;  // Complex object type
}

// Array types:
interface Team {
  members: string[];  // Array of strings
  scores: number[];   // Array of numbers
}

// Tuple types:
interface Coordinate {
  location: [number, number];  // Tuple
}
```

## 4. Bedah Kode & Examples

### Contoh 1: Complex Type - Date Object

```typescript
interface Vehicle {
  name: string;
  year: Date;        // Date object, bukan number
  broken: boolean;
}

// SEBELUM (number):
const civic1: Vehicle = {
  name: 'Civic',
  year: 2000,  // ❌ ERROR - harus Date
  broken: true
};

// SESUDAH (Date):
const civic2: Vehicle = {
  name: 'Civic',
  year: new Date(2000, 0, 1),  // ✅ Date instance
  broken: true
};

// TypeScript tahu year adalah Date object:
console.log(civic2.year.getFullYear());  // 2000
console.log(civic2.year.getMonth());     // 0 (January)
```

**Penjelasan:**
- Interface bisa pakai complex types
- Date adalah built-in object type
- TypeScript enforce tipe Date
- Bisa akses Date methods dengan type safety

### Contoh 2: Menambahkan Method ke Interface

```typescript
interface Vehicle {
  name: string;
  year: number;
  broken: boolean;
  summary(): string;  // Method signature
}

// Object dengan method implementation:
const civic: Vehicle = {
  name: 'Civic',
  year: 2000,
  broken: true,
  summary(): string {  // Implementasi
    return `${this.name} (${this.year})`;
  }
};

// Menggunakan method:
console.log(civic.summary());
// Output: "Civic (2000)"

// ✅ Method encapsulated dalam object
// ✅ Logic summary di dalam object
```

**Penjelasan:**
- Interface definisikan method signature
- Object implement method dengan body
- Signature harus cocok (nama, parameters, return type)
- Method bisa akses object properties dengan `this`

### Contoh 3: Method dengan Multiple Properties

```typescript
interface Vehicle {
  name: string;
  year: number;
  broken: boolean;
  summary(): string;  // Method signature
}

const civic: Vehicle = {
  name: 'Civic',
  year: 2000,
  broken: true,
  summary(): string {
    // Menggunakan multiple properties:
    return `Vehicle: ${this.name}, Year: ${this.year}, Broken: ${this.broken}`;
    //            ↑              ↑              ↑                  ↑
    //         template       interpolation    interpolation    interpolation
  }
};

console.log(civic.summary());
// Output: "Vehicle: Civic, Year: 2000, Broken: true"
```

**Penjelasan:**
- Method bisa akses semua object properties
- Template string dengan multiple interpolations
- Clean encapsulation of display logic
- Reusable di berbagai contexts

### Contoh 4: Error - Method Implementation Salah

```typescript
interface Vehicle {
  name: string;
  year: number;
  summary(): string;  // Must return string
}

// ❌ ERROR 1: Salah return type:
const civic1 = {
  name: 'Civic',
  year: 2000,
  summary(): number {  // ❌ number, bukan string
    return 2000;
  }
};

// ❌ ERROR 2: Tidak return apa-apa:
const civic2 = {
  name: 'Civic',
  year: 2000,
  summary(): string {  // ❌ Tidak return string
    console.log('test');
  }
};

// ❌ ERROR 3: Missing method:
const civic3 = {
  name: 'Civic',
  year: 2000
  // ❌ Missing: summary()
};

// ✅ CORRECT:
const civic4 = {
  name: 'Civic',
  year: 2000,
  summary(): string {
    return `Name: ${this.name}`;  // ✅ Return string
  }
};
```

**Penjelasan:**
- TypeScript cek method signature carefully
- Return type harus cocok
- Missing method = error
- Method harus return value yang sesuai

### Contoh 5: Multiple Methods di Interface

```typescript
interface Vehicle {
  name: string;
  year: number;
  summary(): string;      // Method 1
  isOld(): boolean;       // Method 2
  details(): {            // Method 3 - return object
    make: string;
    age: number;
  };
}

const civic: Vehicle = {
  name: 'Civic',
  year: 2000,

  summary(): string {
    return `Name: ${this.name}`;
  },

  isOld(): boolean {
    const currentYear = new Date().getFullYear();
    return (currentYear - this.year) > 20;
  },

  details(): { make: string; age: number } {
    const currentYear = new Date().getFullYear();
    return {
      make: this.name,
      age: currentYear - this.year
    };
  }
};

// Menggunakan semua methods:
console.log(civic.summary());      // "Name: Civic"
console.log(civic.isOld());        // true/false
console.log(civic.details());      // { make: "Civic", age: 25 }
```

**Penjelasan:**
- Interface bisa punya banyak methods
- Setiap method dengan signature berbeda
- Return types bisa berbeda (string, boolean, object)
- Complete encapsulation of behavior

### Contoh 6: Complex Types dalam Interface

```typescript
// Interface dengan complex types:
interface User {
  id: number;
  name: string;
  createdAt: Date;              // Date object
  preferences: {                // Nested object
    theme: string;
    notifications: boolean;
  };
  scores: number[];             // Array
  location: [number, number];   // Tuple
  getSummary(): string;         // Method
}

const user: User = {
  id: 1,
  name: 'Budi',
  createdAt: new Date(2020, 0, 1),
  preferences: {
    theme: 'dark',
    notifications: true
  },
  scores: [85, 90, 78],
  location: [-6.2088, 106.8456],
  getSummary(): string {
    return `User ${this.name} created at ${this.createdAt.toDateString()}`;
  }
};

// TypeScript tahu semua tipe:
console.log(user.getSummary());
console.log(user.preferences.theme);      // string
console.log(user.scores[0]);              // number
console.log(user.location[0]);            // number
```

**Penjelasan:**
- Interface bisa menggabungkan berbagai complex types
- Date objects, nested objects, arrays, tuples
- Methods untuk behavior
- Complete type safety untuk semua properties

---

**Ringkasan Penting:**
- ✅ **Complex Types:** Interface bisa pakai ANY type (Date, custom objects, arrays, dll)
- ✅ **Functions:** Interface bisa berisi method signatures: `method(): returnType`
- ✅ **Not Limited:** Tidak terbatas primitive types (string, number, boolean)
- ✅ **Method Implementation:** Object harus implement method dengan signature yang cocok
- ✅ **Type Safety:** TypeScript enforce semua types, termasuk complex types dan methods
- ⚠️ **Signature Match:** Method signature harus exact match (nama, parameters, return type)

**Quick Reference:**
```typescript
// COMPLEX TYPE SYNTAX:
interface InterfaceName {
  primitiveProp: string;
  complexProp: Date;
  arrayProp: number[];
  objectProp: { key: string };
  method(): returnType;
}

// EXAMPLE:
interface Vehicle {
  name: string;
  year: Date;
  summary(): string;
}

const car: Vehicle = {
  name: 'Civic',
  year: new Date(),
  summary(): string {
    return this.name;
  }
};
```

**Coming Up Next:**
- Optional properties di interface
- Readonly properties
- Interface inheritance (extends)
- Multiple interfaces
- Interface vs Type aliases
- Real-world patterns
