# Pengenalan Abstract Class - Solusi untuk Masalah Inheritance

## 1. Inti Pembahasan (TL;DR)

TypeScript menganalisis kode secara terpisah (isolasi) dan tidak mengerti bahwa kita tidak akan pernah membuat instance langsung dari class `Sorter`. TypeScript hanya melihat `sort` method memanggil `swap`, `compare`, dan `length` yang tidak ada di class `Sorter`, sehingga muncul error. Solusinya adalah mengubah `Sorter` menjadi **Abstract Class** - sebuah class yang tidak bisa diinstansiasi langsung tapi hanya bisa di-extend oleh child class.

## 2. Visualisasi Konsep (Expectation vs Reality)

### Tabel: TypeScript Analysis vs Realita Program

| Aspek | TypeScript Expectation (Harapan TypeScript) | Reality (Realita) |
|-------|---------------------------------------------|-------------------|
| **Penggunaan Sorter** | TypeScript berpikir kita akan membuat `new Sorter()` langsung | Kita tidak akan pernah membuat instance langsung dari Sorter |
| **Method Availability** | TypeScript melihat `swap`, `compare`, `length` tidak ada → ERROR | Method ini akan ada di child class (NumbersCollection, CharactersCollection) |
| **Analisis** | TypeScript menganalisis Sorter secara terpisah (isolasi) | Kita hanya akan men-copy paste method `sort` ke child class |

### Diagram: Masalah Saat Ini

```
┌─────────────────────────────────────────────────────────────┐
│                    TYPESCRIPT ANALYSIS                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Class Sorter (dianalisis sendiri)                         │
│   ┌─────────────────────────────────────┐                  │
│   │  sort(): void {                      │                  │
│   │    // Menggunakan:                   │                  │
│   │    this.swap()   ❌ Tidak ada!       │                  │
│   │    this.compare() ❌ Tidak ada!       │                  │
│   │    this.length   ❌ Tidak ada!       │                  │
│   │  }                                   │                  │
│   └─────────────────────────────────────┘                  │
│                  ↓                                          │
│         ERROR: Property tidak exists                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                   REALITA PROGRAM                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Class NumbersCollection extends Sorter                    │
│   ┌─────────────────────────────────────┐                  │
│   │  swap() ✅       compare() ✅         │ ← Method ini ada!│
│   │  length: number ✅                    │                  │
│   │                                     │                  │
│   │  sort() [di-copy dari Sorter]       │                  │
│   │    // Bisa mengakses semua method   │                  │
│   │    // karena ada di class ini       │                  │
│   └─────────────────────────────────────┘                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Tabel: Abstract Class vs Normal Class

| Fitur | Normal Class | Abstract Class |
|-------|--------------|----------------|
| **Bisa diinstansiasi** | ✅ `new Sorter()` | ❌ Tidak boleh `new Sorter()` |
| **Bisa di-extend** | ✅ Bisa | ✅ Hanya untuk ini |
| **Implementasi method** | Semua method harus punya implementasi | Bisa ada method tanpa implementasi (stub) |
| **Tujuan** | Untuk membuat objek langsung | Untuk menjadi template parent class |

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Masalah TypeScript - Expectation vs Reality

**Apa yang TypeScript pikirkan:**
TypeScript menganalisis setiap class secara terpisah (isolasi). Saat TypeScript melihat class `Sorter`:

1. TypeScript melihat method `sort` ada di dalam `Sorter`
2. Di dalam method `sort`, ada referensi ke `swap`, `compare`, dan `length`
3. TypeScript memeriksa: Apakah method/property ini ada di class `Sorter`?
4. **Tidak ada!** → TypeScript memberikan error

**Realita yang kita tahu:**
- Kita tidak akan pernah membuat `new Sorter()` secara langsung
- Kita hanya akan `extends Sorter` di class lain seperti `NumbersCollection`
- Saat di-extend, method `sort` akan di-copy paste ke child class
- Di child class, `swap`, `compare`, dan `length` sudah ada
- Jadi tidak ada error di realita

**Masalahnya:** TypeScript tidak mengerti realita ini. TypeScript hanya menganalisis berdasarkan apa yang ada di kode, bukan bagaimana kita menggunakan kode tersebut.

### Konsep B: Apa itu Abstract Class?

**Definisi dari transkrip:**
> "Abstract class cannot be used to create an object directly"
> "Abstract classes can be only used as a parent class"

**Karakteristik Abstract Class:**

1. **Tidak Bisa Membuat Instance Langsung**
   ```typescript
   // TIDAK BOLEH dilakukan pada abstract class:
   const sorter = new Sorter(); // ❌ Error!
   ```

2. **Hanya Bisa Digunakan sebagai Parent Class**
   - Abstract class dibuat khusus untuk di-extend oleh child class
   - Child class akan mewarisi (copy-paste) method dari abstract class

3. **Bisa Punya Method dengan Implementasi Nyata**
   ```typescript
   abstract class Sorter {
     // Ini adalah implementasi nyata (ada body)
     sort(): void {
       // Kode sorting yang lengkap
       // Menggunakan swap, compare, length
     }
   }
   ```

4. **Bisa Punya Method Tanpa Implementasi (Stub)**
   ```typescript
   abstract class Sorter {
     // Hanya deklarasi (signature) saja
     abstract compare(leftIndex: number, rightIndex: number): boolean;
     abstract swap(leftIndex: number, rightIndex: number): void;
     abstract length: number;
   }
   ```

### Konsep C: Bagaimana Abstract Class Menyelesaikan Masalah

**Langkah-langkah solusi:**

1. **Ubah Sorter menjadi Abstract Class**
   - Tambahkan keyword `abstract` sebelum class
   - `sort` method tetap punya implementasi nyata

2. **Buat Stub untuk Method yang Belum Ada**
   - Tulis signature (nama method + parameter + return type)
   - Jangan beri implementasi (body)
   - Ini memberi tahu TypeScript: "Method ini akan ada di child class"

3. **TypeScript Bisa Menganalisis dengan Aman**
   - TypeScript tahu bahwa `swap`, `compare`, `length` akan ada
   - TypeScript bisa memvalidasi method `sort` tanpa error

4. **Child Class Harus Implementasi Semua Abstract Method**
   - `NumbersCollection` harus implementasi `swap`, `compare`, `length`
   - `CharactersCollection` harus implementasi `swap`, `compare`, `length`
   - Setiap child class punya implementasi yang berbeda sesuai kebutuhan

### Konsep D: Alur Kerja Abstract Class

```
1. BUAT ABSTRACT CLASS
   ┌─────────────────────────────────────────┐
   │ abstract class Sorter {                 │
   │   sort(): void { /* implementasi */ }   │
   │                                         │
   │   abstract compare(): boolean;          │
   │   abstract swap(): void;                │
   │   abstract length: number;              │
   │ }                                       │
   └─────────────────────────────────────────┘

2. TYPESCRIPT MENGANALISIS
   TypeScript melihat:
   ✅ sort() punya implementasi
   ✅ compare, swap, length ada deklarasi
   ✅ Tidak ada error!

3. CHILD CLASS MENG-EXTEND
   ┌─────────────────────────────────────────┐
   │ class NumbersCollection extends Sorter  │
   │ {                                        │
   │   // WAJIB implementasi abstract method  │
   │   compare(): boolean { /* kode unik */ } │
   │   swap(): void { /* kode unik */ }       │
   │   length: number;                        │
   │                                          │
   │   // sort() otomatis tersedia            │
   │ }                                        │
   └─────────────────────────────────────────┘
```

## 4. Bedah Kode & Error

### Error yang Muncul Saat Ini (Sebelum Abstract Class)

```typescript
class Sorter {
  sort(): void {
    const { length } = this; // ❌ Error: Property 'length' does not exist on type 'Sorter'
    
    for (let i = 0; i < length; i++) {
      for (let j = 0; j < length - i - 1; j++) {
        if (this.compare(j, j + 1)) { // ❌ Error: Property 'compare' does not exist
          this.swap(j, j + 1); // ❌ Error: Property 'swap' does not exist
        }
      }
    }
  }
}
```

**Kenapa error muncul:**
- TypeScript menganalisis class `Sorter` sendiri
- TypeScript tidak menemukan `length`, `compare`, `swap` di dalam `Sorter`
- TypeScript tidak mengerti bahwa method ini akan ada di child class

### Solusi dengan Abstract Class (Akan Diimplementasikan di Video Berikutnya)

```typescript
// Abstract class - Tidak bisa diinstansiasi langsung
abstract class Sorter {
  // Implementasi nyata dari sort
  sort(): void {
    const { length } = this; // ✅ Tidak error - TypeScript tahu length akan ada di child
    
    for (let i = 0; i < length; i++) {
      for (let j = 0; j < length - i - 1; j++) {
        if (this.compare(j, j + 1)) { // ✅ Tidak error
          this.swap(j, j + 1); // ✅ Tidak error
        }
      }
    }
  }
  
  // Abstract methods - hanya signature, tanpa implementasi
  // Child class WAJIB mengimplementasi ini
  abstract compare(leftIndex: number, rightIndex: number): boolean;
  abstract swap(leftIndex: number, rightIndex: number): void;
  abstract length: number;
}

// Child class - WAJIB implementasi semua abstract method
class NumbersCollection extends Sorter {
  constructor(public data: number[]) {
    super();
  }
  
  // Implementasi wajib dari abstract method
  get length(): number {
    return this.data.length;
  }
  
  compare(leftIndex: number, rightIndex: number): boolean {
    return this.data[leftIndex] > this.data[rightIndex];
  }
  
  swap(leftIndex: number, rightIndex: number): void {
    const temp = this.data[leftIndex];
    this.data[leftIndex] = this.data[rightIndex];
    this.data[rightIndex] = temp;
  }
  
  // sort() otomatis tersedia dari parent class
}

// Contoh penggunaan
const collection = new NumbersCollection([10, 3, -5, 0]);
collection.sort(); // ✅ Bisa menggunakan method sort dari Sorter
```

### Perbandingan: Sebelum vs Sesudah Abstract Class

| Aspek | Sebelum Abstract Class | Sesudah Abstract Class |
|-------|----------------------|----------------------|
| **Error di Sorter** | ❌ Banyak error | ✅ Tidak ada error |
| **Instansiasi Sorter** | ⚠️ Bisa tapi tidak seharusnya | ❌ Tidak bisa (diblokir) |
| **Kejelasan desain** | ⚠️ Tidak jelas bahwa Sorter untuk parent | ✅ Jelas dengan keyword `abstract` |
| **Child class** | ⚠️ Bisa lupa implementasi method | ❌ Wajib implementasi atau error |

### Poin Penting dari Transkrip

1. **"TypeScript is expecting the worst case scenario"**
   - TypeScript berpikir kita mungkin akan membuat `new Sorter()` langsung
   - Padahal kita tidak akan pernah melakukannya

2. **"We are never going to create an instance of Sorter directly"**
   - Ini sebabnya abstract class adalah solusi sempurna
   - Kita hanya ingin meminjam method `sort` dari Sorter

3. **"Child classes have to promise to implement those methods"**
   - Setiap child class yang meng-extend abstract class
   - Harus mengimplementasi semua abstract method
   - Atau akan mendapatkan error dari TypeScript

4. **"Characters collection is going to have one implementation of length, compare and swap and on numbers collection, we need to have a different implementation"**
   - Setiap child class punya implementasi yang berbeda
   - Abstract class memaksa child class untuk mengimplementasi
   - Tapi memberikan kebebasan bagaimana cara implementasinya

### Rangkuman Alur Pemecahan Masalah

```
MASALAH:
TypeScript menganalisis Sorter secara isolasi
Method sort memanggil swap, compare, length yang tidak ada
→ ERROR di mana-mana

SOLUSI:
Ubah Sorter menjadi abstract class
→ TypeScript paham Sorter tidak akan diinstansiasi langsung
Buat abstract method untuk swap, compare, length
→ TypeScript tahu method ini akan ada di child class
Child class wajib implementasi abstract method
→ Setiap child class punya implementasi unik
HASIL:
✅ Tidak ada error
✅ Desain kode lebih jelas
✅ Child class terpaksa implementasi method yang dibutuhkan
```
