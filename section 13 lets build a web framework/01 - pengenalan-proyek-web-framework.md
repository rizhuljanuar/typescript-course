# Pengenalan Proyek: Membangun Web Framework Sendiri

## 1. Inti Pembahasan (TL;DR)

Kita akan memulai proyek **crazy** yang menantang: membangun **Web Framework sendiri** dari nol menggunakan TypeScript. Ini bukan tutorial biasa - kita akan membuat framework client-side mirip React atau Angular yang bisa fetch data, render content, dan handle user events. Tujuannya? Anda benar-benar menguasai TypeScript dalam konteks aplikasi web nyata, bukan hanya contoh-contoh sederhana seperti report generator.

## 2. Visualisasi Konsep (Project Scope)

### Apa yang Akan Kita Bangun?

```
┌─────────────────────────────────────────────────────────────┐
│              WEB FRAMEWORK (Mirip React/Angular)           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐      ┌──────────────┐      ┌──────────┐  │
│  │   FETCH      │ ──▶  │   RENDER     │ ──▶  │  EVENTS  │  │
│  │   DATA       │      │   CONTENT    │      │  HANDLER │  │
│  └──────────────┘      └──────────────┘      └──────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Demo Aplikasi yang Akan Dibangun

| Fitur | Deskripsi |
|-------|-----------|
| **Input Nama** | TextField untuk mengubah nama user |
| **Update Name Button** | Mengupdate nama user secara real-time |
| **Random Age Button** | Mengubah umur user dengan angka acak |
| **Save Button** | Mengirim data ke backend server (network request) |

### Perbandingan: Proyek Ini vs Proyek Sebelumnya

| Aspek | Proyek Sebelumnya | Proyek Ini (Web Framework) |
|-------|-------------------|----------------------------|
| **Complexity** | Sederhana (report generator) | **Crazy/Over-the-top** |
| **Real World** | Tidak terlalu nyata | **100% Real World** |
| **Tujuan** | Belajar syntax dasar | **Menguasai TypeScript sepenuhnya** |
| **Keluaran** | Contoh sederhana | **Framework yang reusable** |

## 3. Penjelasan Detail (Step-by-Step)

### 🎯 **Mengapa Proyek Ini Dibuat?**

Instruktur menjelaskan bahwa hampir semua kursus TypeScript (termasuk kursus ini sebelumnya) hanya menunjukkan **cara menggunakan** TypeScript, bukan contoh nyata. Kita belajar hal-hal seperti report generator, tapi itu bukan aplikasi nyata.

**Fakta:** Kita semua menulis **web applications** di dunia nyata.

**Solusi:** Daripada cuma belajar syntax, mari kita **build dan dominate** web applications dengan TypeScript.

### 🚀 **Konsep "Overboard" - Kita akan kelewatan**

Instruktur mengusulkan pendekatan **super overboard**:
- Kita tidak akan menggunakan framework yang sudah ada
- Kita akan **build our own Web Framework**
- Ini akan menjadi **client-side web framework** (mirip React/Angular)
- Fungsinya mirip, tapi tidak sepenuhnya sama

### 📦 **Kemampuan Framework yang Akan Dibangun**

Framework yang akan kita bangun memiliki 3 kemampuan utama:

1. **Fetch Data** - Mengambil data dari sumber eksternal
2. **Render Content** - Menampilkan konten ke layar/screen
3. **Handle User Events** - Menangani interaksi user (klik, input, dll)

### 🎮 **Demo Aplikasi Akhir**

Instruktur menampilkan demo aplikasi completed:

**Tampilan Awal:**
- Input field untuk mengubah nama user
- Button "Update Name"
- Button "Random Age"
- Button "Save"

**Interaksi 1 - Update Nama:**
```
Input: "Alex" → Click "Update Name"
Result: Nama user berubah menjadi Alex
```

**Interaksi 2 - Random Age:**
```
Click: "Random Age"
Result: Umur user berubah ke angka acak
```

**Interaksi 3 - Save ke Backend:**
```
Click: "Save"
Result: Network request muncul → Mendapatkan attributes user yang baru disimpan
```

### 💡 **Skalabilitas Framework**

**Poin Penting:** Instruktur menekankan bahwa meskipun demo aplikasi terlihat sederhana, framework yang kita bangun bisa digunakan untuk membuat aplikasi yang **jauh lebih kompleks** tanpa menambah kode baru ke framework-nya.

**Kenapa demo-nya simple?**
- Karena waktu akan dihabiskan untuk **membangun framework itu sendiri**
- Bukan untuk membangun sesuatu dengan framework tersebut

### 🎯 **Apa yang akan Anda Pelajari?**

Ini adalah perjalanan panjang (long journey) di mana Anda akan:
- Benar-benar memahami cara kerja web framework
- Menguasai TypeScript dalam konteks nyata
- Bisa membuat aplikasi web full-featured

## 4. Bedah Kode & Preview

### Struktur User Object (Berdasarkan Demo)

Berdasarkan penjelasan instruktur, aplikasi akan bekerja dengan user object yang memiliki properties:

```typescript
// Ini adalah struktur data yang dijelaskan secara verbal
// belum ada kode implementasi di transkrip ini

interface User {
  name: string;      // Properti nama yang bisa diupdate
  age: number;       // Properti umur yang bisa di-random
  // + attributes lain yang akan didapat dari backend
}

// Flow interaksi yang akan diimplementasikan:
// 1. User input nama → Update user.name
// 2. Click button → Update user.age
// 3. Click save → Network request → Terima updated user
```

### Preview: Network Request Flow

```
┌─────────────┐         ┌─────────────┐         ┌──────────────┐
│   CLIENT    │         │  FRAMEWORK  │         │   BACKEND    │
│  (Browser)  │         │  (Kita buat)│         │   Server     │
└──────┬──────┘         └──────┬──────┘         └──────┬───────┘
       │                      │                        │
       │  1. User clicks      │                        │
       │     "Save"           │                        │
       ├─────────────────────>│                        │
       │                      │                        │
       │                      │  2. Network Request    │
       │                      ├───────────────────────>│
       │                      │                        │
       │                      │  3. Return Attributes  │
       │                      │<───────────────────────┤
       │                      │                        │
       │  4. Update UI        │                        │
       │<─────────────────────┤                        │
       │                      │                        │
```

---

## Catatan Penting untuk Perjalanan Selanjutnya

⚠️ **Persiapan Mental:** Ini adalah proyek **menantang** dan **crazy**
✅ **Tujuan Akhir:** Anda benar-benar menguasai TypeScript untuk aplikasi web nyata
🚀 **Next Step:** Kita akan mulai membangun framework dari nol

**Apakah Anda siap untuk perjalanan panjang ini?** Mari kita mulai! 🎯
