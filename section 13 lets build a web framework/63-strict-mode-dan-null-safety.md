# TypeScript Strict Mode & Null Safety

## 1. Inti Pembahasan (TL;DR)

Masalah yang dihadapi: Setelah menambahkan file `tsconfig.json` dengan **strict mode** diaktifkan, TypeScript mulai memberikan error `"Object is possibly null"` pada kode yang sebelumnya berjalan normal. Ini terjadi karena `querySelector` dan `getElementById` bisa mengembalikan `null` jika element tidak ditemukan.

Solusi: Pahami dan gunakan **Type Guards** untuk menangani kasus `null`. Gunakan conditional check (`if (element)`) untuk memastikan element ada sebelum mengakses properties-nya. TypeScript akan otomatis men-narrow type dalam blok conditional, menghilangkan `null` dari type union.

---

## 2. Visualisasi Konsep (Strict Mode & Type Narrowing)

### Perbedaan: Tanpa vs Dengan Strict Mode

```
┌────────────────────────────────────────────────────────────────────┐
│                 TANPA STRICT MODE (Sebelum)                        │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  Kode TypeScript:                                                 │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  const input = this.parent.querySelector('.name-input'); │    │
│  │  const name = input.value;  // ✅ Tidak ada error!       │    │
│  │  this.model.set({ name });                              │    │
│  └──────────────────────────────────────────────────────────┘    │
│                              │                                     │
│                              ▼                                     │
│  TypeScript Compiler Behavior:                                    │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  querySelector return type: Element | null               │    │
│  │                                                         │    │
│  │  TypeScript: "Ah, null itu biasa aja. Gapapa kok!"     │    │
│  │  Compiler: ✅ No error, lanjut!                         │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  ⚠️ BAHAYA: Runtime error bisa terjadi!                         │
│  Jika input tidak ditemukan:                                      │
│  input.value → ❌ TypeError: Cannot read property 'value' of null│
│                                                                    │
└────────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────┐
│              DENGAN STRICT MODE (Sesudah tsconfig.json)            │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  Kode TypeScript yang SAMA:                                       │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  const input = this.parent.querySelector('.name-input'); │    │
│  │  const name = input.value;  // ❌ ERROR!                 │    │
│  │  this.model.set({ name });                              │    │
│  └──────────────────────────────────────────────────────────┘    │
│                              │                                     │
│                              ▼                                     │
│  TypeScript Compiler Behavior:                                    │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  querySelector return type: HTMLInputElement | null      │    │
│  │                                                         │    │
│  │  TypeScript: "Hati-hati! input bisa null lho!"          │    │
│  │  Compiler: ❌ Error: Object is possibly 'null'          │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  ✅ AMAN: TypeScript MEMAKSA kita handle null case!              │
│  Kita harus buktikan input tidak null sebelum pakai              │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### Type Narrowing dengan Type Guards

```
┌────────────────────────────────────────────────────────────────────┐
│                    TYPE NARROWING FLOW                             │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  STEP 1: Deklarasi Variable (Union Type)                          │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  const input = this.parent.querySelector('.input');      │    │
│  │                                                         │    │
│  │  Type: HTMLInputElement | null                          │    │
│  │  (Bisa jadi HTMLInputElement ATAU null)                 │    │
│  └──────────────────────────────────────────────────────────┘    │
│                              │                                     │
│                              ▼                                     │
│  STEP 2: Type Guard Check                                         │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  if (input) {  // ← TYPE GUARD                          │    │
│  │    // Di dalam blok ini, TypeScript NARROW type          │    │
│  │                                                         │    │
│  │    Type: HTMLInputElement  (null DIHILANGKAN!)          │    │
│  │                                                         │    │
│  │    // Sekarang aman mengakses .value                    │    │
│  │    const name = input.value;  // ✅ Aman!               │    │
│  │  }                                                      │    │
│  │                                                         │    │
│  │  // Di luar blok, type masih union                      │    │
│  │  Type: HTMLInputElement | null                          │    │
│  └──────────────────────────────────────────────────────────┘    │
│                              │                                     │
│                              ▼                                     │
│  STEP 3: Handle Null Case (Outside Guard)                         │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  if (!input) {  // Jika input adalah null                │    │
│  │    console.error('Input not found!');                    │    │
│  │    return;  // Keluar dari function                     │    │
│  │  }                                                      │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### QuerySelector Return Values

| Scenario | Return Value | Type (Strict Mode) |
|----------|-------------|-------------------|
| Element ditemukan | Element reference | `HTMLInputElement` ✅ |
| Element TIDAK ditemukan | `null` | `null` |
| Type variable | Union of both | `HTMLInputElement \| null` |

---

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Membuat tsconfig.json

Langkah pertama adalah generate file konfigurasi TypeScript:

```bash
# Di terminal, jalankan:
tsc --init
```

**File yang Dihasilkan: tsconfig.json**

```json
{
  "compilerOptions": {
    // ... banyak opsi lain ...

    // ==========================================
    // STRICT TYPE CHECKING OPTIONS
    // ==========================================
    "strict": true,              // ← MASTER SWITCH!
    //    │
    //    ├─→ "noImplicitAny": true,
    //    ├─→ "strictNullChecks": true,  // ← INI YANG PENTING!
    //    ├─→ "strictFunctionTypes": true,
    //    ├─→ "strictBindCallApply": true,
    //    ├─→ "strictPropertyInitialization": true,
    //    └─→ "noImplicitThis": true,

    // ... opsi lainnya ...
  }
}
```

**Penjelasan Penting:**
- `"strict": true` adalah **MASTER SWITCH** yang mengaktifkan semua strict options
- **`strictNullChecks`** adalah opsi yang menyebabkan error "Object is possibly null"
- Tanpa `tsconfig.json`, Parcel menggunakan mode default (tidak strict)
- Dengan `tsconfig.json`, semua opsi strict diaktifkan otomatis

**Referensi TypeScript (Context7):**
```json
// Default tsconfig dari TypeScript 5.9
{
  "compilerOptions": {
    "strict": true,  // Mengaktifkan semua strict checks
    "strictNullChecks": true,  // Khusus untuk null/undefined
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true
    // ... dan banyak lagi
  }
}
```

---

### Konsep B: StrictNullChecks Behavior

Mari kita lihat bagaimana `strictNullChecks` mengubah perilaku TypeScript:

#### TANPA strictNullChecks (Non-Strict Mode)

```typescript
// TypeScript mengabaikan null
const input = document.querySelector('.my-input');

// ✅ Tidak ada error walaupun input bisa null
const value = input.value;

// ❌ RUNTIME ERROR jika input tidak ditemukan!
// TypeError: Cannot read property 'value' of null
```

#### DENGAN strictNullChecks (Strict Mode)

```typescript
// TypeScript memaksa kita consider null
const input = document.querySelector('.my-input');

// ❌ COMPILE ERROR: Object is possibly 'null'
const value = input.value;

// ✅ HARUS handle null case dulu
if (input) {
  const value = input.value;  // ✅ Aman, TypeScript tahu input tidak null
}
```

**Referensi TypeScript (Context7):**
```typescript
// Dari TypeScript Handbook
let x: number;
let y: number | null | undefined;

// Dengan strictNullChecks:
x = null;      // ❌ Error: null tidak bisa assign ke number
y = null;      // ✅ Ok: null bisa assign ke union type yang include null
x = y;         // ❌ Error: y mungkin null
```

---

### Konsep C: QuerySelector Behavior di Browser

Mari kita lihat bagaimana `querySelector` bekerja di browser:

```javascript
// Di Browser Console
// CASE 1: Element tidak ditemukan
const notFound = document.body.querySelector('.garbage-selector');
console.log(notFound);  // Output: null

// CASE 2: Element ditemukan
const found = document.body.querySelector('div');
console.log(found);  // Output: <div>...</div> (HTMLElement)

// CONKLUSI: querySelector SELALU return Element ATAU null
```

**TypeScript Type Definition:**

```typescript
// Dari lib.dom.d.ts (TypeScript DOM Library)
interface Element {
  querySelector<K extends keyof HTMLElementTagNameMap>(
    selectors: K
  ): HTMLElementTagNameMap[K] | null;

  querySelector<E extends Element = Element>(
    selectors: string
  ): E | null;
}
```

**Penjelasan:**
- `querySelector` SELALU return `Element | null`
- Di non-strict mode, TypeScript mengabaikan `null` case
- Di strict mode, TypeScript MEMAKSA kita handle `null` case

---

### Konsep D: Type Guards untuk Null Safety

**Type Guard** adalah expression yang mengecek type dan memberitahu TypeScript untuk men-narrow type dalam scope tertentu.

#### Type Guard Dasar: Truthy Check

```typescript
const input = this.parent.querySelector('.input');

// Type Guard: if (input)
// Mengecek apakah input adalah "truthy" value (bukan null, undefined, 0, "", false)
if (input) {
  // Di dalam blok ini, TypeScript NARROW type
  // Type: HTMLInputElement (null dihilangkan!)

  const value = input.value;  // ✅ Aman!
  console.log(value.toUpperCase());  // ✅ Aman!
}

// Di luar blok, type masih union
// Type: HTMLInputElement | null
```

#### Type Guard dengan Comparison

```typescript
const input = this.parent.querySelector('.input');

// Explicit comparison dengan null
if (input !== null) {
  // Type: HTMLInputElement
  const value = input.value;
  console.log(value);
}

// Atau dengan early return
if (input === null) {
  // Type: null
  console.error('Input not found!');
  return;  // Keluar dari function
}

// Di sini, input PASTI bukan null (karena sudah di-cek)
// Type: HTMLInputElement
const value = input.value;  // ✅ Aman!
```

**Referensi TypeScript (Context7):**
```typescript
// Dari TypeScript Handbook - Type Guards
function doSomething(x: string | null) {
  if (x === null) {
    // do nothing
  } else {
    // Di sini TypeScript tahu x bukan null
    console.log("Hello, " + x.toUpperCase());  // ✅ Aman
  }
}
```

---

### Konsep E: Menangani Error di getElementById

Selain `querySelector`, `getElementById` juga terpengaruh:

```typescript
// ❌ ERROR dengan strict mode
const root = document.getElementById('root');
new UserForm(root, user);  // Error: Argument of type 'HTMLElement | null'
```

**Solusi 1: Type Guard dengan Error Throw**

```typescript
const root = document.getElementById('root');

if (!root) {
  throw new Error('Root element not found');
}

// Di sini, root pasti bukan null
// Type: HTMLElement
new UserForm(root, user);  // ✅ Aman!
```

**Solusi 2: Early Return**

```typescript
const root = document.getElementById('root');

if (!root) {
  console.error('Root element not found');
  return;  // Keluar dari function/script
}

// Di sini, root pasti bukan null
new UserForm(root, user);  // ✅ Aman!
```

**Solusi 3: Non-null Assertion (Hati-hati!)**

```typescript
// Paksa TypeScript untuk percaya root tidak null
const root = document.getElementById('root')!;  // ← Perhatikan tanda seru

// ✅ Tidak ada error, tapi:
// ⚠️ BAHAYA: Jika root ternyata null, runtime error akan terjadi!
new UserForm(root, user);
```

**Rekomendasi:** Gunakan Solusi 1 atau 2 untuk type safety yang lebih baik.

---

### Konsep F: Helper Method untuk Type Safety

Untuk membuat kode lebih bersih, kita bisa extract logic ke helper method:

#### Helper Method: assertNotNull

```typescript
/**
 * Helper untuk memastikan element tidak null
 * @throws Error jika element adalah null
 */
function assertNotNull<T>(element: T | null, message: string): T {
  if (element === null) {
    throw new Error(message);
  }
  return element;  // Type narrowed to T
}

// Penggunaan:
const root = assertNotNull(
  document.getElementById('root'),
  'Root element not found'
);

// Type root: HTMLElement (bukan HTMLElement | null)
new UserForm(root, user);  // ✅ Aman!
```

#### Helper Method: getElementSafe

```typescript
/**
 * Helper untuk mengambil element dengan aman
 * @returns Element atau null jika tidak ditemukan
 */
function getElementSafe(selector: string, parent: Element = document.body): Element | null {
  return parent.querySelector(selector);
}

// Penggunaan:
const input = getElementSafe('.name-input', this.parent);

if (input) {
  const value = (input as HTMLInputElement).value;  // ✅ Aman
}
```

---

## 4. Bedah Kode & Error

### Kode Lengkap: UserForm dengan Strict Mode

```typescript
import { User } from './User';

export class UserForm {
  constructor(public parent: Element, public model: User) {
    this.bindModel();
  }

  // ==========================================
  // EVENT HANDLER (Dengan Type Safety)
  // ==========================================

  /**
   * Handler untuk button "Set Name"
   * Mengambil nilai dari input dan update model
   */
  onSetNameClick = (): void => {
    // STEP 1: Cari input element
    const input = this.parent.querySelector('.name-input');

    // STEP 2: Type guard untuk null check
    if (!input) {
      console.error('Input element not found!');
      return;  // Early return jika input null
    }

    // STEP 3: Di sini input PASTI bukan null
    // TypeScript otomatis narrow type: HTMLInputElement
    const name = input.value;

    // STEP 4: Validasi input tidak kosong
    if (!name.trim()) {
      console.warn('Name cannot be empty!');
      return;
    }

    // STEP 5: Update model
    this.model.set({ name });

    console.log(`✅ Name updated to: ${name}`);
  }

  // ==========================================
  // HELPER METHODS
  // ==========================================

  bindModel(): void {
    this.model.on('change', () => {
      this.render();
    });
  }

  render(): void {
    this.parent.innerHTML = '';

    const template = this.template();

    this.parent.insertAdjacentHTML('afterbegin', template);

    this.bindEvents();
  }

  template(): string {
    return `
      <div class="user-form">
        <h1>User Details</h1>
        <div>Name: ${this.model.get('name')}</div>
        <div>Age: ${this.model.get('age')}</div>

        <div>
          <h3>Change Name</h3>
          <input
            class="name-input"
            type="text"
            placeholder="Enter new name"
          />
          <button class="set-name">Set Name</button>
        </div>

        <div>
          <h3>Set Random Age</h3>
          <button class="set-random-age">Set Random Age</button>
        </div>
      </div>
    `;
  }

  bindEvents(): void {
    const setNameButton = this.parent.querySelector('.set-name');
    const setRandomAgeButton = this.parent.querySelector('.set-random-age');

    if (setNameButton) {
      setNameButton.addEventListener('click', this.onSetNameClick);
    }

    if (setRandomAgeButton) {
      setRandomAgeButton.addEventListener('click', this.onSetRandomAgeClick);
    }
  }

  onSetRandomAgeClick = (): void => {
    this.model.setRandomAge();
  }
}
```

### Index.ts dengan Type Safety

```typescript
import { User } from './models/User';
import { UserForm } from './views/UserForm';

// ==========================================
// INITIALIZATION (Dengan Type Safety)
// ==========================================

// STEP 1: Cari root element
const root = document.getElementById('root');

// STEP 2: Type guard untuk null check
if (!root) {
  // Jika root tidak ditemukan, throw error
  throw new Error('Root element not found!');
}

// STEP 3: Di sini root PASTI bukan null
// Type narrowed to HTMLElement
console.log('✅ Root element found:', root);

// STEP 4: Buat instance User
const user = User.buildUser({
  name: 'John Doe',
  age: 30
});

// STEP 5: Buat instance UserForm dengan root yang aman
const userForm = new UserForm(root, user);

// STEP 6: Render form
userForm.render();

console.log('✅ Application initialized successfully!');
```

---

### Error yang Mungkin Terjadi

#### Error 1: Object is possibly 'null'

```typescript
// ❌ ERROR
const input = this.parent.querySelector('.name-input');
const name = input.value;  // ❌ Error: Object is possibly 'null'
```

**Solusi:**
```typescript
// ✅ SOLUSI: Type guard
const input = this.parent.querySelector('.name-input');

if (!input) {
  return;  // Handle null case
}

const name = input.value;  // ✅ Aman
```

---

#### Error 2: Argument of type 'HTMLElement | null' is not assignable

```typescript
// ❌ ERROR
const root = document.getElementById('root');
new UserForm(root, user);  // ❌ Error: Argument might be null
```

**Solusi:**
```typescript
// ✅ SOLUSI 1: Type guard dengan error throw
const root = document.getElementById('root');

if (!root) {
  throw new Error('Root element not found');
}

new UserForm(root, user);  // ✅ Aman
```

```typescript
// ✅ SOLUSI 2: Early return
const root = document.getElementById('root');

if (!root) {
  console.error('Root element not found');
  return;  // Stop execution
}

new UserForm(root, user);  // ✅ Aman
```

```typescript
// ✅ SOLUSI 3: Non-null assertion (Hati-hati!)
const root = document.getElementById('root')!;
new UserForm(root, user);  // ✅ No error, but runtime risk!
```

---

#### Error 3: Property 'value' does not exist on type 'Element'

```typescript
// ❌ ERROR
const input = this.parent.querySelector('.name-input')!;
const name = input.value;  // ❌ Error: Property 'value' does not exist on type 'Element'
```

**Penjelasan:**
- `querySelector` return type generic `Element`
- `Element` tidak punya property `.value`
- Harus cast ke `HTMLInputElement`

**Solusi:**
```typescript
// ✅ SOLUSI: Type casting
const input = this.parent.querySelector('.name-input') as HTMLInputElement;
const name = input.value;  // ✅ Aman
```

**Atau dengan null check:**
```typescript
// ✅ SOLUSI: Type guard + casting
const input = this.parent.querySelector('.name-input');

if (input) {
  const htmlInput = input as HTMLInputElement;
  const name = htmlInput.value;  // ✅ Aman
  console.log(name);
}
```

---

#### Error 4: Type 'null' is not assignable to type 'HTMLElement'

```typescript
// ❌ ERROR di constructor
class UserForm {
  constructor(public parent: Element, public model: User) {
    // ...
  }
}

const root = document.getElementById('root');
new UserForm(root, user);  // ❌ Error: 'null' not assignable to 'Element'
```

**Solusi:**
```typescript
// ✅ SOLUSI: Pastikan root bukan null
const root = document.getElementById('root');

if (!root) {
  throw new Error('Root element not found');
}

new UserForm(root, user);  // ✅ Aman
```

---

### Debugging Tips untuk Strict Mode

#### 1. Enable TypeScript Playground

Buka https://www.typescriptlang.org/play untuk testing type checking:

```typescript
// Paste kode ke playground
const input = document.querySelector('.input');
// Hover over variable untuk melihat type
```

#### 2. Use Type Annotations Explicitly

```typescript
// Jelaskan type secara eksplisit untuk debugging
const input: HTMLInputElement | null =
  this.parent.querySelector('.name-input');

if (!input) {
  return;
}

// Sekarang TypeScript tahu persis typenya
const name: string = input.value;
```

#### 3. Console.log Types (Runtime Debugging)

```typescript
const input = this.parent.querySelector('.name-input');

console.log('Input value:', input);
console.log('Input type:', typeof input);
console.log('Is null?', input === null);

if (input) {
  console.log('Input after guard:', input);
  const name = input.value;
  console.log('Name value:', name);
}
```

#### 4. Use TypeScript Compiler Flags

```bash
# Cek error tanpa build
npx tsc --noEmit

# Verbose mode untuk detail error
npx tsc --noEmit --verbose
```

---

## 5. Kesimpulan

**Apa yang Kita Pelajari:**

1. **tsconfig.json:** File konfigurasi TypeScript yang mengaktifkan strict mode
2. **Strict Mode:** Opsi `"strict": true` mengaktifkan semua type checking ketat
3. **strictNullChecks:** Opsi yang memaksa kita handle kasus `null` dan `undefined`
4. **Type Guards:** Conditional checks yang men-narrow type dalam scope tertentu
5. **QuerySelector:** Method yang return `Element | null`, memerlukan null check di strict mode
6. **Type Narrowing:** TypeScript otomatis menghilangkan `null` dari type union dalam blok conditional

**Konsep Kunci:**
- `tsc --init` → Generate tsconfig.json dengan strict mode aktif
- `"strict": true` → Master switch untuk semua strict options
- `if (element)` → Type guard untuk mengecek null
- Type narrowing → TypeScript otomatis narrow type dalam conditional block
- Early return → Pattern untuk handle null case dengan elegan

**Best Practices:**
1. ✅ Selalu gunakan strict mode untuk production code
2. ✅ Handle null case dengan type guards
3. ✅ Gunakan early return untuk clean code
4. ✅ Hindari non-null assertion (`!`) kecuali sangat yakin
5. ✅ Extract helper methods untuk common type safety patterns

**Referensi Tambahan (TypeScript):**
- Type guards dengan `typeof`, `instanceof`, dan comparison operators
- Union types dan type narrowing
- Discriminated unions untuk complex type guards
- Optional chaining (`?.`) dan nullish coalescing (`??`)

**Next Up:** Dengan strict mode aktif dan type safety terjamin, kita siap untuk melanjutkan pengembangan UserForm dan belajar konsep berikutnya!

---

## Referensi Tambahan (TypeScript)

Dari dokumentasi resmi TypeScript (Context7):

### 1. tsconfig.json Configuration

```json
{
  "compilerOptions": {
    "strict": true,  // Mengaktifkan semua strict checks
    "strictNullChecks": true,  // Khusus null/undefined checks
    "noImplicitAny": true,  // Larang implicit any
    "strictFunctionTypes": true,  // Strict function type checking
    "strictBindCallApply": true,  // Strict bind/call/apply methods
    "strictPropertyInitialization": true  // Strict class property init
  }
}
```

### 2. Type Guards Examples

```typescript
// Truthy check
if (element) {
  // element tidak null/undefined di sini
}

// Explicit null check
if (element !== null) {
  // element bukan null di sini
}

// Typeof guard
if (typeof value === "string") {
  // value adalah string di sini
}

// Instanceof guard
if (error instanceof Error) {
  // error adalah Error instance di sini
  console.log(error.message);
}
```

### 3. Union Type Narrowing

```typescript
function process(value: string | number) {
  if (typeof value === "string") {
    // value: string
    return value.toUpperCase();
  } else {
    // value: number
    return value.toFixed(2);
  }
}
```

### 4. Null Handling Patterns

```typescript
// Pattern 1: Early return
function process(value: string | null) {
  if (!value) return;
  // value: string (non-null)
  console.log(value.toUpperCase());
}

// Pattern 2: Throw error
function process(value: string | null) {
  if (!value) {
    throw new Error('Value is required');
  }
  // value: string (non-null)
  console.log(value.toUpperCase());
}

// Pattern 3: Default value
function process(value: string | null) {
  const safeValue = value ?? 'default';
  // safeValue: string
  console.log(safeValue.toUpperCase());
}
```
