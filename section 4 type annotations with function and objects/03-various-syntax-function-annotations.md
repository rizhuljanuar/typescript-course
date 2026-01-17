# Berbagai Syntax untuk Function Annotations

## 1. Inti Pembahasan (TL;DR)

Video ini menjelaskan bahwa syntax untuk **type annotation pada functions** itu **sama** untuk semua bentuk function: named function dengan keyword `function`, anonymous function, atau arrow function. Pola yang konsisten: annotate arguments setelah nama argument (dengan `: type`), dan annotate return type setelah argument list (dengan `: returnType`).

---

## 2. Visualisasi Konsep (Type System)

### Tabel Perbandingan Syntax untuk Berbagai Jenis Function

| Jenis Function | Syntax Dasar | Annotation Arguments | Annotation Return |
|----------------|--------------|---------------------|-------------------|
| **Function Keyword** | `function name() {}` | `(arg: type)` | `: returnType` |
| **Arrow Function** | `const name = () => {}` | `(arg: type)` | `: returnType` |
| **Anonymous Function** | `const name = function() {}` | `(arg: type)` | `: returnType` |

### Diagram Pola Annotation yang Konsisten

```
┌─────────────────────────────────────────────────────────────────────────┐
│           POLA ANNOTATION YANG KONSISTEN UNTUK SEMUA FUNCTION           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  POLA UMUM:                                                             │
│  ─────────                                                              │
│  function namaFunction(arg1: type1, arg2: type2): returnType {         │
│    // body                                                              │
│  }                                                                      │
│  ───────┬────┬────────┬─────────┬───────┬───┬──────┐                  │
│         │    │        │         │       │   │      │                  │
│      Keyword  Arg 1   Arg 2    Return  Body                    │
│              (:type)  (:type)   (:type)                           │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  1. FUNCTION KEYWORD (Named Function)                                  │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  function divide(a: number, b: number): number {                       │
│    return a / b;                                                        │
│  }                                                                      │
│  ───────┬──────┬─────────────┬───────┬───┬──────┐                       │
│         │      │             │       │   │      │                       │
│      "function"  Argument annotations    Return  Body                   │
│       keyword    (a: number, b:number)  :number                        │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  2. ARROW FUNCTION                                                      │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  const multiply = (a: number, b: number): number => {                  │
│    return a * b;                                                        │
│  };                                                                     │
│  ─────┬──────┬───┬─────────────┬───────┬───┬──────┬──┐                 │
│       │      │   │             │       │   │      │  │                 │
│     const  name   Argument annotations    Return  =>  Body             │
│             multiply  (a: number, b:number) :number                    │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  3. ANONYMOUS FUNCTION (dengan keyword function)                       │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  const subtract = function(a: number, b: number): number {             │
│    return a - b;                                                        │
│  };                                                                     │
│  ─────┬──────┬───┬──────┬───┬─────────────┬───────┬───┬──────┐           │
│       │      │   │      │   │             │       │   │      │           │
│     const  name  "function"  Argument annotations    Return  Body      │
│             subtract             (a: number, b:number) :number          │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  KESAMAAN POLA:                                                         │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ✅ Arguments annotation: SELALU setelah nama argument                  │
│     (arg1: type1, arg2: type2)                                          │
│                                                                         │
│  ✅ Return annotation: SELALU setelah closing parentheses ')'           │
│     ): returnType                                                       │
│                                                                         │
│  ✅ Posisi SAMA persis untuk semua jenis function!                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### A. Function Keyword (Named Function)

**Syntax Dasar:**
```typescript
function namaFunction(arg1: type1, arg2: type2): returnType {
  // body function
}
```

**Contoh Praktis:**
```typescript
function divide(a: number, b: number): number {
  return a / b;
}
```

**Penjelasan:**
1. `function` = keyword untuk membuat named function
2. `divide` = nama function
3. `(a: number, b: number)` = arguments dengan annotation
4. `: number` = return type annotation (setelah closing parentheses)
5. `{ return a / b; }` = body function

---

### B. Arrow Function

**Syntax Dasar:**
```typescript
const namaFunction = (arg1: type1, arg2: type2): returnType => {
  // body function
};
```

**Contoh Praktis:**
```typescript
const multiply = (a: number, b: number): number => {
  return a * b;
};
```

**Penjelasan:**
1. `const multiply` = nama variabel untuk menyimpan function
2. `=` = assignment operator
3. `(a: number, b: number)` = arguments dengan annotation
4. `: number` = return type annotation
5. `=>` = arrow function operator
6. `{ return a * b; }` = body function

**Catatan Penting:**
- Return annotation diletakkan SEBELUM `=>`
- Urutan: arguments → return annotation → `=>` → body

---

### C. Anonymous Function dengan Function Keyword

**Syntax Dasar:**
```typescript
const namaFunction = function(arg1: type1, arg2: type2): returnType {
  // body function
};
```

**Contoh Praktis:**
```typescript
const subtract = function(a: number, b: number): number {
  return a - b;
};
```

**Penjelasan:**
1. `const subtract` = nama variabel untuk menyimpan function
2. `=` = assignment operator
3. `function` = keyword anonymous function
4. `(a: number, b: number)` = arguments dengan annotation
5. `: number` = return type annotation
6. `{ return a - b; }` = body function

**Catatan Penting:**
- Ini anonymous function karena tidak punya nama sendiri
- Disimpan dalam variabel `subtract`
- Annotation sama seperti named function

---

### D. Pola Konsisten untuk Semua Function

**Poin Kunci:**
> Syntax annotation SAMA PERSIS untuk semua jenis function!

**Pola Arguments:**
```typescript
// SELALU setelah nama argument
(arg1: type1, arg2: type2, arg3: type3)
```

**Pola Return Type:**
```typescript
// SELALU setelah closing parentheses ')'
): returnType
```

**Contoh Semua Jenis Function:**

```typescript
// 1. Named function
function add(a: number, b: number): number {
  return a + b;
}

// 2. Arrow function
const add = (a: number, b: number): number => {
  return a + b;
};

// 3. Anonymous function
const add = function(a: number, b: number): number {
  return a + b;
};
```

**Semuanya punya annotation yang sama!**
- Arguments: `(a: number, b: number)` → SAMA
- Return: `: number` → SAMA
- Hanya berbeda cara deklarasi function-nya

---

### E. Kapan Menggunakan Jenis Function yang Berbeda?

**Function Keyword (`function`):**
- ✅ Traditional syntax
- ✅ Good for named functions
- ✅ Hoisting works

**Arrow Function (`=>`):**
- ✅ Modern syntax (ES6+)
- ✅ Shorter and cleaner
- ✅ Good for callbacks
- ✅ Lexical `this` binding

**Anonymous Function (`function` in variable):**
- ✅ Rarely used in modern TypeScript
- ⚠️ Use arrow function instead

---

## 4. Bedah Kode & Error

### Contoh 1: Named Function dengan Annotation ✅

```typescript
function divide(a: number, b: number): number {
  return a / b;
}

// ✅ Semua annotation benar
// Arguments: a dan b keduanya number
// Return: number

// Cara memanggil:
divide(10, 2);   // ✅ 5
divide(10, 0);   // ✅ Infinity
```

---

### Contoh 2: Arrow Function dengan Annotation ✅

```typescript
const multiply = (a: number, b: number): number => {
  return a * b;
};

// ✅ Semua annotation benar
// Arguments: a dan b keduanya number
// Return: number

// Cara memanggil:
multiply(5, 3);   // ✅ 15
multiply(10, 10); // ✅ 100
```

---

### Contoh 3: Anonymous Function dengan Annotation ✅

```typescript
const subtract = function(a: number, b: number): number {
  return a - b;
};

// ✅ Semua annotation benar
// Arguments: a dan b keduanya number
// Return: number

// Cara memanggil:
subtract(10, 3);  // ✅ 7
subtract(5, 5);   // ✅ 0
```

---

### Contoh 4: Return Annotation yang Salah (Arrow Function) ❌

```typescript
const calculate = (a: number, b: number): string => {
  return a + b;  // ❌ number, bukan string!
};

// TypeScript Error:
// ❌ Type 'number' is not assignable to type 'string'.
```

---

### Contoh 5: Argument Annotation yang Salah (Named Function) ❌

```typescript
function greet(name: string, age: number): string {
  return `Hello ${name}, you are ${age} years old`;
}

// ✅ Benar
greet("John", 25);  // "Hello John, you are 25 years old"

// ❌ Salah - tipe tidak sesuai
greet("John", "25");  // Error: string tidak cocok dengan number
```

---

### Contoh 6: Multiple Functions dengan Annotation ✅

```typescript
// Named function
function add(a: number, b: number): number {
  return a + b;
}

// Arrow function
const subtract = (a: number, b: number): number => {
  return a - b;
}

// Anonymous function
const multiply = function(a: number, b: number): number {
  return a * b;
}

// Semua bisa dipanggil dengan cara yang sama:
add(10, 5);        // 15
subtract(10, 5);   // 5
multiply(10, 5);   // 50
```

---

### Contoh 7: Void Return Type (Semua Jenis) ✅

```typescript
// Named function dengan void
function log1(message: string): void {
  console.log(message);
}

// Arrow function dengan void
const log2 = (message: string): void => {
  console.log(message);
}

// Anonymous function dengan void
const log3 = function(message: string): void {
  console.log(message);
}

// Semua valid untuk function yang tidak return value
log1("Hello");
log2("World");
log3("TypeScript");
```

---

### Contoh 8: Complex Return Types (Union) ✅

```typescript
// Named function dengan union return type
function getValue(condition: boolean): number | string {
  return condition ? 100 : "error";
}

// Arrow function dengan union return type
const getData = (success: boolean): string | null => {
  return success ? "Data loaded" : null;
}

// Semua jenis function support complex types
```

---

## Ringkasan

| Jenis Function | Syntax Lengkap | Penggunaan Umum |
|----------------|----------------|-----------------|
| **Named Function** | `function name(arg: type): returnType {}` | Utility functions, methods |
| **Arrow Function** | `const name = (arg: type): returnType => {}` | Modern code, callbacks |
| **Anonymous Function** | `const name = function(arg: type): returnType {}` | Rarely used |

**Pola Annotation yang Konsisten:**
1. **Arguments**: `(arg1: type1, arg2: type2)` - setelah nama argument
2. **Return**: `: returnType` - setelah closing parentheses
3. Berlaku untuk SEMUA jenis function

**Best Practice:**
- ✅ Gunakan arrow function untuk sebagian besar kode
- ✅ Gunakan named function untuk utility functions
- ✅ SELALU annotate arguments
- ✅ SELALU annotate return type
- ⚠️ Hindari anonymous function dengan keyword `function` (gunakan arrow)

**Poin Penting:**
1. Syntax annotation sama untuk semua jenis function
2. Posisi annotation konsisten: arguments dulu, return kemudian
3. Tidak ada perbedaan annotation antara function keyword dan arrow function
4. TypeScript memperlakukan semua function sama untuk type checking
5. Pilih jenis function berdasarkan style dan use case, bukan karena annotation
