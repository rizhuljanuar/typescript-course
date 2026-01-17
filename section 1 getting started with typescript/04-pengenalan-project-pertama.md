# Pengenalan Project Pertama: Fetch JSON API

## 1. Inti Pembahasan (TL;DR)
Video ini memperkenalkan **project pertama** yang akan dibuat: aplikasi sederhana untuk mengambil data dari API eksternal dan menampilkannya di terminal. Tujuannya bukan untuk mengajarkan syntax, tapi untuk **menunjukkan mengapa TypeScript berguna** dalam menangkap bug saat menulis kode, bukan saat menjalankannya.

---

## 2. Visualisasi Konsep (Alur Aplikasi)

### Alur Kerja Aplikasi
```
┌─────────────────┐      HTTP Request       ┌──────────────────┐
│  Aplikasi TS    │ ──────────────────────► │  JSONPlaceholder │
│                 │                          │       API        │
└─────────────────┘                          └──────────────────┘
        ▲                                                │
        │                                                │
        │                                        JSON Response
        │                                                │
        └────────────────────────────────────────────────┘
                    │
                    ▼
            ┌───────────────┐
            │   Terminal    │
            │  (Print Data) │
            └───────────────┘
```

### Perbandingan: JavaScript vs TypeScript dalam Menangkap Bug
| Aspek | JavaScript | TypeScript |
|-------|------------|------------|
| Waktu Menemukan Bug | Saat **runtime** (program jalan) | Saat **compile-time** (saat menulis) |
| Pesan Error | Biasanya kurang jelas | Lebih spesifik dan informatif |
| Produktivitas | Bug ketahuan setelah terlambat | Bug ketahuan sebelum program jalan |

---

## 3. Penjelasan Detail (Step-by-Step)

### A. Tujuan Project
Membuat aplikasi sederhana yang:
1. Mengirim **network request** ke API eksternal.
2. Mengambil data (fetch data).
3. Menampilkan data tersebut di **terminal**.

### B. Tujuan Pembelajaran
- **BUKAN** untuk mengajarkan syntax TypeScript.
- **TUJUAN:** Menunjukkan workflow TypeScript dan bagaimana ia membantu menangkap bug lebih awal.

### C. Rencana Pembangunan Aplikasi

#### Langkah 1: Melihat API yang Akan Digunakan
- **Nama API:** JSONPlaceholder
- **Jenis:** Fake API untuk testing dan belajar.
- **Fungsi:** Menyediakan data dummy yang bisa digunakan untuk learning.

#### Langkah 2: Membuat Project Directory
- Buat folder baru untuk project.
- Siapkan struktur folder.

#### Langkah 3: Setup package.json dan Install Axios
- **package.json:** File konfigurasi Node.js.
- **Axios:** Library untuk membuat HTTP request.
  - Bukan bagian dari TypeScript, hanya tool untuk network request.
  - Sama seperti fetch di browser, tapi lebih powerful.

#### Langkah 4: Menulis Kode
- Implementasi logic fetch data.
- Menampilkan data di terminal.

---

## 4. Bedah Kode & API

### A. Mengenal JSONPlaceholder API

#### Endpoint Utama
```
https://jsonplaceholder.typicode.com/todos
```
- **Output:** List banyak to-do items.

#### Endpoint Spesifik (Single Item)
```
https://jsonplaceholder.typicode.com/todos/1
```
- **Output:** Satu to-do item dengan ID 1.

#### Contoh Response JSON
```json
{
  "userId": 1,
  "id": 1,
  "title": "delectus aut autem",
  "completed": false
}
```

### B. Struktur Data To-Do
| Field | Tipe Data | Keterangan |
|-------|-----------|------------|
| `userId` | Number | ID user yang memiliki to-do |
| `id` | Number | ID unik to-do |
| `title` | String | Judul/deskripsi to-do |
| `completed` | Boolean | Status apakah sudah selesai |

### C. Mengapa Single Item?
- Instruktur hanya ingin mengambil **satu item** (ID 1).
- Lebih simple untuk project pertama.
- Fokus pada konsep, bukan kompleksitas data.

---

## 5. Ringkasan
Setelah video ini, Anda sudah paham:
✅ Tujuan project pertama (fetch data dari API).
✅ API yang akan digunakan (JSONPlaceholder).
✅ Workflow pengembangan dengan TypeScript.
✅ Manfaat TypeScript dalam menangkap bug lebih awal.

**Langkah Selanjutnya:** Kita akan mulai membuat project directory dan menulis kode! 🚀
