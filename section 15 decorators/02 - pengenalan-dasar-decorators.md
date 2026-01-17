# Pengenalan Dasar Decorators - Bagian 1

## 1. Inti Pembahasan (TL;DR)

**Decorator** adalah function yang bisa digunakan untuk memodifikasi, mengubah, atau "bermain-main" dengan property dan method di dalam class. Decorators di TypeScript berbeda cukup jauh dengan JavaScript decorators - meskipun mirip, aturannya banyak yang berbeda. Fitur ini masih **100% experimental**, artinya syntax dan behavior bisa berubah di masa depan.

**Poin Penting dari Video Ini:**
- Decorators hanya digunakan pada class (tidak bisa berdiri sendiri)
- Urutan eksekusi decorator adalah kunci untuk memahaminya
- Perlu mengaktifkan `experimentalDecorators` di tsconfig.json

---

## 2. Visualisasi Konsep Dasar Decorators

### Apa itu Decorator?

```
┌─────────────────────────────────────────────────────────────┐
│                   CLASS BOAT                                 │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  @testDecorator        ← Decorator ditaruh di atas target    │
│  pilot() { ... }       ← Target: Method                      │
│                                                              │
│  color: string;        ← Bisa juga ditaruh di property       │
│                                                              │
│  get formattedColor()  ← Bisa juga di getter/accessor       │
│                                                              │
│  @classDecorator       ← Bisa juga di class definition       │
│  class Boat { ... }                                          │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Perbedaan TypeScript vs JavaScript Decorators

| Aspek | TypeScript Decorators | JavaScript Decorators |
|-------|----------------------|----------------------|
| **Status** | Experimental | Stage 3 Proposal |
| **Scope** | Hanya class | Bisa object, function, dll |
| **Syntax** | `@decorator` | Sama `@decorator` |
| **Aturan** | Banyak perbedaan | Lebih standar |
| **Runtime** | Compile-time + Runtime | Runtime saja |

**⚠️ Peringatan:** Jangan anggap Anda sudah mahir hanya karena pernah pakai JavaScript decorators. Aturan di TypeScript berbeda!

---

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Definisi Decorator

Decorator adalah function yang bisa:
- ✅ **Modify** - Mengubah property/method
- ✅ **Change** - Mengganti behavior
- ✅ **Mess around** - Berinteraksi dengan bagian-bagian class

**Lokasi Penerapan Decorator:**
1. **Properties** - Contoh: `@format color: string`
2. **Methods** - Contoh: `@log pilot()`
3. **Static Methods** - Contoh: `@validate static create()`
4. **Accessors** - Contoh: `@deprecated get formattedColor()`
5. **Classes** - Contoh: `@component class Boat`

### Konsep B: Experimental Feature

> "Decorators in TypeScript are 100% experimental"

Ini berarti:
- Syntax bisa berubah di versi TypeScript masa depan
- Behavior mungkin berbeda dari versi sekarang
- Butuh konfigurasi khusus untuk mengaktifkannya
- Tidak digaransi backward compatibility

---

## 4. Setup Project & Konfigurasi

### Membuat Project Structure

Instructor membuat folder `features` untuk experiment:

```bash
# Navigasi ke workspace
cd /path/to/workspace

# Masuk ke folder features
cd features

# Buka code editor
code .
```

### Membuat File Decorators.ts

```typescript
// decorators.ts

class Boat {
  color: string;

  // Test decorator akan diterapkan di sini
  @testDecorator
  pilot(): void {
    console.log("swish");
  }

  get formattedColor(): string {
    return `This boat color is ${this.color}`;
  }
}
```

**Struktur Class yang Dibuat:**
```
Boat Class
├── Property: color (string)
├── Method: pilot()
│   └── Console.log "swish"
└── Accessor: formattedColor (getter)
    └── Return formatted string
```

---

## 5. Membuat Decorator Pertama

### Definisi Decorator Function

```typescript
// Test decorator function
function testDecorator(target: any, key: string): void {
  console.log("Target:", target);
  console.log("Key:", key);
}
```

**Penjelasan Arguments:**

| Argument | Type | Deskripsi |
|----------|------|-----------|
| `target` | `any` | Object yang berisi decorator ini (untuk method = prototype) |
| `key` | `string` | Nama property/method yang didekorasi |

**⚠️ Catatan:**
- Instructor sengaja pakai `any` untuk demonstrasi
- Biasanya kita hindari `any`, tapi ini untuk eksperimen

### Penerapan Decorator pada Method

```typescript
class Boat {
  color: string;

  @testDecorator  // ← Decorator ditaruh DI ATAS method
  pilot(): void {
    console.log("swish");
  }

  get formattedColor(): string {
    return `This boat color is ${this.color}`;
  }
}
```

**Syntax Rules:**
- ✅ `@testDecorator` (tanpa parentheses)
- ❌ `@testDecorator()` (ini akan error)
- Ditaruh tepat di atas target

---

## 6. Error: Experimental Decorators

### Error yang Muncul

```
⚠️ Error: Experimental support for decorators is not enabled.
Set the 'experimentalDecorators' option in your 'tsconfig.json' to remove this error.
```

**Visualisasi Error:**
```
class Boat {
  color: string;

  @testDecorator  ← Error di sini!
  pilot(): void {  ← Garis merah di VS Code
    console.log("swish");
  }
}
```

### Solusi: Buat tsconfig.json

#### Step 1: Generate Config File

```bash
# Di dalam folder features
tsc --init
```

#### Step 2: Edit tsconfig.json

Cari bagian **Experimental Options** di bagian bawah file:

**Before (Ter-comment):**
```json
{
  "compilerOptions": {
    // ... options lainnya ...

    /* Experimental Options */
    // "experimentalDecorators": true,  /* Enables experimental support for ES7 decorators. */
    // "emitDecoratorMetadata": true,  /* Enables experimental support for emitting type metadata for decorators. */
  }
}
```

**After (Uncomment & Fix):**
```json
{
  "compilerOptions": {
    // ... options lainnya ...
    
    /* Experimental Options */
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
```

⚠️ **PENTING: Fix Koma!**

Saat uncomment, pastikan:
1. Tambahkan koma setelah line sebelumnya
2. Hapus koma di line terakhir

**Example:**
```json
{
  "compilerOptions": {
    "target": "es5",  // ← Tambah koma di sini
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true  // ← Hapus koma di sini
  }
}
```

---

## 7. Menjalankan & Melihat Output

### Run File dengan ts-node

```bash
# Di folder features
ts-node decorators.ts
```

### Output Console

```javascript
Target: [Function: Boat] {}  // atau { Boat: [Function: Boat] }
Key: pilot
```

**Visualisasi Output:**
```
┌─────────────────────────────────────────┐
│  CONSOLE OUTPUT                          │
├─────────────────────────────────────────┤
│                                          │
│  Target: [Function: Boat] {}            │
│  ↓                                       │
│  Ini adalah prototype dari class Boat    │
│                                          │
│  Key: pilot                              │
│  ↓                                       │
│  Nama method yang didekorasi             │
│                                          │
└─────────────────────────────────────────┘
```

### Apa yang Terjadi?

1. TypeScript meng-compile file
2. Decorator dijalankan saat **definition** class, bukan saat **instantiation**
3. `target` = prototype dari class Boat
4. `key` = string "pilot" (nama method)

**Timeline Eksekusi:**
```
File di-run
    ↓
Class Boat didefinisikan
    ↓
Decorator @testDecorator dijalankan ← Console.log muncul di sini!
    ↓
Class definition selesai
    ↓
(Instance Boat belum dibuat)
```

---

## 8. Kesimpulan Bagian 1

**Yang Kita Pelajari:**

✅ **Definisi Decorator** - Function untuk memodifikasi class members
✅ **Perbedaan TS vs JS** - Aturan berbeda, jangan anggap sama!
✅ **Lokasi Penerapan** - Hanya bisa di class (property, method, accessor, class)
✅ **Experimental** - 100% experimental, bisa berubah
✅ **Setup tsconfig** - Butuh `experimentalDecorators: true`
✅ **Decorator Pertama** - `testDecorator` dengan console.log
✅ **Arguments** - `target` (prototype) dan `key` (nama method)

**Visualisasi Big Picture:**

```
┌─────────────────────────────────────────────────────────────┐
│              DECORATORS WORKFLOW                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. Decorator Function Didefinisikan                         │
│     function testDecorator(target, key) { ... }             │
│              ↓                                               │
│  2. tsconfig.json Dikonfigurasi                              │
│     "experimentalDecorators": true                          │
│              ↓                                               │
│  3. Decorator Diterapkan ke Class Member                     │
│     @testDecorator                                           │
│     pilot() { ... }                                          │
│              ↓                                               │
│  4. File Dijalankan (ts-node decorators.ts)                  │
│              ↓                                               │
│  5. Decorator Dijalankan (Saat Class Definition)             │
│     Console.log: target & key                                │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 9. Preview Bagian Selanjutnya

Di bagian selanjutnya, kita akan mempelajari:
- 🔍 **Apa sebenarnya `target` dan `key` ini?**
- 🔍 **Bagaimana cara mengakses prototype?**
- 🔍 **Bagaimana cara memodifikasi method dengan decorator?**
- 🔍 **Urutan eksekusi multiple decorators**

**Sampai jumpa di part 2! 🚀**

---

## Referensi Tambahan

- [TypeScript Handbook - Decorators](https://www.typescriptlang.org/docs/handbook/decorators)
- [TSConfig Experimental Options](https://www.typescriptlang.org/tsconfig#experimentalDecorators)
- [Decorator Metadata Proposal](https://github.com/rbuckton/reflect-metadata)

---

**Catatan Penulis:** Panduan ini berdasarkan transkrip video tentang pengenalan dasar decorators. Selalu ingat bahwa decorators di TypeScript masih experimental dan bisa berubah. Pastikan selalu cek dokumentasi terbaru!
