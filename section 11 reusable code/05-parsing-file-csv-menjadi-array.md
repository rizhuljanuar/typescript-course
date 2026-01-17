# Parsing File CSV Menjadi Array

## 1. Inti Pembahasan (TL;DR)
Setelah membaca file CSV dengan `fs.readFileSync()`, kita mendapatkan satu string panjang. Kita perlu **parse** string ini menjadi struktur data yang usable dengan dua langkah: (1) Split berdasarkan baris baru (`\n`) untuk mendapatkan array of strings, (2) Map dan split setiap baris berdasarkan koma (`,`) untuk mendapatkan **2D array** (array of arrays) di mana setiap inner array berisi data satu pertandingan.

---

## 2. Visualisasi Konsep (Proses Parsing)

### Transformasi Data: String → Array of Arrays

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PROSES PARSING CSV                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   STEP 1: READ FILE                                                        │
│   ┌──────────────────────────────────────────────────────────────────┐     │
│   │  "Date,HomeTeam,AwayTeam,HomeGoals,AwayGoals,Winner,Referee       │     │
│   │   2018-08-11,Arsenal,Man City,0,2,A,M Oliver                       │     │
│   │   2018-08-11,Bournemouth,Cardiff,2,0,H,M Dean"                     │     │
│   └──────────────────────────────────────────────────────────────────┘     │
│                                  │                                          │
│                                  ▼                                          │
│   STEP 2: SPLIT BY NEWLINE (\n)                                            │
│   ┌──────────────────────────────────────────────────────────────────┐     │
│   │  [                                                                 │     │
│   │    "Date,HomeTeam,AwayTeam,HomeGoals,AwayGoals,Winner,Referee",    │     │
│   │    "2018-08-11,Arsenal,Man City,0,2,A,M Oliver",                    │     │
│   │    "2018-08-11,Bournemouth,Cardiff,2,0,H,M Dean"                    │     │
│   │  ]                                                                 │     │
│   └──────────────────────────────────────────────────────────────────┘     │
│                                  │                                          │
│                                  ▼                                          │
│   STEP 3: MAP & SPLIT BY COMMA (,)                                         │
│   ┌──────────────────────────────────────────────────────────────────┐     │
│   │  [                                                                 │     │
│   │    ["Date","HomeTeam","AwayTeam","HomeGoals","AwayGoals",...],     │     │
│   │    ["2018-08-11","Arsenal","Man City","0","2","A","M Oliver"],     │     │
│   │    ["2018-08-11","Bournemouth","Cardiff","2","0","H","M Dean"]     │     │
│   │  ]                                                                 │     │
│   └──────────────────────────────────────────────────────────────────┘     │
│                                  │                                          │
│                                  ▼                                          │
│   HASIL AKHIR: 2D ARRAY (ARRAY OF ARRAYS)                                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Struktur Data 2D Array

```typescript
// Hasil akhir parsing:
const matches: string[][] = [
  // Row 0: Header
  ["Date", "HomeTeam", "AwayTeam", "HomeGoals", "AwayGoals", "Winner", "Referee"],

  // Row 1: Match 1
  ["2018-08-11", "Arsenal", "Man City", "0", "2", "A", "M Oliver"],

  // Row 2: Match 2
  ["2018-08-11", "Bournemouth", "Cardiff", "2", "0", "H", "M Dean"],

  // Row 3: Match 3
  ["2018-08-11", "Fulham", "Crystal Palace", "0", "2", "A", "M Dean"]
];
```

### Index Mapping untuk Setiap Kolom

| Index | Kolom | Contoh Value | Tipe Data (Saat Ini) |
|-------|-------|--------------|---------------------|
| 0 | Date | `"2018-08-11"` | `string` |
| 1 | HomeTeam | `"Arsenal"` | `string` |
| 2 | AwayTeam | `"Man City"` | `string` |
| 3 | HomeGoals | `"0"` | `string` (angka dalam string!) |
| 4 | AwayGoals | `"2"` | `string` (angka dalam string!) |
| 5 | Winner | `"A"` | `string` |
| 6 | Referee | `"M Oliver"` | `string` |

⚠️ **Catatan Penting:** HomeGoals dan AwayGoals masih berupa **string**, bukan number!

---

## 3. Penjelasan Detail (Step-by-Step)

### 📖 **Langkah 1 - Membaca File dengan Encoding UTF-8**

```typescript
const matches = fs.readFileSync('football.csv', {
  encoding: 'utf-8'
});
```

**Penjelasan Parameter `encoding: 'utf-8'`:**

| Tanpa Encoding | Dengan Encoding `utf-8` |
|----------------|------------------------|
| Return: `Buffer` (raw binary data) | Return: `string` (teks) |
| Isi: `<Buffer 44 61 74 65...>` | Isi: `"Date,HomeTeam,AwayTeam,..."` |
| Sulit dibaca manusia | Mudah dibaca dan diproses |

**Kenapa UTF-8?**
- Kita tahu file CSV berisi **teks**, bukan binary (gambar, executable, dll)
- UTF-8 adalah encoding standar untuk teks
- Dengan encoding ini, `fs.readFileSync()` mengembalikan string yang bisa langsung diproses

### 🔪 **Langkah 2 - Split Berdasarkan Baris Baru (`\n`)**

```typescript
const matches = fs
  .readFileSync('football.csv', { encoding: 'utf-8' })
  .split('\n');
```

**Apa itu `\n`?**
- `\n` = **Newline character** (karakter baris baru)
- Mewakili tombol "Enter" atau akhir baris
- Di dalam string, ditulis sebagai `\n` (backslash + n)

**Hasil Split:**
```typescript
// Sebelum split (satu string):
"Date,HomeTeam,AwayTeam,HomeGoals\n2018-08-11,Arsenal,Man City\n..."

// Setelah split (array of strings):
[
  "Date,HomeTeam,AwayTeam,HomeGoals,AwayGoals,Winner,Referee",
  "2018-08-11,Arsenal,Man City,0,2,A,M Oliver",
  "2018-08-11,Bournemouth,Cardiff,2,0,H,M Dean"
]
```

### 🔄 **Langkah 3 - Map dan Split Berdasarkan Koma**

```typescript
const matches = fs
  .readFileSync('football.csv', { encoding: 'utf-8' })
  .split('\n')
  .map((row: string): string[] => {
    return row.split(',');
  });
```

**Penjelasan `.map()`:**
- Melakukan iterasi untuk setiap elemen array
- Setiap `row` (string) diubah menjadi array of strings
- Return value dari `.map()` adalah array baru

**Penjelasan `row.split(',')`:**
- Memecah string berdasarkan koma
- Menghasilkan array of strings

**Proses Transformasi:**
```typescript
// Input ke map (satu string):
"2018-08-11,Arsenal,Man City,0,2,A,M Oliver"

// Setelah split(','):
["2018-08-11", "Arsenal", "Man City", "0", "2", "A", "M Oliver"]
```

### 📊 **Hasil Akhir: 2D Array**

```typescript
const matches: string[][] = [
  ["Date", "HomeTeam", "AwayTeam", "HomeGoals", "AwayGoals", "Winner", "Referee"],
  ["2018-08-11", "Arsenal", "Man City", "0", "2", "A", "M Oliver"],
  ["2018-08-11", "Bournemouth", "Cardiff", "2", "0", "H", "M Dean"],
  ["2018-08-11", "Fulham", "Crystal Palace", "0", "2", "A", "M Dean"],
  ["2018-08-11", "Huddersfield", "Chelsea", "0", "3", "A", "M Oliver"]
];
```

**Akses Data:**
```typescript
// Akses baris pertama (header):
matches[0];  // ["Date", "HomeTeam", "AwayTeam", ...]

// Akses pertandingan pertama (index 1):
matches[1];  // ["2018-08-11", "Arsenal", "Man City", "0", "2", "A", "M Oliver"]

// Akses tanggal pertandingan pertama:
matches[1][0];  // "2018-08-11"

// Akses jumlah gol home team pertandingan pertama:
matches[1][3];  // "0" (PERHATIKAN: Ini string, bukan number!)
```

### ⚠️ **Masalah: Angka dalam String**

```typescript
const goals = matches[1][3];  // "0"
typeof goals;  // "string"

// Jika kita coba arithmetic:
goals + 5;    // "05" (string concatenation, bukan addition!)
```

**Solusi (untuk video berikutnya):**
- Parse string ke number: `parseInt(matches[1][3])` atau `Number(matches[1][3])`
- Konversi ini akan dilakukan saat analisis data

---

## 4. Bedah Kode & Error

### A. Kode Lengkap Parsing CSV

```typescript
// File: src/index.ts
import fs from 'fs';

// Step 1: Baca file dengan encoding UTF-8
const matches = fs
  .readFileSync('football.csv', { encoding: 'utf-8' })
  // Step 2: Split berdasarkan baris baru
  .split('\n')
  // Step 3: Map dan split setiap baris berdasarkan koma
  .map((row: string): string[] => {
    return row.split(',');
  });

console.log(matches);
```

**Output di Terminal:**
```typescript
[
  [ 'Date', 'HomeTeam', 'AwayTeam', 'HomeGoals', 'AwayGoals', 'Winner', 'Referee' ],
  [ '2018-08-11', 'Arsenal', 'Man City', '0', '2', 'A', 'M Oliver' ],
  [ '2018-08-11', 'Bournemouth', 'Cardiff', '2', '0', 'H', 'M Dean' ],
  [ '2018-08-11', 'Fulham', 'Crystal Palace', '0', '2', 'A', 'M Dean' ],
  // ... more rows
]
```

### B. Penjelasan Tipe Data

```typescript
// Tipe dari `matches`:
const matches: string[][];

// Penjelasan:
// - Array luar: string[] → Array yang berisi strings
// - Array dalam: string[][] → Array yang berisi arrays of strings
// - Jadi: Array of Arrays of Strings

// Contoh:
const matches: string[][] = [
  ["Date", "HomeTeam"],  // string[] (array dalam)
  ["2018-08-11", "Arsenal"]  // string[] (array dalam)
];  // string[][] (array luar)
```

### C. Perbandingan: Tanpa vs Dengan Encoding

#### ❌ **Tanpa Encoding (default)**

```typescript
const matches = fs.readFileSync('football.csv');
// Return type: Buffer

console.log(matches);
// Output: <Buffer 44 61 74 65 2c 48 6f 6d 65 54 65 61 6d ...>
// Tidak bisa dibaca!
```

**Masalah:**
- Buffer adalah raw binary data
- Tidak bisa langsung diproses sebagai teks
- Perlu convert manual ke string: `buffer.toString('utf-8')`

#### ✅ **Dengan Encoding UTF-8**

```typescript
const matches = fs.readFileSync('football.csv', { encoding: 'utf-8' });
// Return type: string

console.log(matches);
// Output: "Date,HomeTeam,AwayTeam,HomeGoals,AwayGoals,Winner,Referee\n..."
// Bisa langsung diproses!
```

### D. Error yang Mungkin Muncul

#### Error 1: Typo di Type Annotation

```typescript
// ❌ Salah (typo di video - instructor awalnya salah tulis)
.map((row: string): string => {
  return row.split(',');
});

// Error: Type 'string[]' is not assignable to type 'string'
// Penyebab: row.split(',') mengembalikan string[], bukan string
```

**Perbaikan:**
```typescript
// ✅ Benar
.map((row: string): string[] => {
  return row.split(',');
});
```

Instructor mengakui ada typo dan langsung memperbaikinya!

#### Error 2: File Path Salah

```typescript
const matches = fs.readFileSync('football.csv', { encoding: 'utf-8' });
// Error: ENOENT: no such file or directory, open 'football.csv'
```

**Penyebab:** File tidak ada di root directory
**Solusi:** Pastikan `football.csv` ada di folder yang sama dengan `package.json`

#### Error 3: Empty String di Array

```typescript
const matches = fs
  .readFileSync('football.csv', { encoding: 'utf-8' })
  .split('\n')
  .map((row: string): string[] => row.split(','));

// Mungkin ada empty string di akhir:
console.log(matches);
// [..., ["2018-08-11", "Team1", "Team2", "1", "0", "H", "Ref"], ""]
//                                                         ↑ empty string
```

**Penyebab:** Baris kosong di akhir file CSV
**Solusi:** Filter empty string (akan dibahas nanti):
```typescript
.filter((row: string) => row.length > 0)
```

### E. Method Chaining Penjelasan

```typescript
const matches = fs
  .readFileSync('football.csv', { encoding: 'utf-8' })  // Step 1
  .split('\n')                                           // Step 2
  .map((row: string): string[] => row.split(','));      // Step 3
```

**Cara Kerja Method Chaining:**
1. `fs.readFileSync()` mengembalikan `string`
2. `.split('\n')` dipanggil pada string tersebut, mengembalikan `string[]`
3. `.map()` dipanggil pada `string[]`, mengembalikan `string[][]`

**Setiap step mengembalikan value yang dipakai di step berikutnya!**

---

## 5. Analisis dan Persiapan Selanjutnya

### Data yang Sudah Siap

Setelah parsing, kita sekarang punya:
- ✅ Array of arrays
- ✅ Setiap inner array = satu pertandingan
- ✅ Data terstruktur dan siap dianalisis

### yang Masih Perlu Dilakukan

1. **Filter header** - Baris pertama adalah header, bukan data pertandingan
2. **Convert angka** - HomeGoals dan AwayGoals masih string, perlu diubah ke number
3. **Validasi data** - Pastikan setiap baris punya 7 kolom
4. **Analisis** - Hitung statistik (rata-rata gol, tim paling menang, dll)
5. **Generate report** - Tampilkan hasil analisis

**Status:** ✅ Parsing selesai - data siap untuk dianalisis di video berikutnya!
