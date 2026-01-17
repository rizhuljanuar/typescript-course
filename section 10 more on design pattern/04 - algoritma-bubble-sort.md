# Algoritma Bubble Sort

## 1. Inti Pembahasan (TL;DR)

Kita akan mempelajari **Bubble Sort**, salah satu algoritma sorting paling sederhana. Algoritma ini bekerja dengan cara membandingkan elemen berpasangan dari kiri ke kanan, dan menukar (swap) posisinya jika elemen kiri lebih besar dari elemen kanan. Setelah satu iterasi penuh, elemen terbesar akan "mengapung" ke posisi paling kanan (karenanya disebut "bubble"). Proses ini diulang untuk sisa elemen yang belum tersortir. Meskipun tidak efisien untuk data besar, Bubble Sort cocok untuk proyek kita karena **simpel dan mudah dipahami**. Fokus utama kita bukan pada algoritma sorting yang cepat, tapi pada **bagaimana membuat kode ini reusable untuk berbagai tipe data**.

## 2. Visualisasi Konsep (Cara Kerja Bubble Sort)

### 📊 Proses Bubble Sort Langkah demi Langkah

Mari kita lihat bagaimana Bubble Sort mengurutkan array: `[0, 10, -1, 5]`

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                    ITERASI 1: Memindahkan angka terbesar ke kanan              │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  Array:        [0,   10,  -1,   5]                                             │
│                                                                                  │
│  Langkah 1.1:  [0,   10]  -1,   5     → 0 > 10? TIDAK → Tidak swap              │
│                     ↑    ↑                                                          │
│                                                                                  │
│  Langkah 1.2:  0,   [10,  -1]   5     → 10 > -1? YA → Swap!                     │
│                          ↑   ↑                                                      │
│                                                                                  │
│  Hasil swap:   0,   -1,   10,   5                                              │
│                                                                                  │
│  Langkah 1.3:  0,   -1,   [10,  5]    → 10 > 5? YA → Swap!                      │
│                               ↑   ↑                                                 │
│                                                                                  │
│  Hasil swap:   0,   -1,   5,   10                                              │
│                             ✅ 10 sekarang di posisi benar (paling kanan)        │
│                                                                                  │
│  Status setelah Iterasi 1:                                                       │
│  ┌─────────────────────────────────────┬─────────────────────────────────────┐  │
│  │  [0,  -1,  5,  10]                  │  [?,   ?,   ?,   ✅]               │  │
│  │     belum sortir                    │     10 sudah di posisi benar       │  │
│  └─────────────────────────────────────┴─────────────────────────────────────┘  │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────┐
│                    ITERASI 2: Memindahkan angka kedua terbesar                 │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  Array:        [0,  -1,  5,  10]                                               │
│                           ↑ ← Abaikan, sudah di posisi benar                    │
│                                                                                  │
│  Langkah 2.1:  [0,  -1]  5,   10     → 0 > -1? YA → Swap!                      │
│                   ↑   ↑                                                           │
│                                                                                  │
│  Hasil swap:   -1,  0,   5,   10                                              │
│                                                                                  │
│  Langkah 2.2:  -1,  [0,   5]   10     → 0 > 5? TIDAK → Tidak swap              │
│                        ↑   ↑                                                      │
│                                                                                  │
│  Status setelah Iterasi 2:                                                       │
│  ┌─────────────────────────────────────┬─────────────────────────────────────┐  │
│  │  [-1,  0,  5,  10]                  │  [?,   ?,   ✅,  ✅]               │  │
│  │     belum sortir                    │  5 dan 10 sudah di posisi benar    │  │
│  └─────────────────────────────────────┴─────────────────────────────────────┘  │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────┐
│                    ITERASI 3: Memindahkan angka ketiga terbesar                 │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  Array:        [-1,  0,   5,  10]                                              │
│                           ↑↑ ← Abaikan, sudah di posisi benar                   │
│                                                                                  │
│  Langkah 3.1:  [-1,  0]  5,   10     → -1 > 0? TIDAK → Tidak swap              │
│                    ↑   ↑                                                          │
│                                                                                  │
│  Status setelah Iterasi 3:                                                       │
│  ┌─────────────────────────────────────┬─────────────────────────────────────┐  │
│  │  [-1,  0,  5,  10]                  │  [✅,  ✅,  ✅,  ✅]               │  │
│  │     SUDAH TERURUT!                  │  Semua elemen di posisi benar      │  │
│  └─────────────────────────────────────┴─────────────────────────────────────┘  │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 🎯 Konsep "Bubble" (Mengapung)

```
Analogi Bubble Sort:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Setiap iterasi, elemen terbesar akan "mengapung" ke permukaan (posisi paling kanan)
seperti gelembung udara yang naik ke atas air.

Iterasi 1:  [?] [?] [?] [💎]  ← 💎 = elemen terbesar "mengapung" ke kanan
Iterasi 2:  [?] [?] [💎] [💎]
Iterasi 3:  [?] [💎] [💎] [💎]
Selesai:   [💎] [💎] [💎] [💎]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### 📈 Struktur Loop dalam Bubble Sort

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                  STRUKTUR NESTED FOR LOOP                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  for (i = 0; i < array.length; i++) {        ← LOOP LUAR (Outer Loop)      │
│     for (j = 0; j < array.length - 1 - i; j++) { ← LOOP DALAM (Inner Loop) │
│                                                                              │
│        // Bandingkan elemen berpasangan                                     │
│        if (array[j] > array[j + 1]) {                                        │
│           // Swap jika elemen kiri lebih besar                               │
│           swap(array[j], array[j + 1]);                                      │
│        }                                                                     │
│     }                                                                        │
│  }                                                                            │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

Loop Luar (i):  Mengontrol berapa banyak iterasi yang diperlukan
Loop Dalam (j):  Melakukan perbandingan dan swap elemen berpasangan
```

## 3. Penjelasan Detail (Step-by-Step)

### 🎌 **Mengapa Bubble Sort?**

Instruktur menjelaskan dengan jujur:
> "I don't really recommend you use the algorithm we're going to use"

**Alasannya:**
❌ Bubble Sort adalah algoritma sorting yang **sangat lambat** untuk data dalam jumlah besar
❌ Banyak algoritma sorting yang jauh lebih efisien (Quick Sort, Merge Sort, dll)

**Tapi KITA tetap pakai Bubble Sort karena:**
✅ **Sangat sederhana** - mudah dipahami untuk pemula
✅ **Fokus bukan pada algoritma** - tujuan kita adalah belajar **code reuse**, bukan belajar sorting algorithm yang efisien
✅ **Cocok untuk demonstrasi** - bisa dengan mudah menunjukkan konsep interface dan class

### 📌 **Konsep 1: Perbandingan Elemen Berpasangan**

Bubble Sort bekerja dengan membandingkan **dua elemen yang bersebelahan**:

**Pertanyaan yang diajulkan:**
```
Apakah elemen di KIRI lebih besar dari elemen di KANAN?
```

**Jika YA:** Tukar posisi (swap)
**Jika TIDAK:** Biarkan apa adanya

**Contoh:**
```typescript
// Pertama, kita ambil dua elemen pertama:
[0, 10, -1, 5]
 ↑  ↑

// Pertanyaan: Apakah 0 > 10?
// Jawaban: TIDAK
// Aksi: Tidak swap, lanjut ke pasangan berikutnya
```

```typescript
// Lanjut ke pasangan berikutnya:
[0, 10, -1, 5]
     ↑   ↑

// Pertanyaan: Apakah 10 > -1?
// Jawaban: YA
// Aksi: Swap!
[-1, 10, 0, 5]
```

### 📌 **Konsep 2: Swap (Penukaran Elemen)**

Swap adalah operasi penting dalam Bubble Sort:

```typescript
// Sebelum swap:
[10, -1]
 ↑   ↑

// Proses swap:
- Ambil nilai 10 (simpan sementara)
- Pindahkan -1 ke posisi 10
- Pindahkan 10 ke posisi -1

// Sesudah swap:
[-1, 10]
 ↑   ↑
```

**Dalam pseudocode:**
```typescript
if (leftElement > rightElement) {
  // Tukar posisi
  let temp = leftElement;
  leftElement = rightElement;
  rightElement = temp;
}
```

### 📌 **Konsep 3: Satu Iterasi Penuh**

Setelah melewati **seluruh array** dari kiri ke kanan:

```
Array awal:        [0, 10, -1, 5]
Setelah iterasi 1: [-1, 0, 5, 10]
                                ↑
                           Elemen terbesar
                           sudah di posisi benar!
```

**Jaminan dari Bubble Sort:**
> "After we have completed one iteration through this entire collection of data,
> bubble sort is guaranteed to have the greatest element all the way to the right hand side."

**Mengapa?**
Karena kita membandingkan setiap pasangan secara berurutan dari kiri ke kanan, elemen terbesar akan terus "dikalahkan" dalam perbandingan dan terus bergeser ke kanan sampai tidak bisa lagi bergeser.

### 📌 **Konsep 4: Optimasi - Mengabaikan Elemen yang Sudah Tersortir**

Ini adalah bagian **SMART** dari Bubble Sort:

```
Setelah Iterasi 1:  [?,  ?,  ?,  ✅] ← Elemen terakhir sudah fix
Setelah Iterasi 2:  [?,  ?,  ✅,  ✅] ← Dua elemen terakhir sudah fix
Setelah Iterasi 3:  [?,  ✅,  ✅,  ✅] ← Tiga elemen terakhir sudah fix
```

**Kuncinya:**
- Setiap iterasi, kita TIDAK perlu mengecek elemen yang sudah di posisi benar
- Ini menghemat waktu komputasi
- Loop dalam (inner loop) semakin sedikit iterasinya setiap kali loop luar (outer loop) berjalan

**Dalam pseudocode:**
```typescript
for (let i = 0; i < array.length; i++) {
  // Perhatikan: array.length - 1 - i
  // Setiap iterasi, i bertambah, jadi loop semakin pendek
  for (let j = 0; j < array.length - 1 - i; j++) {
    // Bandingkan dan swap
  }
}
```

### 📌 **Konsep 5: Kapan Berhenti?**

Bubble Sort berhenti ketika:
1. Semua elemen sudah di posisi yang benar, ATAU
2. Kita sudah melakukan N-1 iterasi (dimana N = jumlah elemen)

**Kenapa N-1, bukan N?**
Karena jika N-1 elemen sudah di posisi benar, elemen terakhir otomatis juga di posisi yang benar!

**Contoh dengan 4 elemen:**
- Iterasi 1: Elemen ke-4 (10) di posisi benar ✅
- Iterasi 2: Elemen ke-3 (5) di posisi benar ✅
- Iterasi 3: Elemen ke-2 (0) di posisi benar ✅
- Selesai! Elemen ke-1 (-1) otomatis di posisi benar ✅

### 📌 **Langkah-Langkah Lengkap Bubble Sort**

Mari kita trace dengan array `[0, 10, -1, 5]`:

#### 📌 **ITERASI PERTAMA (i = 0)**

| Langkah (j) | Array | Pair Dibandingkan | Kondisi | Swap? | Array Setelahnya |
|-------------|-------|-------------------|---------|-------|------------------|
| 0 | `[0, 10, -1, 5]` | (0, 10) | 0 > 10? | ❌ Tidak | `[0, 10, -1, 5]` |
| 1 | `[0, 10, -1, 5]` | (10, -1) | 10 > -1? | ✅ Ya | `[0, -1, 10, 5]` |
| 2 | `[0, -1, 10, 5]` | (10, 5) | 10 > 5? | ✅ Ya | `[0, -1, 5, 10]` |

**Setelah Iterasi 1:** `[0, -1, 5, 10]` → **10 sudah di posisi benar** ✅

#### 📌 **ITERASI KEDUA (i = 1)**

| Langkah (j) | Array | Pair Dibandingkan | Kondisi | Swap? | Array Setelahnya |
|-------------|-------|-------------------|---------|-------|------------------|
| 0 | `[0, -1, 5, 10]` | (0, -1) | 0 > -1? | ✅ Ya | `[-1, 0, 5, 10]` |
| 1 | `[-1, 0, 5, 10]` | (0, 5) | 0 > 5? | ❌ Tidak | `[-1, 0, 5, 10]` |

**Setelah Iterasi 2:** `[-1, 0, 5, 10]` → **5 dan 10 sudah di posisi benar** ✅

#### 📌 **ITERASI KETIGA (i = 2)**

| Langkah (j) | Array | Pair Dibandingkan | Kondisi | Swap? | Array Setelahnya |
|-------------|-------|-------------------|---------|-------|------------------|
| 0 | `[-1, 0, 5, 10]` | (-1, 0) | -1 > 0? | ❌ Tidak | `[-1, 0, 5, 10]` |

**Setelah Iterasi 3:** `[-1, 0, 5, 10]` → **SEMUA elemen sudah di posisi benar** ✅

### 📌 **Kompleksitas Bubble Sort**

| Metrik | Nilai | Keterangan |
|--------|-------|-----------|
| **Worst Case** | O(n²) | Array terbalik sepenuhnya, harus swap semua |
| **Average Case** | O(n²) | Random array, butuh banyak swap |
| **Best Case** | O(n) | Array sudah terurut (dengan optimasi) |
| **Space** | O(1) | Hanya butuh variabel temporary untuk swap |

**Catatan:** n = jumlah elemen dalam array

## 4. Bedah Kode & Error

### 📝 **Struktur Dasar Bubble Sort (Pseudocode)**

```typescript
// Ini adalah struktur dasar Bubble Sort
function bubbleSort(array: number[]): void {
  // Loop luar: mengontrol jumlah iterasi
  for (let i = 0; i < array.length; i++) {

    // Loop dalam: membandingkan dan swap elemen berpasangan
    // -1: agar tidak out of bounds saat mengakses array[j + 1]
    // -i: agar tidak mengecek elemen yang sudah di posisi benar
    for (let j = 0; j < array.length - 1 - i; j++) {

      // Bandingkan elemen berpasangan
      if (array[j] > array[j + 1]) {

        // Swap jika elemen kiri lebih besar
        // Metode swap 1: dengan variabel temporary
        let temp = array[j];
        array[j] = array[j + 1];
        array[j + 1] = temp;

        // ATAU Metode swap 2: dengan destructuring (ES6)
        // [array[j], array[j + 1]] = [array[j + 1], array[j]];
      }
    }
  }
}
```

### 📝 **Contoh Penggunaan**

```typescript
// Array yang belum terurut
const numbers = [0, 10, -1, 5];

console.log("Sebelum sort:", numbers); // [0, 10, -1, 5]

// Panggil fungsi bubble sort
bubbleSort(numbers);

console.log("Setelah sort:", numbers); // [-1, 0, 5, 10]
```

### 📝 **Optimasi Tambahan (Early Exit)**

Bubble Sort bisa dioptimasi dengan mengecek apakah ada swap dalam satu iterasi:

```typescript
function bubbleSortOptimized(array: number[]): void {
  for (let i = 0; i < array.length; i++) {

    // Flag untuk mengecek apakah ada swap
    let swapped = false;

    for (let j = 0; j < array.length - 1 - i; j++) {
      if (array[j] > array[j + 1]) {

        // Swap
        let temp = array[j];
        array[j] = array[j + 1];
        array[j + 1] = temp;

        // Tandai bahwa ada swap
        swapped = true;
      }
    }

    // Jika tidak ada swap dalam satu iterasi penuh,
    // berarti array sudah terurut!
    if (!swapped) {
      break; // Keluar dari loop
    }
  }
}
```

**Keuntungan:**
- Jika array sudah terurut, algoritma akan berhenti setelah 1 iterasi (O(n))
- Menghemat waktu untuk array yang "hampir" terurut

### 🔴 **Error & Masalah yang Mungkin Terjadi**

| Error | Penyebab | Solusi |
|-------|----------|--------|
| `Cannot read property '1' of undefined` | Loop dalam melebihi batas array | Pastikan batas loop: `j < array.length - 1` |
| Array tidak terurut dengan benar | Logika perbandingan salah | Pastikan menggunakan `>` bukan `>=` |
| Infinite loop | Loop tidak pernah berhenti | Cek kondisi terminasi loop luar |
 | Tidak ada perubahan pada array | Lupa melakukan swap | Pastikan ada kode swap di dalam blok `if` |

### 🔴 **Kesalahan Umum dalam Implementasi**

**❌ Kesalahan 1: Lupa batas array**
```typescript
// SALAH: bisa menyebabkan out of bounds
for (let j = 0; j < array.length; j++) {
  if (array[j] > array[j + 1]) { // Error saat j = elemen terakhir!
    // swap
  }
}

// BENAR: batasi loop agar tidak out of bounds
for (let j = 0; j < array.length - 1; j++) {
  if (array[j] > array[j + 1]) {
    // swap
  }
}
```

**❌ Kesalahan 2: Tidak mengoptimasi loop**
```typescript
// TIDAK EFISIEN: selalu mengecek sampai akhir
for (let i = 0; i < array.length; i++) {
  for (let j = 0; j < array.length - 1; j++) { // -i tidak ada
    // swap
  }
}

// LEBIH EFISIEN: mengabaikan elemen yang sudah terurut
for (let i = 0; i < array.length; i++) {
  for (let j = 0; j < array.length - 1 - i; j++) { // ada -i
    // swap
  }
}
```

**❌ Kesalahan 3: Salah logika perbandingan**
```typescript
// SALAH: menggunakan >= menyebabkan swap yang tidak perlu
if (array[j] >= array[j + 1]) {
  // swap
}

// BENAR: menggunakan > agar tidak swap jika elemen sama
if (array[j] > array[j + 1]) {
  // swap
}
```

### 💡 **Tips Memahami Bubble Sort**

1. **Visualisasikan dengan kartu**
   - Ambil beberapa kartu remi
   - Susun secara acak di meja
   - Lakukan Bubble Sort secara manual
   - Ini akan membantu pemahaman intuitif

2. **Gunakan debugger**
   - Set breakpoint di setiap iterasi
   - Lihat bagaimana array berubah
   - Perhatikan posisi elemen setelah swap

3. **Trace dengan array kecil**
   - Mulai dengan array 3-4 elemen
   - Tulis setiap langkah di kertas
   - Pahami pola pergerakan elemen

4. **Ingat tujuan proyek kita**
   - Bukan untuk membuat sorting algorithm yang cepat
   - Tapi untuk belajar bagaimana membuat kode yang REUSABLE
   - Bubble Sort hanyalah sarana, bukan tujuan

---

**📌 Status:** Kita sekarang memahami cara kerja Bubble Sort! Di video berikutnya, kita akan mulai mengimplementasikannya dalam TypeScript untuk array of numbers.

**🎯 Konsep Kunci yang Dipelajari:**
- **Bubble Sort** → Algoritma sorting sederhana dengan membandingkan elemen berpasangan
- **Swap** → Menukar posisi dua elemen
- **Nested Loop** → Loop luar untuk iterasi, loop dalam untuk perbandingan
- **Optimasi** → Mengabaikan elemen yang sudah di posisi benar

**🚀 Siap untuk implementasi kode di video berikutnya!** Kita akan menulis Bubble Sort yang bekerja untuk array of numbers terlebih dahulu.
