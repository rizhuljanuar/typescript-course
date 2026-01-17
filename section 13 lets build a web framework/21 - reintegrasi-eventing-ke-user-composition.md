# Reintegrasi Eventing ke User - Composition Pattern

## 1. Inti Pembahasan (TL;DR)

Video ini menjelaskan cara mengintegrasikan kembali modul **Eventing** yang sudah diekstrak ke dalam kelas **User** menggunakan composition pattern. Instruktur memutuskan untuk **hard-code** Eventing langsung ke dalam User (tanpa interface) karena Eventing dianggap sebagai modul internal yang tidak perlu diabstraksi. Hasil akhirnya: User sekarang memiliki properti `events` yang berisi instance dari Eventing, tetapi cara memanggilnya menjadi sedikit lebih verbose (`user.events.on` bukan `user.on`).

---

## 2. Visualisasi Konsep (Composition Pattern)

### Sebelum vs Sesudah Integrasi Eventing

| Aspek | Sebelumnya (Metode Langsung di User) | Sesudahnya (Composition Pattern) |
|-------|-------------------------------------|----------------------------------|
| **Pemanggilan Event** | `user.on('change', callback)` | `user.events.on('change', callback)` |
| **Trigger Event** | `user.trigger('change')` | `user.events.trigger('change')` |
| **Struktur Kode** | Metode event langsung di dalam User | Eventing sebagai modul terpisah yang di-compose |
| **Kelebihan** | Lebih singkat | Eventing bisa dipakai ulang di class lain |
| **Kekurangan** | Tidak reusable | Sedikit lebih verbose |

### Diagram Struktur User dengan Eventing

```
┌─────────────────────────────────────────┐
│           Class User                    │
├─────────────────────────────────────────┤
│ Properties:                             │
│  - data: { [key: string]: any }        │
│  - events: Eventing  ← COMPOSITION     │
├─────────────────────────────────────────┤
│ Methods:                                │
│  - get(key: string)                    │
│  - set(key: string, value: any)        │
│                                         │
│  (via events) ← Akses melalui properti │
│    - on(eventName: string, callback)   │
│    - trigger(eventName: string)        │
└─────────────────────────────────────────┘
           │
           │ composition (has-a relationship)
           ▼
┌─────────────────────────────────────────┐
│        Class Eventing                   │
├─────────────────────────────────────────┤
│ Properties:                             │
│  - events: { [key: string]: Callback[] }│
├─────────────────────────────────────────┤
│ Methods:                                │
│  - on(eventName: string, callback)      │
│  - trigger(eventName: string)           │
└─────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### **Konsep A: Hard-Coding Eventing ke User**

Instruktur memutuskan untuk **hard-code** Eventing langsung ke dalam kelas User, bukan menggunakan dependency injection seperti yang dilakukan pada `MatchReader` sebelumnya.

**Alasannya:**
- Karena Eventing akan selalu ada di User (tidak perlu diganti dengan modul lain)
- Tidak perlu membuat interface seperti `DataReader` karena tidak ada variasi implementasi
- Lebih sederhana untuk kasus ini

### **Konsep B: Implementasi Integrasi**

Langkah-langkah yang dilakukan instruktur:

1. **Import Eventing**
   ```typescript
   import { Eventing } from './Eventing';
   ```

2. **Menambahkan Properti Events di User**
   - Membuat properti `public events` dengan tipe `Eventing`
   - Meng-assign instance baru dari Eventing

3. **Penggunaan di Index**
   - Memanggil event dengan syntax: `user.events.on()`
   - Trigger event dengan: `user.events.trigger()`

### **Konsep C: Trade-off Composition Pattern**

Instruktur menunjukkan bahwa composition pattern memiliki **kekurangan kecil**:

**Masalah:**
- Sebelumnya: `user.on('change', callback)` → lebih singkat
- Sekarang: `user.events.on('change', callback)` → lebih verbose karena harus akses properti nested

**Catatan Instruktur:**
- Ini sedikit "awkward" dan kurang helpful
- Tapi instruktur akan menunjukkan cara mengatasi ini nanti
- Untuk saat ini, ini adalah trade-off yang bisa diterima

---

## 4. Bedah Kode & Implementasi

### **File: User.ts**

```typescript
// Import kelas Eventing
import { Eventing } from './Eventing';

export class User {
  // Properti data untuk menyimpan user attributes
  public data: { [key: string]: any };

  // COMPOSITION: User memiliki (has-a) Eventing
  public events: Eventing;

  constructor(data: { [key: string]: any }) {
    this.data = data;

    // Inisialisasi Eventing saat User dibuat
    this.events = new Eventing();
  }

  // Metode getter/setter lainnya...
}
```

**Penjelasan:**
- `public events: Eventing` → Mendefinisikan properti events dengan tipe Eventing
- `this.events = new Eventing()` → Membuat instance baru dari Eventing
- Tidak perlu interface karena hard-coded implementation

### **File: index.ts (Testing)**

```typescript
// Membuat instance User
const user = new User({ id: 1, name: 'Budi', age: 25 });

// Mendaftarkan event listener
// CATATAN: Sekarang harus melalui .events
user.events.on('change', () => {
  console.log('Change detected!');
});

// Trigger event
// CATATAN: Juga melalui .events
user.events.trigger('change');

// Output di console: "Change detected!"
```

**Perbandingan Syntax:**

```typescript
// ❌ Cara LAMA (tidak berlaku lagi)
user.on('change', callback);
user.trigger('change');

// ✅ Cara BARU (dengan composition)
user.events.on('change', callback);
user.events.trigger('change');
```

### **Hasil Testing di Browser Console:**

Sesuai video, setelah dijalankan di browser:
- Event berhasil ter-register
- Trigger berhasil memanggil callback
- Output console menampilkan: "Change detected!"

---

## 5. Kesimpulan & Lanjutan

**Yang Sudah Dicapai:**
✅ Eventing berhasil di-integrasikan ke User dengan composition pattern
✅ Event system berfungsi dengan baik
✅ Kode lebih modular dan Eventing bisa digunakan di class lain

**Catatan Penting:**
- Trade-off: syntax menjadi sedikit lebih verbose (`user.events.on`)
- Instruktur akan menunjukkan solusi untuk mengatasi ini di sesi berikutnya
- Hard-coding dipilih karena tidak perlu fleksibilitas untuk saat ini

**Langkah Selanjutnya:**
- Video berikutnya akan mengekstrak **bit of functionality kedua** dari User
- Akan membuat class terpisah untuk menggunakan composition pattern lebih lanjut

---

## Ringkasan Singkat

User sekarang menggunakan composition pattern dengan memiliki properti `events` yang berisi instance dari kelas `Eventing`. Integrasi dilakukan dengan hard-coded (tanpa interface) karena Eventing adalah modul internal yang spesifik untuk User. Trade-off-nya adalah syntax pemanggilan menjadi sedikit lebih verbose (`user.events.on` dibanding `user.on`), tapi ini akan diatasi di video berikutnya.
