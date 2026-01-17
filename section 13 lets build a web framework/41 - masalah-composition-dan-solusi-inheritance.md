# Masalah Composition dan Solusi Inheritance

## 1. Inti Pembahasan (TL;DR)

Setelah implementasi composition pada class `User`, instruktur menemukan tiga masalah besar: (1) Property `events`, `sync`, dan `attributes` masih public yang seharusnya private, (2) Ketiga class tersebut di-hardcode sehingga tidak bisa diganti dengan implementasi lain, dan (3) Semua fungsi berguna di `User` sulit digunakan kembali untuk model lain seperti `BlogPost` atau `Image`. Solusinya adalah beralih dari **Composition** ke **Inheritance** - di mana class `User` akan meng-extend class `Model` baru yang berisi semua fungsi reusable, sehingga kita bisa menambahkan behavior kustom tanpa masalah syntax yang membingungkan.

## 2. Visualisasi Konsep

### Tabel Perbandingan: Masalah saat ini vs Solusi yang diusulkan

| Aspek | Masalah saat ini (Composition) | Solusi Usulan (Inheritance) |
|-------|-------------------------------|----------------------------|
| **Akses Property** | `user.events`, `user.sync`, `user.attributes` (public) | Properti akan diproteksi, akses lewat methods |
| **Hardcoded References** | Tidak bisa swap `sync` dengan implementasi lain (misal: local storage) | Bisa swap implementation dengan interface |
| **Type Definition** | Menggunakan class concrete (Eventing, Sync, Attributes) | Akan menggunakan interface untuk fleksibilitas |
| **Code Reuse** | Semua methods di `User` harus ditulis ulang untuk `BlogPost` | Class `Model` berisi methods reusable, di-extend oleh semua model |
| **Syntax Inconsistency** | `user.model.get('name')` vs `user.fullName()` (membingungkan) | `user.get('name')` vs `user.fullName()` (konsisten) |

### Diagram Struktur: Composition vs Inheritance

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    APPROACH SAAT INI (COMPOSITION)                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Class User                                                             │
│  ├── events: Eventing (HARDCODED - public ❌)                          │
│  ├── sync: Sync (HARDCODED - public ❌)                                │
│  ├── attributes: Attributes (HARDCODED - public ❌)                    │
│  ├── get()      [delegation to attributes]                             │
│  ├── set()      [delegation to attributes]                             │
│  ├── on()       [delegation to events]                                 │
│  ├── trigger()  [delegation to events]                                 │
│  ├── fetch()    [delegation to sync]                                   │
│  └── save()     [delegation to sync]                                   │
│                                                                         │
│  MASALAH:                                                               │
│  • Tidak reusable untuk BlogPost, Image, dll                           │
│  • Syntax jadi aneh: user.model.get() vs user.fullName()               │
│  • Harus rewrite semua delegation methods untuk setiap model baru       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│                 SOLUSI USULAN (INHERITANCE)                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Class Model (Base Class - REUSABLE ♻️)                                │
│  ├── events: EventingInterface (bisa di-swap)                         │
│  ├── sync: SyncInterface (bisa di-swap)                               │
│  ├── attributes: AttributesInterface (bisa di-swap)                   │
│  ├── get()                                                             │
│  ├── set()                                                             │
│  ├── on()                                                              │
│  ├── trigger()                                                         │
│  ├── fetch()                                                           │
│  └── save()                                                            │
│                    ▲                                                    │
│                    │ extends                                            │
│  ┌─────────────────┴─────────────────┐                                │
│  │                                   │                                │
│  Class User                   Class BlogPost                          │
│  ├── firstName                 ├── title                              │
│  ├── lastName                  ├── content                             │
│  ├── fullName() [CUSTOM]       ├── excerpt() [CUSTOM]                  │
│  └── isAdmin() [CUSTOM]        └── isPublished() [CUSTOM]              │
│                                                                   │
│  KEUNTUNGAN:                                                           │
│  • User dan BlogPost dapat semua methods dari Model                    │
│  • Syntax konsisten: user.get() dan user.fullName()                    │
│  • Mudah tambahkan behavior kustom per model                           │
│  • Tidak perlu delegation methods berulang                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Masalah #1: Public Properties yang Seharusnya Private

Saat ini, class `User` memiliki tiga nested properties yang semuanya menggunakan modifier `public`:
- `events`: instance dari class `Eventing`
- `sync`: instance dari class `Sync`
- `attributes`: instance dari class `Attributes`

Ini adalah masalah karena developer lain bisa langsung mengakses:
```typescript
user.events.trigger('change')  // Mereka seharusnya pakai user.trigger()
user.sync.fetch()              // Mereka seharusnya pakai user.fetch()
user.attributes.get('name')    // Mereka seharusnya pakai user.get()
```

**Solusi:** Ubah modifier jadi `private` dan paksa semua interaksi lewat methods yang sudah disediakan (`get`, `set`, `on`, `trigger`, `fetch`, `save`).

### Masalah #2: Hardcoded Object References

Ketiga properties di atas di-hardcode langsung ke concrete class:
```typescript
class User {
  events = new Eventing();      // HARDCODED ❌
  sync = new Sync(...);         // HARDCODED ❌
  attributes = new Attributes(...); // HARDCODED ❌
}
```

Ini masalah karena:
1. **Tidak bisa swap `Eventing`** - tapi ini oke, kita mungkin tidak perlu ganti
2. **Tidak bisa swap `Attributes`** - ini juga mungkin oke
3. **Tidak bisa swap `Sync`** - ini BESAR MASALAH! ❌

**Contoh use case:** Saat ini `Sync` selalu kirim request ke API. Bagaimana jika kita ingin versi yang sync ke **localStorage** saja? Atau sync ke **database** lain? Kita terkunci karena hardcoded.

### Masalah #3: Class Definition vs Interface

Tipe dari properties saat ini adalah concrete class:
```typescript
events: Eventing;      // Class konkret ❌
sync: Sync;            // Class konkret ❌
attributes: Attributes; // Class konkret ❌
```

Jika kita mau bisa swap implementations, kita butuh **interfaces**:
```typescript
events: IEventing;      // Interface ✅
sync: ISync;            // Interface ✅
attributes: IAttributes; // Interface ✅
```

Tapi instruktur bilang: "Kalau tetap hardcoded, nggak perlu interface. Tapi kalau mau bisa swap, WAJIB pakai interface."

### Masalah #4: Code Reuse untuk Framework

Ini masalah TERBESAR. Kita sedang buat **framework**, bukan cuma aplikasi user management.

Bayangkan jika kita punya model lain:
```typescript
class BlogPost {
  // Harus tulis ulang SEMUA methods?? 🤯
  events = new Eventing();
  sync = new Sync(...);
  attributes = new Attributes(...);
  get() { return this.attributes.get(...); }
  set() { this.attributes.set(...); }
  on() { this.events.on(...); }
  trigger() { this.events.trigger(...); }
  fetch() { this.sync.fetch(); }
  save() { this.sync.save(); }
  
  // BlogPost specific
  title: string;
  content: string;
  excerpt() { ... }
}
```

DAN KITA HARUS LAKUKAN INI UNTUK SETIAP MODEL BARU! ❌❌❌

### Solusi #1: Composition dengan "Model" Class (DITOLAK)

Instruktur mempertimbangkan approach ini:

```typescript
class Model {
  // Pindahkan semua methods ke sini
  events = new Eventing();
  sync = new Sync(...);
  attributes = new Attributes(...);
  get() { ... }
  set() { ... }
  on() { ... }
  trigger() { ... }
  fetch() { ... }
  save() { ... }
}

class User {
  model = new Model();  // Composition ✅
  
  // Custom methods
  fullName() {
    const fName = this.model.get('firstName');
    const lName = this.model.get('lastName');
    return `${fName} ${lName}`;
  }
  
  isAdmin() { ... }
}
```

**KEUNTUNGAN:**
✅ Mudah tambah custom methods ke `User` tanpa mengganggu `Model`
✅ `BlogPost`, `Image`, dll bisa juga pakai `Model`

**KERUGIAN BESAR:**
❌ Syntax jadi INKONSISTEN dan membingungkan:
   - `user.model.get('name')` - akses data lewat model
   - `user.fullName()` - akses method langsung
   - `user.isAdmin()` - method custom lain

Ini masalah besar karena developer harus ingat:
- "Data lewat `model.get()`"
- "Method custom langsung"

Dan kita akan KEMBALI ke masalah awal: harus tulis delegation methods lagi:
```typescript
class User {
  model = new Model();
  
  // Delegation lagi?? 🤮
  get(key) { return this.model.get(key); }
  set(key, value) { this.model.set(key, value); }
  // ... dan seterusnya
}
```

Atau biarkan orang akses `user.model` langsung - yang juga aneh.

### Solusi #2: Inheritance (DITERIMA ✅)

Instruktur memilih **inheritance** karena:
1. Syntax konsisten: semua methods di-level yang sama
2. Tidak perlu delegation methods berulang
3. Mudah tambah custom behavior

```typescript
class Model {
  // Semua reusable methods di sini
  get() { ... }
  set() { ... }
  on() { ... }
  trigger() { ... }
  fetch() { ... }
  save() { ... }
}

class User extends Model {
  // Custom behavior
  fullName() {
    const fName = this.get('firstName'); // Langsung pakai this.get()!
    const lName = this.get('lastName');
    return `${fName} ${lName}`;
  }
  
  isAdmin() { ... }
}

class BlogPost extends Model {
  // Custom behavior untuk blog
  excerpt() { ... }
  isPublished() { ... }
}
```

**KEUNTUNGAN:**
✅ Syntax KONSISTEN: `user.get()`, `user.fullName()`, `user.isAdmin()`
✅ Tidak perlu delegation methods
✅ Code reuse maksimal
✅ Mudah extend untuk model baru

### Catatan Penting: Composition vs Inheritance

Instruktur menekankan: **Jangan fanatik!**

> "You don't always have to use composition 100% at a time, just as you don't always have to use inheritance. It's all about using the right tool in the right situation."

- Composition FANTASTIS untuk reusable classes umum
- Tapi untuk custom class dengan behavior spesifik, **inheritance lebih cocok**

Di kasus ini, inheritance adalah solusi yang tepat.

## 4. Bedah Kode & Error

### Kode saat ini (belum di-refactor):

```typescript
class User {
  // PROBLEM: Public properties
  public events = new Eventing();      
  public sync = new Sync<UserAttributes>(this);  
  public attributes = new Attributes<UserAttributes>({});
  
  // Delegation methods (banyak sekali!)
  on(eventName: string, callback: Callback): void {
    this.events.on(eventName, callback);
  }
  
  trigger(eventName: string): void {
    this.events.trigger(eventName);
  }
  
  get<K extends keyof UserAttributes>(key: K): UserAttributes[K] {
    return this.attributes.get(key);
  }
  
  set(update: UserAttributes): void {
    this.attributes.set(update);
    this.events.trigger('change');
  }
  
  fetch(): void {
    this.sync.fetch();
  }
  
  save(): void {
    this.sync.save();
  }
}
```

### Yang akan di-refactor (rencana):

```typescript
// Base class dengan semua reusable logic
class Model<T extends HasId> {
  // Akan di-refactor di video berikutnya!
  events = new Eventing();
  sync = new Sync<T>(this);
  attributes = new Attributes<T>({});
  
  on(eventName: string, callback: Callback): void {
    this.events.on(eventName, callback);
  }
  
  trigger(eventName: string): void {
    this.events.trigger(eventName);
  }
  
  get<K extends keyof T>(key: K): T[K] {
    return this.attributes.get(key);
  }
  
  set(update: T): void {
    this.attributes.set(update);
    this.events.trigger('change');
  }
  
  fetch(): void {
    this.sync.fetch();
  }
  
  save(): void {
    this.sync.save();
  }
}

// User jauh lebih simple!
class User extends Model<UserAttributes> {
  // Custom methods untuk User
  fullName(): string {
    const fName = this.get('firstName');
    const lName = this.get('lastName');
    return `${fName} ${lName}`;
  }
  
  isAdmin(): boolean {
    return this.get('role') === 'admin';
  }
}

// BlogPost juga simple!
class BlogPost extends Model<PostAttributes> {
  excerpt(length: number = 100): string {
    const content = this.get('content');
    return content.substring(0, length) + '...';
  }
  
  isPublished(): boolean {
    return this.get('status') === 'published';
  }
}
```

### Apa yang akan terjadi di video berikutnya?

Instruktur akan:
1. **Ekstrak** semua methods dari `User` ke class `Model` baru
2. **Setup inheritance**: `class User extends Model`
3. **Tambah custom behavior** di `User` yang terpisah dari model lain
4. **Buat model-model lain** (`BlogPost`, `Image`, dll) yang juga extends `Model`

## Ringkasan

| Masalah | Solusi |
|---------|--------|
| Public properties | Ubah ke private |
| Hardcoded references | Gunakan interface |
| Tidak reusable | Extract ke class `Model` |
| Syntax inconsistency | Pakai **inheritance** |

**Key Takeaway:** Composition itu hebat, tapi inheritance lebih cocok untuk kasus framework dimana kita butuh:
- Syntax yang konsisten
- Code reuse maksimal
- Kemudahan menambah custom behavior

---

*Video ini adalah transisi penting dari composition-based approach ke inheritance-based approach untuk membangun web framework yang reusable.*
