# Modifikasi Kode & Bug Pertama

## 1. Inti Pembahasan (TL;DR)
Video ini menunjukkan modifikasi kode untuk menampilkan data to-do dengan format yang lebih rapi (seperti report). Namun, ada **BUG sengaja** yang diperkenalkan oleh instruktur untuk menunjukkan bagaimana TypeScript bisa membantu menangkap error. Saat dijalankan, output menampilkan `undefined` tiga kali.

---

## 2. Visualisasi Konsep (Perubahan Output)

### Perbandingan Output
```
┌─────────────────────────────────────────────────────────────┐
│  SEBELUMNYA (Output "Jejak")                                │
├─────────────────────────────────────────────────────────────┤
│  { userId: 1, id: 1, title: "delectus aut autem",           │
│    completed: false }                                        │
└─────────────────────────────────────────────────────────────┘

                          ↓

┌─────────────────────────────────────────────────────────────┐
│  YANG DIINGINKAN (Output Rapi)                              │
├─────────────────────────────────────────────────────────────┤
│  The Todo with ID: 1                                        │
│    Has a Title of: delectus aut autem                       │
│    Is it finished? false                                    │
└─────────────────────────────────────────────────────────────┘

                          ↓

┌─────────────────────────────────────────────────────────────┐
│  YANG TERJADI (Output dengan BUG)                           │
├─────────────────────────────────────────────────────────────┤
│  undefined                                                  │
│  undefined                                                  │
│  undefined                                                  │
└─────────────────────────────────────────────────────────────┘
```

### Struktur Data To-Do
```
┌─────────────────────────────────────┐
│         response.data                │
│  ┌─────────────────────────────┐    │
│  │  {                           │    │
│  │    "userId": 1,              │    │
│  │    "id": 1,                  │    │
│  │    "title": "...",           │    │
│  │    "completed": false        │    │
│  │  }                           │    │
│  └─────────────────────────────┘    │
└─────────────────────────────────────┘
         │
         │ response.data
         ▼
┌─────────────────────────────────────┐
│         todo variable                │
│  ┌─────────────────────────────┐    │
│  │  {                           │    │
│  │    "userId": 1,              │    │
│  │    "id": 1,                  │    │
│  │    "title": "...",           │    │
│  │    "completed": false        │    │
│  │  }                           │    │
│  └─────────────────────────────┘    │
└─────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### A. Tujuan Modifikasi
- Mengubah output dari "jejak" object menjadi **report yang rapi**.
- Menarik properti: `id`, `title`, dan `completed`.
- Menampilkannya dalam format yang mudah dibaca.

### B. Langkah Modifikasi

#### Langkah 1: Simpan Data ke Variable Terpisah
```typescript
const todo = response.data;
```
- **Tujuan:** Mempermudah akses ke data to-do.
- **Sebelumnya:** `response.data` langsung di-console.log.
- **Sekarang:** Disimpan dulu di variable `todo`.

#### Langkah 2: Ekstrak Properti Individual
```typescript
const id = todo.id;
const title = todo.title;
const finished = todo.finished;  // ⚠️ PERHATIKAN INI!
```
- **Instruktur menyuruh berhati-hati** dengan baris ketiga.
- Ada sesuatu yang **salah** di sini (akan dijelaskan di video berikutnya).
- **Hint:** Nama properti di JSON adalah `completed`, bukan `finished`.

#### Langkah 3: Buat Report dengan Template String
```typescript
console.log(`
  The Todo with ID: ${id}
  Has a Title of: ${title}
  Is it finished? ${finished}
`);
```
- **Template String:** Menggunakan backticks (`` ` ``, bukan single quote `'`).
- **Backtick位置:** Di kiri angka 1 pada keyboard (bukan single quote).
- **String Interpolation:** Menggunakan `${variable}` untuk menyisipkan nilai variable.
- **Multi-line:** Bisa membuat string yang terdiri dari beberapa baris.

### C. Menjalankan Kode

#### Perintah yang Digunakan
```bash
npx tsx index.ts
```
- Menggunakan `npx tsx` (bukan `ts-node` sesuai reminder sebelumnya).

#### Hasil yang Diharapkan vs yang Terjadi
```
❌ YANG TERJADI:
undefined
undefined
undefined

✅ YANG DIHARAPKAN:
The Todo with ID: 1
Has a Title of: delectus aut autem
Is it finished? false
```

---

## 4. Bedah Kode & Bug

### Kode Lengkap dengan Bug
```typescript
import axios from 'axios';

const url = 'https://jsonplaceholder.typicode.com/todos/1';

axios.get(url).then(response => {
  const todo = response.data;

  // ⚠️ BUG DI SINI
  const id = todo.id;
  const title = todo.title;
  const finished = todo.finished;  // ERROR: Properti tidak ada!

  console.log(`
    The Todo with ID: ${id}
    Has a Title of: ${title}
    Is it finished? ${finished}
  `);
});
```

### Analisis Bug
| Variable | Properti yang Diakses | Properti yang Benar | Status |
|----------|----------------------|---------------------|--------|
| `id` | `todo.id` | ✅ Ada | ✅ Benar |
| `title` | `todo.title` | ✅ Ada | ✅ Benar |
| `finished` | `todo.finished` | ❌ Tidak ada | ❌ **SALAH** |

### Mengapa Output `undefined`?
- **`todo.finished`** tidak ada di object.
- JavaScript mengembalikan `undefined` untuk properti yang tidak ada.
- Jadi ketika diprint, semua variable yang mengandung `finished` jadi `undefined`.

### Struktur JSON yang Benar
```json
{
  "userId": 1,
  "id": 1,
  "title": "delectus aut autem",
  "completed": false  // ← Nama propertinya "completed", bukan "finished"
}
```

---

## 5. Perbandingan: JavaScript vs TypeScript

### JavaScript (Tanpa TypeScript)
```
✅ Kode jalan tanpa error saat ditulis
❌ Error baru ketahuan saat dijalankan (runtime)
❌ Output: undefined, undefined, undefined
```

### TypeScript (Dengan Type System)
```
✅ Error langsung terdeteksi saat menulis kode (compile-time)
✅ IDE akan memberi garis merah pada `todo.finished`
✅ Pesan error: "Property 'finished' does not exist on type..."
✅ Bisa diperbaiki SEBELUM dijalankan
```

---

## 6. Ringkasan

### Apa yang Kita Pelajari?
1. ✅ Cara menggunakan **template string** dengan backticks.
2. ✅ Cara menggunakan **string interpolation** dengan `${}`.
3. ✅ Cara membuat **multi-line string**.
4. ❌ Diperkenalkan **bug sengaja** untuk demo TypeScript.
5. ❌ Melihat bagaimana JavaScript **tidak menangkap error** ini saat compile-time.

### Apa yang Akan Datang?
Di video berikutnya, kita akan melihat bagaimana **TypeScript menangkap error ini** sejak awal dan mencegah kita membuat kesalahan seperti ini!

**Teaser:** TypeScript akan menunjukkan error bahkan SEBELUM kita menjalankan kode! 🎯
