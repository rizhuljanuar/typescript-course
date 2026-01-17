# Pengenalan Basic Types

## 1. Inti Pembahasan (TL;DR)
Video ini memberikan **definisi "type" dalam TypeScript**: cara singkat untuk merujuk pada properti dan fungsi yang dimiliki oleh sebuah nilai (value). Type adalah label atau shortcut yang menggambarkan apa yang bisa dilakukan oleh sebuah value, seperti `string` (punya method `charAt`, `concat`, dll) atau interface `Todo` (punya properti `id`, `title`, `completed`).

---

## 2. Visualisasi Konsep (Apa itu Type?)

### Analogi Box (Type sebagai Shortcut)
```
┌─────────────────────────────────────────────────────────────┐
│                    📦 BOX NYA                               │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Isinya: "Hello World"                                       │
│                                                              │
└─────────────────────────────────────────────────────────────┘

         │
         │ Pertanyaan: Apa yang ada di dalam box ini?
         ▼

┌─────────────────────────────────────────────────────────────┐
│  JAWABAN 1: SINGKAT (TYPE) ✅                               │
├─────────────────────────────────────────────────────────────┤
│  "Ini adalah STRING"                                         │
│                                                              │
│  Mudah, singkat, langsung paham!                             │
└─────────────────────────────────────────────────────────────┘

         ATAU

┌─────────────────────────────────────────────────────────────┐
│  JAWABAN 2: DETAIL (PROPERTI & METHOD) ❌                  │
├─────────────────────────────────────────────────────────────┤
│  "Ini adalah value yang punya:                               │
│   • charAt()                                                 │
│   • concat()                                                 │
│   • includes()                                               │
│   • indexOf()                                                │
│   • toUpperCase()                                            │
│   • toLowerCase()                                            │
│   • trim()                                                   │
│   • ... dan banyak lagi!"                                   │
│                                                              │
│  Sangat panjang dan tidak praktis!                           │
└─────────────────────────────────────────────────────────────┘
```

### Konsep Type: Shortcut untuk Properti & Method
```
┌─────────────────────────────────────────────────────────────┐
│  VALUE: "Hello World"                                        │
└─────────────────────────────────────────────────────────────┘
         │
         │ Punya banyak properties & methods:
         │ • charAt(), concat(), includes(), indexOf(), dll
         │
         ↓
┌─────────────────────────────────────────────────────────────┐
│  TYPE: string                                                │
└─────────────────────────────────────────────────────────────┘
    (Shortcut/Singkatnya)
```

### Berbagai Value dan Type-nya
```
┌─────────────────────────────────────────────────────────────┐
│  VALUE                  │  TYPE (Shortcut)                  │
├─────────────────────────────────────────────────────────────┤
│  "Hello World"          │  string                           │
│  42                     │  number                           │
│  true/false             │  boolean                          │
│  null                   │  null                             │
│  undefined              │  undefined                        │
│  [1, 2, 3]              │  number[] (array)                │
│  { id: 1, name: "John" }│  object / interface               │
│  function () {}         │  function                         │
│  class User {}          │  class                            │
└─────────────────────────────────────────────────────────────┘
```

### Contoh Interface Type (Todo)
```
┌─────────────────────────────────────────────────────────────┐
│  INTERFACE: Todo                                             │
├─────────────────────────────────────────────────────────────┤
│  • id: number                                                │
│  • title: string                                             │
│  • completed: boolean                                        │
└─────────────────────────────────────────────────────────────┘
         │
         │ Type ini dibuat sebagai shortcut
         ▼
┌─────────────────────────────────────────────────────────────┐
│  KODE:                                                       │
├─────────────────────────────────────────────────────────────┤
│  interface Todo {                                           │
│    id: number;                                               │
│    title: string;                                            │
│    completed: boolean;                                       │
│  }                                                           │
│                                                              │
│  const todo = response.data as Todo;                         │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### A. Gameplan Setiap Topik

Untuk setiap topik di kursus ini, kita akan mengikuti alur:
1. **Definisi & Overview** → Apa itu topik ini?
2. **Mengapa Kita Peduli?** → Seberapa sering dipakai?
3. **Contoh Kode** → Praktek di code editor
4. **Kapan Menggunakannya?** → Situasi yang tepat

### B. Apa itu Type? (Definisi)

#### Definisi Resmi (Versi Instruktur)
> "Dalam TypeScript, **type** adalah cara mudah untuk merujuk pada properti dan fungsi yang dimiliki oleh sebuah nilai (value)."

#### Breaking Down the Definition

##### 1. Apa itu Value?
**Value** dalam JavaScript/TypeScript adalah apa pun yang bisa diassign ke variable:
- String: `"Hello"`
- Number: `42`
- Boolean: `true/false`
- Null: `null`
- Undefined: `undefined`
- Object: `{ id: 1 }`
- Function: `function() {}`
- Class: `class User {}`
- Array: `[1, 2, 3]`

**Semua value ini punya type!**

##### 2. Apa itu Properties & Functions?
Setiap value punya properties dan functions yang bisa digunakan:
- String punya: `charAt()`, `concat()`, `includes()`, `indexOf()`, dll
- Array punya: `push()`, `pop()`, `map()`, `filter()`, dll
- Object punya: properti yang didefinisikan di dalamnya

##### 3. Kenapa Perlu "Shortcut"?
Misalnya, jika seseorang bertanya:
> "Apa yang ada di box ini?"

**Jawaban tanpa type (tidak praktis):**
> "Ini adalah value yang punya function charAt(), concat(), includes(), indexOf(), dan lain-lain..."

**Jawaban dengan type (praktis):**
> "Ini adalah STRING!" ✅

**Type** adalah shortcut yang menjelaskan semua capabilities sebuah value dalam satu kata/singkatan.

### C. Contoh Type yang Sudah Kita Pakai

#### Primitive Types (Built-in)
```typescript
const text = "Hello";      // Type: string
const age = 25;            // Type: number
const isActive = true;     // Type: boolean
const nothing = null;      // Type: null
const notDefined = undefined; // Type: undefined
```

#### Custom Type (Interface)
Dari project pertama kita:

```typescript
// Membuat type baru dengan interface
interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

// Menggunakan type tersebut
const todo = response.data as Todo;
```

**Kenapa ini membantu?**
- Tanpa interface: "Ini object dengan id, title, dan completed" (panjang)
- Dengan interface: "Ini Todo" (singkat & jelas!)

### D. Setiap Value Punya Type

Aturan penting di TypeScript:
> **Every value has a type, every single one of them.**

Contoh:
```typescript
// Primitive values
const name = "John";         // Type: string
const count = 10;            // Type: number
const isTrue = true;         // Type: boolean

// Complex values
const list = [1, 2, 3];      // Type: number[]
const user = {               // Type: object
  id: 1,
  name: "John"
};
const greet = () => {};      // Type: function
```

---

## 4. Ringkasan Konsep

### Table: Type vs Value

| Aspek | Penjelasan |
|-------|------------|
| **Value** | Data yang disimpan dalam variable |
| **Type** | Label/shortcut yang menjelaskan capabilities sebuah value |
| **Properties** | Karakteristik atau data yang dimiliki value |
| **Functions/Methods** | Aksi yang bisa dilakukan oleh value |

### Type sebagai Shortcut

#### Contoh String
```
INSTEAD OF saying:
"Value dengan charAt(), concat(), includes(), indexOf(), toUpperCase(), toLowerCase(), trim()..."

WE SAY:
"string"
```

#### Contoh Interface Todo
```
INSTEAD OF saying:
"Object dengan id (number), title (string), completed (boolean)..."

WE SAY:
"Todo"
```

---

## 5. Istilah Penting

### Type
Shortcut untuk merujuk pada properti dan fungsi yang dimiliki sebuah value.

### Value
Apa pun yang bisa diassign ke variable dalam JavaScript/TypeScript.

### Interface
Cara membuat custom type di TypeScript untuk mendefinisikan struktur object.

### Type Annotation
Cara memberi tahu TypeScript tentang type sebuah variable secara eksplisit.

**Langkah Selanjutnya:** Kita akan memperdalam pemahaman tentang types di video berikutnya! 🚀
