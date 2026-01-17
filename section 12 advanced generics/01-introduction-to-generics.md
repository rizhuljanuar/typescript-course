# Pengenalan Generics - Menghindari Pengulangan Kode

## 1. Inti Pembahasan (TL;DR)

Transkrip ini menjelaskan **masalah pengulangan kode** ketika kita ingin membuat kelas yang serupa tapi dengan tipe data berbeda (array of numbers vs array of strings). **Generics** adalah solusi untuk membuat satu kelas yang bisa bekerja dengan **semua tipe data** tanpa harus menulis ulang kelas tersebut untuk setiap tipe. Masalah utama di JavaScript/TypeScript yang diselesaikan: Kita tidak ingin copy-paste kode hanya karena beda tipe data.

---

## 2. Visualisasi Konsep (Type System)

### Tabel: Masalah Pengulangan Kelas

| **Kelas ArrayOfNumbers** | **Kelas ArrayOfStrings** | **Kelas ArrayOfAnything (Generics)** |
|--------------------------|--------------------------|--------------------------------------|
| `collection: number[]` | `collection: string[]` | `collection: T[]` |
| `get(index): number` | `get(index): string` | `get(index): T` |
| Hanya bisa untuk angka | Hanya bisa untuk string | Bisa untuk SEMUA tipe! |

### Visualisasi Struktur Generics

```
┌─────────────────────────────────────────────────────────────┐
│  class ArrayOfAnything<T>                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  T = "Placeholder" untuk tipe data apapun           │   │
│  │                                                     │   │
│  │  Saat dipanggil:                                   │   │
│  │  new ArrayOfAnything<string>() → T menjadi string  │   │
│  │  new ArrayOfAnything<number>() → T menjadi number  │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### Perbandingan Kode: Sebelum vs Sesudah Generics

```typescript
// ❌ SEBELUM GENERICS (Kode berulang)
class ArrayOfNumbers {
  constructor(public collection: number[]) {}
  get(index: number): number {
    return this.collection[index];
  }
}

class ArrayOfStrings {
  constructor(public collection: string[]) {}
  get(index: number): string {
    return this.collection[index];
  }
}

// ✅ SESUDAH GENERICS (Satu kelas untuk semua tipe)
class ArrayOfAnything<T> {
  constructor(public collection: T[]) {}
  get(index: number): T {
    return this.collection[index];
  }
}
```

---

## 3. Penjelasan Detail (Step-by-Step)

### **Konsep A: Masalah Pengulangan Kelas**

Instruktur mulai dengan menunjukkan masalah klasik dalam TypeScript:

1. **Membuat kelas untuk array angka** (`ArrayOfNumbers`)
   - Punya properti `collection` yang bertipe `number[]`
   - Punya method `get(index: number)` yang mengembalikan `number`

2. **Membuat kelas untuk array string** (`ArrayOfStrings`)
   - Punya properti `collection` yang bertipe `string[]`
   - Punya method `get(index: number)` yang mengembalikan `string`

**Masalahnya:** Dua kelas ini hampir identical! Satu-satunya perbedaan adalah tipe datanya (`number` vs `string`). Ini bukan cara yang efisien menulis kode.

---

### **Konsep B: Mengenal Generics**

Instruktur menjelaskan cara menggabungkan kedua kelas di atas menjadi satu kelas generik:

1. **Definisi Kelas Generik:**
   ```typescript
   class ArrayOfAnything<T> { ... }
   ```
   - `<T>` adalah "type argument" atau placeholder untuk tipe data
   - Huruf `T` tidak ada arti khusus, bisa diganti `Type`, `DataType`, apapun
   - Secara konvensi, programmer TypeScript menggunakan `T`

2. **Mengganti Tipe Spesifik dengan Placeholder `T`:**
   - `collection: number[]` → `collection: T[]`
   - `get(index): number` → `get(index): T`
   - `index` tetap `number` karena indeks array SELALUS angka

3. **Menggunakan Kelas Generik:**
   ```typescript
   const stringArray = new ArrayOfAnything<string>(['a', 'b', 'c']);
   const numberArray = new ArrayOfAnything<number>([1, 2, 3]);
   ```
   - Di dalam kurung siku `<>` kita tentukan tipe apa yang ingin kita gunakan
   - TypeScript akan mengganti semua `T` dengan tipe yang kita tentukan

---

### **Konsep C: Analogi `T` sebagai "Argument"**

Instruktur memberikan analogi penting:

> "Treat T just like an argument"

- Ketika kita memanggil fungsi, kita memberikan argument
- Ketika kita menggunakan kelas generik, kita memberikan "type argument"
- `T` hanyalah variabel yang menampung tipe data yang kita berikan

---

## 4. Bedah Kode & Error

### Kode Lengkap dari Transkrip:

```typescript
// KELAS 1: Array of Numbers (Hanya untuk angka)
class ArrayOfNumbers {
  constructor(public collection: number[]) {}
  
  get(index: number): number {
    return this.collection[index];
  }
}

// KELAS 2: Array of Strings (Hanya untuk string)
class ArrayOfStrings {
  constructor(public collection: string[]) {}
  
  get(index: number): string {
    return this.collection[index];
  }
}

// KELAS 3: Array of Anything (Generics - Untuk semua tipe!)
class ArrayOfAnything<T> {
  constructor(public collection: T[]) {}
  
  get(index: number): T {
    return this.collection[index];
  }
}

// CONTOH PENGGUNAAN:
const strings = new ArrayOfAnything<string>(['a', 'b', 'c']);
const firstString = strings.get(0); // Bertipe 'string'

const numbers = new ArrayOfAnything<number>([1, 2, 3]);
const firstNumber = numbers.get(0); // Bertipe 'number'
```

### Penjelasan Error yang Mungkin Muncul:

**Tidak ada error yang ditampilkan dalam transkrip ini**, karena instruktur fokus pada konsep dasar generics. Namun, error mungkin muncul jika:

1. **Lupa memberikan type argument:**
   ```typescript
   const arr = new ArrayOfAnything(['a', 'b']); // TypeScript bisa infer (menebak)
   const arr2 = new ArrayOfAnything(); // ERROR jika tidak bisa infer
   ```

2. **Memberikan tipe yang salah:**
   ```typescript
   const wrong = new ArrayOfAnything<string>([1, 2, 3]); 
   // ERROR: number[] tidak bisa diberikan ke string[]
   ```

---

## Catatan Penting dari Transkrip:

- ✅ **Tujuan Generics:** Mengurangi pengulangan kode (DRY - Don't Repeat Yourself)
- ✅ **Konvensi Penamaan:** Gunakan `T` untuk generic type parameter
- ✅ **Flexibility:** Satu kelas bisa digunakan untuk `number`, `string`, atau tipe apapun
- ✅ **Type Safety:** TypeScript tetap memeriksa tipe data meskipun menggunakan generics
- ⏸️ **Transkrip Berhenti Di Sini:** Instruktur mengatakan akan melanjutkan di video berikutnya dengan "corner cases" seputar generics

---

**Materi Selanjutnya:** Instruktur menyebutkan akan membahas "corner cases" atau kasus-kasus khusus dalam generics di video berikutnya.
