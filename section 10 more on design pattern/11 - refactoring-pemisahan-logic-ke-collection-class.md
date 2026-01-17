# Refactoring: Pemisahan Logic ke Collection Class

## 1. Inti Pembahasan (TL;DR)

Pendekatan sebelumnya menggunakan Union Types dan Type Guards sudah berfungsi, tapi bukan solusi terbaik. Kita sekarang akan melakukan **refactoring intermediate** untuk memisahkan logic yang spesifik (comparison dan swapping) dari algoritma sorting yang generik. Ini adalah langkah menuju solusi berbasis Interface yang lebih fleksibel.

## 2. Visualisasi Konsep (Refactoring Strategy)

### Struktur Lama vs Struktur Baru

| Aspek | Pendekatan Lama (Union Types) | Pendekatan Baru (Collection Class) |
|-------|------------------------------|-----------------------------------|
| **Sorter Class** | Mengandung logic spesifik array & string | Hanya mengandung algoritma generik |
| **Data Reference** | Langsung reference ke number[] atau string | Reference ke NumbersCollection |
| **Comparison Logic** | Di dalam Sorter dengan type guards | Diekstrak ke NumbersCollection |
| **Swapping Logic** | Di dalam Sorter dengan type guards | Diekstrak ke NumbersCollection |
| **Reuseability** | Sulit ditambah tipe data baru | Mudah ditambah tipe data baru |

### Diagram Arsitektur Baru

```
┌─────────────────────────────────────────────────────────────────┐
│                         SORTER CLASS                            │
│  (100% Generic - Tidak peduli jenis data yang di-sort)          │
│                                                                 │
│  - sort(): void                                                 │
│    - length: number               ← Generic, sama untuk semua   │
│    - for loops (nested)           ← Generic, sama untuk semua   │
│    - collection.compare()         ← Delegate ke Collection      │
│    - collection.swap()            ← Delegate ke Collection      │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              │ has reference to
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    NUMBERS COLLECTION                           │
│  (Khusus untuk Array of Numbers)                                │
│                                                                 │
│  - data: number[]             ← Array numbers yang di-sort     │
│  - compare(leftIndex, rightIndex): boolean  ← Logic khusus     │
│  - swap(leftIndex, rightIndex): void       ← Logic khusus     │
└─────────────────────────────────────────────────────────────────┘
```

### Dua Operasi Kunci yang Harus Di-custom

```
┌──────────────────────────────────────────────────────────────┐
│  OPERASI 1: COMPARISON                                        │
│  ──────────────────────────────────────────────────────────  │
│  Array Numbers:   if (leftIndex > rightIndex)                │
│  String:          if (leftIndex > rightIndex)                │
│  Lainnya:         ??? (tergantung tipe data)                 │
│                                                               │
│  OPERASI 2: SWAPPING                                          │
│  ──────────────────────────────────────────────────────────  │
│  Array Numbers:   [arr[0], arr[1]] = [arr[1], arr[0]]        │
│  String:          string manipulation (lebih kompleks)       │
│  Lainnya:         ??? (tergantung tipe data)                 │
└──────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Langkah Persiapan: Mengekstrak Sorter Class

**Konsep:** Kita akan memisahkan Sorter class ke file terpisah untuk membuat code lebih terorganisir.

**Alur Refactoring:**

1. **Buat file baru** `Sorter.ts` di dalam directory `src`
2. **Pindahkan Sorter class** dari `index-notes.ts` ke `Sorter.ts`
3. **Hapus type annotation** pada `collection` property
4. **Hapus type guards** yang ada di dalam sort() method
5. **Siapkan untuk delegasi** ke collection class nanti

### Mengapa Ini Langkah Intermediate?

Instruktur sengaja tidak langsung loncat ke Interface. Langkah ini penting untuk:

- **Memahami strategi:** Kita harus paham dulu bagian mana yang generik dan bagian mana yang spesifik
- **Mengidentifikasi operasi kunci:** Comparison dan Swapping adalah dua operasi yang akan berubah tergantung tipe data
- **Melihat pola:** Setelah paham pola ini, implementasi Interface akan lebih masuk akal

### Perubahan pada Sorter Class

**Yang Dihapus:**
- Type annotation `number[] | string` pada collection
- Type guards `if (this.collection instanceof Array)`
- Logic spesifik untuk array dan string
- Comment yang menjelaskan perbedaan array vs string

**Yang Dipertahankan:**
- For loops (ini logic generik yang sama untuk semua tipe)
- Property `length` (ini juga generik)
- Structure algoritma bubble sort

**Yang Akan Ditambahkan (Nanti):**
- Delegation ke `collection.compare()` untuk comparison
- Delegation ke `collection.swap()` untuk swapping

## 4. Bedah Kode & Error

### Kode Lama (di index-notes.ts)

```typescript
class Sorter {
  constructor(public collection: number[] | string) {}

  sort(): void {
    const { length } = this.collection;

    for (let i = 0; i < length; i++) {
      for (let j = 0; j < length - i - 1; j++) {
        // TYPE GUARD untuk Array
        if (this.collection instanceof Array) {
          if (this.collection[j] > this.collection[j + 1]) {
            const temp = this.collection[j];
            this.collection[j] = this.collection[j + 1];
            this.collection[j + 1] = temp;
          }
        }

        // TYPE GUARD untuk String
        if (typeof this.collection === 'string') {
          // String logic...
        }
      }
    }
  }
}
```

**Masalah:**
- Logic spesifik tercampur dengan algoritma generik
- Sulit untuk menambah tipe data baru (misalnya `LinkedList`)
- Type guards membuat kode panjang dan kompleks
- Melanggar prinsip **Separation of Concerns**

### Kode Baru (di Sorter.ts - Tahap 1)

```typescript
export class Sorter {
  constructor(public collection: any /* TODO: Fix type later */) {}

  sort(): void {
    const { length } = this.collection;

    for (let i = 0; i < length; i++) {
      for (let j = 0; j < length - i - 1; j++) {
        // Logic spesifik akan di-delegate ke collection
        // Masih kosong untuk saat ini
      }
    }
  }
}
```

**Penjelasan Perubahan:**

1. **Export keyword ditambahkan:**
   ```typescript
   export class Sorter { ... }
   ```
   Supaya class bisa di-import di file lain.

2. **Type annotation diubah ke `any` sementara:**
   ```typescript
   public collection: any /* TODO: Fix type later */
   ```
   Instruktur menggunakan `any` sebagai placeholder. Ini bukan praktik baik, tapi hanya sementara sampai kita membuat NumbersCollection.

3. **Type guards dihapus:**
   - Tidak ada lagi `if (this.collection instanceof Array)`
   - Tidak ada lagi `if (typeof this.collection === 'string')`
   - Logic akan dipindahkan ke NumbersCollection nanti

4. **For loops tetap sama:**
   ```typescript
   for (let i = 0; i < length; i++) {
     for (let j = 0; j < length - i - 1; j++) {
       // ...
     }
   }
   ```
   Ini adalah bagian generik yang tidak berubah tergantung tipe data.

### Struktur File Baru

```
src/
├── Sorter.ts          ← Sorter class (generik)
├── NumbersCollection.ts  ← Akan dibuat di video berikutnya
└── index-notes.ts     ← Main file untuk testing
```

### Catatan Penting

**Video ini berhenti di tengah proses:**
- Sorter class sudah dipindah ke file terpisah
- Type guards sudah dihapus
- TAPI NumbersCollection BELUM dibuat
- Logic comparison dan swap BELUM diekstrak

**Apa yang akan terjadi di video berikutnya:**
- Pembuatan `NumbersCollection` class
- Implementasi `compare()` method
- Implementasi `swap()` method
- Menghubungkan Sorter dengan NumbersCollection

### Checklist Refactoring yang Selesai

✅ Sorter class diekstrak ke file terpisah (`Sorter.ts`)
✅ Export keyword ditambahkan
✅ Type annotation diubah ke placeholder (any)
✅ Type guards dihapus dari sort() method
✅ For loops (logic generik) dipertahankan
⏳ NumbersCollection class → (Video berikutnya)
⏳ compare() dan swap() methods → (Video berikutnya)
⏳ Interface implementation → (Video setelahnya)

---

**Status Akhir:** Kita sekarang memiliki Sorter class yang bersih dan siap untuk dihubungkan dengan NumbersCollection. Langkah berikutnya adalah membuat NumbersCollection yang akan menampung semua logic spesifik untuk array of numbers.
