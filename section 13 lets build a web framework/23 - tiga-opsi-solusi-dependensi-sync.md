# Tiga Opsi Solusi Dependensi Sync - Generic Class Approach

## 1. Inti Pembahasan (TL;DR)

Video ini menjelaskan **tiga opsi solusi** untuk masalah dependensi antara Sync dan User. **Opsi 1** (pass data sebagai argument) terlalu spesifik dan tidak reusable. **Opsi 2** (interface Serializable/Deserializable) lebih baik tapi kehilangan type safety. **Opsi 3** (Generic Class) adalah solusi terbaik - Sync menjadi kelas generik yang bisa digunakan untuk berbagai tipe data dengan tetap mempertahankan type safety penuh. Instruktur memilih **Opsi 3** karena paling fleksibel dan aman secara tipe, meskipun implementasinya paling rumit.

---

## 2. Visualisasi Konsep (Tiga Opsi Solusi)

### Opsi 1: Pass Data sebagai Argument

```
┌─────────────────────────────────────────────────────────────────┐
│              OPSI 1: PASS DATA SEBAGAI ARGUMENT                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  IMPLEMENTATION:                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  class Sync {                                           │   │
│  │    save(id: number, data: UserProps): void {           │   │
│  │      axios.put(`${url}/${id}`, data);                  │   │
│  │    }                                                    │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  USAGE:                                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  class User {                                           │   │
│  │    sync: Sync;                                          │   │
│  │                                                          │   │
│  │    save() {                                             │   │
│  │      // Pass semua data manual                          │   │
│  │      this.sync.save(                                    │   │
│  │        this.data.id,                                    │   │
│  │        { name: this.data.name, age: this.data.age }     │   │
│  │      );                                                 │   │
│  │    }                                                    │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ❌ PROBLEMS:                                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • Sync HANYA bisa untuk User (type UserProps)         │   │
│  │  • Butuh class Sync berbeda untuk setiap tipe data     │   │
│  │  • Tidak reusable untuk BlogPost, Comment, dll         │   │
│  │  • Manual pass semua data setiap call save()           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Opsi 2: Interface Serializable & Deserializable

```
┌─────────────────────────────────────────────────────────────────┐
│         OPSI 2: INTERFACE SERIALIZABLE & DESERIALIZABLE           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  KONSEP:                                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • Serialize   = Object → JSON (untuk simpan)          │   │
│  │  • Deserialize = JSON → Object (untuk load)            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  IMPLEMENTATION:                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  interface Serializable {                               │   │
│  │    serialize(): { [key: string]: any };  ← Vague type   │   │
│  │  }                                                      │   │
│  │                                                          │   │
│  │  interface Deserializable {                             │   │
│  │    deserialize(data: any): void;  ← Vague type         │   │
│  │  }                                                      │   │
│  │                                                          │   │
│  │  class Sync {                                           │   │
│  │    save(id: number, data: Serializable): void {        │   │
│  │      const json = data.serialize();                     │   │
│  │      axios.put(`${url}/${id}`, json);                   │   │
│  │    }                                                    │   │
│  │                                                          │   │
│  │    fetch(id: number): Promise<any> {                   │   │
│  │      // return data untuk deserialize                   │   │
│  │    }                                                    │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  USAGE:                                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  class User implements Serializable, Deserializable {   │   │
│  │    serialize() {                                        │   │
│  │      return { name: this.data.name, age: this.data.age };│   │
│  │    }                                                     │   │
│  │                                                          │   │
│  │    deserialize(data: any) {                             │   │
│  │      this.data = data;  // Manual parsing               │   │
│  │    }                                                     │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ⚠️ TRADE-OFFS:                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ✅ Reusable untuk berbagai class                      │   │
│  │  ❌ KEHILANGAN TYPE SAFETY (any, any, any)             │   │
│  │  ❌ Tidak tahu properti apa yang ada di object         │   │
│  │  ❌ TypeScript tidak bisa help dengan autocomplete     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Opsi 3: Generic Class (SOLUSI TERBAIK) ✅

```
┌─────────────────────────────────────────────────────────────────┐
│              OPSI 3: GENERIC CLASS (SOLUSI TERBAIK)              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  IMPLEMENTATION:                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  class Sync<T> {  ← GENERIC CLASS                      │   │
│  │    save(id: number, data: T): void {  ← Type T         │   │
│  │      axios.put(`${url}/${id}`, data);  ← Type safety!  │   │
│  │    }                                                    │   │
│  │                                                          │   │
│  │    fetch(id: number): Promise<T> {  ← Return type T    │   │
│  │      return axios.get(`${url}/${id}`);                  │   │
│  │    }                                                    │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  USAGE DI USER:                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  class User {                                           │   │
│  │    // Sync dengan type UserProps                        │   │
│  │    public sync: Sync<UserProps>;                        │   │
│  │                                                          │   │
│  │    save() {                                             │   │
│  │      // TypeScript tahu exact type!                    │   │
│  │      this.sync.save(this.data.id, this.data);          │   │
│  │      //           ^^^ UserProps, bukan any             │   │
│  │    }                                                    │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  USAGE DI BLOGPOST:                                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  class BlogPost {                                       │   │
│  │    // Sync dengan type BlogPostProps                   │   │
│  │    public sync: Sync<BlogPostProps>;                    │   │
│  │                                                          │   │
│  │    save() {                                             │   │
│  │      // Beda type, tapi pakai class Sync yang sama!    │   │
│  │      this.sync.save(this.data.id, this.data);          │   │
│  │      //           ^^^ BlogPostProps, bukan any         │   │
│  │    }                                                    │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ✅ KELEBIHAN:                                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ✅ FULL TYPE SAFETY (tau exact properties)            │   │
│  │  ✅ Reusable untuk SEMUA class (User, BlogPost, dll)   │   │
│  │  ✅ TypeScript autocomplete works perfectly            │   │
│  │  ✅ Satu class Sync untuk semua kebutuhan              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ⚠️ TANTANGAN:                                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • Lebih rumit untuk diimplementasikan                  │   │
│  │  • Perlu paham Generic secara mendalam                  │   │
│  │  • Fetch harus return Promise<T>                        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Perbandingan Tiga Opsi

| Aspect | Opsi 1: Pass Data | Opsi 2: Interface | Opsi 3: Generic |
|--------|-------------------|-------------------|-----------------|
| **Type Safety** | ✅ Full | ❌ Hilang (any) | ✅ Full |
| **Reusability** | ❌ Hanya User | ✅ Semua class | ✅ Semua class |
| **Kompleksitas** | Low | Medium | High |
| **Autocomplete** | ✅ Works | ❌ Limited | ✅ Works |
| **Skalabilitas** | ❌ Buruk | ✅ Good | ✅ Best |
| **Pilihan Instruktur** | ❌ | ❌ | ✅ **TERBAIK** |

---

## 3. Penjelasan Detail (Step-by-Step)

### **Konsep Utama: Delegation Pattern**

Sebelum masuk ke opsi, instruktur menjelaskan konsep **delegation** dalam composition:

```
User menerima request → User DELEGASIKAN ke Sync → Sync kerjakan
     (save)                    (lakukan save)           (API call)
```

**Alur Delegation:**
1. User menerima panggilan `save()`
2. User tidak bertanggung jawab langsung
3. User delegate ke `this.sync.save()`
4. Sync mengambil data dan simpan ke API

---

### **OPSI 1: Pass Data sebagai Argument**

**Cara Kerja:**
- User melempar semua data sebagai argument ke Sync
- Sync menerima data dengan type spesifik (UserProps)

**Kode:**
```typescript
class Sync {
  save(id: number, data: UserProps): void {
    axios.put(`${url}/${id}`, data);
  }
}

class User {
  sync: Sync;

  save() {
    // Manual pass semua data
    this.sync.save(
      this.data.id,
      { name: this.data.name, age: this.data.age }
    );
  }
}
```

**Masalah Besar:**
❌ Sync **hanya bisa** untuk User (type UserProps hardcoded)
❌ Butuh class Sync berbeda untuk BlogPost, Comment, dll
❌ Tidak reusable

**Instruktur:** "Class sync will now be configured to only work with class user."

---

### **OPSI 2: Interface Serializable & Deserializable**

**Dua Konsep Penting:**

1. **Serialize** = Object → JSON (untuk simpan)
   - Mengambil data dari object
   - Convert ke format yang bisa disimpan
   - Biasanya ke JSON

2. **Deserialize** = JSON → Object (untuk load)
   - Mengambil JSON dari server
   - Parse dan restore ke object
   - Mengisi properti object

**Cara Kerja:**
- Buat interface `Serializable` dan `Deserializable`
- User harus implement kedua interface ini
- Sync memanggil `serialize()` dan `deserialize()`

**Kode:**
```typescript
interface Serializable {
  serialize(): { [key: string]: any };  // ← Vague type!
}

interface Deserializable {
  deserialize(data: any): void;  // ← Vague type!
}

class Sync {
  save(id: number, data: Serializable): void {
    const json = data.serialize();  // Panggil serialize
    axios.put(`${url}/${id}`, json);
  }

  fetch(id: number, data: Deserializable): void {
    axios.get(`${url}/${id}`)
      .then(response => {
        data.deserialize(response.data);  // Panggil deserialize
      });
  }
}

class User implements Serializable, Deserializable {
  serialize() {
    // Manual convert object ke JSON
    return {
      name: this.data.name,
      age: this.data.age
    };
  }

  deserialize(json: any) {
    // Manual parse JSON ke object
    this.data = {
      id: json.id,
      name: json.name,
      age: json.age
    };
  }
}
```

**Kelebihan:**
✅ Sync bisa dipakai untuk class lain (BlogPost, Comment, dll)

**Kekurangan Besar:**
❌ **KEHILANGAN TYPE SAFETY**
❌ `serialize()` return `{ [key: string]: any }` → tidak spesifik
❌ `deserialize(data: any)` → tidak spesifik
❌ TypeScript tidak bisa bantu autocomplete

**Instruktur:** "We lose out on some type safety here. We are not fully describing the types of information that are flowing around our app."

---

### **OPSI 3: Generic Class (SOLUSI TERBAIK)** ✅

**Konsep Generic:**
- Mengubah type menjadi seperti "function argument"
- Type `T` mengalir ke seluruh class
- Bisa dikustomisasi saat penggunaan

**Cara Kerja:**
- Sync menjadi `Sync<T>` (generic class)
- `T` ditentukan saat Sync digunakan
- Type safety penuh terjaga

**Kode:**
```typescript
// Definisi Generic Class
class Sync<T> {
  // T mengalir ke seluruh class
  save(id: number, data: T): void {
    axios.put(`${url}/${id}`, data);
  }

  fetch(id: number): Promise<T> {
    return axios.get(`${url}/${id}`);
  }
}

// Penggunaan di User
class User {
  // T = UserProps
  public sync: Sync<UserProps>;

  constructor() {
    // Sync dikustomisasi untuk UserProps
    this.sync = new Sync<UserProps>();
  }

  save() {
    // TypeScript tahu exact type: UserProps
    this.sync.save(this.data.id, this.data);
    //                             ^^^ UserProps, bukan any!
  }
}

// Penggunaan di BlogPost
class BlogPost {
  // T = BlogPostProps (BEDA TYPE!)
  public sync: Sync<BlogPostProps>;

  constructor() {
    // Sync dikustomisasi untuk BlogPostProps
    this.sync = new Sync<BlogPostProps>();
  }

  save() {
    // TypeScript tahu exact type: BlogPostProps
    this.sync.save(this.data.id, this.data);
    //                             ^^^ BlogPostProps, bukan any!
  }
}
```

**Kelebihan Besar:**
✅ **FULL TYPE SAFETY** - TypeScript tahu exact properties
✅ **Reusable** - Satu class Sync untuk SEMUA tipe data
✅ **Autocomplete** - TypeScript bantu sepenuhnya
✅ **Scalable** - Mudah tambah tipe data baru

**Tantangan:**
⚠️ Lebih rumit untuk diimplementasikan
⚠️ Perlu paham Generic secara mendalam
⚠️ Fetch harus return `Promise<T>` → agak kompleks

**Instruktur:** "This is probably the most appropriate solution, but we're definitely going to have to learn a lot more about generics along the way to really make this thing work."

---

## 4. Bedah Kode & Implementasi

### **Flowchart Pengambilan Keputusan**

```
┌─────────────────────────────────────────┐
│  MASALAH: Sync butuh akses ke User      │
└─────────────────┬───────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────┐
│  APA SOLUSINYA?                         │
└─────────────────┬───────────────────────┘
                  │
        ┌─────────┴─────────┐
        │                   │
        ▼                   ▼
┌───────────────┐   ┌───────────────┐
│  Opsi 1       │   │  Opsi 2       │
│  Pass Data    │   │  Interface    │
│  ❌ Tidak     │   │  ⚠️ Kurang    │
│  Reusable     │   │  Type Safe    │
└───────┬───────┘   └───────┬───────┘
        │                   │
        └─────────┬─────────┘
                  │
                  ▼
        ┌─────────────────┐
        │   OPSI 3        │
        │   Generic       │
        │   ✅ TERBAIK!   │
        │   • Reusable    │
        │   • Type Safe   │
        │   • Scalable    │
        └─────────────────┘
```

### **Contoh Reusability dengan Generic**

```typescript
// SATU class Sync untuk SEMUA kebutuhan!

// 1. User
const userSync = new Sync<UserProps>();
userSync.save(1, { id: 1, name: 'Budi', age: 25 });
//                         ^^^ TypeScript validasi UserProps

// 2. BlogPost
const blogSync = new Sync<BlogPostProps>();
blogSync.save(1, { id: 1, title: 'Hello', content: 'World' });
//                         ^^^ TypeScript validasi BlogPostProps

// 3. Comment
const commentSync = new Sync<CommentProps>();
commentSync.save(1, { id: 1, text: 'Great post!', userId: 5 });
//                          ^^^ TypeScript validasi CommentProps
```

---

## 5. Kesimpulan & Lanjutan

**Keputusan Instruktur:**
✅ **Opsi 3 (Generic Class)** adalah solusi terbaik

**Alasan:**
1. Full type safety - TypeScript tahu exact properties
2. Fully reusable - Satu class untuk semua tipe data
3. Scalable - Mudah tambah tipe baru
4. Professional - Ini pola yang dipakai di library besar

**Tantangan ke Depan:**
- Perlu belajar Generic secara mendalam
- Implementasi Promise<T> untuk fetch
- Integrasi dengan kelas User

**Langkah Selanjutnya:**
Video berikutnya akan mulai **implementasi Generic Sync** secara detail.

---

## Ringkasan Singkat

Instruktur menampilkan **tiga opsi solusi** untuk masalah dependensi Sync-User. **Opsi 1** (pass data) tidak reusable. **Opsi 2** (interface Serializable) kehilangan type safety. **Opsi 3** (Generic Class) adalah solusi terbaik - Sync menjadi `Sync<T>` yang bisa dipakai untuk SEMUA tipe data dengan tetap mempertahankan type safety penuh. Generic class memungkinkan satu class Sync bekerja dengan User, BlogPost, Comment, dll, masing-masing dengan type yang berbeda dan TypeScript autocomplete yang sempurna.
