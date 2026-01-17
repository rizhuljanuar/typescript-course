# Implementasi Kode TypeScript Pertama

## 1. Inti Pembahasan (TL;DR)
Video ini menunjukkan cara menulis kode TypeScript pertama untuk mengambil data dari API dan menampilkannya di terminal. Kita akan belajar cara membuat file `.ts`, mengompilasinya menjadi JavaScript menggunakan `tsc`, dan menjalankannya dengan Node.js atau `ts-node` untuk proses yang lebih cepat.

---

## 2. Visualisasi Konsep (Alur Kompilasi & Eksekusi)

### Alur Kerja TypeScript
```
┌─────────────────┐           tsc            ┌──────────────────┐
│  index.ts       │ ──────────────────────► │   index.js       │
│  (TypeScript)   │                          │  (JavaScript)    │
└─────────────────┘                          └──────────────────┘
        ▲                                                │
        │                                                │
        │                                        node index.js
        │                                                │
        └────────────────────────────────────────────────┘
                    │
                    ▼
            ┌───────────────┐
            │   Terminal    │
            │  (Output)     │
            └───────────────┘
```

### Perbandingan: Cara Menjalankan TypeScript
| Metode | Perintah | Kelebihan |
|--------|----------|-----------|
| **Manual** | `tsc index.ts` → `node index.js` | Jelas prosesnya, bagus untuk belajar |
| **Otomatis** | `ts-node index.ts` | Satu perintah langsung jalan |
| **Perbedaan** | 2 langkah vs 1 langkah | ts-node lebih praktis untuk development |

---

## 3. Penjelasan Detail (Step-by-Step)

### A. Membuat File TypeScript
```bash
# Buat file baru dengan ekstensi .ts
touch index.ts
```
- **Ekstensi `.ts`:** Singkatan dari TypeScript.
- **Semua kode TypeScript** harus ditaruh di file dengan ekstensi ini.

### B. Menulis Kode Pertama

#### 1. Import Axios
```typescript
import axios from 'axios';
```
- **Axios:** Library untuk HTTP request (sudah diinstall di video sebelumnya).
- Mirip `fetch` di browser, tapi lebih powerful.

#### 2. Definisikan URL
```typescript
const url = 'https://jsonplaceholder.typicode.com/todos/1';
```
- URL ini mengembalikan **satu to-do item** dengan ID 1.

#### 3. Buat Request dengan Axios
```typescript
axios.get(url).then(response => {
  console.log(response.data);
});
```
- **`axios.get(url)`:** Mengirim HTTP GET request.
- **`.then()**:** Menangani response ketika request selesai (Promise).
- **`response.data`:** Data JSON yang diterima dari API.

### C. Kompilasi TypeScript ke JavaScript

#### Perintah Kompilasi
```bash
tsc index.ts
```
- **`tsc`:** TypeScript Compiler.
- **Hasil:** File baru `index.js` akan dibuat otomatis.
- **Tidak ada output di terminal** jika berhasil.

#### Apa yang Terjadi Saat Kompilasi?
- TypeScript membaca `index.ts`
- Mengubah kode TypeScript → JavaScript
- Menyimpan hasilnya di `index.js`

### D. Menjalankan Kode JavaScript

#### Metode 1: Manual (Dua Langkah)
```bash
# Langkah 1: Kompilasi
tsc index.ts

# Langkah 2: Jalankan JavaScript
node index.js
```

#### Metode 2: Otomatis dengan ts-node (Satu Langkah)
```bash
ts-node index.ts
```
- **ts-node:** Menggabungkan kompilasi + eksekusi dalam satu perintah.
- **Lebih praktis** untuk development.

---

## 4. Bedah Kode & Output

### Kode Lengkap (index.ts)
```typescript
import axios from 'axios';

const url = 'https://jsonplaceholder.typicode.com/todos/1';

axios.get(url).then(response => {
  console.log(response.data);
});
```

### Hasil Kompilasi (index.js)
Setelah di-compile, TypeScript mengubah kode menjadi JavaScript murni:

```javascript
"use strict";
Object.defineProperty(exports, "__esModule", { value: true });
const axios_1 = require("axios");
const url = 'https://jsonplaceholder.typicode.com/todos/1';
axios_1.default.get(url).then(response => {
  console.log(response.data);
});
```

### Output di Terminal
```json
{
  "userId": 1,
  "id": 1,
  "title": "delectus aut autem",
  "completed": false
}
```

### Penjelasan Output
- **`userId`: 1** - ID user yang memiliki to-do ini.
- **`id`: 1** - ID unik to-do.
- **`title`: "delectus aut autem"** - Judul to-do.
- **`completed`: false** - Status belum selesai.

---

## 5. Error yang Mungkin Terjadi

### Error 1: "Cannot find module 'axios'"
```
Error: Cannot find module 'axios'
```
**Penyebab:** Axios belum diinstall.
**Solusi:**
```bash
npm install axios
```

### Error 2: "tsc: command not found"
```
bash: tsc: command not found
```
**Penyebab:** TypeScript belum diinstall secara global.
**Solusi:**
```bash
npm install -g typescript
```

### Error 3: "ts-node: command not found"
```
bash: ts-node: command not found
```
**Penyebab:** ts-node belum diinstall.
**Solusi:**
```bash
npm install -g ts-node
```

---

## 6. Ringkasan
Setelah video ini, Anda sudah bisa:
✅ Membuat file TypeScript (`.ts`).
✅ Menulis kode untuk fetch data dari API.
✅ Mengompilasi TypeScript → JavaScript dengan `tsc`.
✅ Menjalankan kode dengan `node` atau `ts-node`.
✅ Memahami alur kerja dasar TypeScript.

**Langkah Selanjutnya:** Kita akan mengubah kode ini dan melihat bagaimana TypeScript membantu menangkap bug! 🚀
