# Void dan Never Return Types

## 1. Inti Pembahasan (TL;DR)

Video ini menjelaskan dua tipe return khusus untuk functions: **`void`** dan **`never`**. `void` digunakan untuk function yang **tidak mengembalikan nilai** (bisa return `null` atau `undefined`). `never` digunakan untuk function yang **tidak akan pernah selesai** (selalu throw error atau infinite loop). `never` adalah corner case yang jarang digunakan, hanya jika function benar-benar tidak pernah return apa-apa.

---

## 2. Visualisasi Konsep (Type System)

### Tabel Perbedaan Void vs Never

| Fitur | `void` | `never` |
|-------|--------|---------|
| **Arti** | Tidak return nilai | Tidak akan pernah selesai |
| **Bisa return** | `null`, `undefined` | Tidak ada return sama sekali |
| **Usage** | Function tanpa return value | Function yang selalu throw error |
| **Frequency** | Sangat sering | Sangat jarang (corner case) |
| **Contoh** | `console.log()`, side effects | Function yang selalu throw error |

### Diagram Alur Function dengan Void dan Never

```
┌─────────────────────────────────────────────────────────────────────────┐
│               VOID vs NEVER: FUNCTION FLOW                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  VOID RETURN TYPE                                                      │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  function logger(message: string): void {                              │
│    console.log(message);                                                │
│  }                                                                      │
│                                                                         │
│  Alur Eksekusi:                                                         │
│  ───────────────                                                        │
│  1. Function dipanggil                                                  │
│  2. console.log(message) dijalankan                                    │
│  3. Function selesai                                                   │
│  4. Tidak ada return value (return undefined)                          │
│  5. ✅ Function mencapai akhir (end of function)                        │
│                                                                         │
│  Visualisasi:                                                           │
│  ┌─────────────────────────────────┐                                   │
│  │ function logger(message)        │                                   │
│  │ ┌─────────────────────────────┐ │                                   │
│  │ │ console.log(message);        │ │                                   │
│  │ └─────────────────────────────┘ │                                   │
│  │                                  │                                   │
│  │ // Selesai, tidak return apa-apa │                                   │
│  │ // return undefined secara implisit                                   │
│  └─────────────────────────────────┘                                   │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  NEVER RETURN TYPE                                                      │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  function throwError(message: string): never {                          │
│    throw new Error(message);                                           │
│  }                                                                      │
│                                                                         │
│  Alur Eksekusi:                                                         │
│  ───────────────                                                        │
│  1. Function dipanggil                                                  │
│  2. throw new Error(message) dijalankan                                │
│  3. Function BERHENTI di sini (exception thrown)                        │
│  4. ❌ Function TIDAK pernah mencapai akhir                             │
│  5. Program keluar dari function (atau crash)                          │
│                                                                         │
│  Visualisasi:                                                           │
│  ┌─────────────────────────────────┐                                   │
│  │ function throwError(message)     │                                   │
│  │ ┌─────────────────────────────┐ │                                   │
│  │ │ throw new Error(message);    │ │                                   │
│  │ │ ↑                             │ │                                   │
│  │ │ Function BERHENTI di sini!    │ │                                   │
│  │ │ Tidak pernah lanjut ke bawah │ │                                   │
│  │ └─────────────────────────────┘ │                                   │
│  │                                  │                                   │
│  │ // Kode di bawah ini TIDAK       │                                   │
│  │ // akan pernah dieksekusi        │                                   │
│  └─────────────────────────────────┘                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram Kapan Gunakan Void vs Never

```
┌─────────────────────────────────────────────────────────────────────────┐
│            KAPAN GUNAKAN VOID vs NEVER?                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Gunakan VOID jika:                                                     │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ✅ Function hanya melakukan side effect                               │
│     • console.log()                                                    │
│     • Mengubah DOM                                                     │
│     • Mengirim data ke server                                          │
│     • Menulis ke file                                                  │
│                                                                         │
│  ✅ Function tidak peduli dengan return value                          │
│     • Hanya menjalankan aksi                                           │
│     • Tidak perlu mengembalikan hasil                                  │
│                                                                         │
│  Contoh:                                                                │
│  function log(message: string): void {                                 │
│    console.log(message);                                               │
│  }                                                                      │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  Gunakan NEVER jika:                                                    │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ⚠️ Function SELALU throw error (tanpa kondisi)                        │
│     • Error handler yang selalu throw                                 │
│     • Assert function yang selalu gagal                                │
│     • Function yang sengaja crash program                              │
│                                                                         │
│  ⚠️ Function infinite loop (tidak pernah selesai)                     │
│     • Loop tanpa exit condition                                       │
│                                                                         │
│  Contoh:                                                                │
│  function fail(message: string): never {                               │
│    throw new Error(message);  // Selalu gagal!                         │
│  }                                                                      │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  JANGAN gunakan NEVER jika:                                            │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ❌ Function kadang return, kadang throw                              │
│     • Gunakan tipe return normal saja                                 │
│                                                                         │
│  ❌ Function return sesuatu + mungkin throw                           │
│     • Annotate dengan tipe return yang diharapkan                    │
│                                                                         │
│  Contoh SALAH penggunaan never:                                        │
│  ────────────────────────────────────────────────────────────────────  │
│  function processData(data: string): never {  // ❌ SALAH!             │
│    if (!data) {                                                        │
│      throw new Error("No data");                                       │
│    }                                                                   │
│    return data;  // Ada return!                                       │
│  }                                                                      │
│                                                                         │
│  Seharusnya:                                                            │
│  function processData(data: string): string {  // ✅ BENAR              │
│    if (!data) {                                                        │
│      throw new Error("No data");                                       │
│    }                                                                   │
│    return data;                                                        │
│  }                                                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### A. Tipe Void untuk Function

**Definisi:**
- `void` = tipe khusus untuk function yang **tidak mengembalikan nilai**
- Function bisa selesai normal, tapi tidak return apa-apa
- Bisa return `null` atau `undefined` (jarang dilakukan)

**Syntax:**
```typescript
function namaFunction(arg: type): void {
  // body - tidak ada return value
}
```

**Contoh Praktis:**
```typescript
function logger(message: string): void {
  console.log(message);
  // Tidak ada return statement
}
```

**Penjelasan:**
1. Function menerima `message` sebagai string
2. Function melakukan `console.log(message)`
3. Function selesai tanpa return value
4. TypeScript mengerti ini dengan `: void`

---

### B. Aturan Void Return

**Bisa Return (Tapi Jarang):**
```typescript
function example(): void {
  return undefined;  // ✅ Valid, tapi jarang
  return null;       // ✅ Valid di JavaScript, tapi jarang
}
```

**Tidak Bisa Return Value Lain:**
```typescript
function example(): void {
  return 123;  // ❌ Error: number tidak bisa return void
}
```

**Best Practice:**
- Jangan tulis `return undefined` atau `return null`
- Biarkan function selesai tanpa return statement
- Lebih clean dan jelas

---

### C. Tipe Never untuk Function

**Definisi:**
- `never` = tipe khusus untuk function yang **tidak akan pernah selesai**
- Function selalu throw error atau infinite loop
- Function tidak pernah mencapai end of function

**Syntax:**
```typescript
function namaFunction(arg: type): never {
  throw new Error("...");
  // Kode di bawah ini TIDAK pernah dieksekusi
}
```

**Contoh Praktis:**
```typescript
function throwError(message: string): never {
  throw new Error(message);
  // Function berhenti di sini
  // Tidak pernah mencapai baris ini
}
```

**Penjelasan:**
1. Function dipanggil
2. `throw new Error(message)` dieksekusi
3. Function berhenti (exception thrown)
4. Program keluar dari function
5. Function tidak pernah selesai normal → `never`

---

### D. Kapan Gunakan Never?

**Skenario 1: Selalu Throw Error**
```typescript
function fail(message: string): never {
  throw new Error(message);
}

// Usage:
fail("Something went wrong");  // Program akan crash/error
```

**Skenario 2: Infinite Loop**
```typescript
function infiniteLoop(): never {
  while (true) {
    // Loop selamanya
  }
  // Baris ini tidak pernah tercapai
}
```

**Skenario 3: Assert Function**
```typescript
function assertNever(value: never): never {
  throw new Error("Unexpected value");
}
```

---

### E. Kapan TIDAK Gunakan Never?

**JANGAN gunakan `never` jika:**

1. **Function kadang return, kadang throw**
```typescript
// ❌ SALAH
function getValue(value: string): never {
  if (!value) {
    throw new Error("No value");
  }
  return value;  // Ada return!
}

// ✅ BENAR
function getValue(value: string): string {
  if (!value) {
    throw new Error("No value");
  }
  return value;  // Return string
}
```

2. **Function return sesuatu + mungkin throw**
```typescript
// ❌ SALAH
function process(data: string | null): never {
  if (!data) {
    throw new Error("No data");
  }
  return data;  // Ada return!
}

// ✅ BENAR
function process(data: string | null): string {
  if (!data) {
    throw new Error("No data");
  }
  return data;  // Return string
}
```

3. **Function return void + mungkin throw**
```typescript
// ❌ SALAH
function logOrError(message: string | null): never {
  if (!message) {
    throw new Error("No message");
  }
  console.log(message);
  // Tidak return apa-apa → void, bukan never!
}

// ✅ BENAR
function logOrError(message: string | null): void {
  if (!message) {
    throw new Error("No message");
  }
  console.log(message);
  // Return void
}
```

---

### F. Perbedaan Utama Void vs Never

| Aspek | `void` | `never` |
|-------|--------|---------|
| **Function selesai?** | ✅ Ya | ❌ Tidak |
| **Ada return?** | Tidak ada (atau `undefined`) | Tidak ada sama sekali |
| **Execution** | Mencapai akhir function | Berhenti di tengah (throw) |
| **Usage** | Sangat sering | Sangat jarang |
| **Purpose** | Side effects | Selalu gagal/crash |

---

## 4. Bedah Kode & Error

### Contoh 1: Void Function yang Benar ✅

```typescript
function logger(message: string): void {
  console.log(message);
  // Tidak ada return
}

// ✅ Valid
logger("Hello, World!");
// Output: Hello, World!
```

---

### Contoh 2: Void Function dengan Return (Salah) ❌

```typescript
function calculate(a: number, b: number): void {
  return a + b;  // ❌ Error!
}

// TypeScript Error:
// ❌ Type 'number' is not assignable to type 'void'.
```

**Penjelasan:**
- Annotation bilang: tidak return apa-apa (`void`)
- Tapi body mengembalikan `number`
- TypeScript mencegah kesalahan ini

---

### Contoh 3: Never Function yang Benar ✅

```typescript
function throwError(message: string): never {
  throw new Error(message);
  // Kode di bawah tidak pernah dieksekusi
}

// Usage:
try {
  throwError("Critical error!");
} catch (error) {
  console.log(error);  // Error ditangkap
}
```

---

### Contoh 4: Never Function dengan Return (Salah) ❌

```typescript
function sometimesThrow(condition: boolean): never {
  if (condition) {
    throw new Error("Error!");
  }
  return "success";  // ❌ Error!
}

// TypeScript Error:
// ❌ Type 'string' is not assignable to type 'never'.
```

**Penjelasan:**
- Annotation `never` = tidak pernah return apa-apa
- Tapi ada cabang yang return `"success"`
- TypeScript: "Ini bukan never!"

---

### Contoh 5: Function dengan Throw tapi Return Normal ✅

```typescript
function getValue(value: string): string {
  if (!value) {
    throw new Error("No value");  // Boleh throw
  }
  return value;  // Tapi tetap return string
}

// ✅ BENAR - Return string, bukan never
// Karena ada return value yang valid
```

---

### Contoh 6: Void vs Never (Perbandingan)

```typescript
// VOID - Function selesai normal
function log(message: string): void {
  console.log(message);
}
log("Hello");  // ✅ Selesai, return undefined

// NEVER - Function tidak pernah selesai
function crash(message: string): never {
  throw new Error(message);
}
crash("Boom!");  // ❌ Error, function berhenti
```

---

### Contoh 7: Practical Use Case - Void

```typescript
// Event handler - common void usage
function handleClick(event: MouseEvent): void {
  console.log("Clicked at:", event.x, event.y);
  // Tidak return apa-apa
}

// DOM manipulation - common void usage
function updateElement(id: string, text: string): void {
  const element = document.getElementById(id);
  if (element) {
    element.textContent = text;
  }
  // Tidak return apa-apa
}
```

---

### Contoh 8: Practical Use Case - Never (Rare)

```typescript
// Type assertion helper
function assertNever(value: never): never {
  throw new Error(`Unexpected value: ${value}`);
}

// Usage in exhaustive checks
type Shape = { kind: 'circle' } | { kind: 'square' };

function getArea(shape: Shape): number {
  switch (shape.kind) {
    case 'circle':
      return Math.PI * 5 * 5;
    case 'square':
      return 5 * 5;
    default:
      return assertNever(shape);  // TypeScript tahu semua case covered
  }
}
```

---

## Ringkasan

| Tipe | Gunakan Ketika | Contoh |
|------|----------------|--------|
| **`void`** | Function tidak return nilai | `console.log()`, DOM manipulation |
| **`never`** | Function tidak pernah selesai | Function yang selalu throw error |
| **Tipe normal** | Function return nilai | `string`, `number`, dll |

**Aturan Emas:**
1. ✅ **Void** = function tanpa return value (sangat sering)
2. ⚠️ **Never** = function yang selalu gagal (sangat jarang)
3. ❌ **Jangan gunakan never** jika function ada return value

**Best Practice:**
- Gunakan `void` untuk function yang hanya side effect
- Hindari penggunaan `never` kecuali benar-benar diperlukan
- Jangan annotate dengan `never` jika function kadang return value
- TypeScript akan infer `never` otomatis untuk infinite loop

**Poin Penting:**
1. `void` = function selesai tapi tidak return apa-apa
2. `never` = function tidak pernah selesai (selalu throw)
3. `void` sangat sering digunakan, `never` corner case
4. Function yang kadang return + kadang throw = gunakan tipe return normal
5. Jangan gunakan `never` jika ada possibility untuk return value
