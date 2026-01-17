# Ekstraksi Sync dari User - Masalah Dependensi Timbal Balik

## 1. Inti Pembahasan (TL;DR)

Video ini memulai proses **ekstraksi fungsi Sync** (fetch dan save) dari kelas User menjadi modul terpisah bernama `Sync`. Berbeda dengan ekstraksi Eventing yang relatif mudah, ekstraksi Sync jauh lebih rumit karena **hubungan timbal balik** yang erat antara Sync dan User. Sync membutuhkan akses ke properti User (`this.set`, `this.get`, `this.data`), sementara User membutuhkan Sync untuk menyimpan dan mengambil data dari server. Video berhenti di titik di mana muncul banyak error dan instruktur akan menunjukkan diagram solusi di video berikutnya.

---

## 2. Visualisasi Konsep (Masalah Ekstraksi Sync)

### Perbandingan: Eventing vs Sync Ekstraksi

| Aspek | Ekstraksi Eventing | Ekstraksi Sync |
|-------|-------------------|----------------|
| **Kesulitan** | Mudah (cut & paste) | Sulit (banyak error) |
| **Dependensi ke User** | Tidak ada | Sangat erat |
| **Properti User yang Diakses** | Tidak ada | `this.set`, `this.get`, `this.data` |
| **Hubungan dengan User** | One-way (User pakai Eventing) | Two-way (saling butuh) |
| **Error setelah Cut & Paste** | Tidak ada | Banyak TypeScript errors |

### Diagram Masalah Dependensi

```
┌─────────────────────────────────────────────────────────────────┐
│              MASALAH EKSTRAKSI SYNC                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  SEBELUM DIEKSTRAK (di dalam User):                             │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  class User {                                           │   │
│  │    public data: { [key: string]: any };                 │   │
│  │                                                          │   │
│  │    get(key: string) { ... }                             │   │
│  │    set(key: string, value: any) { ... }                 │   │
│  │                                                          │   │
│  │    // Methods yang akan diekstrak                        │   │
│  │    fetch() {                                             │   │
│  │      // axios.get()                                      │   │
│  │      this.set('id', response.data.id);  ← Akses User    │   │
│  │    }                                                     │   │
│  │                                                          │   │
│  │    save() {                                              │   │
│  │      const data = { ... };                               │   │
│  │      if (this.get('id')) {                ← Akses User  │   │
│  │        axios.put(...)                                    │   │
│  │      } else {                                            │   │
│  │        axios.post(...)                                   │   │
│  │      }                                                   │   │
│  │    }                                                     │   │
│  │  }                                                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  SETELAH DIEKSTRAK (di dalam Sync):                             │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  class Sync {                                           │   │
│  │    fetch() {                                             │   │
│  │      // axios.get()                                      │   │
│  │      this.set('id', response.data.id);  ❌ ERROR!       │   │
│  │      //      ^^^ Property 'set' does not exist          │   │
│  │    }                                                     │   │
│  │                                                          │   │
│  │    save() {                                              │   │
│  │      const data = { ... };                               │   │
│  │      if (this.get('id')) {                ❌ ERROR!     │   │
│  │      //      ^^^ Property 'get' does not exist          │   │
│  │        axios.put(...)                                    │   │
│  │      } else {                                            │   │
│  │        axios.post(...)                                   │   │
│  │      }                                                   │   │
│  │    }                                                     │   │
│  │  }                                                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ❌ MASALAH:                                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • Sync tidak punya properti 'set', 'get', 'data'       │   │
│  │  • Properti tersebut ada di User, bukan di Sync         │   │
│  │  • Sync BUTUH User untuk bekerja                        │   │
│  │  • User BUTUH Sync untuk fetch & save                  │   │
│  │  → Hubungan TIMBAL BALIK (circular dependency)          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Diagram Hubungan Timbal Balik

```
┌─────────────────┐         BUTUH          ┌─────────────────┐
│   Class Sync    │ ◄────────────────────► │   Class User    │
├─────────────────┤                         ├─────────────────┤
│ • fetch()       │    BUTUH                │ • data          │
│ • save()        │                         │ • get()         │
│ • axios         │                         │ • set()         │
├─────────────────┤                         ├─────────────────┤
│ Membutuhkan:    │                         │ Membutuhkan:    │
│ • this.set()    │                         │ • sync.fetch()  │
│ • this.get()    │                         │ • sync.save()   │
│ • this.data     │                         │                 │
└─────────────────┘                         └─────────────────┘
        ↑                                            ↑
        │                                            │
        └──────────── CIRCULAR DEPENDENCY ────────────┘
                     (Saling membutuhkan)
```

---

## 3. Penjelasan Detail (Step-by-Step)

### **Langkah 1: Membuat File Sync.ts**

Instruktur membuat file baru di dalam `models/` directory:
- **File:** `Sync.ts`
- **Kelas:** `Sync` (di-export)
- **Tujuan:** Menampung logika fetch dan save yang diekstrak dari User

```typescript
// models/Sync.ts
export class Sync {
  // Akan diisi dengan fetch() dan save()
}
```

### **Langkah 2: Cut & Paste fetch() dari User ke Sync**

Instruktur memotong method `fetch()` dari User dan memindahkannya ke Sync:

**Yang Dipindahkan:**
```typescript
fetch(): void {
  axios.get(`${this.rootUrl}/${this.get('id')}`)
    .then((response: AxiosResponse) => {
      this.set('id', response.data.id);  // ❌ Error nanti
      // ... set properti lainnya
    });
}
```

### **Langkah 3: Cut & Paste save() dari User ke Sync**

Instruktur memotong method `save()` dari User dan memindahkannya ke Sync:

**Yang Dipindahkan:**
```typescript
save(): void {
  const id = this.get('id');  // ❌ Error nanti

  if (id) {
    // PUT request (update)
    axios.put(`${this.rootUrl}/${id}`, this.data);
  } else {
    // POST request (create)
    axios.post(this.rootUrl, this.data);
  }
}
```

### **Langkah 4: Memindahkan Import Axios**

Instruktur memindahkan import Axios dari User ke Sync:

```typescript
// DI USER (sebelumnya):
import axios, { AxiosResponse } from 'axios';

// DI SYNC (sekarang):
import axios, { AxiosResponse } from 'axios';
```

**Hasil:** Sekitar setengah error hilang (error terkait Axios).

### **Langkah 5: Error yang Muncul**

Setelah cut & paste, muncul **banyak error** di dalam Sync:

#### **Error 1: `this.set` tidak ada**
```typescript
this.set('id', response.data.id);
// ^^^ Property 'set' does not exist on type 'Sync'
```

#### **Error 2: `this.get` tidak ada**
```typescript
const id = this.get('id');
// ^^^ Property 'get' does not exist on type 'Sync'

if (this.get('id')) {
// ^^^ Property 'get' does not exist on type 'Sync'
```

#### **Error 3: `this.data` tidak ada**
```typescript
axios.post(this.rootUrl, this.data);
// ^^^ Property 'data' does not exist on type 'Sync'
```

### **Langkah 6: Analisis Masalah**

Instruktur menyadari bahwa:
1. **Tidak bisa cut & paste sederhana** seperti Eventing
2. Sync **membutuhkan akses** ke properti User: `set`, `get`, `data`
3. User **juga membutuhkan** Sync untuk bekerja
4. Ada **hubungan timbal balik** (circular dependency) yang erat

**Kesimpulan Instruktur:**
> "Class user cannot work correctly without sync and sync very clearly cannot work correctly without class user."

---

## 4. Bedah Kode & Error

### **File: Sync.ts (Setelah Ekstraksi - dengan Error)**

```typescript
import axios, { AxiosResponse } from 'axios';

export class Sync {
  // ❌ Error: rootUrl tidak didefinisikan di Sync
  // ❌ Error: Tidak ada constructor
  // ❌ Error: Tidak ada properti rootUrl

  fetch(): void {
    // ❌ Error: Property 'get' does not exist on type 'Sync'
    axios.get(`${this.rootUrl}/${this.get('id')}`)
      .then((response: AxiosResponse) => {
        // ❌ Error: Property 'set' does not exist on type 'Sync'
        this.set('id', response.data.id);
        this.set('name', response.data.name);
        this.set('age', response.data.age);
      });
  }

  save(): void {
    // ❌ Error: Property 'get' does not exist on type 'Sync'
    const id = this.get('id');

    if (id) {
      // ❌ Error: Property 'data' does not exist on type 'Sync'
      axios.put(`${this.rootUrl}/${id}`, this.data);
    } else {
      // ❌ Error: Property 'data' does not exist on type 'Sync'
      axios.post(this.rootUrl, this.data);
    }
  }
}
```

### **Daftar Lengkap Error di Sync:**

| Baris Kode | Error | Penyebab |
|-----------|-------|----------|
| `this.get('id')` | Property 'get' does not exist | Method `get` ada di User, bukan Sync |
| `this.set('id', ...)` | Property 'set' does not exist | Method `set` ada di User, bukan Sync |
| `this.data` | Property 'data' does not exist | Property `data` ada di User, bukan Sync |
| `this.rootUrl` | Property 'rootUrl' does not exist | Property `rootUrl` ada di User, bukan Sync |

### **File: User.ts (Setelah Ekstraksi - Kosong)**

```typescript
import { Eventing } from './Eventing';

export class User {
  public data: { [key: string]: any };
  public events: Eventing;
  // ❌ Sync belum di-integrasikan

  constructor(data: { [key: string]: any }) {
    this.data = data;
    this.events = new Eventing();
  }

  get(key: string): any {
    return this.data[key];
  }

  set(key: string, value: any): void {
    this.data[key] = value;
  }

  // ❌ fetch() dan save() sudah dipindahkan ke Sync
  // Tapi User masih butuh Sync untuk bekerja!
}
```

---

## 5. Kesimpulan & Lanjutan

**Yang Sudah Dicoba:**
✅ Membuat file `Sync.ts` baru
✅ Cut & paste `fetch()` dan `save()` dari User ke Sync
✅ Memindahkan import Axios ke Sync

**Masalah yang Ditemukan:**
❌ Sync tidak bisa berjalan sendiri karena butuh `this.set`, `this.get`, `this.data`
❌ User juga butuh Sync untuk fetch dan save
❌ Terjadi **circular dependency** yang erat

**Perbedaan dengan Eventing:**
| Aspect | Eventing | Sync |
|--------|----------|------|
| Kemandirian | ✅ Bisa berjalan sendiri | ❌ Butuh User |
| Dependensi ke User | Tidak ada | Sangat erat |
| Ekstraksi | Mudah (cut & paste) | Sulit (butuh desain khusus) |

**Langkah Selanjutnya (Video Berikutnya):**
Instruktur akan menunjukkan **diagram opsi-opsi** untuk menyelesaikan hubungan antara Sync dan User, agar kedua kelas bisa bekerja sama dengan baik.

---

## Ringkasan Singkat

Ekstraksi Sync dari User jauh lebih rumit dibanding Eventing karena Sync memiliki **dependensi erat** ke User. Sync membutuhkan akses ke method `get()`, `set()`, dan property `data` milik User, sementara User juga membutuhkan Sync untuk fetch dan save. Setelah cut & paste, muncul banyak error karena `this.set`, `this.get`, dan `this.data` tidak dikenali di dalam kelas Sync. Instruktur akan memberikan solusi dengan diagram di video berikutnya.
