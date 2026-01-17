# Pengenalan Type Annotations vs Type Inference

## 1. Inti Pembahasan (TL;DR)
Video ini memperkenalkan dua fitur TypeScript: **Type Annotations** (kita tulis kode untuk memberi tahu type) dan **Type Inference** (TypeScript otomatis mencari tahu type). Kedua fitur ini saling berlawanan—manual vs otomatis—dan akan dibahas untuk variables, functions, dan objects.

---

## 2. Visualisasi Konsep (Annotations vs Inference)

### Perbedaan Mendasar
```
┌─────────────────────────────────────────────────────────────┐
│  TYPE ANNOTATIONS (MANUAL)                                  │
├─────────────────────────────────────────────────────────────┤
│  Anda menulis kode untuk memberi tahu TypeScript            │
│                                                              │
│  const age: number = 25;  ← Anda tulis ": number"           │
│         │                                                    │
│         └─ Type annotation (manual)                         │
│                                                              │
│  "Hai TypeScript, ini angka!"                               │
└─────────────────────────────────────────────────────────────┘

                          ↓ VS ↓

┌─────────────────────────────────────────────────────────────┐
│  TYPE INFERENCE (OTOMATIS)                                  │
├─────────────────────────────────────────────────────────────┤
│  TypeScript otomatis mencari tahu type                     │
│                                                              │
│  const age = 25;         ← Tidak ada type annotation        │
│         │                                                    │
│         └─ TypeScript infer: "Oh, ini pasti number!"        │
│                                                              │
│  "TypeScript cek sendiri ya..."                            │
└─────────────────────────────────────────────────────────────┘
```

### Alur Keputusan: Siapa yang Menentukan Type?
```
┌─────────────────────────────────────────────────────────────┐
│  ANDA MENULIS KODE                                           │
└─────────────────────────────────────────────────────────────┘
         │
         │ Pertanyaan: Siapa yang tentukan type?
         ▼
┌─────────────────────────────────────────────────────────────┐
│  PILIHAN 1: TYPE ANNOTATIONS                                │
├─────────────────────────────────────────────────────────────┤
│  • ANDA tulis type secara eksplisit                         │
│  • Contoh: const age: number = 25;                          │
│  • Lebih jelas dan eksplisit                                 │
│  • Kerja manual                                              │
└─────────────────────────────────────────────────────────────┘

                          ATAU

┌─────────────────────────────────────────────────────────────┐
│  PILIHAN 2: TYPE INFERENCE                                   │
├─────────────────────────────────────────────────────────────┤
│  • TYPESCRIPT yang cari tahu type                           │
│  • Contoh: const age = 25;                                  │
│  • Lebih singkat dan bersih                                 │
│  • Otomatis                                                  │
└─────────────────────────────────────────────────────────────┘
```

### Struktur Pembahasan
```
┌─────────────────────────────────────────────────────────────┐
│  TOPIK: TYPE ANNOTATIONS & INFERENCE                         │
└─────────────────────────────────────────────────────────────┘
         │
         ├─► APLIKASI KE VARIABLES
         │   • Definisi & Overview
         │   • Code Examples
         │   • Why We Care
         │   • When to Use
         │
         ├─► APLIKASI KE FUNCTIONS
         │   • Definisi & Overview
         │   • Code Examples
         │   • Why We Care
         │   • When to Use
         │
         └─► APLIKASI KE OBJECTS
             • Definisi & Overview
             • Code Examples
             • Why We Care
             • When to Use
```

---

## 3. Penjelasan Detail (Step-by-Step)

### A. Apa itu Type Annotations?

#### Definisi
> **Type Annotation** adalah sedikit kode yang kita tulis untuk memberi tahu TypeScript apa type dari value yang direfer oleh sebuah variable.

#### Syntax Dasar
```typescript
const variableName: type = value;
                   ↑
                   └─ Type annotation di sini
```

#### Contoh
```typescript
// Type annotation eksplisit
const name: string = "John";
const age: number = 25;
const isActive: boolean = true;
const hobbies: string[] = ["reading", "coding"];
```

### B. Apa itu Type Inference?

#### Definisi
> **Type Inference** adalah TypeScript mencoba mencari tahu secara otomatis apa type dari value yang direfer oleh sebuah variable.

#### Cara Kerja
```typescript
// Type inference otomatis
const name = "John";     // TypeScript infer: string
const age = 25;          // TypeScript infer: number
const isActive = true;   // TypeScript infer: boolean
const hobbies = ["reading", "coding"];  // TypeScript infer: string[]
```

### C. Perbandingan: Annotations vs Inference

| Aspek | Type Annotations | Type Inference |
|-------|-----------------|----------------|
| **Siapa yang tentukan?** | Developer (manual) | TypeScript (otomatis) |
| **Perlu tulis type?** | Ya, eksplisit | Tidak, otomatis |
| **Kode** | Lebih verbose | Lebih bersih |
| **Kontrol** | Penuh | Terbatas |
| **Error checking** | Sama-sama kuat | Sama-sama kuat |

#### Contoh Side-by-Side
```typescript
// TYPE ANNOTATIONS (MANUAL)
const name: string = "John";
const age: number = 25;
const isActive: boolean = true;

// TYPE INFERENCE (OTOMATIS)
const name = "John";      // TypeScript infer: string
const age = 25;           // TypeScript infer: number
const isActive = true;    // TypeScript infer: boolean
```

### D. Konflik: Manual vs Otomatis

#### Pertanyaan Besar
> "Apakah kita akan melakukan semuanya secara manual dengan type annotations, atau kita serahkan ke TypeScript dengan type inference?"

#### Dua Pendekatan
```
┌─────────────────────────────────────────────────────────────┐
│  PENDAKAT 1: FULL MANUAL (Annotations)                      │
├─────────────────────────────────────────────────────────────┤
│  const name: string = "John";                               │
│  const age: number = 25;                                    │
│  const isActive: boolean = true;                            │
│                                                              │
│  Pro: Semua eksplisit dan jelas                              │
│  Kontra: Banyak kode tambahan                               │
└─────────────────────────────────────────────────────────────┘

                          ↓

┌─────────────────────────────────────────────────────────────┐
│  PENDAKAT 2: FULL OTOMATIS (Inference)                      │
├─────────────────────────────────────────────────────────────┤
│  const name = "John";                                       │
│  const age = 25;                                            │
│  const isActive = true;                                     │
│                                                              │
│  Pro: Kode lebih bersih                                     │
│  Kontra: Kurang eksplisit                                   │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. Alur Pembahasan Topik

### Untuk Setiap Kategori (Variables, Functions, Objects)

#### Struktur Konsisten
1. **Definisi & Overview**
   - Apa itu annotations?
   - Apa itu inference?

2. **Code Examples**
   - (Urutan ditukar dari sebelumnya)
   - Contoh langsung di code editor

3. **Why We Care**
   - Mengapa fitur ini penting?

4. **When to Use**
   - Kapan sebaiknya menggunakan annotations vs inference?

### Tiga Kategori yang Akan Dibahas
```
1. VARIABLES
   const name: string = "John";

2. FUNCTIONS
   function add(a: number, b: number): number {
     return a + b;
   }

3. OBJECTS/INTERFACES
   interface User {
     name: string;
     age: number;
   }
```

---

## 5. Ringkasan

### Dua Konsep Kunci
| Konsep | Definisi Singkat | Siapa yang Kerja? |
|--------|------------------|-------------------|
| **Type Annotations** | Kita tulis type secara eksplisit | Developer (Manual) |
| **Type Inference** | TypeScript mencari tahu type sendiri | TypeScript (Otomatis) |

### Pertanyaan Besar
> "Apakah Anda ingin menulis semua types secara manual (annotations) atau serahkan ke TypeScript (inference)?"

### Apa yang Akan Datang?
Di video berikutnya, kita akan lihat **contoh kode langsung** untuk variables!

**Langkah Selanjutnya:** Code examples untuk type annotations dan inference pada variables! 🚀
