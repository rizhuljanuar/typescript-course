# Pengenalan Proyek Sorting Data dengan Interface & Class

## 1. Inti Pembahasan (TL;DR)

Kita akan memulai proyek besar selanjutnya: **membuat satu algoritma sorting (pengurutan) yang bisa digunakan untuk berbagai tipe data struktur yang berbeda**. Tujuannya adalah menulis kode sorting SATU kali saja, lalu menggunakannya kembali (reuse) untuk array angka, string karakter, dan linked list. Ini adalah contoh nyata bagaimana **Interface** dan **Class** bekerja sama di TypeScript untuk menghindari pengulangan kode (DRY - Don't Repeat Yourself).

## 2. Visualisasi Konsep (Struktur Data yang Akan Di-sort)

Berikut adalah tiga jenis struktur data yang akan kita urutkan dalam proyek ini:

### 📊 Struktur Data yang Akan Di-urutkan

```
┌─────────────────────────────────────────────────────────────────────┐
│                      1. ARRAY OF NUMBERS                            │
├─────────────────────────────────────────────────────────────────────┤
│  [3, 1, 4, 1, 5]    →    [1, 1, 3, 4, 5]                           │
│     Unsorted               Sorted (Kecil → Besar)                   │
└──────── alphabetical────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                      2. STRING OF CHARACTERS                        │
├─────────────────────────────────────────────────────────────────────┤
│  "aBoJP"             →    "aBoJP" (lowercase order)                 │
│                     →    "aBJop" (urutan karakter: a, B, J, o, P)   │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                      3. LINKED LIST                                 │
├─────────────────────────────────────────────────────────────────────┤
│  [5] → [2] → [8]     →    [2] → [5] → [8]                          │
│     Unsorted               Sorted (Kecil → Besar)                   │
│  (Node structure)         (Node structure)                          │
└─────────────────────────────────────────────────────────────────────┘
```

### 🎯 Tantangan Utama

| Masalah di JavaScript | Solusi di TypeScript |
|----------------------|----------------------|
| ❌ Harus menulis ulang algoritma sorting untuk setiap tipe data | ✅ Menulis SATU algoritma yang bisa menangani SEMUA tipe data |
| ❌ Kode menjadi duplikat dan sulit di-maintain | ✅ Menggunakan Interface untuk mendefinisikan "kontrak" yang harus dipenuhi |
| ❌ Sulit memastikan konsistensi sorting | ✅ Class-class yang berbeda bisa menggunakan logika sorting yang sama |

## 3. Penjelasan Detail (Step-by-Step)

### 🎌 Apa itu Proyek Ini?

Instruktur memperkenalkan proyek baru yang fokus pada **pengurutan data (sorting)** dengan pendekatan yang sangat menarik:

### 📌 **Konsep 1: Berbagai Struktur Data**

Dalam proyek ini, kita akan bekerja dengan tiga jenis struktur data:

1. **Array of Numbers (Array Angka)**
   - Contoh: `[3, 1, 4, 1, 5]`
   - Tujuan: Di-urutkan dari terkecil ke terbesar → `[1, 1, 3, 4, 5]`
   
2. **String of Characters (String Karakter)**
   - Contoh: `"aBoJP"` atau `"Bajop"` 
   - Tujuan: Di-urutkan berdasarkan urutan karakter
   - Aturan: Karakter lowercase (a) di depan, kemudian uppercase (B, J, P), dan seterusnya
   
3. **Linked List (Senarai Berantai)**
   - Ini adalah struktur data di mana setiap "node" (simpul) berisi:
     - Sebuah nilai (angka)
     - Referensi ke node berikutnya
   - Contoh visual: `[5] → [2] → [8]`
   - Tujuan: Di-urutkan dari terkecil ke terbesar → `[2] → [5] → [8]`

> **💡 Catatan untuk Pemula:** Jika Anda belum pernah belajar tentang Linked List sebelumnya, jangan khawatir! Instruktur akan menjelaskan bagaimana linked list bekerja secara rinci nanti.

### 📌 **Konsep 2: Satu Algoritma untuk Semua**

Masalah yang sering terjadi saat menulis algoritma sorting:
- 🔴 **Pendekatan Tradisional:** Menulis ulang algoritma sorting untuk setiap tipe data yang berbeda
- 🔴 **Masalahnya:** Kode menjadi duplikat, membosankan, dan rawan error

Solusi yang akan kita terapkan:
- 🟢 **Pendekatan TypeScript:** Menulis SATU algoritma sorting saja
- 🟢 **Keuntungan:** Algoritma yang sama bisa digunakan ulang untuk array angka, string, DAN linked list

### 📌 **Konsep 3: Interface + Class = Reusable Code**

Instruktur menekankan bahwa **tujuan utama** proyek ini bukan sekadar mempelajari sorting algorithm, melainni:

✅ **Memberikan contoh kuat** bagaimana **Interface** dan **Class** bisa bekerja sama di TypeScript

Cara kerjanya:
1. **Interface** akan mendefinisikan "kontrak" atau "syarat" yang harus dipenuhi oleh suatu data structure agar bisa di-sort
2. **Class-class** yang berbeda (ArraySorter, StringSorter, LinkedListSorter) akan mengimplementasikan interface tersebut
3. Algoritma sorting hanya perlu ditulis SATU kali, dan akan bekerja untuk semua class yang mengimplement interface

### 📌 **Konsep 4: Code Reuse (Penggunaan Ulang Kode)**

Prinsip yang diterapkan:
> "Write once, use everywhere"

Ini sesuai dengan prinsip **DRY (Don't Repeat Yourself)** dalam pemrograman:
- ❌ Jangan: Copy-paste logika yang sama untuk setiap tipe data
- ✅ Jangan: Tulis logika satu kali, lalu gunakan berulang kali

## 4. Bedah Kode & Error

### 📝 Catatan Penting dari Transkrip

Pada video ini, instruktur **belum menuliskan kode apapun**. Video ini hanya berfungsi sebagai:

1. **Pengantar (Introduction)** - Menjelaskan apa yang akan kita kerjakan
2. **Diagram Konseptual** - Menunjukkan struktur data yang akan diurutkan
3. **Setting Expectations** - Menjelaskan tujuan pembelajaran

### 🔍 Apa yang Akan Kita Pelajari di Video Berikutnya?

Instruktur memberikan "cliffhanger" dengan mengatakan:
> "So let's take a quick pause right here. We're going to get started in the next video, so I'll see you in just a minute."

Artinya, di video berikutnya kita akan:
- ✅ Mulai menulis kode TypeScript
- ✅ Membuat interface untuk sortable data
- ✅ Implementasikan class-class yang diperlukan
- ✅ Menulis algoritma sorting yang reusable

### 🎯 Persiapan Mental untuk Proyek Ini

Sebelum melangkah ke video berikutnya, pastikan Anda paham konsep-konsep ini:

| Konsep | Status |
|--------|--------|
| Array & Array Methods | Sudah dipelajari di Section 5 |
| Interface | Sudah dipelajari di Section 7 |
| Class | Sudah dipelajari di Section 8 |
| Design Patterns | Sudah dipelajari di Section 9 |
| Linked List | **Baru akan dipelajari** (jangan khawatir!) |

### 💡 Tips Belajar

1. **Jangan terintimidasi** oleh Linked List - instruktur akan jelaskan dengan detail
2. **Fokus pada konsep Interface + Class** - ini adalah inti pelajaran
3. **Siapkan diri** untuk melihat bagaimana Type System membuat kode lebih aman dan reusable

---

**📌 Status:** Ini adalah video pengantar. Kode implementasi akan dimulai di video berikutnya. Siap untuk melangkah ke video selanjutnya?
