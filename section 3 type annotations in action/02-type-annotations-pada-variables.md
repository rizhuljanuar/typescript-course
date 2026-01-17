# Type Annotations pada Variables

## 1. Inti Pembahasan (TL;DR)
Video ini menunjukkan cara menggunakan **type annotations** pada variables dengan syntax `variableName: type = value`. Type annotations memberi tahu TypeScript bahwa variable HANYA bisa menerima value dengan type tertentu, dan TypeScript akan memberi error jika kita mencoba mengassign type yang berbeda.

---

## 2. Visualisasi Konsep (Type Annotation Syntax)

### Syntax Dasar Type Annotation
```
┌─────────────────────────────────────────────────────────────┐
│  const/let variableName: type = value;                       │
│                      ↑                                       │
│                      └─ Type annotation di sini              │
└─────────────────────────────────────────────────────────────┘

Contoh:
┌─────────────────────────────────────────────────────────────┐
│  const apples: number = 5;                                   │
│               ↑                                               │
│               └─ "Hanya bisa number!"                       │
└─────────────────────────────────────────────────────────────┘
```

### Alur Error Checking dengan Type Annotations
```
┌─────────────────────────────────────────────────────────────┐
│  TYPE ANNOTATION DIBUAT                                      │
├─────────────────────────────────────────────────────────────┤
│  let apples: number = 5;                                     │
│  // TypeScript ingat: "apples HANYA boleh number!"          │
└─────────────────────────────────────────────────────────────┘
         │
         │ Reassign dengan type yang sama
         ▼
┌─────────────────────────────────────────────────────────────┐
│  ✅ BOLEH: Reassign dengan type yang sama                   │
├─────────────────────────────────────────────────────────────┤
│  apples = 10;  // ✅ OK, masih number                       │
└─────────────────────────────────────────────────────────────┘

         │
         │ Reassign dengan type berbeda
         ▼
┌─────────────────────────────────────────────────────────────┐
│  ❌ ERROR: Reassign dengan type berbeda                     │
├─────────────────────────────────────────────────────────────┤
│  apples = "hello";  // ❌ ERROR!                            │
│  // Type 'string' is not assignable to type 'number'        │
└─────────────────────────────────────────────────────────────┘
```

### Berbagai Tipe dengan Type Annotations
```
┌─────────────────────────────────────────────────────────────┐
│  PRIMITIVE TYPES                                             │
├─────────────────────────────────────────────────────────────┤
│  let count: number = 5;           // Angka                  │
│  let name: string = "John";       // Teks                   │
│  let isActive: boolean = true;    // True/False             │
│  let nothing: null = null;        // Null                   │
│  let notDefined: undefined = undefined; // Undefined        │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  OBJECT TYPES                                                │
├─────────────────────────────────────────────────────────────┤
│  let now: Date = new Date();     // Built-in object         │
│  let user: User = new User();    // Custom class            │
│  let todo: Todo = {              // Interface               │
│    id: 1,                                                  │
│    title: "Learn TS"                                      │
│  };                                                         │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### A. Setup Folder untuk Type Annotations

#### Struktur Folder
```bash
annotations/
└── variables.ts
```

### B. Contoh 1: Number Type

#### Kode Dasar
```typescript
const apples: number = 5;
```

#### Apa yang Terjadi?
1. **Type Annotation Ditambahkan**
   - `: number` memberi tahu TypeScript
   - Variable `apples` HANYA bisa berisi number

2. **Error jika Type Berbeda (Initial Assignment)**
   ```typescript
   const apples: number = true;  // ❌ ERROR
   // Type 'boolean' is not assignable to type 'number'
   ```

3. **Error jika Type Berbeda (Reassignment)**
   ```typescript
   let apples: number = 5;
   apples = 10;         // ✅ OK (masih number)
   apples = "hello";   // ❌ ERROR
   // Type 'string' is not assignable to type 'number'
   ```

### C. Contoh 2: String Type

#### Kode
```typescript
let speed: string = 'fast';
```

#### Testing
```typescript
speed = 'slow';      // ✅ OK
speed = 100;         // ❌ ERROR: number
// Type 'number' is not assignable to type 'string'
```

### D. Contoh 3: Boolean Type

#### Kode
```typescript
let hasName: boolean = true;
```

#### Testing
```typescript
hasName = false;     // ✅ OK
hasName = 'true';    // ❌ ERROR: string
// Type 'string' is not assignable to type 'boolean'
```

### E. Contoh 4: Null Type

#### Kode
```typescript
let nothingMuch: null = null;
```

#### Catatan Penting: Nama Value = Nama Type
Ini adalah contoh pertama di mana nama value SAMA dengan nama type:
```typescript
// Value: null
// Type: null
let nothingMuch: null = null;
```

**Ini Akan Sering Terlihat di TypeScript!**
- Lain kali: `undefined`, `void`, dll
- Akan dibahas detail di lecture terpisah

### F. Contoh 5: Undefined Type

#### Kode
```typescript
let nothing: undefined = undefined;
```

#### Catatan Penting: Lagi, Nama Value = Nama Type
```typescript
// Value: undefined
// Type: undefined
let nothing: undefined = undefined;
```

### G. Contoh 6: Built-in Objects (Date)

#### Kode
```typescript
// Built-in Objects
let now: Date = new Date();
```

#### Penjelasan
- `now` variable dengan type `Date`
- Hanya bisa diassign instance dari `Date` class

#### Testing
```typescript
now = new Date();          // ✅ OK
now = '2024-01-12';        // ❌ ERROR: string
// Type 'string' is not assignable to type 'Date'
```

---

## 4. Bedah Kode Lengkap

### File: annotations/variables.ts
```typescript
// NUMBER
let apples: number = 5;
apples = 10;         // ✅ OK
apples = 'hello';    // ❌ ERROR

// STRING
let speed: string = 'fast';
speed = 'slow';      // ✅ OK
speed = 100;         // ❌ ERROR

// BOOLEAN
let hasName: boolean = true;
hasName = false;     // ✅ OK
hasName = 'true';    // ❌ ERROR

// NULL
let nothingMuch: null = null;
// Catatan: nama value = nama type

// UNDEFINED
let nothing: undefined = undefined;
// Catatan: nama value = nama type

// BUILT-IN OBJECTS
let now: Date = new Date();
now = new Date();    // ✅ OK
now = 'date';        // ❌ ERROR
```

---

## 5. Perbandingan: Dengan vs Tanpa Type Annotation

### Tanpa Type Annotation (Type Inference)
```typescript
let apples = 5;      // TypeScript infer: number
apples = 10;         // ✅ OK
apples = 'hello';    // ❌ ERROR (masih dicek!)
```

### Dengan Type Annotation (Explicit)
```typescript
let apples: number = 5;  // Eksplisit: number
apples = 10;             // ✅ OK
apples = 'hello';        // ❌ ERROR (pesan sama)
```

### Apa Bedanya?
| Aspek | Tanpa Annotation | Dengan Annotation |
|-------|------------------|-------------------|
| **Type** | Di-infer otomatis | Ditulis eksplisit |
| **Error checking** | Sama-sama kuat | Sama-sama kuat |
| **Keterbacaan** | Kurang jelas | Lebih jelas |
| **Kode** | Lebih pendek | Lebih panjang |

---

## 6. Ringkasan

### Syntax Type Annotation
```typescript
const/let variableName: type = value;
                   ↑
                   └─ Tipe data yang diinginkan
```

### Contoh untuk Berbagai Types
| Type | Contoh Kode |
|------|-------------|
| **number** | `let count: number = 5;` |
| **string** | `let name: string = "John";` |
| **boolean** | `let isActive: boolean = true;` |
| **null** | `let nothing: null = null;` |
| **undefined** | `let notDefined: undefined = undefined;` |
| **Date** | `let now: Date = new Date();` |

### Aturan Penting
1. ✅ **Type annotation membatasi** apa yang bisa diassign ke variable
2. ✅ **Error langsung muncul** jika mencoba assign type yang salah
3. ✅ **Berlaku untuk semua types** (primitive, object, function, dll)
4. ⚠️ **Beberapa types** punya nama yang sama dengan valuenya (`null`, `undefined`)

### Takeaway
> "Type annotations adalah cara eksplisit untuk memberi tahu TypeScript: 'Variable ini HANYA boleh berisi type ini!'"

**Langkah Selanjutnya:** Kita akan lihat type annotations untuk objects, arrays, dan functions! 🚀
