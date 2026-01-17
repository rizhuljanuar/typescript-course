# LogError Decorator Implementation - Bagian 4

## 1. Inti Pembahasan (TL;DR)

Decorator pertama yang akan kita implementasikan adalah **LogError** - decorator yang otomatis menangkap error dari method dan log ke console. Ini adalah contoh nyata cara "wrap" function menggunakan property descriptor. Kita akan memodifikasi `descriptor.value` dengan function baru yang berisi try-catch, sehingga setiap error yang dilempar akan ditangkap dan dilaporkan dengan rapi.

**Poin Penting:**
- Wrap method dengan try-catch untuk error handling
- Gunakan `descriptor.value` untuk mengganti implementasi method
- Preserving `this` context dengan `originalMethod.call(this, ...args)`
- Bisa digunakan di method manapun yang berpotensi throw error

---

## 2. Visualisasi Konsep Method Wrapping

### Flow Tanpa Decorator

```
pilot() dipanggil
        ↓
Method dijalankan
        ↓
❌ Error dilempar
        ↓
💥 Program crash!
```

### Flow Dengan LogError Decorator

```
pilot() dipanggil
        ↓
Wrapped method dijalankan
        ↓
Try: originalMethod.call(this, ...args)
        ↓
❌ Error dilempar
        ↓
Catch: Log error ke console
        ↓
✅ Program tetap jalan!
```

### Visualisasi Wrapping Process

```
┌─────────────────────────────────────────────────────────────┐
│              METHOD WRAPPING WITH DECORATOR                   │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ORIGINAL METHOD                                             │
│  ────────────────                                           │
│  pilot() {                                                   │
│    throw new Error("Pilot error!");                         │
│  }                                                           │
│            ↓                                                 │
│  @logError decorator applied                                 │
│            ↓                                                 │
│  WRAPPED METHOD (descriptor.value)                           │
│  ────────────────────────────────                           │
│  function(...args) {                                         │
│    try {                                                     │
│      return originalMethod.call(this, ...args);             │
│    } catch (error) {                                         │
│      console.error("Error in pilot:", error.message);       │
│    }                                                         │
│  }                                                           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Implementasi LogError Decorator

### Setup Class dengan Error

```typescript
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

### Visualisasi Structure

```
Boat Class
├── color: string
├── @logError
│   └── pilot() → throw Error
└── formattedColor() → getter
```

---

## 4. Implementasi Decorator

### Full Implementation

```typescript
function logError(
  target: any,
  key: string,
  descriptor: PropertyDescriptor
): PropertyDescriptor {
  // 1. Simpan original method
  const originalMethod = descriptor.value;

  // 2. Modify descriptor.value dengan wrapped method
  descriptor.value = function (...args: any[]) {
    try {
      // 3. Panggil original method dengan context yang benar
      return originalMethod.apply(this, args);
    } catch (error) {
      // 4. Catch dan log error
      console.error(`❌ Error in ${key}:`);
      console.error(`   ${error instanceof Error ? error.message : String(error)}`);
      // Error ditangkap, program tetap jalan
    }
  };

  // 5. Return descriptor yang sudah dimodifikasi
  return descriptor;
}
```

### Penjelasan Step-by-Step

| Step | Code | Penjelasan |
|------|------|------------|
| 1 | `const originalMethod = descriptor.value;` | Simpan function asli untuk dipanggil nanti |
| 2 | `descriptor.value = function (...args) {...}` | Ganti dengan wrapped function |
| 3 | `originalMethod.apply(this, args)` | Panggil original dengan `this` context yang benar |
| 4 | `catch (error) { console.error(...) }` | Tangkap dan log error |
| 5 | `return descriptor;` | Return descriptor yang sudah dimodifikasi |

---

## 5. Pentingnya `this` Context

### Masalah: `this` Binding

```typescript
class Boat {
  color: string = "red";

  @logError
  pilot() {
    console.log(this.color);  // ❌ Akan error jika `this` tidak terikat!
  }
}
```

### Visualisasi `this` Problem

```
┌─────────────────────────────────────────────────────────────┐
│              THIS CONTEXT PROBLEM                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  WRONG:                                                      │
│  ──────                                                      │
│  descriptor.value = function(...args) {                     │
│    originalMethod(...args);  ❌ this context hilang!        │
│  }                                                           │
│                                                              │
│  CORRECT:                                                    │
│  ───────                                                     │
│  descriptor.value = function(...args) {                     │
│    originalMethod.apply(this, args);  ✅ this preserved     │
│  }                                                           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Why `.apply()` atau `.call()`?

```typescript
// .call() - untuk arguments terpisah
originalMethod.call(this, arg1, arg2);

// .apply() - untuk array arguments
originalMethod.apply(this, [arg1, arg2]);

// ES6 spread - modern approach
originalMethod.call(this, ...args);
```

**Visualisasi Arguments:**

```
...args (spread operator)
        ↓
[arg1, arg2, arg3] → arg1, arg2, arg3 (individual arguments)
        ↓
originalMethod.call(this, arg1, arg2, arg3)
```

---

## 6. Testing LogError Decorator

### Full Test Code

```typescript
// LogError decorator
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
      console.error(`❌ Error in ${key}:`);
      console.error(`   ${error instanceof Error ? error.message : String(error)}`);
    }
  };

  return descriptor;
}

// Boat class dengan error
class Boat {
  color: string;

  constructor(color: string) {
    this.color = color;
  }

  @logError
  pilot(): void {
    console.log("Attempting to pilot...");
    throw new Error("Pilot error occurred!");
  }

  @logError
  sail(destination: string): string {
    console.log(`Sailing to ${destination}...`);
    if (!destination) {
      throw new Error("Destination required!");
    }
    return `Arrived at ${destination}`;
  }

  get formattedColor(): string {
    return `This boat color is ${this.color}`;
  }
}

// Test 1: Error di pilot()
console.log("=== Test 1: Pilot Error ===");
const boat1 = new Boat("blue");
boat1.pilot();
console.log("Program masih jalan!\n");

// Test 2: Error di sail()
console.log("=== Test 2: Sail Error ===");
const boat2 = new Boat("red");
boat2.sail("");
console.log("Program masih jalan!\n");

// Test 3: Success case
console.log("=== Test 3: Success ===");
const boat3 = new Boat("green");
const result = boat3.sail("Bali");
console.log("Result:", result);
```

### Output Console

```
=== Test 1: Pilot Error ===
Attempting to pilot...
❌ Error in pilot:
   Pilot error occurred!
Program masih jalan!

=== Test 2: Sail Error ===
Sailing to ...
❌ Error in sail:
   Destination required!
Program masih jalan!

=== Test 3: Success ===
Sailing to Bali...
Result: Arrived at Bali
```

### Visualisasi Execution Flow

```
┌─────────────────────────────────────────────────────────────┐
│              DECORATOR EXECUTION FLOW                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  boat1.pilot() dipanggil                                    │
│         ↓                                                    │
│  Wrapped method dijalankan                                  │
│         ↓                                                    │
│  try {                                                      │
│    "Attempting to pilot..."                                 │
│    throw new Error("Pilot error!") ← Error dilempar        │
│  }                                                          │
│         ↓                                                    │
│  catch (error) {                                           │
│    console.error("❌ Error in pilot:");                    │
│    console.error("   Pilot error occurred!");              │
│  }                                                          │
│         ↓                                                    │
│  Program lanjut ke baris berikutnya ✅                      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 7. Advanced: Menambah Metadata

### Enhanced LogError dengan Timestamp

```typescript
function logError(
  target: any,
  key: string,
  descriptor: PropertyDescriptor
): PropertyDescriptor {
  const originalMethod = descriptor.value;

  descriptor.value = function (...args: any[]) {
    const timestamp = new Date().toISOString();
    
    try {
      console.log(`[${timestamp}] 🚀 Calling ${key}...`);
      return originalMethod.apply(this, args);
    } catch (error) {
      console.error(`[${timestamp}] ❌ Error in ${key}:`);
      console.error(`   ${error instanceof Error ? error.message : String(error)}`);
      if (error instanceof Error && error.stack) {
        console.error(`   Stack: ${error.stack.split('\n')[1].trim()}`);
      }
    }
  };

  return descriptor;
}
```

### Enhanced Output

```
[2026-01-17T08:30:45.123Z] 🚀 Calling pilot...
Attempting to pilot...
[2026-01-17T08:30:45.125Z] ❌ Error in pilot:
   Pilot error occurred!
   Stack: at Boat.pilot (/path/to/file.ts:25:11)
```

---

## 8. Reusable Error Handling Pattern

### Generic Error Handler Decorator

```typescript
function handleError(
  errorHandler?: (error: Error) => void
) {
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
        const err = error instanceof Error ? error : new Error(String(error));
        
        if (errorHandler) {
          errorHandler(err);
        } else {
          console.error(`❌ Error in ${key}:`, err.message);
        }
      }
    };

    return descriptor;
  };
}

// Usage dengan custom handler
class API {
  @handleError((error) => {
    // Send ke error tracking service
    console.log("📊 Sending error to analytics...");
    console.error("Error tracked:", error.message);
  })
  fetchData() {
    throw new Error("API failed!");
  }
}
```

---

## 9. Best Practices untuk Error Decorators

### ✅ DO's

1. **Preserve Return Value**
   ```typescript
   try {
     return originalMethod.apply(this, args);
   } catch (error) {
     // log error
     return undefined;  // atau throw ulang jika perlu
   }
   ```

2. **Preserve `this` Context**
   ```typescript
   originalMethod.apply(this, args);  // ✅ Correct
   ```

3. **Log Useful Information**
   ```typescript
   console.error(`❌ Error in ${key}:`, error.message);
   console.error(`   Args:`, JSON.stringify(args));
   ```

### ❌ DON'Ts

1. **Jangan Lupa Return Value**
   ```typescript
   try {
     originalMethod.apply(this, args);  // ❌ Missing return!
   } catch (error) {
     // ...
   }
   ```

2. **Jangan Hilangkan `this` Context**
   ```typescript
   originalMethod(...args);  // ❌ this is undefined!
   ```

3. **Jangan Silent Fail Semua Error**
   ```typescript
   catch (error) {
     // ❌ Tidak melakukan apa-apa!
   }
   ```

---

## 10. Use Cases untuk LogError Decorator

### 1. API Calls

```typescript
class UserService {
  @logError
  async getUser(id: string) {
    const response = await fetch(`/api/users/${id}`);
    if (!response.ok) throw new Error("User not found");
    return response.json();
  }
}
```

### 2. Database Operations

```typescript
class Repository {
  @logError
  save(data: any) {
    if (!data.id) throw new Error("ID required");
    // Database save logic
  }
}
```

### 3. Validation

```typescript
class Form {
  @logError
  submit(data: FormData) {
    if (!data.email) throw new Error("Email required");
    // Submit logic
  }
}
```

### 4. File Operations

```typescript
class FileManager {
  @logError
  readFile(path: string) {
    if (!fs.existsSync(path)) throw new Error("File not found");
    return fs.readFileSync(path);
  }
}
```

---

## 11. Kesimpulan Bagian 4

**Yang Kita Pelajari:**

✅ **Method Wrapping** - Cara memodifikasi descriptor.value untuk wrap method
✅ **Error Handling** - Implementasi try-catch di decorator
✅ **this Context** - Pentingnya `.apply(this, args)` untuk preserve context
✅ **Return Value** - Mengembalikan hasil dari original method
✅ **Full Implementation** - LogError decorator yang lengkap dengan testing
✅ **Advanced Features** - Menambah timestamp, stack trace, custom handler
✅ **Best Practices** - DO's dan DON'Ts untuk error decorators
✅ **Real Use Cases** - API calls, database, validation, file operations

**Visualisasi Big Picture:**

```
┌─────────────────────────────────────────────────────────────┐
│           LOGERROR DECORATOR COMPLETE                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  @logError                                                   │
│  method() { ... }                                           │
│            ↓                                                 │
│  Compiler: __decorate([logError], prototype, "method")     │
│            ↓                                                 │
│  Runtime: logError(target, key, descriptor)                │
│            ↓                                                 │
│  descriptor.value = wrapped function                        │
│            ↓                                                 │
│  try {                                                      │
│    originalMethod.apply(this, args);                        │
│  } catch (error) {                                         │
│    console.error("Error logged!");                          │
│  }                                                          │
│            ↓                                                 │
│  ✅ Error handled, program continues!                       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 12. Preview Bagian Selanjutnya

Di bagian selanjutnya, kita akan mempelajari:
- 🔨 **Decorator untuk logging method calls**
- 🔨 **Decorator untuk performance measurement**
- 🔨 **Decorator untuk method binding**
- 🔨 **Decorator dengan parameters (factory pattern)**
- 🔨 **Multiple decorators di satu method**

**Sampai jumpa di part 5! 🚀**

---

## Referensi Tambahan

- [TypeScript Decorators Handbook](https://www.typescriptlang.org/docs/handbook/decorators)
- [Method Decorator Examples](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-0)
- [Error Handling Best Practices](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch)
- [Function.prototype.apply() - MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/apply)

---

**Catatan Penulis:** LogError decorator adalah contoh pertama yang sangat berguna dari kekuatan decorators. Dengan satu baris `@logError`, kita bisa menambahkan error handling ke method manapun tanpa mengubah kode aslinya. Ini adalah prinsip "Separation of Concerns" yang sempurna!
