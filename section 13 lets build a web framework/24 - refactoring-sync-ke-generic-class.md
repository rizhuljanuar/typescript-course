# Refactoring Sync ke Generic Class - Tahap Persiapan

## 1. Inti Pembahasan (TL;DR)

Video ini memulai **refactoring Sync class** dengan pendekatan dua tahap untuk mempermudah. **Tahap 1** (video ini): Ubah Sync agar menerima data sebagai argument (seperti Opsi 1) dengan hardcoded `UserProps`, tambahkan constructor untuk `rootUrl`, dan ubah `fetch` & `save` agar return `AxiosPromise` sehingga User bisa handle response. **Tahap 2** (video berikutnya): Ganti `UserProps` dengan generic type `T`. Pendekatan bertahap ini memisahkan kompleksitas: fokus dulu pada struktur kode, baru kemudian generics.

---

## 2. Visualisasi Konsep (Refactoring Bertahap)

### Strategi Dua Tahap

```
┌─────────────────────────────────────────────────────────────────┐
│           STRATEGI REFACTORING DUA TAHAP                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  TAHAP 1 (Video ini):                                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • Ubah Sync untuk terima argument (Opsi 1 style)       │   │
│  │  • Hardcode UserProps dulu                              │   │
│  │  • Tambah constructor untuk rootUrl                     │   │
│  │  • Ubah fetch() return AxiosPromise                     │   │
│  │  • Ubah save() return AxiosPromise                      │   │
│  │  • Fokus: Struktur kode & delegation                    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                            ↓                                     │
│  TAHAP 2 (Video berikutnya):                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • Ganti UserProps → Generic type T                     │   │
│  │  • Sync<T> menjadi truly generic                        │   │
│  │  • Handle error yang muncul                              │   │
│  │  • Fokus: Generics & type safety                        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  KEUNTUNGAN:                                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ✅ Pisahkan kompleksitas                                │   │
│  │  ✅ Lebih mudah debug                                   │   │
│  │  ✅ Perubahan jelas dan bertahap                        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Perubahan Delegation Pattern

```
┌─────────────────────────────────────────────────────────────────┐
│              PERUBAHAN DELEGATION PATTERN                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  SEBELUM (di User):                                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  user.fetch() → Axios request → this.set()              │   │
│  │                    ↓                                     │   │
│  │               Sync handle response                       │   │
│  │               dan update data                            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  SESUDAH (di Sync + User):                                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  user.fetch() → Sync.fetch() → Return AxiosPromise      │   │
│  │                              ↓                            │   │
│  │                         User handle response             │   │
│  │                         user.data = response            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  PERBEDAAN:                                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  SEBELUM: Sync bertanggung jawab atas SEMUA             │   │
│  │  SESUDAH: Sync hanya request, User yang handle data     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Perubahan Method Signatures

```
┌─────────────────────────────────────────────────────────────────┐
│           PERUBAHAN METHOD SIGNATURES                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  fetch() Method:                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  SEBELUM:                                               │   │
│  │  fetch(): void {                                        │   │
│  │    axios.get(...).then(response => {                    │   │
│  │      this.set(...);  // Sync akses User                 │   │
│  │    });                                                  │   │
│  │  }                                                      │   │
│  │                                                          │   │
│  │  SESUDAH:                                               │   │
│  │  fetch(id: number): AxiosPromise {  ← Return promise    │   │
│  │    return axios.get(...);  // User yang handle then()   │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  save() Method:                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  SEBELUM:                                               │   │
│  │  save(): void {  ← Tidak return apa-apa                 │   │
│  │    axios.put(...) atau axios.post(...)                  │   │
│  │  }                                                      │   │
│  │                                                          │   │
│  │  SESUDAH:                                               │   │
│  │  save(data: UserProps): AxiosPromise {  ← Return promise│   │
│  │    if (id) {                                            │   │
│  │      return axios.put(...);                             │   │
│  │    } else {                                              │   │
│  │      return axios.post(...);                            │   │
│  │    }                                                     │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### **Langkah 1: Import UserProps Interface**

Instruktur mulai dengan meng-import interface `UserProps` dari file User:

```typescript
// models/Sync.ts
import { UserProps } from './User';
```

**Masalah yang Muncul:**
❌ Error karena `UserProps` belum di-export dari file User

**Solusi:**
```typescript
// models/User.ts
export interface UserProps {
  id?: number;
  name?: string;
  age?: number;
}
```

---

### **Langkah 2: Tambah Constructor untuk rootUrl**

Instruktur menambahkan constructor untuk menerima `rootUrl` sebagai argument:

**Alasan:**
- URL terlalu panjang dan hardcoded di setiap method
- Lebih fleksibel jika rootUrl bisa dikustomisasi

**Kode:**
```typescript
export class Sync {
  constructor(public rootUrl: string) {}
  //                      ^^^^ Public property shorthand
}
```

**Penggunaan:**
```typescript
const sync = new Sync('http://localhost:3000/users');
//                            ^^^^ Tanpa trailing slash!
```

**PENTING - Peringatan Instruktur:**
⚠️ **JANGAN tambahkan trailing slash** di akhir rootUrl!
- ❌ Salah: `'http://localhost:3000/users/'`
- ✅ Benar: `'http://localhost:3000/users'`

Kenapa? Karena di kode sudah ada `/` sebelum ID:
```typescript
axios.get(`${this.rootUrl}/${id}`);
//                   ^^^ Slash ini akan double jika rootUrl ada slash
```

---

### **Langkah 3: Refactor URL di Semua Method**

Ganti semua hardcoded URL dengan `this.rootUrl`:

**Sebelum:**
```typescript
fetch() {
  axios.get(`http://localhost:3000/users/${this.get('id')}`)
  //     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ Hardcoded
}
```

**Sesudah:**
```typescript
fetch(id: number) {
  axios.get(`${this.rootUrl}/${id}`);
  //          ^^^^^^^^^^^^^^ Dynamic
}
```

**Perubahan di semua method:**
- `fetch()`: `${this.rootUrl}/${id}`
- `save()` PUT: `${this.rootUrl}/${id}`
- `save()` POST: `${this.rootUrl}`

---

### **Langkah 4: Refactor save() Method**

**Perubahan besar:**
1. Terima `data` sebagai argument (type: `UserProps`)
2. Cek ID dari `data`, bukan dari `this.get('id')`
3. Return `AxiosPromise`

**Kode Sebelum:**
```typescript
save(): void {
  const id = this.get('id');  // ❌ this.get tidak ada di Sync

  if (id) {
    axios.put(`${this.rootUrl}/${id}`, this.data);
  } else {
    axios.post(this.rootUrl, this.data);
  }
}
```

**Kode Sesudah:**
```typescript
save(data: UserProps): AxiosPromise {
  //                    ^^^^ Terima data sebagai argument
  const { id } = data;  // Destructuring ID dari data

  if (id) {
    return axios.put(`${this.rootUrl}/${id}`, data);
    //     ^^^^ Return promise
  } else {
    return axios.post(this.rootUrl, data);
    //     ^^^^ Return promise
  }
}
```

**Perubahan Penting:**
- ✅ Data datang dari argument, bukan `this.data`
- ✅ ID diambil dari `data.id`, bukan `this.get('id')`
- ✅ Return `AxiosPromise` untuk chaining

---

### **Langkah 5: Refactor fetch() Method**

**Perubahan besar:**
1. Terima `id` sebagai argument
2. Hapus `.then()` block - Sync tidak handle response
3. Return `AxiosPromise` agar User yang handle

**Kode Sebelum:**
```typescript
fetch(): void {
  axios.get(`${this.rootUrl}/${this.get('id')}`)
    .then((response: AxiosResponse) => {
      this.set('id', response.data.id);  // ❌ this.set tidak ada
      this.set('name', response.data.name);
      this.set('age', response.data.age);
    });
}
```

**Kode Sesudah:**
```typescript
fetch(id: number): AxiosPromise {
  //              ^^^^ Terima ID sebagai argument
  return axios.get(`${this.rootUrl}/${id}`);
  //     ^^^^ Return promise, User yang handle then()
}
```

**Perubahan Delegation:**
- **Sebelum:** Sync request DAN handle response
- **Sesudah:** Sync hanya request, User handle response

**Instruktur menjelaskan:**
> "We're essentially changing the level of delegation here. We're saying now class sync is only going to be responsible for making the request, but as far as taking that data and doing something with it, well, that's now up to class user."

---

### **Langkah 6: Import AxiosPromise**

Karena sekarang return `AxiosPromise`, perlu import dari Axios:

```typescript
import axios, { AxiosPromise } from 'axios';
//               ^^^^^^^^^^^^^ Import AxiosPromise
```

**Apa itu AxiosPromise?**
- Promise yang di-return oleh Axios library
- Memiliki semua properties dan methods dari standard Promise
- Type-nya didefinisikan di dalam Axios library

**Note:** `AxiosResponse` tidak lagi dipakai, jadi import-nya bisa dihapus.

---

### **Langkah 7: Return Promise di save()**

Instruktur menyadari masalah: `save()` tidak memberikan indikasi apakah save berhasil atau gagal.

**Masalah:**
```typescript
user.save();
// Kemudian? Apakah berhasil? Tidak tahu!
```

**Solusi:**
Return `AxiosPromise` agar bisa chain `.then()` dan `.catch()`:

```typescript
save(data: UserProps): AxiosPromise {
  const { id } = data;

  if (id) {
    return axios.put(`${this.rootUrl}/${id}`, data);
    //     ^^^^ Bisa di-chain
  } else {
    return axios.post(this.rootUrl, data);
    //     ^^^^ Bisa di-chain
  }
}
```

**Penggunaan di User (nanti):**
```typescript
user.save()
  .then(() => console.log('Saved!'))
  .catch(err => console.error('Error!', err));
```

---

## 4. Bedah Kode & Implementasi

### **File: Sync.ts (Setelah Refactoring Tahap 1)**

```typescript
import axios, { AxiosPromise } from 'axios';
import { UserProps } from './User';

export class Sync {
  constructor(public rootUrl: string) {}
  //                      ^^^^ Public property shorthand

  fetch(id: number): AxiosPromise {
    //              ^^^^ Parameter ID
    //              ^^^^^^^^^^^^ Return AxiosPromise
    return axios.get(`${this.rootUrl}/${id}`);
    //     ^^^^ Return promise, User yang handle then()
  }

  save(data: UserProps): AxiosPromise {
    //      ^^^^ Parameter data
    //             ^^^^^^^^^^^ Type UserProps (sementara)
    //                        ^^^^^^^^^^^^ Return AxiosPromise
    const { id } = data;  // Destructuring

    if (id) {
      // Update existing record
      return axios.put(`${this.rootUrl}/${id}`, data);
      //     ^^^^ Return promise
    } else {
      // Create new record
      return axios.post(this.rootUrl, data);
      //     ^^^^ Return promise
    }
  }
}
```

### **Perubahan Signatures - Before & After**

| Method | Before | After |
|--------|--------|-------|
| `fetch()` | `fetch(): void` | `fetch(id: number): AxiosPromise` |
| `save()` | `save(): void` | `save(data: UserProps): AxiosPromise` |
| Constructor | Tidak ada | `constructor(public rootUrl: string)` |
| URL | Hardcoded | Dynamic via `this.rootUrl` |

### **Perubahan Delegation Flow**

```
BEFORE:
┌─────────┐      ┌─────────┐      ┌──────────┐
│  User   │─────▶│  Sync   │─────▶│   API    │
│         │      │         │      │          │
│         │      │  Handle │◀─────│ Response │
│         │      │  then() │      │          │
│         │◀─────│  .set() │      │          │
│ Update  │      │         │      │          │
└─────────┘      └─────────┘      └──────────┘

AFTER:
┌─────────┐      ┌─────────┐      ┌──────────┐
│  User   │─────▶│  Sync   │─────▶│   API    │
│         │      │         │      │          │
│  Handle │◀─────│ Return  │◀─────│ Response │
│  then() │      │ Promise │      │          │
│  .set() │      │         │      │          │
│ Update  │      │         │      │          │
└─────────┘      └─────────┘      └──────────┘
```

---

## 5. Kesimpulan & Lanjutan

**Yang Sudah Dicapai di Tahap 1:**
✅ Sync sekarang menerima data sebagai argument (tidak akses User langsung)
✅ Constructor untuk rootUrl yang fleksibel
✅ `fetch()` return `AxiosPromise` dengan parameter `id`
✅ `save()` return `AxiosPromise` dengan parameter `data`
✅ Delegation pattern lebih jelas: Sync request, User handle

**Persiapan untuk Tahap 2:**
- Saat ini masih hardcoded `UserProps`
- Tahap berikutnya: Ganti `UserProps` dengan generic type `T`
- Akan muncul error yang menarik saat convert ke generic

**Instruktur:**
> "So let's take a quick pause right here. The next video, we're going to turn this into a generic class. And when we do so, we're going to see a couple of really interesting errors appear here."

---

## Ringkasan Singkat

Video ini adalah **Tahap 1** dari refactoring Sync ke Generic Class. Instruktur menggunakan strategi dua tahap untuk memisahkan kompleksitas. Di tahap ini, Sync diubah untuk menerima data sebagai argument (dengan hardcoded `UserProps`), menambahkan constructor untuk `rootUrl`, dan mengubah `fetch` & `save` agar return `AxiosPromise` sehingga User bisa handle response. Delegation pattern berubah: Sync sekarang hanya bertanggung jawab membuat request, sedangkan User yang bertanggung jawab menangani response. Tahap berikutnya akan mengganti `UserProps` dengan generic type `T`.
