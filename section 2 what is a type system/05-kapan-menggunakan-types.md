# Kapan Menggunakan Types?

## 1. Inti Pembahasan (TL;DR)
Jawaban singkatnya: **TYPES DIGUNAKAN DI MANA SAJA!** Dalam TypeScript, setiap value otomatis punya type, dan TypeScript akan menggunakan types tersebut untuk mengecek kualitas kode dan mendeteksi error. Tidak bisa menghindari types—ini adalah bagian inherent dari TypeScript.

---

## 2. Visualisasi Konsep (Types Everywhere)

### Types dalam Setiap Bagian Kode
```
┌─────────────────────────────────────────────────────────────┐
│              APLIKASI TYPESCRIPT                            │
└─────────────────────────────────────────────────────────────┘
         │
         │ Setiap value punya type!
         ▼
┌─────────────────────────────────────────────────────────────┐
│  VARIABLES                                                   │
├─────────────────────────────────────────────────────────────┤
│  const name: string = "John";                               │
│  const age: number = 25;                                    │
│  const isActive: boolean = true;                            │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  FUNCTION PARAMETERS                                         │
├─────────────────────────────────────────────────────────────┤
│  function greet(name: string, age: number) {                │
│    // ...                                                    │
│  }                                                           │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  RETURN VALUES                                               │
├─────────────────────────────────────────────────────────────┤
│  function getUser(): User {                                  │
│    return { id: 1, name: "John" };                          │
│  }                                                           │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  OBJECTS & INTERFACES                                        │
├─────────────────────────────────────────────────────────────┤
│  interface Todo {                                           │
│    id: number;                                               │
│    title: string;                                            │
│  }                                                           │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  ARRAYS                                                      │
├─────────────────────────────────────────────────────────────┤
│  const numbers: number[] = [1, 2, 3];                        │
│  const users: User[] = [];                                   │
└─────────────────────────────────────────────────────────────┘
```

### Alur Kerja TypeScript dengan Types
```
┌─────────────────────────────────────────────────────────────┐
│  ANDA MENULIS KODE                                           │
└─────────────────────────────────────────────────────────────┘
         │
         │ Setiap value yang Anda buat
         ▼
┌─────────────────────────────────────────────────────────────┐
│  TYPESCRIPT MENGANALISIS                                      │
├─────────────────────────────────────────────────────────────┤
│  • Setiap variable punya type                                │
│  • Setiap function punya type                                │
│  • Setiap return value punya type                            │
│  • Setiap object punya type                                  │
└─────────────────────────────────────────────────────────────┘
         │
         │ TypeScript gunakan types untuk:
         ▼
┌─────────────────────────────────────────────────────────────┐
│  ERROR CHECKING & QUALITY CONTROL                            │
├─────────────────────────────────────────────────────────────┤
│  ✅ Cek typo pada property names                             │
│  ✅ Cek tipe data yang tidak sesuai                          │
│  ✅ Cek function arguments yang salah                        │
│  ✅ Beri autocomplete yang cerdas                            │
│  ✅ Refactoring yang aman                                   │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### A. Fakta: Types Tidak Bisa Dihindari

#### Side Effect dari Menggunakan TypeScript
> "Setiap value yang Anda define dalam aplikasi akan memiliki type yang terkait dengannya, baik Anda menyadarinya atau tidak."

**Contoh:**
```typescript
// EXPLICIT TYPE (Anda tulis sendiri)
const name: string = "John";

// IMPLICIT TYPE (TypeScript infer otomatis)
const age = 25;  // TypeScript tahu ini number
```

Dalam kedua kasus, **type tetap ada**!

#### TypeScript Selalu Mengecek
```typescript
// TypeScript selalu di belakang layar
// mengecek kualitas kode menggunakan types

// Contoh 1: Variable
const count = 10;  // Type: number (implicit)
count = "hello";   // ❌ ERROR: Type 'string' tidak bisa assign ke 'number'

// Contoh 2: Function
function add(a: number, b: number) {
  return a + b;
}

add(5, 10);        // ✅ OK
add("5", "10");    // ❌ ERROR: Argument harus number
```

### B. Types Digunakan di Mana Saja?

#### 1. Variables
```typescript
// Primitive types
const name: string = "John";
const age: number = 25;
const isActive: boolean = true;
const nothing: null = null;
const notDefined: undefined = undefined;

// Array types
const numbers: number[] = [1, 2, 3];
const names: string[] = ["John", "Jane"];
```

#### 2. Function Parameters
```typescript
function greet(name: string, age: number) {
  console.log(`Hi ${name}, you're ${age} years old`);
}

greet("John", 25);      // ✅ OK
greet(123, true);       // ❌ ERROR: Type salah
```

#### 3. Return Values
```typescript
function getUser(): User {
  return {
    id: 1,
    name: "John",
    email: "john@example.com"
  };
}

// TypeScript tahu return type adalah User
const user = getUser();
console.log(user.name);  // ✅ Autocomplete bekerja
```

#### 4. Object Properties
```typescript
interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

const todo: Todo = {
  id: 1,
  title: "Learn TypeScript",
  completed: false
};

todo.id;         // ✅ OK
todo.finished;   // ❌ ERROR: Property tidak ada
```

#### 5. Class Instances
```typescript
class User {
  name: string;
  age: number;

  constructor(name: string, age: number) {
    this.name = name;
    this.age = age;
  }
}

const user = new User("John", 25);
// Type: User
```

### C. TypeScript Menggunakan Types untuk Quality Control

#### Error Detection
```typescript
interface User {
  id: number;
  name: string;
}

function processUser(user: User) {
  console.log(user.name);  // ✅ OK
  console.log(user.email); // ❌ ERROR: Property 'email' tidak ada
}

const john = { id: 1, name: "John" };
processUser(john);  // ✅ OK

const invalid = { id: 1 };
processUser(invalid);  // ❌ ERROR: Missing property 'name'
```

#### Autocomplete
```typescript
const date = new Date();
date.;  // TypeScript tampilkan semua methods Date:
// - getDate()
// - getMonth()
// - getFullYear()
// - toDateString()
// - dll...
```

#### Refactoring Safety
```typescript
interface Todo {
  id: number;
  title: string;
}

function logTodo(todo: Todo) {
  console.log(todo.id, todo.title);
}

// Jika interface diubah, TypeScript akan beri error
// di semua tempat yang tidak sesuai!
```

---

## 4. Perbandingan: Dengan vs Tanpa Types

### Tanpa Types (JavaScript)
```javascript
// Anda tidak tahu type apa pun
function process(data) {
  // Apa itu 'data'?
  // Object? Array? String? Number?
  // Tidak ada bantuan!
  console.log(data.name);  // Mungkin error saat runtime
}
```

### Dengan Types (TypeScript)
```typescript
// Type jelas
function process(data: User) {
  // 'data' adalah User
  // TypeScript tahu semua properties User
  console.log(data.name);  // ✅ Safe dengan autocomplete
}
```

---

## 5. Ringkasan

### Jawaban Pertanyaan: Kapan Menggunakan Types?

| Pertanyaan | Jawaban |
|------------|---------|
| **Kapan types digunakan?** | **DI MANA SAJA!** |
| **Bisa menghindari types?** | **TIDAK BISA!** (ini inherent TypeScript) |
| **Siapa yang menentukan types?** | **Anda (explicit) atau TypeScript (implicit)** |
| **Apa fungsi types?** | **Error checking & quality control** |

### Points to Remember
1. ✅ **Every value has a type** - tidak ada exception
2. ✅ **TypeScript selalu gunakan types** - untuk mengecek kode
3. ✅ **Tidak bisa menghindari types** - ini bagian dari TypeScript
4. ✅ **Types bekerja di background** - membantu kualitas kode

### Takeaway
> "Types bukan sesuatu yang Anda 'gunakan' secara aktif—types adalah bagian fundamental dari TypeScript yang SELALU ada dan bekerja di belakang layar untuk menjaga kualitas kode Anda!"

### Apa Selanjutnya?
Kita akan move on ke feature/feature lain di TypeScript!

**Langkah Selanjutnya:** Kita akan membahas fitur TypeScript berikutnya! 🚀
