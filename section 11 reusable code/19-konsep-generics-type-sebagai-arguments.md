# Konsep Generics: Type sebagai Arguments

## 1. Inti Pembahasan (TL;DR)
**Generics** adalah fitur TypeScript yang memungkinkan kita mem-pass **type** seolah-olah type tersebut adalah **argument**. Sama seperti function arguments mengubah behavior function dengan nilai, generics mengubah behavior class/function dengan **type**. Analogi kuncinya: **Function Arguments = Values** | **Generics = Types**. Untuk masalah `MatchData` dependency, kita akan mengubah `CsvFileReader` menjadi generic class dengan type parameter `<T>`, sehingga property `data` dan method `mapRow()` bisa menggunakan type generic `T` alih-alih hardcoded `MatchData`.

---

## 2. Visualisasi Konsep (Generics vs Function Arguments)

### Analogi: Function Arguments vs Generics

```
┌─────────────────────────────────────────────────────────────────────────────┐
│      ANALOGI: FUNCTION ARGUMENTS vs GENERICS                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   FUNCTION ARGUMENTS (VALUES):                                             │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                  │      │
│   │  // Hardcoded function                                           │      │
│   │  function addOne(a: number): number {                            │      │
│   │    return a + 1;  // ← Hardcoded value                          │      │
│   │  }                                                               │      │
│   │                                                                  │      │
│   │  // Duplicated functions (silly!)                                │      │
│   │  function addTwo(a: number): number {                            │      │
│   │    return a + 2;  // ← Hardcoded value berbeda                   │      │
│   │  }                                                               │      │
│   │                                                                  │      │
│   │  function addThree(a: number): number {                          │      │
│   │    return a + 3;  // ← Hardcoded value berbeda                   │      │
│   │  }                                                               │      │
│   │                                                                  │      │
│   │  ❌ MASALAH: Banyak duplikasi, hardcoded values                   │      │
│   │                                                                  │      │
│   │  // ✅ SOLUSI: Function dengan parameter                         │      │
│   │  function add(a: number, b: number): number {                   │      │
│   │    return a + b;  // ← b adalah parameter (argument)            │      │
│   │  }                                                               │      │
│   │                                                                  │      │
│   │  add(10, 1);  // b = 1                                          │      │
│   │  add(10, 2);  // b = 2                                          │      │
│   │  add(10, 3);  // b = 3                                          │      │
│   │                                                                  │      │
│   │  ✅ KELEBIHAN: Satu function, flexible behavior                  │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   GENERICS (TYPES):                                                        │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                  │      │
│   │  // Hardcoded classes                                            │      │
│   │  class HoldNumber {                                              │      │
│   │    data: number;  // ← Hardcoded type                           │      │
│   │  }                                                               │      │
│   │                                                                  │      │
│   │  class HoldString {                                              │      │
│   │    data: string;  // ← Hardcoded type berbeda                    │      │
│   │  }                                                               │      │
│   │                                                                  │      │
│   │  ❌ MASALAH: Banyak duplikasi, hardcoded types                   │      │
│   │                                                                  │      │
│   │  // ✅ SOLUSI: Generic class                                     │      │
│   │  class HoldAnything<TypeofData> {  // ← Type parameter           │      │
│   │    data: TypeofData;  // ← Generic type                          │      │
│   │  }                                                               │      │
│   │                                                                  │      │
│   │  const holdNumber = new HoldAnything<number>();                  │      │
│   │  // TypeofData = number                                         │      │
│   │  holdNumber.data = 123;  // data adalah number                   │      │
│   │                                                                  │      │
│   │  const holdString = new HoldAnything<string>();                  │      │
│   │  // TypeofData = string                                         │      │
│   │  holdString.data = "hello";  // data adalah string               │      │
│   │                                                                  │      │
│   │  ✅ KELEBIHAN: Satu class, flexible types                       │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Perbandingan: Function vs Generic

```
┌─────────────────────────────────────────────────────────────────────────────┐
│      PERBANDINGAN: FUNCTION ARGUMENT vs GENERIC TYPE PARAMETER               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   FUNCTION:                                                                 │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  function add<TYPE_VALUES>(a: number, b: number): number {      │      │
│   │              ↑                                                    │      │
│   │              Function arguments (values)                         │      │
│   │                                                                  │      │
│   │    return a + b;                                                 │      │
│   │    // a dan b diganti dengan nilai saat function dipanggil      │      │
│   │  }                                                               │      │
│   │                                                                  │      │
│   │  // Penggunaan                                                   │      │
│   │  add(10, 1);  // b diganti dengan 1                             │      │
│   │  add(10, 2);  // b diganti dengan 2                             │      │
│   │  add(10, 3);  // b diganti dengan 3                             │      │
│   │                                                                  │      │
│   │  // Visualisasi                                                  │      │
│   │  function add(a, b) { return a + b; }                            │      │
│   │                 │                                               │      │
│   │                 └─→ Diganti dengan nilai saat dipanggil          │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   GENERIC CLASS:                                                            │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  class HoldAnything<TYPE_PARAMETER> {                           │      │
│   │                   ↑                                              │      │
│   │                   Type parameter (generic)                      │      │
│   │                                                                  │      │
│   │    data: TYPE_PARAMETER;                                         │      │
│   │    // TYPE_PARAMETER diganti dengan type saat class dibuat      │      │
│   │  }                                                               │      │
│   │                                                                  │      │
│   │  // Penggunaan                                                   │      │
│   │  const holdNumber = new HoldAnything<number>();                  │      │
│   │  // TYPE_PARAMETER diganti dengan number                        │      │
│   │                                                                  │      │
│   │  const holdString = new HoldAnything<string>();                  │      │
│   │  // TYPE_PARAMETER diganti dengan string                        │      │
│   │                                                                  │      │
│   │  // Visualisasi                                                  │      │
│   │  class HoldAnything<T> { data: T; }                              │      │
│   │                          │                                       │      │
│   │                          └─→ Diganti dengan type saat dibuat      │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Visualisasi: Generic Type Replacement

```
┌─────────────────────────────────────────────────────────────────────────────┐
│      VISUALISASI: GENERIC TYPE REPLACEMENT                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   GENERIC CLASS DEFINITION:                                                 │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                  │      │
│   │  class HoldAnything<T> {                                         │      │
│   │    data: T;  // ← T adalah placeholder                          │      │
│   │  }                                                               │      │
│   │                                                                  │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   INSTANCE 1: HoldAnything<number>                                         │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                  │      │
│   │  const holdNumber = new HoldAnything<number>();                  │      │
│   │                                                                  │      │
│   │  // TypeScript "mengganti" T dengan number:                      │      │
│   │  class HoldAnything<number> {                                   │      │
│   │    data: number;  // ← T diganti number                         │      │
│   │  }                                                               │      │
│   │                                                                  │      │
│   │  holdNumber.data = 123;  // ✅ number                            │      │
│   │  holdNumber.data = "string";  // ❌ Error!                       │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   INSTANCE 2: HoldAnything<string>                                         │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                  │      │
│   │  const holdString = new HoldAnything<string>();                  │      │
│   │                                                                  │      │
│   │  // TypeScript "mengganti" T dengan string:                      │      │
│   │  class HoldAnything<string> {                                   │      │
│   │    data: string;  // ← T diganti string                         │      │
│   │  }                                                               │      │
│   │                                                                  │      │
│   │  holdString.data = "hello";  // ✅ string                         │      │
│   │  holdString.data = 123;  // ❌ Error!                            │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   CARA KERJA:                                                               │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                  │      │
│   │  DEFINISI:                                                       │      │
│   │  class HoldAnything<T> { data: T; }                              │      │
│   │                  │         │                                     │      │
│   │                  └─────────┴─→ Placeholder untuk type             │      │
│   │                                                                  │      │
│   │  PENGGUNAAN:                                                     │      │
│   │  new HoldAnything<number>()  →  T diganti dengan number         │      │
│   │  new HoldAnything<string>()  →  T diganti dengan string         │      │
│   │  new HoldAnything<boolean>() →  T diganti dengan boolean        │      │
│   │                                                                  │      │
│   │  HASIL:                                                         │      │
│   │  Setiap instance punya type yang berbeda sesuai parameter       │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 🎯 **Konsep Dasar: Function Arguments**

**Dari Transkrip:**
> "When we work with functions, we pass in arguments to customize how the function body behaves."

**Contoh Function Arguments:**

```typescript
// Tanpa parameter (hardcoded)
function addOne(a: number): number {
  return a + 1;  // Hardcoded value
}

function addTwo(a: number): number {
  return a + 2;  // Hardcoded value
}

function addThree(a: number): number {
  return a + 3;  // Hardcoded value
}

// Masalah: Banyak duplikasi!
```

**Dengan Parameter:**

```typescript
// Dengan parameter (flexible)
function add(a: number, b: number): number {
  return a + b;  // b adalah parameter
}

// Penggunaan:
add(10, 1);  // b = 1
add(10, 2);  // b = 2
add(10, 3);  // b = 3

// Kelebihan: Satu function untuk semua scenario!
```

**Penjelasan:**
- Parameter `b` mengubah behavior function
- Setiap panggilan bisa memberi nilai berbeda untuk `b`
- Tidak perlu duplikasi function

### 🔄 **Analogi: Generics Seperti Function Arguments**

**Dari Transkrip:**
> "With generics, we are going to define classes and functions and we are going to customize the different types inside of those class and function definitions by passing in a type, as though it kind of were somewhat like an argument."

**Analogi:**

| Aspect | Function Arguments | Generics |
|--------|-------------------|----------|
| **Apa yang dipass** | Value | Type |
| **Kapan dipass** | Saat function dipanggil | Saat class/function di-instantiate/dipanggil |
| **Mengubah apa** | Behavior function | Type dalam class/function |
| **Contoh** | `add(10, 1)` → `b = 1` | `new HoldAnything<number>()` → `T = number` |

### 🏗️ **Masalah dengan Hardcoded Types**

**Dari Transkrip:**
> "So I'm going to call a class or create a class called Hold Number. This thing is going to have a data property that is a number. Now, let's imagine very similar to the collection of functions we just put together. Maybe we have some other requirement inside of our application where we also have to have a class that has a reference to a string as well."

**Tanpa Generics (Hardcoded Types):**

```typescript
// Untuk number
class HoldNumber {
  data: number;
}

const holdNumber = new HoldNumber();
holdNumber.data = 123;

// Untuk string
class HoldString {
  data: string;
}

const holdString = new HoldString();
holdString.data = "hello";

// Masalah: Banyak duplikasi class!
```

### 💡 **Solusi: Generic Class**

**Dari Transkrip:**
> "So rather than defining these separate classes, we could instead use a generic. The generic is going to customize the definition of this class in the exact same way that that be argument in the functions we are just looking at customize the body of the function."

**Dengan Generics:**

```typescript
// Generic class definition
class HoldAnything<TypeofData> {
  data: TypeofData;  // ← Generic type
}

// Instance untuk number
const holdNumber = new HoldAnything<number>();
// TypeofData diganti dengan number

holdNumber.data = 123;  // ✅ Works
holdNumber.data = "string";  // ❌ Error!

// Instance untuk string
const holdString = new HoldAnything<string>();
// TypeofData diganti dengan string

holdString.data = "hello";  // ✅ Works
holdString.data = 123;  // ❌ Error!
```

### 📝 **Syntax Generic**

**Dari Transkrip:**
> "So I'm going to make a new class called Hold Anything. It's still going to have a data property. But then for its type, I'm going to add in a little additional syntax right after the class name right there, I'm going to put in a set of angle brackets and then I'm going to receive a type as an argument to the class."

**Syntax:**

```typescript
class ClassName<TypeParameter> {
  propertyName: TypeParameter;
}
```

**Bagian-bagian:**

1. **Angle Brackets `< >`:**
   ```typescript
   class HoldAnything<TypeofData> { }
   //                  └──────────┘
   //                  Angle brackets
   ```

2. **Type Parameter:**
   ```typescript
   class HoldAnything<TypeofData> { }
   //                  └──────────┘
   //                  Type parameter (nama bebas)
   ```

3. **Menggunakan Type Parameter:**
   ```typescript
   class HoldAnything<TypeofData> {
     data: TypeofData;  // ← Menggunakan type parameter
     //     └──────────┘
     //     Reference ke type parameter
   }
   ```

4. **Instantiation dengan Type:**
   ```typescript
   new HoldAnything<number>()
   //     └──────────┘──┘──┘
   //     Angle brackets dengan type
   ```

### 🎯 **Cara Kerja Generic Type Replacement**

**Dari Transkrip:**
> "So number right here is doing the same kind of thing that a function argument is doing. We can imagine that the class definition is receiving number and then inside of the class definition, everywhere where we have type of data, it gets replaced with number instead."

**Proses Replacement:**

```typescript
// DEFINISI GENERIC:
class HoldAnything<TypeofData> {
  data: TypeofData;
}

// INSTANSIASI: new HoldAnything<number>()
// TypeScript "mengganti" TypeofData dengan number:

// Versi "internal" TypeScript:
class HoldAnything<number> {
  data: number;  // TypeofData → number
}

// INSTANSIASI: new HoldAnything<string>()
// TypeScript "mengganti" TypeofData dengan string:

// Versi "internal" TypeScript:
class HoldAnything<string> {
  data: string;  // TypeofData → string
}
```

### 📐 **Konvensi Penamaan: T**

**Dari Transkrip:**
> "Now, one thing I am going to change here, whenever you start working with generics by convention, rather than giving this thing a really long name, usually we will refer to it simply as T instead. So you'll see like T right there. T right there and T right there. Now this is just convention."

**Konvensi:**

```typescript
// Nama panjang (less common)
class HoldAnything<TypeofData> {
  data: TypeofData;
}

// Konvensi T (very common)
class HoldAnything<T> {
  data: T;
}

// Keduanya sama saja!
// T lebih pendek dan lebih umum digunakan
```

**Kenapa T?**
- **T** = Type
- Singkat dan mudah diingat
- Konvensi industri (banyak kode TypeScript menggunakan T)
- Bisa ditambah huruf jika perlu: `TKey`, `TValue`, `TResult`, dll

**Contoh Konvensi:**

```typescript
// Single type parameter
class HoldAnything<T> { }

// Multiple type parameters
class Map<TKey, TValue> { }

// Descriptive names (jika konteks jelas)
class Repository<TEntity> { }
```

### 🔍 **Type Inference dengan Generics**

```typescript
// Generic class
class HoldAnything<T> {
  data: T;
}

// Instance 1: number
const holdNumber = new HoldAnything<number>();
holdNumber.data = 123;

// TypeScript tahu data adalah number
console.log(holdNumber.data.toFixed(2));  // ✅ Works
console.log(holdNumber.data.length);  // ❌ Error! number tidak punya .length

// Instance 2: string
const holdString = new HoldAnything<string>();
holdString.data = "hello";

// TypeScript tahu data adalah string
console.log(holdString.data.length);  // ✅ Works
console.log(holdString.data.toFixed(2));  // ❌ Error! string tidak punya .toFixed
```

---

## 4. Bedah Kode & Contoh Penggunaan

### A. Contoh Lengkap: Generic Class

```typescript
// Generic class definition
class HoldAnything<T> {
  constructor(public data: T) {}
}

// Instance 1: number
const holdNumber = new HoldAnything<number>(123);
console.log(holdNumber.data);  // 123 (number)

// Instance 2: string
const holdString = new HoldAnything<string>("hello");
console.log(holdString.data);  // "hello" (string)

// Instance 3: boolean
const holdBoolean = new HoldAnything<boolean>(true);
console.log(holdBoolean.data);  // true (boolean)

// Instance 4: Custom type
type User = {
  name: string;
  age: number;
};

const holdUser = new HoldAnything<User>({
  name: "John",
  age: 30
});
console.log(holdUser.data.name);  // "John"
```

### B. Perbandingan: Tanpa vs Dengan Generics

#### **Tanpa Generics**

```typescript
// Duplikasi class
class HoldNumber {
  data: number;
}

class HoldString {
  data: string;
}

class HoldBoolean {
  data: boolean;
}

// Penggunaan
const holdNum = new HoldNumber();
const holdStr = new HoldString();
const holdBool = new HoldBoolean();

// ❌ Masalah: Banyak class yang sama struktur-nya
```

#### **Dengan Generics**

```typescript
// Satu generic class
class HoldAnything<T> {
  data: T;
}

// Penggunaan
const holdNum = new HoldAnything<number>();
const holdStr = new HoldAnything<string>();
const holdBool = new HoldAnything<boolean>();

// ✅ Kelebihan: Satu class untuk semua types
```

### C. Contoh Nyata: Array sebagai Generic

```typescript
// Array adalah generic class!
const numbers: number[] = [1, 2, 3];
const strings: string[] = ["a", "b", "c"];
const booleans: boolean[] = [true, false];

// Sebenarnya ditulis sebagai:
const numbers2: Array<number> = [1, 2, 3];
const strings2: Array<string> = ["a", "b", "c"];
const booleans2: Array<boolean> = [true, false];

// Array<T> adalah generic class!
```

### D. Contoh Generic dengan Multiple Type Parameters

```typescript
// Generic dengan 2 type parameters
class Pair<TKey, TValue> {
  constructor(
    public key: TKey,
    public value: TValue
  ) {}
}

// Penggunaan
const pair1 = new Pair<number, string>(1, "one");
// pair1.key = 1 (number)
// pair1.value = "one" (string)

const pair2 = new Pair<string, number>("one", 1);
// pair2.key = "one" (string)
// pair2.value = 1 (number)

const pair3 = new Pair<string, boolean>("active", true);
// pair3.key = "active" (string)
// pair3.value = true (boolean)
```

---

## 5. Common Mistakes & Best Practices

### ✅ DO: Use Generics for Reusable Code

```typescript
// ✅ BENAR: Generic class untuk reusable code
class HoldAnything<T> {
  data: T;
}

// Bisa dipakai untuk semua types
const num = new HoldAnything<number>();
const str = new HoldAnything<string>();
```

### ❌ DON'T: Duplicate Classes for Different Types

```typescript
// ❌ SALAH: Duplikasi class
class HoldNumber { data: number; }
class HoldString { data: string; }
class HoldBoolean { data: boolean; }
// Violates DRY principle
```

### ✅ DO: Follow Naming Convention (T)

```typescript
// ✅ BENAR: Menggunakan konvensi T
class HoldAnything<T> {
  data: T;
}
```

### ❌ DON'T: Use Confusing Names

```typescript
// ❌ KURANG JELAS: Nama membingungkan
class HoldAnything<MySuperAwesomeGenericType> {
  data: MySuperAwesomeGenericType;
}
// Terlalu panjang dan tidak sesuai konvensi
```

### ✅ DO: Use Descriptive Names When Appropriate

```typescript
// ✅ BENAR: Nama deskriptif jika konteksnya jelas
class Repository<TEntity> {
  findById(id: number): TEntity { }
  // TEntity jelas merujuk ke entity type
}

class Dictionary<TKey, TValue> {
  set(key: TKey, value: TValue): void { }
  // TKey dan TValue jelas merujuk ke key dan value types
}
```

### ❌ DON'T: Use Any Instead of Generics

```typescript
// ❌ SALAH: Menggunakan any
class HoldAnything {
  data: any;  // Kehilangan type safety
}

// ✅ BENAR: Menggunakan generic
class HoldAnything<T> {
  data: T;  // Type safety terjaga
}
```

---

## 6. Kesimpulan

### Apa yang Telah Kita Pelajari?

1. ✅ **Konsep Generics:** Type sebagai arguments untuk class/function
2. ✅ **Analogi Function Arguments:** Generics bekerja mirip dengan function parameters
3. ✅ **Syntax Generic:** Angle brackets `<T>` untuk type parameter
4. ✅ **Type Replacement:** T diganti dengan actual type saat instantiation
5. ✅ **Konvensi Penamaan:** Penggunaan `T` sebagai standar industri

### Prinsip Kunci: Generics

**Definisi:**
Generics adalah fitur TypeScript untuk membuat reusable code yang bisa bekerja dengan berbagai tipe data sambil mempertahankan type safety.

**Analogi:**
- **Function Arguments:** Pass value untuk mengubah behavior
- **Generics:** Pass type untuk mengubah type

**Syntax:**
```typescript
class ClassName<T> {
  property: T;
}

const instance = new ClassName<ActualType>();
```

### Penerapan ke CsvFileReader

**Masalah Saat Ini:**
```typescript
export abstract class CsvFileReader {
  data: MatchData[] = [];  // ← Hardcoded ke MatchData
  abstract mapRow(row: string[]): MatchData;  // ← Hardcoded ke MatchData
}
```

**Solusi dengan Generics:**
```typescript
export abstract class CsvFileReader<T> {
  data: T[] = [];  // ← Generic! Bisa apa saja
  abstract mapRow(row: string[]): T;  // ← Generic! Bisa apa saja
}

// Penggunaan:
class MatchReader extends CsvFileReader<MatchData> {
  mapRow(row: string[]): MatchData { /* ... */ }
}

class MovieReader extends CsvFileReader<MovieData> {
  mapRow(row: string[]): MovieData { /* ... */ }
}
```

### Langkah Berikutnya

**Dari Transkrip:**
> "So now we've got a better idea of what's going on with generics. I'm going to save this file right here. We're going to come back in the next video, do a quick recap on generics and then make sure that it's really clear that you understand why this is going to solve the issue inside of our CSV file reader."

**Rencana:**
1. Implement generic class ke CsvFileReader
2. Replace MatchData dengan type parameter T
3. Test dengan berbagai subclass (MatchReader, MovieReader, dll)

**Status:** ✅ Konsep generics dipahami! Siap implementasi ke CsvFileReader.

### Ringkasan: Generics dalam Satu Halaman

```typescript
// GENERIC CLASS
class HoldAnything<T> {
  data: T;
}

// PENGGUNAAN
const num = new HoldAnything<number>();  // T = number
const str = new HoldAnything<string>();  // T = string

// TYPE INFERENCE
num.data = 123;  // ✅ number
str.data = "hi"; // ✅ string

// KONVENSI PENAMAAN
T              → Single type parameter
TKey, TValue   → Multiple type parameters
TEntity        → Descriptive (jika konteks jelas)

// ANALOGI
Function Arguments → Pass VALUE   → Customize BEHAVIOR
Generics           → Pass TYPE   → Customize TYPES
```
