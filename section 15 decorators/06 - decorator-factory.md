# Decorator Factory Pattern - Bagian 5

## 1. Inti Pembahasan (TL;DR)

**Decorator Factory** adalah function yang **mengembalikan decorator**. Ini memungkinkan kita untuk membuat decorator yang bisa **menerima parameter/konfigurasi**, sehingga decorator lebih fleksibel dan bisa dikustomisasi saat digunakan. Pola ini sangat sering dipakai karena kebanyakan decorator butuh konfigurasi - jarang ada decorator yang tidak menerima argument sama sekali.

**Poin Penting:**
- Decorator factory = function yang return decorator
- Memungkinkan passing parameter ke decorator
- Syntax: `@decoratorFactory(argumen)`
- Lebih fleksibel daripada decorator biasa
- Pattern yang paling sering digunakan

---

## 2. Visualisasi Konsep Decorator Factory

### Simple Decorator vs Decorator Factory

```
┌─────────────────────────────────────────────────────────────┐
│        SIMPLE DECORATOR vs DECORATOR FACTORY                 │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  SIMPLE DECORATOR                                            │
│  ────────────────────                                       │
│  @logError                                                   │
│  method() { ... }                                           │
│            ↓                                                 │
│  Tidak bisa menerima parameter!                             │
│  Error message selalu sama.                                 │
│                                                              │
│  DECORATOR FACTORY                                           │
│  ────────────────────                                       │
│  @logError("Oops, boat was sunk!")                          │
│  method() { ... }                                           │
│            ↓                                                 │
│  Bisa menerima parameter!                                   │
│  Error message bisa dikustomisasi!                          │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Flow Execution Decorator Factory

```
@logError("Custom error message")
            ↓
┌─────────────────────────────────────────────────────────────┐
│  1. logError("Custom error message") DIPANGGIL              │
│     → Function factory dijalankan                            │
│     → Menerima argument: "Custom error message"             │
│     → Return decorator function                             │
└─────────────────────────────────────────────────────────────┘
            ↓
┌─────────────────────────────────────────────────────────────┐
│  2. Decorator function DIAPLIKASIKAN                        │
│     → Menerima: target, key, descriptor                     │
│     → Mempunyai akses ke "Custom error message"             │
│     → Modify descriptor sesuai konfigurasi                  │
└─────────────────────────────────────────────────────────────┘
            ↓
┌─────────────────────────────────────────────────────────────┐
│  3. Method wrapped dengan custom error message              │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Masalah dengan Simple Decorator

### Before: Tidak Bisa Kustomisasi

```typescript
// Simple decorator - hardcoded message
function logError(
  target: any,
  key: string,
  descriptor: PropertyDescriptor
): PropertyDescriptor {
  const originalMethod = descriptor.value;

  descriptor.value = function (...args: any[]) {
    try {
      return originalMethod.apply(this, args);
    } catch (error) {
      // ❌ Error message selalu "Boat was sunk"
      console.error("Boat was sunk");
    }
  };

  return descriptor;
}

class Boat {
  @logError  // ❌ Tidak bisa pass custom message
  pilot() {
    throw new Error("Pilot failed!");
  }
}
```

### Visualisasi Masalah

```
class Boat {
  @logError
  pilot() {
    throw Error;
  }
}

class Car {
  @logError  // ❌ Masih pesan "Boat was sunk"!
  drive() {
    throw Error;
  }
}

class Plane {
  @logError  // ❌ Masih pesan "Boat was sunk"!
  fly() {
    throw Error;
  }
}
```

---

## 4. Solusi: Decorator Factory

### Refactor ke Decorator Factory

```typescript
// DECORATOR FACTORY
// ─────────────────
// Function luar: menerima konfigurasi
function logError(errorMessage: string) {
  // Function dalam: actual decorator
  return function (
    target: any,
    key: string,
    descriptor: PropertyDescriptor
  ): PropertyDescriptor {
    const originalMethod = descriptor.value;

    descriptor.value = function (...args: any[]) {
      try {
        return originalMethod.apply(this, args);
      } catch (error) {
        // ✅ Gunakan custom error message
        console.error(errorMessage);
      }
    };

    return descriptor;
  };
}
```

### Penjelasan Struktur

```
┌─────────────────────────────────────────────────────────────┐
│              DECORATOR FACTORY STRUCTURE                     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  function logError(errorMessage: string) {                  │
│    ← FACTORY FUNCTION                                        │
│    ← Menerima konfigurasi/parameter                          │
│                                                              │
│    return function (                                         │
│      target: any,                                           │
│      key: string,                                           │
│      descriptor: PropertyDescriptor                          │
│    ): PropertyDescriptor {                                  │
│      ← ACTUAL DECORATOR                                      │
│      ← Dikembalikan oleh factory                             │
│      ← Mempunyai closure ke errorMessage                     │
│                                                              │
│      const originalMethod = descriptor.value;               │
│      descriptor.value = function (...args: any[]) {         │
│        try {                                                 │
│          return originalMethod.apply(this, args);           │
│        } catch (error) {                                    │
│          console.error(errorMessage);  ← Closure!           │
│        }                                                     │
│      };                                                      │
│                                                              │
│      return descriptor;                                      │
│    };                                                        │
│  }                                                           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. Penggunaan Decorator Factory

### Usage dengan Custom Messages

```typescript
class Boat {
  color: string;

  constructor(color: string) {
    this.color = color;
  }

  @logError("Oops, boat was sunk in ocean!")
  pilot() {
    throw new Error("Pilot failed!");
  }

  @logError("Sailing failed!")
  sail(destination: string) {
    if (!destination) throw new Error("No destination");
    console.log(`Sailing to ${destination}`);
  }
}

class Car {
  @logError("Car broke down!")
  drive() {
    throw new Error("Engine failed!");
  }
}

class Plane {
  @logError("Plane crashed!")
  fly() {
    throw new Error("Wing fell off!");
  }
}
```

### Testing

```typescript
// Test Boat
console.log("=== Boat Test ===");
const boat = new Boat("blue");
boat.pilot();  // Output: "Oops, boat was sunk in ocean!"

// Test Car
console.log("\n=== Car Test ===");
const car = new Car();
car.drive();  // Output: "Car broke down!"

// Test Plane
console.log("\n=== Plane Test ===");
const plane = new Plane();
plane.fly();  // Output: "Plane crashed!"
```

### Output Console

```
=== Boat Test ===
Oops, boat was sunk in ocean!

=== Car Test ===
Car broke down!

=== Plane Test ===
Plane crashed!
```

### Visualisasi Closure

```
┌─────────────────────────────────────────────────────────────┐
│              CLOSURE IN DECORATOR FACTORY                    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  @logError("Oops, boat was sunk!")                          │
│  pilot() { ... }                                            │
│            ↓                                                 │
│  logError("Oops, boat was sunk!") dipanggil                 │
│            ↓                                                 │
│  Factory returns decorator dengan closure:                  │
│  {                                                            │
│    errorMessage: "Oops, boat was sunk!"  ← Disimpan!        │
│  }                                                            │
│            ↓                                                 │
│  Decorator dijalankan                                        │
│            ↓                                                 │
│  Catch block:                                                │
│  console.error(errorMessage)                                │
│  → "Oops, boat was sunk!"  ← Dari closure!                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. Perbandingan: Before vs After

### Before: Simple Decorator

```typescript
// Decorator biasa
function logError(
  target: any,
  key: string,
  descriptor: PropertyDescriptor
) {
  // Hardcoded message
  const message = "Error occurred";
  
  descriptor.value = function (...args: any[]) {
    try {
      return descriptor.value.apply(this, args);
    } catch (error) {
      console.error(message);  // Selalu sama
    }
  };
  
  return descriptor;
}

// Usage
class MyClass {
  @logError  // ❌ Tidak bisa pass message
  method() { }
}
```

### After: Decorator Factory

```typescript
// Decorator factory
function logError(message: string) {
  // Return decorator
  return function (
    target: any,
    key: string,
    descriptor: PropertyDescriptor
  ) {
    descriptor.value = function (...args: any[]) {
      try {
        return descriptor.value.apply(this, args);
      } catch (error) {
        console.error(message);  // ✅ Custom message
      }
    };
    
    return descriptor;
  };
}

// Usage
class MyClass {
  @logError("My custom error!")  // ✅ Bisa pass message
  method() { }
}
```

---

## 7. Contoh Lain: Decorator Factory untuk Logging

### Simple Logging Decorator Factory

```typescript
function log(prefix: string = "LOG") {
  return function (
    target: any,
    key: string,
    descriptor: PropertyDescriptor
  ) {
    const originalMethod = descriptor.value;

    descriptor.value = function (...args: any[]) {
      console.log(`[${prefix}] Entering ${key}()`);
      console.log(`[${prefix}] Arguments:`, args);
      
      const result = originalMethod.apply(this, args);
      
      console.log(`[${prefix}] Exiting ${key}()`);
      console.log(`[${prefix}] Result:`, result);
      
      return result;
    };

    return descriptor;
  };
}
```

### Usage

```typescript
class Calculator {
  @log("CALC")
  add(a: number, b: number): number {
    return a + b;
  }

  @log("MATH")
  multiply(a: number, b: number): number {
    return a * b;
  }
}

const calc = new Calculator();
calc.add(5, 3);
```

### Output

```
[CALC] Entering add()
[CALC] Arguments: [5, 3]
[CALC] Exiting add()
[CALC] Result: 8
```

---

## 8. Decorator Factory dengan Multiple Parameters

### Factory dengan Beberapa Parameter

```typescript
function validate(
  required: boolean = false,
  minLength: number = 0
) {
  return function (
    target: any,
    key: string,
    descriptor: PropertyDescriptor
  ) {
    const originalMethod = descriptor.value;

    descriptor.value = function (...args: any[]) {
      // Validasi berdasarkan parameter
      if (required && args.length === 0) {
        throw new Error(`${key} requires arguments`);
      }

      if (minLength > 0 && args.length < minLength) {
        throw new Error(
          `${key} requires at least ${minLength} arguments`
        );
      }

      return originalMethod.apply(this, args);
    };

    return descriptor;
  };
}
```

### Usage

```typescript
class UserService {
  @validate(true, 2)  // required=true, minLength=2
  createUser(name: string, email: string) {
    console.log(`Creating user: ${name} (${email})`);
  }

  @validate(false, 1)  // required=false, minLength=1
  updateUser(id: string, data?: any) {
    console.log(`Updating user: ${id}`);
  }
}

const userService = new UserService();
userService.createUser("John", "john@example.com");  // ✅ Works
userService.updateUser("123");  // ✅ Works
userService.createUser("John");  // ❌ Error: requires at least 2 arguments
```

---

## 9. Decorator Factory untuk Performance Measurement

### MeasureTime Decorator Factory

```typescript
function measureTime(label: string = "Operation") {
  return function (
    target: any,
    key: string,
    descriptor: PropertyDescriptor
  ) {
    const originalMethod = descriptor.value;

    descriptor.value = function (...args: any[]) {
      const start = performance.now();
      
      const result = originalMethod.apply(this, args);
      
      const end = performance.now();
      const duration = end - start;
      
      console.log(`[${label}] ${key}() took ${duration.toFixed(2)}ms`);
      
      return result;
    };

    return descriptor;
  };
}
```

### Usage

```typescript
class DataProcessor {
  @measureTime("DATA_PROCESS")
  processLargeDataset(data: any[]) {
    // Simulate heavy computation
    let sum = 0;
    for (let i = 0; i < 1000000; i++) {
      sum += i;
    }
    return sum;
  }

  @measureTime("SORT")
  sortArray(arr: number[]): number[] {
    return arr.sort((a, b) => a - b);
  }
}

const processor = new DataProcessor();
processor.processLargeDataset([1, 2, 3]);
processor.sortArray([3, 1, 2]);
```

### Output

```
[DATA_PROCESS] processLargeDataset() took 4.23ms
[SORT] sortArray() took 0.15ms
```

---

## 10. Pattern: Default Parameter Values

### Factory dengan Default Values

```typescript
function logError(
  errorMessage: string = "An error occurred"  // ← Default value
) {
  return function (
    target: any,
    key: string,
    descriptor: PropertyDescriptor
  ) {
    const originalMethod = descriptor.value;

    descriptor.value = function (...args: any[]) {
      try {
        return originalMethod.apply(this, args);
      } catch (error) {
        console.error(errorMessage);
      }
    };

    return descriptor;
  };
}

// Usage
class Example {
  @logError()  // ✅ Menggunakan default message
  method1() {
    throw new Error("Error 1");
  }

  @logError("Custom error message")  // ✅ Custom message
  method2() {
    throw new Error("Error 2");
  }
}
```

---

## 11. Kesalahan Umum dengan Decorator Factory

### ❌ Error 1: Lupa Return Decorator

```typescript
// ❌ WRONG
function logError(message: string) {
  // Missing return statement!
  console.log(message);
}

// ✅ CORRECT
function logError(message: string) {
  return function (
    target: any,
    key: string,
    descriptor: PropertyDescriptor
  ) {
    // Decorator implementation
    return descriptor;
  };
}
```

### ❌ Error 2: Salah Penempatan Parentheses

```typescript
// ❌ WRONG - Missing parentheses
class MyClass {
  @logError  // Error jika factory butuh parameter
  method() { }
}

// ✅ CORRECT - With parentheses
class MyClass {
  @logError("Custom error")
  method() { }
}
```

### ❌ Error 3: Tidak Menangkap Default Values

```typescript
// ❌ WRONG - No default value
function log(prefix: string) {
  // Error jika dipanggil tanpa argument
  return function (...) { ... };
}

// ✅ CORRECT - With default value
function log(prefix: string = "LOG") {
  return function (...) { ... };
}
```

---

## 12. Best Practices untuk Decorator Factory

### ✅ DO's

1. **Gunakan Default Values**
   ```typescript
   function log(prefix: string = "LOG") { ... }
   ```

2. **Type Annotations yang Jelas**
   ```typescript
   function decoratorFactory(
     param1: string,
     param2: number
   ): PropertyDecorator {
     return function (
       target: any,
       key: string,
       descriptor: PropertyDescriptor
     ) => PropertyDescriptor {
       // Implementation
     };
   }
   ```

3. **Validasi Parameter**
   ```typescript
   function logError(message: string) {
     if (!message) {
       throw new Error("logError requires a message");
     }
     return function (...) { ... };
   }
   ```

### ❌ DON'Ts

1. **Jangan Terlalu Banyak Parameter**
   ```typescript
   // ❌ Terlalu kompleks
   @decorator(arg1, arg2, arg3, arg4, arg5)
   
   // ✅ Gunakan object
   @decorator({ option1: val1, option2: val2 })
   ```

2. **Jangan Lupa Return Statement**
   ```typescript
   function factory(arg: string) {
     // ❌ Lupa return decorator
     return function (...) { ... };  // ✅ Correct
   }
   ```

---

## 13. Kesimpulan Bagian 5

**Yang Kita Pelajari:**

✅ **Decorator Factory** - Function yang mengembalikan decorator
✅ **Parameter Passing** - Cara pass konfigurasi ke decorator
✅ **Closure** - Factory menciptakan closure untuk menyimpan parameter
✅ **Syntax Difference** - `@decorator` vs `@decorator(args)`
✅ **Multiple Parameters** - Factory dengan banyak parameter
✅ **Default Values** - Memberikan default value untuk parameter
✅ **Real Examples** - LogError, logging, validation, performance measurement
✅ **Best Practices** - DO's dan DON'Ts untuk decorator factory
✅ **Common Patterns** - Pattern yang sering dipakai di real world

**Visualisasi Big Picture:**

```
┌─────────────────────────────────────────────────────────────┐
│          DECORATOR FACTORY PATTERN                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  @decoratorFactory("config")                                │
│  method() { ... }                                           │
│            ↓                                                 │
│  decoratorFactory("config") dipanggil                       │
│            ↓                                                 │
│  Returns: decorator function with closure                   │
│            ↓                                                 │
│  Decorator applied to method                                │
│            ↓                                                 │
│  Method wrapped dengan custom configuration                 │
│                                                              │
│  WITHOUT FACTORY:                                           │
│  @decorator  → Tidak fleksibel                              │
│                                                              │
│  WITH FACTORY:                                              │
│  @decorator("custom")  → Fleksibel & reusable!             │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 14. Preview Bagian Selanjutnya

Di bagian selanjutnya, kita akan mempelajari:
- 🔨 **Property Decorators** - Decorator untuk class properties
- 🔨 **Parameter Decorators** - Decorator untuk function parameters
- 🔨 **Class Decorators** - Decorator untuk seluruh class
- 🔨 **Accessor Decorators** - Decorator untuk getters/setters
- 🔨 **Multiple Decorators** - Stack multiple decorators di satu target

**Sampai jumpa di part 6! 🚀**

---

## Referensi Tambahan

- [TypeScript Decorator Factories](https://www.typescriptlang.org/docs/handbook/decorators#decorator-factories)
- [Decorator Metadata](https://www.typescriptlang.org/docs/handbook/decorators#metadata)
- [Decorator Composition](https://www.typescriptlang.org/docs/handbook/decorators#decorator-composition)
- [Advanced Decorator Patterns](https://www.typescriptlang.org/docs/handbook/decorators)

---

**Catatan Penulis:** Decorator factory adalah pola yang sangat sering digunakan dalam framework modern seperti Angular, NestJS, dan TypeORM. Kemampuan untuk mengkonfigurasi decorator menjadikannya jauh lebih fleksibel dan powerful daripada decorator biasa. Hampir semua "real-world" decorators menggunakan pola factory ini!
