# Kapan Gunakan Type Annotations? (Skenario 2)

## 1. Inti Pembahasan (TL;DR)

Video ini menjelaskan **skenario kedua** di mana kita harus menggunakan type annotation: ketika **deklarasi variabel** dan **inisialisasi nilai** dilakukan di baris yang terpisah. Type inference hanya bekerja jika keduanya dalam satu baris, jadi jika kita memisahkannya, TypeScript tidak bisa menebak tipe datanya dan akan memberikan tipe `any` (yang berbahaya). Solusinya adalah memberikan type annotation secara manual.

---

## 2. Visualisasi Konsep (Type System)

### Tabel Perbandingan: Satu Baris vs Terpisah

| Pola Code | Type Inference | Hasil Tipe | Solusi |
|-----------|----------------|------------|--------|
| **Satu Baris** | ✅ Aktif | Tipe terdeteksi otomatis | Tidak perlu annotation |
| **Terpisah** | ❌ Tidak aktif | `any` (bahaya) | Tambah annotation manual |

### Diagram Alur Type Inference

```
┌─────────────────────────────────────────────────────────────────────────┐
│              TYPE INFERENCE: SATU BARIS vs TERPISAH                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  SCENARIO 1: SATU BARIS (Inference AKTIF ✅)                           │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  let foundWord = false;                                                │
│  ───────┬───────────┬───┘                                                │
│         │           │                                                   │
│    Declaration   Initialization                                         │
│      (sama baris)                                                       │
│            │                                                            │
│            ▼                                                            │
│  TypeScript: "Oh, foundWord diisi false (boolean)"                     │
│            │                                                            │
│            ▼                                                            │
│  Hasil: foundWord: boolean ✅                                           │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  SCENARIO 2: TERPISAH (Inference GAGAL ❌)                              │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  let foundWord;                                                         │
│  ───────┬─────┘                                                        │
│         │                                                              │
│    Declaration (baris 1)                                               │
│         │                                                              │
│         ▼                                                              │
│  TypeScript: "Aku tidak tahu tipe foundWord"                          │
│         │                                                              │
│         ▼                                                              │
│  Hasil: foundWord: any ⚠️                                              │
│                                                                         │
│  ... (beberapa baris kode lain) ...                                     │
│                                                                         │
│  foundWord = true;  // Initialization (baris terpisah)                 │
│  ────────┬──────┘                                                     │
│          │                                                            │
│          └─ Terlambat! Inference sudah gagal                           │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  SOLUSI: TAMBAHKAN ANNOTATION                                          │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  let foundWord: boolean;  // ← Annotation manual                       │
│  foundWord = true;                                                     │
│                                                                         │
│  Hasil: foundWord: boolean ✅ (aman!)                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram Praktis: For Loop Pattern

```
┌─────────────────────────────────────────────────────────────────────┐
│           CONTOH PRAKTIS: FOR LOOP DENGAN VARIBALE TERPISAH        │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  const words = ["red", "green", "blue"];                            │
│                                                                     │
│  ❌ POLA SALAH (implicit any)                                       │
│  ─────────────────────────────────────────────────────────────────  │
│                                                                     │
│  let foundWord;  // Declaration saja                                │
│                                                                     │
│  for (let i = 0; i < words.length; i++) {                           │
│    if (words[i] === "green") {                                      │
│      foundWord = true;  // Initialization terlambat                 │
│    }                                                                │
│  }                                                                  │
│                                                                     │
│  TypeScript: "foundWord: any ⚠️"                                    │
│  Warning: "Variable implicitly has type 'any'"                      │
│                                                                     │
│  ═════════════════════════════════════════════════════════════════  │
│                                                                     │
│  ✅ SOLUSI 1: Annotation Manual                                      │
│  ─────────────────────────────────────────────────────────────────  │
│                                                                     │
│  let foundWord: boolean;  // ← Tambah annotation                    │
│                                                                     │
│  for (let i = 0; i < words.length; i++) {                           │
│    if (words[i] === "green") {                                      │
│      foundWord = true;                                              │
│    }                                                                │
│  }                                                                  │
│                                                                     │
│  TypeScript: "foundWord: boolean ✅"                                │
│  Warning hilang!                                                     │
│                                                                     │
│  ═════════════════════════════════════════════════════════════════  │
│                                                                     │
│  ✅ SOLUSI 2: Inisialisasi Langsung (LEBIH BAIK)                   │
│  ─────────────────────────────────────────────────────────────────  │
│                                                                     │
│  let foundWord = false;  // Declaration + Initialization satu baris │
│                                                                     │
│  for (let i = 0; i < words.length; i++) {                           │
│    if (wordsi === "green") {                                        │
│      foundWord = true;                                              │
│    }                                                                │
│  }                                                                  │
│                                                                     │
│  TypeScript: "foundWord: boolean ✅" (inference otomatis)          │
│  Kode lebih bersih!                                                 │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### A. Skenario 2: Deklarasi Terpisah dari Inisialisasi

**Aturan:**
> Jika deklarasi variabel dan inisialisasi nilai dilakukan di baris terpisah, type inference TIDAK akan bekerja. Kita harus memberikan type annotation secara manual.

**Contoh Masalah:**
```typescript
let foundWord;  // Declaration (baris 1)

// ... banyak kode lain ...

foundWord = true;  // Initialization (baris terpisah)
```

**Kenapa Inference Gagal?**
1. Saat baris 1, TypeScript melihat `let foundWord;`
2. Tidak ada nilai awal, TypeScript bingung
3. TypeScript memberikan tipe `any`
4. Inisialisasi di baris lain sudah terlambat

---

### B. Contoh Praktis: For Loop

**Kasus Nyata:**
```typescript
const words = ["red", "green", "blue"];

let foundWord;  // ← Declaration saja

for (let i = 0; i < words.length; i++) {
  if (words[i] === "green") {
    foundWord = true;  // ← Initialization di dalam loop
  }
}

// Hasil: foundWord: any ⚠️
```

**Masalah:**
- Variabel dideklarasikan di luar loop
- Nilai diassign di dalam loop (baris terpisah)
- TypeScript tidak bisa menebak tipe saat deklarasi

**Warning yang Muncul:**
```
Variable 'foundWord' implicitly has type 'any' in some locations
where its type control flow analysis is unable to determine.
```

---

### C. Solusi 1: Tambah Annotation Manual

**Code:**
```typescript
const words = ["red", "green", "blue"];

let foundWord: boolean;  // ← Annotation manual

for (let i = 0; i < words.length; i++) {
  if (words[i] === "green") {
    foundWord = true;
  }
}

// Hasil: foundWord: boolean ✅
// Warning hilang!
```

**Penjelasan:**
- Kita memberi tahu TypeScript: "foundWord akan berisi boolean"
- TypeScript tidak perlu menebak lagi
- Type safety kembali aktif

---

### D. Solusi 2: Inisialisasi Langsung (Lebih Baik)

**Code:**
```typescript
const words = ["red", "green", "blue"];

let foundWord = false;  // ← Declaration + Initialization satu baris

for (let i = 0; i < words.length; i++) {
  if (words[i] === "green") {
    foundWord = true;
  }
}

// Hasil: foundWord: boolean ✅
// Type inference otomatis bekerja!
```

**Kenapa Ini Lebih Baik?**
- Tidak perlu annotation manual
- Type inference otomatis bekerja
- Kode lebih bersih dan jelas
- Ada nilai default yang jelas

---

### E. Kapan Skenario Ini Terjadi?

**Contoh-contoh Nyata:**

1. **Variabel dalam Loop/Conditional**
```typescript
let result;  // Akan diisi tergantung kondisi

if (someCondition) {
  result = "success";
} else {
  result = "error";
}
// result: any (bahaya!)
```

2. **Variabel untuk Callback**
```typescript
let callback;  // Akan diisi nanti

setTimeout(() => {
  callback = () => console.log("done");
}, 1000);
// callback: any (bahaya!)
```

3. **Multi-step Initialization**
```typescript
let data;  // Akan diisi setelah fetch

fetch('/api/data')
  .then(response => response.json())
  .then(json => {
    data = json;  // Terlambat!
  });
// data: any (bahaya!)
```

---

## 4. Bedah Kode & Error

### Contoh 1: Implicit Any Warning ⚠️

```typescript
let foundWord;  // ← Tidak ada tipe jelas

for (let i = 0; i < 10; i++) {
  foundWord = true;
}

// TypeScript Warning:
// ⚠️ Variable 'foundWord' implicitly has an 'any' type.
// ⚠️ You might get a better type if you initialize the variable
```

**Penjelasan:**
- TypeScript mendeteksi `foundWord` tidak punya tipe jelas
- Muncul warning `implicit any`
- Saran: Tambah annotation atau inisialisasi langsung

---

### Contoh 2: Dengan Annotation Manual ✅

```typescript
let foundWord: boolean;  // ← Annotation eksplisit

for (let i = 0; i < 10; i++) {
  foundWord = true;
}

// TypeScript: ✅ Tidak ada warning
// foundWord: boolean (aman!)
```

**Penjelasan:**
- Annotation menghilangkan warning
- TypeScript tahu foundWord adalah boolean
- Type safety aktif kembali

---

### Contoh 3: Dengan Inisialisasi Langsung ✅

```typescript
let foundWord = false;  // ← Inisialisasi langsung

for (let i = 0; i < 10; i++) {
  foundWord = true;
}

// TypeScript: ✅ Tidak ada warning
// foundWord: boolean (aman!)
// Type inference otomatis bekerja
```

**Penjelasan:**
- Cara terbaik jika memungkinkan
- Declaration dan initialization dalam satu baris
- Tidak perlu annotation manual

---

### Contoh 4: Perbandingan Semua Pendekatan

```typescript
// ❌ BURUK: Implicit any
let foundWord;
foundWord = true;

// ✅ BAIK: Annotation manual
let foundWord: boolean;
foundWord = true;

// ✅ LEBIH BAIK: Inisialisasi langsung
let foundWord = false;
foundWord = true;
```

**Perbandingan:**
1. Pertama: Bahaya (`any`)
2. Kedua: Aman (annotation manual)
3. Ketiga: Paling baik (inference otomatis)

---

## Ringkasan

| Konsep | Penjelasan |
|--------|------------|
| **Skenario 2** | Deklarasi dan inisialisasi di baris terpisah |
| **Masalah** | Type inference tidak bekerja → `any` |
| **Solusi 1** | Tambah annotation manual: `let x: type;` |
| **Solusi 2** | Inisialisasi langsung: `let x = defaultValue;` |
| **Rekomendasi** | Gunakan solusi 2 jika memungkinkan |

**Aturan Emas:**
1. ✅ Usahakan declaration dan initialization dalam satu baris
2. ⚠️ Jika terpisah, tambahkan annotation manual
3. 🎯 Tujuan: Hindari tipe `any` sama sekali

**Poin Penting:**
1. Type inference hanya bekerja dalam satu baris/ekspresi
2. Pemisahan declaration dan initialization = `any` otomatis
3. Warning TypeScript akan memberitahu jika ada implicit `any`
4. Dua solusi: annotation manual atau inisialisasi langsung
5. Solusi terbaik: Inisialisasi langsung (lebih bersih)
