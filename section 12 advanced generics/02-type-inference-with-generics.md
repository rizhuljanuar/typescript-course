# Type Inference dengan Generics - TypeScript Lebih Pintar dari Kita Kira!

## 1. Inti Pembahasan (TL;DR)

Video ini menjelaskan **Type Inference** pada Generics - kemampuan TypeScript untuk **menebak tipe data secara otomatis** tanpa harus kita tuliskan secara eksplisit. Masalah yang diselesaikan: Kita tidak perlu selalu menulis `<string>`, `<number>`, dll karena TypeScript bisa melihat argumen yang kita berikan dan menebak tipe `T` dengan sendirinya. Contoh nyata: **Axios** yang sudah kita pakai sejak awal kursus sebenarnya menggunakan generics!

---

## 2. Visualisasi Konsep (Type System)

### Tabel: Explicit vs Inferred Generic Types

| **Penulisan Explicit (Manual)** | **Penulisan Inferred (Otomatis)** | **Hasilnya SAMA!** |
|--------------------------------|-----------------------------------|-------------------|
| `new ArrayOfAnything<string>(['a','b'])` | `new ArrayOfAnything(['a','b'])` | TypeScript tahu ini `ArrayOfAnything<string>` |
| `new ArrayOfAnything<number>([1,2,3])` | `new ArrayOfAnything([1,2,3])` | TypeScript tahu ini `ArrayOfAnything<number>` |

### Visualisasi Proses Type Inference

```
┌─────────────────────────────────────────────────────────────────────┐
│  PROSES TYPE INFERENCE                                              │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  1. Kita tulis: new ArrayOfAnything(['a', 'b', 'c'])        │   │
│  │                                                              │   │
│  │  2. TypeScript melihat argumen: ['a', 'b', 'c']              │   │
│  │     ↓                                                         │   │
│  │  3. TypeScript menganalisis: "Oh, ini array of string!"     │   │
│  │     ↓                                                         │   │
│  │  4. TypeScript otomatis mengisi T: T = string                │   │
│  │     ↓                                                         │   │
│  │  5. Hasil: ArrayOfAnything<string> ✅                        │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

### Diagram: Hubungan Argumen → Generic Type

```
Argumen Constructor          Type Parameter           Hasil Type
     (input)                    (T)                   (output)
        │                          │                       │
        ▼                          ▼                       ▼
   ['a','b','c']    →     T = string     →    ArrayOfAnything<string>
   [1, 2, 3]        →     T = number     →    ArrayOfAnything<number>
   [true, false]    →     T = boolean    →    ArrayOfAnything<boolean>
```

---

## 3. Penjelasan Detail (Step-by-Step)

### **Konsep A: Mengapa Type Inference Penting**

Instruktur menunjukkan sesuatu yang "menarik":

1. **Biasanya kita menulis seperti ini:**
   ```typescript
   const arr = new ArrayOfAnything<string>(['a', 'b', 'c']);
   ```
   - Kita secara manual memberi tahu TypeScript: "Hey, T ini string ya!"

2. **Tapi bisa juga ditulis seperti ini:**
   ```typescript
   const arr = new ArrayOfAnything(['a', 'b', 'c']);
   ```
   - Kita TIDAK menulis `<string>`
   - TypeScript tetap tahu bahwa ini `ArrayOfAnything<string>` ✨

**Pertanyaan:** Bagaimana TypeScript bisa tahu?

---

### **Konsep B: Cara Kerja Type Inference**

Instruktur menjelaskan proses di balik layar:

1. **TypeScript menganalisis argumen yang diberikan:**
   - Kita memberikan `['a', 'b', 'c']` ke constructor
   - TypeScript tahu ini adalah `string[]` (array of strings)

2. **TypeScript melihat definisi constructor:**
   ```typescript
   constructor(public collection: T[])
   ```
   - Argumen pertama adalah `collection` dengan tipe `T[]`

3. **TypeScript membuat kesimpulan logis:**
   - "Hmm, collection harus bertipe `T[]`..."
   - "User memberikan `string[]`..."
   - "Maka `T` pasti `string`!" 🎯

4. **Hasil akhir:**
   - TypeScript otomatis mengganti semua `T` dengan `string`
   - Kita tidak perlu menuliskannya manual!

---

### **Konsep C: Koneksi ke Materi Sebelumnya**

Instruktur mengingatkan kembali konsep **Type Inference** yang pernah dibahas di awal kursus:

> "We spoke about type inference way long ago when we were discussing type annotations"

**Poin Penting:** Type inference tidak hanya berlaku untuk variabel biasa, tapi **juga untuk generics**!

Contoh type inference biasa (tanpa generics):
```typescript
// Kita tidak perlu tulis : number
let age = 25; // TypeScript otomatis tahu ini number
```

Contoh type inference dengan generics:
```typescript
// Kita tidak perlu tulis <string>
const arr = new ArrayOfAnything(['a', 'b']); // TypeScript otomatis tahu T = string
```

---

### **Konsep D: Contoh Nyata - Axios!**

Instruktur memberikan contoh dunia nyata yang sangat relevan:

> "We've already been making use of generics quite a bit throughout this course"

**Fakta Mengejutkan:** Axios adalah **generic class**! 🤯

Mari kita lihat kembali aplikasi pertama di kursus ini:

```typescript
// Dulu kita pakai Axios seperti ini:
axios.get('/users')
  .then(response => {
    // TypeScript tahu tipe response tanpa kita tulis manual!
  });
```

**Di balik layar, Axios bekerja seperti ini:**
```typescript
// Definisi Axios (disederhanakan):
class Axios {
  get<T>(url: string): Promise<T> {
    // ... kode HTTP request
  }
}

// Saat kita pakai:
axios.get<User[]>('/users')
// Atau dengan type inference:
axios.get('/users') // TypeScript bisa menebak dari responsenya
```

Kenapa kita tidak perlu menulis tipe manual? **Karena type inference pada generics!**

---

### **Konsep E: Keuntungan Type Inference**

Instruktur tidak secara eksplisit menyebutkan keuntungan, tapi bisa disimpulkan:

1. ✅ **Kode lebih bersih** - Tidak perlu menulis tipe berulang-ulang
2. ✅ **Lebih cepat menulis** - TypeScript yang bekerja keras, bukan kita
3. ✅ **Tetap type-safe** - Keamanan tipe tetap terjaga

---

## 4. Bedah Kode & Error

### Kode Lengkap dari Transkrip:

```typescript
// DEFINISI KELAS GENERICS (sama seperti video sebelumnya)
class ArrayOfAnything<T> {
  constructor(public collection: T[]) {}
  
  get(index: number): T {
    return this.collection[index];
  }
}

// CARA 1: Explicit Type Annotation (Manual)
const arr1 = new ArrayOfAnything<string>(['a', 'b', 'c']);
// Kita tulis <string> secara manual

// CARA 2: Type Inference (Otomatis)
const arr2 = new ArrayOfAnything(['a', 'b', 'c']);
// Kita TIDAK tulis <string>
// TypeScript menebak: "Loh argumennya string[], berarti T = string!"

// BUKTI: Mouse over arr2
// TypeScript akan menampilkan: ArrayOfAnything<string>
// Bahkan kita tidak menulisnya!
```

### Contoh Axios (Aplikasi Pertama):

```typescript
// INILAH YANG KITA LAKUKAN DI APLIKASI PERTAMA
import axios from 'axios';

// Tanpa type annotation explicit:
axios.get('/api/users')
  .then(response => {
    // TypeScript tahu response.data punya tipe tertentu
    // Berkat generic type inference di Axios
  });

// Sebenarnya Axios bisa ditulis seperti ini juga:
axios.get<User[]>('/api/users') // Explicit
// atau
axios.get('/api/users') // Inferred (lebih singkat!)
```

### Penjelasan Error yang Mungkin Muncul:

**Tidak ada error yang ditampilkan dalam transkrip**, tapi mari kita bahas skenario error:

1. **Type inference gagal jika argumen ambigu:**
   ```typescript
   const empty = new ArrayOfAnything([]);
   // ERROR: TypeScript tidak bisa menebak T apa
   // Solusi: new ArrayOfAnything<string>([])
   ```

2. **Salah mengira tipe:**
   ```typescript
   const mixed = new ArrayOfAnything([1, 'two', 3]);
   // TypeScript akan infer T sebagai (string | number)[]
   // Bukan error, tapi mungkin bukan yang kita mau
   // Solusi: Explicit annotation jika ingin lebih spesifik
   ```

---

## Catatan Penting dari Transkrip:

- ✅ **TypeScript Pintar:** Bisa menebak generic type dari argumen constructor
- ✅ **T Harus Konsisten:** Jika argumennya `string[]`, maka `T` pasti `string`
- ✅ **Axios Pakai Generics:** Kita sudah pakai generics sejak awal kursus tanpa sadar!
- ✅ **Kode Lebih Singkat:** Type inference membuat kode lebih clean
- ⏸️ **Transkrip Berhenti Di Sini:** Instruktur akan melanjutkan di video berikutnya dengan **generics pada functions**

---

**Materi Selanjutnya:** Instruktur menyebutkan akan membahas **generics dengan functions** dan contoh lain type inference. Bersiap-siap untuk melihat generics tidak hanya pada classes tapi juga pada functions!
