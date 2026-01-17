# Mengapa Typed Array Penting di TypeScript

## 1. Inti Pembahasan (TL;DR)

Typed Array di TypeScript memberikan **3 keuntungan utama**: (1) Type inference otomatis saat mengambil nilai dari array, (2) Mencegah memasukkan tipe data yang tidak cocok, dan (3) Autocomplete lengkap saat menggunakan method seperti map, forEach, dan reduce. Ini membuat kode lebih aman dan developer experience lebih baik.

## 2. Visualisasi Konsep (Keuntungan Typed Array)

### Perbandingan JavaScript vs TypeScript Array

| Fitur | JavaScript Array | TypeScript Typed Array |
|-------|------------------|------------------------|
| **Type Inference saat mengambil nilai** | ❌ Tidak tahu tipe data | ✅ Otomatis tahu tipe data |
| **Mencegah nilai tidak cocok** | ❌ Bisa masukkan apa saja | ✅ Error saat compile-time |
| **Autocomplete di map/forEach** | ❌ Tidak ada hint | ✅ Lengkap sesuai tipe |
| **Contoh Error** | Muncul di **runtime** 💥 | Muncul di **compile-time** ✅ |

### Visualisasi Type Inference dari Array

```
┌──────────────────────────────────────────────────────────┐
│  const carMakers = ['Ford', 'Toyota', 'Chevy'];         │
│  // Type: string[]                                       │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  Saat mengambil nilai:                                    │
│                                                           │
│  const car = carMakers[0];                                │
│  // TypeScript otomatis tahu: car adalah string ✅       │
│                                                           │
│  car.toUpperCase()  // Autocomplete muncul! ✅            │
│  car.toFixed()     // Error! Method ini bukan untuk string│
│                                                           │
├──────────────────────────────────────────────────────────┤
│  Tanpa Typed Array (JavaScript):                          │
│  const car = carMakers[0];                                │
│  // Tidak tahu car itu string, number, atau apa ❌        │
│  // Tidak ada autocomplete!                               │
└──────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Keuntungan 1: Type Inference Saat Mengambil Nilai

**Apa itu?** Saat kita mengambil elemen dari array, TypeScript otomatis tahu tipe data dari elemen tersebut.

**Mengapa penting?** Kita tidak perlu lagi menebak-nebak tipe data atau melakukan type casting manual.

**Dua cara mengambil nilai:**

1. **Direct Index Access:**
```typescript
const carMakers = ['Ford', 'Toyota', 'Chevy'];
const car = carMakers[0];
// TypeScript tahu: car adalah string ✅
```

2. **Menggunakan Pop Method:**
```typescript
const myCar = carMakers.pop();
// TypeScript tahu: myCar adalah string ✅
// pop() menghapus dan mengembalikan elemen terakhir
```

### Keuntungan 2: Mencegah Nilai Tidak Cocok

**Apa itu?** TypeScript akan langsung error jika kita mencoba memasukkan tipe data yang salah.

**Contoh masalah:**
```typescript
const carMakers = ['Ford', 'Toyota', 'Chevy']; // string[]

carMakers.push(100);
// ❌ Error! Argument of type 'number' is not assignable to parameter of type 'string'
```

**Penjelasan:** Array ini dideklarasikan sebagai string[], jadi HANYA string yang boleh dimasukkan. TypeScript mencegah kita memasukkan number, boolean, atau tipe lainnya.

**Catatan:** BISA saja membuat array dengan multiple types, tapi perlu syntax khusus (akan dibahas selanjutnya).

### Keuntungan 3: Bantuan Autocomplete di Map/ForEach/Reduce

**Apa itu?** Saat menggunakan method array seperti map, forEach, atau reduce, TypeScript memberikan autocomplete sesuai tipe data elemen.

**Contoh dengan Map:**
```typescript
carMakers.map((car) => {
  // car otomatis dikenali sebagai string ✅
  // TypeScript tahu karena carMakers adalah string[]

  return car.toUpperCase(); // Autocomplete untuk method string muncul!
});
```

**Yang terjadi di balik layar:**
1. TypeScript tahu `carMakers` adalah `string[]`
2. Saat map dipanggil, TypeScript tahu setiap `car` adalah `string`
3. Autocomplete untuk string methods muncul otomatis
4. Error jika memanggil method yang bukan milik string

**Method lain yang juga mendapat benefit:**
- `forEach()` - iterasi setiap elemen
- `reduce()` - mengubah array menjadi single value
- `filter()` - menyaring elemen
- `find()` - mencari elemen tertentu

### Flexible: Array Bisa Berisi Multiple Types

**Penting:** Meskipun disarankan konsisten dengan satu tipe, TypeScript **MASIH** mengizinkan multiple types dalam satu array dengan syntax khusus.

**Akan dibahas:** Di bagian selanjutnya akan ada penjelasan lengkap tentang cara membuat array dengan multiple types.

## 4. Bedah Kode & Error

### Contoh 1: Type Inference dengan Index Access

```typescript
const carMakers = ['Ford', 'Toyota', 'Chevy'];

const car = carMakers[0];
// ✅ TypeScript otomatis infer: car adalah string

// Jadi kita bisa langsung menggunakan string methods:
console.log(car.toUpperCase()); // ✅ Works! "FORD"
console.log(car.length);        // ✅ Works! 4
```

**Penjelasan:**
- `carMakers[0]` mengambil elemen pertama
- TypeScript tahu array ini berisi string
- Maka `car` otomatis di-recognize sebagai string
- Tidak perlu type annotation manual!

### Contoh 2: Type Inference dengan Pop Method

```typescript
const carMakers = ['Ford', 'Toyota', 'Chevy'];

const myCar = carMakers.pop();
// ✅ TypeScript otomatis infer: myCar adalah string
// pop() menghapus 'Chevy' dan mengembalikannya

console.log(myCar.toUpperCase()); // ✅ "CHEVY"
console.log(carMakers);           // ['Ford', 'Toyota'] - Chevy terhapus
```

**Penjelasan:**
- `pop()` menghapus elemen terakhir dan mengembalikannya
- TypeScript tahu return value adalah string
- `myCar` otomatis bertipe string

### Contoh 3: Mencegah Nilai Tidak Cocok

```typescript
const carMakers = ['Ford', 'Toyota', 'Chevy'];

carMakers.push(100);
// ❌ ERROR: Argument of type 'number' is not assignable to parameter of type 'string'

carMakers.push(true);
// ❌ ERROR: Argument of type 'boolean' is not assignable to parameter of type 'string'

carMakers.push('Honda');
// ✅ Works! 'Honda' adalah string
```

**Penjelasan:**
- Array ini dideklarasikan sebagai `string[]`
- TypeScript memastikan HANYA string yang bisa masuk
- Error muncul saat compile-time, bukan runtime
- Mencegah bug sebelum kode dijalankan!

### Contoh 4: Autocomplete di Map Method

```typescript
const carMakers = ['ford', 'toyota', 'chevy'];

const carModels = carMakers.map((car) => {
  // car otomatis dikenali sebagai string ✅

  // Autocomplete untuk string methods muncul:
  // - toUpperCase()
  // - toLowerCase()
  // - trim()
  // - split()
  // - dll.

  return car.toUpperCase();
});

// Result: ['FORD', 'TOYOTA', 'CHEVY']
```

**Penjelasan:**
- TypeScript tipe inference untuk `car` parameter
- Autocomplete muncul saat mengetik `car.`
- Mengurangi typo dan mempercepat coding
- Type safety terjaga

### Contoh 5: ForEach dengan Type Safety

```typescript
const carMakers = ['Ford', 'Toyota', 'Chevy'];

carMakers.forEach((car) => {
  // car adalah string ✅

  console.log(car.toLowerCase());
  // Autocomplete untuk toLowerCase() muncul!

  console.log.car.charAt(0)); // Mengambil karakter pertama
  // Autocomplete untuk charAt() juga muncul!
});
```

**Penjelasan:**
- `forEach` juga mendapat benefit type inference
- Setiap `car` di dalam callback adalah string
- Semua string methods tersedia dengan autocomplete

### Contoh 6: Reduce dengan Type Safety

```typescript
const numbers = [1, 2, 3, 4, 5];

const sum = numbers.reduce((acc, num) => {
  // acc (accumulator) adalah number ✅
  // num adalah number ✅

  return acc + num;
}, 0);

// Result: 15
```

**Penjelasan:**
- TypeScript tahu array ini berisi numbers
- Parameter `acc` dan `num` otomatis di-recognize sebagai number
- Bisa langsung melakukan operasi matematika
- Type safety terjaga selama proses reduction

---

**Ringkasan Penting:**
- ✅ **Type Inference Otomatis:** Saat mengambil nilai dari array, TypeScript tahu tipe datanya
- ✅ **Mencegah Error:** Tidak bisa memasukkan tipe yang salah ke array
- ✅ **Autocomplete Lengkap:** Method map, forEach, reduce dapet bantuan autocomplete
- ✅ **Compile-Time Safety:** Error muncul saat coding, bukan saat runtime
- ⚠️ **Flexible:** Masih bisa membuat array dengan multiple types (syntax khusus)

**Best Practice:**
- Selalu deklarasikan array dengan tipe yang konsisten
- Manfaatkan autocomplete saat iterate array
- Biarkan TypeScript melakukan type inference otomatis
- Tambahkan annotation hanya saat array kosong
