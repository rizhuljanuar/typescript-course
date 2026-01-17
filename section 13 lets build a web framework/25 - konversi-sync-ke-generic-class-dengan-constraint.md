# Konversi Sync ke Generic Class dengan Generic Constraint

## 1. Inti Pembahasan (TL;DR)

Video ini menunjukkan cara mengubah Sync menjadi **Generic Class** dengan mengganti `UserProps` dengan generic type `T`. Namun, muncul error saat mencoba mengakses property `id` pada generic type `T` karena TypeScript tidak tahu apakah `T` punya property `id`. Solusinya adalah menggunakan **Generic Constraint** dengan membuat interface `HasId` yang menjamin bahwa setiap type `T` yang digunakan **harus memiliki property `id` dengan type `number`**. Constraint ditambahkan dengan syntax `T extends HasId`.

---

## 2. Visualisasi Konsep (Generic Constraint)

### Masalah Akses Property pada Generic Type

```
┌─────────────────────────────────────────────────────────────────┐
│           MASALAH: AKSES PROPERTY PADA GENERIC TYPE               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  KODE:                                                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  class Sync<T> {                                        │   │
│  │    save(data: T): void {                                │   │
│  │      const id = data.id;  ❌ ERROR!                     │   │
│  │      //        ^^^ Property 'id' does not exist        │   │
│  │    }                                                    │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  KENAPA ERROR?                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • TypeScript tidak tahu type apa T itu                │   │
│  │  • TypeScript tidak tahu properti apa yang ada di T    │   │
│  │  • TypeScript harus memastikan property 'id' ADA       │   │
│  │  • Tapi T bisa saja type yang TANPA property 'id'      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  CONTOH:                                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  // Jika T = UserProps → ADA property id                │   │
│  │  interface UserProps { id?: number; name: string; }     │   │
│  │                                                          │   │
│  │  // Jika T = BlogPostProps → TIDAK ADA property id      │   │
│  │  interface BlogPostProps { title: string; content: string;}│   │
│  │                                                          │   │
│  │  // TypeScript bingung: T yang mana yang dipakai?       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Solusi: Generic Constraint

```
┌─────────────────────────────────────────────────────────────────┐
│              SOLUSI: GENERIC CONSTRAINT                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  KONSEP:                                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  "Berikan jaminan bahwa T PASTI punya property id"       │   │
│  │                                                          │   │
│  │  Caranya: Buat interface yang mendefinisikan property    │   │
│  │  yang WAJIB ada, lalu "ikat" T dengan interface itu     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  IMPLEMENTATION:                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  // 1. Definisikan interface constraint                  │   │
│  │  interface HasId {                                      │   │
│  │    id: number;  ← WAJIB ada property ini               │   │
│  │  }                                                      │   │
│  │                                                          │   │
│  │  // 2. Terapkan constraint pada generic type T          │   │
│  │  class Sync<T extends HasId> {  ← T "ikat" ke HasId     │   │
│  │    save(data: T): void {                                │   │
│  │      const id = data.id;  ✅ BERHASIL!                  │   │
│  │      // TypeScript sekarang YAKIN T punya id            │   │
│  │    }                                                    │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  CARA KERJA:                                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  1. T extends HasId artinya:                             │   │
│  │     "T bisa type APA SAJA, asalkan memenuhi HasId"      │   │
│  │                                                          │   │
│  │  2. Memenuhi HasId artinya:                              │   │
│  │     "WAJIB punya property id dengan type number"        │   │
│  │                                                          │   │
│  │  3. Jadi TypeScript tahu:                                │   │
│  │     "Apa pun T-nya, PASTI punya id: number"             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  CONTOH PENGGUNAAN:                                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  // ✅ BOLEH - UserProps punya id                        │   │
│  │  interface UserProps extends HasId {                    │   │
│  │    id: number;                                          │   │
│  │    name: string;                                        │   │
│  │  }                                                      │   │
│  │  const userSync = new Sync<UserProps>();  ← Valid       │   │
│  │                                                          │   │
│  │  // ❌ ERROR - BlogPostProps TIDAK punya id             │   │
│  │  interface BlogPostProps {  ← Tidak extends HasId       │   │
│  │    title: string;                                       │   │
│  │    content: string;                                     │   │
│  │  }                                                      │   │
│  │  const blogSync = new Sync<BlogPostProps>();  ← ERROR! │   │
│  │  //          ^^^ Type 'BlogPostProps' tidak memenuhi    │   │
│  │  //              constraint HasId                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Perbandingan: Tanpa vs Dengan Constraint

```
┌─────────────────────────────────────────────────────────────────┐
│         TANPA CONSTRAINT vs DENGAN CONSTRAINT                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  TANPA CONSTRAINT:                                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  class Sync<T> {                                        │   │
│  │    save(data: T): void {                                │   │
│  │      const id = data.id;  ❌ ERROR                      │   │
│  │    }                                                    │   │
│  │  }                                                      │   │
│  │                                                          │   │
│  │  Masalah:                                                │   │
│  │  • TypeScript tidak tahu properti T                    │   │
│  │  • T bisa type APA SAJA (tanpa id)                     │   │
│  │  • Tidak aman - runtime error possible                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  DENGAN CONSTRAINT:                                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  interface HasId { id: number; }                        │   │
│  │                                                          │   │
│  │  class Sync<T extends HasId> {                          │   │
│  │    save(data: T): void {                                │   │
│  │      const id = data.id;  ✅ SUCCESS                    │   │
│  │    }                                                    │   │
│  │  }                                                      │   │
│  │                                                          │   │
│  │  Keuntungan:                                            │   │
│  │  • TypeScript YAKIN T punya id                          │   │
│  │  • Hanya type yang memenuhi HasId yang boleh            │   │
│  │  • Type safety terjamin                                │   │
│  │  • Autocomplete works                                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### **Langkah 1: Tambahkan Generic Type Parameter**

Ubah deklarasi class menjadi generic:

```typescript
// SEBELUM:
export class Sync {

// SESUDAH:
export class Sync<T> {
//                ^^^ Generic type parameter
```

**Penjelasan:**
- `<T>` = Type parameter (konvensi penamaan)
- `T` bukan identifier khusus, hanya konvensi
- `T` bisa diganti dengan nama lain: `TDataType`, `TModel`, dll

---

### **Langkah 2: Hapus Import UserProps**

Karena kita akan pakai generic `T`, import `UserProps` tidak lagi diperlukan:

```typescript
// HAPUS:
import { UserProps } from './User';

// TINGGAL:
import axios, { AxiosPromise } from 'axios';
```

---

### **Langkah 3: Ganti UserProps dengan T**

Di method `save()`, ganti type `UserProps` dengan generic `T`:

```typescript
// SEBELUM:
save(data: UserProps): AxiosPromise {

// SESUDAH:
save(data: T): AxiosPromise {
//       ^ Generic type
```

**Seketika muncul ERROR:**
```typescript
const { id } = data;
//          ^^ Property 'id' does not exist on type 'T'
```

---

### **Langkah 4: Memahami Masalah**

**Kenapa Error Muncul?**

Instruktur menjelaskan:

1. **TypeScript tidak tahu type apa `T` itu**
   - `T` bisa `UserProps`, `BlogPostProps`, atau type lain
   - TypeScript harus memastikan property ADA sebelum allow akses

2. **TypeScript harus memvalidasi setiap property access**
   - Setiap kali kita akses `data.id`, TypeScript cek: "Apakah `T` punya `id`?"
   - Karena `T` tidak didefinisikan, TypeScript tidak bisa jawab

3. **Solusi dari pembahasan generics sebelumnya**
   - Masalah ini pernah dibahas saat diskusi tentang generics
   - Saat itu mencoba memanggil method pada generic type
   - Solusinya: **Generic Constraint**

---

### **Langkah 5: Membuat Interface HasId**

Buat interface yang mendefinisikan property yang WAJIB ada:

```typescript
interface HasId {
  id: number;
}
```

**Penjelasan:**
- `HasId` = interface yang mendefinisikan "sesuatu yang punya ID"
- `id: number` = property yang WAJIB ada
- Ini akan menjadi "syarat minimum" untuk type `T`

---

### **Langkah 6: Terapkan Generic Constraint**

Ubah deklarasi class untuk menerapkan constraint:

```typescript
// SEBELUM:
class Sync<T> {

// SESUDAH:
class Sync<T extends HasId> {
//             ^^^^^^^^^^^^^^^ Generic constraint
}
```

**Syntax `extends` di sini:**
- Bukan inheritance class biasa
- Ini adalah **constraint** pada generic type
- Artinya: "`T` bisa type APA SAJA, asalkan memenuhi `HasId`"

---

### **Langkah 7: Error Hilang!**

Setelah menambahkan constraint:

```typescript
class Sync<T extends HasId> {
  save(data: T): AxiosPromise {
    const { id } = data;  ✅ Tidak ada error!
    //    ^^^ TypeScript sekarang YAKIN data punya id
  }
}
```

**Kenapa Error Hilang?**
1. TypeScript tahu: "`T` harus memenuhi `HasId`"
2. `HasId` mendefinisikan: "WAJIB punya `id: number`"
3. Kesimpulan TypeScript: "Apa pun `T`-nya, PASTI punya `id`"

---

### **Langkah 8: Recall ke Diskusi Generics Sebelumnya**

Instruktur mengingatkan kembali ke contoh sebelumnya:

**Contoh sebelumnya (dari diskusi generics):**
```typescript
// Masalah serupa saat memanggil method
function printAnything<T>(thing: T): void {
  thing.print();  // ❌ Error - TypeScript tidak tahu T punya print()
}

// Solusi dengan constraint:
interface Printable {
  print(): void;
}

function printAnything<T extends Printable>(thing: T): void {
  thing.print();  // ✅ Success - T pasti punya print()
}
```

**Sama dengan kasus Sync:**
- Masalah: Akses property `id` pada generic type
- Solusi: Constraint dengan interface `HasId`
- Hasil: TypeScript yakin `T` punya `id`

---

## 4. Bedah Kode & Implementasi

### **File: Sync.ts (Setelah Menjadi Generic dengan Constraint)**

```typescript
import axios, { AxiosPromise } from 'axios';

// Interface constraint untuk menjamin type punya id
interface HasId {
  id: number;
}

// Generic class dengan constraint
export class Sync<T extends HasId> {
  //                  ^^^^^^^^^^^^^^^ T harus punya id
  constructor(public rootUrl: string) {}

  fetch(id: number): AxiosPromise {
    return axios.get(`${this.rootUrl}/${id}`);
  }

  save(data: T): AxiosPromise {
  //       ^^^ Generic type T
    const { id } = data;  // ✅ Bisa akses id karena constraint
    //          ^^^ TypeScript YAKIN ini ada

    if (id) {
      return axios.put(`${this.rootUrl}/${id}`, data);
    } else {
      return axios.post(this.rootUrl, data);
    }
  }
}
```

### **Contoh Penggunaan yang Valid**

```typescript
// ✅ VALID - UserProps memenuhi HasId
interface UserProps extends HasId {
  id: number;       ← Memenuhi syarat HasId
  name?: string;
  age?: number;
}

const userSync = new Sync<UserProps>('http://localhost:3000/users');
//                              ^^^^^^^^^^ T = UserProps (punya id)
```

### **Contoh Penggunaan yang INVALID (akan error)**

```typescript
// ❌ ERROR - BlogPostProps tidak memenuhi HasId
interface BlogPostProps {
  title: string;
  content: string;
  // TIDAK ADA property id!
}

const blogSync = new Sync<BlogPostProps>('http://localhost:3000/posts');
//                              ^^^^^^^^^^^^^ ERROR!
// Type 'BlogPostProps' does not satisfy the constraint 'HasId'
```

### **Perbaikan untuk BlogPostProps**

```typescript
// ✅ FIXED - Tambahkan id untuk memenuhi constraint
interface BlogPostProps extends HasId {
  id: number;       ← Sekarang memenuhi syarat HasId
  title: string;
  content: string;
}

const blogSync = new Sync<BlogPostProps>('http://localhost:3000/posts');
//                              ^^^^^^^^^^^^^ T = BlogPostProps (punya id)
```

---

## 5. Kesimpulan & Lanjutan

**Yang Sudah Dicapai:**
✅ Sync berhasil dikonversi menjadi Generic Class `Sync<T>`
✅ Generic constraint `HasId` diterapkan
✅ Error pada akses property `id` berhasil diatasi
✅ Type safety terjamin - hanya type yang punya `id` yang boleh pakai Sync

**Poin Penting tentang Generic Constraint:**
- Constraint memastikan type safety tanpa kehilangan fleksibilitas
- `T extends HasId` = "T bisa type apa saja, asalkan punya `id: number`"
- TypeScript akan menolak type yang tidak memenuhi constraint

**Instruktur:**
> "But it turns out, well, there's kind of a side issue going on here. We're going to try to use class sync and we're going to see a little error come up that is related to this type constraint stuff."

**Langkah Selanjutnya:**
Video berikutnya akan mencoba menggunakan `Sync` class dan melihat error lain yang muncul terkait dengan type constraint ini.

---

## Ringkasan Singkat

Video ini menunjukkan konversi Sync menjadi Generic Class dengan mengganti `UserProps` menjadi generic type `T`. Masalah muncul saat mencoba mengakses property `data.id` karena TypeScript tidak tahu apakah generic type `T` punya property `id`. Solusinya adalah menggunakan **Generic Constraint** dengan membuat interface `HasId` yang menjamin type `T` **harus memiliki property `id: number`**. Constraint ditulis sebagai `T extends HasId`, yang artinya "T bisa type apa saja asalkan memenuhi interface HasId". Setelah constraint ditambahkan, error hilang karena TypeScript sekarang yakin bahwa apa pun type `T`-nya, pasti punya property `id`.
