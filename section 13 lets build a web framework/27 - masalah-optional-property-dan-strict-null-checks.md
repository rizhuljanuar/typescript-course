# Masalah Optional Property dan Strict Null Checks

## 1. Inti Pembahasan (TL;DR)

Video ini menjelaskan error yang muncul saat integrasi `Sync<UserProps>`: `UserProps` punya `id?` (optional) tapi constraint `HasId` minta `id: number` (required). Solusinya adalah membuat `id` juga optional di `HasId`. Instruktur kemudian mendemonstrasikan **perbedaan perilaku TypeScript** terhadap optional properties tergantung setting `strictNullChecks`. Dengan `strictNullChecks: true`, type `id?` menjadi `number | undefined`, tanpa strict mode tetap `number`. Instruktur sementara menghapus `tsconfig.json` untuk menghindari banyak error lain yang tidak relevan, tapi akan mengaktifkannya lagi nanti.

---

## 2. Visualisasi Konsep (Optional Property & Strict Mode)

### Masalah Constraint Mismatch

```
┌─────────────────────────────────────────────────────────────────┐
│           MASALAH: OPTIONAL vs REQUIRED PROPERTY                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  CODE:                                                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  interface HasId {                                      │   │
│  │    id: number;  ← REQUIRED (wajib ada)                 │   │
│  │  }                                                      │   │
│  │                                                          │   │
│  │  interface UserProps {                                  │   │
│  │    id?: number;  ← OPTIONAL (boleh tidak ada)          │   │
│  │  }                                                      │   │
│  │                                                          │   │
│  │  class Sync<T extends HasId> {  ← T butuh required id   │   │
│  │    sync: Sync<UserProps>;  ← ERROR!                     │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ERROR MESSAGE:                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Type 'UserProps' does not satisfy the constraint       │   │
│  │  'HasId'.                                               │   │
│  │                                                          │   │
│  │  Property 'id' is optional in type 'UserProps' but     │   │
│  │  required in type 'HasId'.                              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  SOLUSI:                                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  interface HasId {                                      │   │
│  │    id?: number;  ← Jadikan OPTIONAL juga               │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Perbedaan Default Mode vs Strict Null Checks

```
┌─────────────────────────────────────────────────────────────────┐
│      DEFAULT MODE vs STRICT NULL CHECKS MODE                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  SCENARIO: Property Optional `id?: number`                       │
│                                                                  │
│  DEFAULT MODE (tanpa tsconfig.json):                             │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  interface UserProps { id?: number; }                   │   │
│  │                                                          │   │
│  │  const { id } = data;  // Destructuring                 │   │
│  │  //       ^^ Type: number                               │   │
│  │                                                          │   │
│  │  TypeScript: "Oh, optional? No problem! Saya anggap    │   │
│  │               selalu ada (number)"                       │   │
│  │                                                          │   │
│  │  ⚠️  Bahaya: Bisa runtime error jika id undefined!     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  STRICT NULL CHECKS MODE (strict: true):                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  // tsconfig.json: { "strict": true }                   │   │
│  │                                                          │   │
│  │  interface UserProps { id?: number; }                   │   │
│  │                                                          │   │
│  │  const { id } = data;  // Destructuring                 │   │
│  │  //       ^^ Type: number | undefined  ← LEBIH AMAN!   │   │
│  │                                                          │   │
│  │  TypeScript: "Optional? Berarti bisa undefined! Saya   │   │
│  │               akan paksa kamu cek sebelum pakai"        │   │
│  │                                                          │   │
│  │  ✅ Aman: Tidak bisa pakai tanpa cek undefined         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  PERBANDINGAN TYPE:                                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  DEFAULT MODE:    id → number                           │   │
│  │  STRICT MODE:      id → number | undefined               │   │
│  │                                                          │   │
│  │  Strict lebih aman karena mengakui kemungkinan          │   │
│  │  undefined!                                             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Type Guard dengan Strict Mode

```
┌─────────────────────────────────────────────────────────────────┐
│              TYPE GUARD DENGAN STRICT NULL CHECKS                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  DENGAN STRICT NULL CHECKS:                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  const { id } = data;  // Type: number | undefined      │   │
│  │                                                          │   │
│  │  if (id) {  // Type guard                               │   │
│  │    // Di dalam sini:                                    │   │
│  │    console.log(id);  // Type: number only ✅            │   │
│  │    // TypeScript paham: pasti number karena uda cek    │   │
│  │  } else {                                                │   │
│  │    // Di dalam sini:                                    │   │
│  │    console.log(id);  // Type: number | undefined        │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  CARA KERJA TYPE GUARD:                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  1. Sebelum if: id = number | undefined                 │   │
│  │                                                          │   │
│  │  2. Cek: if (id) → "Jika id truthy (bukan undefined)"   │   │
│  │                                                          │   │
│  │  3. Di dalam if: TypeScript narrowing                   │   │
│  │     "Ah! Kita masuk sini berarti id PASTI number"       │   │
│  │     → Type menjadi: number (tanpa undefined)            │   │
│  │                                                          │   │
│  │  4. Di dalam else:                                       │   │
│  │     "Kita masuk sini berati id BISA undefined"          │   │
│  │     → Type tetap: number | undefined                    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  MANFAAT TYPE GUARD:                                             │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ✅ TypeScript bantu prevent runtime error              │   │
│  │  ✅ Autocomplete lebih akurat di dalam if              │   │
│  │  ✅ Error handling lebih eksplisit                      │   │
│  │  ✅ Code lebih safe dan robust                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### tsconfig.json dan Strict Mode

```
┌─────────────────────────────────────────────────────────────────┐
│           TSCONFIG.JSON DAN STRICT MODE ENABLEMENT                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  MEMBUAT TSCONFIG.JSON:                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  $ tsc --init                                            │   │
│  │  // Membuat file tsconfig.json dengan default settings │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ISIAN TSCONFIG.JSON (Default):                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  {                                                      │   │
│  │    "compilerOptions": {                                 │   │
│  │      "strict": true  ← Mengaktifkan SEMUA strict checks│   │
│  │      // termasuk strictNullChecks                       │   │
│  │    }                                                    │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  APA YANG BERUBAH?                                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  SEBELUM (tanpa tsconfig.json):                         │   │
│  │  • TypeScript default mode                             │   │
│  │  • strict: false (implicit)                            │   │
│  │  • Optional properties → type saja (number)            │   │
│  │  • Lebih permisif                                       │   │
│  │                                                          │   │
│  │  SESUDAH (dengan tsconfig.json + strict: true):        │   │
│  │  • TypeScript strict mode                              │   │
│  │  • strictNullChecks: true                              │   │
│  │  • Optional properties → type | undefined               │   │
│  │  • Lebih strict dan safe                                │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  STRICT FLAG INCLUDES:                                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  "strict": true mengaktifkan:                           │   │
│  │  • strictNullChecks    ← Optional jadi | undefined     │   │
│  │  • strictFunctionTypes                                │   │
│  │  • strictBindCallApply                                │   │
│  │  • strictPropertyInitialization                        │   │
│  │  • noImplicitAny                                       │   │
│  │  • noImplicitThis                                     │   │
│  │  • alwaysStrict                                        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### **Masalah Utama: Optional vs Required**

Instruktur menemukan error saat mengintegrasikan `Sync<UserProps>`:

**Error:**
```
Type 'UserProps' does not satisfy the constraint 'HasId'.
Property 'id' is optional in type 'UserProps' but required in type 'HasId'.
```

**Sumber Masalah:**
```typescript
// Interface Constraint
interface HasId {
  id: number;  ← REQUIRED (wajib, tidak boleh optional)
}

// Interface User
interface UserProps {
  id?: number;  ← OPTIONAL (boleh tidak ada)
}

// Generic Class dengan Constraint
class Sync<T extends HasId> {
  // T butuh required id
}

// Penggunaan
public sync: Sync<UserProps>;  ← ERROR!
// UserProps.id optional, tapi HasId minta required
```

---

### **Solusi: Buat id Optional di HasId**

Ubah `HasId` agar sesuai dengan realitas bahwa `id` bisa optional:

```typescript
// SEBELUM (Error):
interface HasId {
  id: number;  // Required
}

// SESUDAH (Fixed):
interface HasId {
  id?: number;  // Optional
}
```

**Hasil:**
✅ Error hilang
✅ UserProps sekarang memenuhi constraint HasId

---

### **Topik Lebih Dalam: Optional Properties di TypeScript**

Instruktur menarik perhatian ke perilaku TypeScript terhadap optional properties.

**Dengan Default Mode (tanpa tsconfig.json):**
```typescript
interface UserProps {
  id?: number;  // Optional
}

const { id } = data;
//       ^^ Type: number
// TypeScript "mengasumsikan" id selalu ada
```

**Instruktur:**
> "So what you're seeing right here is the default behavior for optional properties in TypeScript. TypeScript kind of gives us the benefit of the doubt. It says, okay, you know, this is an optional property, but we're just going to assume that it's always going to be defined."

**Masalah Default Mode:**
- ⚠️ Bisa menyebabkan runtime error
- ⚠️ Tidak ada warning jika pakai optional property tanpa cek
- ⚠️ False sense of security

---

### **Membuat tsconfig.json**

Instruktur mendemonstrasikan dampak `tsconfig.json`:

```bash
$ tsc --init
# Membuat file tsconfig.json dengan default settings
```

**Isi Default tsconfig.json:**
```json
{
  "compilerOptions": {
    "strict": true  // ← Enable all strict type checking options
  }
}
```

**Apa yang "strict: true" Lakukan?**
```json
"strict": true
// Enable all strict type checking options:
// - strictNullChecks
// - strictFunctionTypes
// - strictBindCallApply
// - strictPropertyInitialization
// - noImplicitAny
// - noImplicitThis
// - alwaysStrict
```

---

### **strictNullChecks: Perubahan Perilaku Optional Properties**

Setelah membuat `tsconfig.json` dengan `strict: true`:

**SEBELUM (Default Mode):**
```typescript
const { id } = data;
//       ^^ Type: number
// TypeScript "trust" bahwa id ada
```

**SESUDAH (Strict Null Checks):**
```typescript
const { id } = data;
//       ^^ Type: number | undefined
// TypeScript "tidak trust" - harus cek manual!
```

**Instruktur:**
> "Now it is either number or undefined. And this is a way more better way, in my opinion, of reflecting optional properties."

---

### **Type Guard dengan Strict Null Checks**

Dengan strict mode, TypeScript melakukan **type narrowing**:

```typescript
const { id } = data;  // Type: number | undefined

if (id) {
  // Type guard: cek apakah id truthy
  console.log(id);
  //          ^^ Type: number only
  // TypeScript paham: pasti number karena uda cek
}

// Di luar if:
console.log(id);
//          ^^ Type: number | undefined
```

**Instruktur Menjelaskan:**
> "TypeScript understands what we are doing with this if statement. We are checking to see if that variable is defined. And so inside of the statement, if we write out id and now mouse over it, it will have a type of only number because TypeScript understands that in this scenario there's no way we could enter this branch of the if statement if id is undefined."

**Ini Adalah Type Guard:**
- Cek kondisi → TypeScript narrow type
- Di dalam `if (id)` → type menjadi `number` saja
- Di luar `if (id)` → type tetap `number | undefined`

---

### **Instruktur Menghapus tsconfig.json (Sementara)**

**Instruktur's Decision:**
```bash
$ rm tsconfig.json
# Menghapus config file
```

**Alasan:**
- Strict mode akan menampilkan BANYAK error lain
- Error tersebut tidak relevan dengan materi sekarang
- Ingin fokus pada Sync integration dulu

**Instruktur:**
> "Right now, with the version of the application we're putting together, I really don't want to have strict mode turned on just yet because it's going to show us a lot of other errors that are pretty unimportant."

**Setelah Menghapus:**
```typescript
const { id } = data;
//       ^^ Type: number (kembali ke default behavior)
```

**Rencana Masa Depan:**
- Akan regenerate `tsconfig.json` nanti
- Akan handle semua error yang muncul dengan strict mode
- Untuk sekarang: tetap dengan default mode

---

## 4. Bedah Kode & Implementasi

### **File: Sync.ts (Fixed Constraint)**

```typescript
import axios, { AxiosPromise } from 'axios';

// FIXED: id sekarang optional
interface HasId {
  id?: number;  // ← Ubah dari required jadi optional
}

export class Sync<T extends HasId> {
  constructor(public rootUrl: string) {}

  fetch(id: number): AxiosPromise {
    return axios.get(`${this.rootUrl}/${id}`);
  }

  save(data: T): AxiosPromise {
    const { id } = data;  // Type: number (default mode)

    if (id) {
      // Type guard: jika id ada
      return axios.put(`${this.rootUrl}/${id}`, data);
    } else {
      // Jika id tidak ada
      return axios.post(this.rootUrl, data);
    }
  }
}
```

### **Perbandingan Default vs Strict Mode**

```typescript
// === DEFAULT MODE ===
interface UserProps {
  id?: number;
}

const { id } = data;
// Type: number
// TypeScript "trust" id selalu ada

// === STRICT MODE ===
// (dengan tsconfig.json: { "strict": true })

interface UserProps {
  id?: number;
}

const { id } = data;
// Type: number | undefined
// TypeScript "tidak trust" - harus cek manual

if (id) {
  // Di dalam sini: Type → number only
  console.log(id.toString());  // ✅ Safe
}

console.log(id.toString());
// ❌ Error: Object is possibly 'undefined'
```

### **Type Guard Flow**

```typescript
// Dengan Strict Null Checks:

const { id } = data;  // Type: number | undefined

// === STEP 1: Sebelum Type Guard ===
console.log(id);
// Error: Object is possibly 'undefined'
//          ^^^ TypeScript mencegah bug potensial

// === STEP 2: Type Guard Check ===
if (id) {
  // Cek: "Apakah id truthy (bukan undefined/null)?"

  // === STEP 3: Di dalam if (Type Narrowing) ===
  console.log(id);
  // ✅ Success! Type sekarang: number only
  // TypeScript paham: pasti number karena uda lulus cek

  console.log(id.toFixed(2));  // ✅ Bisa akses method number
}

// === STEP 4: Di luar if ===
console.log(id);
// Type: number | undefined (kembali ke original)
```

---

## 5. Kesimpulan & Lanjutan

**Yang Sudah Dicapai:**
✅ Error constraint `HasId` diperbaiki dengan membuat `id` optional
✅ Memahami perbedaan default mode vs strict null checks
✅ Melihat type narrowing dengan type guard
✅ Memahami dampak `tsconfig.json` pada behavior TypeScript

**Poin Penting:**
1. **Constraint Mismatch**: Optional vs Required property
2. **strictNullChecks**: Mengubah type `id?` dari `number` menjadi `number | undefined`
3. **Type Guard**: `if (id)` mengecilkan type dari `number | undefined` menjadi `number`
4. **tsconfig.json**: Mengubah perilaku TypeScript secara drastis
5. **Default Mode**: TypeScript "give benefit of the doubt" → less safe
6. **Strict Mode**: TypeScript "force check" → more safe

**Keputusan Instruktur:**
- Sementara HAPUS `tsconfig.json`
- Fokus pada Sync integration dulu
- Akan regenerate nanti dan handle semua error

**Instruktur:**
> "Later on inside this application, like this app we are currently building, we are going to regenerate that config file and handle all these different kind of errors that are going to pop up in our code once we enable that strict mode."

**Langkah Selanjutnya:**
Melanjutkan integrasi Sync ke User dan menyelesaikan composition pattern.

---

## Ringkasan Singkat

Video ini menjelaskan error yang muncul karena constraint `HasId` minta `id` required tapi `UserProps.id` optional. Solusinya adalah membuat `id` optional juga di `HasId`. Instruktur kemudian mendemonstrasikan **perbedaan besar** antara default mode dan strict null checks di TypeScript. Dengan default mode, optional property `id?` dianggap type `number` saja (TypeScript "trust" developer). Dengan strict mode (`tsconfig.json` + `strict: true`), type menjadi `number | undefined` yang lebih aman. Instruktur menunjukkan **type guard** dimana `if (id)` mengecilkan type menjadi `number` saja di dalam block if. Untuk sementara, instruktur menghapus `tsconfig.json` untuk menghindari error lain yang tidak relevan, tapi akan mengaktifkannya lagi nanti.
