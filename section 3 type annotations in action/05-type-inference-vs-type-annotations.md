# Type Inference vs Type Annotations

## 1. Inti Pembahasan (TL;DR)

Video ini menjelaskan **Type Inference** - kemampuan TypeScript untuk menebak tipe data secara otomatis. Aturan utamanya: Jika deklarasi variabel dan inisialisasi nilai dilakukan dalam satu baris, TypeScript akan menebak tipe datanya. Kita akan **selalu mengandalkan type inference** sebisa mungkin, dan hanya menggunakan type annotation dalam 3 skenario tertentu (yang akan dibahas di video berikutnya).

---

## 2. Visualisasi Konsep (Type System)

### Tabel Perbandingan: Declaration vs Initialization

| Langkah | Proses | Contoh Code | Keterangan |
|---------|--------|-------------|------------|
| **1. Declaration** | Membuat variabel baru | `const color;` | Memberi nama variabel |
| **2. Initialization** | Memberi nilai pertama | `= "red";` | Mengisi nilai awal |
| **Satu Baris** | Declaration + Initialization | `const color = "red";` | Type inference AKTIF |

### Diagram Alur Type Inference

```
┌─────────────────────────────────────────────────────────────────────┐
│                    TYPE INFERENCE MECHANISM                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  SCENARIO 1: SATU BARIS (Inference AKTIF)                          │
│  ─────────────────────────────────────────────────────────────────  │
│                                                                     │
│  const color = "red";                                               │
│  ──────┬─────────┬───┬───┘                                          │
│        │         │   │                                             │
│    Declaration   │   Initialization                                │
│        │         │   │                                             │
│        └─────────┴───┘                                             │
│        Terjadi dalam SATU ekspresi/baris                            │
│                   │                                                │
│                   ▼                                                │
│  TypeScript menganalisis: "Oh nilainya 'red', berarti string!"     │
│                   │                                                │
│                   ▼                                                │
│  TypeScript otomatis beri tipe: color: string                      │
│                                                                     │
│  ═════════════════════════════════════════════════════════════════  │
│                                                                     │
│  SCENARIO 2: TERPISAH (Inference GAGAL)                            │
│  ─────────────────────────────────────────────────────────────────  │
│                                                                     │
│  let apples;                                                        │
│  apples = 5;                                                        │
│  ──────┬─────┘                                                     │
│           │                                                        │
│           ▼                                                        │
│  Declaration dan Initialization terpisah                            │
│           │                                                        │
│           ▼                                                        │
│  TypeScript bingung: "Apa tipe apples? Aku tidak tahu!"           │
│           │                                                        │
│           ▼                                                        │
│  TypeScript beri tipe: apples: any (bahaya!)                       │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Diagram Keputusan: Inference vs Annotation

```
┌─────────────────────────────────────────────────────────────────────┐
│              KAPAN GUNAKAN INFERENCE vs ANNOTATION?                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Mulai                                                              │
│    │                                                                │
│    ▼                                                                │
│  Deklarasi + Inisialisasi dalam SATU baris?                        │
│    │                                                                │
│    ├─── YA ──→ GUNAKAN TYPE INFERENCE                              │
│    │            (Biarkan TypeScript menebak)                        │
│    │                                                                │
│    └─── TIDAK ──→ GUNAKAN TYPE ANNOTATION                          │
│                  (Tulis tipe secara manual)                         │
│                                                                     │
│  ═════════════════════════════════════════════════════════════════  │
│                                                                     │
│  ATURAN UTAMA KURSUS INI:                                           │
│  ─────────────────────────────────────────────────────────────────  │
│                                                                     │
│  99% Gunakan:  Type Inference                                      │
│               const color = "red";  ✅                              │
│                                                                     │
│  1% Gunakan:   Type Annotation (3 skenario khusus)                 │
│               const color: string = "red";  ⚠️                      │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### A. Dua Langkah Pembuatan Variabel

Setiap kali kita membuat variabel, sebenarnya ada **2 langkah terpisah**:

**Langkah 1: Variable Declaration (Deklarasi)**
```typescript
const color;
```
- Memberi tahu program bahwa ada variabel baru
- Hanya memberi nama variabel
- Belum ada nilai

**Langkah 2: Variable Initialization (Inisialisasi)**
```typescript
= "red";
```
- Memberikan nilai pertama ke variabel
- Mengisi variabel dengan data awal

**Gabungan Dua Langkah:**
```typescript
const color = "red";
// ──────┬───┬───┬───┘
//        │   │   │
//    Declaration  Initialization
```

---

### B. Aturan Type Inference

**Rule Utama:**
> Jika deklarasi dan inisialisasi dilakukan dalam **satu baris** (satu ekspresi), TypeScript akan menggunakan type inference.

**Contoh Inference Berhasil:**
```typescript
const color = "red";
// TypeScript menganalisis:
// 1. Declaration: const color
// 2. Initialization: = "red"
// 3. Keduanya dalam satu baris → Type inference AKTIF
// 4. TypeScript melihat nilai "red" → Ini string!
// 5. Hasil: color: string
```

**Tanpa Annotation:**
```typescript
const color = "red";
// ❌ Tidak perlu tulis: const color: string = "red";
// ✅ Cukup tulis: const color = "red";
// TypeScript tetap tahu color adalah string
```

---

### C. Kapan Inference GAGAL?

**Ketika Declaration dan Initialization Terpisah:**

```typescript
let apples;
apples = 5;
```

**Apa yang Terjadi?**
1. Baris 1: `let apples;` → Declaration tanpa nilai
2. Baris 2: `apples = 5;` → Initialization di baris terpisah
3. TypeScript bingung: "Saat deklarasi, aku tidak tahu tipe apples!"
4. Hasil: `apples: any` (bahaya!)

**Apa itu `any`?**
- Tipe khusus yang berarti "apa saja"
- TypeScript tidak bisa memvalidasi tipe
- Hilangnya keamanan type safety
- Akan dibahas lebih detail di video selanjutnya

---

### D. Kapan Kita Gunakan Annotation?

**Filosofi Kursus Ini:**
> **Selalu gunakan type inference** sebisa mungkin!

**Kapan TIDAK perlu annotation (99% kasus):**
```typescript
// ✅ GUNAKAN INFERENCE
const color = "red";
const count = 5;
const isActive = true;
const numbers = [1, 2, 3];
const user = { name: "John", age: 25 };
```

**Kapan PERLU annotation (1% kasus):**
Ada 3 skenario khusus di mana kita **harus** menggunakan type annotation:
1. [Skenario 1 - Akan dibahas video berikutnya]
2. [Skenario 2 - Akan dibahas video berikutnya]
3. [Skenario 3 - Akan dibahas video berikutnya]

**Catatan Penting:**
- Video ini hanya menjelaskan konsep dasar
- 3 skenario untuk annotation akan dibahas di video berikutnya
- Untuk sekarang, fokus pahami aturan inference dulu

---

## 4. Bedah Kode & Error

### Contoh 1: Inference Berhasil ✅

```typescript
const color = "red";

// Coba hover atas "color"
// TypeScript akan menampilkan: color: string
// TANPA kita menulis annotation secara manual!

// Sama dengan jika kita tulis:
const color: string = "red";  // Hasilnya SAMA PERSIS
```

**Penjelasan:**
- Declaration (`const color`) dan Initialization (`= "red"`) dalam satu baris
- TypeScript menebak: Nilai `"red"` adalah string
- Hasil: `color` otomatis bertipe `string`

---

### Contoh 2: Inference Gagal ❌

```typescript
let apples;
apples = 5;

// Coba hover atas "apples"
// TypeScript akan menampilkan: apples: any
// ⚠️ BAHAYA! TypeScript tidak tahu tipe datanya!
```

**Penjelasan:**
- Baris 1: Declaration saja (`let apples;`)
- Baris 2: Initialization terpisah (`apples = 5;`)
- TypeScript tidak bisa menebak saat declaration
- Hasil: `apples: any` (type safety hilang)

**Solusi (Gunakan Annotation):**
```typescript
let apples: number;
apples = 5;

// Sekarang apples: number (aman!)
```

---

### Contoh 3: Kode Bersih dengan Inference

```typescript
// ✅ KODE BERSIH - Tanpa annotation yang tidak perlu
const color = "red";
const count = 10;
const price = 99.99;
const isValid = true;
const colors = ["red", "green", "blue"];
const user = { name: "John", age: 30 };

// TypeScript tetap tahu semua tipe datanya!
// Hover masing-masing variabel untuk melihat:
// color: string
// count: number
// price: number
// isValid: boolean
// colors: string[]
// user: { name: string; age: number; }
```

**Kenapa Ini Bagus?**
- Kode lebih pendek dan bersih
- Tidak ada annotation yang berlebihan
- TypeScript tetap memberikan type safety
- Lebih mudah dibaca dan dimaintain

---

### Contoh 4: Bandingkan Dengan Annotation Manual

```typescript
// ❌ BERLEBIHAN - Annotation tidak perlu
const color: string = "red";
const count: number = 10;
const isValid: boolean = true;

// ✅ LEBIH BAIK - Gunakan inference
const color = "red";
const count = 10;
const isValid = true;

// Hasilnya SAMA PERSIS, tapi kode lebih bersih!
```

---

## Ringkasan

| Konsep | Aturan | Contoh |
|--------|--------|--------|
| **Type Inference** | Otomatis jika declaration + initialization dalam satu baris | `const x = 5;` → `x: number` |
| **Type Annotation** | Manual saat inference tidak cukup (3 skenario) | `const x: number = 5;` |
| **Tipe `any`** | Muncul saat inference gagal | `let x; x = 5;` → `x: any` ⚠️ |

**Aturan Emas:**
1. ✅ **Selalu gunakan inference** jika memungkinkan
2. ⚠️ **Gunakan annotation** hanya dalam 3 skenario khusus
3. ❌ **Hindari `any`** - itu kehilangan type safety

**Poin Penting dari Video:**
- Type inference bekerja saat declaration dan initialization dalam satu baris
- Kita akan 99% menggunakan inference di kursus ini
- Hanya 1% kasus yang membutuhkan annotation (dibahas selanjutnya)
- Type inference membuat kode lebih bersih dan mudah dibaca
