# Contoh Kode: Types dalam Praktek

## 1. Inti Pembahasan (TL;DR)
Video ini menunjukkan **contoh kode langsung** untuk memahami types: bagaimana TypeScript mengetahui type dari variable (built-in objects, plain objects, classes) dan memberikan **autocomplete** serta **error checking** berdasarkan type tersebut.

---

## 2. Visualisasi Konsep (Type System in Action)

### TypeScript Type Inference
```
┌─────────────────────────────────────────────────────────────┐
│  KODE YANG DITULIS                                          │
├─────────────────────────────────────────────────────────────┤
│  const today = new Date();                                  │
└─────────────────────────────────────────────────────────────┘
         │
         │ TypeScript menganalisis kode
         ▼
┌─────────────────────────────────────────────────────────────┐
│  TYPE INFERENCE                                             │
├─────────────────────────────────────────────────────────────┤
│  today: Date                                                 │
│                                                              │
│  TypeScript otomatis tahu ini adalah Date!                  │
└─────────────────────────────────────────────────────────────┘
         │
         │ Berdasarkan type, TypeScript bisa:
         ▼
┌─────────────────────────────────────────────────────────────┐
│  AUTOCOMPLETE & ERROR CHECKING                              │
├─────────────────────────────────────────────────────────────┤
│  today.                                                      │
│  • getDate()                                                 │
│  • getMonth()                                                │
│  • getFullYear()                                             │
│  • toDateString()                                            │
│  • ... (semua method Date)                                  │
│                                                              │
│  today.nonExistentMethod() // ❌ Error!                     │
└─────────────────────────────────────────────────────────────┘
```

### Perbedaan Type Display
```
┌─────────────────────────────────────────────────────────────┐
│  BUILT-IN OBJECT (Ada Nama Type)                            │
├─────────────────────────────────────────────────────────────┤
│  const today = new Date();                                  │
│  // Type: Date ✅ (Nama jelas & singkat)                    │
└─────────────────────────────────────────────────────────────┘

         VS

┌─────────────────────────────────────────────────────────────┐
│  PLAIN OBJECT (Tidak Ada Nama Type)                         │
├─────────────────────────────────────────────────────────────┤
│  const person = { age: 20 };                                │
│  // Type: { age: number; } ❌ (Langsung properti)          │
└─────────────────────────────────────────────────────────────┘
```

### Berbagai Type Objects
```
┌─────────────────────────────────────────────────────────────┐
│  DATE OBJECT (Built-in)                                     │
├─────────────────────────────────────────────────────────────┤
│  const today = new Date();                                  │
│  today: Date                                                 │
│  • Punya banyak methods (getDate, getMonth, dll)            │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  PLAIN OBJECT (Anonymous)                                   │
├─────────────────────────────────────────────────────────────┤
│  const person = { age: 20 };                                │
│  person: { age: number; }                                   │
│  • Hanya punya properti age                                  │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  CLASS INSTANCE (Custom Type)                               │
├─────────────────────────────────────────────────────────────┤
│  class Color {}                                              │
│  const red = new Color();                                   │
│  red: Color                                                 │
│  • Tergantung implementasi class                            │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### A. Setup Workspace

#### Membuat Folder untuk Code Snippets
```bash
cd workspace
mkdir features
cd features
code .
```

#### Membuat File Baru
- Buat file: `types.ts`
- Ini akan berisi semua contoh kode untuk belajar types

### B. Contoh 1: Built-in Object (Date)

#### Kode
```typescript
const today = new Date();
```

#### Apa yang Terjadi?
1. **TypeScript Menganalisis**
   - TypeScript lihat `new Date()`
   - TypeScript tahu ini membuat object Date
   - TypeScript beri type: `Date`

2. **Hover untuk Melihat Type**
   ```typescript
   const today = new Date();
   // Hover di atas 'today' akan menunjukkan:
   // const today: Date
   ```

3. **Autocomplete Berdasarkan Type**
   ```typescript
   today.;  // TypeScript tampilkan semua method Date
   ```
   Akan muncul:
   - `getDate()`
   - `getMonth()`
   - `getFullYear()`
   - `toDateString()`
   - Dan banyak lagi...

4. **Error Checking**
   ```typescript
   today.nonExistentMethod();  // ❌ ERROR
   // Property 'nonExistentMethod' does not exist on type 'Date'
   ```

**Kenapa Bisa Begini?**
- TypeScript punya **internal definition** tentang apa itu Date
- TypeScript tahu semua properties dan methods yang dimiliki Date
- TypeScript gunakan info ini untuk autocomplete dan error checking

### C. Contoh 2: Plain Object (Anonymous)

#### Kode
```typescript
const person = { age: 20 };
```

#### Apa yang Terjadi?
1. **TypeScript Menganalisis**
   - TypeScript lihat object literal `{ age: 20 }`
   - TypeScript tidak ada nama untuk type ini
   - TypeScript beri type berdasarkan strukturnya langsung

2. **Hover untuk Melihat Type**
   ```typescript
   const person = { age: 20 };
   // Hover di atas 'person' akan menunjukkan:
   // const person: { age: number; }
   ```

3. **Perbedaan dengan Built-in**
   - Built-in (Date): Punya nama type yang jelas
   - Plain object: Type langsung berupa struktur object-nya

4. **Error Checking Tetap Jalan**
   ```typescript
   person.name;  // ❌ ERROR
   // Property 'name' does not exist on type '{ age: number; }'
   ```

### D. Contoh 3: Class Instance

#### Kode
```typescript
class Color {}

const red = new Color();
```

#### Apa yang Terjadi?
1. **Mendefinisikan Class**
   ```typescript
   class Color {}
   // Class ini adalah type baru!
   // Type name: Color
   ```

2. **Membuat Instance**
   ```typescript
   const red = new Color();
   // Type: Color
   ```

3. **Hover untuk Melihat Type**
   ```typescript
   const red = new Color();
   // Hover di atas 'red' akan menunjukkan:
   // const red: Color
   ```

4. **Autocomplete (Kosong untuk Sekarang)**
   ```typescript
   red.;  // Tidak ada autocomplete
   // Karena class Color belum punya properties/methods
   ```

5. **Error Checking Tetap Jalan**
   ```typescript
   red.anyProperty;  // ❌ ERROR
   // Property 'anyProperty' does not exist on type 'Color'
   ```

---

## 4. Bedah Kode Lengkap

### File: types.ts
```typescript
// CONTOH 1: Built-in Object (Date)
const today = new Date();
// Type: Date

// TypeScript tahu semua methods Date:
today.getDate();
today.getMonth();
today.getFullYear();
today.toDateString();

// Error jika method tidak ada:
today.nonExistentMethod();  // ❌ ERROR

// CONTOH 2: Plain Object (Anonymous)
const person = { age: 20 };
// Type: { age: number; }

// Bisa akses properti yang ada:
console.log(person.age);  // ✅ OK

// Error jika properti tidak ada:
person.name;  // ❌ ERROR
// Property 'name' does not exist on type '{ age: number; }'

// CONTOH 3: Class Instance
class Color {}

const red = new Color();
// Type: Color

// Tidak ada properties/methods (kosong):
red.;  // Tidak ada autocomplete

// Error jika property tidak ada:
red.anyProperty;  // ❌ ERROR
// Property 'anyProperty' does not exist on type 'Color'
```

---

## 5. Perbandingan: Type Display

### Tabel: Cara TypeScript Menampilkan Type
| Jenis Object | Kode | Type yang Ditampilkan | Nama Type |
|--------------|------|----------------------|-----------|
| **Built-in** | `new Date()` | `Date` | ✅ Ada nama jelas |
| **Plain Object** | `{ age: 20 }` | `{ age: number; }` | ❌ Langsung struktur |
| **Class** | `new Color()` | `Color` | ✅ Ada nama jelas |
| **Interface** | `response.data as Todo` | `Todo` | ✅ Ada nama jelas |

### Kenapa Perbedaan Ini?

#### Built-in & Class & Interface
```typescript
// Punya nama type yang jelas
const today = new Date();        // Type: Date
const red = new Color();         // Type: Color
const todo = data as Todo;       // Type: Todo

// Singkat & mudah dimengerti!
```

#### Plain Object (Tanpa Nama)
```typescript
// Tidak punya nama type
const person = { age: 20 };

// TypeScript tampilkan strukturnya langsung:
// Type: { age: number; }

// Solusi: Gunakan interface!
interface Person {
  age: number;
}

const person: Person = { age: 20 };
// Type: Person ✅ Lebih jelas!
```

---

## 6. Ringkasan

### Konsep Utama
1. **Type Inference**: TypeScript otomatis tahu type dari value
2. **Autocomplete**: Berdasarkan type, TypeScript tampilkan properties/methods yang valid
3. **Error Checking**: TypeScript beri error jika mengakses property/method yang tidak ada

### Tiga Contoh Types
| Example | Code | Type | Autocomplete? |
|---------|------|------|---------------|
| **Date** | `new Date()` | `Date` | ✅ Banyak methods |
| **Plain Object** | `{ age: 20 }` | `{ age: number; }` | ✅ Properti yang ada |
| **Class** | `new Color()` | `Color` | ✅ (sesuai implementasi) |

### Takeaway
> "TypeScript menggunakan types untuk memberikan autocomplete dan mencegah error. Types adalah shortcut yang menjelaskan apa yang bisa dilakukan oleh sebuah value!"

**Langkah Selanjutnya:** Kita akan membahas kapan menggunakan types dalam project nyata! 🚀
