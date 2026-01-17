# Panduan Lengkap TypeScript Decorators - Bahasa Indonesia

## 1. Apa itu Decorators? (TL;DR)

**Decorators** adalah cara khusus untuk menambahkan fungsionalitas atau metadata ke kelas, method, property, accessor, atau parameter secara deklaratif. Decorators menggunakan sintaks `@expression` yang mirip dengan annotation di bahasa pemrograman lain.

**Masalah yang diselesaikan:** Decorators memungkinkan kita memodifikasi atau menambahkan perilaku pada class/member tanpa mengubah kode aslinya langsung - sangat berguna untuk logging, validation, routing, dan dependency injection.

---

## 2. Visualisasi Konsep Decorators

### Struktur Sintaks Decorator

```
┌─────────────────────────────────────────────────────────────┐
│                    SYNTAX DECORATORS                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  @decoratorName          ← Dekorator (di atas target)        │
│  @anotherDecorator                                                │
│  class MyClass {        ← Target: Class                      │
│                                                              │
│    @propertyDecorator                                              │
│    myProperty: string;  ← Target: Property                   │
│                                                              │
│    @methodDecorator                                                │
│    myMethod() {         ← Target: Method                     │
│      // code                                                   │
│    }                                                          │
│                                                              │
│    constructor(@paramDecorator param: string) {              │
│                         ← Target: Parameter                  │
│    }                                                          │
│  }                                                            │
└─────────────────────────────────────────────────────────────┘
```

### Jenis-Jenis Decorator

| Tipe Decorator | Target | Contoh Penggunaan |
|----------------|--------|-------------------|
| **Class Decorator** | Class | Logging, Singleton pattern, Metadata |
| **Method Decorator** | Method | Binding, debouncing, validation |
| **Property Decorator** | Property | Format validation, reactivity |
| **Parameter Decorator** | Parameter | Required validation, type checking |
| **Accessor Decorator** | Getter/Setter | Access control, logging |

---

## 3. Konfigurasi tsconfig.json

Sebelum menggunakan decorators, Anda harus mengaktifkan fitur experimental di `tsconfig.json`:

### Penting: Target Environment

> **Catatan dari Transkrip:** Di lecture yang akan datang, kita akan membuat `tsconfig.json` di direktori features. Target language sekarang default ke `es2016`, jadi untuk lebih cocok dengan yang ditampilkan di video, Anda bisa mengubahnya ke `es5`:

```json
{
  "compilerOptions": {
    /* Language and Environment */
    "target": "es5" /* Set JavaScript language version untuk emitted JavaScript */,
    
    /* Experimental Options */
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
```

**Penjelasan Opsi:**
- `target: "es5"` - Kompilasi ke ES5 (lebih kompatibel dengan video tutorial)
- `experimentalDecorators: true` - Mengaktifkan dukungan decorators
- `emitDecoratorMetadata: true` - Mengeluarkan metadata untuk refleksi (diperlukan untuk beberapa framework)

**Alternatif:** Anda bisa paste kode `decorators.ts` ke TypeScript Playground, run kode dan view output `console.log` di browser console.

---

## 4. Class Decorator

Class decorator dideklarasikan tepat sebelum deklarasi class. Decorator ini diterapkan pada constructor class dan dapat digunakan untuk memodifikasi atau mengganti definisi class.

### Signature Class Decorator

```typescript
type ClassDecorator = <TFunction extends Function>(
  target: TFunction
) => TFunction | void;
```

### Contoh: Decorator `@sealed`

```typescript
// Decorator Factory
function sealed(constructor: Function) {
  Object.seal(constructor);
  Object.seal(constructor.prototype);
}

// Penggunaan
@sealed
class BugReport {
  type = "report";
  title: string;

  constructor(t: string) {
    this.title = t;
  }
}
```

**Penjelasan:**
- `@sealed` menerima constructor sebagai parameter
- `Object.seal()` mencegah properti baru ditambahkan atau properti existing dihapus
- Ini adalah contoh sederhana class decorator yang memodifikasi constructor

---

## 5. Method Decorator

Method decorator diterapkan pada method untuk memodifikasi descriptor property atau mengganti method entirely.

### Signature Method Decorator

```typescript
type MethodDecorator = <T>(
  target: Object,
  propertyKey: string | symbol,
  descriptor: TypedPropertyDescriptor<T>
) => TypedPropertyDescriptor<T> | void;
```

### Contoh: Decorator `@enumerable` dan `@readonly`

```typescript
class C {
  @readonly
  @enumerable(false)
  method() {
    console.log("Method ini readonly dan tidak enumerable");
  }
}

// Decorator readonly
function readonly(
  target: any,
  key: string,
  descriptor: PropertyDescriptor
) {
  descriptor.writable = false;
}

// Decorator enumerable dengan factory
function enumerable(value: boolean) {
  return function (
    target: any,
    key: string,
    descriptor: PropertyDescriptor
  ) {
    descriptor.enumerable = value;
  };
}
```

**Penjelasan:**
- `@readonly` mengatur `writable: false` - method tidak bisa di-override
- `@enumerable(false)` - method tidak muncul saat iterasi `for...in`
- Decorator factory (`enumerable`) memungkinkan passing parameter

### Visualisasi Method Descriptor

```
PropertyDescriptor untuk method
┌─────────────────────────────────────┐
│  writable: true  → bisa diubah      │
│  enumerable: true → muncul di loop  │
│  configurable: true → descriptor bisa diubah │
│  value: function() → implementasi   │
└─────────────────────────────────────┘
            ↓
   Decorator memodifikasi ini!
```

---

## 6. Property Decorator

Property decorator digunakan untuk menambahkan metadata ke property class. Berbeda dengan method decorator, property decorator tidak memiliki akses ke descriptor.

### Signature Property Decorator

```typescript
type PropertyDecorator = (
  target: Object,
  propertyKey: string | symbol
) => void;
```

### Contoh: Decorator `@format`

```typescript
class Greeter {
  @format("Hello, %s")
  greeting: string;
  
  constructor(message: string) {
    this.greeting = message;
  }
  
  greet() {
    let formatString = getFormat(this, "greeting");
    return formatString.replace("%s", this.greeting);
  }
}

// Definisi format decorator (dengan metadata)
function format(formatString: string) {
  return function (target: any, key: string) {
    // Simpan metadata menggunakan Reflect
    Reflect.defineMetadata("format", formatString, target, key);
  };
}

// Helper untuk mengambil format metadata
function getFormat(target: any, key: string): string {
  return Reflect.getMetadata("format", target, key) || "%s";
}
```

**Penjelasan:**
- `@format("Hello, %s")` menyimpan format string sebagai metadata
- Decorator tidak mengubah nilai property secara langsung
- Metadata diambil nanti menggunakan `Reflect.getMetadata()`
- Berguna untuk format validasi, transformasi data, dll.

---

## 7. Parameter Decorator

Parameter decorator dideklarasikan tepat sebelum deklarasi parameter. Digunakan untuk menambahkan metadata ke parameter (misalnya untuk validasi).

### Signature Parameter Decorator

```typescript
type ParameterDecorator = (
  target: Object,
  propertyKey: string | symbol,
  parameterIndex: number
) => void;
```

### Contoh: Decorator `@required` dan `@validate`

```typescript
class BugReport {
  type = "report";
  title: string;

  constructor(t: string) {
    this.title = t;
  }

  @validate
  print(@required verbose: boolean) {
    if (verbose) {
      return `type: ${this.type}\ntitle: ${this.title}`;
    } else {
      return this.title;
    }
  }
}

// Parameter decorator: menandai parameter sebagai required
function required(
  target: any,
  propertyKey: string,
  parameterIndex: number
) {
  // Simpan indeks parameter yang required
  let requiredParams: number[] = 
    Reflect.getMetadata("required", target, propertyKey) || [];
  requiredParams.push(parameterIndex);
  Reflect.defineMetadata("required", requiredParams, target, propertyKey);
}

// Method decorator: validasi parameter required
function validate(
  target: any,
  propertyKey: string,
  descriptor: PropertyDescriptor
) {
  let originalMethod = descriptor.value;
  
  descriptor.value = function (...args: any[]) {
    let requiredParams: number[] = 
      Reflect.getMetadata("required", target, propertyKey) || [];
      
    // Cek semua parameter required
    requiredParams.forEach(index => {
      if (args[index] === undefined) {
        throw new Error(
          `Parameter di index ${index} adalah required`
        );
      }
    });
    
    return originalMethod.apply(this, args);
  };
}
```

**Penjelasan:**
- `@required` menyimpan indeks parameter yang wajib diisi
- `@validate` membungkus method original untuk mengecek parameter
- Jika parameter required tidak diisi, error akan dilempar
- Ini adalah pattern umum untuk validation di framework seperti NestJS

### Visualisasi Parameter Decorator Flow

```
Print method dipanggil: bugReport.print(false)
         ↓
┌─────────────────────────────────────────┐
│  @validate decorator wrapper terlebih   │
│  dahulu dijalankan                      │
└─────────────────────────────────────────┘
         ↓
┌─────────────────────────────────────────┐
│  Cek metadata @required pada index 0    │
│  Parameter verbose (index 0)            │
│  Apakah undefined? → Jika ya, ERROR!    │
└─────────────────────────────────────────┘
         ↓
┌─────────────────────────────────────────┐
│  Jika aman, panggil original method     │
│  return originalMethod.apply(this, args)│
└─────────────────────────────────────────┘
```

---

## 8. Decorator Factories vs Decorators

Decorator adalah function, tapi ada dua cara penulisan:

### 1. Decorator Langsung

```typescript
function logged(target: any, key: string, descriptor: PropertyDescriptor) {
  const original = descriptor.value;
  descriptor.value = function (...args: any[]) {
    console.log(`Memanggil ${key} dengan`, args);
    return original.apply(this, args);
  };
}

class Example {
  @logged
  doSomething(x: number) {
    return x * 2;
  }
}
```

### 2. Decorator Factory (Lebih Fleksibel)

```typescript
// Factory yang mengembalikan decorator
function log(prefix: string) {
  return function (target: any, key: string, descriptor: PropertyDescriptor) {
    const original = descriptor.value;
    descriptor.value = function (...args: any[]) {
      console.log(`${prefix} - Memanggil ${key}`);
      return original.apply(this, args);
    };
  };
}

class Example {
  @log("INFO")
  doSomething(x: number) {
    return x * 2;
  }
}
```

**Perbedaan Utama:**
- **Decorator langsung:** Tidak bisa menerima parameter
- **Decorator factory:** Bisa menerima parameter untuk konfigurasi

---

## 9. Urutan Eksekusi Decorator

Ketika multiple decorators diterapkan, urutan eksekusinya spesifik:

### Aturan Urutan:

1. **Dari atas ke bawah** untuk ekspresi decorator (evaluation)
2. **Dari bawah ke atas** untuk fungsi decorator (application)

### Contoh:

```typescript
function first() {
  console.log("first(): factory evaluated");
  return function (
    target: any,
    propertyKey: string,
    descriptor: PropertyDescriptor
  ) {
    console.log("first(): called");
  };
}

function second() {
  console.log("second(): factory evaluated");
  return function (
    target: ang,
    propertyKey: string,
    descriptor: PropertyDescriptor
  ) {
    console.log("second(): called");
  };
}

class ExampleClass {
  @first()
  @second()
  method() {}
}
```

**Output:**
```
first(): factory evaluated
second(): factory evaluated
second(): called
first(): called
```

### Visualisasi Urutan

```
@first()   ──┐
            ├── Evaluation (atas ke bawah)
@second()  ──┘
             
              ↓
              
Application (bawah ke atas)
              ↓
              
second() called ──┐
                  ├── Dijalankan
first() called  ──┘
```

---

## 10. Contoh Lengkap: Logger Decorator

Mari kita gabungkan semua konsep:

```typescript
// Logger decorator factory
function log(loggerName: string) {
  return function (
    target: any,
    propertyKey: string,
    descriptor: PropertyDescriptor
  ) {
    const originalMethod = descriptor.value;
    
    descriptor.value = function (...args: any[]) {
      const timestamp = new Date().toISOString();
      console.log(`[${loggerName}] ${timestamp} - Memanggil ${propertyKey}`);
      console.log(`Arguments:`, args);
      
      const result = originalMethod.apply(this, args);
      
      console.log(`Result:`, result);
      return result;
    };
    
    return descriptor;
  };
}

class Calculator {
  @log("CalculatorLogger")
  add(a: number, b: number): number {
    return a + b;
  }
  
  @log("CalculatorLogger")
  multiply(a: number, b: number): number {
    return a * b;
  }
}

// Penggunaan
const calc = new Calculator();
calc.add(5, 3);
calc.multiply(4, 7);
```

**Output Console:**
```
[CalculatorLogger] 2026-01-17T08:30:45.123Z - Memanggil add
Arguments: [5, 3]
Result: 8

[CalculatorLogger] 2026-01-17T08:30:45.125Z - Memanggil multiply
Arguments: [4, 7]
Result: 28
```

---

## 11. Error Common dengan Decorators

### Error 1: Experimental Decorators Not Enabled

```
Error: Experimental support for decorators is a feature that is subject to change in a future release. 
Set the 'experimentalDecorators' option in your 'tsconfig.json' to remove this error.
```

**Solusi:**
```json
{
  "compilerOptions": {
    "experimentalDecorators": true
  }
}
```

### Error 2: Metadata Not Working

```
Error: Reflect.getMetadata is not a function
```

**Solusi:**
```bash
npm install reflect-metadata
```

Dan import di file:
```typescript
import "reflect-metadata";
```

---

## 12. Best Practices dengan Decorators

1. **Gunakan Decorator Factory** untuk fleksibilitas
   ```typescript
   @route("/users")  // Factory dengan parameter
   ```

2. **Naming Convention:** Gunakan `lowerCamelCase` untuk nama decorator
   ```typescript
   @log, @validate, @route  // ✅ Good
   @Log, @Validate, @Route  // ❌ Less common
   ```

3. **Preserve `this` context** saat wrapping method
   ```typescript
   descriptor.value = function (...args: any[]) {
     return originalMethod.apply(this, args);  // ✅ Correct
   };
   ```

4. **Return descriptor** di method decorator
   ```typescript
   return descriptor;  // Penting untuk chaining decorators
   ```

5. **Gunakan metadata** untuk parameter/property decorators
   ```typescript
   Reflect.defineMetadata(key, value, target);
   ```

---

## 13. Use Case Nyata

### 1. Logging & Monitoring
```typescript
@logPerformance
async function fetchData() { }
```

### 2. Validation (Class Validator)
```typescript
class User {
  @IsEmail()
  email: string;
  
  @MinLength(6)
  password: string;
}
```

### 3. Dependency Injection (Angular/NestJS)
```typescript
@Injectable()
class UserService {
  constructor(private repo: Repository) { }
}
```

### 4. Routing (Express/NestJS)
```typescript
@Controller("users")
class UsersController {
  @Get("/:id")
  getUser(@Param("id") id: string) { }
}
```

### 5. Caching
```typescript
@Cache(60) // cache selama 60 detik
function fetchExpensiveData() { }
```

---

## 14. Kesimpulan

Decorators adalah fitur powerful TypeScript yang memungkinkan:

✅ **Declarative programming** - tambahkan fungsi dengan sintaks `@`
✅ **Separation of concerns** - pisahkan logic dari implementation
✅ **Code reusability** - decorator bisa dipakai di banyak tempat
✅ **Metadata reflection** - simpan informasi tambahan secara runtime

**Ingat:**
- Pastikan `experimentalDecorators: true` di `tsconfig.json`
- Decorator dijalankan saat definisi class, bukan saat instantiation
- Gunakan `emitDecoratorMetadata: true` untuk fitur metadata
- Import `reflect-metadata` polyfill jika menggunakan metadata

---

## Referensi

- [TypeScript Handbook - Decorators](https://www.typescriptlang.org/docs/handbook/decorators)
- [TypeScript 1.5 Release Notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-1-5)
- [Metadata Reflection API](https://github.com/rbuckton/reflect-metadata)

---

**Catatan Penulis:** Panduan ini disusun berdasarkan dokumentasi resmi TypeScript dan transkrip kursus. Decorators adalah fitur experimental yang sering berubah, jadi selalu cek dokumentasi terbaru untuk update syntax dan behavior.
