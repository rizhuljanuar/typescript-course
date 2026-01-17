# Kapan Menggunakan Array di TypeScript

## 1. Inti Pembahasan (TL;DR)

Gunakan **Array** di TypeScript setiap kali ingin merepresentasikan **koleksi record** dengan tipe yang mirip/similar. Array dan Tuple mirip, tapi Array untuk koleksi dengan tipe konsisten, sedangkan Tuple untuk struktur data dengan posisi tetap. Array lebih umum dan fleksibel untuk koleksi records.

## 2. Visualisasi Konsep (Array vs Tuple)

### Perbandingan: Array vs Tuple

| Aspek | Array | Tuple (akan dibahas next) |
|-------|-------|-----------|
| **Kapan digunakan** | Koleksi records dengan tipe similar | Struktur data dengan posisi tetap |
| **Panjang** | Dinamis (bisa bertambah/berkurang) | Fix (tetap) |
| **Tipe data** | Satu tipe atau union type | Tipe berbeda per posisi |
| **Contoh** | `['Ford', 'Toyota', 'Chevy']` | `['Toyota', 150, true]` |
| **Use case** | Daftar produk, user list, dll. | Koordinat, data berstruktur |

### Visualisasi Use Case Array

```
┌──────────────────────────────────────────────────────────┐
│  Kapan Gunakan Array?                                     │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  ✅ Collection of Records (Koleksi Record)                │
│                                                           │
│  Contoh:                                                  │
│  ┌─────────────────────────────────────────────────┐     │
│  │  User List:                                     │     │
│  │  const users = [                                │     │
│  │    { name: 'Budi', age: 25 },                   │     │
│  │    { name: 'Ani', age: 30 },                    │     │
│  │    { name: 'Citra', age: 28 }                   │     │
│  │  ];                                             │     │
│  │  // Type: { name: string, age: number }[]      │     │
│  └─────────────────────────────────────────────────┘     │
│                                                           │
│  ✅ Similar Types (Tipe Mirip/Seragam)                    │
│                                                           │
│  Contoh:                                                  │
│  ┌─────────────────────────────────────────────────┐     │
│  │  Car Makers:                                    │     │
│  │  const carMakers = ['Ford', 'Toyota', 'Chevy']; │     │
│  │  // Type: string[] (semua string)               │     │
│  └─────────────────────────────────────────────────┘     │
│                                                           │
│  ✅ Dynamic Collection (Bisa bertambah/berkurang)         │
│                                                           │
│  Contoh:                                                  │
│  ┌─────────────────────────────────────────────────┐     │
│  │  Shopping Cart:                                  │     │
│  │  const cart = ['Apple', 'Banana'];              │     │
│  │  cart.push('Orange'); // ✅ Bisa tambah          │     │
│  │  cart.pop();           // ✅ Bisa hapus          │     │
│  └─────────────────────────────────────────────────┘     │
└──────────────────────────────────────────────────────────┘
```

### Visualisasi Perbedaan Utama: Array vs Tuple

```
ARRAY (Koleksi Records):
┌──────────────────────────────────────┐
│  const cars = ['Ford', 'Toyota'];    │
│  // Type: string[]                    │
│                                      │
│  Semua elemen sama tipe (string)     │
│  Panjang dinamis                      │
│  Bisa push/pop                        │
└──────────────────────────────────────┘

TUPLE (Struktur Posisi Tetap):
┌──────────────────────────────────────┐
│  const car = ['Toyota', 150, true];  │
│  // Type: [string, number, boolean]   │
│                                      │
│  Tipe berbeda per posisi              │
│  Panjang fix (3 elemen)               │
│  Struktur terikat                     │
└──────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Kapan Gunakan Array?

**Rule Utama:** Gunakan Array untuk **Collection of Records** dengan tipe yang similar/mirip.

**Apa itu "Collection of Records"?**
- Sekumpulan data yang merepresentasikan hal-hal serupa
- Setiap elemen punya struktur/tipe yang sama
- Bisa ditambah, dihapus, atau dimodifikasi

**Contoh nyata dari dunia nyata:**

1. **List of Users:**
```typescript
const users = [
  { name: 'Budi', age: 25 },
  { name: 'Ani', age: 30 },
  { name: 'Citra', age: 28 }
];
// Semua user punya struktur sama: { name, age }
```

2. **List of Products:**
```typescript
const products = [
  { id: 1, name: 'Laptop', price: 1000 },
  { id: 2, name: 'Mouse', price: 25 },
  { id: 3, name: 'Keyboard', price: 75 }
];
// Semua produk punya struktur sama: { id, name, price }
```

3. **List of Strings:**
```typescript
const carMakers = ['Ford', 'Toyota', 'Chevy'];
// Semua elemen adalah string
```

### "Similar Types" - Tipe Mirip

**Apa maksudnya?**
Array TypeScript biasanya berisi elemen dengan tipe yang konsisten:
- Semua string, atau
- Semua number, atau
- Semua objek dengan struktur sama

**Contoh Similar Types:**
```typescript
// ✅ Similar: semua string
const names = ['Budi', 'Ani', 'Citra'];

// ✅ Similar: semua number
const scores = [85, 90, 78];

// ✅ Similar: semua objek user
const users = [
  { name: 'Budi', age: 25 },
  { name: 'Ani', age: 30 }
];
```

**Non-Similar Types (Union Type):**
```typescript
// Bisa juga, tapi kurang umum
const mixed: (string | number)[] = ['Budi', 25, 'Ani', 30];
// Union type, tapi masih "similar" dalam arti terbatas pada string/number
```

### Array vs Tuple: Perbedaan Fundamental

**Array (yang sudah kita pelajari):**
- Untuk **koleksi records**
- Panjang **dinamis** (bisa berubah)
- Tipe data **konsisten** (single type atau union type)
- Bisa menambah/menghapus elemen (push, pop, dll)

**Tuple (akan dibahas selanjutnya):**
- Untuk **struktur data dengan posisi tetap**
- Panjang **fix** (tidak bisa berubah)
- Tipe data **berbeda per posisi**
- Struktur terikat dan ketat

**Contoh Perbedaan:**
```typescript
// ARRAY - Koleksi car makers:
const carMakers = ['Ford', 'Toyota', 'Chevy'];
// Type: string[]
// Semua string, panjang dinamis

// TUPLE - Data terstruktur:
const car = ['Toyota', 150, true];
// Type: [string, number, boolean]
// Posisi 0: string (nama)
// Posisi 1: number (harga)
// Posisi 2: boolean (available)
```

### Why Understanding This Matters?

**Penting membedakan Array vs Tuple karena:**
1. **Use case berbeda:** Array untuk koleksi, Tuple untuk struktur
2. **Type safety berbeda:** Array lebih fleksibel, Tuple lebih ketat
3. **Error prevention:** Pilih struktur yang tepat mencegah bug
4. **Code clarity:** Tipe yang tepat membuat kode lebih jelas

### Real-World Examples: Array Use Cases

**1. E-Commerce - Product List:**
```typescript
const products = [
  { id: 1, name: 'Laptop', price: 1000, inStock: true },
  { id: 2, name: 'Mouse', price: 25, inStock: true },
  { id: 3, name: 'Keyboard', price: 75, inStock: false }
];
// Collection of product records dengan similar type
```

**2. Social Media - User Posts:**
```typescript
const posts = [
  { id: 1, author: 'Budi', content: 'Hello World', likes: 10 },
  { id: 2, author: 'Ani', content: 'TypeScript is great', likes: 25 }
];
// Collection of post records dengan similar type
```

**3. Analytics - Daily Sales:**
```typescript
const dailySales = [
  { date: '2025-01-01', amount: 1500 },
  { date: '2025-01-02', amount: 2000 },
  { date: '2025-01-03', amount: 1750 }
];
// Collection of sales records dengan similar type
```

## 4. Bedah Kode & Examples

### Contoh 1: Collection of Records - User List

```typescript
// Array berisi user objects dengan similar type
const users = [
  { name: 'Budi', age: 25, email: 'budi@example.com' },
  { name: 'Ani', age: 30, email: 'ani@example.com' },
  { name: 'Citra', age: 28, email: 'citra@example.com' }
];
// Type: { name: string, age: number, email: string }[]

// ✅ Bisa tambah user baru
users.push({ name: 'Doni', age: 35, email: 'doni@example.com' });

// ✅ Bisa hapus user
users.pop();

// ✅ Baca user dengan index
const firstUser = users[0]; // Type ter-infer dengan benar
```

**Penjelasan:**
- Array berisi collection user records
- Semua user punya struktur sama (name, age, email)
- Bisa menambah/menghapus user
- TypeScript tahu tipe setiap user

### Contoh 2: Similar Types - Car Makers

```typescript
// Array dengan tipe seragam (semua string)
const carMakers = ['Ford', 'Toyota', 'Chevy', 'Honda'];
// Type: string[]

// ✅ Bisa tambah string
carMakers.push('Tesla'); // OK - string

// ❌ Tidak bisa tambah tipe lain
carMakers.push(100);
// ERROR: Argument of type 'number' is not assignable to parameter of type 'string'

// ✅ Iterasi dengan type inference
carMakers.forEach((maker) => {
  // maker adalah string ✅
  console.log(maker.toUpperCase()); // Autocomplete untuk string methods
});
```

**Penjelasan:**
- Semua elemen adalah string (similar types)
- Type safety mencegah memasukkan tipe lain
- Autocomplete muncul saat iterate
- Consistent type sepanjang array

### Contoh 3: Dynamic Collection - Shopping Cart

```typescript
// Array kosong untuk shopping cart
const cart: string[] = [];
// Type: string[]

// ✅ Bisa tambah item
cart.push('Apple');
cart.push('Banana');
cart.push('Orange');
// cart sekarang: ['Apple', 'Banana', 'Orange']

// ✅ Bisa hapus item
cart.pop(); // Hapus 'Orange'
// cart sekarang: ['Apple', 'Banana']

// ✅ Bisa cek panjang
console.log(cart.length); // 2

// ✅ Bisa iterate
cart.forEach((item) => {
  console.log(`Item: ${item}`);
});
```

**Penjelasan:**
- Array dinamis untuk shopping cart
- Bisa menambah/hapus item kapan saja
- Panjang bisa berubah
- Semua operasi array standar tersedia

### Contoh 4: Array vs Tuple Preview

```typescript
// ARRAY - Collection of car names:
const carMakers = ['Ford', 'Toyota', 'Chevy'];
// Type: string[]
// Use case: Daftar semua pembuat mobil
// Panjang: Dinamis (bisa bertambah)

// TUPLE - Single car data (will be discussed):
const car = ['Toyota', 150, true];
// Type: [string, number, boolean] (preview)
// Use case: Data spesifik satu mobil
// Posisi 0: Nama (string)
// Posisi 1: Harga (number)
// Posisi 2: Available (boolean)
// Panjang: Fix (3 elemen)
```

**Penjelasan:**
- Array untuk koleksi (daftar banyak mobil)
- Tuple untuk struktur terikat (data satu mobil)
- Keduanya mirip tapi use case berbeda
- Tuple akan dibahas detail di section selanjutnya

### Contoh 5: Complex Records - Product Inventory

```typescript
// Array dengan complex object structure
const inventory = [
  {
    id: 1,
    name: 'Laptop',
    price: 1000,
    specs: { cpu: 'i5', ram: '8GB' },
    inStock: true
  },
  {
    id: 2,
    name: 'Mouse',
    price: 25,
    specs: { dpi: '1600', wireless: true },
    inStock: true
  }
];
// Type: complex object structure[]

// ✅ Type inference untuk nested objects
inventory.forEach((product) => {
  // product adalah complex object ✅
  console.log(product.specs); // Autocomplete untuk specs
  console.log(product.price); // Autocomplete untuk price
});
```

**Penjelasan:**
- Array bisa berisi objek kompleks
- Type inference bekerja untuk nested properties
- Autocomplete muncul untuk semua properties
- Sangat berguna untuk data kompleks

---

**Ringkasan Penting:**
- ✅ **Gunakan Array untuk:** Collection of records dengan similar types
- ✅ **Ciri-ciri Array:** Panjang dinamis, tipe konsisten, bisa push/pop
- ✅ **Use cases:** User lists, product catalogs, shopping carts, data lists
- ⚠️ **Array ≠ Tuple:** Array untuk koleksi, Tuple untuk struktur posisi tetap
- 📚 **Next:** Akan dibahas Tuple di section selanjutnya

**Quick Decision Guide:**
```
Punya koleksi records dengan tipe similar?
  → YA → Gunakan ARRAY ✅

Punya struktur data dengan posisi tetap dan tipe berbeda per posisi?
  → YA → Gunakan TUPLE (next section) 📋

Butuh fleksibilitas (bisa tambah/hapus elemen)?
  → YA → Gunakan ARRAY ✅

Butuh struktur fix dengan tipe spesifik per posisi?
  → YA → Gunakan TUPLE (next section) 📋
```

**Coming Up Next: Tuples!**
- Struktur data dengan posisi tetap
- Tipe berbeda per posisi
- Length yang fix
- Use case spesifik yang berbeda dari Array
