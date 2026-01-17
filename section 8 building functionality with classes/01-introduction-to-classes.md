# Introduction to Classes in TypeScript

## 1. Inti Pembahasan (TL;DR)
**Class** adalah sebuah blueprint (cetak biru) untuk membuat objek yang memiliki fields (nilai/properties) dan methods (fungsi). Dalam video ini, kita belajar dasar-dasar class: cara membuat blueprint class, mendefinisikan methods, dan membuat **instance** dari class tersebut menggunakan keyword `new`. Ini adalah topik terbesar terakhir sebelum kita mulai membuat aplikasi nyata.

---

## 2. Visualisasi Konsep (Class vs Instance)

### Perbedaan Blueprint (Class) vs Objek Nyata (Instance)

```
┌─────────────────────────────────────────────────────────────┐
│                    CLASS (BLUEPRINT)                        │
│                                                             │
│   class Vehicle {                                           │
│     drive() { ... }      →  Method/Fungsi                   │
│     honk() { ... }      →  Method/Fungsi                   │
│   }                                                        │
│                                                             │
│  Ini HANYA cetak biru! Belum ada objek nyata.              │
└─────────────────────────────────────────────────────────────┘
                          ↓
               Menggunakan keyword `new`
                          ↓
┌─────────────────────────────────────────────────────────────┐
│                  INSTANCE (OBJEK NYATA)                     │
│                                                             │
│   const vehicle = new Vehicle();                            │
│                                                             │
│   vehicle.drive()  →  Output: "Chugga, chugga"              │
│   vehicle.honk()   →  Output: "beep"                        │
│                                                             │
│  Ini adalah OBJEK NYATA yang bisa digunakan!                │
└─────────────────────────────────────────────────────────────┘
```

### Tabel Perbandingan Nama Konvensi

| Jenis | Penulisan | Contoh |
|-------|-----------|--------|
| **Class Definition** | Capital Letter (PascalCase) | `class Vehicle` |
| **Instance Variable** | Lowercase (camelCase) | `const vehicle` |

---

## 3. Penjelasan Detail (Step-by-Step)

### Apa itu Class?
- **Class** adalah blueprint atau model yang digunakan untuk membuat objek
- Objek yang dibuat dari class akan memiliki **fields** (nilai) dan **methods** (fungsi)
- **Fields** = nilai yang terpasang pada objek
- **Methods** = fungsi yang terpasang pada objek

### Alur Pembelajaran
Instruktur membagi pembahasan class menjadi 2 bagian:
1. **Bagian 1 (Video ini)**: Class dengan methods/fungsi
2. **Bagian 2 (Video berikutnya)**: Class dengan fields/nilai

### Syntax Dasar Class
1. Gunakan keyword `class` diikuti nama class
2. **WAJIB**: Nama class selalu diawali dengan **Huruf Kapital**
3. Di dalam class body, definisikan methods

### Membuat Instance
- Gunakan keyword `new` untuk membuat instance dari class
- Konvensi penamaan: instance menggunakan huruf kecil (meskipun nama class sama)
- Contoh: `const vehicle = new Vehicle()`

### Menjalankan Methods
- Setelah membuat instance, kita bisa mengakses semua methods di dalamnya
- Syntax: `namaInstance.namaMethod()`

---

## 4. Bedah Kode & Error

### Kode Pertama: Class dengan Method `drive`

```typescript
// Membuat blueprint class
class Vehicle {
  // Method: fungsi yang terpasang pada objek
  drive(): void {
    console.log("Chugga, chugga");
  }
}

// Membuat instance (objek nyata) dari class
const vehicle = new Vehicle();

// Memanggil method dari instance
vehicle.drive(); // Output: "Chugga, chugga"
```

**Penjelasan:**
- `class Vehicle` → Blueprint dengan nama kapital
- `drive(): void` → Method yang tidak menerima argumen dan tidak return nilai
- `new Vehicle()` → Membuat instance baru
- `vehicle.drive()` → Memanggil method dari instance (BUKAN langsung dari class)

### Kode Kedua: Menambah Method `honk`

```typescript
class Vehicle {
  drive(): void {
    console.log("Chugga, chugga");
  }

  // Method tambahan
  honk(): void {
    console.log("beep");
  }
}

const vehicle = new Vehicle();

vehicle.drive(); // Output: "Chugga, chugga"
vehicle.honk();  // Output: "beep"
```

**Penjelasan:**
- Satu class bisa memiliki **banyak methods**
- Setiap method dipanggil dengan syntax: `instance.methodName()`

### Cara Menjalankan Kode

```bash
# Di terminal, jalankan dengan node
node classes.ts
```

⚠️ **Catatan Penting dari Instruktur:**
- Kita TIDAK memanggil methods langsung dari class (contoh: `Vehicle.drive()` ❌)
- Kita HARUS membuat instance dulu, baru memanggil method dari instance tersebut
- Dengan normal methods, kita selalu menggunakan instance untuk memanggilnya

---

## Catatan Penting

📌 **Rules dari Transkrip:**
1. Nama class SELALU diawali huruf kapital: `class Vehicle`
2. Instance biasanya menggunakan huruf kecil: `const vehicle`
3. Class adalah blueprint, instance adalah objek nyata
4. Methods dipanggil dari instance, bukan langsung dari class

🔜 **Video Berikutnya:**
Instruktur akan membahas perbedaan antara class di TypeScript vs ES2015 JavaScript. TypeScript menambahkan fitur tambahan pada class yang tidak ada di JavaScript biasa.
