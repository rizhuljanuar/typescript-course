# Refactoring Get Method dengan Keyof Generic

## 1. Inti Pembahasan (TL;DR)

Kita akan memperbaiki method `get` pada class `Attributes` menggunakan **generics dengan constraint `keyof`**. Tujuannya: ketika kita memanggil `get("name")`, TypeScript otomatis tahu bahwa return type-nya adalah `string`. Ketika memanggil `get("age")`, return type-nya otomatis `number`. Ini dicapai dengan menggunakan **generic type parameter `K extends keyof T`** dan **indexed access type `T[K]`** untuk return type.

---

## 2. Visualisasi Konsep (Type System)

### Diagram: Tujuan Method Get

```
┌─────────────────────────────────────────────────────────────┐
│  INTERFACE UserProps                                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  interface UserProps {                                       │
│    name: string;     // ← Key "name" → Type "string"        │
│    age: number;      // ← Key "age"  → Type "number"         │
│    id: number;       // ← Key "id"   → Type "number"         │
│  }                                                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
                           │
                           │ Method get melakukan lookup
                           ▼
┌─────────────────────────────────────────────────────────────┐
│  METHOD GET - AUTO TYPE INFERENCE                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  get("name")  →  string  ✓                                  │
│  get("age")   →  number   ✓                                  │
│  get("id")    →  number   ✓                                  │
│  get("xyz")   →  ERROR! (Key tidak ada di interface)        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Diagram: Generic Syntax Breakdown

```
get<K extends keyof T>(key: K): T[this[K]]

│     │                │      │      │
│     │                │      │      └─ RETURN TYPE: Indexed Access
│     │                │      │         Lookup type K dari interface T
│     │                │      │
│     │                │      └─ PARAMETER: Argument dengan type K
│     │                │         (hanya bisa salah satu key dari T)
│     │                │
│     │                └─ CONSTRAINT: K harus salah satu key dari T
│     │                   (name, age, atau id untuk UserProps)
│     │
│     └─ GENERIC TYPE PARAMETER: K mewakili "key" dari object
│
└─ METHOD NAME
```

### Tabel: Perubahan Syntax

| Element | Sebelum (Tanpa Generic) | Sesudah (Dengan Generic Keyof) |
|---------|------------------------|--------------------------------|
| **Argument** | `key: string` | `key: K` (dengan constraint `keyof T`) |
| **Return Type** | `any` (tidak aman) | `T[K]` (type sesuai key) |
| **Type Safety** | ❌ Bisa pass sembarang string | ✅ Hanya bisa pass key yang ada di interface |
| **Return Inference** | ❌ Selalu return `any` | ✅ Return type sesuai dengan key |
| **Error Detection** | ❌ Error di runtime | ✅ Error di compile time |

### Flow: Bagaimana `T[K]` Bekerja

```
┌──────────────────────────────────────────────────────────┐
│  PROSES TYPE INFERENCE get<K extends keyof T>(key: K)    │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  1. USER MEMANGGIL:                                      │
│     attrs.get("name")                                    │
│                                                          │
│  2. TYPESRIPT MENGANALISIS:                              │
│     T = UserProps                                        │
│     K = "name" (di-infer dari string "name")             │
│                                                          │
│  3. CONSTRAINT CHECK:                                    │
│     extends keyof T → "name" extends keyof UserProps?    │
│     → Ya! "name" ada di UserProps ✓                      │
│                                                          │
│  4. RETURN TYPE CALCULATION:                             │
│     T[K] → UserProps["name"] → string                    │
│                                                          │
│  5. HASIL:                                               │
│     const name = attrs.get("name");                      │
│     // name: string (auto-inferred!) ✓                  │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Problem Statement

Instruktur mengingatkan kembali tentang tujuan kita dengan method `get`:

**Sebelumnya (Masalah):**
```typescript
class Attributes<T> {
  get(propName: string): any {
    return this.data[propName];
  }
}
```

**Masalah:**
- Return type selalu `any` (tidak type-safe)
- Bisa pass sembarang string, bahkan key yang tidak ada
- Tidak ada hubungan antara argument dan return type

**Tujuan:**
```typescript
const name = attrs.get("name");  // Kita mau: name: string
const age = attrs.get("age");    // Kita mau: age: number
const id = attrs.get("id");      // Kita mau: id: number
```

---

### Konsep B: Generic dengan Constraint `keyof`

Instruktur mulai dengan **rename argument** (opsional):
```typescript
// Sebelum
get(propName: string): any { ... }

// Sesudah (hanya rename, belum ada perubahan functional)
get(key: string): any { ... }
```

Sekarang, mari tambahkan **generic dengan constraint**:

```typescript
class Attributes<T> {
  get<K extends keyof T>(key: K): T[K] {
    return this.data[key];
  }
}
```

---

### Konsep C: Breakdown Syntax (Bagian per Bagian)

Instruktur menjelaskan **dua kali** dengan sangat detail. Mari kitauraikan:

#### Bagian 1: `<K extends keyof T>`

Ini adalah **generic constraint**:

```typescript
<K extends keyof T>
```

**Penjelasan:**
- `K` = Generic type parameter (bisa diganti nama lain, tapi konvensi pakai `K` untuk "Key")
- `extends` = Keyword untuk constraint (membatasi type)
- `keyof T` = Operator keyof yang menghasilkan union of all keys dari `T`

**Contoh dengan UserProps:**
```typescript
interface UserProps {
  name: string;
  age: number;
  id: number;
}

// keyof UserProps = "name" | "age" | "id"

// K extends keyof UserProps berarti:
// K bisa "name" ATAU "age" ATAU "id"
// Tidak bisa string lain!
```

**Constraint Function:**
```typescript
// ✅ BOLEH - Karena "name" ada di UserProps
attrs.get<UserProps>("name");

// ✅ BOLEH - Karena "age" ada di UserProps
attrs.get<UserProps>("age");

// ❌ ERROR - Karena "xyz" TIDAK ada di UserProps
attrs.get<UserProps>("xyz");
// Error: Argument of type '"xyz"' is not assignable to parameter of type '"name" | "age" | "id"'
```

---

#### Bagian 2: `(key: K)`

Ini adalah **parameter dengan type K**:

```typescript
(key: K)
```

**Penjelasan:**
- Argument `key` harus memiliki type `K`
- Karena `K` sudah di-constraint oleh `keyof T`
- Maka `key` hanya bisa berupa salah satu keys dari `T`

**Implikasi:**
- Tidak bisa sembarang string!
- Hanya bisa key yang benar-benar ada di interface
- Error di **compile time**, bukan runtime

---

#### Bagian 3: `: T[K]`

Ini adalah **Indexed Access Type** untuk return type:

```typescript
: T[K]
```

**Penjelasan:**
- `T[K]` = Lookup type `K` dari interface `T`
- Mirip dengan object lookup, tapi untuk **types**, bukan values
- Hasilnya adalah **type dari property** yang di-lookup

**Analogi dengan Object Lookup:**

```javascript
// OBJECT LOOKUP (Runtime)
const colors = {
  red: '#FF0000',
  blue: '#0000FF'
};

const redColor = colors.red;      // → '#FF0000'
const blueColor = colors['blue']; // → '#0000FF'

// TYPE LOOKUP (Compile Time)
interface Colors {
  red: string;
  blue: number;
}

type RedType = Colors['red'];   // → string
type BlueType = Colors['blue']; // → number
```

**Dengan UserProps:**
```typescript
interface UserProps {
  name: string;
  age: number;
  id: number;
}

type NameType = UserProps['name']; // → string
type AgeType = UserProps['age'];   // → number
type IdType = UserProps['id'];     // → number
```

**Ketika K digunakan secara dinamis:**
```typescript
get<K extends keyof T>(key: K): T[K]

// Jika K = "name"
// Maka T[K] = UserProps["name"] = string

// Jika K = "age"
// Maka T[K] = UserProps["age"] = number
```

---

### Konsep D: Demonstrasi Penggunaan

Instruktur menunjukkan cara testing kode ini:

```typescript
// Import UserProps
import { UserProps } from './User';

// Buat instance Attributes dengan UserProps
const attrs = new Attributes<UserProps>({
  id: 5,
  age: 20,
  name: 'whatever'
});
```

**Testing Type Inference:**

```typescript
// 1. Get name
const name = attrs.get('name');
// Hover over 'name' → TypeScript menunjukkan: name: string ✓

// 2. Get age
const age = attrs.get('age');
// Hover over 'age' → TypeScript menunjukkan: age: number ✓

// 3. Get id
const id = attrs.get('id');
// Hover over 'id' → TypeScript menunjukkan: id: number ✓

// 4. Error case
const invalid = attrs.get('xyz');
// Error! "xyz" tidak ada di keyof UserProps
```

---

## 4. Bedah Kode & Error

### Kode Lengkap Attributes Class (Updated)

```typescript
class Attributes<T> {
  constructor(private data: T) {}

  // OLD VERSION (Tanpa Generic Type Safety)
  // get(propName: string): any {
  //   return this.data[propName];
  // }

  // NEW VERSION (Dengan Keyof Generic)
  get<K extends keyof T>(key: K): T[K] {
    return this.data[key];
  }

  set(update: T): void {
    Object.assign(this.data, update);
  }
}
```

### Error Case 1: Key Tidak Ada

```typescript
const attrs = new Attributes<UserProps>({ ... });

// ❌ ERROR: Argument of type '"invalid"' is not assignable
const invalid = attrs.get('invalid');
```

**Penjelasan Error:**
```
Argument of type '"invalid"' is not assignable to parameter of type '"name" | "age" | "id"'
```

- TypeScript tahu `"invalid"` bukan bagian dari `keyof UserProps`
- Error terjadi di **compile time**, bukan runtime
- Ini mencegah bug sebelum kode jalan!

### Error Case 2: Type Mismatch

```typescript
const name: string = attrs.get('name');  // ✓ OK
const name: number = attrs.get('name');  // ✗ ERROR!
```

**Penjelasan Error:**
```
Type 'string' is not assignable to type 'number'
```

- TypeScript tahu `get('name')` return `string`
- Tidak bisa assign ke variable dengan type `number`

### Visualisasi Error dengan Diagram

```
┌─────────────────────────────────────────────────────────────┐
│  TYPESCRIPT ERROR DETECTION                                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  interface UserProps {                                      │
│    name: string;                                            │
│    age: number;                                             │
│    id: number;                                              │
│  }                                                          │
│                                                             │
│  attrs.get("name");  ✓                                      │
│  → Returns: string                                          │
│                                                             │
│  attrs.get("age");   ✓                                      │
│  → Returns: number                                          │
│                                                             │
│  attrs.get("xyz");   ✗                                      │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ ERROR: Argument '"xyz"' is not assignable to        │   │
│  │ type '"name" | "age" | "id"'                        │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Comparison Table: Before vs After

| Aspect | Before (String) | After (Keyof Generic) |
|--------|-----------------|----------------------|
| **Type Safety** | ❌ Return `any` | ✅ Return type sesuai key |
| **Compile Check** | ❌ No validation | ✅ Validasi key di compile time |
| **IntelliSense** | ⚠️ Tidak spesifik | ✅ Auto-complete key yang ada |
| **Runtime Error** | ❌ Mungkin error | ❌ Tidak mungkin (dicegah compiler) |
| **Code Confidence** | ⚠️ Ragu-ragu | ✅ 100% yakin |

---

## 5. Ringkasan Alur Kerja TypeScript

### Step-by-Step Type Inference

```
USER CODE:
const name = attrs.get("name");

TYPESCRIPT ENGINE:

1. IDENTIFY METHOD:
   → get<K extends keyof T>(key: K): T[K]

2. SUBSTITUTE GENERICS:
   → T = UserProps (dari class Attributes<UserProps>)
   → K = "name" (di-infer dari argument "name")

3. CHECK CONSTRAINT:
   → "name" extends keyof UserProps?
   → keyof UserProps = "name" | "age" | "id"
   → "name" ∈ ("name" | "age" | "id") ✓

4. CALCULATE RETURN TYPE:
   → T[K] = UserProps["name"]
   → UserProps["name"] = string

5. ASSIGN RESULT:
   → const name: string = attrs.get("name");
   → SUCCESS! ✓
```

### Visualisasi Mental Model

Bayangkan `T[K]` sebagai **dictionary lookup untuk types**:

```
DICTIONARY INTERFACE (UserProps):
┌─────────────────────────────────┐
│ Key      →   Type               │
├─────────────────────────────────┤
│ "name"   →   string             │
│ "age"    →   number             │
│ "id"     →   number             │
└─────────────────────────────────┘

LOOKUP OPERATION:
UserProps["name"] → string
UserProps["age"]  → number
UserProps["id"]   → number
UserProps["xyz"]  → ERROR! Key not found
```

---

## 6. Catatan Penting untuk Materi Selanjutnya

### Apa yang Sudah Kita Capai?

✅ **Type-Safe Get Method:**
- Return type otomatis sesuai dengan key
- Error di compile time untuk key yang tidak ada
- Full IntelliSense support

✅ **Generic Constraints:**
- Menggunakan `keyof` untuk membatasi type parameter
- Mencegah penggunaan method dengan key yang salah

### Apa Selanjutnya?

Instruktur memberikan roadmap:
1. ✅ **Implementasi `get` dengan keyof generic** - Selesai!
2. 🔄 **Integrasi ke User class** - Akan dilakukan di video berikutnya
3. 🔄 **Testing di aplikasi nyata** - Memastikan semua berjalan dengan baik

### Pertanyaan Refleksi:

1. Apa fungsi `keyof` operator?
   - Mengambil semua keys dari interface dan membuat union type

2. Apa itu indexed access type `T[K]`?
   - Lookup type dari interface T menggunakan key K
   - Mirip object lookup, tapi untuk types (compile time)

3. Mengapa perlu generic constraint `K extends keyof T`?
   - Memastikan K hanya bisa berupa key yang ada di interface T
   - Mencegah error runtime dengan validasi di compile time

---

## 7. Referensi Tambahan

### TypeScript Official Docs (Recommended Reading):
- [Type Constraints](https://www.typescriptlang.org/docs/handbook/2/generics.html#generic-constraints)
- [Keyof Type Operator](https://www.typescriptlang.org/docs/handbook/2/keyof-types.html)
- [Indexed Access Types](https://www.typescriptlang.org/docs/handbook/2/indexed-access-types.html)

### Use Cases Nyata:
- **Form Handling:** `getFormField<Key extends keyof Form>(key: Key): Form[Key]`
- **Config Objects:** `getConfig<Key extends keyof Config>(key: Key): Config[Key]`
- **API Responses:** Type-safe access ke nested properties

### Pattern Lain yang Mirip:
- **Proxy Pattern:** Membuat wrapper type-safe untuk object access
- **Builder Pattern:** Type-safe property chaining
- **Repository Pattern:** Type-safe database access

---

**Catatan:** Materi ini adalah puncak dari pemahaman generics di TypeScript! `keyof` dan indexed access types `T[K]` adalah pattern yang sangat powerful dan sering digunakan di library-library TypeScript modern (React Router, Redux Toolkit, dll). Pastikan kamu benar-benar paham sebelum lanjut! 🚀

**Tips:** Coba buka TypeScript Playground dan eksperimen dengan `keyof` dan `T[K]` untuk lebih memahami cara kerjanya!
